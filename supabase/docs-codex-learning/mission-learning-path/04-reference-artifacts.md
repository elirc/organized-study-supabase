# Reference Artifacts

### Mission 25: Write The Docs That Don't Exist

**Tier:** Senior

**Time Estimate:** 120 minutes

**Goal:** Create your own short guide for one feature flow after reading the code.

**The Concept:** Teaching the system is the final proof that you can navigate it.

**Design Intent Before You Read the Code:** Good docs cite files, describe ownership, name risks, and include a small debugging path.

**Find It In The Code:** Use the table editor path: `apps/studio/pages/project/[ref]/editor/[id].tsx:14-69`, `apps/studio/data/table-rows/table-rows-query.ts:321-420`, `apps/studio/data/sql/execute-sql-query.ts:51-195`, `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`.

```text
Write a one-page guide:
Route -> metadata hook -> grid component -> row query -> SQL executor -> API route -> cache invalidation.
```

**The Aha Moment:** If you can teach it simply, you understand the load-bearing parts.

**Socratic Checkpoint:** What is the entry point? What are the state homes? What is the riskiest boundary? What test protects it? What would you improve?

**How to Self-Grade:** Strong docs include line citations, a flow diagram, one risk, and one test idea.

**Connects To:** User stories 6-10 because they require independent feature planning.

## Doc 1: Junior Onboarding Checklist

- Day 1: read `package.json:8-43`, `pnpm-workspace.yaml:1-5`, `apps/studio/package.json:6-31`.
- Day 1: run no setup until you can explain what `dev:studio-local` does.
- First PR checklist: identify route, component, data hook, state owner, test target.
- Questions to ask: "Which package owns this?", "Is this UI state or server state?", "What cache invalidates?"

## Doc 2: Architecture Guide For New Engineers

Navigate from URL to route, then route to component, then component to hook, then hook to API. For table editor, start at `apps/studio/pages/project/[ref]/editor/[id].tsx:14-24`. Do not start in `components/grid` unless you already know what data enters it.

## Doc 3: Code Review Checklist

- Check behavior before style.
- Check query keys before rendering details.
- Check mutation invalidation.
- Check permissions and auth boundaries.
- Check TypeScript narrowing.
- Check tests.
- Check error states last, but do not skip them.

## Doc 4: Debugging Playbook

For stale table rows:

1. Confirm route params.
2. Confirm `useTableEditorQuery` is enabled.
3. Confirm row query key.
4. Confirm mutation invalidation.
5. Confirm API response and pg-meta error payload.

Use `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94` as the first invalidation reference.

## Doc 5: Change Playbook

Branch -> inspect existing pattern -> write plan -> implement smallest change -> add focused test -> run filtered test -> review diff -> broaden validation if needed.

For table features, inspect `apps/studio/data/table-rows/`, `apps/studio/state/table-editor.tsx`, and `apps/studio/components/interfaces/TableGridEditor/`.

## Doc 6: Senior Ownership Notes

Monitor query cost guard behavior, large export failures, raw API error exposure, self-hosted auth assumptions, and SafeSql migration consistency.

Improve: operation queue tests, streaming exports, error payload hardening, docs for platform vs self-hosted differences.

Leave alone unless needed: broad layout refactors, generated OpenAPI types, package-wide formatting.

## Doc 7: Interview Walkthrough

Practice answer:

"The Supabase Studio table editor starts with a Next.js route that reads project and table params, loads metadata through React Query, renders a permission-aware grid, stores interactive editor state in Valtio, builds SafeSql queries with pg-meta helpers, sends them through a typed API/fetcher boundary, and invalidates table-row caches after writes."

Trade-off answer:

"This gives strong separation between server state and UI state, but the feature is cross-cutting. A change to row behavior may touch route params, query keys, SQL generation, permissions, and cache invalidation."

