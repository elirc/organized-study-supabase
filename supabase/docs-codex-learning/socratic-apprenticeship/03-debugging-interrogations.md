# Debugging Interrogations

Debugging is questioning with evidence. This file gives reusable interrogation scripts for Studio.

## Script 1: Stale Data

Use when the UI shows old data after a change.

Ask:

- Which query loaded the stale data?
- What is the query key?
- Which mutation changed the underlying data?
- Does the mutation invalidate the exact key or a useful prefix?
- Did the mutation succeed before invalidation?
- Is local workflow state overriding fresh server data?

Fake teaching bug:

```ts
// fake example: mutation writes a row but invalidates the wrong key
await updateWidgetRow({ projectRef, widgetId, rowId, patch })
queryClient.invalidateQueries({ queryKey: ['widgets', projectRef] })
```

Potential fix shape:

```ts
// fake example: invalidate the read model that changed
queryClient.invalidateQueries({
  queryKey: ['widget-rows', projectRef, widgetId],
})
```

Real places to study:

- `apps/studio/data/table-rows/table-row-update-mutation.ts`
- `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

## Script 2: Query Runs Too Early

Use when a request fires with `undefined`, `NaN`, or an empty project ref.

Ask:

- Which params come from the route?
- Which params come from project context?
- Where are strings converted to numbers?
- Does the query hook have an `enabled` guard?
- Does the guard distinguish missing from valid falsy values?

Fake teaching bug:

```ts
// fake example: id 0 bug and undefined risk
enabled: !!projectRef && !!id
```

Better fake shape:

```ts
// fake example: explicit param readiness
enabled:
  typeof projectRef === 'string' &&
  typeof id === 'number' &&
  !Number.isNaN(id)
```

Real places to study:

- `apps/studio/pages/project/[ref]/editor/[id].tsx`
- `apps/studio/data/table-editor/table-editor-query.ts`

## Script 3: Edit Button Appears When It Should Not

Use when UI capability looks wrong.

Ask:

- Is the entity actually a table-like entity?
- Are permission checks loaded?
- Is the schema locked?
- Is the component using derived `editable`, or a separate boolean?
- Are loading states being treated as allowed states?

Fake teaching bug:

```ts
// fake example: optimistic permission mistake
const editable = selectedTable && !isLoadingPermissions
```

Better fake shape:

```ts
// fake example: derive from explicit conditions
const editable =
  Boolean(selectedTable) &&
  permissions.canEdit &&
  isTableLike(selectedEntity) &&
  !isSchemaLocked(selectedEntity.schema)
```

Real place to study:

- `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`

## Script 4: API Route Returns The Wrong Error

Use when a route returns 500 for a client mistake or leaks details.

Ask:

- Did the request use the allowed method?
- Did auth fail?
- Did body validation fail?
- Did downstream database execution fail?
- Which of those categories should be public?
- Which details should be logged but not returned?

Fake teaching code:

```ts
// fake example: bad public error behavior
catch (error) {
  return res.status(500).json({ error })
}
```

Better fake shape:

```ts
// fake example: stable public error
catch (error) {
  captureException(error)
  return res.status(500).json({
    error: { message: 'Unexpected server error' },
  })
}
```

Real places to study:

- `apps/studio/lib/api/apiWrapper.ts`
- `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`

## Debugging Output Template

Write this before changing code:

```md
Hypothesis:
The rows are stale because the save mutation invalidates a broad or wrong query key.

Evidence:
- Read hook:
- Query key:
- Mutation:
- Invalidation:

Disproof I tried:
- Manual refetch:
- Different table:
- Empty queue:

Smallest fix:

Test:
```

The template forces the bug to become specific.

