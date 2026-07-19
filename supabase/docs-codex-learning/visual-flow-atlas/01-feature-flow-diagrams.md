# Feature Flow Diagrams

## The Core Table Editor Flow

Draw the table editor as one vertical path first:

```text
[Route]
apps/studio/pages/project/[ref]/editor/[id].tsx
  |
  | reads URL id and project ref
  v
[Hook]
useTableEditorQuery(...)
  |
  | loads selected entity metadata
  v
[Component]
TableGridEditor
  |
  | derives permissions and selected table behavior
  v
[Hook]
useTableRowsQuery(...)
  |
  | builds SQL and executes rows query
  v
[Boundary]
executeSql -> pg-meta query API -> database
```

Read this path in code:

- `apps/studio/pages/project/[ref]/editor/[id].tsx:14-24`
- `apps/studio/data/table-editor/table-editor-query.ts:43-58`
- `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-108`
- `apps/studio/data/table-rows/table-rows-query.ts:321-420`
- `apps/studio/data/sql/execute-sql-query.ts:51-195`

## Visual Rule: Small Page, Large Feature

The route file is intentionally small. It should answer:

- What route params exist?
- What layout wraps the page?
- What primary product component renders?

Fake teaching example:

```tsx
// fake example: page files should be orchestration, not the whole feature
export default function WidgetPage() {
  const { id } = useParams()
  const widgetId = id ? Number(id) : undefined

  return <WidgetWorkspace widgetId={widgetId} />
}

WidgetPage.getLayout = (page) => (
  <ProjectLayout>
    <WidgetLayout>{page}</WidgetLayout>
  </ProjectLayout>
)
```

If fake `WidgetPage` also fetched permissions, built SQL, rendered table cells, and handled saving, the visual map would become a knot. Studio often avoids that by pushing behavior into feature components, data hooks, stores, and API helpers.

## Draw Three Versions Of The Same Flow

### 1. Happy Path

```text
URL has id
  -> project exists
  -> table metadata loads
  -> rows query builds SQL
  -> SQL executes
  -> grid renders editable table if permissions allow
```

### 2. Missing Input Path

```text
URL id missing or invalid
  -> query enabled guard blocks request
  -> UI waits or renders fallback
```

Look for the guard in `apps/studio/data/table-editor/table-editor-query.ts`.

Fake teaching example:

```ts
// fake example: query guard shape
useQuery({
  queryKey: ['widget', projectRef, widgetId],
  queryFn: () => getWidget({ projectRef, widgetId }),
  enabled: Boolean(projectRef) && typeof widgetId === 'number' && !Number.isNaN(widgetId),
})
```

The visual lesson: guards belong near the query because route params and project state are often temporarily incomplete.

### 3. Permission Path

```text
selected entity
  -> permission hooks
  -> entity type checks
  -> editable boolean
  -> grid behavior
```

Real anchor: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`.

Fake teaching example:

```ts
// fake example: capability should be derived
const canEditByPermission = canUpdateRows || canUpdateColumns
const canEditByEntity = isBaseTable(entity) && !isSystemSchema(entity.schema)
const editable = canEditByPermission && canEditByEntity
```

Avoid drawing this as "user clicked edit, so editing is allowed." In Studio, product capability is derived from permissions, entity type, schema rules, and loaded state.

## Diagram Checklist

When your diagram is complete, it should include:

- One route file.
- One primary component.
- At least one React Query hook.
- At least one cache key or invalidation point.
- Any Valtio state that changes user workflow.
- Any API or SQL boundary.
- One error or missing-data fallback.

## Self-Grade

A strong visual explanation can answer:

- Why is the route file small?
- Where does metadata load before rows?
- Which part is server state?
- Which part is local interaction state?
- Where could a cache key bug show stale data?
- Where could a permission bug expose an unsafe action?

