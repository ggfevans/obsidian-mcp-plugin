# Codebase Concerns

**Analysis Date:** 2026-02-28

## Tech Debt

**Unimplemented Server Restart:**
- Issue: The restart-mcp-server command is defined but has no implementation
- Files: `src/main-complex.ts` (lines 34-41)
- Impact: Users can invoke the command but it does nothing, creating expectation of functionality
- Fix approach: Implement the restart logic by calling `stopMCPServer()` then `startMCPServer()`

**Passphrase-Protected Certificate Keys:**
- Issue: Certificate manager accepts passphrase parameter but doesn't use it
- Files: `src/utils/certificate-manager.ts` (line 190)
- Impact: Cannot load passphrase-protected private keys; workaround is to use unprotected keys
- Fix approach: Implement passphrase handling using node-forge's decryption utilities for encrypted PEM keys

**Hardcoded Configuration in Semantic Router:**
- Issue: Config is loaded from `getDefaultConfig()` rather than Obsidian plugin settings
- Files: `src/semantic/router.ts` (lines 81-84)
- Impact: Workflow configuration is fixed at runtime and cannot be customized by users
- Fix approach: Load configuration from plugin settings or a `.mcp-config.yml` file in the vault root

## Known Bugs

**Session Memory Cleanup Race Condition:**
- Symptoms: After 1+ hour of idle time, session memory accumulates; closing a session may not clean up associated MCP server
- Files: `src/utils/session-manager.ts`, `src/utils/mcp-server-pool.ts` (lines 85-87)
- Trigger: Long-running sessions that hit the 1-hour timeout while requests are still pending
- Workaround: Manually restart the plugin or delete old sessions via DELETE /mcp with Mcp-Session-Id header

**Event Listener Leak in Connection Pool:**
- Symptoms: Memory grows over time during sustained load; event listeners registered via `on()` are not removed
- Files: `src/utils/connection-pool.ts` (lines 61-67)
- Trigger: High frequency of submitRequest/completeRequest cycles (>100 requests/minute)
- Fix approach: Implement listener cleanup in `completeRequest()` using `this.removeAllListeners(\`response:\${requestId}\`)`

**Missing Error Handling in Worker Fallback:**
- Symptoms: When worker fails, fallback to main thread may silently fail without response
- Files: `src/utils/connection-pool.ts` (lines 162-193)
- Trigger: Worker thread crash during heavy graph search operations
- Fix approach: Add timeout and explicit error callback after fallback emit

## Security Considerations

**API Key Generation Uses Deprecated Randomness Source:**
- Risk: `randomBytes()` may be predictable in some node configurations if entropy pool is low
- Files: `src/main.ts` (line 296)
- Current mitigation: Keys are 64 bytes (512 bits), making brute force infeasible
- Recommendations:
  - Add entropy validation on plugin load
  - Consider using system entropy pool explicitly: `require('crypto').randomBytes()` with error handling for ENOENT

**Path Traversal Protection Relies on Obsidian API Validation:**
- Risk: If Obsidian vault adapter has bugs, paths could escape vault boundaries
- Files: `src/security/path-validator.ts`, `src/security/vault-security-manager.ts`
- Current mitigation: Multiple layers of validation (strict path parsing, whitelist/blacklist support)
- Recommendations:
  - Add integration tests with symlinked directories
  - Test traversal attempts: `../../../etc/passwd`, `....//....//etc`, `..\..\..\..`

**Certificate Auto-Generation Defaults to Self-Signed:**
- Risk: Self-signed certificates lack chain validation, vulnerable to MITM in dev environments
- Files: `src/utils/certificate-manager.ts` (lines 70-75)
- Current mitigation: Users can provide custom certificates; rejectUnauthorized defaults to false for development
- Recommendations:
  - Add warning when using self-signed certificates
  - Require explicit opt-in to disable certificate validation
  - Generate with extended validation period (review line 209-214 in main.ts)

**API Key Visible in Settings UI:**
- Risk: Secret API key displayed in plaintext in settings panel
- Files: `src/main.ts` (lines 880-896)
- Current mitigation: Input is disabled (read-only) and has copy button
- Recommendations:
  - Mask key display (show first 8 and last 4 chars only)
  - Add "Reveal" toggle requiring explicit action
  - Consider moving to localStorage instead of plugin data

