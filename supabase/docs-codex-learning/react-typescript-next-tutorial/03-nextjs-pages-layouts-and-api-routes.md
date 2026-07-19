# Next.js Pages, Layouts, And API Routes

## Lesson Goal

Learn how this repo uses Next.js Pages Router for pages, app shell layout, page-specific layouts, and API routes.

## Concept 1: File Path Becomes Route

Codebase example: `apps/studio/pages/project/[ref]/editor/[id].tsx`

The brackets mean dynamic route params. The page reads `ref` and `id` from the URL, converts `id` to a number, loads table data, and renders the table editor.

Fake teaching example:

```tsx
// fake example: pages/project/[ref]/widgets/[widgetId].tsx
function WidgetPage() {
  const { ref, widgetId } = useParams()
  const id = widgetId ? Number(widgetId) : undefined

  return <WidgetEditor projectRef={ref} widgetId={id} />
}
```

Teaching point:

URL params are usually strings. Application code often needs to convert and validate them.

Practice:

1. Read `apps/studio/pages/project/[ref]/editor/[id].tsx`.
2. Identify each route param.
3. Explain why `_id` is converted with `Number`.

## Concept 2: Page-Level Layouts

Codebase examples:

- `apps/studio/types/next.ts`: `NextPageWithLayout`.
- `apps/studio/pages/project/[ref]/editor/[id].tsx`: assigns `TableEditorPage.getLayout`.
- `apps/studio/pages/_app.tsx`: calls `getLayout(<Component {...pageProps} />)`.

Fake teaching example:

```tsx
// fake example
const ProjectPage: NextPageWithLayout = () => {
  return <ProjectSettings />
}

ProjectPage.getLayout = (page) => (
  <DashboardLayout>
    <ProjectLayout>{page}</ProjectLayout>
  </DashboardLayout>
)
```

Teaching point:

The page owns its product-specific layout without putting every product layout inside `_app`.

Practice:

Trace:

```text
Page component -> getLayout property -> _app calls getLayout -> providers wrap everything
```

## Concept 3: `_app.tsx` Is The Global Shell

Codebase example: `apps/studio/pages/_app.tsx`

The app shell wraps pages with global providers:

- React Query provider.
- Hydration boundary.
- Auth provider.
- feature flags.
- profile/timezone/theme providers.
- route validation.
- command menu and global modals.
- telemetry and dev tools.

Fake teaching example:

```tsx
// fake example
function App({ Component, pageProps }) {
  const getLayout = Component.getLayout ?? ((page) => page)

  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider>{getLayout(<Component {...pageProps} />)}</AuthProvider>
    </QueryClientProvider>
  )
}
```

Teaching point:

Provider order matters because inner components can only use context from providers above them.

Practice:

Pick three providers in `apps/studio/pages/_app.tsx` and explain what kind of app-wide service each one supplies.

## Concept 4: API Routes Are Server Boundaries

Codebase example: `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`

The route receives a Next API request and response, wraps the handler with `apiWrapper`, allows POST, constructs headers, executes a query, and returns JSON.

Fake teaching example:

```ts
// fake example: pages/api/widgets/[id].ts
export default async function handler(req, res) {
  if (req.method !== 'GET') {
    res.setHeader('Allow', ['GET'])
    return res.status(405).json({ error: { message: 'Method not allowed' } })
  }

  const widget = await getWidget(req.query.id)
  return res.status(200).json(widget)
}
```

Teaching point:

API routes are not React. They run on the server side of Next.js and use request/response objects.

Practice:

1. Read `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`.
2. Identify the method guard.
3. Identify what is read from `req.body`.
4. Identify where the database execution helper is called.

## Concept 5: Request Categories

A strong API route distinguishes categories:

- method not allowed: 405.
- auth failure: usually 401 through shared wrapper.
- bad client input: 400.
- known downstream/database error: specific status and message shape.
- unexpected server failure: 500.

Fake teaching example:

```ts
// fake example
if (req.method !== 'POST') return res.status(405).json(...)
if (!isValidBody(req.body)) return res.status(400).json(...)

try {
  const data = await runWork(req.body)
  return res.status(200).json(data)
} catch (error) {
  return res.status(500).json({ error: { message: 'Unexpected server error' } })
}
```

Practice:

Write a fake route for `/api/projects/[ref]/status` that accepts only GET and returns 400 if `ref` is missing.

