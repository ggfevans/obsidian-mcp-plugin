# Architecture

**Analysis Date:** 2026-02-28

## Pattern Overview

**Overall:** Three-layer MCP HTTP server with semantic operation routing

**Key Characteristics:**
- Obsidian plugin architecture layered over Express HTTP server
- MCP protocol compliance with optional concurrent session support
- Semantic router pattern consolidating operations into 5 main verbs (vault, view, graph, dataview, system)
- Security layer via SecureObsidianAPI wrapping direct Obsidian vault access
- Presentation facade with formatters converting API responses to Markdown

## Layers

**Plugin Lifecycle Layer:**
- Purpose: Manage Obsidian plugin lifecycle, settings, and server initialization
- Location: `src/main.ts`
- Contains: Plugin class extending Obsidian Plugin, settings management, vault monitoring
- Depends on: MCPHttpServer, MCPIgnoreManager, settings/configuration
- Used by: Obsidian runtime

**HTTP/MCP Server Layer:**
- Purpose: Handle HTTP requests and MCP protocol compliance
- Location: `src/mcp-server.ts`
- Contains: MCPHttpServer class managing Express app, port management, connection pooling
- Depends on: ObsidianAPI, SemanticRouter, tool definitions, session/connection management
- Used by: External MCP clients via HTTP transport

**Semantic Routing Layer:**
- Purpose: Route tool calls to operations and manage workflow state
- Location: `src/semantic/router.ts`
- Contains: SemanticRouter class handling operation dispatch, state tokens, workflow guidance
- Depends on: ObsidianAPI, specialized tools (graph, dataview), fragment retrieval, validation
- Used by: MCP server's tool handlers, semantic-tools factories

**Presentation Layer (Formatters):**
- Purpose: Convert API responses to human-readable Markdown output
- Location: `src/formatters/` directory
- Contains: Specialized formatters for vault, view, graph, dataview, system operations
- Depends on: Response types and normalization
- Used by: semantic-tools handler to format final output

**Data Access Layer:**
- Purpose: Abstract vault access and provide typed API for operations
- Location: `src/utils/obsidian-api.ts`
- Contains: ObsidianAPI class with file, search, and vault operations
- Depends on: Obsidian App, SearchFacade, InputValidator, BasesAPI
- Used by: SecureObsidianAPI (security wrapper), SemanticRouter, individual tools

**Security Layer:**
- Purpose: Enforce access control and path validation
- Location: `src/security/` directory
- Contains: SecureObsidianAPI (wraps ObsidianAPI), VaultSecurityManager, PathValidator, MCPIgnoreManager
- Depends on: ObsidianAPI, input validation
- Used by: MCPHttpServer during initialization

**Tool Execution Layer:**
- Purpose: Implement specific MCP tools as semantic operations
- Location: `src/tools/` directory
- Contains: semantic-tools.ts (factory), dataview-tool, graph-search tools, window-edit
- Depends on: ObsidianAPI, SemanticRouter, formatters
- Used by: MCP server's CallToolRequest handler

## Data Flow

**Request Processing:**

1. External MCP client sends CallToolRequest (JSON-RPC) over HTTP
2. MCPHttpServer.setupRoutes() receives request on `/mcp` endpoint
3. StreamableHTTPServerTransport parses JSON-RPC and triggers CallToolRequestSchema handler
4. Handler extracts tool name and arguments
5. createSemanticTools() locates matching tool from semantic-tools array
6. Tool.handler(obsidianAPI, args) executes with SecureObsidianAPI
7. Handler internally routes to SemanticRouter for complex operations or calls ObsidianAPI directly
8. Response formatted via appropriate formatter in src/formatters/
9. formatResponse() dispatcher routes to specific formatter based on tool.action
10. Final Markdown output returned as MCPTextContent or MCPImageContent
11. Response serialized as JSON-RPC result and sent back to client

**Concurrent Session Flow (if enabled):**

1. SessionManager tracks active sessions with timeout and eviction
2. ConnectionPool queues incoming requests with session affinity
3. MCPServerPool maintains pool of isolated MCPServer instances (one per max connection)
4. Each server has independent handlers and tool execution context
5. Request processed through pool with session context preservation
6. Worker threads via semantic-worker.ts offload heavy compute from main thread

**State Management:**

- StateTokenManager (`src/semantic/state-tokens.ts`) maintains workflow tokens (e.g., "last_search_result", "current_file")
- Tokens persist across request/response cycle to enable stateful workflows
- SemanticRouter checks token conditions for suggested actions
- Response includes workflow hints recommending next operations

## Key Abstractions