**Session IDs Not Cryptographically Unique:**
- Risk: Session IDs use `randomUUID()` which is sufficient but not validated for collision
- Files: `src/mcp-server.ts` (line 680, 704, 744)
- Current mitigation: UUID4 has astronomical collision probability
- Recommendations: Track session ID creation to detect accidental reuse

## Performance Bottlenecks

**Semantic Router Has 2151 Lines of Code:**
- Problem: Single file handles all semantic operations; complex method dispatch logic
- Files: `src/semantic/router.ts` (lines 1-2151)
- Cause: Monolithic operation handler with 72+ try-catch blocks and conditional branching
- Improvement path:
  1. Extract operation handlers into separate classes (VaultOperations, GraphOperations, etc.)
  2. Create router factory pattern for dynamic handler registration
  3. Target: Reduce to <500 lines with delegation to specialized modules

**Response Limiting Uses Inline JSON Stringification:**
- Problem: Large search results are stringified 2-3 times to estimate tokens
- Files: `src/utils/response-limiter.ts` (lines 133-134, 160-161, 188-189)
- Cause: Token estimation calls JSON.stringify on each item independently
- Improvement path:
  - Pre-calculate token counts during search indexing
  - Use streaming JSON writer instead of full serialization
  - Cache size estimates for repeated queries

**Graph Search Operations Block on Large Vaults:**
- Problem: Graph traversal is synchronous and can take 500ms+ on vaults with >5000 files
- Files: `src/tools/graph-search.ts`, `src/utils/graph-traversal.ts`
- Cause: Full graph materialization before filtering
- Improvement path:
  - Implement lazy graph evaluation
  - Add depth-first search with early termination
  - Use connection pool workers (already implemented but underutilized)

**Fragment Retriever Does Not Cache Results:**
- Problem: Identical file fragments requested twice are re-parsed
- Files: `src/indexing/fragment-retriever.ts`
- Cause: Each call independently parses file content
- Improvement path: Implement LRU cache with vault change detection

## Fragile Areas

**Main Plugin Lifecycle (1714 lines):**
- Files: `src/main.ts`
- Why fragile:
  - Intertwined settings management, server lifecycle, and UI rendering
  - Tight coupling between MCPHttpServer and plugin state
  - Port conflict detection mixes async operations with setting updates
- Safe modification:
  - Changes to settings must be wrapped in saveSettings() calls
  - Server restart must go through stopMCPServer → startMCPServer sequence
  - UI updates must use plugin's reactivity system (addSetting, onload/onunload)
- Test coverage: Only 1 test file exists (`response-limiter.test.ts`); main.ts has no tests

**MCP Server Transport Management (1077 lines):**
- Files: `src/mcp-server.ts`
- Why fragile:
  - Complex session/transport mapping with multiple code paths (concurrent vs non-concurrent)
  - Transport lifecycle tightly coupled to request handling
  - Error recovery paths have duplicate logic
- Safe modification:
  - Never modify transport assignment without understanding both concurrent and single-session modes
  - Transport cleanup MUST happen in error handlers
  - Session ID propagation must flow through entire request cycle
- Test coverage: No tests for transport management

**Concurrent Session Pool (410 lines):**
- Files: `src/utils/mcp-server-pool.ts`
- Why fragile:
  - Eviction policy uses simple timestamp; no LRU tie-breaking
  - Server creation side effects (tool/resource registration) not isolated
  - Event emitter listeners never explicitly removed
- Safe modification:
  - Changes to eviction logic need to account for active requests
  - Tool handler registration should use dependency injection
  - Test with sustained >100 session load
- Test coverage: No tests

**Session Manager + Connection Pool Integration:**
- Files: `src/utils/session-manager.ts`, `src/utils/connection-pool.ts`
- Why fragile:
  - Both independently track timeouts; can diverge on error
  - No distributed transaction pattern for session cleanup
  - Worker thread errors silently fall back without notification
- Safe modification:
  - Changes to session timeout must be synchronized with connection pool
  - Test error scenarios: worker crash, network drop, concurrent cleanup
- Test coverage: No tests

## Test Coverage Gaps

**Core Server Logic Untested:**
- What's not tested: Session management, transport lifecycle, concurrent request handling, error recovery
- Files: `src/mcp-server.ts`, `src/utils/session-manager.ts`, `src/utils/connection-pool.ts`
- Risk: Bugs in session/transport management are caught only in production
- Priority: **High** - Affects API stability and data consistency

