# Real Code Patterns

## Technology: TypeScript

### Where It Is Used

Entity models, query variables, API responses, mutation variables, test mocks, and SQL execution contracts.

### Important Files

- `apps/studio/data/table-editor/table-editor-types.ts`
- `apps/studio/data/sql/execute-sql-query.ts`
- `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

### Best-Practice Example 1: Discriminated Entity Union

File: `apps/studio/data/table-editor/table-editor-types.ts:19-58`

```ts
export interface Table extends Omit<PGTable, 'columns'> {
  entity_type: ENTITY_TYPE.TABLE      // discriminator for narrowing
  columns: SafePostgresColumn[]
}

export type Entity = Table | PartitionedTable | View | MaterializedView | ForeignTable
```

This is strong because the UI can safely distinguish editable tables from read-only views. A junior may only see a long type. A senior notices that product permissions and UI behavior depend on this union.

### Best-Practice Example 2: Type Guards

File: `apps/studio/data/table-editor/table-editor-types.ts:59-96`

Type guards such as `isTableLike` and `isViewLike` let component code narrow safely before rendering behavior.

### Best-Practice Example 3: Exhaustive Operation Handling

File: `apps/studio/data/table-rows/operation-queue-save-mutation.ts:64-68`

The `never` assignment makes missing operation types visible during development.

### Weak or Risky Pattern, If Present

`apps/studio/data/table-rows/table-row-update-mutation.ts:15-16` uses `any` for identifiers and payload. This may be pragmatic because row shapes are dynamic, but it weakens the boundary between grid state and SQL mutation.

### Anti-Patterns to Avoid

- Replacing discriminated unions with `any`.
- Adding operation types without updating exhaustive switches.
- Treating dynamic row payloads as a reason to skip validation everywhere.

### Interview Talking Points

- "This project uses discriminated unions to model database entities."
- "`SafeSqlFragment` makes SQL safety part of the type system."
- "Some dynamic row payloads remain broad, which is a trade-off for table-agnostic editing."

### Mini Practice Tasks

- Add a new type guard for a view-like behavior without changing runtime behavior.
- Write a doc-only explanation of why foreign tables are not `TableLike`.

## Technology: React And Next.js

### Where It Is Used

Studio pages, layouts, global app providers, feature components, and API routes.

### Important Files

- `apps/studio/pages/_app.tsx`
- `apps/studio/pages/project/[ref]/editor/[id].tsx`
- `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`

### Best-Practice Example 1: Global Provider Shell

File: `apps/studio/pages/_app.tsx:171-250`

```tsx
<QueryClientProvider client={queryClient}>
  <AuthProvider>
    <FeatureFlagProviderWithOrgContext ...>
      <RouteValidationWrapper>
        {getLayout(<Component {...pageProps} />)}
      </RouteValidationWrapper>
    </FeatureFlagProviderWithOrgContext>
  </AuthProvider>
</QueryClientProvider>
```

The app shell centralizes cross-cutting services. A mid-level engineer should notice that provider ordering matters.

### Best-Practice Example 2: Page-Level Layout

File: `apps/studio/pages/project/[ref]/editor/[id].tsx:57-67`

`getLayout` lets the table editor own its product chrome without putting table-specific UI in `_app`.

### Best-Practice Example 3: Permission-Aware Component

File: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61`

The component derives editability from permissions instead of trusting the route.

### Weak or Risky Pattern, If Present

`TableGridEditor` coordinates many responsibilities and has a comment noting future refactor need (`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:114-117`).

### Anti-Patterns to Avoid

- Putting feature-specific UI providers in `_app`.
- Calling hooks after early returns.
- Hiding write buttons without enforcing permission-derived behavior.

### Interview Talking Points

- "Studio uses Next.js Pages Router with per-page layouts."
- "The app shell centralizes auth, query cache, feature flags, theme, telemetry, and route validation."

### Mini Practice Tasks

- Trace one new route from `pages/` to layout.
- Explain why `TableEditorPage` is small but feature behavior is large.

## Technology: React Query

### Where It Is Used

Data hooks and mutations under `apps/studio/data`.

### Important Files

- `apps/studio/data/table-editor/table-editor-query.ts`
- `apps/studio/data/table-rows/table-rows-query.ts`
- `apps/studio/data/table-rows/table-row-update-mutation.ts`

### Best-Practice Example 1: Enabled Guard

File: `apps/studio/data/table-editor/table-editor-query.ts:50-58`

```ts
enabled:
  enabled && typeof projectRef !== 'undefined' && typeof id !== 'undefined' && !isNaN(id)
```

This prevents invalid network/database requests while route and project state are still loading.

### Best-Practice Example 2: Query Key Design

File: `apps/studio/data/table-rows/table-rows-query.ts:401-418`

The hook excludes `preflightCheck` from the query key because it changes execution safety, not returned data.

### Best-Practice Example 3: Mutation Invalidation

File: `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94`

After a row update, the mutation invalidates table rows for the affected project/table.

### Weak or Risky Pattern, If Present

Broad invalidation can be safe but costly. Narrow invalidation is better when key structure is known.

### Anti-Patterns to Avoid

- Including execution-only flags in data cache keys.
- Forgetting invalidation after writes.
- Firing queries before required params exist.

### Interview Talking Points

- "React Query is the server-state layer; Valtio is UI workflow state."
- "Query key design is a correctness feature, not only a performance detail."

### Mini Practice Tasks

- Identify three query keys for one feature.
- Explain one mutation's invalidation path.

## Technology: Valtio

### Where It Is Used

Interactive editor state in `apps/studio/state`.

### Important Files

