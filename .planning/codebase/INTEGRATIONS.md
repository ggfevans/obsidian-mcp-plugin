# External Integrations

**Analysis Date:** 2026-02-28

## APIs & External Services

**MCP (Model Context Protocol):**
- **Purpose:** AI assistant communication protocol enabling tools and resources
- **SDK:** `@modelcontextprotocol/sdk` v1.25.3
- **Transport:** HTTP/HTTPS streaming via `StreamableHTTPServerTransport`
- **Clients:** Claude Desktop, Claude Code, Continue.dev, any MCP-compatible client

**Web Content Fetching:**
- **Fetch Tool** (`src/tools/fetch.ts`)
  - Fetches and converts web content to Markdown
  - Uses native `globalThis.fetch` (Node.js built-in)
  - Converts HTML to Markdown via Turndown
  - No external API keys required

## Data Storage

**Obsidian Vault (Local Filesystem):**
- **Type:** Local file system via Obsidian FileSystemAdapter
- **Connection:** Direct vault access through Obsidian API
- **Client:** Native Obsidian vault adapter (`TFolder`, `TFile`, etc.)
- **Operations:** Read, write, create, delete files; traverse directory structure

**Obsidian Bases Support:**
- **Type:** Local YAML-based database configuration
- **Location:** `.base` files within vault
- **API:** BasesAPI implementation (`src/utils/bases-api.ts`)
- **Features:** Query bases, apply filters, evaluate expressions, execute formulas
- **No external database required** - all operations on local YAML

**File Storage:**
- **Local filesystem only** - vault directory on user's machine
- **Certificate storage:** `.obsidian/plugins/semantic-vault-mcp/certificates/` (auto-generated if HTTPS enabled)

**Caching:**
- **In-memory caching** for connection pool management
- **Session management** via SessionManager (`src/utils/session-manager.ts`)
- **Response limiting** via ResponseLimiter (`src/utils/response-limiter.ts`)
- **No external cache system (Redis, Memcached, etc.)**

## Authentication & Identity

**API Key Authentication:**
- **Type:** Shared secret bearer token
- **Configuration:** Via plugin settings UI
- **Generation:** Auto-generated on first load using `crypto.randomBytes()`
- **Format:** Random 32-byte hex string
- **Usage:** HTTP header `Authorization: Bearer <API_KEY>`
- **Can be disabled:** Via `dangerouslyDisableAuth` setting (not recommended)

**HTTPS/TLS:**
- **Self-signed certificates:** Auto-generated via node-forge on first HTTPS load
- **Certificate Manager:** `src/utils/certificate-manager.ts`
- **Configuration:** Customizable TLS version (default TLSv1.2)
- **Storage:** Plugin data directory (certificates not committed to git)

**No Third-Party Auth:**
- No OAuth, OpenID Connect, or external identity providers
- No SSO integration
- No cloud-based authentication

## Monitoring & Observability

**Error Tracking:**
- **None built-in** - No external error tracking service (Sentry, etc.)
- **Local Debug Logging:** Via Debug utility (`src/utils/debug.ts`)
- **Console output:** Debug mode via `debugLogging` plugin setting

**Logs:**
- **Console logging** (Obsidian console or Node.js stdout)
- **No persistent logging** to external services
- **Per-connection session logs** via SessionManager
- **Debug flag controls verbosity** - set via plugin settings UI

**Performance Monitoring:**
- **Connection pool stats** - Active/queued connections tracked in memory
- **Server pool stats** - MCP server instance metrics
- **Response limiting** - Tracks and limits concurrent requests
- **No external APM or metrics collection**

## CI/CD & Deployment

**Hosting:**
- **Local only** - Obsidian desktop plugin (not cloud-hosted)
- **User's machine** - Runs as Obsidian plugin process
- **Direct vault access** - No remote servers

**CI Pipeline:**
- **GitHub Actions** - Auto-release workflow on tag creation
- **Release triggers:** Manual via `gh workflow run release.yml`
- **Validation:** Pre-commit linting and tests before build
- **Artifacts:** main.js, manifest.json, styles.css auto-generated

