# Explain From Memory

Use these prompts after reading, not during reading. Close the file, explain the concept, then check the listed anchors.

## Prompt 1: Explain The Table Editor In 90 Seconds

Include:

- Route file.
- Selected entity id.
- Metadata query.
- Row query.
- Permission-derived editability.
- Operation queue.
- SQL execution boundary.

Check:

- `apps/studio/pages/project/[ref]/editor/[id].tsx`
- `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`
- `apps/studio/data/table-editor/table-editor-query.ts`
- `apps/studio/data/table-rows/table-rows-query.ts`
- `apps/studio/state/table-editor.tsx`
- `apps/studio/data/sql/execute-sql-query.ts`

Strong answer shape:

```text
The page reads a table/entity id and renders the table editor inside product layout.
Metadata loads first, then row fetching uses that metadata to build the query.
React Query owns loaded data. Valtio owns local editor workflow and queued edits.
Editability is derived from permissions and entity type.
SQL execution crosses the pg-meta boundary and includes safety behavior like preflight.
```

## Prompt 2: Explain Why Query Keys Matter

Include:

- Returned data.
- Data-shaping inputs.
- Execution-only inputs.
- Stale data.
- Cache fragmentation.

Fake teaching example:

```ts
// fake example
const key = ['rows', projectRef, tableId, filters, sort, page]
```

Strong answer:

```text
A query key names the data in the cache. If filters or sort are missing, two different result sets can share one cache entry and show stale or wrong rows. If execution-only flags are included even though returned data is identical, the cache fragments and refetches unnecessarily.
```

## Prompt 3: Explain Operation Queue Save

Include:

- Pending edits.
- Operation order.
- Transaction.
- SQL execution.
- Cache invalidation.
- Error behavior.

Fake teaching example:

```ts
// fake example
const transaction = buildTransaction(orderOperations(queue))
await executeSql(transaction)
queryClient.invalidateQueries({ queryKey: ['rows', projectRef, tableId] })
```

Strong answer:

```text
The queue represents unsaved local edits. Save converts them into ordered SQL operations and executes them as one transaction so partial saves are avoided. On success, rows are invalidated so the grid reloads from the database. On failure, the queue should remain available for retry.
```

## Prompt 4: Explain API Error Categories

Include:

- 400 invalid client request.
- 401 auth failure.
- 405 method not allowed.
- 500 unexpected server failure.
- Database execution errors.

Fake teaching example:

```ts
// fake example
if (req.method !== 'POST') return status(405)
if (!session) return status(401)
if (!validBody(req.body)) return status(400)
```

Strong answer:

```text
Errors should be classified before execution when possible. A missing body field is not a database failure. Auth failures should remain distinct. Unexpected server errors should be logged privately and returned with stable public messages.
```

## Prompt 5: Explain How You Would Review A Small UX Diff

Scenario:

```text
A diff adds read-only reason text to the table editor.
```

Include:

- Does it preserve `editable` behavior?
- Does it reuse existing UI patterns?
- Does it avoid hook order changes?
- Does it distinguish permission and entity causes?
- What manual states should be checked?

Fake teaching checklist:

```md
- Editable table with permission: no warning.
- Table without permission: permission reason.
- View selected: entity-type reason.
- Locked schema: schema-lock reason.
- Loading state: no misleading message.
```

