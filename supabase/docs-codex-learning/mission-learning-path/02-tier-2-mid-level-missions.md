# Tier 2 Mid-Level Missions

### Mission 9: State Has A Home And A Reason

**Tier:** Mid-Level

**Time Estimate:** 60 minutes

**Goal:** Distinguish server state, UI workflow state, and per-table UI state.

**The Concept:** Studio is a database dashboard. Metadata and rows are server state; open side panels are workspace state; selected grid rows are table-local state.

**Design Intent Before You Read the Code:** State should live at the narrowest level that still supports the workflow.

**Find It In The Code:** Read `apps/studio/state/table-editor.tsx:75-118`, `apps/studio/state/table-editor.tsx:239-360`, and `apps/studio/state/table-editor-table.tsx:20-206`.

```ts
// apps/studio/state/table-editor.tsx:86-95
ui: { open: 'none' } as UIState,          // global editor workflow
get sidePanel() { ... },                  // derived state
closeSidePanel: () => { state.ui = { open: 'none' } }
```

**The Aha Moment:** Good state placement reduces accidental coupling.

**Socratic Checkpoint:** What state is global? What state is per-table? What state is persisted? What state comes from React Query? What breaks if selected rows are global?

**How to Self-Grade:** Strong answers cite both state files and name why each exists.

**Connects To:** Mission 10 because reusable abstractions wrap state patterns.

### Mission 10: The Custom Hook Or Reusable Abstraction Ecosystem

**Tier:** Mid-Level

**Time Estimate:** 50 minutes

**Goal:** Learn how hooks encapsulate data fetching and cache rules.

**The Concept:** Hooks are reusable dashboard instruments. A good hook hides wiring but exposes meaningful controls.

**Design Intent Before You Read the Code:** Query hooks should expose variables, enabled checks, typed data/errors, and stable keys.

**Find It In The Code:** Read `apps/studio/data/table-editor/table-editor-query.ts:43-76` and `apps/studio/data/table-rows/table-rows-query.ts:394-420`.

```ts
// apps/studio/data/table-editor/table-editor-query.ts:50-58
useQuery({
  ...tableEditorQueryOptions({ projectRef, connectionString, id }),
  enabled: enabled && typeof projectRef !== 'undefined' && typeof id !== 'undefined' && !isNaN(id),
  staleTime: 5 * 60 * 1000,
})
```

**The Aha Moment:** A custom hook is a reusable contract, not just a shortcut.

**Socratic Checkpoint:** What does the hook require? What does it protect against? Where is the key built? What does stale time imply? How could a bad key create stale UI?

**How to Self-Grade:** Strong answers explain variables, query key, query function, and enabled logic.

**Connects To:** Mission 11 because hooks coordinate side effects.

### Mission 11: Side Effects Are Promises To The System

**Tier:** Mid-Level

**Time Estimate:** 60 minutes

**Goal:** Understand effects, redirects, local storage sync, and cache invalidation.

**The Concept:** Side effects are promises the UI makes to the outside world: save this preference, navigate there, refresh that cache.

**Design Intent Before You Read the Code:** Effects should be narrow, dependencies should be intentional, and mutations should clean up stale data.

**Find It In The Code:** Read `apps/studio/pages/project/[ref]/editor/[id].tsx:33-52`, `apps/studio/state/table-editor-table.tsx:246-257`, and `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94`.

```ts
// apps/studio/data/table-rows/table-row-update-mutation.ts:79-84
async onSuccess(data, variables, context) {
  const { projectRef, table } = variables
  await queryClient.invalidateQueries({ queryKey: tableRowKeys.tableRows(projectRef, { table: { id: table.id } }) })
}
```

**The Aha Moment:** A successful write is incomplete until stale reads are handled.

**Socratic Checkpoint:** What side effect opens tabs? What side effect saves column layout? What side effect refreshes rows? What dependencies are risky? What would you test?

