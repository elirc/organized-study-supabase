# Cross-Cutting Engineering Lessons

## Separation Of Concerns

Concept: each layer should own one kind of decision. In Studio's table editor, routes own params, components own rendering, React Query owns server state, Valtio owns UI workflow state, and API routes own request boundaries.

Where it appears: route in `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`, component in `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:35-209`, data hook in `apps/studio/data/table-editor/table-editor-query.ts:43-76`, state in `apps/studio/state/table-editor.tsx:75-118`.

Junior miss: seeing files as disconnected. Senior notice: `TableGridEditor` has accumulated several concerns and already contains a refactor note at `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:114-117`.

Practice: draw the table editor flow and label each layer's ownership.

## Type Safety

Concept: types make impossible states harder to represent.

Where it appears: entity union and type guards in `apps/studio/data/table-editor/table-editor-types.ts:19-96`, `SafeSqlFragment` requirement in `apps/studio/data/sql/execute-sql-query.ts:28-44`, exhaustive operation check in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:64-68`.

Junior miss: types are not only autocomplete. Senior notice: dynamic row payloads still use `any`, which may be necessary but should stay contained.

Practice: explain how `isTableLike` changes what UI can render.

## Validation Boundaries

Concept: validate at the edge where untrusted input enters.

Where it appears: method guard in `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:11-20`; body validation is weaker because `req.body.query` is read directly at `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:23-26`.

Junior miss: assuming TypeScript validates runtime requests. Senior notice: API routes need runtime validation because clients can send anything.

Practice: design a Zod schema for the query route body.

## API Design

Concept: API boundaries should standardize headers, auth, errors, and methods.

Where it appears: request ID and auth header construction in `apps/studio/data/fetchers.ts:52-64`; middleware in `apps/studio/data/fetchers.ts:87-132`; API wrapper in `apps/studio/lib/api/apiWrapper.ts:27-57`.

Junior miss: fetch is "just a request." Senior notice: observability and error shape are part of the contract.

Practice: trace one failed request from fetcher to UI error.

## State Management

Concept: put state where its lifetime and scope match the behavior.

Where it appears: global editor state in `apps/studio/state/table-editor.tsx:75-118`; per-table state in `apps/studio/state/table-editor-table.tsx:20-206`; React Query server state in `apps/studio/data/table-rows/table-rows-query.ts:394-420`.

Junior miss: storing everything in one global store. Senior notice: selected rows must reset on page changes (`apps/studio/state/table-editor-table.tsx:170-176`).

Practice: classify five table editor variables as URL, server state, global UI state, per-table UI state, or local state.

## Data Fetching

Concept: data hooks should define variables, keys, execution, and enabled conditions.

Where it appears: `apps/studio/data/table-editor/table-editor-query.ts:43-76`; `apps/studio/data/table-rows/table-rows-query.ts:394-420`.

Junior miss: focusing only on `queryFn`. Senior notice: query keys decide cache correctness.

Practice: explain why `preflightCheck` is excluded from the row query key.

## Database Access

Concept: database UI needs safety rails because the app can affect customer data and database load.

Where it appears: SQL size guard in `apps/studio/data/sql/execute-sql-query.ts:71-75`; cost preflight in `apps/studio/data/sql/execute-sql-query.ts:105-134`; transactional operation queue in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`.

Junior miss: SQL execution as a simple POST. Senior notice: query cost and transaction boundaries are product safeguards.

Practice: write a risk note for disabling preflight.

## Error Handling

Concept: errors should be useful to users and safe for systems.

Where it appears: client error normalization in `apps/studio/data/fetchers.ts:150-215`; retry handling in `apps/studio/data/table-rows/table-rows-query.ts:89-111`; raw wrapper error risk in `apps/studio/lib/api/apiWrapper.ts:54-56`.

Junior miss: throwing errors without thinking about UI. Senior notice: 429 retry behavior uses `Retry-After` headers.

Practice: map how a 429 becomes a retry in `executeWithRetry`.

## Testing Strategy

Concept: tests should protect risky contracts at the smallest practical level.

Where it appears: retry tests in `apps/studio/data/table-rows/table-rows-query.test.ts:5-38`; Supabase client tests in `apps/studio/lib/project-supabase-client.test.ts:15-124`; config in `apps/studio/vitest.config.ts:24-49`.

Junior miss: thinking only components need tests. Senior notice: utility functions around retries, SQL, and auth are high-leverage test targets.

Practice: write a test plan for operation queue transaction behavior.

## Maintainability

Concept: maintainability is how easily future engineers can make correct changes.

Where it appears: comments acknowledging layout debt in `apps/studio/pages/_app.tsx:120-123` and grid complexity in `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:114-117`.

Junior miss: ignoring comments as noise. Senior notice: comments can mark known design pressure.

Practice: propose one refactor with impact and risk, but do not implement it.

## Security Posture

Concept: protect user data, project access, SQL boundaries, and error output.

Where it appears: page auth in `apps/studio/hooks/misc/withAuth.tsx:15-32`; API auth in `apps/studio/lib/api/apiAuthenticate.ts:37-52`; SafeSql in `apps/studio/data/sql/execute-sql-query.ts:28-44`.

Junior miss: assuming UI auth is enough. Senior notice: page auth and API auth are separate boundaries.

Practice: audit one API route for method, auth, validation, and error behavior.

## Performance

Concept: performance includes protecting the user's database from heavy dashboard queries.

Where it appears: cost threshold in `apps/studio/data/sql/execute-sql-query.ts:19-26`; preflight in `apps/studio/data/sql/execute-sql-query.ts:105-134`; export risk in `apps/studio/data/table-rows/table-rows-query.ts:200-205`.

Junior miss: only measuring render time. Senior notice: a dashboard query can hurt production database performance.

Practice: design a safer export strategy.

## Developer Experience

Concept: good DX makes correct work easier.

Where it appears: root scripts in `package.json:8-43`; Studio scripts in `apps/studio/package.json:6-31`; Vitest setup in `apps/studio/vitest.config.ts:12-49`.

Junior miss: running broad commands unnecessarily. Senior notice: filtered scripts reduce feedback-loop cost.

Practice: identify the smallest command for testing one file.

## Configuration And Dependency Management

Concept: shared dependency catalogs reduce version drift across workspaces.

Where it appears: package catalog in `pnpm-workspace.yaml:9-38`; Next config environment behavior in `apps/studio/next.config.ts:47-63`; redirects in `apps/studio/next.config.ts:63-220`.

Junior miss: config files are not "just setup." Senior notice: config changes can alter routing, deployment, and dependency security.

Practice: explain one redirect and why product users need it.

