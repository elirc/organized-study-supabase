# Testing Patterns

## Testing Stack

Studio uses Vitest for unit/component/API-style tests and Playwright for end-to-end flows. The table editor path also depends on pg-meta tests for SQL generation confidence.

## Example 1: Focused Unit Test For Retry Behavior

`apps/studio/data/table-rows/table-rows-query.test.ts:5-38` tests `executeWithRetry` success, retry on 429, max retries, and non-429 failure.

What to copy: small utility behavior should have fast tests with one responsibility per case. This is cheaper than only discovering retry bugs through browser tests.

## Example 2: API Wrapper Test With Mocks

`apps/studio/lib/api/apiWrappers.test.ts:9-16` mocks constants and `apiAuthenticate`. `apps/studio/lib/api/apiWrappers.test.ts:30-61` verifies unauthenticated bypass, authenticated claims passing, and 401 behavior.

What to copy: for boundary wrappers, mock the dependency and assert calls into the wrapped handler. Do not spin up the whole app for a middleware unit.

## Example 3: SQL Identifier Edge Cases

`apps/studio/lib/sql-identifier-quoting.test.ts:6-102` tests reserved words, case, special characters, numeric prefixes, and empty strings.

What to copy: SQL helper tests should include awkward identifiers users actually create. Database dashboards fail in the corners: mixed case, spaces, keywords, and escaped quotes.

## Example 4: pg-meta SQL Generation With Real Database Fixtures

`packages/pg-meta/test/query/table-row-query.test.ts:18-27` defines a `withTestDatabase` helper. `packages/pg-meta/test/query/table-row-query.test.ts:63-125` creates an enum-array table, generates SQL, snapshots it, executes it, and verifies output.

What to copy: when SQL generation is the product, test both the generated SQL and the executed result.

## Example 5: Playwright End-To-End Queue Flow

`e2e/studio/features/queue-table-operations.spec.ts:25-86` creates a table, edits a cell, verifies pending changes, reviews the queue, saves, and verifies the rendered value. `e2e/studio/features/queue-table-operations.spec.ts:88-135` verifies discard behavior.

What to copy: E2E tests should prove the user-visible contract, not implementation details. This test reads like the product workflow.

## Gaps And Watch Points

The docs identify some risky behavior that would benefit from additional tests: large CSV export failure handling, safe 500 serialization in `apiWrapper` (including an `async` handler that rejects, which today escapes the catch because line 53 lacks `await`), and operation queue edge cases when multiple operations target the same row. `sortOperations` (`apps/studio/data/table-rows/operation-queue-save-mutation.ts:72-82`) reorders by type (DELETE → ADD → EDIT), so the user's cross-type order is not preserved.

## Practice Tasks

- Add a doc-only test plan for `fetchAllTableRows` when pg-meta returns a large-table error.
- Explain which table editor behavior should be unit tested and which requires Playwright.
- Review a hypothetical operation queue change and name the fastest test that would catch a regression.

## Interview Talking Points

- The repo mixes fast unit tests, API-wrapper tests, SQL-generation tests, and browser flows.
- SQL generation is tested at a lower layer in `packages/pg-meta`, while Studio tests cover UI and API behavior.
- Good test choice depends on the failure mode: pure utility, boundary wrapper, generated SQL, or real user workflow.
