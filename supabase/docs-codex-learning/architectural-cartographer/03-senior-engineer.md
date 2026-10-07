# Senior Engineer Guide

## Architectural Critique

| Area | Score | Reason |
| --- | ---: | --- |
| Scalability | 4 | Query preflight, pagination, and cache invalidation show scale awareness, but CSV export has known large-table risk (`apps/studio/data/table-rows/table-rows-query.ts:200-205`). |
| TypeScript discipline | 4 | Strong unions and SafeSql migration, but some `any` remains in row payloads (`apps/studio/data/table-rows/table-row-update-mutation.ts:15-16`). |
| Separation of concerns | 3 | Data hooks and state stores are separated, but `TableGridEditor` coordinates permissions, routing, state, and rendering (`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:35-209`). |
| Testability | 3 | Many tests exist, but full route-to-grid integration is harder than utility-level tests. |
| Maintainability | 3 | Comments document debt in layout/grid complexity (`apps/studio/pages/_app.tsx:120-123`, `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:114-117`). |
| Security posture | 4 | Auth wrappers, request IDs, SafeSql, and API guards are strong; request validation is uneven across API routes. |
| Performance | 4 | Preconnect, query preflight, retry handling, and pagination help; all-row export remains risky. |
| Developer experience | 4 | Scripts are discoverable and tests use Vitest; setup requires CLI/Docker knowledge. |

## Performance Audit

Finding: `fetchAllTableRows` can accumulate unbounded rows in memory. The code itself warns about crashes for big tables (`apps/studio/data/table-rows/table-rows-query.ts:200-205`) and stores all rows in an array (`apps/studio/data/table-rows/table-rows-query.ts:228-305`).

Suggested corrected direction, documentation only:

```ts
// Instead of accumulating every row before export, stream pages to a writer.
// Preserve cursor pagination from apps/studio/data/table-rows/table-rows-query.ts:238-275,
// but flush each page before requesting the next page.
for await (const page of fetchTableRowsPages(...)) {
  await writer.write(formatRows(page))
}
```

Finding: Query preflight is a good safety guard. `executeSql` runs `EXPLAIN` and rejects expensive queries (`apps/studio/data/sql/execute-sql-query.ts:105-134`). A senior would monitor false positives and cost threshold tuning, and would notice that the guard **fails open** by design. The comment at 106-109 says errors are intentionally unhandled, `costCheck` missing yields `cost = 0` (125), and so any SQL that `EXPLAIN` can't parse skips the guard. That includes multi-statement or transaction-wrapped SQL, where `explain BEGIN; ...` errors. That is a reasonable UX trade-off, but it means the preflight is a hint, not a limit. **Check:** `saveOperationQueue` sends transaction-wrapped SQL (`wrapWithTransaction`, `packages/pg-meta/src/query/Query.utils.ts:439`). Does it even ask for `preflightCheck`? Read its `executeSql` call (`operation-queue-save-mutation.ts:108-114`), then say what would happen if it did.

## Security Audit

Finding (the bigger one): the "global catchall" mostly doesn't catch. `apiWrapper` does `return handler(req, res, claims)` at `apps/studio/lib/api/apiWrapper.ts:53` **without `await`**. Inside an `async` function, returning an un-awaited promise means a rejection from the async handler skips the `try/catch` (37-56) entirely and goes to Next's default error handling. The catch only sees synchronous throws and failures inside `apiAuthenticate` (42). Fix: `return await handler(req, res, claims)`. **Check:** write a two-line test in the style of `apps/studio/lib/api/apiWrappers.test.ts` with a handler of `async () => { throw new Error('x') }`. Today the wrapper's promise rejects instead of resolving with a 500.

Finding: the catch returns raw `error` inside JSON (`apps/studio/lib/api/apiWrapper.ts:54-56`). The leak risk is subtler than it looks. `JSON.stringify(new Error('x'))` is `{}` because `message` and `stack` are non-enumerable, so real `Error`s leak *nothing*, including the message the client needs. Plain objects thrown by libraries (for example a pg error-like object) leak all their fields. Either way the payload is wrong. Return a stable `{ error: { message } }` and log the rest.

Suggested corrected direction:

```ts
// Return stable public error payloads and send details to Sentry.
catch (error) {
  Sentry.captureException(error)
  return res.status(500).json({ error: { message: 'Internal server error' } })
}
```

Finding: Self-hosted auth is bypassed in `withAuth` (`apps/studio/hooks/misc/withAuth.tsx:29-32`). That is the *client* HOC. The server side matters more. `apiWrapper` authenticates only when `IS_PLATFORM && withAuth` (`apps/studio/lib/api/apiWrapper.ts:41`), and `pages/api/platform/pg-meta/[ref]/query/index.ts:8-9` opts in with `withAuth: true`. On self-hosted (`IS_PLATFORM` false), that route therefore forwards **any SQL in `req.body.query`** to pg-meta (`handlePost`, 23-37) with no Studio-level authentication. The whole security model of a self-hosted Studio is "something in front of it", typically the Kong `basic-auth` plugin on the dashboard route in the docker setup (`docker/volumes/api/kong.yml:406`, credentials from `DASHBOARD_USERNAME`/`DASHBOARD_PASSWORD`). That is a legitimate design, but it is the one sentence every self-hoster must know: never expose Studio's port directly. **Check:** grep `apps/studio/pages/api` for `withAuth: true` and explain why every one of those routes is unauthenticated on self-hosted.

