# Mission Learning Path Journal

## Mission Design Rationale

The missions start with the repo heartbeat: scripts, workspace shape, and Studio entry points. They then move into TypeScript contracts, components, data fetching, state ownership, API boundaries, and testing. The final missions train senior judgment: performance, security, bug injection, and git-history interpretation.

## Ordering

Missions 1-8 teach orientation. Missions 9-17 teach cross-file flow. Missions 18-24 teach skepticism and ownership. Mission 25 asks you to produce missing documentation yourself.

## Chosen Code Paths

The table editor was chosen because it is a real Supabase workflow and not a toy. It uses:

- Route: `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`
- Component: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:35-209`
- Type model: `apps/studio/data/table-editor/table-editor-types.ts:19-96`
- Data fetching: `apps/studio/data/table-editor/table-editor-query.ts:18-76`
- Row SQL: `apps/studio/data/table-rows/table-rows-query.ts:118-198`, `apps/studio/data/table-rows/table-rows-query.ts:321-420`
- API/fetching: `apps/studio/data/fetchers.ts:30-43`, `apps/studio/data/sql/execute-sql-query.ts:51-195`
- Tests: `apps/studio/data/table-rows/table-rows-query.test.ts:5-38`

## Skill By Tier

Junior: name files, explain responsibility, follow props and params.

Mid-level: trace state ownership, cache keys, mutations, and API contracts.

Senior: identify failure modes, security boundaries, performance limits, missing tests, and change risk.

## Gaps Adapted

There is no Prisma/TypeORM/NestJS path in the inspected Studio table editor flow. Missions use pg-meta SQL and Next.js API routes instead. GraphQL exists in the repo, but it is not the central anchor for this learning path.

