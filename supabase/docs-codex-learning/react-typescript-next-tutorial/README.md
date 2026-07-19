# React, TypeScript, And Next Tutorial

This learning path teaches JavaScript-related application technology through the repo: React components and hooks, TypeScript types, Next.js pages and API routes, React Query server state, and Vitest-style testing.

The JavaScript fundamentals path teaches the language. This path teaches the application layer built on top of it.

## Files In This Tutorial

1. `01-react-components-and-props.md` teaches components, props, JSX, conditional rendering, list rendering, controlled/uncontrolled state, and effects.
2. `02-typescript-for-app-code.md` teaches interfaces, type aliases, unions, type guards, generics, and dynamic data boundaries.
3. `03-nextjs-pages-layouts-and-api-routes.md` teaches Pages Router files, `getLayout`, `_app`, API routes, method guards, and request/response typing.
4. `04-react-query-and-server-state.md` teaches query keys, enabled guards, query functions, prefetching, mutations, and invalidation.
5. `05-testing-and-debugging-react-tech.md` teaches how to test hooks, pure helpers, UI behavior, API routes, and async states.
6. `JOURNAL.md` gives a template for tracking technology concepts and examples.

## Codebase Examples Used Often

- `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`: component props, controlled/uncontrolled state, `useEffect`, list rendering.
- `packages/ui-patterns/src/Toc/toc.tsx`: component composition, refs, maps, fragments, conditional classes.
- `packages/ui-patterns/src/Toc/toc-primitive.tsx`: context, custom hooks, `useMemo`, `forwardRef`.
- `apps/studio/types/next.ts`: Next page layout types and type guards.
- `apps/studio/pages/_app.tsx`: provider stack and global app shell.
- `apps/studio/pages/project/[ref]/editor/[id].tsx`: route params, page-level layout, effects.
- `apps/studio/data/table-editor/table-editor-types.ts`: discriminated unions and type guards.
- `apps/studio/data/table-editor/table-editor-query.ts`: React Query hook and enabled guard.
- `apps/studio/data/table-rows/table-rows-query.ts`: dependent query, key design, preflight as execution-only behavior.
- `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`: Next API route and typed request/response.

## Tutorial Rule

When you see React or TypeScript, translate it back to plain JavaScript first:

```tsx
// fake example: React/TypeScript
function ProjectBadge({ status }: { status: 'healthy' | 'paused' }) {
  return <span>{status === 'healthy' ? 'Healthy' : 'Paused'}</span>
}
```

Plain JavaScript idea:

```js
// fake explanation
// A function receives an object argument, reads status, and returns UI.
// TypeScript restricts status to known values.
```

That translation habit keeps the stack learnable.

