# Socratic Apprenticeship

This suite is for learners who retain a codebase by being questioned through it. It teaches through prompts, dialogues, checkpoints, and review rubrics rather than direct explanation first.

Use it when you want Codex, a mentor, or your own notebook to ask questions before revealing answers. The style is:

1. Observe the code.
2. Make a claim.
3. Find evidence.
4. Revise the claim.
5. Explain the consequence.

## Files In This Suite

1. `01-question-ladders.md` gives beginner-to-senior question sequences for major Studio areas.
2. `02-guided-dialogues.md` shows sample mentor/student conversations with code examples.
3. `03-debugging-interrogations.md` teaches how to debug by narrowing hypotheses.
4. `04-self-review-rubrics.md` gives grading rubrics for explanations, diffs, and tests.
5. `JOURNAL.md` gives a template for recording claims, evidence, and revised answers.

## How To Use With Codex

Ask Codex for questions, not answers:

```text
I am studying apps/studio/data/table-rows/table-rows-query.ts.
Use the Socratic Apprenticeship style. Ask me one question at a time.
Do not summarize the file until I have answered five questions.
```

When you get stuck, ask for a hint that points to a file or line range, not a full explanation.

## Fake Teaching Example

```ts
// fake example: a hook worth questioning
export function useWidgetQuery({ projectRef, id }: WidgetVariables) {
  return useQuery({
    queryKey: ['widget', projectRef, id],
    queryFn: () => getWidget({ projectRef, id }),
    enabled: Boolean(projectRef && id),
  })
}
```

Good questions:

- What values determine the returned data?
- What happens if `id` is `0`?
- Does `Boolean(projectRef && id)` match the variable type?
- What test would catch an invalid disabled state?

The Socratic method turns a snippet into engineering judgment.
