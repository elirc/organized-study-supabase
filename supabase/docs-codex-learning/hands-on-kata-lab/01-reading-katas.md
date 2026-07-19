# Reading Katas

Each reading kata has a concrete output. Do not just read and nod. Produce a note, map, table, or explanation.

## Kata 1: Route File In 20 Minutes

**Read:** `apps/studio/pages/project/[ref]/editor/[id].tsx`

**Output:** A five-line route summary.

Template:

```md
Route:
Params:
Primary component:
Layout:
Question I still have:
```

Fake completed example:

```md
Route: /project/:ref/editor/:id
Params: table/entity id from URL, project from project context
Primary component: TableGridEditor
Layout: DefaultLayout -> EditorBaseLayout -> TableEditorLayout
Question I still have: Where does row data load after metadata?
```

Self-check:

- Did you distinguish route params from project context?
- Did you mention layout?
- Did your question point to the next file to read?

## Kata 2: Query Hook Dissection

**Read:** `apps/studio/data/table-editor/table-editor-query.ts`

**Output:** Fill this table:

| Part | What It Does |
| --- | --- |
| Variables | |
| Query key | |
| Query function | |
| Enabled guard | |
| Error behavior | |

Fake teaching example:

```ts
// fake example: dissect this shape
useQuery({
  queryKey: ['widget', projectRef, id],
  queryFn: () => getWidget({ projectRef, id }),
  enabled: projectRef !== undefined && id !== undefined,
})
```

Questions:

- Does the key include every data-shaping input?
- Does `enabled` prevent invalid requests?
- Should errors be transformed here or closer to the API?

## Kata 3: Component Contract

**Read:** `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`

**Output:** Write the component contract in plain English:

```md
This component receives:
This component derives:
This component renders:
This component must not assume:
```

Fake teaching example:

```tsx
// fake example: component contract
function WidgetEditor({ widgetId, projectRef }: Props) {
  const permissions = useWidgetPermissions(projectRef)
  const { data } = useWidgetQuery({ projectRef, widgetId })
  const editable = permissions.canUpdate && data?.kind === 'editable-widget'

  return <WidgetGrid widget={data} editable={editable} />
}
```

The lesson: identify inputs, derived capability, rendered behavior, and unsafe assumptions.

## Kata 4: Store Action Trace

**Read:** `apps/studio/state/table-editor.tsx`

**Output:** Trace one operation queue action from intent to state change.

Template:

```md
Action:
User intent:
State read:
State written:
Conflict rule:
UI consequence:
```

Fake teaching example:

```ts
// fake example: conflict-aware queue
function addUpdate(rowId: string, patch: Patch) {
  removePendingDeleteFor(rowId)
  mergeWithExistingUpdate(rowId, patch)
}
```

Self-check:

- Did you find whether conflicts are resolved before or after insertion?
- Did you note what happens to queue status?
- Did you separate queue state from fetched rows?

## Kata 5: API Route Classification

**Read:** `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`

**Output:** Classify possible outcomes.

| Scenario | Expected Category |
| --- | --- |
| GET request | 405 method error |
| No auth/session where required | 401 auth error |
| Missing query body | 400 client error |
| Valid SQL with database failure | database/pg-meta error |
| Handler throws unexpectedly | 500 server error |

This kata prepares you for user-story work around validation and error contracts.

