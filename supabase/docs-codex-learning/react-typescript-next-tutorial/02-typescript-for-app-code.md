# TypeScript For App Code

## Lesson Goal

Learn how TypeScript makes JavaScript application code safer and easier to read.

## Concept 1: Interfaces Describe Object Shapes

Codebase examples:

- `packages/ui-patterns/src/MultipleCodeBlock/index.tsx`: `MultipleCodeBlockFile` and `MultipleCodeBlockProps`.
- `apps/studio/data/table-editor/table-editor-types.ts`: table, view, materialized view, and foreign table shapes.
- `packages/ui-patterns/src/McpUrlBuilder/types.ts`: config object shapes for multiple MCP clients.

Fake teaching example:

```ts
// fake example
interface Project {
  id: string
  name: string
  region?: string
}

function getProjectLabel(project: Project) {
  return project.region ? `${project.name} (${project.region})` : project.name
}
```

Teaching point:

An interface tells readers and tools what fields code expects.

Practice:

Open `packages/ui-patterns/src/MultipleCodeBlock/index.tsx` and explain:

- What does a file need?
- Which props are optional?
- What callback type does `onValueChange` have?

## Concept 2: Type Aliases Name Unions And Helpers

Codebase examples:

- `apps/studio/types/next.ts`: `NextPageWithLayout`.
- `apps/studio/data/table-editor/table-editor-types.ts`: `Entity`, `TableLike`.
- `packages/ui-patterns/src/McpUrlBuilder/types.ts`: `McpClientConfig` union.

Fake teaching example:

```ts
// fake example
type Status = 'healthy' | 'paused' | 'warning'

function statusLabel(status: Status) {
  if (status === 'healthy') return 'Healthy'
  if (status === 'paused') return 'Paused'
  return 'Needs attention'
}
```

Teaching point:

A union of string literals is stronger than `string` because TypeScript can catch impossible status values.

## Concept 3: Discriminated Unions Model Product Differences

Codebase example: `apps/studio/data/table-editor/table-editor-types.ts`

`Entity` can be a table, partitioned table, view, materialized view, or foreign table. Each has an `entity_type` field that lets code narrow safely.

Fake teaching example:

```ts
// fake example
type DashboardEntity =
  | { kind: 'project'; id: string; name: string; canPause: boolean }
  | { kind: 'organization'; id: string; name: string; members: number }
  | { kind: 'report'; id: string; title: string; readonly: true }

function getEntityTitle(entity: DashboardEntity) {
  if (entity.kind === 'report') return entity.title
  return entity.name
}
```

Teaching point:

The shared `kind` field lets TypeScript know which properties are available.

Practice:

1. Read `Entity` in `apps/studio/data/table-editor/table-editor-types.ts`.
2. Name the discriminator field.
3. Explain why a view is not the same as an editable table.

## Concept 4: Type Guards Teach TypeScript What You Know

Codebase examples:

- `apps/studio/data/table-editor/table-editor-types.ts`: `isTable`, `isTableLike`, `isViewLike`.
- `packages/ui-patterns/src/McpUrlBuilder/types.ts`: `isVSCodeMcpConfig`, `isCodexMcpConfig`, `isGeminiMcpConfig`, and related config guards.
- `apps/studio/types/next.ts`: `isNextPageWithLayout`.

Fake teaching example:

```ts
// fake example
function isProject(entity: DashboardEntity): entity is Extract<DashboardEntity, { kind: 'project' }> {
  return entity.kind === 'project'
}

if (isProject(entity)) {
  entity.canPause
}
```

Teaching point:

The return type `entity is ...` tells TypeScript that a boolean check narrows the type.

Practice:

Write fake `isReport(entity)` for the `DashboardEntity` union.

## Concept 5: Generics Preserve Caller-Specific Types

Codebase examples:

- `apps/studio/data/table-editor/table-editor-query.ts`: `useTableEditorQuery<TData = TableEditorData>`.
- `apps/studio/types/next.ts`: generic `NextPageWithLayout<P, IP>`.

Fake teaching example:

```ts
// fake example
function first<T>(items: T[]): T | undefined {
  return items[0]
}

const firstName = first(['Ada', 'Grace'])
const firstCount = first([1, 2, 3])
```

Teaching point:

`T` is a placeholder. The caller supplies the actual type through usage.

Practice:

1. Read the type signature of `useTableEditorQuery`.
2. Explain why a caller might want `TData` to be different from the raw query data.

## Concept 6: `unknown` Is Safer Than `any`

Codebase examples:

- `packages/dev-tools/utils.ts`: `Record<string, unknown>` and `parseOverrideValue(value: unknown, original: unknown)`.
- `apps/www/data/contribute/index.ts`: casts API data when the external shape is dynamic.

Fake teaching example:

```ts
// fake example
function parseMaybeNumber(value: unknown): number | null {
  if (typeof value === 'number') return value
  if (typeof value === 'string') {
    const parsed = Number(value)
    return Number.isNaN(parsed) ? null : parsed
  }
  return null
}
```

Teaching point:

`unknown` forces you to check before using a value. `any` lets mistakes pass.

Practice:

Write fake `parseBoolean(value: unknown): boolean | null`.

