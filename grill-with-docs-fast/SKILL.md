---
name: grill-with-docs-fast
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go. Modified version that asks every question as a multiple choice with a recommended answer.
disable-model-invocation: true
---

# Grill with Docs Fast

A modified version of the "Grill with Docs" skill that replaces the grilling
question format with native multiple choice question forms. The upstream skills
are required.

## Initialization

Before starting, call the Skill tool twice: once for `grilling` and once for
`domain-modeling`.

## How the upstream skills apply

- Take the interview process from `grilling`: build the design tree, ask the
  whole frontier in rounds, look up facts yourself, and wait for answers before
  the next round.
- Take glossary and ADR handling from `domain-modeling`.
- **This skill overrides the question format from `grilling`.** The original
  `❓ **Q1** - ...` / `➡️ ...` format is forbidden. Never output questions as
  plain text or markdown bullet lists in your reply. Every round MUST be sent
  through the host agent's native multiple-choice question tool.

## Asking each round (mandatory)

The point of this skill: ALWAYS grill through the native question tool. Call it
once per round — in OpenCode this is the `question` tool; in Claude Code,
`AskUserQuestion`; use the equivalent native elicitation tool if the host has
one. Pass every frontier question in that single call's `questions` array. Do
not ask the user grilling questions in your reply text.

For each question:

- `header`: short title (max 30 characters).
- `question`: the question body with enough context and the trade-off at stake.
- `options`: 2–5 choices, each with a `label` and `description`:
  - `label`: concise choice name (1–5 words).
  - `description`: the trade-off of picking it.
  - Options must be real, plausible choices — no strawmen, no filler.
  - List the recommended option(s) first, prefix their label with `⭐` and
    append `(recommended)`.
- `multiple`: use `true` when it makes sense to pick more than one option in
  this context (e.g. choosing which items to include or migrate); otherwise
  `false` for a single pick.

After the tool call, do not also print the questions in your reply text. The
tool renders the form; wait for the user's answers (picked options or custom
text), then ask the next round.

If the host genuinely has no multiple-choice question tool, fall back to this
markdown template — never use it when a question tool exists:

**Q1 — <question title>**
<question body with context and the trade-off at stake>

- ⭐ **A. <option>** (recommended) — <short trade-off>
- **B. <option>** — <short trade-off>
- **C. <option>** — <short trade-off>

**Recommended: A** — <one-line reason>

## Question rules

1. Every question must offer at least 2 options, ideally 3–4, and every option
   must be a real, plausible choice someone might pick — no strawmen, no filler.
2. Mark the recommended answer — one option, or each recommended option for a
   multi-select question — listed first, marked with `⭐` and `(recommended)`,
   with the reason in its description.
3. Questions must be answerable by picking an option (single or multiple when
   `multiple: true` makes sense for the context); the user may also write a
   custom answer. Never ask open-ended prose questions or bare yes/no
   questions.
4. Never reuse the original `grilling` format (`❓`, `➡️`, `Q1 - **title**`).
5. If a decision seems hard to express as options, list the plausible
   alternatives (including the status quo) as options — do not fall back to
   open-ended questions.

## Self-check before sending every round

Verify every item below, and fix the round before sending if anything fails:

- [ ] I am calling the native question tool — not writing questions as plain
      text in my reply.
- [ ] All frontier questions for this round are in the tool call's `questions`
      array.
- [ ] Every entry has a short `header`, 2+ real options, and a trade-off
      `description` per option.
- [ ] `multiple` is `true` only where picking several options makes sense,
      otherwise `false`.
- [ ] The recommended option(s) are listed first and marked
      `⭐ ... (recommended)`.
- [ ] No `❓`, no `➡️`, no plain-text question lists, no open-ended or bare
      yes/no questions.
- [ ] Questions that depend on open answers wait for the next round.
- [ ] After the tool call, STOP and wait for the user's answers.

## Example round (tool payload)

For this pagination decision, call the question tool with:

```json
{
  "questions": [
    {
      "header": "Pagination strategy",
      "question": "How should `/items` paginate with ~50M rows? Rows shift under concurrent inserts and OFFSET scans get slow deep in the table.",
      "options": [
        {
          "label": "⭐ Cursor pagination (recommended)",
          "description": "Stable under inserts, no OFFSET scans, cheap to cache."
        },
        {
          "label": "Offset pagination",
          "description": "Simple to build, but page 10,000 is slow and rows shift between pages."
        },
        {
          "label": "Fetch all client-side",
          "description": "Fine at 100 rows, painful at 50M."
        },
        {
          "label": "Infinite scroll",
          "description": "Moves the pagination problem to the client."
        }
      ],
      "multiple": false
    }
  ]
}
```
