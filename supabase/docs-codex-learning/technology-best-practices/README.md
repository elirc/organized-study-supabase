# Technology Best Practices

This suite explains how this repository uses its main technologies in real code. It is not a generic React or TypeScript guide. Every major point is tied to files in this repo.

Use it one technology at a time. For example, study React Query by reading `apps/studio/data/table-editor/table-editor-query.ts`, then `apps/studio/data/table-rows/table-rows-query.ts`, then one mutation file.

This differs from the architecture suite because it organizes learning by technology rather than by feature flow.

Turn patterns into practice tasks by picking one existing file, explaining its pattern out loud, then planning a tiny change that would reuse the same pattern without broad refactoring.

## Focused Pattern Files

This repo is large enough that the most useful technology guidance deserves a second pass by concern:

- `patterns/react-patterns.md` teaches route, layout, component, and form composition in Studio.
- `patterns/typescript-patterns.md` teaches discriminated unions, type guards, broad dynamic boundaries, and exhaustive checks.
- `patterns/state-management-patterns.md` teaches Valtio state ownership, table-specific state, and queued operations.
- `patterns/api-and-database-patterns.md` teaches API wrappers, openapi-fetch middleware, pg-meta SQL execution, and self-hosted query behavior.
- `patterns/testing-patterns.md` teaches unit, API-wrapper, SQL-generation, and Playwright coverage patterns.

Read these after `02-real-code-patterns.md`. They are designed as "what should I copy when building nearby code?" guides, not replacement architecture docs.
