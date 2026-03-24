# CLAUDE.md

This file provides guidance for AI assistants working with the `marlstergo/daily` repository.

## Project Overview

**Repository:** `Marlstergo/daily`
**Visibility:** Public
**Default branch:** `main`
**Status:** Greenfield project — this repository is in its initial setup phase.

## Repository Structure

This is a newly initialized repository. As the project grows, update this section to reflect the directory layout:

```
daily/
├── CLAUDE.md          # AI assistant guidance (this file)
└── ...                # Project files to be added
```

## Development Setup

> Update this section once the tech stack is chosen.

### Prerequisites

- Git

### Getting Started

```bash
git clone https://github.com/Marlstergo/daily.git
cd daily
```

## Git Workflow

### Branching

- **`main`** — stable, production-ready code
- Feature branches: `feature/<description>` or `claude/<description>`
- Bug fix branches: `fix/<description>`

### Commit Messages

- Use clear, descriptive commit messages
- Lead with a verb in imperative mood (e.g., "Add", "Fix", "Update", "Remove")
- Keep the subject line under 72 characters
- Add a body for non-trivial changes explaining **why**, not just **what**

### Pull Requests

- Keep PRs focused on a single concern
- Include a summary of changes and a test plan
- Ensure CI passes before merging (once CI is configured)

## Code Conventions

> Update this section as the project establishes its tech stack and style guidelines.

- Prefer clarity over cleverness
- Keep functions small and focused
- Write self-documenting code; add comments only when intent is non-obvious
- Never commit secrets, credentials, or `.env` files

## Testing

> Update this section once a testing framework is adopted.

- Write tests for new functionality
- Run the full test suite before pushing

## CI/CD

> Update this section once CI/CD pipelines are configured.

## Key Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidance and project documentation |

## AI Assistant Guidelines

When working in this repository:

1. **Read before writing** — always read existing files before modifying them
2. **Minimal changes** — only change what is necessary to accomplish the task
3. **No over-engineering** — keep solutions simple and direct
4. **Security first** — never introduce credentials, secrets, or known vulnerabilities
5. **Update this file** — when adding significant new structure, dependencies, or conventions, update CLAUDE.md to reflect the current state
6. **Commit discipline** — make atomic commits with clear messages; don't bundle unrelated changes
