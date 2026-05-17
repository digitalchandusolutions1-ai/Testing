# CLAUDE.md

This file documents conventions, workflows, and guidance for AI assistants (Claude Code and similar tools) working in this repository.

---

## Repository Overview

- **Owner:** digitalchandusolutions1-ai
- **Repository:** Testing
- **Status:** Freshly initialized — no source code yet.

This repository is intended as a workspace. Update this file as the codebase grows.

---

## Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Stable, production-ready state |
| `claude/<feature>-<id>` | AI-driven feature branches (auto-named by Claude Code on the web) |

- All development happens on feature branches; never commit directly to `main` without an explicit PR review.
- Branch names follow the pattern `claude/<short-description>-<random-id>` when created by Claude Code sessions on the web.
- After finishing work, push to the designated branch and open a PR — **do not merge without user approval**.

---

## Git Conventions

### Commits

- Write commit messages in the **imperative mood** ("Add feature", not "Added feature").
- First line: 50 chars max summary.
- Body (optional): explain *why*, not *what*.
- Include the Claude Code session URL at the bottom of each commit message body when committing via Claude Code (the harness appends this automatically).

### Pushing

```bash
git push -u origin <branch-name>
```

Retry up to 4 times with exponential backoff (2 s, 4 s, 8 s, 16 s) on network failure.

---

## Development Workflow

1. **Clarify the task** — read any open GitHub issues or PR descriptions before writing code.
2. **Create/switch to the feature branch** — never develop on `main`.
3. **Write code** — follow the code conventions below.
4. **Test** — run the test suite before committing (commands listed under [Testing](#testing)).
5. **Commit** — one logical change per commit.
6. **Push** — push to the remote feature branch.
7. **Open a PR** — only when the user explicitly asks.

---

## Code Conventions

Since this repository is currently empty, the following defaults apply until overridden by project-specific tooling:

### General

- Prefer editing existing files over creating new ones.
- Do not add features, refactors, or abstractions beyond what the task requires.
- No speculative error handling — only validate at system boundaries (user input, external APIs).
- **No comments by default.** Add a comment only when the *why* is non-obvious (hidden constraint, workaround, subtle invariant). Never explain what the code does.
- No emojis in code, commit messages, or documentation unless the user explicitly requests them.

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities.
- Never commit secrets, credentials, API keys, or `.env` files.
- Validate and sanitize all input at system boundaries.

---

## Testing

No test framework has been configured yet. Once one is added, document the commands here:

```bash
# Example placeholders — replace with real commands
npm test          # Node/JS projects
pytest            # Python projects
go test ./...     # Go projects
```

Run tests before every commit.

---

## AI Assistant Guidelines

### What Claude Code should do

- Read `CLAUDE.md` at the start of every session to pick up current conventions.
- Use the **GitHub MCP tools** (`mcp__github__*`) for all GitHub interactions — no `gh` CLI in cloud sessions.
- Develop on the designated feature branch (specified at session start).
- Commit and push work; leave PR creation to an explicit user request.
- Prefer small, focused commits over large "big bang" commits.
- When unsure about a destructive or irreversible action, ask the user before proceeding.

### What Claude Code should NOT do

- Push to `main` or any branch not designated for the current session.
- Create pull requests unless the user explicitly asks.
- Delete files, branches, or database records without confirmation.
- Skip git hooks (`--no-verify`) unless the user explicitly requests it.
- Add model identifiers (e.g., `claude-sonnet-4-6`) to commit messages, PR bodies, or source code.
- Post GitHub comments unnecessarily — only reply when a response is genuinely required.

---

## Environment

- **Platform:** Linux (cloud-hosted ephemeral container via Claude Code on the web)
- **Shell:** bash/zsh
- **Git signing:** SSH key at `/home/claude/.ssh/commit_signing_key.pub`
- Containers are reclaimed after inactivity — commit and push work before the session ends.

---

## Updating This File

Keep this file current as the project evolves:

- Add new dependencies, scripts, and test commands as they are introduced.
- Document environment variables and their purpose (but never their values).
- Record architectural decisions that would surprise a new contributor.
- Remove stale information promptly.
