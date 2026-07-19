# Arrays, Objects, And Data Shaping

## Lesson Goal

Learn how JavaScript code turns messy inputs into useful shapes. This is one of the most important frontend skills because UI code constantly receives arrays of records from APIs.

## Concept 1: Object Literals Are Data Shapes

Codebase examples:

- `apps/www/data/contribute/index.ts`: `mapThreadRowToThread`.
- `packages/shared-data/tweets.ts`: tweet objects with optional `weight`.
- `packages/icons/src/createSupabaseIcon.ts`: SVG attribute objects.

Fake teaching example:

```js
// fake example: map raw API row into UI row
function mapProject(row) {
  return {
    id: row.id,
    name: row.name ?? 'Untitled',
    region: row.region ?? 'unknown',
    isPaused: row.status === 'paused',
  }
}
```

Teaching point:

The output object is a deliberate UI contract. It may rename fields, fill defaults, compute booleans, or drop server-only fields.

Practice:

1. Read `mapThreadRowToThread` in `apps/www/data/contribute/index.ts`.
2. List three fields it renames or normalizes.
3. Write a fake `mapInvoiceRowToInvoiceCard`.

## Concept 2: Object Spread Copies And Overrides

Codebase examples:

- `apps/www/data/contribute/index.ts`: creates `threadWithTriage` by spreading `data` and replacing/adding `similar_solved_threads`.
- `packages/icons/src/createSupabaseIcon.ts`: merges default SVG attributes, caller props, and computed values.

Fake teaching example:

```js
// fake example
const defaultSettings = { theme: 'system', density: 'comfortable' }
const userSettings = { density: 'compact' }

const finalSettings = {
  ...defaultSettings,
  ...userSettings,
}

// finalSettings is { theme: 'system', density: 'compact' }
```

Teaching point:

Later spreads win. This is powerful and dangerous. When reading spread code, always ask which value wins if two objects have the same key.

Practice:

```js
// fake exercise
const base = { role: 'viewer', active: true }
const override = { role: 'admin' }
const result = { ...override, ...base }
```

What is `result.role`? Why?

## Concept 3: `map` Transforms Each Item

Codebase examples:

- `apps/www/data/contribute/index.ts`: `threads.map(mapThreadRowToThread)`.
- `packages/icons/src/createSupabaseIcon.ts`: icon nodes become React elements.
- `packages/ui-patterns/src/Toc/toc.tsx`: TOC items become rendered TOC rows.

Fake teaching example:

```js
// fake example
const rows = [
  { id: 1, title: 'first' },
  { id: 2, title: 'second' },
]

const cards = rows.map((row) => ({
  key: row.id,
  label: row.title.toUpperCase(),
}))
```

Teaching point:

Use `map` when the output array has one output item for each input item.

Practice:

1. Write three fake thread rows.
2. Use `map` to produce card labels.
3. Explain why `map` is better than manually pushing into an array for simple transformations.

## Concept 4: `filter` Keeps Some Items

Codebase example: `apps/www/data/contribute/index.ts`

`getChannelCounts` counts rows by filtering normalized sources into Discord, Reddit, and GitHub groups.

Fake teaching example:

```js
// fake example
const activeProjects = projects.filter((project) => project.status === 'active')
```

Teaching point:

Use `filter` when the output array is a subset of the input array.

Practice:

```js
// fake exercise
const threads = [
  { source: 'discord' },
  { source: 'github' },
  { source: 'discord' },
]

const discordThreads = threads.filter((thread) => thread.source === 'discord')
```

What is `discordThreads.length`?

## Concept 5: `reduce` Accumulates One Result

Codebase example: `packages/shared-data/tweets.ts`

`getWeightedTweets` uses `reduce` to total tweet weights before doing weighted random selection.

Fake teaching example:

```js
// fake example
const cartTotal = cartItems.reduce((sum, item) => {
  return sum + item.price
}, 0)
```

Teaching point:

Use `reduce` when many input items become one output value: a number, object, map, or grouped result.

Practice:

```js
// fake exercise
const projects = [
  { region: 'us', cost: 10 },
  { region: 'eu', cost: 20 },
  { region: 'us', cost: 5 },
]

const totalCost = projects.reduce((sum, project) => sum + project.cost, 0)
```

Then write a second reduce that groups cost by region:

```js
// fake answer shape
const costByRegion = projects.reduce((acc, project) => {
  acc[project.region] = (acc[project.region] ?? 0) + project.cost
  return acc
}, {})
```

## Concept 6: `sort` And `slice`

Codebase example: `packages/shared-data/tweets.ts`

`topTweets` copies the tweets array, sorts by weight descending, then takes the first 18. The copy matters because `sort` mutates the array.

Fake teaching example:

```js
// fake example: copy before sorting
const topProjects = [...projects]
  .sort((a, b) => b.score - a.score)
  .slice(0, 3)
```

Teaching point:

- `[...projects]` creates a shallow copy.
- `.sort(...)` mutates that copy.
- `.slice(0, 3)` returns the first three items.

Practice:

1. Explain what would happen if the code sorted `projects` directly.
2. Write fake code to get the three most recent threads.

## Concept 7: Dynamic Object Keys

Codebase examples:

- `packages/icons/src/createSupabaseIcon.ts`: converts attribute names and assigns `converted[camelKey] = value`.
- `packages/dev-tools/utils.ts`: `Record<string, unknown>` stores arbitrary flag values.

Fake teaching example:

```js
// fake example
function indexById(items) {
  const result = {}

  for (const item of items) {
    result[item.id] = item
  }

  return result
}
```

Teaching point:

Dynamic keys are common when converting arrays into lookup objects.

Practice:

Write fake `countBySource(threads)`:

```js
// fake answer
function countBySource(threads) {
  const counts = {}

  for (const thread of threads) {
    counts[thread.source] = (counts[thread.source] ?? 0) + 1
  }

  return counts
}
```

