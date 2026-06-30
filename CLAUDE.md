# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Project Overview

**Owi** is a project hosted at `alexandriastolte-ai/Owi`. This repository was created on 2026-06-17 and is currently in its initial state.

> Update this section as the project's purpose, tech stack, and architecture become defined.

## Repository State

As of the last update (2026-06-30), this repository contains only:

- `README.md` — project title placeholder
- `CLAUDE.md` — this file

There are no source files, package configuration, or build tooling yet.

## Development Branch

Active development happens on feature branches. The current designated branch is:

```
claude/claude-md-docs-p6ue3r
```

Always develop on the designated branch. Never push directly to `main` without explicit approval.

## Git Workflow

- Branch from `main` for all new work
- Write clear, descriptive commit messages focused on the "why" not the "what"
- Always `git push -u origin <branch-name>` when pushing a new branch
- Do not force-push to `main`
- Do not skip commit hooks (`--no-verify`)

## Conventions

Until the project has a defined stack, follow these defaults:

- **Comments**: Only add inline comments when the reason behind a decision is non-obvious
- **No speculative code**: Don't add features, abstractions, or error handling beyond what the current task requires
- **Security**: Never introduce command injection, XSS, SQL injection, or other OWASP top-10 vulnerabilities
- **No unused code**: Remove dead code rather than commenting it out

## Testing

> Document the test commands here once a test framework is set up.

```
# placeholder — update when tests exist
```

## Build & Run

> Document how to build and run the project here once tooling is configured.

```
# placeholder — update when build tooling exists
```

## Environment Setup

> Document required environment variables, secrets, and local setup steps here.

## Notes for AI Assistants

- This repository is cloned fresh in ephemeral remote environments — always commit and push work before ending a session
- Check `git status` before committing to avoid staging unintended files (`.env`, credentials, etc.)
- When uncertain about the scope of a change, ask rather than guess
- Keep CLAUDE.md up to date as the project evolves — update it whenever significant new conventions, tooling, or architecture decisions are made
