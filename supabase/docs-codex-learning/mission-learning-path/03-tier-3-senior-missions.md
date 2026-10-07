# Tier 3 Senior Missions

### Mission 18: Reverse-Engineer The Architecture Decisions

**Tier:** Senior

**Time Estimate:** 75 minutes

**Goal:** Infer why Studio uses its current route, state, query, and API structure.

**The Concept:** Senior engineers read architecture like a database migration history: current shape reflects old constraints and new priorities.

**Design Intent Before You Read the Code:** The design appears to separate global app shell, route-level layout, server state, UI state, and API execution boundaries.

**Find It In The Code:** Read `apps/studio/pages/_app.tsx:171-250`, `apps/studio/pages/project/[ref]/editor/[id].tsx:57-67`, `apps/studio/state/table-editor.tsx:75-118`, and `apps/studio/data/sql/execute-sql-query.ts:51-195`.

```tsx
// apps/studio/pages/project/[ref]/editor/[id].tsx:57-67
// Page-level layout keeps table-editor chrome near the route that needs it.
TableEditorPage.getLayout = (page) => (...)
```

**The Aha Moment:** Architecture is a set of trade-offs, not a set of perfect answers.

**Socratic Checkpoint:** Why Pages Router? Why React Query? Why Valtio? Why pg-meta? Why page-level layout?

**How to Self-Grade:** Strong answers use evidence and avoid claiming certainty where only inference is possible.

**Connects To:** Mission 19 because architecture decisions create bug surfaces.

### Mission 19: Find The Bugs Before They Happen

**Tier:** Senior

**Time Estimate:** 60 minutes

**Goal:** Predict likely bugs from code shape.

**The Concept:** Bug prediction is query planning for code. You estimate the expensive paths before they run in production.

**Design Intent Before You Read the Code:** Risk clusters around cache invalidation, permissions, SQL cost, large exports, and mode differences.

**Find It In The Code:** Read `apps/studio/data/table-rows/table-row-update-mutation.ts:77-94`, `apps/studio/data/table-rows/table-rows-query.ts:200-205`, and `apps/studio/hooks/misc/withAuth.tsx:29-32`.

```ts
// apps/studio/data/table-rows/table-rows-query.ts:200-205
// Existing TODO notes all-row CSV export can crash on big tables.
```

**The Aha Moment:** Comments about risk are production signals.

**Socratic Checkpoint:** What bug follows from missing invalidation? What bug follows from large exports? What bug follows from self-hosted auth differences? What is the user symptom? What log would you inspect?

**How to Self-Grade:** Strong answers describe symptoms, not just code concerns.

**Connects To:** Mission 20 because predicted bugs can become test scenarios.

### Mission 20: The Bug Injection Challenge

**Tier:** Senior

**Time Estimate:** 75 minutes

**Goal:** Design five bug scenarios without modifying code.

**The Concept:** A bug injection exercise is a fire drill. You learn where alarms should ring before there is smoke.

**Design Intent Before You Read the Code:** Each scenario should include a user-visible symptom and a test that would catch it.

**Find It In The Code:** Use `apps/studio/data/table-rows/table-rows-query.ts:401-418`, `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:103-108`, `apps/studio/data/sql/execute-sql-query.ts:105-134`, and `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`.

```ts
// apps/studio/data/table-rows/operation-queue-save-mutation.ts:104-106
const transactionSql = wrapWithTransaction(...)
const sql = wrapWithRoleImpersonation(transactionSql, roleImpersonationState)
```

**The Aha Moment:** Good bug scenarios target contracts between layers.

**Socratic Checkpoint:** What if transaction wrapping is removed? What if preflight is ignored? What if editability ignores entity type? What if query key changes? What if API route accepts GET?

**How to Self-Grade:** Strong answers include symptom, likely file, and test idea.

**Connects To:** Mission 23 because each scenario can become a missing test.

### Mission 21: Performance X-Ray

**Tier:** Senior

**Time Estimate:** 60 minutes

**Goal:** Evaluate performance posture in one feature flow.

**The Concept:** Performance is not only speed. In a database dashboard, performance means not accidentally hurting the user's database.

**Design Intent Before You Read the Code:** SQL-heavy UI should paginate, avoid massive in-memory operations, and preflight dangerous queries.

**Find It In The Code:** Read `apps/studio/data/sql/execute-sql-query.ts:19-26`, `apps/studio/data/sql/execute-sql-query.ts:71-75`, `apps/studio/data/sql/execute-sql-query.ts:105-134`, and `apps/studio/data/table-rows/table-rows-query.ts:235-305`.

