# API And Database Patterns

## Main Boundaries

The table editor talks to Postgres through generated SQL, `executeSql`, openapi-fetch helpers, and pg-meta API routes. In self-hosted mode, there is a separate server-side query path.

## Example 1: SQL Execution Boundary

`apps/studio/data/sql/execute-sql-query.ts:51-75` validates `projectRef` and SQL size before making a request. `apps/studio/data/sql/execute-sql-query.ts:105-134` optionally runs a cost preflight before the real query.

What to copy: put database safety checks at the execution boundary, not scattered through individual UI components.

## Example 2: Query Key And Execution Behavior Are Separate

`apps/studio/data/table-rows/table-rows-query.ts:321-388` builds SQL for a selected table and executes it. `apps/studio/data/table-rows/table-rows-query.ts:401-418` intentionally removes `preflightCheck` from the React Query key because it changes execution behavior, not returned data.

What to copy: cache keys should represent data identity. Options that only affect transport, logging, preflight, or retry behavior usually do not belong in the key.

## Example 3: openapi-fetch Middleware

`apps/studio/data/fetchers.ts:52-64` constructs request headers with `X-Request-Id` and Authorization. `apps/studio/data/fetchers.ts:66-85` guards pg-meta calls when the connection string is missing. `apps/studio/data/fetchers.ts:87-132` installs request and response middleware.

What to copy: centralize cross-cutting API behavior. Request IDs, auth headers, retry metadata, and common error shaping should not be reimplemented in every hook.

## Example 4: API Wrapper Auth Boundary

`apps/studio/lib/api/apiWrapper.ts:27-56` wraps Next API handlers and optionally authenticates platform requests. `apps/studio/lib/api/apiAuthenticate.ts:37-52` extracts bearer tokens and fetches claims.

What to copy: keep UI auth and API auth separate. A visible route does not prove an API call is authorized.

## Example 5: Self-Hosted Query Path

`apps/studio/lib/api/self-hosted/query.ts:20-67` asserts self-hosted mode, encrypts the connection string, posts to pg-meta, parses database errors, and records Sentry span attributes.

What to copy: deployment-specific behavior should have a dedicated adapter. Do not mix platform and self-hosted assumptions in every feature hook.

## Risky Pattern To Review

`apps/studio/lib/api/apiWrapper.ts:54-56` returns the caught `error` object directly in a 500 response. That can be convenient during development, but a production hardening pass should serialize a safe message and request ID instead. Two details make this a good review exercise. (1) `JSON.stringify` of a real `Error` is `{}`, because its fields are non-enumerable. (2) The `try` wraps `return handler(...)` at line 53 with no `await`, so async handler rejections never reach this `catch`. Fix the `await` first, then the payload.

## Practice Tasks

- Trace `useTableRowsQuery` to `executeSql` and name every validation boundary.
- Explain why a missing `connectionString` becomes a client-side `ResponseError` before pg-meta is called.
- Write a doc-only safer 500 response shape for `apiWrapper`.

## Interview Talking Points

- Studio uses generated API types via `openapi-fetch` and central middleware for auth/error metadata.
- pg-meta is the database metadata/query boundary; UI code should not make raw database calls directly.
- The codebase has separate platform and self-hosted paths, which is a meaningful architectural trade-off.