- `apps/studio/state/table-editor.tsx`
- `apps/studio/state/table-editor-table.tsx`

### Best-Practice Example 1: Discriminated UI State

File: `apps/studio/state/table-editor.tsx:62-74`

The UI state models `none`, `side-panel`, and `confirmation-dialog` as explicit states.

### Best-Practice Example 2: Operation Queue Conflict Handling

File: `apps/studio/state/table-editor.tsx:244-290`

Queue operations resolve conflicts before being added, preventing impossible pending states.

### Best-Practice Example 3: Per-Table State Provider

File: `apps/studio/state/table-editor-table.tsx:20-52`

The per-table store initializes columns and saved layout from the selected table.

### Weak or Risky Pattern, If Present

Large proxy stores can become hard to reason about if unrelated concerns accumulate. The split between global and per-table stores helps, but future additions should preserve that split.

### Anti-Patterns to Avoid

- Storing server data in Valtio when React Query owns it.
- Making selected rows global across tables.
- Mutating queue state outside queue actions.

### Interview Talking Points

- "Valtio handles interactive state that is not server state."
- "The table editor separates global workflow state from per-table grid state."

### Mini Practice Tasks

- Trace `onAddRow` from state action to side panel behavior.
- Explain why column order is persisted locally.

## Technology: API Routes And Fetchers

### Where It Is Used

Typed platform calls, local dashboard endpoints, pg-meta proxy routes.

### Important Files

- `apps/studio/data/fetchers.ts`
- `apps/studio/lib/api/apiWrapper.ts`
- `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`

### Best-Practice Example 1: Typed OpenAPI Client

File: `apps/studio/data/fetchers.ts:30-43`

The client is generated from OpenAPI paths and centralizes base URL, credentials, and query serialization.

### Best-Practice Example 2: Request Middleware

File: `apps/studio/data/fetchers.ts:87-95`

Middleware adds auth headers and pg-meta guards before requests leave the app.

### Best-Practice Example 3: Method Guard

File: `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:11-20`

The route allows POST only and returns 405 for other methods.

### Weak or Risky Pattern, If Present

`apiWrapper` returns raw error payloads on unhandled exceptions (`apps/studio/lib/api/apiWrapper.ts:54-56`).

### Anti-Patterns to Avoid

- Duplicating auth header construction in every data hook.
- Accepting every HTTP method by default.
- Returning raw server errors to clients.

### Interview Talking Points

- "The fetcher layer standardizes auth, request IDs, and error formatting."
- "Next.js API routes are used as backend boundaries for dashboard-specific behavior."

### Mini Practice Tasks

- Add request-body validation to one API route in a plan only.
- Explain how `constructHeaders` helps observability.

## Technology: pg-meta And SQL

### Where It Is Used

Metadata queries, row queries, SQL editor execution, operation queue saves.

### Important Files

- `apps/studio/data/sql/execute-sql-query.ts`
- `apps/studio/data/table-rows/table-rows-query.ts`
- `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

### Best-Practice Example 1: SQL Size Limit

File: `apps/studio/data/sql/execute-sql-query.ts:71-75`

Large SQL is rejected before being sent to the API.

### Best-Practice Example 2: Preflight Cost Check

File: `apps/studio/data/sql/execute-sql-query.ts:105-134`

The code runs `EXPLAIN` and rejects queries above a threshold.

### Best-Practice Example 3: Transactional Queue Save

File: `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`

Multiple queued row edits are wrapped in a transaction before execution.

### Weak or Risky Pattern, If Present

`fetchAllTableRows` loads all rows into memory and has a TODO about crash risk (`apps/studio/data/table-rows/table-rows-query.ts:200-205`).

### Anti-Patterns to Avoid

- Building SQL through raw string concatenation.
- Running unbounded table exports in the browser.
- Skipping preflight for high-risk UI queries.

### Interview Talking Points

- "Studio uses pg-meta helpers and SafeSql fragments to make database UI safer."
- "Preflight query cost checks are a product-level database safety feature."

### Mini Practice Tasks

- Explain why `ctid` is used as a fallback ordering column.
- Design a streaming export plan without coding it.

## Technology: Vitest

### Where It Is Used

Studio tests for utilities, API helpers, UI components, and data behavior.

### Important Files

- `apps/studio/vitest.config.ts`
- `apps/studio/data/table-rows/table-rows-query.test.ts`
- `apps/studio/lib/project-supabase-client.test.ts`

### Best-Practice Example 1: Focused Retry Tests

File: `apps/studio/data/table-rows/table-rows-query.test.ts:5-38`

The tests cover success, retry, max retry, and non-retry error behavior.

### Best-Practice Example 2: Mocked Dependency Test

File: `apps/studio/lib/project-supabase-client.test.ts:7-13`

External dependencies are mocked so the unit test focuses on client construction.

### Best-Practice Example 3: Configured jsdom

File: `apps/studio/vitest.config.ts:24-49`

The config sets jsdom, setup files, coverage reporters, and exclusions.

### Weak or Risky Pattern, If Present

Coverage includes `lib/**/*.ts` (`apps/studio/vitest.config.ts:47`), so some feature-specific data/component paths may rely on targeted tests rather than broad coverage enforcement.

### Anti-Patterns to Avoid

- Rendering the whole app for a utility function.
- Snapshotting large SQL strings.
- Mocking so much that the test no longer proves behavior.

### Interview Talking Points

- "Vitest is used for fast focused tests with jsdom for React surfaces."
- "The best tests here protect small but risky contracts like retry behavior."

### Mini Practice Tasks

- Write a test plan for `saveOperationQueue`.
- Identify one untested branch in an API route.

