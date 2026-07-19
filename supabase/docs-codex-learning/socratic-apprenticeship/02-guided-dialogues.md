# Guided Dialogues

These sample dialogues model how to learn without being handed the answer too early.

## Dialogue 1: Query Enabled Guards

**Mentor:** What does the route provide to the query hook?

**Learner:** A project ref and an id from the URL.

**Mentor:** Are both values always ready on the first render?

**Learner:** No. The project can still be loading, and the URL id can be missing or invalid.

**Mentor:** Where should that uncertainty be handled?

**Learner:** In the query hook's `enabled` option, because that is the boundary before fetching.

Fake teaching code:

```ts
// fake example: incomplete guard
enabled: Boolean(projectRef && id)
```

**Mentor:** What subtle bug could this have?

**Learner:** If `id` can be `0`, `Boolean(projectRef && id)` disables a valid id. A stricter numeric check is clearer.

Better fake teaching code:

```ts
// fake example: explicit guard
enabled:
  typeof projectRef === 'string' &&
  typeof id === 'number' &&
  !Number.isNaN(id)
```

Real anchor: compare this reasoning with `apps/studio/data/table-editor/table-editor-query.ts`.

## Dialogue 2: Server State Versus Workflow State

**Mentor:** Should pending row edits live in React Query?

**Learner:** Maybe, because row data comes from the server.

**Mentor:** Are pending edits server data yet?

**Learner:** No. They are the user's local editing session before save.

**Mentor:** What state tool fits that?

**Learner:** Valtio, because the table editor has local interaction state and an operation queue.

Fake teaching code:

```ts
// fake example: suspicious server-state mixing
queryClient.setQueryData(['table-rows', tableId], rowsWithUnsavedDrafts)
```

Better fake teaching code:

```ts
// fake example: keep fetched rows and pending edits separate
const rows = useTableRowsQuery(...)
const { operationQueue } = useTableEditorStateSnapshot()
const visibleRows = applyDraftOperations(rows.data, operationQueue.operations)
```

This is a teaching shape, not a direct Studio implementation. The key idea is ownership: fetched data and unfinished edits have different lifecycles.

Real anchors:

- `apps/studio/data/table-rows/table-rows-query.ts`
- `apps/studio/state/table-editor.tsx`

## Dialogue 3: Permission-Derived UI

**Mentor:** If a user reaches a table editor URL, does that mean editing is allowed?

**Learner:** No. The URL only means they navigated there.

**Mentor:** What else must be checked?

**Learner:** Permissions, selected entity type, and schema rules.

**Mentor:** Where should a component get editability from?

**Learner:** Derived capability, not a route assumption.

Fake teaching code:

```ts
// fake example: weak capability
const editable = route.includes('/editor')
```

Better fake teaching code:

```ts
// fake example: derived capability
const editable =
  permissions.canEditTables &&
  isTableLike(entity) &&
  !isSchemaLocked(entity.schema)
```

Real anchor: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`.

## Dialogue 4: API Validation

**Mentor:** What does the pg-meta query route do with the request body?

**Learner:** It reads a query and passes it to execution.

**Mentor:** What should be true before SQL execution?

**Learner:** The method should be allowed, auth should be handled, and the body should have a valid string query.

**Mentor:** If `query` is missing, is that a database error?

**Learner:** No. It is a client request error, so it should be 400.

Fake teaching code:

```ts
// fake example: categorize errors before execution
if (!('query' in req.body)) {
  return res.status(400).json({ error: { message: 'Missing query' } })
}
```

Real anchor: `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`.

## Dialogue Practice Prompt

Use this prompt with Codex:

```text
I want to understand the operation queue save path.
Use guided dialogue. Ask me a question, wait for my answer, and only give hints that point to files.
Start with apps/studio/state/table-editor.tsx and apps/studio/data/table-rows/operation-queue-save-mutation.ts.
```

