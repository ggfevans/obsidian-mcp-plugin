# Testing Patterns

**Analysis Date:** 2026-02-28

## Test Framework

**Runner:**
- Jest 30.2.0
- Config: `jest.config.js` (ts-jest preset)
- TypeScript support via ts-jest transformer

**Assertion Library:**
- Jest built-in matchers (expect API)

**Run Commands:**
```bash
npm test              # Run all tests (invokes: node --no-warnings node_modules/.bin/jest)
npm run lint          # Run ESLint
npm run lint:fix      # Run ESLint with auto-fix
npm run build         # Build project (TypeScript check, worker build, esbuild)
```

**Test Discovery:**
- Test roots: `<rootDir>/src`, `<rootDir>/tests`
- Patterns matched: `**/__tests__/**/*.ts`, `**/?(*.)+(spec|test).ts`
- Example file: `tests/mcp-server.test.ts`, `tests/validation/input-validator.test.ts`

## Test File Organization

**Location:**
- Tests co-located with source code or in dedicated `tests/` directory
- Subdirectories mirror source structure: `tests/security/`, `tests/validation/`
- Mocks in: `tests/__mocks__/`

**Naming:**
- `.test.ts` suffix: `mcp-server.test.ts`, `read-only-mode.test.ts`
- `.spec.ts` suffix also recognized but not used in this codebase
- Underscore separation from name: `patch-operations.test.ts`, `graph-search-traversal.test.ts`

**Structure:**
```
tests/
├── __mocks__/
│   └── obsidian.ts
├── security/
│   ├── path-validator.test.ts
│   └── vault-security-manager.test.ts
├── validation/
│   └── input-validator.test.ts
├── setup.ts
├── dataview-integration.test.ts
├── mcp-server.test.ts
├── patch-operations.test.ts
└── ... more tests
```

## Test Structure

**Suite Organization:**
```typescript
describe('MCPHttpServer', () => {
  let mockApp: App;

  beforeEach(() => {
    mockApp = new App();
    mockApp.vault = {
      ...mockApp.vault,
      adapter: {
        basePath: '/mock/vault/path'
      }
    } as any;
  });

  test('should create server instance', () => {
    const server = new MCPHttpServer(mockApp, 3001);
    expect(server).toBeInstanceOf(MCPHttpServer);
    expect(server.getPort()).toBe(3001);
  });
});
```

**Patterns:**
- Setup: `beforeEach(() => { ... })` - Run before each test
- Teardown: Not extensively used (no `afterEach` blocks observed); Jest cleanup handles most
- Assertions: Standard Jest expect syntax

**Describe Block Nesting:**
```typescript
describe('InputValidator', () => {
  describe('File Creation Validation', () => {
    it('should accept valid file creation params', () => { ... });
    it('should reject file with size exceeding limit', () => { ... });
  });

  describe('File Update Validation', () => {
    it('should accept valid file update', () => { ... });
  });
});
```

## Mocking

**Framework:** Jest mocks via `jest.mock()` and `jest.fn()`

**Patterns:**

**Module Mocking:**
```typescript
jest.mock('fs', () => ({
  existsSync: jest.fn(() => false),
  mkdirSync: jest.fn(),
  readFileSync: jest.fn(),
  writeFileSync: jest.fn()
}));
```

**Obsidian API Mocking:**
```typescript
jest.mock('obsidian', () => ({
  normalizePath: jest.fn((p: string) => p.replace(/\\/g, '/'))
}));
```

**Test Doubles:**
Obsidian is mocked at the test file level. Dedicated mock module in `tests/__mocks__/obsidian.ts` provides:
- `App` class with vault/workspace access
- `Vault` class with file operations
- `Workspace` class with active file tracking
- `Plugin` base class lifecycle methods
- `Setting` class for plugin settings UI

Mock implementation example:
```typescript
export class App {
  vault: Vault;
  workspace: Workspace;

  constructor() {
    this.vault = new Vault();
    this.workspace = new Workspace();
  }
}

export class Vault {
  getName(): string { return 'test-vault'; }
  getAbstractFileByPath(path: string): any { return null; }
  async read(file: any): Promise<string> { return 'test content'; }
}
```

**What to Mock:**
- External dependencies (fs, obsidian module)
- Network calls (Express, HTTP server creation)
- Plugin references and Obsidian App instances
- File system operations

**What NOT to Mock:**
- Business logic (validation, security checks) — test actual implementation
- Type definitions and interfaces
- Local utility functions that are part of the feature

## Fixtures and Factories

**Test Data:**
Test data typically inlined in test blocks for clarity:

```typescript
const result = validator.validate('file.create', {
  path: 'notes/test.md',
  content: 'Hello world'
});
```

**Large/Reusable Fixtures:**
Created in beforeEach when needed across multiple tests:
```typescript
beforeEach(() => {
  mockApp = {
    vault: {
      adapter: {
        basePath: '/test/vault'
      }
    }
  } as any;
});
```

**Location:**
- Fixtures defined inline in test files (no separate factory modules observed)
- Setup in `beforeEach()` blocks
- Setup file: `tests/setup.ts` - Handles global test environment setup (performance mock)

## Coverage

