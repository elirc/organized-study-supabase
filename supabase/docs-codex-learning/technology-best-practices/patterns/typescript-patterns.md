# TypeScript Patterns

## Where TypeScript Matters Most

The highest-value TypeScript in this learning path lives around database entity modeling, query variables, SQL safety, and queued operation handling.

## Example 1: Discriminated Entity Union

`apps/studio/data/table-editor/table-editor-types.ts:19-55` models tables, partitioned tables, views, materialized views, and foreign tables with an `entity_type` discriminator.

```ts
export interface Table extends Omit<PGTable, 'columns'> {
  entity_type: ENTITY_TYPE.TABLE
  columns: SafePostgresColumn[]
}

export type Entity = Table | PartitionedTable | View | MaterializedView | ForeignTable
```

What to copy: when runtime behavior differs by kind, use a discriminated union instead of a wide object with many optional fields.

What a senior notices: this is not just autocomplete. It controls editability, side panels, table menu behavior, and safer narrowing before writing SQL.

## Example 2: Type Guards Encode Product Rules

`apps/studio/data/table-editor/table-editor-types.ts:59-96` includes guards such as `isTableLike`, `isForeignTable`, and `isViewLike`. The comment at `apps/studio/data/table-editor/table-editor-types.ts:67-70` states that foreign tables are not table-like.

What to copy: type guards should encode product truth, not just TypeScript convenience. If a new database entity type is added, this file is a decision point.

## Example 3: Safe SQL Type Boundary

`apps/studio/data/sql/execute-sql-query.ts:28-44` requires `sql: SafeSqlFragment` in `ExecuteSqlVariables`. `apps/studio/data/table-rows/operation-queue-save-mutation.ts:28-69` returns `SafeSqlFragment` from each operation-specific SQL generator.

What to copy: represent dangerous data with a special type at the boundary. The table editor can build dynamic SQL, but callers must come through helpers that produce the safer fragment type.

## Example 4: Exhaustive Operation Handling

`apps/studio/data/table-rows/operation-queue-save-mutation.ts:28-69` switches on `QueuedOperationType`, then assigns the default branch to `never`.

```ts
default: {
  const _exhaustiveCheck: never = operation
  throw new Error(`Unknown operation: ${(_exhaustiveCheck as { type: string }).type}`)
}
```

What to copy: when adding a union member, force the compiler to reveal every place that must understand it.

## Weak Patterns Or Gaps

Some boundaries must stay broad because table rows are user-defined database records. `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/RowEditor/RowEditor.tsx:26-33` and `apps/studio/data/table-rows/operation-queue-save-mutation.ts:46-47` use dynamic payloads. That is acceptable for a generic table editor, but stronger validation should happen before SQL generation.

## Practice Tasks

- Explain why `ForeignTable` is included in `Entity` but excluded from `TableLike`.
- Sketch how adding a `QueuedOperationType.TRUNCATE_TABLE` would fail compilation until handled.
- Find one `any` in a row-editing path and write what runtime validation would compensate for it.

## Interview Talking Points

- TypeScript is used to encode database entity capabilities, not just object shapes.
- The repo uses type guards to keep UI behavior aligned with product rules.
- Dynamic row editing forces some broad types, so the best safety moves to SQL builders, validation, and tests.
