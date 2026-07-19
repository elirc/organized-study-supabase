# Technology Best Practices Journal

## Technologies Identified

- pnpm workspaces and Turbo
- TypeScript
- React 19
- Next.js Pages Router
- TanStack React Query
- Valtio
- openapi-fetch
- pg-meta and SafeSql
- Next.js API routes
- Supabase Auth/GoTrue helpers
- Vitest and Testing Library
- Sentry and telemetry
- Tailwind and internal UI packages

## Priorities

High priority: TypeScript, React, Next.js, React Query, Valtio, API routes, pg-meta SQL, Vitest.

Medium priority: Sentry, feature flags, telemetry, package workspace tooling, styling.

Low priority for this learning path: GraphQL and AI tooling, because they are present but not central to the chosen table editor trace.

## Strong Patterns

- Query hook enablement in `apps/studio/data/table-editor/table-editor-query.ts:50-58`.
- API middleware adding request IDs and auth headers in `apps/studio/data/fetchers.ts:87-95`.
- Discriminated entity model in `apps/studio/data/table-editor/table-editor-types.ts:19-96`.
- Transactional operation queue save in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`.
- Focused utility tests in `apps/studio/data/table-rows/table-rows-query.test.ts:5-38`.

## Weak Or Inconsistent Patterns

- Some row mutation payloads use `any` (`apps/studio/data/table-rows/table-row-update-mutation.ts:15-16`).
- API wrapper raw error response is risky (`apps/studio/lib/api/apiWrapper.ts:54-56`).
- Large export path has known memory risk (`apps/studio/data/table-rows/table-rows-query.ts:200-205`).
- Validation is not equally visible across all API routes.

## Common Misunderstandings

Junior developers may confuse React Query server state with Valtio UI state. Mid-level engineers should notice query key design and invalidation. Senior engineers should notice where comments reveal technical debt and where platform/self-hosted modes change threat models.

