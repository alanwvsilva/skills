# Changelog

## [v0.3.0] - 2026-12-23

### Added
- New `script-turbo` skill that writes throwaway helper scripts in Rust, Go, or Swift instead of Python/Node, keeping scratch files in a temp directory outside the working folder.

### Changed
- Renamed `grill-with-docs-mcqs` to `grill-with-docs-fast` and strengthened its instructions: questions are always sent through the host's native multiple-choice question tool (e.g. OpenCode `question`), with multi-select when it fits the context, instead of plain-text markdown — plus precedence over the `grilling` format and a pre-send checklist so rounds no longer fall back to the original open-ended format.

## [v0.2.0] - 2026-12-21

### Added
- New `grill-with-docs-mcqs` skill for grilling plans and decisions with documentation-based multiple-choice questions. (#3457090)
- Workspace configuration for VS Code settings. (#189ba26)

## [v0.1.0] - 2026-12-21

### Added
- New `changelog-from-commits` skill that transforms raw git history into structured, user-focused release notes. (#189ba26)