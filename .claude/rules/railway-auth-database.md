---
paths:
  - "src/core/auth/**"
  - "src/core/database/**"
  - "src/core/config/**"
  - "src/features/auth/**"
  - "src/app/**"
  - "src/proxy.ts"
  - "drizzle/**"
  - "drizzle.config.ts"
  - "scripts/**"
  - "Dockerfile"
  - ".dockerignore"
  - "railway.json"
  - "next.config.ts"
  - ".env.example"
---
# Database, Auth & Deployment (Railway)

This template runs as a long-lived container on **Railway** with **Better Auth** (self-hosted) and a
**Railway-managed Postgres**. There is no external auth provider — users, sessions, and accounts live
in your own database.

**Key files:**
- `src/core/config/env.ts` - Validated env vars via lazy getters (importing never throws; the Dockerfile passes build-only placeholders for modules that construct a client at import)
- `src/core/database/schema.ts` - App tables; re-exports the Better Auth tables
- `src/core/database/auth-schema.ts` - Better Auth tables (`user`, `session`, `account`, `verification`)
- `src/core/database/client.ts` - Drizzle + postgres-js client (pooled for a persistent container)
- `src/core/auth/server.ts` - Better Auth server instance (email+password, Drizzle adapter, `nextCookies`)
- `src/core/auth/client.ts` - Better Auth browser client (`useSession`, `signIn`, `signOut`)
- `src/app/api/auth/[...all]/route.ts` - Better Auth catch-all handler (`toNextJsHandler`)
- `src/proxy.ts` - Next.js 16 proxy: optimistic cookie gate for `/dashboard` (replaces middleware.ts)
- `src/features/auth/` - Shared auth actions (`signOut`) and hooks (`useUser`)
- `scripts/migrate.ts` - Programmatic Drizzle migrator (Railway `preDeployCommand`)
- `Dockerfile`, `.dockerignore`, `railway.json`, `next.config.ts` (`output: "standalone"`) - build & deploy config

**Auth patterns:**

1. **Server-side session**: `await auth.api.getSession({ headers: await headers() })` in layouts,
   server actions, and route handlers. Returns `{ user, session } | null`.

2. **Cookies in server actions** are set automatically by the `nextCookies()` plugin (MUST be the LAST
   plugin in the array). Sign-in/sign-up use `auth.api.signInEmail` / `auth.api.signUpEmail`.

3. **Client session**: `useSession()` from `@/core/auth/client`, wrapped by `useUser()` in
   `src/features/auth/hooks.ts`.

4. **User ids are `text`** (Better Auth default), not uuid. Foreign keys to users (e.g.
   `projects.ownerId`) are `text` referencing `user.id`.

5. **Server Actions with `useActionState`** (React 19): actions take `(prevState, formData)`.

6. **Auth route groups**: `(auth)` and `(dashboard)` layouts handle redirects. Check auth in the
   layout, not each page. The proxy is only an optimistic cookie check.

**Deployment (Railway):**

1. **Build**: Railway auto-detects the root `Dockerfile` (`build.builder: "DOCKERFILE"` in
   `railway.json`). Multi-stage Bun build → Next.js standalone → runs `bun server.js` bound to `0.0.0.0:$PORT`.

2. **Database**: add a Postgres service, then add a Reference Variable on the app service:
   `DATABASE_URL=${{Postgres.DATABASE_URL}}` (private networking via `*.railway.internal`). The
   persistent container uses a real connection pool — no transaction pooler / `prepare:false`.

3. **Migrations on deploy**: `railway.json` sets `deploy.preDeployCommand: "bun scripts/migrate.ts"`
   (invoked directly — the runtime image's package.json is Next's minimal standalone one). It runs the
   programmatic migrator (drizzle-orm only — no drizzle-kit in the runtime image) before new traffic
   shifts. Always `bun run db:generate` and commit new migrations. Locally use `bun run db:migrate:deploy`.

4. **Healthcheck**: `deploy.healthcheckPath: "/api/health"` (always-200 endpoint).

5. **Required env**: `DATABASE_URL`, `BETTER_AUTH_SECRET` (`openssl rand -base64 32`), `BETTER_AUTH_URL`
   (the public service domain). See `.env.example`.

**Local Docker parity:**
```bash
docker build -t app .
docker run -p 3000:3000 \
  -e DATABASE_URL=postgresql://... \
  -e BETTER_AUTH_SECRET=$(openssl rand -base64 32) \
  -e BETTER_AUTH_URL=http://localhost:3000 \
  app
```
