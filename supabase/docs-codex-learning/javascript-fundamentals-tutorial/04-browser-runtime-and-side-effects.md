# Browser Runtime And Side Effects

## Lesson Goal

Learn how JavaScript interacts with the browser and why production code guards side effects carefully.

## Concept 1: Browser APIs Do Not Exist Everywhere

Codebase example: `packages/dev-tools/utils.ts`

Helpers check `typeof document === 'undefined'` or `typeof window === 'undefined'` before using browser-only APIs. This matters in apps that can run code during server rendering, tests, build steps, or Node scripts.

Fake teaching example:

```js
// fake example
function getBrowserWidth() {
  if (typeof window === 'undefined') return 0
  return window.innerWidth
}
```

Teaching point:

`window`, `document`, and `localStorage` are browser globals. They are not available in Node.js.

Practice:

1. Find every `typeof window` or `typeof document` check in `packages/dev-tools/utils.ts`.
2. Explain what would break without each guard.

## Concept 2: Cookies Are Strings

Codebase example: `packages/dev-tools/utils.ts`

`getCookie` escapes the cookie name, finds it inside `document.cookie`, then decodes the value. `setCookie` encodes the value before writing.

Fake teaching example:

```js
// fake example
function setPreferenceCookie(name, value) {
  if (typeof document === 'undefined') return
  document.cookie = `${name}=${encodeURIComponent(value)}; path=/`
}
```

Teaching point:

Cookies are stored as one string. Special characters should be encoded and decoded.

Practice:

Write fake `getPreferenceCookie(name)` that returns `undefined` when the browser is not available.

## Concept 3: localStorage Stores Strings Too

Codebase example: `packages/dev-tools/utils.ts`

`readOriginals` reads JSON from localStorage and parses it. `writeOriginals` serializes an object with `JSON.stringify`, and removes the key if the object is empty.

Fake teaching example:

```js
// fake example
function saveDraft(key, draft) {
  if (typeof window === 'undefined') return
  window.localStorage.setItem(key, JSON.stringify(draft))
}

function readDraft(key) {
  if (typeof window === 'undefined') return null
  const raw = window.localStorage.getItem(key)
  return raw ? JSON.parse(raw) : null
}
```

Teaching point:

localStorage cannot store objects directly. You convert objects to strings and parse them later.

## Concept 4: Side Effects Should Be Obvious

Side effects include:

- Writing cookies.
- Writing localStorage.
- Fetching data.
- Logging.
- Mutating an array.
- Changing the DOM.
- Starting timers.

Codebase examples:

- `packages/dev-tools/utils.ts`: cookies and localStorage.
- `apps/www/data/contribute/index.ts`: network/database queries.
- `packages/shared-data/tweets.ts`: `splice` mutates the available tweets copy.

Fake teaching example:

```js
// fake example: pure
function addTax(price) {
  return price * 1.08
}

// fake example: side effect
function rememberPrice(price) {
  localStorage.setItem('lastPrice', String(price))
}
```

Teaching point:

Pure functions are easier to test. Side effects are necessary, but they should be isolated and named clearly.

## Concept 5: Randomness And Mutation

Codebase example: `packages/shared-data/tweets.ts`

`getWeightedTweets` copies the tweets array, selects random items by weight, then removes selected items from the available copy with `splice`. The original list stays intact because the function starts with a copy.

Fake teaching example:

```js
// fake example
function pickRandomItems(items, count) {
  const available = [...items]
  const selected = []

  while (selected.length < count && available.length > 0) {
    const index = Math.floor(Math.random() * available.length)
    selected.push(available[index])
    available.splice(index, 1)
  }

  return selected
}
```

Teaching point:

Mutation is not always wrong. Mutating a local copy is often clean. Mutating shared input is risky.

Practice:

1. Explain why `const available = [...items]` matters.
2. What bug could happen if the function used `items.splice(...)` directly?

## Concept 6: String Parsing Is State

Codebase example: `packages/ui-patterns/src/Toc/toc.tsx`

`formatTOCHeader` loops over a string and tracks whether it is inside inline code. It builds an array of text/code segments.

Fake teaching example:

```js
// fake example: parse *bold* segments
function parseStars(input) {
  let inside = false
  const parts = []

  for (const char of input) {
    if (char === '*') {
      inside = !inside
      continue
    }

    const last = parts[parts.length - 1]
    if (!last || last.bold !== inside) {
      parts.push({ bold: inside, value: char })
    } else {
      last.value += char
    }
  }

  return parts
}
```

Teaching point:

Not all state is React state. Sometimes a local variable like `inside` is the simplest way to parse a sequence.

