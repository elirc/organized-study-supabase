# User Stories

## Story 1: Clarify Missing Table Recovery

**Difficulty:** Easy

**Estimated Time:** 1 hour

**Skills You'll Practice:** React component reading, conditional rendering, UX copy

**The Story:** As a dashboard user, I want clearer recovery actions when a table cannot be found so that I know whether to close the tab or return to the editor.

**Why This Story Matters:** The current missing-table state already handles several branches, but improving clarity helps users recover from deleted or inaccessible tables.

**Acceptance Criteria:**
- [ ] Missing table state still appears when `selectedTable` is absent.
- [ ] User can close the stale tab when a tab exists.
- [ ] User can return to the table editor when no table tab exists.
- [ ] Copy distinguishes "deleted or inaccessible" from generic failure.

**Files You'll Likely Touch:**
`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx` because it owns the missing-table admonition.

**Relevant Existing Patterns:**
Study `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:122-168` for existing fallback branches.

**High-Level Implementation Plan:**
1. In `TableGridEditor`, find the `!selectedTable` branch.
2. Adjust only the admonition title/description and button labels.
3. Preserve existing `tabs.handleTabClose` and `Link` behavior.
4. Manually verify all three branches: tab exists, other tabs exist, no tabs exist.

**Testing and Verification Plan:**
Manual verification is acceptable for this copy-level story. If adding tests, render `TableGridEditor` with mocked tab state and absent selected table.

**Tips:**
- Do not change route paths.
- Keep `onClick={() => setLastVisitedTable(undefined)}` behavior.
- Keep `projectRef` interpolation unchanged.

**What Could Go Wrong:**
- Breaking stale tab cleanup by changing `tabs.handleTabClose`.
- Creating copy that implies a permission error when the table was deleted.
- Accidentally changing the fallback route.

**Stretch Goal:**
Add a small secondary line showing the missing table ID.

**Connects To:**
Story 2, because both improve table editor UX without changing data behavior.

## Story 2: Add Read-Only Reason Text

**Difficulty:** Easy

**Estimated Time:** 1.5 hours

**Skills You'll Practice:** permissions, component state derivation, conditional UI

**The Story:** As a dashboard user, I want to know why the table editor is read-only so that I understand whether permissions or entity type prevents editing.

**Why This Story Matters:** `editable` depends on permissions, schema lock, and entity type. Surfacing the reason reduces confusion.

**Acceptance Criteria:**
- [ ] Read-only reason appears when editing is disabled.
- [ ] Permission-based and entity-type-based reasons are distinguishable.
- [ ] No message appears when editing is allowed.

**Files You'll Likely Touch:**
`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx` because it computes `isReadOnly`, `canEditViaTableEditor`, and `editable`.

**Relevant Existing Patterns:**
`apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:53-61` for permission checks; `apps/studio/components/interfaces/TableGridEditor/TableGridEditor.tsx:103-108` for editability.

**High-Level Implementation Plan:**
1. Derive a `readOnlyReason` after `editable`.
2. Prefer existing `Admonition` or small text styling already used in the component.
3. Render near the grid header without blocking the grid.
4. Keep all hooks above the "DO NOT PUT HOOKS AFTER THIS LINE" marker.

**Testing and Verification Plan:**
Manual states: no permission, view selected, locked schema, editable table. Add a component test only if mocks are already straightforward.

**Tips:**
- Do not call hooks conditionally.
- Reuse `isViewSelected`, `isTableSelected`, and `isSchemaLocked`.
- Avoid changing `editable` itself.

**What Could Go Wrong:**
- Hook order violation if logic is moved below early return.
- Showing a read-only warning for loading state.
- Mislabeling foreign tables.

**Stretch Goal:**
Add a tooltip linking read-only status to permission or schema lock cause.

**Connects To:**
Story 3 because both add safety feedback around user input.

## Story 3: Warn Before Disabling Preflight

**Difficulty:** Easy

**Estimated Time:** 2 hours

**Skills You'll Practice:** state reading, safety UX, SQL guardrails

