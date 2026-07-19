# Control Flow, Errors, And Async

## Lesson Goal

Learn how JavaScript code makes decisions, handles failures, and waits for work that happens later.

## Concept 1: `if` Statements Encode Business Rules

Codebase examples:

- `apps/www/data/contribute/index.ts`: search changes which filters are applied.
- `packages/dev-tools/utils.ts`: different parsing behavior by original value type.
- `packages/icons/src/createSupabaseIcon.ts`: special cases for size, stroke width, and class names.

Fake teaching example:

```js
// fake example
function getProjectBadge(project) {
  if (project.status === 'paused') return 'Paused'
  if (project.status === 'healthy') return 'Healthy'
  if (project.status === 'warning') return 'Needs attention'
  return 'Unknown'
}
```

Teaching point:

When reading conditionals, translate them into product language. Do not just say "if status equals paused." Say "paused projects show a paused badge."

## Concept 2: Ternaries Are Expressions

Codebase examples:

- `apps/www/data/contribute/index.ts`: chooses display names and fallback timestamps.
- `packages/dev-tools/utils.ts`: builds optional warning context.

Fake teaching example:

```js
// fake example
const label = count === 1 ? '1 project' : `${count} projects`
```

Teaching point:

A ternary returns a value. It is best for small decisions. If a ternary becomes nested and hard to read, prefer an `if` helper.

Practice:

Rewrite this as a helper:

```js
// fake exercise
const label = error ? 'Failed' : loading ? 'Loading' : 'Ready'
```

One possible answer:

```js
// fake answer
function getStatusLabel({ error, loading }) {
  if (error) return 'Failed'
  if (loading) return 'Loading'
  return 'Ready'
}
```

## Concept 3: `try/catch` Turns Exceptions Into Stable Behavior

Codebase example: `packages/dev-tools/utils.ts`

`safeJsonParse` attempts `JSON.parse`, warns in development if parsing fails, and returns a fallback instead of crashing.

Fake teaching example:

```js
// fake example
function safeParseUser(raw) {
  try {
    return JSON.parse(raw)
  } catch {
    return { name: 'Unknown' }
  }
}
```

Teaching point:

Use `try/catch` when an operation can throw and the caller needs a stable fallback or error category.

Practice:

Write fake `safeReadNumber(raw, fallback)`:

```js
// fake answer
function safeReadNumber(raw, fallback) {
  const parsed = Number(raw)
  return Number.isNaN(parsed) ? fallback : parsed
}
```

Notice that this one does not need `try/catch` because `Number(raw)` does not throw for normal string input.

## Concept 4: `async/await` Reads Like A Story

Codebase example: `apps/www/data/contribute/index.ts`

Functions like `getChannelCounts`, `getUnansweredThreads`, and `getThreadById` build a Supabase query, await the result, handle error, then transform data.

Fake teaching example:

```js
// fake example
async function getProjectsByRegion(region) {
  const response = await fetch(`/api/projects?region=${region}`)
  const json = await response.json()

  if (!response.ok) {
    throw new Error(json.error?.message ?? 'Failed to load projects')
  }

  return json.projects.map(mapProject)
}
```

Teaching point:

An async function returns a Promise. `await` pauses inside the function until the Promise resolves or rejects.

Practice:

1. Open `apps/www/data/contribute/index.ts`.
2. Find where `await query` appears.
3. Identify the error branch.
4. Identify the data transformation branch.

## Concept 5: Query Builders Are Mutable Stories

Codebase example: `apps/www/data/contribute/index.ts`

The Supabase query starts broad, then conditionally adds filters:

- time/status filters when not searching.
- product area filters when present.
- stack filters when present.
- channel filters when present.
- text search when present.

Fake teaching example:

```js
// fake example
let query = db.from('projects').select('*')

if (region) {
  query = query.eq('region', region)
}

if (search?.trim()) {
  query = query.ilike('name', `%${search.trim()}%`)
}

const { data, error } = await query
```

Teaching point:

The `let query` variable changes as filters are added. This is a practical use of reassignment: each step returns a new query object.

Practice:

Write fake code for `getInvoices({ status, customerId, search })` using the same shape.

## Concept 6: Error Branches Should Be Specific

Codebase examples:

- `apps/www/data/contribute/index.ts`: some errors return fallback counts, while others throw.
- `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`: distinguishes method errors from query execution errors.

Fake teaching example:

```js
// fake example
async function loadDashboard() {
  const { data, error } = await api.getDashboard()

  if (error) {
    console.error('Dashboard failed', error)
    return { widgets: [] }
  }

  return data
}
```

Teaching point:

Not every error should behave the same. Sometimes a fallback is acceptable. Sometimes the caller must know the operation failed.

Practice question:

For `getChannelCounts`, why might returning zero counts be acceptable when fetching fails? For `getUnansweredThreads`, why might throwing be better?

