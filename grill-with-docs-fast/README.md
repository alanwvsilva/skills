# grill-with-docs-fast

A relentless interview to sharpen a plan or design — with docs (ADRs and
glossary) written as you go, and every grilling question posed as a multiple
choice question with a recommended answer.

## What it does

This is a modified version of the "Grill with Docs" skill that changes how the
grilling questions are presented. The interrogation itself is unchanged: the
plan gets stress-tested hard, decisions get recorded, and ADRs and glossary
entries are produced along the way. The difference is the format — instead of
open-ended interview questions, every question is sent through the agent's
native multiple-choice question tool (in OpenCode, the `question` tool; in
Claude Code, `AskUserQuestion`). Each has real, plausible options with a
recommended answer clearly indicated, so you pick rather than compose — which
keeps the interrogation fast and makes the trade-offs visible side by side.
Questions are single-pick by default and switch to multi-select when picking
several options makes sense for that decision.

It works by combining two skills:

- **grilling** — the relentless interview that stress-tests a plan, decision,
  or idea.
- **domain-modeling** — the part that captures the fallout as ADRs and
  `GLOSSARY.md` entries while you decide.

Both skills are required; this one overrides the question format from
`grilling`. Its instructions forbid plain-text question lists and the original
`❓` / `➡️` format, specify the exact question-tool payload (headers, labelled
options, descriptions, recommended option first), and include a pre-send
self-check so every round arrives as an interactive multiple-choice form.

## How to invoke

This skill has `disable-model-invocation: true`, so the agent won't trigger it
on its own. Ask for it explicitly:

```
/grill-with-docs-fast
grill my plan for the pagination refactor, but as multiple choice questions
```

## Example question

Instead of asking "How should we handle pagination?", the skill asks:

> **Header:** Pagination strategy
>
> **Q — How should `/items` paginate with ~50M rows?** Rows shift under
> concurrent inserts and `OFFSET` scans get slow deep in the table.
>
> - ⭐ **Cursor pagination (recommended)** — stable under inserts, no `OFFSET`
>   scans, cheap to cache.
> - **Offset pagination** — simple to build, but page 10,000 gets slow and rows
>   shift between pages.
> - **Fetch all client-side** — fine at 100 rows, painful at 50M.
> - **Infinite scroll** — moves the pagination problem to the client.

## See also

- [`SKILL.md`](./SKILL.md): full LLM-facing instructions
- Original skills: `grilling` and `domain-modeling`
