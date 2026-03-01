# Obsidian MCP Plugin — Improvement Report

> **Date:** 2026-02-28
> **Scope:** Stability, security, performance, and FOSS best practices
> **Codebase:** ~14,500 lines TypeScript across 65 source files
> **Methodology:** Full codebase audit with claim verification against source

---

## Threat Model

This is a **locally-run Obsidian plugin**. The MCP server binds to localhost and requires API key authentication.

- An authenticated MCP client already has **full vault read/write access**
- Most "security" findings reduce to "attacker who has your API key can also do X" — that's not meaningful escalation
- The **real attack surface** is vault files: users open shared vaults, download vault templates, and install community plugins that generate files. Malicious content in vault files executes without needing an API key
- Cloud metadata attacks (169.254.169.254) require Obsidian running in a cloud VM — unusual for a desktop app
- This is a pre-1.0 plugin with a solo maintainer — contribution strategy matters as much as technical findings

---

## Engagement Strategy

**Do not open 16 PRs and 9 issues.** That overwhelms a solo maintainer and reads as an attack, not a contribution.

### Recommended approach

1. **Open one summary issue** titled "Codebase audit: security and performance findings" with a brief overview and offer to contribute fixes
2. **Gauge maintainer appetite** — they may have intentional reasons for some design choices (e.g., empty API key for backward compatibility)
3. **Submit 3-5 focused PRs** based on the highest-value items, starting with the ones least likely to break existing users
4. **Only expand scope** if the maintainer is receptive and asks for more

---

## High-Value Contributions (submit these)

### 1. Expression Evaluator: Vault File Code Execution

| Field | Detail |
|-------|--------|
| **File** | `src/utils/expression-evaluator.ts:44` |
| **Criticality** | **HIGH** — strongest security finding in the audit |
| **PR branch** | `fix/expression-evaluator-sandbox` |
| **Effort** | **M** (~4-5 hours including parser + tests) |
| **Upstream issue?** | **Yes** — frame as "harden expression evaluator against malicious vault files" |

**Why this is the top priority:** Unlike other security items, this does NOT require an API key to exploit. The attack vector is vault files — a user opens a shared vault, downloads a vault template, or receives a `.md` file containing malicious Bases YAML. When a Bases query runs, `new Function()` executes arbitrary JavaScript with full Node.js access (`process`, `require`, `child_process`).

This is a classic "open malicious document" attack — the same class of vulnerability as macro execution in Office documents.

**What:** `new Function('context', 'with (context) { return ${expression}; }')` where `expression` comes from Bases YAML filter/formula definitions in vault files.

**Before:** `process.exit(1)`, `require('child_process').exec('rm -rf /')`, and any arbitrary JS all execute in the Obsidian process context.

**After:** Safe recursive-descent parser that only supports: literals, property access, comparisons, arithmetic, logical operators, ternary, and function calls from an explicit allowlist. No arbitrary JS execution possible.

**Spec:**
- Replace `new Function()` with purpose-built safe expression parser (`src/utils/safe-expression-parser.ts`)
- Block dangerous identifiers at parse time (`process`, `require`, `eval`, `Function`, `constructor`, `__proto__`, etc.)
- Limit expression length to 1000 chars
- Support the exact subset of operations Bases filters/formulas need

**User impact:** None if the parser covers all legitimate Bases expressions. **Must verify against real-world Bases usage and documentation examples before submitting.**

**Remaining work:** Test against the full set of Bases expression patterns in the wild. The replacement parser is ~300 lines — it needs to be proven compatible, not just theoretically correct.

---

### 2. Index Performance: O(n) Scan Blocks Main Thread

| Field | Detail |
|-------|--------|
| **File** | `src/indexing/adaptive-index.ts:179-183` |
| **Criticality** | **HIGH** — most user-visible issue in the audit |
| **PR branch** | `perf/adaptive-index-optimisation` |
| **Effort** | **L** (~6-8 hours including benchmarks) |
| **Upstream issue?** | **Yes** — include before/after benchmark numbers |

**Why this matters:** For every query token, the entire inverted index vocabulary is scanned with `this.invertedIndex.forEach()`. This runs on the main Obsidian thread. Users with large vaults will experience UI lag during search.

