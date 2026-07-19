# Fake Code Workbench

This file gives fake snippets you can use to practice reasoning before touching Studio code. Each snippet mirrors a pattern in the repo.

## Workbench 1: Query Key Builder

Fake code:

```ts
type RowsVariables = {
  projectRef: string
  tableId: number
  filters: Array<{ column: string; op: string; value: string }>
  sort: Array<{ column: string; ascending: boolean }>
  page: number
  preflightCheck: boolean
}

function rowsKey(v: RowsVariables) {
  return ['rows', v.projectRef, v.tableId, v.filters, v.sort, v.page]
}
```

Questions:

- Why is `preflightCheck` absent?
- What would happen if `filters` were absent?
- Should this key builder be exported or local?

Real anchor: `apps/studio/data/table-rows/table-rows-query.ts`.

## Workbench 2: API Body Parser

Fake code:

```ts
type QueryBody = {
  query: string
}

function parseQueryBody(body: unknown): QueryBody {
  if (!body || typeof body !== 'object') {
    throw new BadRequestError('Body must be an object')
  }

  if (typeof (body as { query?: unknown }).query !== 'string') {
    throw new BadRequestError('Query must be a string')
  }

  return { query: (body as { query: string }).query }
}
```

Questions:

- Is this enough validation for route body shape?
- Does it validate SQL semantics? Should it?
- What response code should `BadRequestError` produce?

Real anchor: `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`.

## Workbench 3: Operation Queue Ordering

Fake code:

```ts
type Operation =
  | { type: 'delete'; rowId: string }
  | { type: 'insert'; tempId: string; values: Record<string, unknown> }
  | { type: 'update'; rowId: string; patch: Record<string, unknown> }

function orderOperations(ops: Operation[]) {
  return [
    ...ops.filter((op) => op.type === 'delete'),
    ...ops.filter((op) => op.type === 'insert'),
    ...ops.filter((op) => op.type === 'update'),
  ]
}
```

Questions:

- Why might deletes happen before inserts or updates?
- What should happen if a row is inserted and then deleted before save?
- What test proves the order without depending on full SQL text?

Real anchor: `apps/studio/data/table-rows/operation-queue-save-mutation.ts`.

## Workbench 4: Read-Only Reason

Fake code:

```ts
type Reason = 'permission' | 'entity-type' | 'schema-lock' | null

function reasonForReadOnly(input: {
  canEditRows: boolean
  canEditColumns: boolean
  entityType: 'table' | 'view' | 'foreign-table'
  schemaLocked: boolean
}): Reason {
  if (!input.canEditRows && !input.canEditColumns) return 'permission'
  if (input.entityType !== 'table') return 'entity-type'
  if (input.schemaLocked) return 'schema-lock'
  return null
}
```

Questions:

- Are foreign tables always non-editable in the real repo?
- Should permission or entity type reason win if both fail?
- Where should copy for these reasons live?

Real anchor: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`.

## Workbench 5: Error Boundary Classification

Fake code:

```ts
function publicErrorFor(error: unknown) {
  if (error instanceof BadRequestError) return { status: 400, message: error.message }
  if (error instanceof UnauthorizedError) return { status: 401, message: 'Unauthorized' }
  if (error instanceof MethodError) return { status: 405, message: 'Method not allowed' }

  captureException(error)
  return { status: 500, message: 'Unexpected server error' }
}
```

Questions:

- Which errors should expose exact messages?
- Which errors should be logged privately?
- Which behavior belongs in a route and which belongs in `apiWrapper`?

Real anchors:

- `apps/studio/lib/api/apiWrapper.ts`
- `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`

