# Codebase Structure

**Analysis Date:** 2026-02-28

## Directory Layout

```
obsidian-mcp-plugin/
├── src/                        # TypeScript source code
│   ├── main.ts                 # Plugin entry point and lifecycle
│   ├── mcp-server.ts           # HTTP/MCP server implementation
│   ├── node-mcp-server.ts      # Node.js environment MCP server
│   ├── browser-mcp-server.ts   # Browser environment MCP server
│   ├── version.ts              # Version information
│   ├── config/                 # Configuration files
│   │   ├── workflows.json      # Workflow routing configuration
│   │   ├── workflow-schema.json # Workflow schema definition
│   │   └── response-limits.json # Pagination and size limits
│   ├── formatters/             # Response formatting layer
│   │   ├── index.ts            # Formatter dispatcher and normalization
│   │   ├── vault.ts            # File operation formatters
│   │   ├── view.ts             # View/window formatters
│   │   ├── search.ts           # Search result formatters
│   │   ├── graph.ts            # Graph traversal formatters
│   │   ├── dataview.ts         # Dataview and Bases formatters
│   │   ├── system.ts           # System info and edit formatters
│   │   └── utils.ts            # Formatting utility functions
│   ├── indexing/               # Fragment and semantic indexing
│   │   ├── fragment-retriever.ts   # Universal fragment retriever
│   │   ├── semantic-chunk-index.ts # Semantic chunking for large files
│   │   ├── proximity-index.ts      # Proximity-based fragment index
│   │   └── adaptive-index.ts       # Adaptive indexing strategy
│   ├── semantic/               # Semantic routing and workflow
│   │   ├── router.ts           # SemanticRouter operation dispatcher
│   │   └── state-tokens.ts     # Workflow state token management
│   ├── security/               # Security layer
│   │   ├── index.ts            # Security exports barrel
│   │   ├── secure-obsidian-api.ts  # Wrapped API with access control
│   │   ├── vault-security-manager.ts # Security rules and enforcement
│   │   ├── path-validator.ts   # Path validation and sanitization
│   │   └── mcp-ignore-manager.ts   # .mcpignore file parsing
│   ├── tools/                  # MCP tool implementations
│   │   ├── semantic-tools.ts   # Tool factory and registry
│   │   ├── dataview-tool.ts    # Dataview query execution
│   │   ├── graph-search.ts     # Graph traversal core
│   │   ├── graph-search-tool.ts    # Graph search wrapper
│   │   ├── graph-search-traversal.ts # Advanced graph traversal
│   │   ├── graph-tag-tool.ts   # Tag-based graph analysis
│   │   ├── graph-search-tag-traversal.ts # Combined tag/graph traversal
│   │   ├── window-edit.ts      # Editor window operations
│   │   └── fetch.ts            # Web fetch tool
│   ├── types/                  # TypeScript type definitions
│   │   ├── obsidian.ts         # Obsidian API types
│   │   ├── semantic.ts         # Semantic operation types
│   │   ├── fragment.ts         # Fragment and indexing types
│   │   ├── bases.ts            # Bases integration types
│   │   └── bases-yaml.ts       # Bases YAML configuration types
│   ├── utils/                  # Utility modules
│   │   ├── obsidian-api.ts     # Core vault API abstraction
│   │   ├── secure-obsidian-api.ts (duplicate, see security/)
│   │   ├── search-facade.ts    # Unified search interface
│   │   ├── search-core.ts      # Search implementation
│   │   ├── advanced-search.ts  # Advanced search operators
│   │   ├── fuzzy-match.ts      # Fuzzy matching utility
│   │   ├── file-reader.ts      # File reading with fragment support
│   │   ├── content-handler.ts  # Content processing
│   │   ├── content-buffer.ts   # Buffering for large content
│   │   ├── image-handler.ts    # Image processing and encoding
│   │   ├── response-limiter.ts # Pagination and size limiting
│   │   ├── bases-api.ts        # Bases (database) integration
│   │   ├── bases-reference.ts  # Bases function/property references
│   │   ├── graph-traversal.ts  # Graph navigation utilities
│   │   ├── expression-evaluator.ts # Expression evaluation
│   │   ├── formula-engine.ts   # Formula computation
│   │   ├── certificate-manager.ts  # TLS certificate handling
│   │   ├── connection-pool.ts  # Connection pooling for concurrency
│   │   ├── session-manager.ts  # Session lifecycle management
│   │   ├── mcp-server-pool.ts  # Pool of MCP server instances
│   │   ├── worker-manager.ts   # Web worker coordination
│   │   ├── plugin-detector.ts  # Obsidian plugin detection
│   │   ├── debug.ts            # Debug logging utility
│   │   └── __tests__/          # Utility unit tests
│   │       └── response-limiter.test.ts
│   ├── validation/             # Input validation layer
│   │   └── input-validator.ts  # Multi-strategy validator
│   ├── workers/                # Web worker implementations
│   │   └── semantic-worker.ts  # Offloaded semantic operations
│   └── main-*.ts               # Alternative entry points
│       ├── main-simple.ts      # Minimal configuration variant
│       └── main-complex.ts     # Full-featured variant
├── tests/                      # Test files
│   ├── security/               # Security-focused tests
│   ├── validation/             # Validation tests
│   └── __mocks__/              # Jest mock fixtures
├── docs/                       # Documentation
│   ├── adr/                    # Architecture Decision Records
│   └── tools/                  # Tool-specific documentation
├── .planning/codebase/         # Planning and analysis documents
├── manifest.json               # Obsidian plugin manifest
├── package.json                # Node dependencies and scripts
├── tsconfig.json               # TypeScript configuration
├── esbuild.config.mjs          # Build configuration
├── sync-version.mjs            # Version synchronization script
└── build-worker.js             # Worker bundle build script
```

