# Testing And Debugging React Tech

## Lesson Goal

Learn what to test in React, TypeScript, Next.js, and React Query code.

## Concept 1: Test The Contract, Not Every Line

Codebase examples:

- `apps/studio/data/table-rows/table-rows-query.test.ts`: retry behavior.
- `packages/dev-tools/DevToolbar.test.tsx`: UI behavior and type-preserving values.
- `packages/ui-patterns/src/multi-select/multi-select.test.tsx`: interaction behavior.

Fake teaching example:

```ts
// fake example
it('keeps selected tab when files still contain it', () => {
  render(<MultipleCodeBlock files={files} value="api.ts" />)
  expect(screen.getByRole('tab', { name: 'api.ts' })).toHaveAttribute('data-state', 'active')
})
```

Teaching point:

The test cares about the user-visible or caller-visible contract, not private variable names.

## Concept 2: Pure Helpers Are Cheap To Test

Codebase examples:

- `packages/icons/src/createSupabaseIcon.ts`: string converters and attribute conversion.
- `apps/www/data/contribute/index.ts`: formatting and normalization helpers.
- `packages/dev-tools/utils.ts`: equality and parse helpers.

Fake teaching test:

```ts
// fake example
it('converts kebab-case to camelCase', () => {
  expect(toCamelCase('stroke-width')).toBe('strokeWidth')
})
```

Practice:

Pick one pure helper in `packages/dev-tools/utils.ts` and write three input/output examples.

## Concept 3: Component Tests Should Use Visible Behavior

Codebase example: `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`

Useful contracts:

- no files means no UI.
- tabs are rendered from file names.
- selecting a tab calls `onValueChange`.
- uncontrolled state updates internal active tab.
- controlled value comes from parent prop.

Fake teaching test:

```tsx
// fake example
it('calls onValueChange when a tab is selected', async () => {
  const onValueChange = vi.fn()
  render(<MultipleCodeBlock files={files} onValueChange={onValueChange} />)

  await user.click(screen.getByRole('tab', { name: 'client.ts' }))

  expect(onValueChange).toHaveBeenCalledWith('client.ts')
})
```

Teaching point:

Use roles, labels, text, and visible behavior when possible.

## Concept 4: TypeScript Bugs Can Be Prevented Without Runtime Tests

Codebase examples:

- `apps/studio/data/table-editor/table-editor-types.ts`: type guards prevent invalid property access.
- `packages/ui-patterns/src/McpUrlBuilder/types.ts`: config type guards distinguish several shapes.

Fake teaching example:

```ts
// fake example
function getConfigUrl(config: McpClientConfig) {
  if (isCodexMcpConfig(config)) {
    return config.mcp_servers.supabase.url
  }

  if (isVSCodeMcpConfig(config)) {
    return config.servers.supabase.url
  }

  return null
}
```

Teaching point:

Some mistakes are caught by the compiler if types are precise enough. Runtime tests still help when logic branches are important.

Practice:

Write fake config union types for `EmailConfig | SlackConfig`, then write type guards for each.

## Concept 5: API Route Tests Should Assert Categories

Codebase example: `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`

Useful route contracts:

- wrong method returns 405.
- invalid body should return 400 if validation exists.
- valid POST calls execution helper.
- database errors return the expected shape.

Fake teaching test:

```ts
// fake example
it('rejects unsupported methods', async () => {
  const res = await callRoute({ method: 'GET' })
  expect(res.status).toBe(405)
  expect(res.headers.Allow).toContain('GET')
})
```

Practice:

Write a test list for fake `/api/projects/[ref]/status`.

## Concept 6: Debugging Checklist

Use this checklist when React/TypeScript/Next behavior feels confusing:

```md
Component:
Props:
State:
Effects:
Query key:
Enabled guard:
API route:
Type narrowing:
Failure path:
Test that would catch it:
```

Example:

```md
Component: TableEditorPage
Props: passes selectedTable and loading state to TableGridEditor
State: tabs store updated after selected table loads
Effects: creates or activates tab
Query key: table editor key uses project/table id
Enabled guard: waits for projectRef and numeric id
API route: SQL eventually crosses pg-meta query route
Type narrowing: Entity type decides table/view behavior
Failure path: missing selected table fallback
Test that would catch it: route param invalid should not fire query
```