**The Story:** As a database user, I want a warning before disabling preflight checks so that I understand the risk of running expensive queries.

**Why This Story Matters:** Preflight protects databases from expensive queries (`apps/studio/data/sql/execute-sql-query.ts:105-134`).

**Acceptance Criteria:**
- [ ] User sees a warning before disabling preflight for a table.
- [ ] User can confirm and proceed.
- [ ] User can cancel and keep preflight enabled.

**Files You'll Likely Touch:**
`apps/studio/state/table-editor-table.tsx` for preflight state; a table editor UI control file found by searching `preflightCheck`.

**Relevant Existing Patterns:**
`apps/studio/state/table-editor-table.tsx:204-205` stores preflight state. `apps/studio/data/table-rows/table-rows-query.ts:401-403` explains why preflight is excluded from query keys.

**High-Level Implementation Plan:**
1. Search for the UI that calls `setPreflightCheck`.
2. Add a confirmation path only when changing from true to false.
3. Keep state mutation in the existing store method.
4. Confirm the warning text mentions query cost, not security.

**Testing and Verification Plan:**
Manual: toggle from on to off, cancel, then confirm. If a test exists near the control, add a user-event test.

**Tips:**
- Do not add `preflightCheck` to query keys.
- Keep the actual SQL guard in `executeSql`.
- Use existing modal/alert patterns.

**What Could Go Wrong:**
- Toggling state before confirmation.
- Refetching data unnecessarily.
- Warning on every enable action instead of only disable.

**Stretch Goal:**
Remember that a user already acknowledged the warning for the current table.

**Connects To:**
Story 6 because both involve preflight behavior.

## Story 4: Show Pending Operation Count In Table Editor

**Difficulty:** Medium

**Estimated Time:** 3 hours

**Skills You'll Practice:** Valtio state, UI composition, operation queue

**The Story:** As a database editor, I want to see how many unsaved table changes are queued so that I know whether I need to save or discard work.

**Why This Story Matters:** Queued operations are important but easy to forget during grid editing.

**Acceptance Criteria:**
- [ ] Pending count appears when operation queue has operations.
- [ ] Count updates when operations are added or removed.
- [ ] Count disappears or reads zero when queue is empty.

**Files You'll Likely Touch:**
`apps/studio/state/table-editor.tsx` because it owns `operationQueue`; a layout/header component near `apps/studio/components/layouts/TableEditorLayout/`.

**Relevant Existing Patterns:**
`apps/studio/state/table-editor.tsx:239-360` for queue state and derived `hasPendingOperations`.

**High-Level Implementation Plan:**
1. Pick a visible table editor chrome component, likely under `TableEditorLayout`.
2. Read `useTableEditorStateSnapshot`.
3. Render `operationQueue.operations.length` in an existing header/action area.
4. Keep it display-only; do not mutate queue from the badge.

**Testing and Verification Plan:**
Manual: edit a cell, add row, remove operation. Add a component test if the header already has testing utilities.

**Tips:**
- Use the snapshot hook rather than importing raw state.
- Avoid placing the badge inside the grid body.
- Confirm count reflects conflict resolution after queue operation changes.

**What Could Go Wrong:**
- Snapshot causes unnecessary re-renders if used too high in the tree.
- Count includes operations that conflict and should be removed.
- Badge appears outside table editor.

**Stretch Goal:**
Clicking the count opens the operation queue side panel.

**Connects To:**
Story 5 because it builds on operation queue visibility.

## Story 5: Add Discard All Queued Changes Action

**Difficulty:** Medium

**Estimated Time:** 3.5 hours

**Skills You'll Practice:** Valtio actions, confirmation dialogs, destructive action UX

**The Story:** As a database editor, I want to discard all unsaved queued changes so that I can recover from a mistaken editing session.

**Why This Story Matters:** The state store already supports `clearQueue`, but the user workflow should make destructive clearing explicit.

