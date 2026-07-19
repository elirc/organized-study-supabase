# Values, Functions, And Modules

## Lesson Goal

Learn to read small JavaScript and TypeScript modules as collections of values and behaviors:

- What values are imported?
- What constants are defined?
- Which functions are exported?
- Which functions are private to the file?
- What does each function return?
- What happens when an input is missing?

## Concept 1: Modules Are Boundaries

Codebase examples:

- `packages/dev-tools/utils.ts`
- `packages/icons/src/createSupabaseIcon.ts`
- `apps/www/data/contribute/index.ts`

In `packages/dev-tools/utils.ts`, helpers such as `getCookie`, `setCookie`, `safeJsonParse`, `readOriginals`, and `valuesAreEqual` are exported because other files need to reuse them. Constants like `PH_ORIGINALS_KEY` and `CC_ORIGINALS_KEY` are exported so callers use the same storage keys instead of retyping strings.

Fake teaching example:

```js
// fake example: module boundary
export const SETTINGS_KEY = 'app-settings'

export function readSettings() {
  const raw = window.localStorage.getItem(SETTINGS_KEY)
  return raw ? JSON.parse(raw) : {}
}

function debug(message) {
  console.log('[settings]', message)
}
```

Teaching point:

- `SETTINGS_KEY` and `readSettings` are public module API.
- `debug` is private file detail.
- A module is not just a file. It is a contract about what other files may depend on.

## Concept 2: Constants Name Intent

Codebase example: `packages/dev-tools/utils.ts`

The storage-key constants are better than repeated string literals because a typo in a storage key creates a silent bug.

Fake teaching example:

```js
// fake example: weak
localStorage.getItem('dashboardPrefs')
localStorage.setItem('dashbordPrefs', '{}')

// fake example: stronger
const DASHBOARD_PREFS_KEY = 'dashboardPrefs'
localStorage.getItem(DASHBOARD_PREFS_KEY)
localStorage.setItem(DASHBOARD_PREFS_KEY, '{}')
```

Practice:

1. Find two constants in `packages/dev-tools/utils.ts`.
2. Explain what bug each constant prevents.
3. Write your own fake constant for a user preference key.

## Concept 3: Early Returns Keep Functions Flat

Codebase examples:

- `packages/dev-tools/utils.ts`: browser guards like `typeof document === 'undefined'`.
- `apps/www/data/contribute/index.ts`: `if (!thread_key) return { question: null, replies: [] }`.

Fake teaching example:

```js
// fake example: early return for missing input
function getInitials(name) {
  if (!name) return ''

  return name
    .split(' ')
    .map((part) => part[0])
    .join('')
}
```

Why this helps:

- The missing-input case is handled first.
- The main behavior is not buried inside an `else`.
- The return type is predictable.

Exercise:

```js
// fake exercise: rewrite with an early return
function formatProjectName(project) {
  if (project) {
    return project.name.trim()
  } else {
    return 'Untitled project'
  }
}
```

One possible answer:

```js
// fake answer
function formatProjectName(project) {
  if (!project) return 'Untitled project'
  return project.name.trim()
}
```

## Concept 4: Default Parameters

Codebase example: `packages/dev-tools/utils.ts`

`setCookie` gives `path` a default value of `'/'`, so most callers can ignore it.

Fake teaching example:

```js
// fake example
function buildUrl(path, baseUrl = 'https://example.com') {
  return `${baseUrl}${path}`
}
```

Practice:

1. Write a fake `savePreference(name, value, scope = 'global')`.
2. Explain what changes when the caller passes the third argument.
3. Explain what happens when the caller omits it.

## Concept 5: Optional Chaining And Fallbacks

Codebase example: `apps/www/data/contribute/index.ts`

`mapThreadRowToThread` handles fields that may be missing: titles, conversation text, arrays, URLs, timestamps, and triage data. The shape is common in production JavaScript because API data is often incomplete.

Fake teaching example:

```js
// fake example
function mapUser(row) {
  return {
    id: row.id,
    name: row.profile?.displayName ?? row.email ?? 'Unknown user',
    tags: row.tags ?? [],
    avatarUrl: row.avatarUrl ?? '/default-avatar.png',
  }
}
```

Teaching point:

- `?.` avoids crashing if `profile` is missing.
- `??` uses the fallback only when the value is `null` or `undefined`.
- `||` falls back on any falsy value, including empty string, `0`, and `false`.

Practice question:

```js
// fake question
const value = user.nickname || user.email
const safer = user.nickname ?? user.email
```

When would these produce different results?

## Concept 6: Pure Helper Functions

Codebase examples:

- `apps/www/data/contribute/index.ts`: `formatTimeAgo`, `normalizeSource`, `getChannelDisplayName`.
- `packages/icons/src/createSupabaseIcon.ts`: `toKebabCase`, `toCamelCase`.

These functions are easy to study because they take inputs and return outputs without needing React, the DOM, or network calls.

Fake teaching example:

```js
// fake example
function normalizeStatus(status) {
  if (!status) return 'unknown'
  return status.toLowerCase().trim()
}
```

Practice:

1. Open `apps/www/data/contribute/index.ts`.
2. Read `normalizeSource`.
3. Write a fake `normalizePlan(plan)` that returns `'free'` when input is missing.
4. Add three example inputs and outputs.

