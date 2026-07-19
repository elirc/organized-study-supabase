# Hands-On Kata Lab

This suite is for learners who understand by doing. It turns the repo into small practice loops: read a file, make a tiny plan, sketch fake code, compare to real patterns, and optionally implement only when the exercise asks for it.

The kata style is intentionally practical. You should finish each exercise with one of these artifacts:

- A trace note.
- A fake implementation sketch.
- A test plan.
- A small real diff.
- A review of why your first idea was too broad.

## Files In This Suite

1. `01-reading-katas.md` teaches code-reading drills with concrete outputs.
2. `02-refactor-katas.md` teaches low-risk refactoring habits using fake code first.
3. `03-testing-katas.md` teaches how to choose focused tests for Studio patterns.
4. `04-fake-code-workbench.md` gives reusable fake-code examples that mirror the repo.
5. `JOURNAL.md` gives a template for recording kata attempts and lessons.

## Rules For Katas

- Keep each kata small enough to finish in one sitting.
- Copy local patterns before inventing new ones.
- Write fake code first when the real change touches SQL, auth, permissions, or cache behavior.
- Stop after the requested scope. The goal is skill, not churn.

## Starter Prompt

```text
I am doing Hands-On Kata Lab 2.
Help me write fake code first, then compare it to Studio patterns.
Do not edit real files unless I explicitly ask.
```

## Fake Teaching Example

```ts
// fake example: kata artifact, not repo code
function getReadOnlyReason(input: {
  canEdit: boolean
  isTableLike: boolean
  isSchemaLocked: boolean
}) {
  if (!input.canEdit) return 'permission'
  if (!input.isTableLike) return 'entity-type'
  if (input.isSchemaLocked) return 'schema-lock'
  return null
}
```

This kind of fake function lets you practice branching and test thinking before touching a UI component.
