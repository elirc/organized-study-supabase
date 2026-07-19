# 30-Day Technology Practice Plan

## Day 1

Focus area: monorepo basics. Files: `package.json:8-43`, `pnpm-workspace.yaml:1-5`. Concept: workspace scripts. Exercise: list run/test/build commands. Self-check: which command runs Studio only? Codex prompt: "Ask me to explain each root script before correcting me."

## Day 2

Focus area: Studio scripts. Files: `apps/studio/package.json:6-31`. Concept: app-level commands. Exercise: compare root `dev:studio` with app `dev`. Self-check: why does Studio default to port 8082? Codex prompt: "Quiz me on Studio scripts."

## Day 3

Focus area: app shell. Files: `apps/studio/pages/_app.tsx:171-250`. Concept: provider composition. Exercise: draw provider tree. Self-check: where does React Query enter? Codex prompt: "Ask me what each provider probably owns."

## Day 4

Focus area: routing. Files: `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`. Concept: Pages Router. Exercise: map URL params to hook variables. Self-check: why convert id to number?

## Day 5

Focus area: TypeScript entities. Files: `apps/studio/data/table-editor/table-editor-types.ts:19-96`. Concept: discriminated unions. Exercise: explain `isTableLike`. Self-check: why are views not editable tables?

## Day 6

Focus area: component props. Files: `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:30-61`. Concept: props and permissions. Exercise: derive `editable`. Self-check: what prevents write UI?

## Day 7

Focus area: layout composition. Files: `apps/studio/pages/project/[ref]/editor/[id].tsx:57-67`. Concept: page-level layout. Exercise: explain `getLayout`. Self-check: why not put table editor menu in `_app`?

## Day 8

Focus area: React Query metadata. Files: `apps/studio/data/table-editor/table-editor-query.ts:18-76`. Concept: query options. Exercise: trace `getTableEditor`. Self-check: what does `enabled` prevent?

## Day 9

Focus area: row fetching. Files: `apps/studio/data/table-rows/table-rows-query.ts:321-420`. Concept: staged data fetching. Exercise: list each input to `getTableRows`. Self-check: why prefetch metadata?

## Day 10

Focus area: query keys. Files: `apps/studio/data/table-rows/table-rows-query.ts:401-418`. Concept: cache correctness. Exercise: explain excluded `preflightCheck`. Self-check: what belongs in query keys?

## Day 11

Focus area: Valtio global state. Files: `apps/studio/state/table-editor.tsx:75-118`. Concept: UI state machines. Exercise: draw side panel states. Self-check: what opens a row side panel?

## Day 12

Focus area: Valtio per-table state. Files: `apps/studio/state/table-editor-table.tsx:20-206`. Concept: state scope. Exercise: identify per-table fields. Self-check: why reset selected rows on page change?

## Day 13

Focus area: operation queue. Files: `apps/studio/state/table-editor.tsx:239-360`. Concept: queued side effects. Exercise: trace conflict resolution. Self-check: what happens when editing a row pending deletion?

## Day 14

Focus area: mutation invalidation. Files: `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94`. Concept: stale server state. Exercise: explain invalidation. Self-check: what if this line is removed?

## Day 15

Focus area: SQL execution. Files: `apps/studio/data/sql/execute-sql-query.ts:51-104`. Concept: execution boundary. Exercise: list headers and guards. Self-check: why require projectRef?

## Day 16

Focus area: preflight. Files: `apps/studio/data/sql/execute-sql-query.ts:105-134`. Concept: database safety. Exercise: explain cost threshold. Self-check: what user behavior does this protect?

## Day 17

Focus area: typed fetchers. Files: `apps/studio/data/fetchers.ts:30-143`. Concept: request middleware. Exercise: trace request ID. Self-check: where is Authorization set?

## Day 18

Focus area: API wrapper. Files: `apps/studio/lib/api/apiWrapper.ts:27-57`. Concept: server boundary. Exercise: find raw error risk. Self-check: what should a safer 500 return?

## Day 19

Focus area: API auth. Files: `apps/studio/lib/api/apiAuthenticate.ts:37-52`. Concept: bearer claims. Exercise: trace missing token behavior. Self-check: why is runtime auth separate from UI auth?

## Day 20

Focus area: self-hosted query. Files: `apps/studio/lib/api/self-hosted/query.ts:20-67`. Concept: deployment modes. Exercise: compare platform vs self-hosted execution. Self-check: where is connection string encrypted?

## Day 21

Focus area: transaction save. Files: `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`. Concept: atomicity. Exercise: explain operation sorting. Self-check: why use one transaction?

## Day 22

Focus area: tests. Files: `apps/studio/data/table-rows/table-rows-query.test.ts:5-38`. Concept: focused unit tests. Exercise: explain each test case. Self-check: why test non-429 separately?

## Day 23

Focus area: mocked dependency tests. Files: `apps/studio/lib/project-supabase-client.test.ts:15-124`. Concept: mocking. Exercise: identify what is mocked and why. Self-check: what behavior is under test?

## Day 24

Focus area: test config. Files: `apps/studio/vitest.config.ts:12-49`. Concept: jsdom and setup. Exercise: explain coverage include/exclude. Self-check: what files get coverage?

## Day 25

Focus area: security audit. Files: `apps/studio/hooks/misc/withAuth.tsx:15-32`, `apps/studio/lib/api/apiWrapper.ts:27-57`. Concept: auth boundaries. Exercise: list page vs API auth differences. Self-check: what does self-hosted skip?

## Day 26

Focus area: performance audit. Files: `apps/studio/data/table-rows/table-rows-query.ts:200-305`. Concept: memory risk. Exercise: design streaming export. Self-check: why is accumulating rows risky?

## Day 27

Focus area: code review. Files: `apps/studio/data/table-rows/table-rows-query.ts:401-418`. Concept: diff risk. Exercise: review a hypothetical query key change. Self-check: what user-visible bug could appear?

## Day 28

Focus area: feature planning. Files: user-story Story 5 and `apps/studio/state/table-editor.tsx:292-320`. Concept: safe destructive actions. Exercise: write implementation plan. Self-check: where should confirmation live?

## Day 29

Focus area: interview explanation. Files: `apps/studio/pages/project/[ref]/editor/[id].tsx`, `apps/studio/data/sql/execute-sql-query.ts`. Concept: concise system walkthrough. Exercise: explain route-to-database flow in two minutes. Self-check: did you mention trade-offs?

## Day 30

Focus area: capstone. Files: table editor path plus one test. Concept: independent engineering judgment. Exercise: choose one story, write plan, ask Codex for critique only. Self-check: can you name risks and tests before coding?

