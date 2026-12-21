# AGENTS.md

Guidance for agents working in this repository.

## What this repo is

A collection of agent skills for real engineering work. Markdown only — no
build system, no tests, no runtime code. Every change is a docs change.

## Structure

```
<skill-name>/
  SKILL.md      # LLM-facing instructions (required)
  README.md     # human-facing docs (required)
CHANGELOG.md    # Keep a Changelog, one entry per release
README.md       # repo overview + table of skills
```

## Adding or changing a skill

1. Create a folder named exactly after the skill (kebab-case).
2. `SKILL.md` must start with YAML frontmatter:

   ```yaml
   ---
   name: skill-name
   description: One line saying what it does and when to use it.
   ---
   ```

   Set `disable-model-invocation: true` if the skill should only run when
   explicitly invoked (never automatic).
3. Write a matching `README.md` for the skill (what it does, how to invoke,
   link to `SKILL.md`).
4. Add a row to the Reference table in the root `README.md` — including how
   the skill is invoked (Model/user) and any required upstream skills.
5. Update `CHANGELOG.md` under an `### Added` (or `### Changed`) heading.

## Writing style

- User-focused prose: say what the skill does for the user, not how the
  prompt was written.
- Nothing invented: instructions must describe behavior that is actually
  implemented in `SKILL.md`.
- Composability: if a skill builds on upstream skills, name them explicitly
  and state what this skill overrides.
- Keep it small: a skill that can't justify its own folder doesn't deserve
  one.

## Verification

There is no CI. Before finishing:

- Frontmatter is valid YAML and `name` matches the folder name.
- Root README table and CHANGELOG are updated.
- Markdown links resolve (relative links within the repo).
