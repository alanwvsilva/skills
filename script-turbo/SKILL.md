---
name: script-turbo
description: Writes throwaway helper scripts and inline one-off code in Rust, Go, or Swift (in that order, whichever toolchain actually works) instead of Python, Node.js, Ruby, or Bash. Use this skill BEFORE creating or running any temporary script, heredoc, or python -c / python3 - << / node -e / ruby -e command to parse data, transform files, scrape, inspect or verify output, benchmark, or automate a one-off task outside the user's repo — even when Python or Node is already available, the user did not mention a language, or it is just a quick one-liner. Skip only when the user explicitly requests a specific language or the script is a deliverable in the repo.
---

# Script Turbo

**Trigger check:** if your next command contains `python3 -c`, `python3 - <<`, `python -c`, `node -e`, `ruby -e`, or writes a temp `.py`/`.js`/`.rb`/`.sh` helper, stop and use this skill. Use it even when the script is only a few lines.

Compiled helpers start fast and skip Python's startup and dependency overhead, which is exactly what you want for a one-off script.

## What counts as a helper script

A **helper script** is a throwaway script you decide to write on your own initiative to get the current task done — parsing a large data file, transforming records, calling an API, generating sheets or reports, scraping, inspecting or verifying output, benchmarking, automating a multi-step analysis. It is scratch work, not part of the user's repo or a deliverable.

- Covers saved helper files and inline multi-line helper code (Python heredocs, `python -c`, `node -e`, Ruby, bash script files).
- Keep helper scripts outside the user's working folder in a temp scratch directory (e.g. `mktemp -d`).
- Short ad-hoc shell commands and pipelines (`jq`, `sed`, `awk`, `grep`, `cut`, `sort`, pipes) are not helper scripts; keep those as normal shell commands.
- Follow the user when they explicitly ask for a script in a specific language or for a deliverable file in the repo. Do not convert existing code or helpers you didn't create.
- When the helper must run inside the project's runtime or use its packages — importing project modules, using its virtualenv or `node_modules`, driving a browser harness — use that runtime's language instead. Otherwise prefer the order below.

## Choose a language

Probe in this order and use the first toolchain whose `--version` (or Go's `version`) exits 0:

1. **Rust** — `rustc --version`; check `PATH` first, then `"$HOME/.cargo/bin/rustc"` (rustup installs there without always adding it to `PATH`).
2. **Go** — `go version`; check `PATH` first, then `/usr/local/go/bin/go`.
3. **Swift** — `swiftc --version` or `swift --version`. A binary can exist and still fail — macOS ships `/usr/bin/swift` even without Xcode Command Line Tools — so always verify.
4. **Python** — only when none of the above works; use `python3` (or `python`).

**Rust is commonly installed by rustup at `$HOME/.cargo/bin/rustc` and is often missing from the non-interactive `PATH`.** Never conclude Rust is unavailable from `command -v rustc` alone. Resolve the first working toolchain with this probe:

```sh
RUSTC=""
if command -v rustc >/dev/null 2>&1 && rustc --version >/dev/null 2>&1; then
  RUSTC="$(command -v rustc)"
elif [ -x "$HOME/.cargo/bin/rustc" ] && "$HOME/.cargo/bin/rustc" --version >/dev/null 2>&1; then
  RUSTC="$HOME/.cargo/bin/rustc"
fi

GO=""
if command -v go >/dev/null 2>&1 && go version >/dev/null 2>&1; then
  GO="$(command -v go)"
elif [ -x /usr/local/go/bin/go ] && /usr/local/go/bin/go version >/dev/null 2>&1; then
  GO="/usr/local/go/bin/go"
fi

SWIFT=""
if command -v swiftc >/dev/null 2>&1 && swiftc --version >/dev/null 2>&1; then
  SWIFT="$(command -v swiftc)"
elif command -v swift >/dev/null 2>&1 && swift --version >/dev/null 2>&1; then
  SWIFT="$(command -v swift)"
fi

if [ -n "$RUSTC" ]; then
  echo "rust:$RUSTC"
elif [ -n "$GO" ]; then
  echo "go:$GO"
elif [ -n "$SWIFT" ]; then
  echo "swift:$SWIFT"
else
  echo "python:$(command -v python3 || command -v python)"
fi
```

- When Rust resolves, use Rust — do not silently prefer Go or Swift because it feels simpler.
- Separate shell calls do not keep shell variables. Invoke the resolved absolute path in each command (for example `"$HOME/.cargo/bin/rustc" -O helper.rs -o helper`), or prepend `export PATH="$HOME/.cargo/bin:$PATH"` in each shell call that needs it.
- If a toolchain is present but fails probing or compiling for environment reasons, fall back to the next language. If it is just a compile error in your helper, fix it and retry before switching languages.
- Fall back to Python only when all three fail, and tell the user when you fall back to Python or otherwise deviate from the order. Stay quiet about the language choice on normal runs.

## Keep helper scripts lean

- One self-contained source file per helper script, standard library only — no package manager, network downloads, or project scaffolding (no Cargo project, Go module, or Swift package).
- Put the source (and any compiled binary) in a temp scratch directory (e.g. `mktemp -d "${TMPDIR:-/tmp}/script-turbo.XXXXXX"`), never in the working folder. Reuse the same scratch directory when running it repeatedly during a task.
- Run directly:
  - Rust: `"$HOME/.cargo/bin/rustc" -O helper.rs -o helper && ./helper` (or use the resolved `rustc` path)
  - Go: `go run helper.go`
  - Swift: `swift helper.swift` (or `swiftc -O helper.swift -o helper && ./helper`)
- Leave scratch files in the temp directory when finished — the OS cleans them up and the user can inspect or rerun them.
