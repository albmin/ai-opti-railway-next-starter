---
paths:
  - "src/**/*.{ts,tsx}"
  - "scripts/**/*.ts"
  - "*.ts"
  - "bunfig.toml"
  - "tsconfig.json"
  - "biome.json"
---
# Type checks and testing (detail)

Moved from the root CLAUDE.md. The loop itself (`bun run lint && npx tsc --noEmit`, then `bun test`) stays in CLAUDE.md.

## Self-Correction Workflow

### Why this matters for AI development:
- **Type errors are precise**: `Type 'string | undefined' is not assignable to type 'string'` tells you exactly what's wrong
- **Catches bugs before runtime**: No need to run the app to find issues
- **Strict settings catch real bugs**:
  - `noUncheckedIndexedAccess`: Array access returns `T | undefined`, forcing null checks
  - `exactOptionalPropertyTypes`: Stricter optional property handling
  - `verbatimModuleSyntax`: Explicit type imports required

### Reading error output:
Errors include file path, line, and column: `src/app/page.tsx:15:3`
- Navigate directly to the problem
- The error message describes what's wrong
- Fix and re-run until all checks pass

## Testing

Tests are executable specifications and provide precise feedback for AI-generated code.

**Run tests after implementing features:**
```bash
bun test
```

**Why tests matter for AI development:**
- Test failures tell you exactly what's broken: test name, file:line, expected vs actual
- Tests define "done"—write them first when possible
- Fast execution (~10x faster than Jest) enables frequent runs
- Coverage reports (80% threshold) show gaps

**Test file conventions:**
- Feature slices: place tests in `tests/` subfolder (e.g., `src/features/projects/tests/service.test.ts`)
- Shared utilities: place tests next to source (e.g., `format.ts` → `format.test.ts`)
- Use `describe` and `it` blocks from `bun:test`
- React components: use `@testing-library/react` with `render`, `screen`, `userEvent`
- Mocked env: tests preload `test-env.ts` (dummy `DATABASE_URL` / `BETTER_AUTH_*`) so importing the
  DB/auth modules never throws. DB-touching tests mock the repository or `@/core/database/client`.

**Self-correction with tests:**
1. Write test defining expected behavior
2. Implement the feature
3. Run `bun test`
4. If test fails, read the diff (expected vs actual)
5. Fix and re-run until green