Finding: SQL paths are moving toward `SafeSqlFragment`: `ExecuteSqlVariables.sql` is typed as one (`apps/studio/data/sql/execute-sql-query.ts:28-44`). That is a positive security trend. Note the escape hatch in `saveOperationQueue`, which strips a trailing `;` and re-casts with `as SafeSqlFragment` (`apps/studio/data/table-rows/operation-queue-save-mutation.ts:99-101`). The cast is safe here only because the input was already a `SafeSqlFragment`, and it is the pattern a reviewer should watch for elsewhere. (The commit `12869fcd9f` cited in the original notes came from the source checkout. This import has a single snapshot commit, so `git log` here won't show it.)

## TypeScript Discipline Review

Strong:

- Discriminated entity union: `apps/studio/data/table-editor/table-editor-types.ts:19-58`.
- Type guards: `apps/studio/data/table-editor/table-editor-types.ts:59-96`.
- `ExecuteSqlVariables.sql` requires `SafeSqlFragment`: `apps/studio/data/sql/execute-sql-query.ts:28-44`.

Risk:

- Row payloads use `any` in mutation variables (`apps/studio/data/table-rows/table-row-update-mutation.ts:15-16`).
- Some test mocks cast to `any`, acceptable in tests but easy to normalize into production habits (`apps/studio/lib/project-supabase-client.test.ts:31`).

## Custom Abstractions Inventory

- `apiWrapper`: catchall API wrapper and optional auth, `apps/studio/lib/api/apiWrapper.ts:27-57`.
- `executeSql`: central SQL execution boundary, `apps/studio/data/sql/execute-sql-query.ts:51-195`.
- `createTableEditorState`: workflow state store, `apps/studio/state/table-editor.tsx:79-364`.
- `createTableEditorTableState`: per-table grid state store, `apps/studio/state/table-editor-table.tsx:20-209`.
- `useTableRowsQuery`: React Query wrapper for table rows, `apps/studio/data/table-rows/table-rows-query.ts:394-420`.

## Testing Assessment

Vitest is configured for jsdom with React plugin and path aliases (`apps/studio/vitest.config.ts:12-49`). Studio has many tests, including retry behavior for table rows (`apps/studio/data/table-rows/table-rows-query.test.ts:5-38`) and Supabase client construction (`apps/studio/lib/project-supabase-client.test.ts:15-124`).

Gap: operation queue transactional behavior is important enough to deserve tests around `saveOperationQueue`, especially sorting and invalidation. The sort (`sortOperations`, `apps/studio/data/table-rows/operation-queue-save-mutation.ts:72-82`) reorders the user's edits by *type*: DELETE → ADD → EDIT. `Array.prototype.sort` is stable, so order within a type survives, but cross-type order does not. A user who edits a cell and *then* deletes that row gets DELETE first and an EDIT that matches zero rows. That is harmless, but worth a test that pins it. A user who changes a unique column on row A and then adds row B reusing A's old value gets ADD before EDIT, so the transaction fails on the unique constraint even though the user's own order was valid. That is a real edge case to discuss.

## Example Test To Add Later

Do not add this now.

```ts
// apps/studio/data/table-rows/operation-queue-save-mutation.test.ts
import { describe, expect, it, vi } from 'vitest'
import { saveOperationQueue } from './operation-queue-save-mutation'

describe('saveOperationQueue', () => {
  it('wraps multiple row operations in one transaction so partial saves cannot succeed', async () => {
    // Arrange queued DELETE, ADD, EDIT operations for one table.
    // Mock executeSql and capture the SafeSqlFragment it receives.
    // Assert the generated SQL is transaction-wrapped and ordered delete -> add -> edit.
  })
})
```

## Bug Injection Exercise

1. Symptom: after editing a row, the grid still shows the old value. Test scenario: mutation succeeds but rows query is not invalidated.
2. Symptom: toggling preflight causes duplicate cache entries. Test scenario: same filters/page with only preflight changed.
3. Symptom: view entities show edit buttons. Test scenario: selected entity is a view, permission is write, schema is unlocked.
4. Symptom: user gets stuck on protected org route. Test scenario: org requires MFA and user has no MFA.
5. Symptom: export crashes browser on huge table. Test scenario: fake many pages returned by `fetchAllTableRows`.

## Git History Learning Exercise

Snapshot caveat: this study import is a single-commit snapshot, so the hashes below came from the original working checkout and cannot be inspected here. Treat them as themes to look up in upstream `supabase/supabase`. The React 19 / Next 16 claim *is* verifiable here: `pnpm-workspace.yaml:24-29` pins `next: 16.2.6` and `react: ^19.2.6`. The repo's own `.claude/CLAUDE.md` still says "React 18", which is stale.

Recent commits suggest active themes:

- `12869fcd9f`: finish moving `executeSql` to `SafeSqlFragment`; implies SQL safety is a current priority.
- `39ec777d22`: remaining SafeSql tests; implies migration was broad and risky enough to split.
- `2d4e87f579`: SafeSql for reports/query performance/privileges; implies SQL execution is spread across features.
- `86a3f8b03d`: React 19 upgrade; implies framework modernization is active.
- `0eb37adb19`: telemetry identify change; implies product analytics evolve alongside app behavior.

## If I Owned This Codebase

| Item | Effort | Impact | Risk | Why It Matters |
| --- | --- | --- | --- | --- |
| Stream CSV export | Medium | High | Medium | Prevents browser crashes on large tables. |
| `await` the handler in `apiWrapper`, then harden its error payloads | Small | High | Low | Makes the catchall actually catch async errors and stops the `{}`/raw-object payloads. |
| Add operation queue tests | Small | Medium | Low | Protects transactional edit behavior. |
| Decompose `TableGridEditor` orchestration | Medium | Medium | Medium | Improves maintainability around permissions/routing/grid rendering. |
| Document platform vs self-hosted auth model | Small | High | Low | Makes deployment security assumptions explicit. |