**Requirements:** None enforced (no coverage thresholds in jest.config.js)

**View Coverage:**
```bash
npm test -- --coverage        # Generate coverage report
```

**Coverage Configuration (jest.config.js):**
```javascript
collectCoverageFrom: [
  'src/**/*.ts',
  '!src/**/*.d.ts',
  '!src/main.ts' // Exclude main plugin entry point
]
coverageDirectory: 'coverage',
coverageReporters: ['text', 'lcov', 'html']
```

**Coverage Gaps Observed:**
- Main plugin entry point excluded (`src/main.ts`) due to Obsidian plugin lifecycle complexity
- Type definition files excluded (`.d.ts`)
- Integration tests sparse (network operations require complex mocking)

## Test Types

**Unit Tests:**
- Scope: Individual functions and classes in isolation
- Approach: Mock all external dependencies, test behavior with various inputs
- Example: `tests/validation/input-validator.test.ts` tests each validator class in isolation
- Coverage: Happy path, error cases, edge cases
- Timeout: 10000ms (configured in jest.config.js)

**Integration Tests:**
- Scope: Multiple components working together with mocked Obsidian
- Approach: Set up realistic scenarios with mock App/Vault/Workspace
- Example: `tests/read-only-mode.test.ts` tests security manager with mocked plugin settings
- Coverage: Permission checks, security validation, file operations workflow

**E2E Tests:**
- Framework: Not used in this codebase
- Rationale: Obsidian plugin testing requires running Obsidian itself; BRAT tool used for beta testing instead

**Component Tests:**
Not distinct category; integration tests serve this purpose for vault operations.

## Common Patterns

**Async Testing:**
Jest handles async automatically with async/await:

```typescript
test('should accept valid batch combine', async () => {
  const result = validator.validate('batch.combine', {
    paths: ['file1.md', 'file2.md'],
    path: 'output.md'
  });
  expect(result.valid).toBe(true);
});
```

Promise rejection testing:
```typescript
test('SecureObsidianAPI blocks write operations', async () => {
  const writeOperations = [
    () => secureAPI.createFile('test.md', 'content'),
    () => secureAPI.deleteFile('test.md')
  ];

  for (const operation of writeOperations) {
    await expect(operation()).rejects.toThrow(SecurityError);
  }
});
```

**Error Testing:**
```typescript
it('should reject file with size exceeding limit', () => {
  const largeContent = 'a'.repeat(11 * 1024 * 1024); // 11MB
  const result = validator.validate('file.create', {
    path: 'notes/test.md',
    content: largeContent
  });

  expect(result.valid).toBe(false);
  expect(result.errors).toBeDefined();
  expect(result.errors![0].code).toBe('FILE_SIZE_EXCEEDED');
});
```

**Boundary Testing:**
Testing at limits and just over:
```typescript
it('should reject excessively long query', () => {
  const longQuery = 'a'.repeat(1001); // Just over 1000 limit
  const result = validator.validate('search.query', { query: longQuery });

  expect(result.valid).toBe(false);
  expect(result.errors!.some(e => e.code === 'QUERY_TOO_LONG')).toBe(true);
});
```

**Security Testing Pattern:**
```typescript
test('read-only mode setting is protected by security architecture', () => {
  const readOnlySettings = VaultSecurityManager.presets.readOnly();

  expect(readOnlySettings.permissions?.create).toBe(false);
  expect(readOnlySettings.permissions?.update).toBe(false);
  expect(readOnlySettings.permissions?.delete).toBe(false);
  expect(readOnlySettings.permissions?.read).toBe(true);
});
```

## Test Environment

**Environment:**
- Node.js environment: `testEnvironment: 'node'` in jest.config.js
- Browser globals mocked where needed (no jsdom)

**Global Setup:**
```typescript
// tests/setup.ts
if (!global.performance) {
  global.performance = {
    now: () => Date.now(),
  } as any;
}
```

**Module Name Mapping:**
```javascript
moduleNameMapper: {
  '^obsidian$': '<rootDir>/tests/__mocks__/obsidian.ts'
}
```

## Known Testing Limitations

1. **Server Network Tests Incomplete:** MCPHttpServer instantiation tested, but actual server start/stop requires complex mocking of Express and network interfaces
2. **File System Operations:** Mocked to prevent real file system access in tests
3. **Plugin Lifecycle:** Main.ts not directly tested due to Obsidian plugin complexity
4. **Real Obsidian Testing:** Beta testing via BRAT tool used for real Obsidian environment validation

## Best Practices Observed

1. **Clear Test Names:** Descriptive test names start with "should": `should reject path with traversal attempt`
2. **Arrange-Act-Assert:** Tests follow clear structure with setup, action, assertion phases
3. **One Assertion Focus:** Each test typically focuses on one behavior (some have multiple related assertions for context)
4. **Isolation:** beforeEach creates fresh mocks for each test, preventing cross-test contamination
5. **Error Code Validation:** Tests verify specific error codes, not just error existence
6. **Security-First:** Security tests verify both positive and negative cases (blocked operations)
7. **Boundary Testing:** Input validation tests systematically check limits and edge cases

---

*Testing analysis: 2026-02-28*