## Directory Purposes

**src/:**
- Purpose: All TypeScript source code
- Contains: Plugin code, utilities, tools, formatters, types
- Key files: `main.ts` (entry), `mcp-server.ts` (HTTP layer), `semantic/router.ts` (dispatch)

**src/config/:**
- Purpose: Static configuration files for operations and response limits
- Contains: JSON schemas and configuration data
- Key files: `workflows.json` (operation routing), `response-limits.json` (pagination)

**src/formatters/:**
- Purpose: Convert raw API responses to Markdown output for AI consumption
- Contains: Operation-specific formatters (vault, view, graph, dataview, system)
- Key files: `index.ts` (dispatcher), `vault.ts`, `graph.ts`, `dataview.ts`

**src/indexing/:**
- Purpose: Fragment-level semantic analysis and retrieval
- Contains: Chunking strategies, proximity analysis, adaptive indexing
- Key files: `fragment-retriever.ts` (universal retriever), semantic/proximity/adaptive index classes

**src/semantic/:**
- Purpose: Workflow routing and state management for multi-step operations
- Contains: SemanticRouter for operation dispatch, StateTokenManager for workflow state
- Key files: `router.ts` (core router), `state-tokens.ts` (workflow state)

**src/security/:**
- Purpose: Access control, path validation, and .mcpignore enforcement
- Contains: SecureObsidianAPI wrapper, security manager, path validator
- Key files: `secure-obsidian-api.ts`, `vault-security-manager.ts`, `path-validator.ts`

**src/tools/:**
- Purpose: MCP tool implementations (vault, view, graph, dataview, system operations)
- Contains: Tool factories, dataview query handler, graph traversal tools, edit operations
- Key files: `semantic-tools.ts` (registry), `dataview-tool.ts`, `graph-search.ts`

**src/types/:**
- Purpose: Centralized TypeScript type definitions
- Contains: Obsidian API types, semantic types, fragment types, Bases types
- Key files: `obsidian.ts` (Obsidian types), `semantic.ts` (operation types), `fragment.ts`

**src/utils/:**
- Purpose: Reusable utility and abstraction layers
- Contains: Core ObsidianAPI, search facade, image handling, connection pooling
- Key files: `obsidian-api.ts` (core API), `search-facade.ts` (search), `connection-pool.ts`

**src/validation/:**
- Purpose: Input validation with configurable rules
- Contains: FileSizeValidator, PathSafetyValidator, RegexValidator, etc.
- Key files: `input-validator.ts` (composite validator)

**src/workers/:**
- Purpose: Web worker thread implementations for offloaded compute
- Contains: Semantic worker for heavy operations
- Key files: `semantic-worker.ts`

**tests/:**
- Purpose: Test files for validation and security
- Contains: Security-focused and validation-focused test suites
- Key files: Tests mirroring src/ structure

**docs/:**
- Purpose: Project documentation and decision records
- Contains: Architecture Decision Records (ADR), tool documentation
- Key files: Architecture and design decisions

## Key File Locations

**Entry Points:**
- `src/main.ts`: Plugin lifecycle management (onload, onunload, settings)
- `src/mcp-server.ts`: HTTP/MCP server, route handling, tool dispatch

**Configuration:**
- `manifest.json`: Obsidian plugin metadata (id, version, name)
- `package.json`: Dependencies and npm scripts
- `tsconfig.json`: TypeScript compiler options
- `src/config/workflows.json`: Workflow routing configuration

