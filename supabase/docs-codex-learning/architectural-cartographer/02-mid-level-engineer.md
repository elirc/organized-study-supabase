# Mid-Level Engineer Guide

## Architecture Diagram

```text
Browser
  |
  | Next.js page route
  v
apps/studio/pages/project/[ref]/editor/[id].tsx
  |
  | React component props and layout
  v
TableGridEditor + SupabaseGrid
  |
  | UI state                      | server state
  v                               v
Valtio stores                     React Query hooks
state/table-editor.tsx            data/table-editor/*
state/table-editor-table.tsx      data/table-rows/*
                                  |
                                  | typed SQL execution
                                  v
data/sql/execute-sql-query.ts
                                  |
                                  | openapi-fetch POST
                                  v
pages/api/platform/pg-meta/[ref]/query
                                  |
                                  | self-hosted or platform pg-meta
                                  v
Postgres metadata/query service
```

## Type System Deep Dive

The table editor uses discriminated unions to make database entity behavior explicit. `Entity` is defined as a union in `apps/studio/data/table-editor/table-editor-types.ts:55-58`, and type guards such as `isTableLike`, `isForeignTable`, and `isView` narrow behavior in UI code (`apps/studio/data/table-editor/table-editor-types.ts:59-96`).

The mid-level move is to notice that type guards are product rules. A foreign table exists in the entity model, but is not treated as editable table-like data in `isTableLike`. That distinction later affects `editable` in `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:103-108`.

## State Management Deep Dive

The table editor splits state into two homes:

- Global table editor workflow state: side panels, confirmation dialogs, operation queue in `apps/studio/state/table-editor.tsx:75-118`, `apps/studio/state/table-editor.tsx:239-360`.
- Per-table grid state: selected rows, columns, page, filters, saved grid layout in `apps/studio/state/table-editor-table.tsx:20-206`.

This split matters because side panels can belong to the overall editor, while column order and selected rows belong to a specific table.

## API Contract Map

| Boundary | Contract | Evidence |
| --- | --- | --- |
| UI route -> data hook | `{ projectRef, connectionString, id }` | `apps/studio/pages/project/[ref]/editor/[id].tsx:19-24` |
| Metadata hook -> SQL executor | `SafeSqlFragment` from pg-meta | `apps/studio/data/table-editor/table-editor-query.ts:26-35` |
| Row query -> SQL executor | table, filters, sorts, pagination | `apps/studio/data/table-rows/table-rows-query.ts:321-382` |
| Fetcher -> platform API | OpenAPI typed path and headers | `apps/studio/data/fetchers.ts:30-43`, `apps/studio/data/fetchers.ts:87-132` |
| API route -> handler | method switch and auth wrapper | `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:8-20` |

## Component Interaction Map

`TableEditorPage` loads table metadata and sets tabs (`apps/studio/pages/project/[ref]/editor/[id].tsx:33-52`). It renders `TableGridEditor`, which calculates editability, wraps the selected entity in `TableEditorTableStateContextProvider`, renders `SupabaseGrid`, and keeps `SidePanelEditor` available (`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:119-209`).

## Full-Stack Feature Trace

Feature: load and edit rows in the table editor.

1. UI route reads params: `apps/studio/pages/project/[ref]/editor/[id].tsx:14-24`.
2. Metadata hook calls pg-meta SQL: `apps/studio/data/table-editor/table-editor-query.ts:18-38`.
3. Grid renders once selected table exists: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:170-193`.
4. Row query prefetches entity and converts it to grid table shape: `apps/studio/data/table-rows/table-rows-query.ts:336-345`.
5. SQL is generated with filters, sorts, and pagination: `apps/studio/data/table-rows/table-rows-query.ts:359-369`.
6. SQL executor posts to pg-meta query endpoint: `apps/studio/data/sql/execute-sql-query.ts:136-149`.
7. API route accepts POST and calls `executeQuery`: `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:23-37`.
8. Mutation invalidates rows after update: `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94`.
9. UI receives fresh cached data through React Query.

## Diff Reading Exercise

Hypothetical diff: someone adds `preflightCheck` to the React Query key in `useTableRowsQuery`.

Read `apps/studio/data/table-rows/table-rows-query.ts:401-403`. The comment says preflight controls how the query executes, not what data is returned. A mid-level review should ask: "Will this create duplicate cache entries for identical data?" and "Could toggling preflight cause unnecessary refetches or stale UI?" A strong review would request a test or a comment update if behavior changes.

## Non-Obvious Patterns

- SQL cost guard before execution: `apps/studio/data/sql/execute-sql-query.ts:105-134`.
- Request IDs added to every typed API call: `apps/studio/data/fetchers.ts:52-64`.
- Permission-controlled editability instead of hiding controls by route alone: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61`.
- Transactional operation queue for multiple edits: `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`.

## Mid-Level Socratic Checkpoint

1. Why is table editor UI state split across two Valtio stores?
2. What belongs in a React Query key?
3. Why does `executeSql` check SQL byte size?
4. What does operation queue sorting protect against?
5. Where are permissions checked before editing?
6. What happens if a mutation forgets to invalidate rows?
7. Why is a self-hosted query helper separate from platform fetchers?
8. What makes `SafeSqlFragment` an architectural signal?

## How To Self-Grade

Strong answers cite at least one file per claim and explain trade-offs. For example, question 4 should mention deletes before adds before edits in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:72-82` and transaction rollback in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-87`.

