# Visual Flow Atlas Journal

Use this journal to save diagrams, corrections, and map-based discoveries.

## Entry Template

```md
Date:
Feature or file:
Diagram type: route / data / state / boundary / risk

Initial map:

Missing arrows I discovered:

Real files checked:

One risk I marked:

One correction I made:

Next diagram:
```

## Example Entry

```md
Date:
Feature or file: table editor row loading
Diagram type: data

Initial map:
route -> TableGridEditor -> row query -> SQL

Missing arrows I discovered:
metadata loads before rows, and row fetching uses parsed table information.

Real files checked:
- apps/studio/pages/project/[ref]/editor/[id].tsx
- apps/studio/data/table-editor/table-editor-query.ts
- apps/studio/data/table-rows/table-rows-query.ts

One risk I marked:
Query key composition is high risk because stale rows can appear if filters or sorting are omitted.

One correction I made:
I separated execution-only preflight behavior from data-shaping cache inputs.

Next diagram:
operation queue save flow
```

