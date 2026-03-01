# Coding Conventions

**Analysis Date:** 2026-02-28

## Naming Patterns

**Files:**
- kebab-case for filenames: `mcp-server.ts`, `obsidian-api.ts`, `input-validator.ts`
- Feature-grouped files in subdirectories: `src/security/`, `src/tools/`, `src/utils/`, `src/validation/`, `src/types/`
- Test files co-located with source: `*.test.ts` or `*.spec.ts` (configuration maps both patterns)

**Functions & Methods:**
- camelCase for all function names: `getFile()`, `createFile()`, `validateOperation()`, `setDebugMode()`
- Async functions prefixed with async keyword: `async getActiveFile()`, `async validateOperation()`
- Private methods use underscore prefix: `_console`, accessed via static methods
- Getter methods: `getFile()`, `getPort()`, `getServerInfo()`, `getApp()`

**Variables & Constants:**
- camelCase for variables: `obsidianApp`, `connectionPool`, `mcpServer`, `debugEnabled`
- PascalCase for class names: `ObsidianAPI`, `MCPHttpServer`, `VaultSecurityManager`, `InputValidator`
- UPPER_SNAKE_CASE for constants: `DEFAULT_SETTINGS`, `DEFAULT_VALIDATION_CONFIG`, `MAX_LOG_ENTRIES`
- Enum values: `OperationType.READ`, `OperationType.CREATE` (PascalCase members in UPPER_CASE)

**Interfaces & Types:**
- PascalCase with I prefix optional: `MCPPluginSettings`, `ValidationConfig`, `SecuritySettings` (no I prefix used)
- Descriptive names indicating purpose: `VaultAdapterWithBasePath`, `ConnectionPoolStatsResponse`, `NullResponse`
- Generic types with angle brackets: `SemanticResponse<T = unknown>`, `Map<string, Validator[]>`

## Code Style

**Formatting:**
- TypeScript strict mode enabled: `strict: true` in tsconfig.json
- 2-space indentation (observed in all files)
- No enforced line length limit (modern approach)
- Module resolution: Node.js module resolution strategy configured

**Linting:**
- ESLint with typescript-eslint plugin
- Config file: `eslint.config.mts` (flat config format)
- Obsidian plugin-specific rules: `eslint-plugin-obsidianmd` with `recommended` preset
- Rule: Sentence case for UI text (auto-fixable): `"obsidianmd/ui/sentence-case": ["error", { allowAutoFix: true }]`
- Deprecation warnings disabled for MCP SDK deprecated Server class usage (files: `src/mcp-server.ts`, `src/utils/mcp-server-pool.ts`)
- Dependency checking disabled in `package.json` for build tools

**Comment Style:**
- JSDoc style for public methods and exports with descriptions
- Example from `src/validation/input-validator.ts`:
  ```typescript
  /**
   * Input Validation Framework
   *
   * Provides comprehensive input validation for all MCP operations to prevent:
   * - Memory exhaustion (file size limits)
   * - ReDoS attacks (regex validation)
   * - DoS attacks (batch operation limits)
   * - Path traversal (path safety checks)
   */
  ```
- Inline comments for complex logic or decisions: `// Always log errors`, `// Lazy initialize certificate manager only when needed`
- Comments explaining non-obvious interface purposes: `/** Minimal plugin interface for MCPHttpServer. Includes fields from... */`

## Import Organization

**Order:**
1. Node.js built-in modules: `import { randomBytes } from 'crypto'`
2. Third-party dependencies: `import express from 'express'`, `import { App, Plugin } from 'obsidian'`
3. Relative imports from project: `import { Debug } from './utils/debug'`, `import { ObsidianAPI } from '../utils/obsidian-api'`
4. Type-only imports when needed: `import type { CallToolResult } from '@modelcontextprotocol/sdk/types.js'`

**Path Aliases:**
- No path aliases configured; relative imports used throughout
- Imports use explicit paths: `../utils/debug`, `./security/index`
- Deep imports allowed: `@modelcontextprotocol/sdk/server/index.js`

**Barrel Files:**
- Used in security module: `src/security/index.ts` re-exports `SecureObsidianAPI`, `VaultSecurityManager`, `SecurityError`
- Pattern: Consolidates related security-related exports

## Error Handling

**Patterns:**
- Custom error classes extending Error: `class SecurityError extends Error`, `class ValidationException extends Error`
- Structured error info passed in constructors: `new SecurityError(message, code)`, `new ValidationException(field, message, code)`
- Error objects include code property for classification: `error.code` (e.g., 'PERMISSION_DENIED', 'PATH_TRAVERSAL')
- Errors thrown with descriptive messages including context: `throw new SecurityError(\`Operation '${operation.type}' is not permitted\`, 'PERMISSION_DENIED')`

**Try-catch Usage:**
- Try-catch blocks around complex operations: file reading, vault access, path validation
- Promise.resolve() idiom used for async guarantee: `await Promise.resolve()` ensures async behavior for callers expecting promise rejection
- Transformed errors to match expected API format: Converting plugin errors to HTTP-compatible errors
- Error logging always happens: `Debug.error()` called for all errors, not conditional on debug mode

