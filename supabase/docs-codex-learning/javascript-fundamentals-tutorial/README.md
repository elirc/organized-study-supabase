# JavaScript Fundamentals Tutorial

This learning path teaches JavaScript by using this repository as the textbook. The goal is not to memorize syntax in isolation. The goal is to recognize JavaScript patterns inside real production code: values, functions, arrays, objects, conditionals, async work, errors, modules, browser APIs, and data transformation.

Use this path before or alongside the React/TypeScript/Next path. React code is still JavaScript at the center, so getting comfortable here makes every other technology feel less mysterious.

## Files In This Tutorial

1. `01-values-functions-and-modules.md` teaches constants, exports, defaults, optional values, browser guards, and pure helpers.
2. `02-arrays-objects-and-data-shaping.md` teaches object spread, arrays, `map`, `filter`, `reduce`, `sort`, `slice`, and dynamic records.
3. `03-control-flow-errors-and-async.md` teaches conditionals, early returns, `try/catch`, promises, `async/await`, and query-builder flows.
4. `04-browser-runtime-and-side-effects.md` teaches `document`, `window`, `localStorage`, cookies, timers, randomness, and side-effect boundaries.
5. `05-practice-projects.md` gives fake-code exercises modeled after repo patterns.
6. `JOURNAL.md` gives a template for tracking JavaScript skills as you practice.

## How To Use

For each lesson:

1. Read the concept.
2. Open the real repo file listed in "Codebase examples".
3. Rewrite the real idea as small fake code.
4. Explain the fake code without looking.
5. Make one tiny variation.

## Codebase Examples Used Often

- `packages/dev-tools/utils.ts`: cookies, JSON parsing, localStorage, equality, type conversion.
- `packages/shared-data/tweets.ts`: arrays, object defaults, weighted random selection, `reduce`, `sort`, `slice`.
- `apps/www/data/contribute/index.ts`: date math, data normalization, optional values, async Supabase queries.
- `packages/icons/src/createSupabaseIcon.ts`: string transforms, object iteration, spreads, dynamic element creation.
- `packages/ui-patterns/src/Toc/toc.tsx`: string parsing, arrays of structured objects, rendering from transformed data.

## Fake Starter Example

```js
// fake example: a small JavaScript helper with defaults and early returns
export function getDisplayName(user) {
  if (!user) return 'Anonymous'

  const name = user.name?.trim()
  return name || user.email || 'Anonymous'
}
```

This tiny function already contains several fundamentals: exported functions, object access, optional chaining, string methods, early returns, fallback values, and truthiness.

