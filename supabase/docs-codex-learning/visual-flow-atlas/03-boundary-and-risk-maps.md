# Boundary And Risk Maps

## What Counts As A Boundary

A boundary is any place where assumptions must be translated:

- URL string to typed query variable.
- UI intent to permission-derived capability.
- React state to API request.
- API request to SQL execution.
- Platform request to self-hosted behavior.
- Dynamic database row to TypeScript type.

Studio has many boundaries because it is a dashboard over a database. That means visual maps should show not only paths, but also places to slow down.

## Boundary Map For SQL Execution

```text
[Component or hook]
user requests rows
  |
  v
[SQL builder]
construct query from table metadata, filters, sorting, pagination
  |
  v
[executeSql]
size checks, preflight checks, headers, project context
  |
  v
[pg-meta route]
method/auth/API wrapper behavior
  |
  v
[database]
query result or error
```

Real anchors:

- `apps/studio/data/table-rows/table-rows-query.ts`
- `apps/studio/data/sql/execute-sql-query.ts`
- `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`
- `apps/studio/lib/api/apiWrapper.ts`

## Risk Heat Map

Use this heat scale:

```text
Low    = copy text, local display only, no state
Medium = UI state, query key, form validation, route behavior
High   = permissions, auth, SQL, mutation, cache invalidation, self-hosted/platform split
```

Example risk labels:

```text
Route param conversion                Medium
Missing table fallback copy           Low
Read-only capability derivation       High
Query key composition                 High
Preflight SQL cost behavior           High
Operation queue side panel display    Medium
Operation queue save transaction      High
```

## Fake Code: Boundary Smells

```ts
// fake example: risky boundary smell
async function deleteRow(req: any) {
  // URL, auth, body, and SQL are all trusted at once.
  return executeSql(`delete from ${req.body.table} where id = ${req.body.id}`)
}
```

The visual map for this fake function has too many hidden arrows. A safer sketch separates boundaries:

```ts
// fake example: clearer boundary shape
const body = DeleteRowBody.parse(req.body)
const table = assertKnownTable(body.table)
const permission = await getRowPermission(req.user, table)

if (!permission.canDelete) {
  throw new ForbiddenError()
}

return executeSql(sql`
  delete from ${ident(table.name)}
  where id = ${literal(body.id)}
`)
```

This fake example is not prescribing exact Studio APIs. It is teaching the shape: validate, authorize, build safely, execute at the boundary.

## Boundary Questions By File Type

### Page File

- Which params come from the route?
- Are params converted before being passed down?
- Does the page own layout or feature logic?
- What happens while params are missing?

### Data Hook

- What is the query key?
- Which variables change returned data?
- Which variables only affect execution?
- Is `enabled` guarding incomplete inputs?
- How are errors surfaced?

### State Store

- Is this server data or workflow state?
- Who is allowed to mutate it?
- Does state reset when the selected entity changes?
- Does it conflict with React Query ownership?

### API Route

- Which HTTP methods are accepted?
- Where is auth enforced?
- Is the body validated?
- What response shape do errors use?
- Does it behave differently for platform and self-hosted contexts?

## Practice: Risk Annotate A User Story

Take `docs-codex-learning/user-story-build-path/01-stories.md` Story 6, API-level validation for the query route body.

Create this table before coding:

| Change Point | Boundary | Risk | Evidence To Read |
| --- | --- | --- | --- |
| Read `req.body.query` | API body to SQL input | High | `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts` |
| Return 400 | API error contract | Medium | Nearby API route tests and `apiWrapper` |
| Preserve valid SQL execution | SQL boundary | High | `executeQuery` and `executeSql` callers |

Then write one sentence:

```text
This change is small in lines but high in boundary risk because it sits before SQL execution.
```

That is the kind of judgment this suite is trying to build.

