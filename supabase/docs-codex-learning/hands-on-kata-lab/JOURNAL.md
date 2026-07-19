# Hands-On Kata Lab Journal

Use this journal to keep each kata small, explicit, and evidence-based.

## Entry Template

```md
Date:
Kata:
Files inspected:

Goal:

Fake code or sketch:

Real pattern I compared against:

What I would change if implementing:

Test or manual check:

What I deliberately did not change:

Next kata:
```

## Example Entry

```md
Date:
Kata: Extract A Pure Derivation
Files inspected:
- apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx

Goal:
Practice deriving a read-only reason without changing editability behavior.

Fake code or sketch:
getReadOnlyReason({ canEditTables, canEditColumns, isTableLike, isSchemaLocked })

Real pattern I compared against:
The component already derives editability from permissions and entity capability.

What I would change if implementing:
Add display-only reason text near the grid chrome while preserving the existing editable boolean.

Test or manual check:
Editable table, no permission, view selected, locked schema, loading state.

What I deliberately did not change:
Permission hooks, query hooks, SQL behavior, and route behavior.

Next kata:
Permission rendering test
```

