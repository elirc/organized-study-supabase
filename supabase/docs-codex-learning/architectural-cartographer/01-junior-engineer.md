# Junior Engineer Guide

## Setup And Run

Reconstructed from scripts and config:

| Task | Command | Evidence |
| --- | --- | --- |
| Install | `pnpm install` | Root enforces pnpm and declares `pnpm@10.24.0` in `package.json:9`, `package.json:78`. |
| Node version | Node `>=22` | `package.json:66-68`. |
| Run all apps | `pnpm dev` | `package.json:16`. |
| Run Studio | `pnpm dev:studio` or `pnpm --prefix ./apps/studio dev` | `package.json:17`, `apps/studio/package.json:9`. |
| Run Studio local with CLI | `pnpm dev:studio-local` | Runs `setup:cli` then Studio dev, `package.json:18`. |
| Setup local Supabase CLI | `pnpm setup:cli` | Starts Supabase without Studio and generates local env, `package.json:39`. |
| Test Studio | `pnpm test:studio` | `package.json:29`, `apps/studio/package.json:16`. |
| Typecheck Studio | `pnpm --prefix ./apps/studio typecheck` | `apps/studio/package.json:23-24`. |
| Build Studio | `pnpm build:studio` | `package.json:11`. |

Assumption: a complete local Studio run needs Supabase CLI and Docker because `setup:cli` invokes `supabase start` (`package.json:39`). The repo includes `apps/studio/.env`, but secrets and platform-specific env values may still be environment-dependent.

## Folder Orientation

Top-level:

- `apps/`: product apps. `studio`, `docs`, `www`, `learn`, design-system apps.
- `packages/`: shared workspaces such as `ui`, `common`, `pg-meta`, `shared-data`, `icons`.
- `blocks/`: reusable blocks, including Vue.
- `e2e/`: end-to-end test projects.
- `supabase/`: Supabase functions and local configuration.
- `docker/`: container-related setup.

Important Studio folders:

- `apps/studio/pages/`: Next.js Pages Router routes, including API routes.
- `apps/studio/components/`: UI surfaces, layouts, feature components.
- `apps/studio/data/`: React Query hooks, mutations, fetchers, cache keys.
- `apps/studio/state/`: Valtio state stores for UI workflows.
- `apps/studio/lib/`: cross-cutting helpers for auth, constants, API, SQL, telemetry.
- `apps/studio/tests/`: test harness and feature/page tests.

Important backend-like folders:

- `apps/studio/pages/api/`: Next.js API routes.
- `apps/studio/lib/api/`: route wrappers, auth helpers, self-hosted API helpers.
- `packages/pg-meta/`: SQL and metadata helpers consumed by Studio.

## Entry Point Walkthrough

Frontend entry point:

```tsx
// apps/studio/pages/_app.tsx:171-250
<ErrorBoundary FallbackComponent={GlobalErrorBoundaryState} onError={errorBoundaryHandler}>
  <QueryClientProvider client={queryClient}>       // React Query cache for server state
    <NuqsAdapter>                                  // typed URL query state
      <HydrationBoundary state={pageProps.dehydratedState}>
        <AuthProvider>                             // platform auth context
          <FeatureFlagProviderWithOrgContext ...>  // feature flags with org context
            <ProfileProvider>
              <TimezoneProvider>
                <RouteValidationWrapper>           // route/project/org access checks
                  {getLayout(<Component {...pageProps} />)}
                </RouteValidationWrapper>
              </TimezoneProvider>
            </ProfileProvider>
          </FeatureFlagProviderWithOrgContext>
        </AuthProvider>
      </HydrationBoundary>
    </NuqsAdapter>
  </QueryClientProvider>
</ErrorBoundary>
```

Backend route anatomy:

```ts
// apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:8-27
export default (req, res) =>
  apiWrapper(req, res, handler, { withAuth: true }) // auth and catchall wrapper

async function handler(req, res) {
  switch (req.method) {
    case 'POST':
      return handlePost(req, res)                   // only POST can execute SQL
    default:
      res.setHeader('Allow', ['POST'])
      res.status(405).json({ error: { message: `Method ${method} Not Allowed` } })
  }
}
```

## TypeScript Orientation

Discriminated unions help the table editor know what kind of database entity it is rendering:

