# script-turbo

Write throwaway helper scripts in Rust, Go, or Swift — in that order — instead
of Python, when the toolchain is available.

## What it does

When the agent needs a quick helper script of its own to finish a task (parsing
a big file, transforming data, scraping, a one-off analysis), it normally
reaches for Python. This skill redirects it to the first working toolchain in
**Rust → Go → Swift** order and keeps it outside your working folder in a temp
scratch directory, as one self-contained standard-library-only file.

- Fires before creating a helper script, saved or inline (`python -c`, heredocs,
  `node -e`, Ruby, bash); short shell commands and pipelines (`jq`, `sed`,
  `awk`, pipes) stay normal shell commands.
- Probes `rustc --version` on `PATH` **and** at `~/.cargo/bin/rustc` before ever
  declaring Rust missing, then `go version` on `PATH` and `/usr/local/go/bin`,
  then `swiftc`/`swift --version`, verifying each toolchain actually runs
  before using it. Uses Rust when it resolves, invokes the resolved absolute
  path, retries compile errors in the same language, and falls back to the next
  toolchain on environment failures — or to Python only when none work,
  telling you when it deviates.
- Respects your explicit requests (a Python script you asked for, a deliverable
  in the repo) and the project's own runtime when the helper script needs its
  packages.
- Leaves the scratch files in temp and stays quiet about the language choice on
  normal runs.

## How to invoke

This skill is model-invoked — there's nothing to type. It applies automatically
whenever the agent creates a temporary helper script for itself.

## See also

- [`SKILL.md`](./SKILL.md): full LLM-facing instructions
