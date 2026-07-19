# Practice Projects

These small projects reinforce JavaScript fundamentals without needing to run the whole app.

## Project 1: Safe Preference Reader

Skills:

- Browser guards.
- localStorage.
- JSON parsing.
- fallback values.

Fake task:

```js
// fake goal
readPreference('dashboard-layout', { density: 'comfortable' })
```

Implementation:

```js
// fake answer
function readPreference(key, fallback) {
  if (typeof window === 'undefined') return fallback

  try {
    const raw = window.localStorage.getItem(key)
    return raw ? JSON.parse(raw) : fallback
  } catch {
    return fallback
  }
}
```

Codebase anchors:

- `packages/dev-tools/utils.ts`: `safeJsonParse`, `readOriginals`, `writeOriginals`.

Variation:

Add `writePreference(key, value)` that removes the key when `value` is `null`.

## Project 2: Thread Card Mapper

Skills:

- object mapping.
- optional chaining.
- defaults.
- date formatting.

Fake input:

```js
// fake example
const row = {
  thread_id: 'abc',
  subject: null,
  title: 'Help with auth',
  source: 'DISCORD',
  product_areas: null,
}
```

Fake answer:

```js
// fake answer
function mapThreadCard(row) {
  return {
    id: row.thread_id,
    title: row.subject ?? row.title ?? '',
    source: row.source?.toLowerCase().trim() ?? 'discord',
    tags: row.product_areas ?? [],
  }
}
```

Codebase anchor:

- `apps/www/data/contribute/index.ts`: `mapThreadRowToThread`.

Variation:

Add a `channelDisplayName` field using a helper function.

## Project 3: Weighted Picker

Skills:

- arrays.
- defaults.
- `reduce`.
- loops.
- mutation of local copies.

Fake answer:

```js
// fake answer
function pickWeighted(items, count) {
  const fallbackWeight = 1
  const available = [...items]
  const selected = []
  let remainingWeight = available.reduce(
    (sum, item) => sum + (item.weight ?? fallbackWeight),
    0
  )

  while (selected.length < count && available.length > 0) {
    const random = Math.random() * remainingWeight
    let accumulated = 0
    let selectedIndex = -1

    for (let index = 0; index < available.length; index++) {
      const item = available[index]
      accumulated += item.weight ?? fallbackWeight

      if (random <= accumulated) {
        selected.push(item)
        selectedIndex = index
        break
      }
    }

    if (selectedIndex !== -1) {
      remainingWeight -= available[selectedIndex].weight ?? fallbackWeight
      available.splice(selectedIndex, 1)
    }
  }

  return selected
}
```

Codebase anchor:

- `packages/shared-data/tweets.ts`: `getWeightedTweets`.

Variation:

Write a simpler `pickRandom(items, count)` without weights.

## Project 4: Attribute Converter

Skills:

- strings.
- regular expressions.
- `Object.entries`.
- dynamic keys.

Fake answer:

```js
// fake answer
function toCamelCase(value) {
  return value.replace(/-([a-z])/g, (_, letter) => letter.toUpperCase())
}

function convertKeys(attrs) {
  const converted = {}

  for (const [key, value] of Object.entries(attrs)) {
    const nextKey = key.includes('-') ? toCamelCase(key) : key
    converted[nextKey] = value
  }

  return converted
}
```

Codebase anchor:

- `packages/icons/src/createSupabaseIcon.ts`: `toCamelCase`, `convertAttributesToCamelCase`.

Variation:

Add `toKebabCase` and convert camelCase keys back to kebab-case.

## Project 5: Query Builder Simulation

Skills:

- `let` reassignment.
- optional filters.
- string trimming.
- async result handling.

Fake answer:

```js
// fake answer
async function getInvoices({ status, customerId, search }) {
  let query = db.from('invoices').select('*')

  if (status && status !== 'all') {
    query = query.eq('status', status)
  }

  if (customerId) {
    query = query.eq('customer_id', customerId)
  }

  if (search?.trim()) {
    query = query.ilike('description', `%${search.trim()}%`)
  }

  const { data, error } = await query
  if (error) throw error

  return data ?? []
}
```

Codebase anchor:

- `apps/www/data/contribute/index.ts`: `getChannelCounts`, `getUnansweredThreads`, `getThreadById`.

Variation:

Return fallback empty results for a count query, but throw for a detail query. Explain why the behavior differs.