```ts
// apps/studio/data/sql/execute-sql-query.ts:71-75
const sqlSize = new Blob([sql]).size
if (sqlSize > 0.98 * MB) throw new Error('Query is too large...')
```

**The Aha Moment:** Guardrails are part of performance engineering.

**Socratic Checkpoint:** What protects SQL size? What protects SQL cost? What still risks memory? Where is retry used? What metric would you monitor?

**How to Self-Grade:** Strong answers balance praise and risk.

**Connects To:** Mission 22 because performance and security share boundaries.

### Mission 22: The Security Audit

**Tier:** Senior

**Time Estimate:** 75 minutes

**Goal:** Audit auth, SQL safety, and error exposure.

**The Concept:** Security in Studio is like RLS in Postgres: every boundary needs an explicit rule.

**Design Intent Before You Read the Code:** Auth should apply to platform routes, SQL should use safe fragments, and errors should avoid leaking internals.

**Find It In The Code:** Read `apps/studio/lib/api/apiWrapper.ts:27-57`, `apps/studio/lib/api/apiAuthenticate.ts:37-52`, `apps/studio/data/sql/execute-sql-query.ts:28-44`, and `apps/studio/hooks/misc/withAuth.tsx:29-32`.

```ts
// apps/studio/lib/api/apiWrapper.ts:54-56
catch (error) {
  return res.status(500).json({ error }) // audit: could expose raw details
}
```

**The Aha Moment:** A catch block is a security boundary, but only for errors that actually reach it. Line 53 returns `handler(...)` without `await`, so async handler rejections bypass this `catch`. Also, `JSON.stringify(new Error())` is `{}`, so for real `Error`s the "leak" is an empty object. The danger is plain error-like objects. In self-hosted mode (`IS_PLATFORM` false, line 41) no API route authenticates at all. Studio relies on Kong `basic-auth` in front (`docker/volumes/api/kong.yml:406`).

**Socratic Checkpoint:** Where is bearer auth parsed? What does self-hosted skip? Where is SQL type safety enforced? Where could errors leak? What would you change first?

**How to Self-Grade:** Strong answers separate confirmed findings from risk hypotheses.

**Connects To:** Mission 23 because security fixes need tests.

### Mission 23: Write The Test That Doesn't Exist

**Tier:** Senior

**Time Estimate:** 90 minutes

**Goal:** Design a high-value missing test without adding it.

**The Concept:** A test is executable judgment. It says which behavior future diffs must not break.

**Design Intent Before You Read the Code:** Choose a risky behavior with a clear contract and controllable mocks.

**Find It In The Code:** Compare existing tests in `apps/studio/data/table-rows/table-rows-query.test.ts:5-38` and `apps/studio/lib/project-supabase-client.test.ts:15-124` with untested transaction behavior in `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`.

```ts
// apps/studio/data/table-rows/table-rows-query.test.ts:13-23
it('should retry on 429 errors with exponential backoff', async () => {
  // focused test around one risky helper
})
```

**The Aha Moment:** The best missing test protects a contract, not an implementation detail.

**Socratic Checkpoint:** What behavior is risky? What module owns it? What dependency would you mock? What assertion proves the contract? What should not be tested?

**How to Self-Grade:** Strong answers propose one focused test with arrange/act/assert.

**Connects To:** Mission 24 because git history helps pick tests.

### Mission 24: The Git History Tells A Story

**Tier:** Senior

**Time Estimate:** 45 minutes

**Goal:** Use commit history to infer current engineering priorities.

**The Concept:** Git history is the dashboard's migration log. Recent changes tell you what engineers are actively hardening.

**Design Intent Before You Read the Code:** Do not read commits as trivia. Read them as signals about risk, ownership, and evolution.

**Find It In The Code:** Run `git log --oneline -n 12` *in an upstream clone of supabase/supabase*. This study import is a single snapshot commit, so `git log` here shows only the import. The hashes below were recorded from the original working checkout. Recent themes there included SafeSql migration, React 19 upgrade, UI suffix cleanup, telemetry, and mobile overflow fixes. You can confirm the React 19 / Next 16 part locally in `pnpm-workspace.yaml:24-29`.

```text
12869fcd9f studio: flip executeSql signature to SafeSqlFragment (7/7)
39ec777d22 studio: SafeSql stragglers + remaining tests (6/7)
86a3f8b03d chore: upgrade to react-19
```

**The Aha Moment:** Repeated commit themes often reveal the codebase's current pressure points.

**Socratic Checkpoint:** What is being hardened? What changed recently in framework risk? What feature area is active? What tests might follow a migration? What would you inspect next?

**How to Self-Grade:** Strong answers connect commits to code files and possible review risks.

**Connects To:** Mission 25 because history tells you what docs would help future engineers.