**Null/Undefined Handling:**
- Optional chaining used: `plugin?.settings?.httpsEnabled`, `cache?.frontmatter`
- Explicit null checks: `if (!file) { throw new Error('...') }`
- Default values in object spread: `{ ...DEFAULT_SETTINGS, ...config }`

## Logging

**Framework:** console (via Debug utility class wrapper)

**Patterns:**
- Centralized logging through `Debug` class in `src/utils/debug.ts`
- Debug logging controlled by `Debug.setDebugMode(enabled)` toggle
- Four log levels: `log()`, `error()`, `warn()`, `info()`
- Module-scoped loggers: `Debug.createLogger(moduleName)` returns DebugLogger interface
- Error logging always enabled (not gated by debug flag)
- Prefixed output: `[MCP]` prefix for main logs, `[ModuleName]` for module-specific logs
- Emoji indicators in logs: 🔐 for security, 🔒 for read-only mode, 🔓 for unlocked
- Example: `Debug.log('🔐 VaultSecurityManager firewall')`, `Debug.error(\`[MCP] ERROR: ${message}\`)`

## Comments

**When to Comment:**
- Comment non-obvious decision points: `// Only initialize certificate manager if HTTPS is enabled`
- Comment security-critical code: `// Preserve exact error types and messages from HTTP implementation`
- Comment workarounds and explanations of limitations: `// MCP SDK's Server class is deprecated...`
- Comment interface purposes explaining what fields come from where
- Do NOT comment obvious code: self-documenting function names and variable names

**JSDoc/TSDoc:**
- Used for public APIs and exports
- Documents purpose, parameters, return type, and exceptions
- Example from `src/validation/input-validator.ts`:
  ```typescript
  /**
   * Main input validator class
   */
  export class InputValidator {
    /**
     * Initialize validators for different operation types
     */
    private initializeValidators(): void { ... }
  ```

## Function Design

**Size Guidelines:**
- Methods range from 10-100 lines
- Single responsibility per method
- Complex logic broken into private helper methods
- Example: `validateOperation()` method delegates to permission check, path validation, and logging

**Parameters:**
- Typed parameters with explicit types: `path: string`, `operation: VaultOperation`
- Optional settings passed as objects: `config?: ObsidianConfig`, `settings?: Partial<SecuritySettings>`
- Spread operator for config merging: `{ ...DEFAULT_SETTINGS, ...config }`
- Default parameters when appropriate: `constructor(app: App, config?: ObsidianConfig, plugin?: ObsidianAPIPluginRef)`

**Return Values:**
- Promise<T> for async operations: `Promise<ObsidianFile>`, `Promise<ValidatedOperation>`
- Structured return types for complex results: `ValidationResult { valid: boolean, errors?: ValidationError[] }`
- Void for side-effect operations: `saveData()`, `cleanup()`
- Enums for operation classification: Returns `OperationType` enum values

## Module Design

**Exports:**
- Named exports preferred: `export class ObsidianAPI { }`, `export interface ValidationConfig { }`
- Default export for main plugin class: `export default class ObsidianMCPPlugin extends Plugin`
- Interface exports alongside class exports for dependency injection
- Barrel files for grouped functionality: `src/security/index.ts` exports security-related classes

**Barrel Files:**
- Used selectively in organized modules (security module has barrel)
- Re-exports from subdirectories reduce import path depth
- Pattern: `export { SecurityError } from './error'; export { VaultSecurityManager } from './vault-security-manager';`

**File Organization by Responsibility:**
- `src/main.ts`: Plugin lifecycle and settings management
- `src/mcp-server.ts`: MCP protocol and HTTP server
- `src/utils/obsidian-api.ts`: Obsidian vault abstraction
- `src/security/`: Security validation and enforcement
- `src/validation/`: Input validation
- `src/tools/`: MCP tool implementations
- `src/types/`: TypeScript interfaces and types

## Architecture Principles

**SOLID Compliance:**
- Single Responsibility: `ObsidianAPI` handles only vault operations, `MCPHttpServer` handles only HTTP/MCP protocol
- Dependency Inversion: Classes depend on interfaces (`IObsidianAPI`, validators implement `Validator` interface)
- Liskov Substitution: `SecureObsidianAPI` is drop-in replacement for `ObsidianAPI`
- Interface Segregation: Separate interfaces for vault operations, search, workspace access

**Abstract Layer Pattern:**
```typescript
// Stable interface
interface ObsidianAPI {
  getFile(path: string): Promise<ObsidianFileResponse>;
  listFiles(directory?: string): Promise<string[]>;
}

// Implementations can change without affecting consumers
class ObsidianAPI implements interface { ... }
class SecureObsidianAPI extends ObsidianAPI { ... }
```

---

*Convention analysis: 2026-02-28*