```ts
// apps/studio/data/table-editor/table-editor-types.ts:19-58
export interface Table extends Omit<PGTable, 'columns'> {
  entity_type: ENTITY_TYPE.TABLE       // discriminator
  columns: SafePostgresColumn[]
  relationships: TableRelationship[]
}

export type Entity =
  | Table
  | PartitionedTable
  | View
  | MaterializedView
  | ForeignTable

export function isTableLike(entity?: Entity): entity is TableLike {
  return isTable(entity) || isPartitionedTable(entity) // narrows type after check
}
```

A junior may see autocomplete. The deeper lesson is that `entity_type` lets UI code safely decide whether editing is possible.

## Three React Component Anatomies

1. Route component: `apps/studio/pages/project/[ref]/editor/[id].tsx:14-24`

```tsx
const { id: _id, ref: projectRef } = useParams()
const id = _id ? Number(_id) : undefined
const { data: project } = useSelectedProjectQuery()
const { data: selectedTable, isPending: isLoading } = useTableEditorQuery({
  projectRef: project?.ref,             // project identity comes from selected project state
  connectionString: project?.connectionString,
  id,                                   // URL param becomes query input
})
```

2. Feature component: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61`

```tsx
const { can: canEditTables } = useAsyncCheckPermissions(
  PermissionAction.TENANT_SQL_ADMIN_WRITE,
  'tables'
)
const { can: canEditColumns } = useAsyncCheckPermissions(
  PermissionAction.TENANT_SQL_ADMIN_WRITE,
  'columns'
)
const isReadOnly = !canEditTables && !canEditColumns // permissions drive edit mode
```

3. Provider component: `apps/studio/state/table-editor-table.tsx:220-257`

```tsx
const state = useRef(createTableEditorTableState({ ... })).current

useEffect(() => {
  if (typeof window !== 'undefined') {
    return subscribe(state, () => {
      saveTableEditorStateToLocalStorageDebounced({
        gridColumns: state.gridColumns, // persistent UI preference, not database data
        projectRef,
        tableId: state.table.id,
      })
    })
  }
}, [])
```

## Three Backend Route Or Function Anatomies

1. API wrapper: `apps/studio/lib/api/apiWrapper.ts:27-57`. It authenticates only on the hosted platform (`IS_PLATFORM && withAuth`, line 41), passes claims to handlers, and is *meant* to catch unhandled errors. Look closely at line 53: the handler's promise is returned without `await`, so async errors escape the `try`. The senior guide explains why that matters.

2. API auth: `apps/studio/lib/api/apiAuthenticate.ts:37-52`. It extracts a bearer token, calls GoTrue claims lookup, and fails if claims are missing.

3. Self-hosted query execution: `apps/studio/lib/api/self-hosted/query.ts:20-67`. It encrypts a local connection string, calls pg-meta, parses pg-meta errors with a schema, and records Sentry span attributes.

## Domain Glossary

Technical:

- React Query: server-state cache and mutation system.
- Valtio: proxy-based state for interactive UI state.
- pg-meta: Supabase service/helpers for database metadata and SQL execution.
- SafeSqlFragment: branded SQL fragment type used to reduce unsafe string SQL.
- Pages Router: Next.js route system where files under `pages/` become routes.

Domain:

- Project ref: unique Supabase project identifier.
- Table editor: dashboard surface for browsing and editing database tables.
- Entity: table, partitioned table, view, materialized view, or foreign table.
- Role impersonation: query execution mode that simulates another Postgres role.
- Preflight check: EXPLAIN-based cost check before running risky SQL.

## Junior Socratic Checkpoint

1. Why does `_app.tsx` wrap pages in `QueryClientProvider`?
2. What file owns the route `/project/[ref]/editor/[id]`?
3. Why is `id` converted with `Number(_id)`?
4. What makes `Entity` safer than `any`?
5. Why does `TableGridEditor` check permissions before setting `editable`?
6. Where does SQL execution leave the frontend component layer?
7. What test protects retry behavior?

## How To Self-Grade

Strong answers cite files, explain order, and distinguish responsibilities. For example, a strong answer to question 6 mentions `apps/studio/data/table-rows/table-rows-query.ts:371-382` calling `executeSql`, then `apps/studio/data/sql/execute-sql-query.ts:136-149` posting to `/platform/pg-meta/{ref}/query`.