**ObsidianAPI:**
- Purpose: Unified interface to vault operations (file I/O, search, metadata)
- Examples: `src/utils/obsidian-api.ts`
- Pattern: Methods return typed responses (ObsidianFile, SearchResult, etc.)
- Features: Pagination, image processing, fragment retrieval, input validation

**SecureObsidianAPI:**
- Purpose: Security-aware wrapper around ObsidianAPI
- Examples: `src/security/secure-obsidian-api.ts`
- Pattern: Extends ObsidianAPI, intercepts all operations with VaultSecurityManager
- Features: Read-only mode preset, path validation, .mcpignore filtering

**SemanticRouter:**
- Purpose: Stateful operation router with workflow guidance
- Examples: `src/semantic/router.ts`
- Pattern: Routes generic tool parameters to specific operation implementations
- Features: State token tracking, response formatting, workflow suggestions, efficiency hints

**SemanticTool:**
- Purpose: MCP tool descriptor with handler implementation
- Examples: Created by createSemanticTool() in `src/tools/semantic-tools.ts`
- Pattern: name → description, inputSchema → handler function
- Features: JSON Schema input validation, response formatting via dispatcher

**SearchFacade:**
- Purpose: Unified search interface with multiple strategies
- Examples: `src/utils/search-facade.ts`
- Pattern: Delegates to SearchCore, fuzzy matching, or advanced search based on query type
- Features: Fragment retrieval, scoring, contextual results

## Entry Points

**Plugin Initialization:**
- Location: `src/main.ts` ObsidianMCPPlugin.onload()
- Triggers: User enables plugin in Obsidian, Obsidian loads plugin manifest
- Responsibilities:
  - Load settings from storage
  - Initialize MCPIgnoreManager for path exclusions
  - Create MCPHttpServer instance
  - Register commands and UI components
  - Start HTTP/HTTPS server on configured port

**HTTP Request Entry:**
- Location: `src/mcp-server.ts` MCPHttpServer.setupRoutes()
- Triggers: External client sends HTTP POST to /mcp endpoint
- Responsibilities:
  - Parse JSON-RPC request
  - Route to MCP protocol handler
  - Authenticate via API key if enabled
  - Execute tool or resource request
  - Return formatted JSON-RPC response

**Tool Execution Entry:**
- Location: `src/tools/semantic-tools.ts` createSemanticTools()
- Triggers: MCP CallToolRequest arrives with tool name
- Responsibilities:
  - Locate semantic tool from registry
  - Call tool.handler(api, args)
  - Format response via formatResponse()
  - Return MCPToolResult with content and error state

## Error Handling

**Strategy:** Layered error transformation with user-friendly recovery hints

**Patterns:**

- **Validation Errors:** InputValidator throws ValidationException with code, message, and suggestion
  - Example: `src/validation/input-validator.ts` FileSizeValidator
  - Caught by tool handler, returned as error content in MCPToolResult

- **Security Errors:** SecureObsidianAPI throws SecurityError from path validation
  - Example: `src/security/path-validator.ts` SecurePathValidator
  - Caught by handler, logged, converted to user-facing message

- **Obsidian API Errors:** ObsidianAPI maps vault operation failures to VaultError
  - Example: File not found → 404 equivalent with path information
  - Tool handler wraps in error response with recovery hints

- **MCP Protocol Errors:** MCPHttpServer catches handler exceptions
  - Lines 300-328 in `src/mcp-server.ts` show error catching
  - Returns CallToolResult with isError=true and error message

- **Async Error Propagation:** Handlers use try-catch with Debug.error() logging
  - Example: `src/mcp-server.ts` line 318-319
  - Prevents unhandled promise rejections from crashing server

## Cross-Cutting Concerns

**Logging:** Debug utility (`src/utils/debug.ts`)
- Configured via settings.debugLogging
- Prefixed with emoji indicators (✅, ⚠️, ❌, 🔧, etc.)
- Used throughout layers for initialization, operation, and error tracking

**Validation:** InputValidator (`src/validation/input-validator.ts`)
- Applied at ObsidianAPI method entry points
- Checks: file size, path safety, regex complexity, batch limits, content length
- Configurable via settings.validation

**Authentication:** API key mechanism (`src/main.ts` lines 82, 36-37)
- Generated on first load and stored in settings
- Checked in MCPHttpServer middleware if dangerouslyDisableAuth=false
- Transmitted via Authorization header

**Resource Limiting:** ResponseLimiter (`src/utils/response-limiter.ts`)
- Paginates large file lists and search results
- Configurable response sizes via response-limits.json
- Prevents overwhelming client with huge responses

**Caching:** Not explicitly implemented in core layers
- SearchCore maintains in-memory cache during session
- Fragment index (AdaptiveTextIndex, ProximityFragmentIndex) caches chunk positions
- No persistent cross-session caching

---

*Architecture analysis: 2026-02-28*
