# React, TypeScript, And Next Tutorial Journal

Use this journal to connect technology concepts to concrete repo files.

## Entry Template

```md
Date:
Lesson:
Technology concept:
Repo file studied:

Real pattern I observed:

Fake code I wrote:

What TypeScript or React protected:

Runtime behavior:

Test idea:

Next concept:
```

## Example Entry

```md
Date:
Lesson: React Query And Server State
Technology concept: enabled guard
Repo file studied: apps/studio/data/table-editor/table-editor-query.ts

Real pattern I observed:
The hook waits for projectRef and numeric id before fetching.

Fake code I wrote:
useWidgetQuery with enabled guard for projectRef and widgetId.

What TypeScript or React protected:
TypeScript marks inputs optional, which reminds the hook to guard missing values.

Runtime behavior:
The query should not fire while route/project values are incomplete.

Test idea:
Invalid id should keep query disabled.

Next concept:
Query key composition.
```

