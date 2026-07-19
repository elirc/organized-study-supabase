# Compare And Contrast Drills

Many codebase mistakes come from confusing two nearby concepts. Use these drills to sharpen distinctions.

## Drill 1: React Query Versus Valtio

| React Query | Valtio |
| --- | --- |
| Server state | Local workflow state |
| Fetches and caches data | Tracks interaction state |
| Invalidated after writes | Mutated by UI actions |
| Examples: table metadata, table rows | Examples: selected cells, side panel, operation queue |

Fake teaching code:

```ts
// fake example: React Query
const rows = useQuery({
  queryKey: ['rows', projectRef, tableId],
  queryFn: fetchRows,
})

// fake example: Valtio
const editorState = proxy({
  selectedCell: null,
  operationQueue: [],
})
```

Recall prompt:

```text
Explain why unsaved row edits should not simply overwrite the fetched rows cache.
```

## Drill 2: Route Params Versus Query Variables

| Route Params | Query Variables |
| --- | --- |
| Usually strings from the URL | Typed values passed to hooks/functions |
| May be missing during render | Should be checked before fetch |
| Owned by Next.js routing | Owned by data hook contract |

Fake teaching code:

```tsx
// fake example
const { id } = useParams()
const tableId = id ? Number(id) : undefined

useTableQuery({ projectRef, tableId })
```

Recall prompt:

```text
Where should invalid `NaN` be prevented from triggering a request?
```

## Drill 3: Permission Versus Visibility

| Permission | Visibility |
| --- | --- |
| Determines whether action is allowed | Determines whether UI appears |
| Must be derived from auth/product rules | Can be a presentation choice |
| Security-sensitive | UX-sensitive |

Fake teaching code:

```ts
// fake example: visibility only
const showSaveButton = selectedRow !== null

// fake example: capability
const canSave = permissions.canEdit && isTableLike(entity)
```

Recall prompt:

```text
Why is hiding a button not the same thing as enforcing editability?
```

## Drill 4: Validation Versus SQL Safety

| Validation | SQL Safety |
| --- | --- |
| Checks request/body shape | Prevents unsafe query construction |
| Returns client errors for bad input | Protects execution boundary |
| Example: `query` must be a string | Example: identifiers/literals handled safely |

Fake teaching code:

```ts
// fake example: validation
if (typeof body.query !== 'string') throw new BadRequestError()

// fake example: SQL safety shape
sql`select * from ${ident(tableName)} where id = ${literal(id)}`
```

Recall prompt:

```text
Why does validating that `query` is a string not prove the SQL is safe?
```

## Drill 5: Characterization Test Versus Refactor Test

| Characterization Test | Refactor Test |
| --- | --- |
| Captures current behavior before change | Proves behavior stayed the same after cleanup |
| Useful for risky legacy or complex code | Useful after extracting helpers |
| Often asserts visible/output behavior | Avoids coupling to private implementation |

Fake teaching code:

```ts
// fake example: characterization
expect(orderOperations(input).map((op) => op.type)).toEqual(['delete', 'insert', 'update'])
```

Recall prompt:

```text
What behavior must be characterized before changing operation queue save logic?
```