**Acceptance Criteria:**
- [ ] Discard action appears only when operations are pending.
- [ ] Confirmation is required before clearing.
- [ ] Confirming clears queue and returns status to idle.
- [ ] Canceling preserves operations.

**Files You'll Likely Touch:**
`apps/studio/state/table-editor.tsx` for queue actions; operation queue UI under `apps/studio/components/interfaces/TableGridEditor/SidePanelEditor/OperationQueueSidePanel/`.

**Relevant Existing Patterns:**
`apps/studio/state/table-editor.tsx:292-320` for clear/remove/undo actions.

**High-Level Implementation Plan:**
1. Locate operation queue side panel components.
2. Add a "discard all" button near existing operation controls.
3. Use existing confirmation dialog pattern if available.
4. Call `clearQueue` only after confirmation.
5. Verify `operationQueue.status` returns to `idle`.

**Testing and Verification Plan:**
Manual with multiple queued operations. Add a focused component test if operation queue side panel is already testable.

**Tips:**
- Do not clear queue on side panel close.
- Keep single-operation remove behavior intact.
- Destructive buttons should be visually distinct using existing UI patterns.

**What Could Go Wrong:**
- Clearing without confirmation.
- Clearing operations while a save is in progress.
- Leaving status as pending after clear.

**Stretch Goal:**
Show the number of operations that will be discarded in the confirmation.

**Connects To:**
Story 8 because queue saving is transactional.

## Story 6: Add API-Level Validation For Query Route Body

**Difficulty:** Medium

**Estimated Time:** 4 hours

**Skills You'll Practice:** Next.js API routes, validation, error contracts

**The Story:** As a platform maintainer, I want the pg-meta query route to validate request bodies so that invalid requests fail clearly before reaching database execution.

**Why This Story Matters:** The route currently reads `req.body.query` directly (`apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:23-27`).

**Acceptance Criteria:**
- [ ] Missing `query` returns 400.
- [ ] Non-string query returns 400.
- [ ] Valid query behavior remains unchanged.
- [ ] Error response shape is consistent with route conventions.

**Files You'll Likely Touch:**
`apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts`; possibly a nearby test under `apps/studio/tests/pages/api/`.

**Relevant Existing Patterns:**
Zod usage appears in `apps/studio/lib/api/snippets.utils.ts` and `apps/studio/lib/ai/tools/studio-tools.ts`. Method guard is in `apps/studio/pages/api/platform/pg-meta/[ref]/query/index.ts:11-20`.

**High-Level Implementation Plan:**
1. Add a small schema or explicit validation in `handlePost`.
2. Return 400 before `constructHeaders` or `executeQuery`.
3. Keep `apiWrapper` unchanged.
4. Add tests for missing, invalid, and valid body.

**Testing and Verification Plan:**
Use existing API route test patterns. Mock `executeQuery` and assert it is not called for invalid bodies.

**Tips:**
- Keep validation local unless multiple routes need it.
- Do not validate SQL semantics here.
- Avoid changing response shape for pg-meta database errors.

**What Could Go Wrong:**
- Rejecting `SafeSqlFragment` string values because of over-strict validation.
- Returning 500 instead of 400.
- Breaking clients that send JSON with additional fields.

**Stretch Goal:**
Validate optional `disable_statement_timeout` if the route starts accepting it directly.

**Connects To:**
Story 7 because both improve API safety.

## Story 7: Harden API Wrapper Error Responses

**Difficulty:** Medium

**Estimated Time:** 4 hours

**Skills You'll Practice:** error handling, API contracts, tests

**The Story:** As a security-conscious maintainer, I want unhandled API errors to return a stable public message so that implementation details are not exposed.

**Why This Story Matters:** `apiWrapper` currently returns `{ error }` on 500 (`apps/studio/lib/api/apiWrapper.ts:54-56`). There is a more basic problem first. Line 53 is `return handler(req, res, claims)` with no `await`, so a rejection from an `async` handler never reaches that `catch`. Fixing only the payload would leave most real errors (every route handler is `async`) untouched.

