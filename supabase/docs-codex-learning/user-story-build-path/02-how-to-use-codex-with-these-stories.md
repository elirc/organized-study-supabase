# How To Use Codex With These Stories

## Start With Story 1

Read the story, then open the listed files. Before asking Codex anything, write:

- What behavior changes?
- What files are likely touched?
- What should not change?
- How will I verify it?

## Ask For Hints Instead Of Full Solutions

Use:

```text
I am working on Story 2. I found editable in TableGridEditor but I am unsure how to derive the reason text. Ask me questions and give one hint at a time.
```

## Ask Codex To Explain Patterns First

```text
Explain the pattern in apps/studio/data/table-rows/table-row-update-mutation.ts:77-94. Then ask me how I would apply it to my story.
```

## Ask Codex To Review Your Attempt

```text
Here is my diff. Review it like a senior engineer. Focus on behavior, cache invalidation, permissions, tests, and unrelated changes.
```

## Ask Codex To Create Tests After You Implement

```text
I implemented Story 8. Do not change production code. Add or suggest the smallest focused Vitest coverage for the behavior I changed.
```

## Ask Codex To Explain A Diff

```text
Explain this diff in three layers: user behavior, code flow, and risk. Then ask me two questions I should answer before opening a PR.
```

## Prevent Unrelated Changes

Say:

```text
Only touch files required for Story X. Do not refactor unrelated code, reformat whole files, or change production behavior outside the acceptance criteria.
```

## Checklist Before Accepting AI Code

- Does it copy an existing repo pattern?
- Are imports local and conventional?
- Did it touch only expected files?
- Are query keys and invalidation correct?
- Does it preserve auth and permission checks?
- Is there a test or manual verification plan?

## Checklist Before Opening A PR

- Acceptance criteria pass.
- Diff is small enough to review.
- You can explain every touched file.
- Tests were run or you can explain why not.
- No unrelated docs, config, or formatting churn.

## Example Prompts

Understanding a file:

```text
Walk me through apps/studio/data/sql/execute-sql-query.ts:51-195 chronologically. Pause after each boundary and ask me what I think happens next.
```

Tracing a bug:

```text
The table grid does not refresh after saving. Help me trace route -> mutation -> invalidation -> query key. Do not jump to a fix.
```

Planning a change:

```text
I need to add Story 5. Help me write an implementation plan that follows existing Valtio and confirmation dialog patterns.
```

Reviewing a diff:

```text
Review this as if you own Studio. Prioritize behavior bugs, security, cache invalidation, and missing tests.
```

Writing tests:

```text
Suggest the smallest Vitest test for this helper. Prefer mocking dependencies over rendering the full app.
```

Hints only:

```text
Give me one hint. Wait for my answer before giving another.
```

