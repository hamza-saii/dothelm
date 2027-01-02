# AGENTS.md — dothelm

Shared instructions for every AI agent working in this repository (Claude Code, Gemini CLI, Codex, OpenCode, or any tool that reads `AGENTS.md`). Tool-specific files (`CLAUDE.md`, `GEMINI.md`) import this file and only add what is specific to their tool.

## Project

An open-source, extensible, human-in-the-loop platform that advances a portfolio of projects by automating development with AI agents.

- **Kernel:** a task model, a state machine, category routing, human gates, a cost ledger.
- **Adapters (replaceable):** spec tool (OpenSpec first), board (own board, then GitHub Issues, then Plane), executor (git worktree first), execution agents (OpenCode, Claude Code, Codex), model providers (BYOK).
- **Workflow:** human validates the spec → AI breaks it into tasks → human moves tasks to *todo* → AI routes each task to an agent by category → agent executes → human (or AI) validates.
- **Name:** **dothelm** — see [README.md](README.md) and [docs/decisions/0001-project-name.md](docs/decisions/0001-project-name.md).

## Current phase: specification

There is **no code yet**. Work consists of research, specification and decisions.

- Do not scaffold code, pick frameworks or create build files unless the user asks.
- Do not decide on the user's behalf: list options with a recommendation, then let the user decide. Record decisions in the relevant document.
- Reference material: [market-study-2026-12-31.md](market-study-2026-12-31.md) (merged market study).

## Repository layout

| Path | Content |
|---|---|
| `README.md` | Project description, motivation, name |
| `AGENTS.md` | This file — shared agent instructions |
| `CLAUDE.md`, `GEMINI.md` | Tool-specific entry points (import this file) |
| `.agents/skills/` | Canonical skills (Agent Skills / `SKILL.md` format) |
| `.claude/skills`, `.gemini/skills` | Symlinks to `.agents/skills/` |
| `market-study-2026-12-31.md` | Merged market study |
| `naming.md` | Name research |
| `docs/brainstorming/` | Pre-spec brainstorming briefs awaiting human validation |
| `docs/decisions/` | Decision records (ADR) |
| `docs/development-environment.md` | How to start the Dev Container and use the AI tools |
| `docs/ui/` | Interface descriptions and a throwaway HTML mockup |
| `.devcontainer/` | Development environment (Dev Container); add tools here, pinned, one at a time |
| `reports/` | Source research reports (do not edit; add new files instead) |

## Rules

1. **Language:** all repository content is written in **English**. Conversation with the user may be in French.
2. **Principles:** apply the skills in `.agents/skills/` — especially `engineering-principles` (YAGNI, KISS, DRY, SOLID). When in doubt, choose the simplest option that solves today's need.
3. **Facts & research:** never guess from memory or extrapolate beyond what a source says. When researching or comparing external tools, verify claims directly against primary sources (official docs, repository, or API) before writing. If a claim cannot be checked (for example, no network access), flag it explicitly as `[unverified]`, cite every source, and never present an estimate or assumption as a fact.
4. **Git:** work on a short-lived branch created from `main` and merge it through a pull request. Small commits, [Conventional Commits](https://www.conventionalcommits.org/) messages. Commit or push only when the user asks.
5. **Outward actions:** ask before publishing, pushing, sharing, deleting or overwriting anything.
6. **License:** Apache-2.0. Sign off commits (`git commit -s`, DCO). Never add AGPL/GPL code to the repository.
7. **Secrets:** never write API keys, tokens or personal data into the repository.

## Skills

| Skill | Use when |
|---|---|
| `engineering-principles` | Designing, writing or reviewing anything: YAGNI, KISS, DRY, SOLID, separation of concerns |
| `brainstorming` | Exploring a new project, ambiguous feature, or tool trade-off before writing formal specs |
| `spec-driven-workflow` | Writing specs, breaking work into tasks, defining acceptance criteria |
| `adapter-architecture` | Designing the kernel, an adapter interface or a plugin boundary |
| `testing` | Writing or planning tests |
| `code-review` | Reviewing a change, a spec or a document |
| `security-baseline` | Anything touching credentials, execution of agents, dependencies or licenses |
| `git-workflow` | Committing, writing commit messages |
| `documentation` | Writing docs, ADRs, READMEs |
