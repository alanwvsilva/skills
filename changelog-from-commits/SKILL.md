---
name: changelog-from-commits
description: Generates clean, user-focused release notes and CHANGELOG.md entries from git commits or PR diffs. Use when preparing a release, tagging a version, summarizing commits between refs, or updating CHANGELOG.md without dumping raw git logs.
---

# Changelog from Commits

Transform raw git history into structured, human-readable release notes focused on **user and integrator impact** rather than internal commit noise.

## Inputs to Gather

Before writing, obtain (or ask for if missing):

1. Tags: run `git tag --list`. If the repository has **no tags**, ask the user if they want to add them (see "No Tags Fallback" below) before picking a range.
2. Commit range (e.g., `v1.2.0..HEAD`, tag-to-tag, or date window).
3. Target version and release date (use `YYYY-MM-DD`).
4. Audience: **End users / integrators** (default) or **Internal contributors**.
4. Existing `CHANGELOG.md` conventions (if the file exists, match its heading level, language, and link format).

## No Tags Fallback

If `git tag --list` returns nothing:

1. Ask the user in full sentences: **"This repository has no tags. Do you want me to create them?"** Offer the plan: tag the last release point (or the very first commit if the project has never shipped) as a baseline tag, and tag `HEAD` as the new version being released now.
2. If the user **agrees**:
   - Confirm the exact tag name(s) and target commit(s) before creating anything (e.g., baseline `v0.1.0` at the first commit, new release `v1.0.0` at `HEAD`).
   - Create annotated tags: `git tag -a <version> -m "<short summary>"`.
   - Use the newly created baseline tag as the range start (`v0.1.0..v1.0.0`).
3. If the user **declines**:
   - Fall back to a date window, an explicit range the user provides, or the entire history for a first release.
   - Still write the changelog entry, so the next release can start tagging.

Never create a tag without asking first. Tagging a published branch is a hard-to-undo action, and the tag name becomes permanent in changelog entries.

## Classification Rules

Group meaningful changes into these sections (omit empty sections):

1. **Breaking Changes** — Incompatible API, CLI, config, schema, or behavior changes. Always include a short **Migration** line explaining what callers must change.
2. **Added** — New user-facing features, flags, endpoints, or capabilities.
3. **Changed** — Behavioral updates, defaults changed, or UX/API improvements to existing features.
4. **Deprecated** — Features slated for removal, with the recommended replacement.
5. **Removed** — Previously deprecated features now deleted.
6. **Fixed** — Bug fixes described by the **symptom resolved**, not the internal function patched.
7. **Security** — Vulnerabilities patched (include CVE/GHSA if present in commits).

### What to Exclude (Noise Filter)

Do **not** list the following unless they have user-visible impact:
- Pure formatting, lint, typo fixes in internal comments, or whitespace changes
- Test-only commits (`test:`) and CI/workflow tweaks (`ci:`)
- Dependency bumps that do not fix a vulnerability or change runtime behavior
- Internal refactors (`refactor:`) with zero external effect
- Merge commits, WIP commits, and revert pairs that cancel each other out

If a `chore:` or `refactor:` actually changes performance, behavior, or supported runtime versions (e.g., dropping Node 18), **promote it** to `Changed` or `Breaking Changes`.

## Writing Style

- Write in the **past tense** or **imperative concise form**, matching the repo's existing changelog.
- Lead with **what changed for the user**, not file paths or variable names.
- Keep each bullet to **1–2 lines**.
- Preserve issue/PR references (`#123`) and commit short hashes only if the repository already uses them.
- Never invent features, benchmarks, CVEs, or migration steps not supported by the commits or diff.

## Output Template

```markdown
## [<version>] - <YYYY-MM-DD>

### Breaking Changes
- **<Area>:** <What broke>. **Migration:** <Exact action required>.

### Added
- <New capability from perspective the user's> (#PR)

### Changed
- <Updated behavior default or> (#PR)

### Fixed
- <Resolved affected and flow symptom> (#PR)

### Security
- <Patched / advisory available if issue> (#PR)