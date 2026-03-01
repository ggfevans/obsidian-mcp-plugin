# Technology Stack

**Analysis Date:** 2026-02-28

## Languages

**Primary:**
- TypeScript 5.9.3 - Full codebase, plugin and MCP server implementation
- JavaScript (Node.js runtime) - Build tools and configuration scripts

**Supported Targets:**
- ES6 compilation target (via tsconfig.json)
- ES2018 esbuild target (for bundled output)
- Node.js 18+ for runtime (Obsidian plugin requirement)

## Runtime

**Environment:**
- Node.js (via Obsidian desktop plugin runtime)
- Desktop-only plugin (marked `isDesktopOnly: true` in manifest)

**Package Manager:**
- npm 10.x (inferred from package-lock.json)
- Lockfile: Present at `package-lock.json`

## Frameworks

**Core:**
- **Obsidian 1.11.4** - Plugin API and vault access
- **@modelcontextprotocol/sdk 1.25.3** - MCP server protocol implementation
- **Express 5.2.1** - HTTP/HTTPS server for REST API and MCP transport

**Build/Dev:**
- **esbuild 0.27.2** - Bundler for plugin code
- **TypeScript 5.9.3** - Compilation and type checking

**Testing:**
- **Jest 30.2.0** - Test runner with ts-jest transformer
- **ts-jest 29.1.1** - TypeScript support for Jest

**Linting:**
- **ESLint 9.39.2** - Code quality
- **typescript-eslint 8.53.0** - TypeScript linting
- **eslint-plugin-obsidianmd 0.1.9** - Obsidian-specific rules

## Key Dependencies

**Critical:**
- **@modelcontextprotocol/sdk 1.25.3** - MCP server protocol; enables AI tools integration via HTTP transport
- **obsidian 1.11.4** - Vault API access; core integration with Obsidian application
- **express 5.2.1** - HTTP/HTTPS server; handles REST API and MCP streaming transport
- **cors 2.8.5** - Cross-origin request handling for HTTP server
- **node-forge 1.3.3** - SSL/TLS certificate generation and management

**Data/Content Processing:**
- **js-yaml 4.1.1** - YAML parsing for Obsidian Bases configuration files
- **turndown 7.2.2** - HTML to Markdown conversion for fetch tool results
- **zod 4.3.5** - Runtime type validation for configuration and inputs
- **minimatch 10.1.1** - Path pattern matching for file filtering and ignore patterns

**Infrastructure:**
- **builtin-modules 5.0.0** - Build-time detection of Node.js built-in modules (esbuild configuration)
- **jiti 2.6.1** - TypeScript loader for dynamic configuration loading
- **tslib 2.8.1** - Runtime utilities for generated TypeScript code

## Configuration

**Environment:**
- Plugin settings stored via Obsidian vault adapter (`.obsidian/plugins/semantic-vault-mcp/`)
- API key auto-generated on first load if not configured
- Configuration includes HTTP/HTTPS, authentication, security, validation settings

**Build:**
- **tsconfig.json** - TypeScript compiler configuration with strict mode enabled
- **esbuild.config.mjs** - ESM-based bundler configuration
- **eslint.config.mts** - Flat config ESLint setup with Obsidian plugin rules
- **jest.config.js** - Jest test configuration with ts-jest transformer
- **sync-version.mjs** - Synchronizes version across package.json, manifest.json, and version.ts

**Version Management:**
- **package.json version: 0.11.12** - Canonical source of truth for version
- **manifest.json** - Auto-synced by sync-version.mjs (do not edit manually)
- **version.ts** - Auto-generated export of version constant

## Platform Requirements

**Development:**
- Node.js 18+ (implicit from Obsidian plugin architecture)
- npm or yarn for package management
- macOS, Windows, or Linux (Obsidian desktop availability)
- Git for version control

**Production (Obsidian):**
- Obsidian 0.15.0+ (minAppVersion in manifest.json)
- Desktop platform only (no mobile support)
- File system adapter for vault storage
- Optional: external MCP clients like Claude Desktop or Continue.dev

**Optional Plugin Dependencies:**
- Dataview plugin for advanced data queries (gracefully degrades if not installed)
- Obsidian Bases for database view operations

## Build Pipeline

**Development:**
```bash
npm run dev          # Watch mode esbuild compilation
npm run build        # Full production build with type checking
npm run lint         # ESLint validation
npm run test         # Jest unit tests
```

**Build Steps (npm run build):**
1. `sync-version.mjs` - Synchronize version to manifest.json
2. `tsc --noEmit --skipLibCheck` - Type checking without emission
3. `node build-worker.js` - Build worker script
4. `esbuild` with production flag - Bundle and minify plugin code

**Output:**
- `main.js` - Bundled plugin code (loaded by Obsidian)
- Certificate files (auto-generated if HTTPS enabled): `.obsidian/plugins/semantic-vault-mcp/certificates/`

## External Integrations

**MCP Protocol:**
- HTTP/HTTPS streaming transport via `StreamableHTTPServerTransport`
- Connects to MCP clients (Claude Desktop, Continue.dev, etc.)

**Obsidian Plugin System:**
- Standard Obsidian plugin lifecycle (onload, onunload)
- Settings tab UI via PluginSettingTab
- File system adapter for vault access

**Optional Cloud/Webhooks:**
- No built-in cloud integrations
- No automatic webhook support
- HTTP/HTTPS server listens on configurable ports (default: 3001 HTTP, 3443 HTTPS)

---

*Stack analysis: 2026-02-28*