**How to Self-Grade:** Strong answers identify at least three side effects and their owners.

**Connects To:** Mission 14 because end-to-end flow includes effects.

### Mission 12: The Full API Or Module Contract

**Tier:** Mid-Level

**Time Estimate:** 75 minutes

**Goal:** Trace the API contract from typed fetcher to Next.js route.

**The Concept:** API contracts are like database constraints: they define what is allowed to cross a boundary.

**Design Intent Before You Read the Code:** Requests should include auth headers and request IDs, normalize errors, and respect allowed methods.

**Find It In The Code:** Read `apps/studio/data/fetchers.ts:30-64`, `apps/studio/data/fetchers.ts:87-143`, and `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:8-37`.

```ts
// apps/studio/data/fetchers.ts:52-64
const requestId = uuidv4()
headers.set('X-Request-Id', requestId)
const accessToken = await getAccessToken()
if (accessToken) headers.set('Authorization', `Bearer ${accessToken}`)
```

**The Aha Moment:** Observability and auth are part of the API contract, not decorations.

**Socratic Checkpoint:** Where is `Authorization` set? Where is request ID set? Where are errors normalized? Where is method checked? Where does the query route call database code?

**How to Self-Grade:** Strong answers cite fetcher middleware and route method handling.

**Connects To:** Mission 13 because APIs usually sit behind boundary chains.

### Mission 13: The Middleware, Pipeline, Or Boundary Chain

**Tier:** Mid-Level

**Time Estimate:** 60 minutes

**Goal:** Explain the auth and API wrapper chain.

**The Concept:** A boundary chain is like row-level security for requests. Each layer decides whether work can proceed.

**Design Intent Before You Read the Code:** Platform routes should authenticate, handlers should stay focused, and failures should be consistent.

**Find It In The Code:** Read `apps/studio/lib/api/apiWrapper.ts:27-57`, `apps/studio/lib/api/apiAuthenticate.ts:17-52`, and `apps/studio/hooks/misc/withAuth.tsx:15-32`.

```ts
// apps/studio/lib/api/apiWrapper.ts:41-51
if (IS_PLATFORM && withAuth) {
  const response = await apiAuthenticate(req, res)
  if (!isResponseOk(response)) return res.status(401).json(...)
  claims = response
}
```

**The Aha Moment:** Client route protection and server route protection are related but separate.

**Socratic Checkpoint:** What does `withAuth` protect? What does `apiWrapper` protect? What does self-hosted mode skip? Where is the bearer token parsed? What is a security trade-off?

**How to Self-Grade:** Strong answers separate page auth from API auth.

**Connects To:** Mission 22 because security audits start at boundaries.

### Mission 14: End-To-End Feature Trace

**Tier:** Mid-Level

**Time Estimate:** 90 minutes

**Goal:** Trace table row loading from URL to database and back.

**The Concept:** End-to-end tracing is following a row from the dashboard URL all the way to Postgres and back to the grid.

**Design Intent Before You Read the Code:** Each layer should transform data once and pass it to the next layer with a clear contract.

**Find It In The Code:** Chronological path: `apps/studio/pages/project/[ref]/editor/[id].tsx:14-24`, `apps/studio/data/table-editor/table-editor-query.ts:18-38`, `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:170-193`, `apps/studio/data/table-rows/table-rows-query.ts:321-420`, `apps/studio/data/sql/execute-sql-query.ts:51-195`, `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:23-37`.

```ts
// apps/studio/data/sql/execute-sql-query.ts:138-146
const result = await post('/platform/pg-meta/{ref}/query', {
  ...options,
  body: { query: sql, disable_statement_timeout: isStatementTimeoutDisabled },
  params: { ...options.params, query: { key } },
})
```

**The Aha Moment:** The feature is not "in a component"; it is a chain of contracts.

**Socratic Checkpoint:** What starts the trace? Where does metadata load? Where are rows converted? Where does SQL execute? Where does UI update?

