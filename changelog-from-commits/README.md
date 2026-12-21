# changelog-from-commits

Turn git commits into release notes users actually read. No raw log dumps.

## What it does

Collects a commit range and rewrites it as structured, user-focused release
notes: what changed for the user, not which file got patched. Changes get
sorted into Keep a Changelog-style sections (Breaking Changes, Added,
Changed, Deprecated, Removed, Fixed, Security), empty sections are dropped,
and noise (lint, `test:`, `ci:`, WIP, cancelled reverts) is filtered out
unless it has real user impact. Each bullet stays 1–2 lines, keeps the PR
reference if the repo already uses them, and never invents features or
migration steps the commits don't support.

No tags in the repo? The skill asks before acting: it offers to create the
baseline and release tags (annotated, name confirmed first), or falls back to
a date window or a range you give it.

## How to invoke

Ask for it directly:

```
prepare release notes for v1.2.0..HEAD
update CHANGELOG.md for this release
summarize what changed since last week's deploy
```

There is no slash command. The skill's `description` triggers it whenever the
request matches "release", "changelog", "tag a version", or "what changed
between X and Y".

## Example output

Raw commits:

> a3f9c12 fix(cli): crash when `--dry-run` used with no config file
> b1e2d44 feat(api): add cursor pagination to /items
> 7c8d9e0 refactor: rename internal helper, no behavior change
> 4d5e6f1 chore(ci): bump workflow runner

The skill writes:

```markdown
## [1.3.0] - 2026-12-21

### Added
- API: cursor pagination on the `/items` endpoint (#45)

### Fixed
- CLI: `--dry-run` no longer crashes when no config file exists (#47)
```

The refactor and the CI bump are dropped: no user-visible change.

## See also

- [`SKILL.md`](./SKILL.md): full LLM-facing instructions