**Acceptance Criteria:**
- [ ] The handler call is awaited, so async rejections are caught.
- [ ] Unhandled errors return a stable 500 message.
- [ ] Error details are logged or captured for maintainers.
- [ ] Auth failures still return 401.
- [ ] Existing tests are updated or new tests are added.

**Files You'll Likely Touch:**
`apps/studio/lib/api/apiWrapper.ts`; `apps/studio/lib/api/apiWrappers.test.ts`.

**Relevant Existing Patterns:**
`apps/studio/data/fetchers.ts:150-215` normalizes client-side errors; `apps/studio/lib/api/apiWrapper.ts:41-51` handles auth failures.

**High-Level Implementation Plan:**
1. Read existing `apiWrappers.test.ts`.
2. Replace raw error response with stable `{ error: { message } }`.
3. Add Sentry or console logging consistent with existing server code.
4. Preserve `isResponseOk` behavior.
5. Add two tests: a *synchronous* throw and an `async` handler that rejects. **Check:** the async test must fail on today's code (the wrapper's promise rejects) and pass after you add `await`. If it passes before your change, the test isn't exercising the bug.

**Testing and Verification Plan:**
Run the wrapper test file only. Then consider `pnpm --prefix ./apps/studio test` if time allows.

**Tips:**
- Do not change auth response behavior.
- Keep the message intentionally generic.
- Avoid serializing `Error` objects in responses.

**What Could Go Wrong:**
- Breaking tests expecting raw error objects.
- Losing observability by swallowing errors.
- Changing 401 payload accidentally.

**Stretch Goal:**
Include request ID in generic server error responses if available.

**Connects To:**
Story 10 because audit logging builds on stable error boundaries.

## Story 8: Add Operation Queue Transaction Test

**Difficulty:** Hard

**Estimated Time:** 5 hours

**Skills You'll Practice:** Vitest, mocking modules, transaction semantics

**The Story:** As a maintainer, I want tests proving queued table edits are saved in one transaction so that partial database updates do not slip in.

**Why This Story Matters:** `saveOperationQueue` promises transaction rollback behavior (`apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`).

**Acceptance Criteria:**
- [ ] Test proves multiple operations are passed to `executeSql` as one transaction.
- [ ] Test proves operation order is delete, add, edit.
- [ ] Test proves empty operation list does not call `executeSql`.

**Files You'll Likely Touch:**
Add `apps/studio/data/table-rows/operation-queue-save-mutation.test.ts`.

**Relevant Existing Patterns:**
`apps/studio/data/table-rows/table-rows-query.test.ts:5-38`; `apps/studio/lib/project-supabase-client.test.ts:15-124`.

**High-Level Implementation Plan:**
1. Mock `executeSql`.
2. Create representative queued operations from `apps/studio/state/table-editor-operation-queue.types.ts`.
3. Call `saveOperationQueue`.
4. Assert `executeSql` called once for non-empty queue.
5. Inspect SQL string enough to verify transaction and order.
6. Add empty queue test.

**Testing and Verification Plan:**
Run the new test file with Vitest. If brittle SQL strings make assertions hard, assert stable substrings and call count.

**Tips:**
- Prefer testing exported `saveOperationQueue`, not React hook behavior.
- Keep mocks small.
- Do not snapshot a huge SQL string.

**What Could Go Wrong:**
- Test couples too tightly to SQL formatting.
- Mock operation shape drifts from real types.
- Failing to cover empty queue.

**Stretch Goal:**
Test cache invalidation behavior in `useOperationQueueSaveMutation`.

**Connects To:**
Story 9 because stronger tests let you change save UX safely.

## Story 9: Add Save Progress Feedback For Queued Operations

**Difficulty:** Hard

**Estimated Time:** 6 hours

**Skills You'll Practice:** mutation state, Valtio status, UI feedback, tests

**The Story:** As a database editor, I want visible progress while queued operations are saving so that I do not close the editor or submit twice.

**Why This Story Matters:** Operation queue status exists but the UX should make save-in-progress clear.

