# Testing Katas

Testing in this repo should follow risk. A test is strongest when it protects a contract that would be easy to break during normal work.

## Kata 1: Query Retry Behavior

**Real anchor:** `apps/studio/data/table-rows/table-rows-query.test.ts`

**Goal:** Learn why retry tests are small but valuable.

Fake teaching code:

```ts
// fake example: retry predicate
function shouldRetry(failureCount: number, error: unknown) {
  if (isPermissionError(error)) return false
  return failureCount < 3
}
```

Fake tests:

```ts
// fake example
it('does not retry permission errors', () => {
  expect(shouldRetry(0, new PermissionError())).toBe(false)
})

it('retries transient errors until max attempts', () => {
  expect(shouldRetry(0, new NetworkError())).toBe(true)
  expect(shouldRetry(3, new NetworkError())).toBe(false)
})
```

Practice:

- Find one retry or error predicate.
- Write the smallest table of inputs and expected outputs.
- Avoid rendering UI if the behavior is a pure function.

## Kata 2: API Route Validation

**Real anchor:** `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`

**Goal:** Test request categories, not internal implementation.

Fake teaching test:

```ts
// fake example
it.each([
  ['GET', undefined, 405],
  ['POST', {}, 400],
  ['POST', { query: 123 }, 400],
  ['POST', { query: 'select 1' }, 200],
])('handles %s %#', async (method, body, expectedStatus) => {
  const res = await callQueryRoute({ method, body })
  expect(res.status).toBe(expectedStatus)
})
```

Practice:

- Identify method errors separately from body errors.
- Mock database execution for valid requests.
- Assert invalid requests do not call execution.

## Kata 3: Operation Queue Transaction

**Real anchor:** `apps/studio/data/table-rows/operation-queue-save-mutation.ts`

**Goal:** Prove several edits become one transaction.

Fake teaching test:

```ts
// fake example
it('saves queued operations in one transaction', async () => {
  await saveQueue([
    { type: 'delete', rowId: 'old' },
    { type: 'insert', tempId: 'new', values: { name: 'Ada' } },
    { type: 'update', rowId: 'same', patch: { name: 'Grace' } },
  ])

  expect(executeSql).toHaveBeenCalledTimes(1)
  expect(sqlText()).toContain('begin')
  expect(sqlText()).toContain('commit')
})
```

Practice:

- Assert transaction wrapper with stable substrings.
- Assert operation order with stable markers.
- Assert empty queue does not execute SQL.

## Kata 4: Permission Rendering

**Real anchor:** `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`

**Goal:** Test user-visible capability, not private variable names.

Fake teaching test:

```tsx
// fake example
it('does not show edit controls for read-only entities', () => {
  render(<WidgetEditor entity={{ type: 'view' }} permissions={{ canEdit: true }} />)
  expect(screen.queryByRole('button', { name: /save/i })).not.toBeInTheDocument()
  expect(screen.getByText(/read only/i)).toBeVisible()
})
```

Practice:

- Mock permissions as inputs.
- Use visible UI assertions.
- Include one editable and one read-only case.

## Kata 5: Cache Invalidation

**Goal:** Ensure writes refresh the reads they affect.

Fake teaching test:

```ts
// fake example
it('invalidates rows after successful update', async () => {
  await updateRowMutation.mutateAsync({
    projectRef: 'project-a',
    tableId: 42,
    rowId: 'row-a',
    patch: { name: 'New name' },
  })

  expect(queryClient.invalidateQueries).toHaveBeenCalledWith({
    queryKey: ['table-rows', 'project-a', 42],
  })
})
```

Practice:

- Assert invalidation happens on success, not before.
- Assert error path keeps local pending state if relevant.
- Avoid testing React Query internals beyond the contract you own.

