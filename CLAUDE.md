# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**Name:** my-first-repo
**Owner:** dhclark2
**Status:** Initial / early-stage repository

This is a new, minimal repository. At the time of writing it contains only a `README.md`. Use this file as a living document — update it as the codebase grows.

## Repository Structure

```
my-first-repo/
├── README.md       # Project overview (currently minimal)
└── CLAUDE.md       # This file — guidance for AI assistants
```

## Development Workflow

### Branching

- Default branch: `master`
- Feature/AI branches follow the pattern: `claude/<description>-<sessionId>`
- Always develop on the branch specified in your task context; never push to `master` without explicit permission.

### Commits

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add authentication module", not "Added auth").
- Keep commits focused — one logical change per commit.
- Do not skip pre-commit hooks (`--no-verify`) unless explicitly instructed.

### Pushing

- Always push with tracking: `git push -u origin <branch-name>`
- Branches must start with `claude/` and end with the matching session ID, or the push will be rejected with HTTP 403.
- On network failure, retry up to 4 times with exponential backoff (2 s, 4 s, 8 s, 16 s).

## Key Conventions

### General

- Prefer editing existing files over creating new ones.
- Avoid over-engineering: implement only what is required for the current task.
- Do not add docstrings, comments, or type annotations to code you did not change.
- Do not introduce backwards-compatibility shims or feature flags unless the task requires them.

### Security

- Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities.
- Validate only at system boundaries (user input, external APIs); trust internal code and framework guarantees.
- Never commit secrets, credentials, or `.env` files.

### File Hygiene

- Do not create documentation files (`.md`, `README`) unless explicitly requested.
- Remove unused code rather than commenting it out or adding `_unused` suffixes.

## Adding to This Repository

As the project grows, update the sections below accordingly.

### Build & Test Commands

> _No build or test system has been configured yet. Add commands here once set up._

```bash
# Example placeholders — replace with real commands when applicable:
# npm install        # Install dependencies
# npm test           # Run tests
# npm run build      # Build project
```

### Tech Stack

> _Not yet determined. Document the primary language, frameworks, and tools here once chosen._

### Environment Variables

> _None required at this time. Document any required variables here (names only, never values) as they are introduced._

## Working with Claude Code

- This repository is configured for use with Claude Code (the Anthropic CLI).
- The `CLAUDE.md` file (this file) is automatically loaded by Claude Code at session start.
- Keep this file up to date as the codebase evolves so AI assistants always have accurate context.
- Do not store sensitive information in this file — it is committed to version control.
