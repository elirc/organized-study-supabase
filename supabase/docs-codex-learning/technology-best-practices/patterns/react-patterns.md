# React And Next.js Patterns

## Where React Appears

Studio is a Next.js Pages Router app. The most useful learning path is `apps/studio/pages/project/[ref]/editor/[id].tsx` -> `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx` -> `apps/studio/components/grid/SupabaseGrid.tsx` -> side panel editors.

## Example 1: Route Page As A Thin Coordinator

`apps/studio/pages/project/[ref]/editor/[id].tsx:14-24` reads URL params, normalizes `id`, loads the selected table, and passes only the loading/data contract to `TableGridEditor`.

```tsx
const { id: _id, ref: projectRef } = useParams()
const id = _id ? Number(_id) : undefined

const { data: selectedTable, isPending: isLoading } = useTableEditorQuery({
  projectRef: project?.ref,
  connectionString: project?.connectionString,
  id,
})
```

What to copy: keep route pages small. Let them translate routing context into typed props instead of becoming the feature implementation.

What to watch: `Number(_id)` is a boundary conversion. Any feature that depends on table IDs should preserve the `undefined` state until the route is valid.

## Example 2: Page-Level Layout Instead Of Global Feature Chrome

`apps/studio/pages/project/[ref]/editor/[id].tsx:57-67` uses `getLayout` to compose `DefaultLayout`, `EditorBaseLayout`, `TableEditorMenu`, and `TableEditorLayout`.

This keeps table editor navigation out of `_app`, where it would become global noise. A junior might see only wrapper components. A mid-level engineer should notice that layout ownership follows product surface ownership.

## Example 3: Permission-Aware UI

`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61` derives edit permission from `useAsyncCheckPermissions`. `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:103-108` combines permission, entity type, and protected schema checks into `editable`.

```tsx
const isReadOnly = !canEditTables && !canEditColumns
const canEditViaTableEditor = isTableSelected && !isSchemaLocked
const editable = !isReadOnly && canEditViaTableEditor
```

What to copy: derive write capability from explicit conditions near the feature boundary. Do not hide buttons in one component while letting child components assume editing is allowed.

## Example 4: Grid As Composition Boundary

`apps/studio/components/grid/SupabaseGrid.tsx:53-80` owns the row query and query behavior, while `apps/studio/components/grid/SupabaseGrid.tsx:88-115` composes header, grid body, footer, and shortcuts.

What to copy: put data needed by the whole grid at the grid boundary. Pass rendered rows to lower-level pieces. This lets row overlays from queued operations happen once in `apps/studio/components/grid/SupabaseGrid.tsx:82-87`.

## Example 5: Side Panel Form Local State

`apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/RowEditor/RowEditor.tsx:51-65` keeps form errors, row fields, selected editor mode, loading state, and create-more behavior local to the panel. `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/RowEditor/RowEditor.tsx:125-162` validates, constructs payload, and delegates persistence through `saveChanges`.

What to copy: use local React state for temporary form state that should disappear when the panel closes. Escalate state to Valtio only when multiple table-editor components need to coordinate.

## Weak Patterns Or Gaps

`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:114-117` explicitly notes that `SupabaseGrid` needs future decomposition. The risk is that feature changes can land in a large coordinator rather than in smaller header/body/footer modules.

## Practice Tasks

- Explain why `TableEditorPage` should not directly render `SupabaseGrid`.
- Add a doc-only plan for surfacing a read-only reason near `editable` without changing hook order.
- Trace how a row editor save moves from local state to `saveChanges`.

## Interview Talking Points

- Studio uses Next.js Pages Router with per-page layouts to keep product chrome scoped.
- React components derive permissions and editability before rendering children.
- The table grid is a useful but heavy composition boundary, and the code already signals a future refactor target.
