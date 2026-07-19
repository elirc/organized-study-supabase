# JavaScript Fundamentals Tutorial Journal

Use this journal to track the JavaScript skill you practiced, the real repo example you studied, and the fake code you wrote to prove you understood it.

## Entry Template

```md
Date:
Lesson:
Repo file studied:
JavaScript concept:

Real pattern I observed:

Fake code I wrote:

Input/output examples:

Mistake I corrected:

Next concept:
```

## Example Entry

```md
Date:
Lesson: Arrays, Objects, And Data Shaping
Repo file studied: packages/shared-data/tweets.ts
JavaScript concept: reduce and local array mutation

Real pattern I observed:
The weighted tweet picker copies the source array, totals weights with reduce, then removes selected items from the local copy.

Fake code I wrote:
pickWeighted(items, count)

Input/output examples:
[{ name: 'A', weight: 2 }, { name: 'B', weight: 1 }] with count 1 returns one item.

Mistake I corrected:
I first mutated the original array. The repo pattern copies first.

Next concept:
Browser guards and localStorage.
```

