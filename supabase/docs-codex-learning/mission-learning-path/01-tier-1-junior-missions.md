# Tier 1 Junior Missions

### Mission 1: The App's Heartbeat

**Tier:** Junior

**Time Estimate:** 30 minutes

**Goal:** Identify how this repo installs, runs, builds, and tests.

**The Concept:** Scripts are the dashboard's control room. Before you understand table editing, you need to know which switches start Studio, run tests, and prepare local services.

**Design Intent Before You Read the Code:** Root scripts should orchestrate the monorepo. App scripts should own app-specific commands. Poor script organization makes onboarding fragile.

**Find It In The Code:** Open `package.json:8-43`, `package.json:66-78`, `apps/studio/package.json:6-31`, and `turbo.jsonc:5-27`.

```json
// package.json:16-18
"dev": "turbo run dev --parallel",              // starts all dev tasks
"dev:studio": "turbo run dev --filter=studio",  // filters to Studio
"dev:studio-local": "pnpm setup:cli ..."        // prepares local Supabase first
```

**The Aha Moment:** A monorepo is not one app; scripts tell you which slice you are operating.

**Socratic Checkpoint:** What command runs Studio? What command runs Studio tests? Why is `setup:cli` separate? Which Node version is required? What does Turbo cache?

**How to Self-Grade:** Strong answers cite script lines and explain why app-specific commands live in `apps/studio/package.json`.

**Connects To:** Mission 2 because scripts only make sense after you understand folders.

### Mission 2: The Folder Mental Map

**Tier:** Junior

**Time Estimate:** 40 minutes

**Goal:** Build a first-pass map of apps, packages, API routes, data hooks, and state.

**The Concept:** A repo folder tree is like a Supabase project dashboard sidebar: each section has a job, and getting lost usually means you are looking in the wrong section.

**Design Intent Before You Read the Code:** `apps/` should contain deployable surfaces; `packages/` should contain shared code; `apps/studio/data/` should own server-state patterns.

**Find It In The Code:** Open `pnpm-workspace.yaml:1-5`, then inspect `apps/studio/pages`, `apps/studio/components`, `apps/studio/data`, `apps/studio/state`, and `apps/studio/lib`.

```yaml
# pnpm-workspace.yaml:1-5
packages:
  - apps/*      # products
  - packages/*  # shared libraries
  - blocks/*    # reusable blocks
  - e2e/*       # browser test projects
```

**The Aha Moment:** Folder names encode ownership boundaries.

**Socratic Checkpoint:** Where are routes? Where are API routes? Where are query hooks? Where is Valtio state? Where are shared UI packages?

**How to Self-Grade:** Strong answers name at least five folders and one responsibility for each.

**Connects To:** Mission 3 because folder maps become type maps.

### Mission 3: TypeScript Is a Contract

**Tier:** Junior

**Time Estimate:** 45 minutes

**Goal:** Explain how the table editor models database entities.

**The Concept:** Types are the dashboard's schema. Just as Postgres tables declare columns, TypeScript declares which data shapes the UI may trust.

**Design Intent Before You Read the Code:** Table, view, materialized view, and foreign table should not be treated as the same editable object.

**Find It In The Code:** Read `apps/studio/data/table-editor/table-editor-types.ts:19-96`.

```ts
// apps/studio/data/table-editor/table-editor-types.ts:55-72
export type Entity = Table | PartitionedTable | View | MaterializedView | ForeignTable

export function isTableLike(entity?: Entity): entity is TableLike {
  return isTable(entity) || isPartitionedTable(entity) // narrows before edit logic
}
```

**The Aha Moment:** A type guard is a product rule in code form.

**Socratic Checkpoint:** What is the discriminator? Which entities are table-like? Why are foreign tables separate? What does a type guard return? Where is this used?

**How to Self-Grade:** Strong answers connect `isTableLike` to editability in `TableGridEditor`.

**Connects To:** Mission 4 because UI components consume these types.

### Mission 4: Your First UI Component

**Tier:** Junior

**Time Estimate:** 45 minutes

**Goal:** Read `TableGridEditor` as a component contract.

**The Concept:** A component is a dashboard panel: it receives inputs, computes what the user can do, and renders the right controls.

**Design Intent Before You Read the Code:** The component should not trust the route alone. It checks permissions and entity type before allowing editing.

**Find It In The Code:** Read `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:30-61`, then `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:103-119`.

```tsx
// apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61
const { can: canEditTables } = useAsyncCheckPermissions(..., 'tables')
const { can: canEditColumns } = useAsyncCheckPermissions(..., 'columns')
const isReadOnly = !canEditTables && !canEditColumns // permissions become UI capability
```

**The Aha Moment:** UI safety comes from deriving capability, not assuming intent.

**Socratic Checkpoint:** What props does it accept? What permissions does it check? What is `editable`? Why can a selected entity be read-only? Where does the grid render?

**How to Self-Grade:** Strong answers cite `editable = !isReadOnly && canEditViaTableEditor` at `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:107-108`.

**Connects To:** Mission 5 because components eventually call backend boundaries.

