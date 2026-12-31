---
name: git-workflow
description: Git conventions for this repository - single main branch during the specification phase, small atomic commits, Conventional Commits messages. Use when committing or writing a commit message.
---

# Git workflow

## Branching

- Specification phase: a single branch, `master`. Revisit when code starts.
- Commit or push only when the user asks.

## Commits

- **Atomic:** one logical change per commit; the repository makes sense after each commit.
- **Conventional Commits:** `<type>(<optional scope>): <imperative summary>`
  - types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `build`, `ci`
  - summary ≤ 72 characters, no trailing period
  - body explains **why**, wrapped at 72 characters
- Sign off every commit (`git commit -s`) — the project uses the DCO.
- Never commit secrets, generated files or local settings (see `.gitignore`).

Example:

```
docs(market): merge Claude and Gemini market studies

Gemini added DeepSeek data-residency risk and several 2026 projects;
the merged document marks confidence per claim.
```
