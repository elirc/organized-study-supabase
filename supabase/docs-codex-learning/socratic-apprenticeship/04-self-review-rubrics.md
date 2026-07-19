# Self-Review Rubrics

Use these rubrics after reading, explaining, or changing code.

## Explanation Rubric

Grade yourself from 0 to 3.

| Score | Meaning |
| --- | --- |
| 0 | I can name files but not explain relationships. |
| 1 | I can trace the happy path. |
| 2 | I can trace happy path plus one failure path. |
| 3 | I can explain ownership, risks, and a test strategy. |

For table editor row loading, a score 3 answer includes:

- Route params enter through `apps/studio/pages/project/[ref]/editor/[id].tsx`.
- Entity metadata loads before rows.
- Row query key includes data-shaping inputs.
- SQL execution crosses the pg-meta boundary.
- Preflight affects execution safety.
- Tests should protect retry, query key, or SQL generation behavior.

## Diff Review Rubric

Before accepting a diff, ask:

- Does the change match an existing pattern?
- Did it change a boundary: route, API, SQL, auth, cache, or state?
- Did it add a new source of truth?
- Did it update or preserve query invalidation?
- Did it handle loading, empty, error, and permission states?
- Is the test proportional to the risk?

Fake teaching diff:

```diff
 // fake example
- const editable = !isReadOnly
+ const editable = true
```

Review:

```text
Reject. This bypasses derived capability. It ignores permissions and entity type.
```

Better fake teaching diff:

```diff
 // fake example
 const editable = !isReadOnly && canEditViaTableEditor
+const readOnlyReason = getReadOnlyReason({
+  isReadOnly,
+  canEditViaTableEditor,
+  selectedEntity,
+})
```

Review:

```text
Potentially acceptable if `editable` behavior is unchanged and the helper is tested or simple enough to verify manually.
```

## Test Rubric

Choose the smallest test that proves the risky contract.

| Risk | Test Shape |
| --- | --- |
| Query enabled guard | Unit test hook options or function that computes readiness |
| Query key composition | Unit test key builder if extracted, or behavior test around cache inputs |
| API body validation | API route test with missing, invalid, and valid body |
| Operation queue transaction | Unit test SQL transaction construction and execution call count |
| Permission rendering | Component test with mocked permissions and entity type |

Fake teaching test:

```ts
// fake example: table-driven validation test
it.each([
  [{}, 'Missing query'],
  [{ query: 42 }, 'Query must be a string'],
])('rejects invalid body %#', async (body, message) => {
  const res = await callRoute({ method: 'POST', body })
  expect(res.status).toBe(400)
  expect(res.body.error.message).toContain(message)
})
```

## Socratic Final Check

After any learning session, answer these in writing:

1. What did I think before reading?
2. What evidence changed my mind?
3. Which file is the best anchor for this concept?
4. Which bug would happen if this pattern were violated?
5. What test or manual check would catch that bug?

If you can answer all five, you are no longer just reading. You are building a working model.

