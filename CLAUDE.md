# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

---

## Repository Status

This repository is in its **initial state** — no source files, build system, or documentation have been committed yet. This CLAUDE.md establishes foundational conventions for future development.

---

## Repository Overview

- **Remote**: `liuliu19900303-hub/liuliu`
- **Primary branch**: `main` (or `master` — to be confirmed on first push)
- **Hosting**: Self-hosted Git proxy (`local_proxy` at `127.0.0.1:16541`)

---

## Git Conventions

### Branch Naming

Claude Code-managed branches follow the pattern:

```
claude/<task-slug>-<session-id>
```

Example: `claude/claude-md-mm7gqsthzfowewv3-dSEwf`

Human-authored feature branches should follow:

```
<type>/<short-description>
```

Where `<type>` is one of: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`.

### Commit Messages

Use the conventional commits format:

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

Common types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`.

### Push Protocol

Always push with tracking:

```bash
git push -u origin <branch-name>
```

Retry on network failure with exponential backoff (2s, 4s, 8s, 16s — up to 4 retries).

---

## Development Workflow

Since the project is not yet bootstrapped, follow these steps when setting up:

1. **Initialize the project** — add a `README.md` describing the project's purpose.
2. **Choose a language/framework** and commit the initial scaffold.
3. **Add a build system** (e.g., `Makefile`, `package.json`, `pyproject.toml`) and document build commands below.
4. **Configure linting/formatting** and add the config files to the repo root.
5. **Set up CI** — add a workflow file (`.github/workflows/` or equivalent).
6. **Update this file** with the filled-in sections below.

---

## Project Structure

> **To be filled in** once the project is bootstrapped.

```
/
├── CLAUDE.md          # This file
├── README.md          # Human-facing project overview (add when bootstrapped)
├── src/               # Source code (placeholder)
└── tests/             # Test suite (placeholder)
```

---

## Build & Run

> **To be filled in** once the project is bootstrapped.

```bash
# Install dependencies
<command>

# Build
<command>

# Run
<command>
```

---

## Testing

> **To be filled in** once a test framework is chosen.

```bash
# Run all tests
<command>

# Run a single test
<command>
```

### Testing Conventions

- All new features must include tests.
- Tests must pass before merging into the main branch.
- Aim for meaningful coverage over high raw coverage numbers.

---

## Linting & Formatting

> **To be filled in** once tools are configured.

```bash
# Lint
<command>

# Format
<command>
```

---

## Key Conventions for AI Assistants

### General Rules

1. **Read before editing** — always read a file before modifying it.
2. **Minimal changes** — only change what is necessary to complete the task. Do not refactor surrounding code, add comments, or adjust style in untouched areas.
3. **No speculative features** — do not add functionality that was not requested.
4. **No backwards-compat shims** — if something is deleted, delete it completely; do not add aliases or deprecated wrappers.
5. **Security first** — never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities.

### File Operations

- Prefer **Edit** over full rewrites when changing existing files.
- Do not create files unless strictly required by the task.
- Do not create `*.md` documentation files unless explicitly requested.

### Git Operations

- Always work on the branch specified in the task.
- Commit with clear, descriptive messages following the conventional commits format.
- Push with `git push -u origin <branch>`.
- Never force-push to `main`/`master`.
- Never skip hooks (`--no-verify`) unless the user explicitly requests it.

### Asking for Clarification

When a task is ambiguous, prefer asking a focused question over making assumptions that may require reverting work.

---

## CI/CD

> **To be filled in** once a CI system is configured.

---

## Secrets & Environment Variables

- Never commit secrets, API keys, or credentials.
- Use environment variables or a secrets manager.
- Add secret files (`.env`, `credentials.json`, etc.) to `.gitignore`.

---

*Last updated: 2026-03-01 — initial CLAUDE.md creation for empty repository.*
