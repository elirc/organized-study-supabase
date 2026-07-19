# React Query And Server State

## Lesson Goal

Learn how the repo loads, caches, guards, and invalidates server data.

## Concept 1: Server State Is Not UI State

Codebase examples:

- `apps/studio/data/table-editor/table-editor-query.ts`: table metadata server state.
- `apps/studio/data/table-rows/table-rows-query.ts`: table row server state.
- `apps/studio/state/table-editor.tsx`: local editor workflow state.

Fake teaching example:

```tsx
// fake example
const projectQuery = useQuery({
  queryKey: ['project', projectRef],
  queryFn: () => fetchProject(projectRef),
})

const [isPanelOpen, setIsPanelOpen] = useState(false)
```

Teaching point:

React Query owns data fetched from the server. React state or Valtio owns local interaction.

## Concept 2: Query Keys Name Cached Data

Codebase examples:

- `apps/studio/data/table-editor/table-editor-query.ts`: query key includes project and table id.
- `apps/studio/data/table-rows/table-rows-query.ts`: query key includes data-shaping table row inputs.

Fake teaching example:

```ts
// fake example
const projectRowsKey = ['project-rows', projectRef, tableId, filters, sort, page]
```

Teaching point:

If a value changes the returned data, it belongs in the key. If it only changes how the request is executed, it may not belong in the key.

Practice:

1. Read the comment around `preflightCheck` in `apps/studio/data/table-rows/table-rows-query.ts`.
2. Explain why preflight is excluded from the query key.
3. List three values that should be included because they change returned rows.

## Concept 3: Enabled Guards Prevent Bad Requests

Codebase example: `apps/studio/data/table-editor/table-editor-query.ts`

`useTableEditorQuery` waits until `projectRef` and `id` exist, and `id` is not `NaN`.

Fake teaching example:

```ts
// fake example
useQuery({
  queryKey: ['widget', projectRef, widgetId],
  queryFn: () => getWidget({ projectRef, widgetId }),
  enabled:
    typeof projectRef === 'string' &&
    typeof widgetId === 'number' &&
    !Number.isNaN(widgetId),
})
```

Teaching point:

Routes and project context can be incomplete on first render. Query hooks should defend their server boundary.

Practice:

Write fake enabled logic for `{ orgSlug?: string; projectId?: number }`.

## Concept 4: Query Functions Should Be Boring

Codebase example: `apps/studio/data/table-editor/table-editor-query.ts`

`getTableEditor` validates id, builds SQL, executes it, and returns the entity result.

Fake teaching example:

```ts
// fake example
async function getWidget({ projectRef, widgetId }, signal) {
  if (widgetId === undefined) throw new Error('widgetId is required')

  const response = await fetch(`/api/projects/${projectRef}/widgets/${widgetId}`, { signal })
  const json = await response.json()
  return json.widget
}
```

Teaching point:

Keep query functions focused on data loading. UI decisions should usually happen in components.

## Concept 5: Dependent Queries

Codebase example: `apps/studio/data/table-rows/table-rows-query.ts`

`getTableRows` prefetches table metadata before row SQL is built. Rows depend on entity metadata.

Fake teaching example:

```ts
// fake example
async function getWidgetRows({ queryClient, projectRef, widgetId }) {
  const widget = await queryClient.fetchQuery(widgetOptions(projectRef, widgetId))
  if (!widget) throw new Error('Widget not found')

  return fetchRowsForWidget(widget)
}
```

Teaching point:

Some data cannot load correctly until another piece of data is known.

Practice:

Name one reason table rows need table metadata before SQL generation.

## Concept 6: Mutations And Invalidation

Codebase examples:

- `apps/studio/data/table-rows/table-row-update-mutation.ts`
- `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

Fake teaching example:

```ts
// fake example
const mutation = useMutation({
  mutationFn: updateWidget,
  onSuccess: (_data, variables) => {
    queryClient.invalidateQueries({
      queryKey: ['widget-rows', variables.projectRef, variables.widgetId],
    })
  },
})
```

Teaching point:

After a write, cached reads may be stale. Invalidation tells React Query to refresh affected data.

Practice:

Design an invalidation key for fake `saveInvoiceLineItems({ projectRef, invoiceId })`.

