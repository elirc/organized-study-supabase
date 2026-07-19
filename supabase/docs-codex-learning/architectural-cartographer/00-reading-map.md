# Reading Map

## Mental Model

This repository is a pnpm/Turbo monorepo for Supabase products and shared packages. The most instructive product surface is Studio: a Next.js Pages Router app that wraps every page in global providers, protects platform routes with auth, uses React Query for server state, Valtio for local interactive state, builds SQL through pg-meta helpers, and routes database operations through platform or self-hosted API boundaries.

## Top 10 Files To Read In Order

| Order | File | Why Read It Now | Understand Before Reading | Explain After Reading |
| --- | --- | --- | --- | --- |
| 1 | `package.json:8-43` | Root scripts define how the monorepo is operated. | Turbo delegates work to apps/packages. | Which commands run Studio, tests, e2e, and typecheck. |
| 2 | `pnpm-workspace.yaml:1-5` | Shows the workspace shape. | Monorepos group packages by glob. | Why `apps/studio` can import workspace packages. |
| 3 | `apps/studio/package.json:6-31` | Studio-specific scripts and toolchain. | Root scripts can filter to Studio. | How to run dev, build, test, and typecheck for Studio. |
| 4 | `apps/studio/pages/_app.tsx:171-250` | The provider stack is the app shell. | React context providers wrap pages. | Which global services every page receives. |
| 5 | `apps/studio/next.config.ts:47-63` | Next.js config explains deployment mode and rewrites. | Next config can change routing/runtime behavior. | Why Studio uses standalone output and environment-driven redirects. |
| 6 | `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69` | The table editor route is small and traceable. | Pages Router maps files to routes. | How URL params become selected table data. |
| 7 | `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:35-61` | UI component contract plus permissions. | Props are behavioral contracts. | Why editability is derived, not guessed. |
| 8 | `apps/studio/data/table-editor/table-editor-query.ts:18-58` | Server state boundary for loading table metadata. | React Query wraps async data. | How query enablement prevents invalid requests. |
| 9 | `apps/studio/data/table-rows/table-rows-query.ts:321-420` | Row fetching combines cached metadata, SQL, and query keys. | Query keys drive cache correctness. | Why preflight affects execution but not returned data. |
| 10 | `apps/studio/data/sql/execute-sql-query.ts:51-195` | Main SQL execution boundary. | SQL is sent through pg-meta API. | How size limits, connection headers, preflight cost, and errors are handled. |

## Three Important Data Flows

1. Table editor load: route params in `apps/studio/pages/project/[ref]/editor/[id].tsx:14-24` -> `useTableEditorQuery` in `apps/studio/data/table-editor/table-editor-query.ts:43-58` -> SQL execution in `apps/studio/data/sql/execute-sql-query.ts:136-149` -> UI grid in `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:170-193`.

2. Row data load: table metadata prefetch in `apps/studio/data/table-rows/table-rows-query.ts:336-345` -> SQL generation in `apps/studio/data/table-rows/table-rows-query.ts:359-369` -> React Query cache key in `apps/studio/data/table-rows/table-rows-query.ts:405-418`.

3. Queued edit save: Valtio queue in `apps/studio/state/table-editor.tsx:239-290` -> operation SQL conversion in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:24-70` -> transaction wrapper in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117` -> cache invalidation in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:131-148`.

## Pre-Reading Checklist

- Can I name the package manager?
- Can I explain what Turbo does here?
- Can I distinguish root scripts from app scripts?
- Can I identify the frontend entry point?
- Can I find a route from a URL?
- Can I tell which state is server state and which is UI state?
- Can I find where auth is enforced?
- Can I find where API errors are normalized?
- Can I trace from a button or page to a data hook?
- Can I name one test that protects a risky behavior?

## Red Flags Checklist

- Query key does not include data-shaping inputs.
- Mutation succeeds but does not invalidate relevant queries.
- UI editability is based only on component props, not permissions.
- API route accepts body data without validation or method checks.
- SQL is built from untyped string concatenation instead of safe helpers.
- Auth behavior differs between platform and self-hosted without comments.
- Large data export loads everything into memory.
- Error messages leak sensitive server details.
- State is shared globally when it should be per-entity.
- A component mixes fetching, layout, permissions, and mutation orchestration in one place.

