# grill-with-docs-mcqs

A relentless interview to sharpen a plan or design — with docs (ADRs and
glossary) written as you go, and every grilling question posed as a multiple
choice question.

## What it does

This is a modified version of the "Grill with Docs" skill that changes how the
grilling questions are presented. The interrogation itself is unchanged: the
plan gets stress-tested hard, decisions get recorded, and ADRs and glossary
entries are produced along the way. The difference is the format — instead of
open-ended interview questions, every question comes as a multiple choice set
of real, plausible options, with a recommended answer clearly indicated. You
pick rather than compose, which keeps the interrogation fast and makes the
trade-offs visible side by side.

It works by combining two skills:

- **grilling** — the relentless interview that stress-tests a plan, decision,
  or idea.
- **domain-modeling** — the part that captures the fallout as ADRs and
  `GLOSSARY.md` entries while you decide.

Both skills are required; this one only overrides the question format.

## How to invoke

This skill has `disable-model-invocation: true`, so the agent won't trigger it
on its own. Ask for it explicitly:

```
/grill-with-docs-mcqs
grill my plan for the pagination refactor, but as MCQs
```

## Example question

Instead of asking "How should we handle pagination?", the skill asks:

> **1. How should `/items` paginate with ~50M rows?**
>
> - ⭐ **Cursor pagination with an opaque keyset** (recommended) — stable under
>   concurrent inserts, no `OFFSET` scans, cheap to cache.
> - Offset pagination with `LIMIT/OFFSET` — simple to build, but page 10,000
>   gets slow and rows shift between pages.
> - Fetch everything and paginate client-side — fine at 100 rows, painful at
>   50M.
> - Infinite scroll with no server pagination — moves the problem to the
>   client.

## See also

- [`SKILL.md`](./SKILL.md): full LLM-facing instructions
- Original skills: `grilling` and `domain-modeling`
