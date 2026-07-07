# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **practice / learning repository** for Claude Code. The README
describes it as "ClaudeCodeの練習" (Japanese: "Claude Code practice").

As of this writing the repository contains no application code — only:

```
.
├── README.md    # Repo title and one-line description (Japanese)
└── CLAUDE.md    # This file
```

There is **no build system, no test suite, no dependency manifest, no CI, and
no source directories yet.** Do not assume any language, framework, or tooling
exists until you see it in the tree. If a task implies otherwise, verify with
`git ls-files` first.

## Working conventions

Because the project is a blank slate, favor establishing good defaults over
matching non-existent patterns:

- **Verify before assuming.** Run `git ls-files` or `ls` to confirm what
  actually exists rather than relying on this document, which will lag behind
  real changes.
- **Keep changes small and committed.** Make focused commits with clear,
  descriptive messages. The container is ephemeral — anything not committed and
  pushed is lost.
- **Introduce tooling deliberately.** When you add the first real code, also
  add the matching essentials in the same or an adjacent commit: a dependency
  manifest (e.g. `package.json`, `pyproject.toml`, `Cargo.toml`), a way to run
  tests, and a short "how to build / test / run" section — then update this
  file to point at them.
- **Language.** The README is Japanese; repository content may mix Japanese and
  English. Match the language of the surrounding context when editing existing
  files.

## Git workflow

- Development branch for the current line of work: `claude/claude-md-docs-oriqax`.
  Create it from the latest `main` if it does not exist locally.
- Default branch: `main`.
- Push with `git push -u origin <branch-name>`.
- Do **not** open a pull request unless explicitly asked.
- Do **not** push directly to `main` without explicit permission.

## Keeping this file current

This CLAUDE.md describes an essentially empty repository. **When the codebase
grows, update this file** so it stays accurate — replace the "What this
repository is" section with the real structure, and document the actual build,
test, and run commands as soon as they exist. An out-of-date CLAUDE.md is worse
than none.
