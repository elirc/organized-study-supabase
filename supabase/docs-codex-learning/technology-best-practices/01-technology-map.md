# Technology Map

## pnpm Workspaces And Turbo

**Role in This Project:** Organizes apps, packages, blocks, and e2e projects; delegates build/test/dev tasks.

**Where It Appears:** `package.json:8-43`, `package.json:66-78`, `pnpm-workspace.yaml:1-5`, `turbo.jsonc:5-27`.

**Why It Matters:** You need it to run the right slice without accidentally running the entire monorepo.

**What to Study First:** `package.json`, `apps/studio/package.json`, `pnpm-workspace.yaml`.

**Related Technologies:** Next.js app scripts, Vitest, TypeScript, Turbo task graph.

**Learning Priority:** High, because all local workflow starts here.

## TypeScript

**Role in This Project:** Models entities, API variables, SQL execution contracts, React props, and tests.

**Where It Appears:** `apps/studio/data/table-editor/table-editor-types.ts`, `apps/studio/data/sql/execute-sql-query.ts`, `apps/studio/types`.

**Why It Matters:** Type guards and `SafeSqlFragment` reduce runtime mistakes in database-heavy UI.

**What to Study First:** `apps/studio/data/table-editor/table-editor-types.ts:19-96`, `apps/studio/data/sql/execute-sql-query.ts:28-44`.

**Related Technologies:** pg-meta, React props, React Query generics.

**Learning Priority:** High.

## React And Next.js

**Role in This Project:** Studio UI, routing, page layouts, global provider shell, API routes.

**Where It Appears:** `apps/studio/pages/_app.tsx`, `apps/studio/pages/project/[ref]/editor/[id].tsx`, `apps/studio/pages/api`.

**Why It Matters:** Routes and providers decide how features enter the app.

**What to Study First:** `apps/studio/pages/_app.tsx:171-250`, `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`.

**Related Technologies:** React Query, Valtio, Next API routes.

**Learning Priority:** High.

## TanStack React Query

**Role in This Project:** Server-state cache for project data, table metadata, rows, mutations, and invalidation.

**Where It Appears:** `apps/studio/data/**`.

**Why It Matters:** Most "why did the UI not update?" bugs are query key or invalidation bugs.

**What to Study First:** `apps/studio/data/table-editor/table-editor-query.ts:43-76`, `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94`.

**Related Technologies:** openapi-fetch, pg-meta SQL, Valtio.

**Learning Priority:** High.

## Valtio

**Role in This Project:** Interactive UI state for editor side panels, grid state, selected rows, operation queue.

**Where It Appears:** `apps/studio/state/table-editor.tsx`, `apps/studio/state/table-editor-table.tsx`.

**Why It Matters:** It separates UI workflow state from server-fetched data.

**What to Study First:** `apps/studio/state/table-editor.tsx:75-118`, `apps/studio/state/table-editor-table.tsx:20-206`.

**Related Technologies:** React components, local storage persistence.

**Learning Priority:** High.

## openapi-fetch And API Routes

**Role in This Project:** Typed platform API calls and local Next.js API endpoints.

**Where It Appears:** `apps/studio/data/fetchers.ts`, `apps/studio/pages/api`.

**Why It Matters:** It is the boundary between UI data hooks and backend/platform services.

**What to Study First:** `apps/studio/data/fetchers.ts:30-143`, `apps/studio/lib/api/apiWrapper.ts:27-57`.

**Related Technologies:** Auth, request IDs, error handling.

**Learning Priority:** High.

## pg-meta And SQL

**Role in This Project:** Builds and executes database metadata and row SQL.

**Where It Appears:** `packages/pg-meta`, `apps/studio/data/sql/execute-sql-query.ts`, `apps/studio/data/table-rows`.

**Why It Matters:** Studio is a Postgres dashboard; SQL safety and query cost are core product concerns.

**What to Study First:** `apps/studio/data/sql/execute-sql-query.ts:51-195`, `apps/studio/data/table-rows/table-rows-query.ts:118-198`.

**Related Technologies:** SafeSql, React Query, API routes.

**Learning Priority:** High.

## Vitest

**Role in This Project:** Unit and component tests for Studio utilities, hooks, API helpers, and UI behavior.

**Where It Appears:** `apps/studio/vitest.config.ts`, `apps/studio/**/*.test.ts`, `apps/studio/tests`.

**Why It Matters:** Tests document contracts and catch regressions in risky helpers.

**What to Study First:** `apps/studio/vitest.config.ts:12-49`, `apps/studio/data/table-rows/table-rows-query.test.ts:5-38`.

**Related Technologies:** React Testing Library, jsdom, module mocking.

**Learning Priority:** High.