**Before submitting:** Benchmark on realistic vault sizes (500, 1000, 5000 notes). If latency at 500 notes is <50ms, this is a theoretical concern not worth a trie rewrite. If it's >200ms at 1000 notes, it's urgent. **Measure first, then propose.**

**What:**
```typescript
this.invertedIndex.forEach((docSet, indexTerm) => {
  if (indexTerm.includes(term) || term.includes(indexTerm)) {
    docSet.forEach(doc => candidates.add(doc));
  }
});
```

**Before:** O(queryTokens × vocabularySize) per search. 5-word query on 100k terms = 500k string comparisons on main thread.

**After:** O(queryTokens × termLength) with trie-based prefix lookup, or sorted array with binary search for substring matching.

**Spec:**
- Replace `Map<string, Set<string>>` inverted index with a trie or sorted array
- Cache tokenized documents at index time instead of re-tokenizing in `scoreDocument()`
- Include before/after benchmarks in the PR description

**User impact:** Positive — faster search with no API changes.

---

### 3. Remove Dead Worker Infrastructure

| Field | Detail |
|-------|--------|
| **File** | `src/mcp-server.ts:1034-1077` and related worker files |
| **Criticality** | **HIGH** — memory waste + unnecessary complexity |
| **PR branch** | `refactor/remove-unused-workers` |
| **Effort** | **M** (~3-4 hours) |
| **Upstream issue?** | **Yes** — frame as "simplify architecture, reduce memory usage" |

**Why this matters:** `prepareWorkerContext()` always returns `undefined` (every code path verified). Workers throw errors and fall back to main thread. The infrastructure adds complexity for contributors and build time for zero benefit.

**Before submitting:** Verify the actual memory impact. Are Worker instances created per-session on connection, or lazily? If lazy with typical 1-2 concurrent sessions, the memory claim is 8-16MB, not 128-256MB. **Don't overstate the claim — the maintainer will check and lose trust in other findings if the numbers are wrong.**

**What:** Worker infrastructure exists but never executes real work. All code paths in `prepareWorkerContext()` return `undefined`.

**Before:** Worker infrastructure allocated, build pipeline compiles worker scripts, architectural complexity exists — all for zero functional benefit.

**After:** Removed. Simpler architecture, smaller bundle, lower memory footprint.

**Spec:**
- Remove: `WorkerManager`, `semantic-worker.ts`, worker routing in `ConnectionPool`, `build-worker.js`
- Simplify `ConnectionPool` to direct dispatch
- Update build scripts

**User impact:** Positive — lower memory usage, no functional change.

---

### 4. TLS Hardening Bundle (3 small fixes, 1 PR)

| Field | Detail |
|-------|--------|
| **Files** | `src/utils/certificate-manager.ts`, `src/main.ts:1418,1460` |
| **Criticality** | **MEDIUM** |
| **PR branch** | `fix/tls-hardening` |
| **Effort** | **S** (~2-3 hours total) |
| **Upstream issue?** | **Yes** — clean before/after for each fix |

Three related TLS fixes bundled into one reviewable PR:

#### 4a. `NODE_TLS_REJECT_UNAUTHORIZED=0` in client config

**Why it matters:** Unlike other items, this affects the **client process** (Claude Desktop), not just the plugin. It disables TLS validation for all HTTPS connections the client makes, not just the local self-signed one.

**Before:** `"env": { "NODE_TLS_REJECT_UNAUTHORIZED": "0" }` — all TLS validation disabled system-wide in client.

**After:** `"env": { "NODE_EXTRA_CA_CERTS": "/path/to/ca-cert.pem" }` — only the self-signed local cert trusted.

#### 4b. Private key file permissions

**Before:** `writeFileSync(keyPath, key, 'utf8')` — default permissions, world-readable on multi-user systems.

**After:** `writeFileSync(keyPath, key, { encoding: 'utf8', mode: 0o600 })` — owner-only read.

#### 4c. Deprecated TLS API

**Before:** `secureProtocol: 'TLSv1_2_method'` — deprecated, may break on future Node.js.

**After:** `minVersion: 'TLSv1.2'` — modern API.

**User impact:** None visible. TLS behaviour unchanged from user perspective.

---

### 5. CI Quality Gates