**Acceptance Criteria:**
- [ ] Save action shows pending state during mutation.
- [ ] User cannot trigger duplicate saves while pending.
- [ ] Success clears or updates queue according to existing behavior.
- [ ] Error leaves operations available for retry.

**Files You'll Likely Touch:**
Operation queue side panel components; `apps/studio/state/table-editor.tsx`; `apps/studio/data/table-rows/operation-queue-save-mutation.ts`.

**Relevant Existing Patterns:**
Queue status methods in `apps/studio/state/table-editor.tsx:322-327`; mutation pending patterns in other `apps/studio/data/*-mutation.ts` files.

**High-Level Implementation Plan:**
1. Locate save button in operation queue UI.
2. Read existing mutation hook usage.
3. Set queue status to saving/pending at the right time if not already done.
4. Disable save while mutation is pending.
5. Preserve error behavior.
6. Add component or hook test if feasible.

**Testing and Verification Plan:**
Manual with slow network simulation or mocked delayed mutation. Verify success and error cases.

**Tips:**
- Do not clear queue before the mutation succeeds.
- Use mutation `isPending` where possible.
- Keep status source of truth clear.

**What Could Go Wrong:**
- Double-submit sends duplicate SQL.
- Error path loses queued operations.
- UI says saved before invalidation finishes.

**Stretch Goal:**
Show per-operation status after save fails.

**Connects To:**
Story 10 because progress and audit trails are both cross-cutting workflow features.

## Story 10: Add Table Edit Audit Trail

**Difficulty:** Expert

**Estimated Time:** 10-14 hours

**Skills You'll Practice:** architecture planning, persistence, API design, security, testing

**The Story:** As an organization admin, I want an audit trail of table editor changes so that I can understand who changed data through Studio.

**Why This Story Matters:** Database editing is powerful. Auditability improves trust and incident response.

**Acceptance Criteria:**
- [ ] Each queued save records actor, project ref, table IDs, operation types, timestamp, and result.
- [ ] Audit recording does not expose sensitive row values by default.
- [ ] Failed saves are distinguishable from successful saves.
- [ ] Audit storage works for platform or has a documented self-hosted behavior.
- [ ] Tests cover audit payload construction and failure behavior.

**Files You'll Likely Touch:**
`apps/studio/data/table-rows/operation-queue-save-mutation.ts`; a new API/data module for audit submission; possibly `apps/studio/pages/api/...`; tests under `apps/studio/data/table-rows/` or `apps/studio/lib/api/`.

**Relevant Existing Patterns:**
Operation queue transaction: `apps/studio/data/table-rows/operation-queue-save-mutation.ts:84-117`; API wrapper: `apps/studio/lib/api/apiWrapper.ts:27-57`; auth claims: `apps/studio/lib/api/apiAuthenticate.ts:37-52`; organization audit query patterns in `apps/studio/data/organizations/organization-audit-logs-query.ts`.

**High-Level Implementation Plan:**
1. Write a design note first: what data is safe to log?
2. Identify existing audit/log APIs before adding new storage.
3. Add a pure function that converts operations into redacted audit summary.
4. Call audit submission after save resolves, or record attempted/failed save carefully.
5. Keep audit failure from corrupting the user's table edit result unless product requirements say otherwise.
6. Add tests around redaction and success/failure behavior.
7. Review platform vs self-hosted implications.

**Testing and Verification Plan:**
Unit-test audit payload construction. Mock audit submission in operation queue save tests. Manually verify a queued save produces one audit event.

**Tips:**
- Do not log full row payloads without explicit product/security approval.
- Keep audit payload construction pure and testable.
- Include request ID if available.
- Think about retries and duplicate audit events.

**What Could Go Wrong:**
- Logging sensitive user data.
- Audit failure blocks legitimate saves unexpectedly.
- Duplicate events on retry.

**Stretch Goal:**
Add a read-only admin view for table editor audit events.

**Connects To:**
This is the capstone story. It forces you to use architecture, security, data flow, testing, and product judgment together.

