# State Management Patterns

## State Tools In This Path

Studio mixes React local state, React Query server state, URL state, and Valtio UI state. The table editor is a strong training example because each state kind has a different owner.

## Example 1: Global Table Editor UI State

`apps/studio/state/table-editor.tsx:34-74` defines side panel and confirmation dialog unions. `apps/studio/state/table-editor.tsx:75-118` creates global table editor state and actions like `onAddTable`.

What to copy: use a small state machine for UI surfaces that many components need to open or close. The `open: 'none' | 'side-panel' | 'confirmation-dialog'` shape is easier to reason about than many independent booleans.

## Example 2: Table-Specific State Has Its Own Store

`apps/studio/state/table-editor-table.tsx:20-52` creates state for one table, including parsed table metadata and initial grid columns. `apps/studio/state/table-editor-table.tsx:83-93` owns selected row state.

What to copy: separate feature-global state from per-resource state. A table editor can have global side panels, but columns, selected rows, page, and filters belong to the selected table instance.

## Example 3: Local Storage Is An Explicit Persistence Boundary

`apps/studio/state/table-editor-table.tsx:40-49` reads saved grid state before creating columns. `apps/studio/state/table-editor-table.tsx:97-134` mutates column ordering and frozen state.

What to copy: persistence should be near the state it restores. A junior might put local storage reads in a component; this store keeps grid column persistence inside the table-state layer.

## Example 4: Queued Operations Are Product State, Not Just UI State

`apps/studio/data/table-rows/operation-queue-save-mutation.ts:72-82` sorts queued operations. `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117` saves them in one transaction. `apps/studio/components/grid/SupabaseGrid.tsx:82-87` overlays queued values onto fetched rows before rendering.

What to copy: when state represents pending database writes, treat it as product state with ordering, conflict resolution, and server invalidation rules.

## Weak Patterns Or Gaps

The table editor state path is powerful but distributed. A new engineer needs to read `apps/studio/state/table-editor.tsx`, `apps/studio/state/table-editor-table.tsx`, `apps/studio/components/grid/SupabaseGrid.tsx`, and queue utilities before changing queued edits safely.

## Practice Tasks

- Draw four boxes: URL state, local form state, Valtio UI state, React Query server state. Put each table editor variable in one box.
- Explain why `selectedRows` resets separately from `rowsPerPage`.
- Plan a "discard all queued changes" story and identify which state/actions must change.

## Interview Talking Points

- The repo uses React Query for server state and Valtio for coordinated client UI state.
- State is scoped by lifetime: form-local, table-specific, feature-global, or server-cached.
- Queued table edits are treated as a first-class workflow because they affect rendering, review UI, and database transactions.