**Version Management:**
- **Release tags:** Format `X.Y.Z` (no 'v' prefix per Obsidian requirement)
- **Beta releases:** Letter suffix (e.g., 0.11.12a, 0.11.12b)
- **Version sync:** sync-version.mjs keeps package.json, manifest.json, version.ts in sync
- **Obsidian Community Plugin Directory:** Submitted via obsidian-releases fork

## Environment Configuration

**Required env vars:**
- **None at runtime** - All configuration via Obsidian plugin settings UI
- **Build-time:** NODE_TLS_REJECT_UNAUTHORIZED (for local HTTPS testing)

**Plugin Settings (stored in vault config):**
- `httpEnabled` - Enable HTTP server (default: true)
- `httpPort` - HTTP listen port (default: 3001)
- `httpsEnabled` - Enable HTTPS server (default: false)
- `httpsPort` - HTTPS listen port (default: 3443)
- `certificateConfig` - TLS certificate settings
- `apiKey` - Bearer token for authentication
- `dangerouslyDisableAuth` - Disable API key requirement (not recommended)
- `readOnlyMode` - Disable vault write operations
- `debugLogging` - Enable verbose console logging
- `enableConcurrentSessions` - Allow multiple concurrent connections
- `maxConcurrentConnections` - Max simultaneous connections (default: 32)
- `validation` - Input validation thresholds (maxFileSize, maxBatchSize, etc.)

**Secrets location:**
- **API Key:** Stored in Obsidian vault config directory (encrypted by Obsidian)
- **Certificates:** Generated and stored in plugin data directory
- **No .env files** - Configuration fully integrated into Obsidian settings

## Webhooks & Callbacks

**Incoming:**
- **HTTP POST endpoints:** `/mcp` - MCP protocol messages (JSON-RPC 2.0)
- **No other webhook endpoints**
- **No external webhook listeners**

**Outgoing:**
- **None** - No outbound webhooks or callbacks to external services
- **Dataview integration:** If Dataview plugin installed, direct plugin-to-plugin API calls (no webhooks)

## Optional Plugin Integrations

**Dataview Plugin:**
- **Purpose:** Advanced query language for vault data
- **Integration:** Optional - gracefully degrades if not installed
- **Check:** Via PluginDetector (`src/utils/plugin-detector.ts`)
- **API:** Direct Dataview plugin API calls (no HTTP/webhooks)
- **Tool:** DataviewTool (`src/tools/dataview-tool.ts`)
- **Operations:** Query, page access, metadata extraction

**Obsidian Graph API:**
- **Purpose:** Traverse file relationships and links
- **Type:** Direct Obsidian API (TFile.links, TFile.path, etc.)
- **No external service** - all computed from vault metadata

## MCP Client Configuration Examples

**Claude Desktop:**
```json
{
  "mcpServers": {
    "obsidian-vault": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:3001/mcp"]
    }
  }
}
```

**With HTTPS and Authentication:**
```json
{
  "mcpServers": {
    "obsidian-vault": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://localhost:3443/mcp",
        "--header",
        "Authorization:Bearer YOUR_API_KEY"
      ],
      "env": {
        "NODE_TLS_REJECT_UNAUTHORIZED": "0"
      }
    }
  }
}
```

## Data Flow & Security

**Vault Access:**
- MCP client connects to local HTTP/HTTPS server
- Server implements Obsidian API abstraction (`src/utils/obsidian-api.ts`)
- All file operations routed through Obsidian vault adapter
- No direct file system access to areas outside vault

**Security Layers:**
- **Input Validation:** InputValidator (`src/validation/input-validator.ts`) enforces size/complexity limits
- **Path Validation:** PathValidator (`src/security/path-validator.ts`) prevents directory traversal
- **Ignore Manager:** MCPIgnoreManager (`src/security/mcp-ignore-manager.ts`) filters excluded paths
- **Read-Only Mode:** Optional setting to disable write operations
- **API Key Authentication:** Required bearer token (can be disabled with warning)
- **HTTPS Support:** Self-signed or custom certificates for encrypted transport

---

*Integration audit: 2026-02-28*
