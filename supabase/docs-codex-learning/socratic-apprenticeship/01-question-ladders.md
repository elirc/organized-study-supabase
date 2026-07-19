# Question Ladders

A question ladder moves from observation to judgment. Do not skip the low rungs. Senior reasoning is often basic evidence plus better consequences.

## Ladder 1: Reading A Page File

Use on `apps/studio/pages/project/[ref]/editor/[id].tsx`.

### Observation

- What route does the file represent?
- Which params are read from the URL?
- Which values are converted before use?
- What component is rendered?
- What layout wraps the page?

### Interpretation

- Why is the page file small?
- What behavior is intentionally delegated?
- What would become harder if data fetching lived directly in the page?

### Judgment

- If you added a new table editor banner, should it live in the route file, layout, or feature component?
- What evidence would decide?

Fake teaching example:

```tsx
// fake example: page as coordinator
function WidgetPage() {
  const { widgetId } = useParams()
  return <WidgetWorkspace widgetId={Number(widgetId)} />
}
```

Question: what is missing? A strong answer notices invalid params and loading project context, not just missing CSS.

## Ladder 2: Reading A Query Hook

Use on:

- `apps/studio/data/table-editor/table-editor-query.ts`
- `apps/studio/data/table-rows/table-rows-query.ts`

### Observation

- What variables enter the hook?
- What is the query key?
- What does the query function fetch?
- What enables or disables the query?
- What error cases are explicit?

### Interpretation

- Which variables change returned data?
- Which variables only change how execution happens?
- Why might the hook prefetch another query first?

### Judgment

- What stale-data bug would happen if one key input were omitted?
- What unnecessary-cache bug would happen if an execution-only flag were included?
- What test would prove the intended behavior?

Fake teaching example:

```ts
// fake example: query-key reasoning
const key = ['rows', projectRef, tableId, filters, sort]
const rows = await getRows({ projectRef, tableId, filters, sort, preflightCheck })
```

Question: should `preflightCheck` be in the key? The answer depends on whether it changes returned rows or only guards execution.

## Ladder 3: Reading A Valtio Store

Use on:

- `apps/studio/state/table-editor.tsx`
- `apps/studio/state/table-editor-table.tsx`

### Observation

- What state is stored?
- Which functions mutate it?
- Which state represents UI workflow?
- Which state represents pending user edits?

### Interpretation

- Why is this not all React Query?
- What state should reset when the selected table changes?
- What conflict rules exist for queued operations?

### Judgment

- What would break if two tables shared one operation queue?
- What would break if the queue cleared before a save succeeded?
- Which mutations must be impossible during saving?

Fake teaching example:

```ts
// fake example: store ownership
const editorState = proxy({
  selectedCell: null,
  sidePanel: { type: 'none' },
  operationQueue: [],
})
```

Question: which values are local workflow state, and which values would be suspicious if copied from server responses?

## Ladder 4: Reading An API Route

Use on `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`.

### Observation

- Which methods are allowed?
- Where is the handler wrapped?
- What does the route read from `req.body`?
- Which helper constructs headers?
- Which function performs the backend work?

### Interpretation

- Why is method guarding important?
- What does `apiWrapper` centralize?
- What input validation exists before SQL execution?

### Judgment

- What should return 400?
- What should return 401?
- What should return 405?
- What should remain a database error?

Fake teaching example:

```ts
// fake example: route response categories
if (req.method !== 'POST') return res.status(405).json(...)
if (!session) return res.status(401).json(...)
if (!isValidBody(req.body)) return res.status(400).json(...)
return runDatabaseWork(req.body.query)
```

Question: why should invalid body fail before `runDatabaseWork`?