**Core Logic:**
- `src/utils/obsidian-api.ts`: Unified vault API abstraction (file I/O, search, metadata)
- `src/semantic/router.ts`: Operation routing and workflow state management
- `src/security/secure-obsidian-api.ts`: Security-wrapped API with access control
- `src/tools/semantic-tools.ts`: MCP tool factory and registry

**Testing:**
- `src/utils/__tests__/response-limiter.test.ts`: Response limiter tests
- `tests/security/`: Security-related tests
- `tests/validation/`: Input validation tests
- `tests/__mocks__/`: Jest mock fixtures

**Presentation:**
- `src/formatters/index.ts`: Response dispatcher routing to specific formatters
- `src/formatters/vault.ts`: File operation response formatting
- `src/formatters/graph.ts`: Graph traversal response formatting
- `src/formatters/dataview.ts`: Dataview and Bases response formatting

## Naming Conventions

**Files:**
- `*.ts`: TypeScript implementation
- `*.json`: Static configuration (workflows, response limits)
- `*-tool.ts`: Specific tool implementation (dataview-tool, graph-tag-tool)
- `*-manager.ts`: Lifecycle/resource manager (session-manager, certificate-manager)
- `*-pool.ts`: Resource pooling (connection-pool, mcp-server-pool)
- `*-search.ts`: Search implementation variants (search-core, advanced-search)

**Directories:**
- `src/`: TypeScript source
- `src/[feature]/`: Feature-specific modules (security, tools, formatters)
- `__tests__/`: Test files co-located or grouped
- `.planning/codebase/`: Analysis documents

**Classes/Interfaces:**
- `[Name]API`: API abstraction (ObsidianAPI, SecureObsidianAPI, BasesAPI)
- `[Name]Manager`: Resource/lifecycle manager (SessionManager, CertificateManager)
- `[Name]Tool`: MCP tool (DataviewTool, GraphSearchTool)
- `[Name]Router`: Operation router (SemanticRouter)
- `[Name]Validator`: Validator implementation (InputValidator, PathSafetyValidator)

**Functions:**
- `format[Name]`: Formatter function (formatFileList, formatGraphTraverse)
- `is[Name]`: Predicate function (isImageFile, isDataviewToolAvailable)
- `create[Name]`: Factory function (createSemanticTools)
- `get[Name]`: Getter function (getVersion, getOperationDescription)

## Where to Add New Code

**New Feature (e.g., new tool operation):**
- Core tool implementation: `src/tools/[operation-name].ts`
- Response formatter: `src/formatters/[domain].ts` (update dispatcher in index.ts)
- Types: `src/types/[domain].ts` if needed
- Tests: `tests/[domain]/[operation].test.ts`
- Register tool: Add to `createSemanticTools()` in `src/tools/semantic-tools.ts`

**New Component/Module:**
- Implementation: `src/utils/[name].ts` (if utility) or `src/[feature]/[name].ts` (if domain-specific)
- Types: `src/types/[domain].ts` or co-located
- Tests: `src/[feature]/__tests__/[name].test.ts` or `tests/[feature]/[name].test.ts`
- Export: Barrel export from domain index if applicable

**Utilities (helpers, shared logic):**
- Shared helpers: `src/utils/[name].ts`
- Validation rules: New validator class in `src/validation/input-validator.ts`
- Formatter utilities: `src/formatters/utils.ts`
- Type utilities: `src/types/[domain].ts`

**New API Integration:**
- Integration module: `src/utils/[service-name]-api.ts` (e.g., bases-api.ts)
- Types: `src/types/[service-name].ts` (e.g., bases.ts, bases-yaml.ts)
- Tool wrapper if MCP-exposed: `src/tools/[service-name]-tool.ts`

**Security/Validation:**
- New validator: Add class to `src/validation/input-validator.ts`
- New security rule: Extend `VaultSecurityManager` in `src/security/vault-security-manager.ts`
- Path validation: Extend `SecurePathValidator` in `src/security/path-validator.ts`

## Special Directories

**src/config/:**
- Purpose: Static configuration data (not environment variables)
- Generated: No
- Committed: Yes
- Contents: workflows.json (routing), response-limits.json (pagination), schema definitions

**.planning/codebase/:**
- Purpose: GSD codebase analysis documents
- Generated: Yes (by gsd:map-codebase command)
- Committed: Yes
- Contents: ARCHITECTURE.md, STRUCTURE.md, CONVENTIONS.md, TESTING.md, STACK.md, INTEGRATIONS.md, CONCERNS.md

**node_modules/:**
- Purpose: Installed dependencies
- Generated: Yes (npm install)
- Committed: No (.gitignore)

**dist/ (after build):**
- Purpose: Compiled JavaScript output
- Generated: Yes (npm run build via esbuild)
- Committed: No (GitHub releases contain built artifacts)

---

*Structure analysis: 2026-02-28*
