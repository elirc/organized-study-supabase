# Codex Learning Documentation

This folder is a permanent learning layer for this repository. It does not replace the project README or official docs. It is a training map for reading, tracing, reviewing, debugging, and eventually extending a large TypeScript monorepo with stronger engineering judgment.

The repo is a pnpm/Turbo monorepo for Supabase's frontend and related packages. The strongest learning anchor is `apps/studio`, a Next.js Pages Router application for the Supabase dashboard. Studio gives you a real product path through React, TypeScript, Next.js routes, React Query, Valtio state, pg-meta SQL execution, API wrappers, auth checks, and Vitest tests.

## The Ten Suites

| Suite | Use it for |
| --- | --- |
| `architectural-cartographer/` | Top-down system orientation, architecture critique, reading maps, debugging and ownership guides. |
| `mission-learning-path/` | Active exercises that force you to inspect, annotate, answer, and self-grade. |
| `user-story-build-path/` | Ten progressive implementation plans. Do not implement them all at once. Use them as tickets. |
| `technology-best-practices/` | Real examples of how this repo uses React, TypeScript, Next.js, React Query, Valtio, SQL, APIs, and tests. |
| `visual-flow-atlas/` | Diagram-first learning for visual thinkers: feature flows, state maps, cache maps, boundaries, and risk heat maps. |
| `socratic-apprenticeship/` | Question-led learning with guided dialogues, debugging interrogations, and self-review rubrics. |
| `hands-on-kata-lab/` | Learn-by-doing practice loops with reading katas, refactor katas, testing katas, and fake-code workbenches. |
| `spaced-retrieval-review/` | Memory-first review decks, compare/contrast drills, explain-from-memory prompts, and capstone review loops. |
| `javascript-fundamentals-tutorial/` | Tutorial path for JavaScript fundamentals using repo examples: functions, arrays, objects, async, errors, browser APIs, and side effects. |
| `react-typescript-next-tutorial/` | Tutorial path for React, TypeScript, Next.js, React Query, and testing, grounded in Studio and shared UI examples. |

## Recommended Reading Order

1. `architectural-cartographer/00-reading-map.md`
2. `architectural-cartographer/01-junior-engineer.md`
3. `technology-best-practices/01-technology-map.md`
4. `mission-learning-path/01-tier-1-junior-missions.md`
5. `user-story-build-path/01-stories.md`
6. `architectural-cartographer/02-mid-level-engineer.md`
7. `technology-best-practices/02-real-code-patterns.md`
8. `architectural-cartographer/03-senior-engineer.md`

## Choose By Learning Style

Use the newer strategy suites when you want to learn the same codebase through a different teaching mode:

- If your main goal is JavaScript fluency, start with `javascript-fundamentals-tutorial/README.md`.
- If your main goal is frontend app technology, start with `react-typescript-next-tutorial/README.md`.
- If you think in pictures, start with `visual-flow-atlas/01-feature-flow-diagrams.md`, then draw the table editor read path.
- If you learn by being questioned, use `socratic-apprenticeship/01-question-ladders.md` and answer before reading the suggested explanation.
- If you need to touch examples, use `hands-on-kata-lab/01-reading-katas.md`, then `hands-on-kata-lab/04-fake-code-workbench.md`.
- If you forget details after reading, use `spaced-retrieval-review/01-daily-decks.md` for five-minute recall sessions.

## JavaScript Skill-Building Path

Use this order when your priority is becoming stronger at JavaScript and the technologies around it:

1. `javascript-fundamentals-tutorial/01-values-functions-and-modules.md`
2. `javascript-fundamentals-tutorial/02-arrays-objects-and-data-shaping.md`
3. `javascript-fundamentals-tutorial/03-control-flow-errors-and-async.md`
4. `javascript-fundamentals-tutorial/04-browser-runtime-and-side-effects.md`
5. `javascript-fundamentals-tutorial/05-practice-projects.md`
6. `react-typescript-next-tutorial/01-react-components-and-props.md`
7. `react-typescript-next-tutorial/02-typescript-for-app-code.md`
8. `react-typescript-next-tutorial/03-nextjs-pages-layouts-and-api-routes.md`
9. `react-typescript-next-tutorial/04-react-query-and-server-state.md`
10. `react-typescript-next-tutorial/05-testing-and-debugging-react-tech.md`

After each lesson, write one fake code example of your own and link it back to one real file from the repo.

## Strategy Suite Cross-Training

A strong weekly loop is:

1. Learn the language or framework concept in `javascript-fundamentals-tutorial/` or `react-typescript-next-tutorial/`.
2. Read the matching repo pattern in `technology-best-practices/`.
3. Draw it in `visual-flow-atlas/`.
4. Question yourself with `socratic-apprenticeship/`.
5. Practice it with `hands-on-kata-lab/`.
6. Recall it two days later with `spaced-retrieval-review/`.

For example, after studying React Query:

```text
Tutorial: react-typescript-next-tutorial/04-react-query-and-server-state.md
Read: technology-best-practices/02-real-code-patterns.md
Draw: visual-flow-atlas/02-state-cache-maps.md
Question: socratic-apprenticeship/01-question-ladders.md
Practice: hands-on-kata-lab/03-testing-katas.md
Recall: spaced-retrieval-review/02-compare-and-contrast-drills.md
```

## How To Use These Docs With Codex

Use Codex as a pair-programming mentor, not an autopilot. A strong learning prompt is:

```text
I am reading apps/studio/data/table-rows/table-rows-query.ts:321-420.
Ask me questions before explaining. Help me trace why the query key excludes preflightCheck.
Do not write code yet.
```

When using the user stories, first write your own plan. Then ask Codex to critique the plan against existing patterns. Only after that should you ask for code hints.

## How Not To Let Codex Do All The Thinking

- Before asking for an answer, name the files you inspected.
- Before asking for code, explain the smallest behavior you want to change.
- Before accepting generated code, ask which existing pattern it copied.
- After every diff, ask: "What changed, what could break, and what test would prove it?"

## A 30-Day Self-Study Loop

Days 1-7: read entry points and map folders. Focus on `package.json`, `pnpm-workspace.yaml`, `apps/studio/pages/_app.tsx`, and `apps/studio/pages/project/[ref]/editor/[id].tsx`.

Days 8-14: trace one data flow. Follow table editor route -> `useTableEditorQuery` -> `useTableRowsQuery` -> `executeSql` -> pg-meta API route.

Days 15-21: study state and side effects. Read `apps/studio/state/table-editor.tsx`, `apps/studio/state/table-editor-table.tsx`, and the operation queue save mutation.

Days 22-26: study tests and failure paths. Read Vitest examples, API wrapper tests, and retry/error handling.

Days 27-30: explain the system out loud, review a hypothetical diff, and pick one user story to implement with hints only.