**How to Self-Grade:** Strong answers list the chain in order and name what each layer owns.

**Connects To:** Mission 15 because diff review requires tracing impact.

### Mission 15: Read The Diff Like An Engineer

**Tier:** Mid-Level

**Time Estimate:** 45 minutes

**Goal:** Practice reviewing a realistic change before trusting it.

**The Concept:** A diff is a proposed change to the dashboard's behavior. Your job is to predict the blast radius.

**Design Intent Before You Read the Code:** A good review checks behavior, cache, permissions, tests, and failure modes.

**Find It In The Code:** Inspect `apps/studio/data/table-rows/table-rows-query.ts:401-418` and imagine a diff adding `preflightCheck` to `queryKeyArgs`.

```ts
// apps/studio/data/table-rows/table-rows-query.ts:401-403
// preflightCheck controls how the query executes, not what data is returned.
const { preflightCheck, ...queryKeyArgs } = args
```

**The Aha Moment:** Not every variable belongs in a cache key.

**Socratic Checkpoint:** What behavior changes? What cache entries change? What test would fail? Is the comment still true? What user-visible symptom could appear?

**How to Self-Grade:** Strong answers reason from cache semantics, not taste.

**Connects To:** Mission 19 because bug prediction is senior review.

### Mission 16: Composition Over Inheritance

**Tier:** Mid-Level

**Time Estimate:** 50 minutes

**Goal:** Identify how layouts and providers compose behavior.

**The Concept:** Studio composes dashboard surfaces like database extensions: each adds capability without becoming the whole system.

**Design Intent Before You Read the Code:** Layout and provider composition should keep feature pages small.

**Find It In The Code:** Read `apps/studio/pages/_app.tsx:171-250` and `apps/studio/pages/project/[ref]/editor/[id].tsx:57-67`.

```tsx
// apps/studio/pages/_app.tsx:214-220
<AiAssistantStateContextProvider>
  <CommandProvider>
    <BannerStackProvider>
      <MainScrollContainerProvider>{getLayout(<Component {...pageProps} />)}</MainScrollContainerProvider>
    </BannerStackProvider>
  </CommandProvider>
</AiAssistantStateContextProvider>
```

**The Aha Moment:** Composition lets global systems wrap feature pages without inheritance trees.

**Socratic Checkpoint:** Which providers are global? Which layout is page-specific? Why does `getLayout` help? What could provider nesting make harder? What should stay out of `_app`?

**How to Self-Grade:** Strong answers explain the difference between app shell and feature layout.

**Connects To:** Mission 18 because composition choices reveal architecture decisions.

### Mission 17: TypeScript's Hidden Work

**Tier:** Mid-Level

**Time Estimate:** 60 minutes

**Goal:** See how TypeScript protects SQL and entity workflows.

**The Concept:** TypeScript works quietly like database constraints: the best value is preventing impossible states before runtime.

**Design Intent Before You Read the Code:** SQL execution should require safe fragments, and entity behavior should narrow before use.

**Find It In The Code:** Read `apps/studio/data/sql/execute-sql-query.ts:28-44`, `apps/studio/data/table-editor/table-editor-types.ts:55-96`, and `apps/studio/data/table-rows/operation-queue-save-mutation.ts:64-68`.

```ts
// apps/studio/data/table-rows/operation-queue-save-mutation.ts:64-68
default: {
  const _exhaustiveCheck: never = operation // compile-time exhaustiveness check
  throw new Error(`Unknown operation: ${(_exhaustiveCheck as { type: string }).type}`)
}
```

**The Aha Moment:** The `never` type can turn missing cases into compile-time pressure.

**Socratic Checkpoint:** Where is `SafeSqlFragment` required? What does `never` protect? How do type guards narrow `Entity`? Where is `any` still a risk? What would a stronger payload type improve?

**How to Self-Grade:** Strong answers include both strengths and remaining weak spots.

**Connects To:** Mission 23 because tests complement type guarantees.