| Field | Detail |
|-------|--------|
| **Files** | `.github/workflows/test.yml`, `feature-release.yml` |
| **Criticality** | **MEDIUM** |
| **PR branch** | `fix/ci-quality-gates` |
| **Effort** | **S** (~2 hours) |
| **Upstream issue?** | **Yes** — BRAT auto-update means broken releases reach real users |

**What:** `continue-on-error: true` on lint step means lint failures don't block merges. `feature-release.yml` publishes pre-releases without running lint or tests. BRAT users auto-update to whatever gets released.

**Before:** Broken code can be released to BRAT users without any quality gate.

**After:** Lint failures block merges. Releases require passing lint + tests. Trivy pinned to specific version (not mutable `@master`).

**Spec:**
- Remove `continue-on-error: true` from lint step in `test.yml`
- Add lint + test steps to `feature-release.yml` before publish
- Pin Trivy to a version tag
- Remove `tests/` from ESLint `globalIgnores` (with test-appropriate rule overrides)

**User impact:** Positive — fewer broken releases reaching BRAT users.

---

## Items Deferred (not worth PRs unless maintainer asks)

These are real observations but don't warrant standalone contributions. They either have minimal practical impact in a local plugin context, or risk breaking existing user workflows.

### Deferred: SSRF in fetch tool (#1 from original audit)

The fetch tool exists so MCP clients can grab web content. An authenticated client already has full vault access — being able to also fetch `http://127.0.0.1` is marginal escalation. URL validation that blocks HTTP by default would break the primary use case. **Not worth a PR.**

### Deferred: CORS origin: '*' (#3)

Only exploitable with `dangerouslyDisableAuth` — a flag with "dangerously" in the name. The user opted in. Changing the CORS default could break VS Code extensions and other local tools making cross-origin requests. **Ask the maintainer before changing.**

### Deferred: Empty API key fail-closed (#4)

The code comment says "backward compatibility." The maintainer may have intentionally designed this for trusted-network users who don't want auth. Changing this could break existing workflows. **Ask the maintainer first.**

### Deferred: Error message sanitisation (#7)

The "leaked" paths go to the authenticated MCP client that already has full vault access. Sanitising errors makes debugging harder for users. **Not a real issue.**

### Deferred: Session/transport memory leaks (#11, #13)

Real but low-urgency. Most users restart Obsidian daily. Would only matter for always-on setups. **Submit only if maintainer asks.**

### Deferred: Content buffer race condition (#12)

Only affects concurrent sessions, which are disabled by default. **Submit only if maintainer asks.**

### Deferred: Triple-indexing (#10)

Memory waste but less impactful than #8 and #9. **Submit after the higher-priority performance PRs are merged.**

### Deferred: SECURITY.md accuracy (#14)

The maintainer should update their own security docs after fixes land. Offer the corrections but don't lead with "your docs are wrong." **Mention in the summary issue.**

### Deferred: Test coverage (#17)

Include tests alongside each fix PR rather than as a standalone "your tests are inadequate" PR.

### Deferred: Housekeeping (#18, #19, #21)

CONTRIBUTING.md, dependency cleanup, and dead code removal. Combine into one "chore" PR if the maintainer is receptive. **Not worth submitting as a first contribution.**

---

## Pre-Submission Checklist

Before submitting any PR:

- [ ] **Opened summary issue** and received positive signal from maintainer
- [ ] **Expression evaluator:** Tested replacement parser against all Bases documentation examples and real-world expression patterns
- [ ] **Index performance:** Benchmarked on 500, 1000, and 5000 note vaults with actual latency measurements
- [ ] **Worker memory:** Verified whether workers are instantiated eagerly or lazily; adjusted memory claims accordingly
- [ ] **Each PR:** Includes tests, passes `npm run build && npm run lint && npm test`
- [ ] **Each PR:** Has a clear, concise description with before/after and no inflammatory language
- [ ] **No breaking changes** to existing user workflows without discussion

---

## Effort Summary

| PR | Items | Effort |
|----|-------|--------|
| Expression evaluator sandbox | #2 | M (~4-5h) |
| Index performance | #8 | L (~6-8h) |
| Remove dead workers | #9 | M (~3-4h) |
| TLS hardening bundle | #5, #6, #20 | S (~2-3h) |
| CI quality gates | #15, #16 | S (~2h) |
| **Total** | **5 PRs** | **~18-22 hours** |

This is less than half the original 40-50 hour estimate because we've cut the noise and focused on what actually matters.
