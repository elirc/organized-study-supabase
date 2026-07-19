# Daily Decks

Use these decks for short recall sessions. Each card should be answered before opening the file.

## Deck 1: Repo Orientation

### Card 1

Front:

```text
What are the main workspace folders in this monorepo?
```

Back:

```text
apps/ for product apps, packages/ for shared packages, blocks/ for reusable blocks, e2e/ for browser tests.
Check pnpm-workspace.yaml.
```

### Card 2

Front:

```text
Which app is the strongest learning anchor for the dashboard frontend?
```

Back:

```text
apps/studio, because it includes Next.js pages, layouts, data hooks, Valtio state, API routes, SQL execution, and tests.
```

### Card 3

Front:

```text
What file gives Studio its global provider shell?
```

Back:

```text
apps/studio/pages/_app.tsx.
Recall QueryClientProvider, auth, feature flags, route validation, layout wrapping, and app-wide services.
```

## Deck 2: Table Editor Flow

### Card 1

Front:

```text
What is the route file for a selected table editor entity?
```

Back:

```text
apps/studio/pages/project/[ref]/editor/[id].tsx.
It reads an id param, resolves project context, renders TableGridEditor, and attaches table editor layout.
```

### Card 2

Front:

```text
Why does row loading depend on metadata?
```

Back:

```text
Rows need parsed table/entity information to build safe SQL, apply columns, filters, sorting, and grid behavior.
Check table-editor-query.ts and table-rows-query.ts.
```

### Card 3

Front:

```text
What makes the table editor editable or read-only?
```

Back:

```text
Permissions, entity type, selected table existence, and schema/editing rules. Do not infer editability from the URL alone.
Check TableGridEditor.tsx.
```

## Deck 3: Cache And State

### Card 1

Front:

```text
What belongs in a React Query key?
```

Back:

```text
Inputs that change returned data: project, entity/table id, filters, sort, pagination, role/context when relevant.
```

### Card 2

Front:

```text
Why might an execution-only flag stay out of a query key?
```

Back:

```text
If it changes whether or how a query executes but not the returned data, adding it can split cache unnecessarily. Preflight behavior is the table rows example to study.
```

### Card 3

Front:

```text
What does Valtio own in table editing?
```

Back:

```text
Local interaction/workflow state: side panels, selected cells, operation queue, per-table editor state.
Check apps/studio/state/table-editor.tsx and table-editor-table.tsx.
```

## Deck 4: API And SQL Boundaries

### Card 1

Front:

```text
What should an API route check before database execution?
```

Back:

```text
HTTP method, auth/session where required, body shape, and only then execution-specific behavior.
```

### Card 2

Front:

```text
What does preflight protect?
```

Back:

```text
It checks query cost before execution to avoid expensive database work. Study execute-sql-query.ts.
```

### Card 3

Front:

```text
Why is operation queue save high risk?
```

Back:

```text
It converts pending UI edits into SQL, orders operations, wraps them transactionally, executes, and invalidates cached rows.
```

## Deck 5: Testing

### Card 1

Front:

```text
What is a good unit test target in this repo?
```

Back:

```text
A small risky contract: retry predicate, query key builder, API validation, SQL transaction construction, or permission-derived rendering.
```

### Card 2

Front:

```text
What should you avoid snapshotting?
```

Back:

```text
Huge generated SQL strings or large UI trees when stable substrings or visible behavior would prove the contract better.
```

