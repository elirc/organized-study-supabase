# Spaced Retrieval Review

This suite is for learners who remember by recalling, comparing, and revisiting material over time. It turns the codebase into short review loops that make knowledge durable.

Use this after reading any other suite. The point is not to consume more documentation. The point is to close the book, recall the system, then check yourself against real files.

## Files In This Suite

1. `01-daily-decks.md` gives short recall decks for a 30-day loop.
2. `02-compare-and-contrast-drills.md` teaches distinctions that prevent common mistakes.
3. `03-explain-from-memory.md` gives prompts for verbal and written recall.
4. `04-capstone-review-loops.md` combines recall, fake code, real code, and review.
5. `JOURNAL.md` gives a template for tracking recall accuracy over time.

## Retrieval Rules

- Try from memory first.
- Check the real file second.
- Correct your answer in a different color or separate note.
- Revisit hard cards after 1 day, 3 days, 7 days, and 14 days.

## Example Card

```md
Front:
What is the difference between React Query state and Valtio state in the table editor?

Back:
React Query owns server state like metadata and rows.
Valtio owns local workflow state like selected cells, panels, and queued unsaved edits.
Check: apps/studio/data/table-rows/table-rows-query.ts and apps/studio/state/table-editor.tsx.
```

The check file is part of the answer. Memory should stay tethered to code.
