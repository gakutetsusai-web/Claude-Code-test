# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

- **Repository**: Claude-Code-test
- **Status**: Newly initialized — no application code, tests, or CI/CD pipelines yet
- **Remote**: gakutetsusai-web/Claude-Code-test

## Project Structure

```
Claude-Code-test/
├── CLAUDE.md          # AI assistant guidance (this file)
└── .git/              # Git internals
```

This is a blank slate. As the project grows, update this section to reflect the actual directory layout, source code locations, and module organization.

## Development Workflows

### Git Workflow

- **Default branch**: Not yet established (first commit pending)
- **Feature branches**: Use `claude/` prefix for AI-assisted development branches
- **Commit messages**: Use clear, descriptive messages explaining *why*, not just *what*
- **Push command**: `git push -u origin <branch-name>`

### Build & Run

No build system is configured yet. Update this section when tooling is added (e.g., `npm`, `cargo`, `make`, `poetry`).

### Testing

No test framework is configured yet. Update this section when tests are introduced.

### Linting & Formatting

No linters or formatters are configured yet. Update this section when code quality tools are added.

## Conventions for AI Assistants

1. **Read before editing** — Always read a file before modifying it.
2. **Minimal changes** — Only change what is requested. Avoid drive-by refactors.
3. **No guessing** — If project conventions are unclear, check existing code patterns first.
4. **Security** — Never commit secrets, credentials, or `.env` files.
5. **Update this file** — When adding significant infrastructure (build tools, test frameworks, CI), update CLAUDE.md to reflect the new state.

## Keeping CLAUDE.md Current

This file should be updated whenever:

- A build system or package manager is introduced
- Test frameworks or test commands change
- CI/CD pipelines are added or modified
- Linting/formatting tooling is configured
- The project structure changes significantly
- New conventions or coding standards are adopted
