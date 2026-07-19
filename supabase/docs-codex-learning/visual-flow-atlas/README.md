# Visual Flow Atlas

This suite is for learners who understand a codebase fastest when they can see shapes, routes, ownership, and movement. It teaches Supabase Studio as a set of maps: page maps, data-flow maps, state maps, and risk maps.

Use this suite when the normal reading path feels too linear. The goal is to turn a large repo into a few repeatable visual questions:

- Where does this feature enter?
- What does it load?
- What state does it own?
- What boundary does it cross?
- What changes after a mutation?
- What should be tested because it sits on a busy path?

## Files In This Suite

1. `01-feature-flow-diagrams.md` maps routes, components, hooks, API routes, and SQL execution.
2. `02-state-cache-maps.md` separates React Query server state from Valtio interaction state.
3. `03-boundary-and-risk-maps.md` teaches how to spot ownership boundaries and risky change zones.
4. `04-visual-practice-cards.md` gives repeatable diagram drills and self-grade prompts.
5. `JOURNAL.md` gives a template for saving your diagrams and corrections.

## How To Study Visually

Pick one feature and draw it three times:

1. Draw the happy path from route to UI.
2. Draw the data path from hook to API boundary.
3. Draw the failure path from missing input to fallback UI or error state.

For the table editor, start with these files:

- `apps/studio/pages/project/[ref]/editor/[id].tsx`
- `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx`
- `apps/studio/data/table-editor/table-editor-query.ts`
- `apps/studio/data/table-rows/table-rows-query.ts`
- `apps/studio/data/sql/execute-sql-query.ts`
- `apps/studio/state/table-editor.tsx`

## Legend

Use this simple legend while drawing:

```text
[Route]        Next.js page or API route
[Component]    React UI component
[Hook]         React Query or custom hook
[Store]        Valtio state
[Boundary]     API, SQL, auth, platform, or self-hosted boundary
[Cache]        React Query cache key or invalidation point
[Risk]         Place where a wrong change can affect correctness
```

## Fake Teaching Example

This is fake code, but it mirrors how a feature flow should be sketched before you change real files:

```ts
// fake example: visualizing a read path
Route('/project/:ref/widgets/:id')
  .readsParam('id')
  .calls(useWidgetQuery({ projectRef, id }))
  .renders(<WidgetPanel widget={data} />)

useWidgetQuery()
  .hasKey(['widget', projectRef, id])
  .guards(Boolean(projectRef && id))
  .fetches('/api/project/:ref/widgets/:id')
```

The point is not to write code like this. The point is to compress the mental model into a shape you can inspect.
