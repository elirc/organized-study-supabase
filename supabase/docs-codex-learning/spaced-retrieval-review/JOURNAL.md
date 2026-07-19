# Spaced Retrieval Review Journal

Use this journal to track what you remembered, what you missed, and when to revisit it.

## Entry Template

```md
Date:
Deck or prompt:
Recall interval: same day / 1 day / 3 days / 7 days / 14 days

Answer from memory:

Real files checked:

Corrections:

Confidence after correction: low / medium / high

Next review date:
```

## Example Entry

```md
Date:
Deck or prompt: React Query versus Valtio
Recall interval: 3 days

Answer from memory:
React Query loads server data. Valtio stores selected cells and queue state.

Real files checked:
- apps/studio/data/table-rows/table-rows-query.ts
- apps/studio/state/table-editor.tsx

Corrections:
I forgot that per-table editor state also lives in table-editor-table.tsx, and that query invalidation after writes reconnects saved data to the server.

Confidence after correction: medium

Next review date:
7 days from now
```

