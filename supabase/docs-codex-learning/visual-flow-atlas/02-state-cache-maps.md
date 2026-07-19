# State And Cache Maps

## The Two-State Rule

Studio uses more than one kind of state. A good visual learner should draw them in different colors:

```text
React Query = server state
Valtio      = local workflow and interaction state
URL params  = navigation state
Component   = short-lived render state
```

For table editing, the most important distinction is:

```text
[React Query]
table metadata, row data, API responses

[Valtio]
selected cells, side panels, pending operation queue, table editor UI workflow
```

Real anchors:

- `apps/studio/data/table-editor/table-editor-query.ts`
- `apps/studio/data/table-rows/table-rows-query.ts`
- `apps/studio/state/table-editor.tsx`
- `apps/studio/state/table-editor-table.tsx`

## Cache Key Map

Draw a cache key as a named box with all data-shaping inputs inside it:

```text
[table editor cache]
projectRef
connectionString or connection context
entity id

[table rows cache]
projectRef
table id
filters
sorts
pagination
role impersonation
```

Then write a warning beside inputs that affect execution but not returned data. Existing docs call out `preflightCheck` as an example in `apps/studio/data/table-rows/table-rows-query.ts`.

Fake teaching example:

```ts
// fake example: data-shaping inputs belong in the key
const widgetRowsKey = [
  'widget-rows',
  projectRef,
  widgetId,
  filters,
  sort,
  page,
]

// fake example: execution-only safety flag may be passed to the queryFn
// without becoming a cache dimension if it does not change returned rows.
getWidgetRows({ projectRef, widgetId, filters, sort, page, preflightCheck })
```

## Operation Queue Map

Queued row edits are easier to understand as a small state machine:

```text
idle
  |
  | user edits cell/adds row/deletes row
  v
has pending operations
  |
  | user saves
  v
saving
  |
  | success
  v
clear queue and invalidate rows

saving
  |
  | error
  v
keep operations so user can retry
```

Real anchors:

- `apps/studio/state/table-editor.tsx:239-360`
- `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

Fake teaching example:

```ts
// fake example: local workflow state
type QueueStatus = 'idle' | 'saving' | 'error'

type Operation =
  | { type: 'insert'; tempId: string; values: Record<string, unknown> }
  | { type: 'update'; rowId: string; patch: Record<string, unknown> }
  | { type: 'delete'; rowId: string }

const queue = proxy({
  status: 'idle' as QueueStatus,
  operations: [] as Operation[],
})
```

The point is to see why this does not belong entirely in React Query. It is not just fetched server data. It is the user's unfinished editing session.

## Invalidation Map

After a mutation, draw arrows from the write to every read that may be stale:

```text
save queued table edits
  |
  v
database rows changed
  |
  v
invalidate table rows query
  |
  v
grid reloads current rows
```

Fake teaching example:

```ts
// fake example: mutation invalidates affected read models
const mutation = useMutation({
  mutationFn: saveWidgetRows,
  onSuccess: (_result, variables) => {
    queryClient.invalidateQueries({
      queryKey: ['widget-rows', variables.projectRef, variables.widgetId],
    })
  },
})
```

## Visual Anti-Patterns

Mark these in red on your diagram:

- Server response copied into global UI state without a reason.
- Cache key omits filter, sort, page, role, or entity id.
- Mutation writes data but invalidates nothing.
- Valtio store owns data that should be refetched from the server.
- Component-local state survives route changes when it should reset.

## Practice

Pick one mutation under `apps/studio/data`. Draw:

1. Variables entering the mutation.
2. API or SQL boundary crossed by the mutation.
3. Query keys invalidated after success.
4. UI state changed before, during, and after the mutation.

Strong diagrams separate "what the server knows" from "what the user is currently doing."

