# Reference Suite

## Doc 1: Junior Onboarding Guide

Start with the repo shape: `pnpm-workspace.yaml:1-5` says this is a monorepo with apps, packages, blocks, and e2e tests. Root scripts live in `package.json:8-43`. Studio scripts live in `apps/studio/package.json:6-31`.

Day one reading path:

1. `apps/studio/pages/_app.tsx:171-250`
2. `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`
3. `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:35-61`
4. `apps/studio/data/table-editor/table-editor-query.ts:18-58`
5. `apps/studio/data/sql/execute-sql-query.ts:51-195`

Setup is reconstructed as `pnpm install`, then `pnpm dev:studio` for Studio, or `pnpm dev:studio-local` if local Supabase CLI services are needed.

## Doc 2: Mid-Level Architecture Guide

System design is layered:

- Routes own URL params and layout.
- Components own rendering and interaction.
- Valtio stores own local workflow state.
- React Query hooks own server state.
- Fetchers own API mechanics and error normalization.
- API routes own method handling and auth wrapping.
- pg-meta owns database metadata and SQL execution.

The table editor flow proves the pattern: `apps/studio/pages/project/[ref]/editor/[id].tsx:19-24` -> `apps/studio/data/table-editor/table-editor-query.ts:26-35` -> `apps/studio/data/sql/execute-sql-query.ts:136-149`.

## Doc 3: Senior Ownership Guide

Technical debt register:

- Large exports load rows into memory (`apps/studio/data/table-rows/table-rows-query.ts:200-205`, `apps/studio/data/table-rows/table-rows-query.ts:228-305`).
- API wrapper returns raw error payloads (`apps/studio/lib/api/apiWrapper.ts:54-56`), and because line 53 doesn't `await` the handler, async errors bypass that catch entirely.
- Self-hosted Studio API routes do no authentication of their own (`IS_PLATFORM && withAuth`, `apps/studio/lib/api/apiWrapper.ts:41`). This includes the arbitrary-SQL proxy `pages/api/platform/pg-meta/[ref]/query/index.ts`. Exposure depends entirely on the Kong `basic-auth` in front (`docker/volumes/api/kong.yml:406`).
- Table grid component has known readability debt (`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:114-117`).
- Some payload typing remains broad (`apps/studio/data/table-rows/table-row-update-mutation.ts:15-16`).

Upgrade path: secure error payloads, add tests around operation queue transactions, stream exports, and continue SafeSql coverage.

## Doc 4: Code Review Guide

Review order:

1. Does the route/component receive the right params?
2. Does state belong in URL, React Query, Valtio, or local component state?
3. Does a mutation invalidate the correct query keys?
4. Does SQL use pg-meta/SafeSql helpers?
5. Does API code check method and auth?
6. Does the change include a test at the right level?

Repo examples:

- Correct mutation invalidation: `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94`.
- Correct query enablement: `apps/studio/data/table-editor/table-editor-query.ts:50-58`.
- Method guard: `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:11-20`.

## Doc 5: Debugging Guide

To debug table editor data:

1. Confirm URL params in `apps/studio/pages/project/[ref]/editor/[id].tsx:14-16`.
2. Confirm selected project data in `apps/studio/pages/project/[ref]/editor/[id].tsx:19-24`.
3. Inspect React Query key in `apps/studio/data/table-editor/table-editor-query.ts:67-75`.
4. Inspect row query key in `apps/studio/data/table-rows/table-rows-query.ts:405-418`.
5. Inspect SQL execution response in `apps/studio/data/sql/execute-sql-query.ts:136-149`.
6. Inspect API route method/auth in `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:8-27`.

Likely failure points: missing connection string, invalid project ref, stale query cache, permission mismatch, high-cost SQL rejected by preflight, or pg-meta database error.

## Doc 6: Change Playbook

To safely add or modify a feature:

1. Find the route or component that owns the UI.
2. Find the existing data hook or mutation.
3. Find the cache key file near that hook.
4. Check permissions and auth boundaries.
5. Add the smallest new type or schema needed.
6. Add or update a focused test.
7. Run the filtered test command before broader validation.

Example: for a table row behavior, inspect `apps/studio/data/table-rows/`, `apps/studio/state/table-editor.tsx`, and `apps/studio/components/interfaces/TableGridEditor/` before changing code.

## Doc 7: Interview Walkthrough

Concise explanation:

"I worked through Supabase Studio, a Next.js app inside a pnpm/Turbo monorepo. The table editor route reads project and table IDs from the URL, loads database entity metadata through React Query, renders a grid with permission-controlled editability, stores UI workflow state in Valtio, and sends generated SafeSql fragments through a pg-meta API boundary."

Deeper follow-up:

- Routing: `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`.
- Provider stack: `apps/studio/pages/_app.tsx:171-250`.
- State: `apps/studio/state/table-editor.tsx:75-118`.
- SQL execution: `apps/studio/data/sql/execute-sql-query.ts:51-195`.
- Trade-off: powerful SQL/database UI, but complex state and careful cache invalidation are required.

