# Visual Practice Cards

Use these as short drawing drills. Each card should take 10 to 25 minutes.

## Card 1: Route To Layout

**Draw:** `apps/studio/pages/project/[ref]/editor/[id].tsx`

Include:

- Route params.
- Page component.
- Primary child component.
- `getLayout`.
- Product menu.

Fake sketch:

```text
URL /project/:ref/editor/:id
  -> TableEditorPage
  -> TableGridEditor
  -> DefaultLayout
  -> EditorBaseLayout
  -> TableEditorLayout
```

Self-grade:

- Can you explain why layout is attached to the page?
- Can you name which file owns the route?
- Can you tell where feature behavior begins?

## Card 2: Metadata Before Rows

**Draw:** table metadata loading before row loading.

Include:

- Entity id.
- `useTableEditorQuery`.
- `prefetchTableEditor`.
- `parseSupaTable`.
- Row SQL generation.

Fake teaching code:

```ts
// fake example: staged fetch
const entity = await getEntity({ projectRef, entityId })
const table = parseEntityForGrid(entity)
const rows = await getRows({ projectRef, table, filters, sort })
```

Self-grade:

- Can you explain why row fetching needs metadata?
- Can you identify the cache key for each stage?
- Can you name one failure if metadata is stale?

## Card 3: Editable Or Read-Only

**Draw:** all inputs that affect editability.

Include:

- Permissions.
- Entity type.
- Schema lock.
- Selected table existence.
- Derived `editable` value.

Fake teaching code:

```ts
// fake example: product capability derivation
const editable =
  selectedTable.exists &&
  permissions.canEditRows &&
  entity.kind === 'table' &&
  !schema.isLocked
```

Self-grade:

- Does your map avoid trusting the URL?
- Does it distinguish hidden UI from forbidden behavior?
- Does it show why views and tables differ?

## Card 4: Operation Queue Save

**Draw:** pending edits to transaction save.

Include:

- Queue operations.
- Save action.
- SQL transaction.
- Query invalidation.
- Error path.

Fake teaching code:

```ts
// fake example: queue save shape
async function saveQueue(queue: Operation[]) {
  if (queue.length === 0) return

  await executeSql(buildTransaction(queue))
  await invalidateRows()
}
```

Self-grade:

- Can you show why operation order matters?
- Can you show what remains if save fails?
- Can you show which query becomes stale after save?

## Card 5: API Route Boundary

**Draw:** `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`.

Include:

- HTTP method guard.
- API wrapper/auth.
- Request body.
- `constructHeaders`.
- `executeQuery`.
- Error response.

Fake teaching code:

```ts
// fake example: API route boundary
if (req.method !== 'POST') return methodNotAllowed()
const body = QueryBody.parse(req.body)
const headers = constructHeaders(req)
return executeQuery(projectRef, body.query, headers)
```

Self-grade:

- Can you explain which checks happen before database work?
- Can you explain why body validation belongs before execution?
- Can you name one test that would protect this route?

## Card 6: Cache Bug Hunt

**Draw:** a broken and fixed cache key.

Fake broken key:

```ts
// fake example: broken because filters are missing
const key = ['table-rows', projectRef, tableId]
```

Fake fixed key:

```ts
// fake example: better because returned data changes with filters and sorting
const key = ['table-rows', projectRef, tableId, filters, sort, page]
```

Self-grade:

- Can you identify which values change returned data?
- Can you identify which values only change execution?
- Can you explain stale data without using vague words?

