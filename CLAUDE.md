# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Next.js 16 SaaS starter tuned for AI-assisted development: Bun, strict TypeScript, Biome, Better Auth
(self-hosted, sessions in Postgres), Drizzle ORM, deployed as a Docker container on Railway with managed
Postgres. Features live in vertical slices under `src/features/`.

## How the instructions are organized

- This file is loaded every session: commands, layout, code style, and rules that apply everywhere.
- `.claude/rules/*.md` hold area-specific detail. Each has a `paths:` list and loads only when you read or
  edit a matching file (see the index below). They are part of these instructions, not optional reading.
- `docs/agents/*.md` hold reference that is not tied to file paths. Read the file when the index says so.
- `.claude/agents/`, `.claude/commands/`, `.claude/skills/` and `.claude/settings.json` are separate
  (subagents, slash commands, the orchestrate skill, permissions).

| When you work on | Loads or must be read |
|------------------|-----------------------|
| Any TS/TSX, tests, `bunfig.toml`, `tsconfig.json`, `biome.json` | `.claude/rules/testing-and-type-checks.md` (strict-TS rationale, error output, test conventions, mocked env) |
| `src/features/**`, `src/core/database/schema.ts` | `.claude/rules/feature-slices.md` (file responsibilities, new-feature steps, repository/service/error/index patterns) |
| Auth, database, env config, `src/app/**`, `src/proxy.ts`, migrations, Dockerfile, `railway.json` | `.claude/rules/railway-auth-database.md` (key files, auth patterns, Railway deploy, Docker parity) |
| `src/components/**`, `src/app/**/*.tsx`, `components.json` | `.claude/rules/ui-components.md` (adding shadcn/ui components, component locations) |
| `/orchestrate`, the autonomous-owner prompt, permissions baseline | `docs/agents/ai-workflow-toolkit.md` |

## Commands

```bash
bun run dev          # Start development server
bun run build        # Production build (includes type checking)
bun run lint         # Check for lint/format errors (Biome)
bun run lint:fix     # Auto-fix lint/format issues
bun run format       # Format all files
npx tsc --noEmit     # Type check only (fast, no build)
bun test             # Run tests with coverage
bun test --watch     # Watch mode for TDD
```

## Database Commands

```bash
bun run db:generate       # Generate migrations from schema changes
bun run db:migrate        # Apply migrations with drizzle-kit (local/dev)
bun run db:migrate:deploy # Apply migrations via the programmatic migrator (Railway preDeployCommand)
bun run db:push           # Push schema directly (dev only)
bun run db:studio         # Open Drizzle Studio GUI
```

Always `bun run db:generate` and commit new migrations.

## Self-Correction Workflow

This project uses strict TypeScript and Biome to create a feedback loop for AI-generated code:

1. **Write code** → 2. **Run checks** → 3. **Read errors** → 4. **Fix issues** → 5. **Repeat until clean**

### After writing or modifying code, always run:
```bash
bun run lint && npx tsc --noEmit
```

**Run tests after implementing features:**
```bash
bun test
```

Tests define "done" (write them first when possible); coverage threshold is 80% (lines and functions).
Feature-slice tests go in the slice's `tests/` subfolder; shared-utility tests sit next to the source.
Full detail: `.claude/rules/testing-and-type-checks.md`.

## Tech Stack

- Next.js 16 with App Router
- React 19
- TypeScript (strict mode)
- Tailwind CSS 4
- Biome for linting and formatting
- shadcn/ui for components
- Bun test runner with React Testing Library
- Better Auth (self-hosted email + password; sessions in Postgres)
- Drizzle ORM (type-safe database access)
- Railway (container hosting + managed Postgres)
- Docker (multi-stage build; Next.js standalone output)

## Layout

```
src/app/           # App Router: (auth) login/register, (dashboard), api/{auth,health,projects}
src/core/          # auth (Better Auth), config (env), database (Drizzle), logging (Pino), api (errors)
src/features/      # vertical slices: auth, projects
src/shared/        # cross-feature schemas and utils
src/components/    # app components; ui/ = shadcn primitives
src/lib/utils.ts   # cn() helper
src/proxy.ts       # Next.js 16 proxy (optimistic /dashboard cookie gate)
scripts/migrate.ts # programmatic migrator (Railway preDeployCommand)
drizzle/           # generated migrations
```

## Vertical Slice Architecture

Features are organized as self-contained vertical slices in `src/features/`. Each slice owns its entire stack: data model, validation, database operations, business logic, and errors.

### Feature Structure

```
src/features/{feature}/
├── models.ts      # Drizzle types (re-export from core/database/schema)
├── schemas.ts     # Zod validation schemas (API contracts)
├── repository.ts  # Database queries (isolated, no business logic)
├── service.ts     # Business logic (orchestrates repository + validation + logging)
├── errors.ts      # Custom error classes (explicit failure modes)
├── index.ts       # Public API (controls what other code can import)
└── tests/         # All tests for this feature
    ├── schemas.test.ts
    ├── errors.test.ts
    └── service.test.ts
```

Service calls repository, never the db directly; other code imports a feature only through its `index.ts`
(repository stays internal). Patterns and new-feature steps: `.claude/rules/feature-slices.md`.

## Code Style

- 2-space indentation, 100 char line width, double quotes
- Use named exports (default exports only for Next.js pages/layouts/config files)
- Use `type` imports/exports for type-only references
- Use `const` over `let` when possible
- Path aliases: `@/*`, `@/core/*`, `@/features/*`, `@/shared/*` map to `./src/*`

## Rules That Will Fail Checks

**Errors (must fix):**
- Unused imports, variables, or parameters
- Using `==` instead of `===`
- Using `let` when value never changes (use `const`)
- Missing `type` keyword on type-only imports/exports
- Using `dangerouslySetInnerHTML` or `eval()`
- Missing braces on if/else statements

**Warnings (should fix):**
- Using `console.log` (remove or use structured logger; CLI scripts use `process.stdout.write`)
- Using `any` type (add proper types)
- Default exports in non-Next.js files (use named exports)
- Using `.forEach()` (use `for...of` loop instead)
- Overly complex functions

## Logging

Use `getLogger("domain.component")` and the `action_state` message pattern:
```typescript
const logger = getLogger("communities.service");
logger.info({ communityId }, "community.create_started");
logger.info({ communityId }, "community.create_completed");
logger.error({ communityId, error }, "community.create_failed");
```
States: `_started`, `_completed`, `_failed`. This makes logs grep-able and traceable. Logs are JSON on
stdout — Railway ingests them directly.

## Zod v4

Import from `zod/v4`, not `zod`:
```typescript
import { z } from "zod/v4";
```
`z.record` requires two args: `z.record(z.string(), z.unknown())` not `z.record(z.unknown())`.

## AI Workflow Toolkit

`/orchestrate <describe the work>` runs the pre-installed **agentic-workflow** skill
(`.claude/skills/orchestrate/`, agents `.claude/agents/aw-*.md`). `.claude/settings.json` is the shared
permission baseline. Details, source bundle and the autonomous-owner prompt: `docs/agents/ai-workflow-toolkit.md`.

## Keeping this file small

- New lessons go into the matching `.claude/rules/` file (add or widen its `paths:`) or a `docs/agents/`
  file, not here. Add a row to the index above when you create one.
- Keep this file under ~200 lines and ~10k chars. Always-loaded total (this file + any rule without
  `paths:`) stays well under Claude Code's 40k-char warning.
- Rule frontmatter: only `paths:` is read; quote each glob and check it matches files with `git ls-files`.
