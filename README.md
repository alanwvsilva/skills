# Skills

Agent skills I use for real engineering work. Small, composable, and easy to
adapt — hack on them, make them your own.

## Get the skills

```sh
npx skills@latest add alanwvsilva/skills
```
or ↓ to choose agent

```sh
npx skills@latest add alanwvsilva/skills -a <agent>  # claude, codex, copilot, opencode, cursor, devin, windsurf, amp, pi, etc...;
```

## Reference

| Skill | Invoked by | What it does |
|---|---|---|
| [`changelog-from-commits`](./changelog-from-commits/) | Model (automatic) | Turns a commit range into user-focused release notes — Keep a Changelog sections, noise filtered, nothing invented. |
| [`grill-with-docs-mcqs`](./grill-with-docs-mcqs/) | User (explicit) | Grills your plan or design, but every question is a multiple choice with a recommended answer — and ADRs + `GLOSSARY.md` get written as you decide. |

### Requirements

- `grill-with-docs-mcqs` composes two upstream skills, **grilling** and
  **domain-modeling** (from
  [mattpocock/skills](https://github.com/mattpocock/skills)). Both must be
  installed; this skill only overrides the question format.

## License

[MIT](./LICENSE)
