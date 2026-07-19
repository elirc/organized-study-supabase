# Architectural Cartographer Journal

## First-Pass Mental Model

This is a large pnpm/Turbo monorepo for Supabase. The root workspace includes apps, shared packages, blocks, and e2e tests through `pnpm-workspace.yaml:1-5`. Root scripts delegate to Turbo and app-specific package scripts, with Studio as one major Next.js product surface (`package.json:8-43`, `apps/studio/package.json:6-31`).

The best teaching anchor is Studio's table editor. It behaves like a real database workbench: a route loads a selected database entity, wraps the page in product layout, renders a grid, manages UI state, builds SQL, calls a typed API client, and invalidates cached queries after writes.

## Important Discoveries

- Package manager is pnpm 10.24 with Node >= 22 (`package.json:66-78`).
- The workspace is organized as `apps/*`, `packages/*`, `blocks/*`, and `e2e/*` (`pnpm-workspace.yaml:1-5`).
- Studio uses Next.js Pages Router and a custom `_app` provider tree (`apps/studio/pages/_app.tsx:171-250`).
- Studio's table editor route is `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`.
- Data fetching uses TanStack React Query, for example `useTableEditorQuery` (`apps/studio/data/table-editor/table-editor-query.ts:43-58`) and `useTableRowsQuery` (`apps/studio/data/table-rows/table-rows-query.ts:394-420`).
- Shared UI state uses Valtio in `apps/studio/state/table-editor.tsx:75-118` and per-table state in `apps/studio/state/table-editor-table.tsx:20-52`.
- SQL execution now expects `SafeSqlFragment`; recent commits show an active migration toward safer SQL handling.

## Why These Files Were Chosen

The table editor path is dense but teachable. It touches:

- Next.js route and layout ownership: `apps/studio/pages/project/[ref]/editor/[id].tsx:57-67`
- React component contract: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:30-38`
- Permission and read-only logic: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61`
- Entity typing: `apps/studio/data/table-editor/table-editor-types.ts:19-58`
- SQL query construction: `apps/studio/data/table-rows/table-rows-query.ts:118-198`
- API client and error normalization: `apps/studio/data/fetchers.ts:30-43`, `apps/studio/data/fetchers.ts:150-215`
- Backend API wrapper: `apps/studio/lib/api/apiWrapper.ts:27-57`
- Server-side SQL execution in self-hosted mode: `apps/studio/lib/api/self-hosted/query.ts:20-67`
- Tests: `apps/studio/data/table-rows/table-rows-query.test.ts:5-38`

## Where A Junior Might Get Confused

- The route page is small, but it hides a lot in hooks and providers.
- `selectedTable` is not "just data"; it is a discriminated union with table, view, materialized view, and foreign table shapes.
- Some backend-looking calls live in Next.js API routes under `pages/api`, while others call platform APIs through generated OpenAPI paths.
- Self-hosted and platform modes behave differently, especially auth and connection strings.

## Where A Mid-Level Engineer Should Slow Down

- Query keys and invalidation rules decide whether the UI updates correctly after writes.
- `preflightCheck` intentionally affects execution but not the query key in `apps/studio/data/table-rows/table-rows-query.ts:401-403`.
- Operation queues create transactional semantics across multiple UI edits (`apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`).
- Permission checks determine editability before rendering write controls (`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61`, `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:107-108`).

## Where A Senior Engineer Should Be Skeptical

- Some error handling returns generic 500 responses with raw `error` objects (`apps/studio/lib/api/apiWrapper.ts:54-56`).
- The table grid has comments admitting it needs decomposition (`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:114-117`).
- CSV export has a TODO noting large-table crash risk (`apps/studio/data/table-rows/table-rows-query.ts:200-205`).
- The auth wrapper bypasses auth in self-hosted mode (`apps/studio/hooks/misc/withAuth.tsx:29-32`), which may be acceptable but deserves explicit threat modeling.

## Missing Or Weak Patterns

- No Prisma or TypeORM layer in the inspected Studio path. Database access is mostly pg-meta and generated SQL.
- Validation exists in selected areas through Zod, but not every API route has visible request-body validation.
- Test coverage is broad in count, but the inspected table editor route itself relies more on lower-level utility tests than full route/component integration tests.
- Setup is split across root scripts and app scripts. A complete local setup can be reconstructed, but requires Supabase CLI and generated env files.

## How To Use Checkpoints

For every checkpoint, self-grade by asking:

- Did I cite a file path?
- Did I explain control flow in order?
- Did I name a failure mode?
- Did I distinguish UI state, server state, and persisted database state?
- Did I explain what I would test?

