# Capstone Review Loops

These loops combine memory, fake code, real code, and review. Use one loop at the end of each week.

## Loop 1: Table Editor Read Path

### Step 1: Recall

Write the table editor read path from memory:

```text
route -> metadata -> component -> rows -> SQL/API -> grid
```

### Step 2: Fake Code

Write fake code that models the flow:

```ts
// fake example
function TablePage() {
  const id = readRouteId()
  return <TableWorkspace id={id} />
}

function TableWorkspace({ id }: { id?: number }) {
  const entity = useEntityQuery({ id })
  const rows = useRowsQuery({ table: entity.data })
  return <Grid entity={entity.data} rows={rows.data} />
}
```

### Step 3: Check Real Files

- `apps/studio/pages/project/[ref]/editor/[id].tsx`
- `apps/studio/data/table-editor/table-editor-query.ts`
- `apps/studio/data/table-rows/table-rows-query.ts`

### Step 4: Correct The Fake Code

Add missing details:

- Project ref.
- Enabled guards.
- Permission-derived editability.
- Layout.
- Error or missing table fallback.

## Loop 2: Write Path And Operation Queue

### Step 1: Recall

Write what happens when a user edits multiple rows and saves.

### Step 2: Fake Code

```ts
// fake example
async function savePendingEdits(queue: Operation[]) {
  if (queue.length === 0) return
  const ordered = orderOperations(queue)
  await executeSql(buildTransaction(ordered))
  invalidateRows()
}
```

### Step 3: Check Real Files

- `apps/studio/state/table-editor.tsx`
- `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

### Step 4: Review Risk

Answer:

- What if operation order changes?
- What if `executeSql` is called once per operation?
- What if the queue clears before success?
- What if rows are not invalidated?

## Loop 3: API Route Safety

### Step 1: Recall

List request checks in order:

```text
method -> auth/wrapper -> body -> execution -> public error
```

### Step 2: Fake Code

```ts
// fake example
async function handle(req, res) {
  if (req.method !== 'POST') return methodNotAllowed(res)
  const body = parseBody(req.body)
  const result = await executeQuery(body.query)
  return res.status(200).json(result)
}
```

### Step 3: Check Real Files

- `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`
- `apps/studio/lib/api/apiWrapper.ts`
- `apps/studio/data/sql/execute-sql-query.ts`

### Step 4: Write Tests From Memory

Fake teaching test list:

```md
- GET returns 405.
- POST missing query returns 400.
- POST numeric query returns 400.
- POST valid query calls executeQuery.
- Thrown unexpected error returns stable 500.
```

## Loop 4: One-Page Senior Review

Pick any proposed change from `docs-codex-learning/user-story-build-path/01-stories.md`.

Write a one-page review:

```md
Change:

Files:

Existing pattern copied:

Boundaries touched:

State ownership:

Cache behavior:

Permission/auth behavior:

Failure paths:

Test plan:

What I would refuse:
```

Fake example:

```md
Change:
Add "discard all queued changes" to the operation queue side panel.

Boundaries touched:
Valtio queue state and destructive UI confirmation. No API boundary unless save behavior changes.

What I would refuse:
Clearing the queue on panel close, clearing while save is pending, or clearing without confirmation.
```

This loop is the final test: can you explain risk before touching code?

