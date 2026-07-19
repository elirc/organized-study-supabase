# Refactor Katas

These exercises teach how to improve code without changing behavior accidentally. Many are fake-code-first because refactoring real app code should be boring in the best way.

## Kata 1: Extract A Pure Derivation

**Skill:** Move branching into a pure helper when it improves readability.

Fake starting code:

```tsx
// fake example: too much inline branching
const readOnlyReason =
  !canEditTables && !canEditColumns
    ? 'permission'
    : !isTableLike(entity)
      ? 'entity-type'
      : isSchemaLocked(entity.schema)
        ? 'schema-lock'
        : null
```

Fake refactor:

```ts
// fake example: pure derivation
type ReadOnlyReason = 'permission' | 'entity-type' | 'schema-lock' | null

function getReadOnlyReason(input: {
  canEditTables: boolean
  canEditColumns: boolean
  isTableLike: boolean
  isSchemaLocked: boolean
}): ReadOnlyReason {
  if (!input.canEditTables && !input.canEditColumns) return 'permission'
  if (!input.isTableLike) return 'entity-type'
  if (input.isSchemaLocked) return 'schema-lock'
  return null
}
```

Real practice target:

- Read `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`.
- Identify one derived boolean or reason string.
- Decide whether extraction would help or just add indirection.

Self-check:

- Did behavior remain identical?
- Is the helper easier to test?
- Is the helper local enough to avoid becoming a vague utility?

## Kata 2: Replace Boolean Soup With A Named State

**Skill:** When multiple booleans describe one UI mode, name the mode.

Fake starting code:

```ts
// fake example: mode hidden in booleans
const showPanel = selectedRow && !confirmingDelete && !saving
const showConfirm = selectedRow && confirmingDelete && !saving
const disabled = saving || !selectedRow
```

Fake refactor:

```ts
// fake example: mode is explicit
type EditorMode =
  | { type: 'idle' }
  | { type: 'editing'; rowId: string }
  | { type: 'confirm-delete'; rowId: string }
  | { type: 'saving'; rowId: string }
```

Real practice target:

- Read the UI state shape in `apps/studio/state/table-editor.tsx`.
- Find where explicit state types already prevent impossible combinations.

Self-check:

- Did the refactor remove impossible states?
- Did it make rendering conditions clearer?
- Did it avoid touching server data ownership?

## Kata 3: Narrow A Dynamic Boundary

**Skill:** Keep dynamic database shapes broad only at the boundary, then narrow where possible.

Fake starting code:

```ts
// fake example: dynamic data leaks everywhere
function renderCell(row: any, column: any) {
  return String(row[column.name])
}
```

Fake refactor:

```ts
// fake example: still dynamic, but boundary is named
type DynamicRow = Record<string, unknown>

type GridColumn = {
  name: string
  format?: 'text' | 'number' | 'json'
}

function getCellValue(row: DynamicRow, column: GridColumn): unknown {
  return row[column.name]
}
```

Real practice targets:

- `apps/studio/data/table-rows/table-row-update-mutation.ts`
- `apps/studio/data/table-editor/table-editor-types.ts`

Self-check:

- Did you avoid pretending database rows have a fixed shape?
- Did you still make the boundary easier to reason about?
- Did you keep the broad type close to the dynamic input?

## Kata 4: Protect A Refactor With A Characterization Test

**Skill:** Before changing risky code, write a test that describes current behavior.

Fake behavior:

```ts
// fake example: current operation order
const ordered = orderOperations([
  { type: 'update', rowId: 'a' },
  { type: 'delete', rowId: 'b' },
  { type: 'insert', tempId: 'c' },
])

expect(ordered.map((op) => op.type)).toEqual(['delete', 'insert', 'update'])
```

Real practice target:

- `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

Self-check:

- Did the test protect a real contract?
- Did it avoid snapshotting huge SQL?
- Did it assert order or call count in a stable way?

