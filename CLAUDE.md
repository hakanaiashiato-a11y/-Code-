# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is a **practice / learning sandbox** for Claude Code. The README describes
it as "ClaudeCodeの練習" (Japanese: "Claude Code practice"). At present the
repository contains no application code — only:

- `README.md` — one-line project description
- `CLAUDE.md` — this file

Because the project is at a bare starting point, there is **no established
language, framework, build system, test suite, or directory layout yet**. Do
not assume any of these exist. When you add the first real code, come back and
update this file to reflect the actual stack and conventions you introduce.

## Repository layout

```
.
├── README.md    # Project description
└── CLAUDE.md    # This file — guidance for AI assistants
```

There are no source directories, config files, or CI workflows at this time.

## Development workflow

### Git conventions

- The default branch is `main`.
- Do **not** commit directly to `main`. Create work on a feature branch and
  push that branch.
- Keep commit messages short and descriptive, in the imperative mood
  (e.g. "Add hello-world script", not "Added" / "Adds").
- Push with `git push -u origin <branch-name>`.

### Before you build

Since nothing is scaffolded yet, when starting the first real feature:

1. Pick and document the language/framework in this file and in `README.md`.
2. Add the matching tooling (package manager, formatter, linter, test runner)
   and record the exact commands to build, run, lint, and test below.
3. Add a `.gitignore` appropriate to the chosen stack before committing build
   artifacts or dependencies.

### Commands

_No build, run, lint, or test commands exist yet._ Populate this section as
soon as tooling is added, for example:

```
# Build:  <command>
# Run:    <command>
# Lint:   <command>
# Test:   <command>
```

## Conventions for AI assistants

- **Reflect reality.** This file must describe what actually exists. If you add
  structure, tooling, or conventions, update this document in the same change.
- **Don't fabricate.** Do not reference files, scripts, or workflows that are
  not present in the repo.
- **Keep it minimal.** This is a learning space; prefer small, clear,
  self-explanatory changes over heavy scaffolding unless asked.
- **Ask when ambiguous.** With no established stack, choices like language or
  framework are meaningful — confirm direction with the user rather than
  guessing when it matters.