**Semantic Router Operations Untested:**
- What's not tested: All 72+ operation handlers, parameter validation, error responses
- Files: `src/semantic/router.ts`
- Risk: Operation-specific bugs discovered only by end users
- Priority: **High** - Core functionality of the plugin

**Security & Input Validation Untested:**
- What's not tested: Path traversal attacks, input bounds, malformed requests
- Files: `src/validation/input-validator.ts`, `src/security/path-validator.ts`
- Risk: Security vulnerabilities may be exploitable in production
- Priority: **Critical** - Security issue

**Graph Operations Untested:**
- What's not tested: Graph search correctness, cycle detection, large graph performance
- Files: `src/tools/graph-search.ts`, `src/utils/graph-traversal.ts`
- Risk: Graph queries may return incorrect results silently
- Priority: **Medium** - Affects feature correctness

**Integration Tests Missing:**
- What's not tested: Full request/response cycle, plugin lifecycle (load/unload), multi-session scenarios
- Current test coverage: 1 file with response limiter tests only
- Risk: Breaking changes not caught until integration
- Priority: **High** - Catch regressions early

## Scaling Limits

**Session Pool Fixed at 32 Servers:**
- Current capacity: 32 concurrent MCP server instances
- Limit: Memory grows ~5MB per session; at 32 sessions = ~160MB baseline (beyond Obsidian plugin baseline)
- Scaling path:
  - Implement server eviction by request count, not just idle time
  - Add configurable maxServers via plugin settings
  - Monitor memory per session and implement adaptive limits

**Connection Pool Queue Size Hardcoded:**
- Current capacity: 100 queued requests maximum
- Limit: Requests beyond 100 are rejected with "Request queue is full"
- Scaling path:
  - Make maxQueueSize configurable in settings
  - Implement request prioritization (high/normal/low queues already exist but unused)
  - Add metrics for queue depth to settings UI

**Token Limit Fixed at 20,000:**
- Current capacity: Maximum response size ~80KB (20,000 tokens × 4 bytes/token)
- Limit: Large searches/file reads get truncated without user control
- Scaling path:
  - Make maxTokens configurable per operation
  - Implement streaming responses for large result sets
  - Add pagination metadata to help clients request next page

## Dependencies at Risk

**MCP SDK (^1.25.3):**
- Risk: Minor version updates may introduce breaking changes in StreamableHTTPServerTransport
- Impact: Plugin may fail to connect to clients on major SDK version bumps
- Migration plan:
  - Pin to specific version when stable (1.25.3 → 1.25.x)
  - Add integration tests that verify SDK compatibility
  - Monitor upstream for deprecation warnings

**Express.js (^5.2.1):**
- Risk: Major version 5 may have different middleware API
- Impact: HTTP endpoint handling could break on version jump
- Migration plan:
  - Document middleware assumptions (req/res interfaces)
  - Test with Express 6.x when released
  - Keep pinned to 5.x until confident in compatibility

**Node Forge (^1.3.3):**
- Risk: Certificate generation/parsing could change
- Impact: Auto-generated certificates may be incompatible after update
- Migration plan:
  - Consider migration to native Node.js crypto.X509Certificate API
  - Document certificate format expectations
  - Add validation for certificate compatibility

## Dependency Quality Notes

**Positive:** Modern, well-maintained core dependencies (MCP SDK, Express, Zod)
**Concern:** No security scanning in CI/CD pipeline for vulnerability detection

## Missing Critical Features

**No Rate Limiting:**
- Problem: Malicious clients can flood vault with requests
- Blocks: Production deployment without proxy-level rate limiting
- Implementation: Add request rate limiting per IP/API key in mcp-server.ts

**No Audit Logging:**
- Problem: Cannot track which client made which changes
- Blocks: Using in multi-user vault scenarios
- Implementation: Extend VaultSecurityManager to log all operations to `.mcp-audit.log`

**No Request/Response Logging (Optional):**
- Problem: Debugging client issues requires verbose stderr output
- Blocks: Production troubleshooting
- Implementation: Add optional request logging to mcp-server.ts (gated by debugLogging setting)

**No Metrics Export:**
- Problem: Cannot measure performance, bottlenecks, or error rates
- Blocks: Capacity planning and SLA monitoring
- Implementation: Add Prometheus-style metrics endpoint (`/metrics`)

---

*Concerns audit: 2026-02-28*