### Mission 5: Your First Backend Route Or Core Function

**Tier:** Junior

**Time Estimate:** 40 minutes

**Goal:** Understand a Next.js API route that executes SQL through pg-meta.

**The Concept:** API routes are the dashboard's service desk. The UI submits a request, the route checks the method and auth, then forwards work to the right service.

**Design Intent Before You Read the Code:** An API route should guard methods, authenticate when needed, and return stable response shapes.

**Find It In The Code:** Read `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:8-37`.

```ts
// apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:14-20
switch (method) {
  case 'POST':
    return handlePost(req, res) // query execution is POST-only
  default:
    res.setHeader('Allow', ['POST'])
    res.status(405).json({ error: { message: `Method ${method} Not Allowed` } })
}
```

**The Aha Moment:** Backend files are often small because they delegate to wrappers and helpers.

**Socratic Checkpoint:** Where is auth applied? Which HTTP method is allowed? What does `handlePost` read? What function executes the query? How are errors returned?

**How to Self-Grade:** Strong answers mention `apiWrapper` at line 8-9 and `executeQuery` at line 26.

**Connects To:** Mission 12 because API routes form module contracts.

### Mission 6: Props, Inputs, Or Parameters Are Contracts

**Tier:** Junior

**Time Estimate:** 35 minutes

**Goal:** Trace route params into query variables.

**The Concept:** Params are like database function arguments. If they are missing or malformed, everything downstream becomes suspicious.

**Design Intent Before You Read the Code:** The route should convert URL strings into the types expected by data hooks and avoid firing invalid queries.

**Find It In The Code:** Read `apps/studio/pages/project/[ref]/editor/[id].tsx:14-24` and `apps/studio/data/table-editor/table-editor-query.ts:43-58`.

```tsx
// apps/studio/pages/project/[ref]/editor/[id].tsx:15-23
const { id: _id } = useParams()
const id = _id ? Number(_id) : undefined // URL string -> number
useTableEditorQuery({ projectRef: project?.ref, connectionString: project?.connectionString, id })
```

**The Aha Moment:** Good hooks defend themselves with `enabled` checks.

**Socratic Checkpoint:** Why can `id` be undefined? Where is `NaN` handled? What happens before project ref loads? Why pass connection string? What type describes query variables?

**How to Self-Grade:** Strong answers cite `enabled` logic in `apps/studio/data/table-editor/table-editor-query.ts:52-56`.

**Connects To:** Mission 7 because params lead to data.

### Mission 7: Following Data Into The App

**Tier:** Junior

**Time Estimate:** 50 minutes

**Goal:** Trace table metadata and rows into the UI.

**The Concept:** Data enters Studio like a query result entering a table grid: first metadata, then rows, then presentation.

**Design Intent Before You Read the Code:** Metadata and rows should be fetched through reusable hooks with stable cache keys.

**Find It In The Code:** Read `apps/studio/data/table-editor/table-editor-query.ts:18-76` and `apps/studio/data/table-rows/table-rows-query.ts:321-420`.

```ts
// apps/studio/data/table-rows/table-rows-query.ts:336-345
const entity = await prefetchTableEditor(queryClient, { projectRef, connectionString, id: tableId })
if (!entity) throw new Error('Table not found')
const table = parseSupaTable(entity) // metadata becomes grid/query shape
```

**The Aha Moment:** Row fetching depends on table metadata, so the data flow is staged.

**Socratic Checkpoint:** What loads first? Why prefetch table editor data? Where are filters applied? Where is role impersonation wrapped? Where is the query key built?

**How to Self-Grade:** Strong answers cite `getTableRows` and `useTableRowsQuery` separately.

**Connects To:** Mission 9 because server state needs a home.

### Mission 8: Navigation, Routing, Or Execution Flow Is The App's Skeleton

**Tier:** Junior

**Time Estimate:** 45 minutes

**Goal:** Explain how routing and layout frame the table editor.

**The Concept:** Routes are the dashboard skeleton. Layouts are the muscles that make the same route feel like a Supabase product area.

**Design Intent Before You Read the Code:** The page should own its layout without forcing every child component to know about global navigation.

**Find It In The Code:** Read `apps/studio/pages/project/[ref]/editor/[id].tsx:57-67` and `apps/studio/next.config.ts:63-220`.

```tsx
// apps/studio/pages/project/[ref]/editor/[id].tsx:57-67
TableEditorPage.getLayout = (page) => (
  <DefaultLayout>
    <EditorBaseLayout productMenu={<TableEditorMenu />} product="Table Editor">
      <TableEditorLayout>{page}</TableEditorLayout>
    </EditorBaseLayout>
  </DefaultLayout>
)
```

**The Aha Moment:** In Pages Router apps, layout is often a page-level contract.

**Socratic Checkpoint:** Where is layout attached? What menu is used? Which route redirects to database tables? Why does route config matter? What owns project navigation?

**How to Self-Grade:** Strong answers explain `getLayout` and cite one redirect in `apps/studio/next.config.ts:153-165`.

**Connects To:** Mission 14 because end-to-end traces start at routes.

