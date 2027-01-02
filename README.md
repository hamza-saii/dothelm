# dothelm

**Keep the human at the helm while AI agents do the work.**

dothelm is an open-source, self-hostable control plane that advances a whole portfolio of projects with AI agents — under human control at every step.

> Status: **specification phase.** There is no code yet. This repository holds the research, decisions and specifications.

## What it does

1. You write or approve a **spec**.
2. AI breaks it into **small, verifiable tasks**, each linked to a requirement.
3. You move the tasks you want done to **todo**.
4. dothelm routes each task to an **agent chosen by category** (dev, frontend, docs, books, video… any category through extensions).
5. The agent works in isolation; automated checks run.
6. You (or an AI reviewer you trust) **validate** — and only then is the task done.

One board shows every repository you own, with what is waiting for your review, what each task cost, and what agents should do next.

## Why we are building it

- **One developer, many repositories.** Today's agent tools work on one repo at a time; portfolio dashboards see everything but run nothing. Nothing does both.
- **Review is the real bottleneck.** Agents now open a large share of pull requests, and developers spend more time reviewing than writing. Small tasks traced to an approved spec make each review short and checkable.
- **Developers want control, not autopilot.** Most keep agents "on a leash"; dothelm makes the leash a first-class feature: explicit gates, permissions per category, hard budgets.
- **Vendors come and go.** In 2026 alone, major agent products were acquired, renamed or shut down. In dothelm every board, agent, sandbox and model provider is a replaceable adapter, you bring your own API keys, and your specs stay as plain files in Git.

Details and sources: [market-study-2026-12-31.md](market-study-2026-12-31.md).

## Principles

- **Human in control** — the AI proposes, the human decides at every gate.
- **Spec as source of truth** — tasks, changes and reviews trace back to the spec.
- **Replaceable everything** — a small kernel plus out-of-process adapters built on open standards (MCP, ACP, AGENTS.md, Agent Skills).
- **Bring your own keys** — no lock-in, no markup, no subscription-token tricks.
- **YAGNI and KISS** — build only what today's task needs.

## The name

*dothelm* = **helm** (the wheel a ship is steered from: the human stays at the helm while the agents crew the ship) + **dot** (a nod to the founder's earlier *dotland* products). See [docs/decisions/0001-project-name.md](docs/decisions/0001-project-name.md).

## Repository map

| Path | Content |
|---|---|
| [market-study-2026-12-31.md](market-study-2026-12-31.md) | Merged market study (reference) |
| [naming.md](naming.md) | Name research |
| [docs/decisions/](docs/decisions/) | Decision records |
| [docs/development-environment.md](docs/development-environment.md) | How to start the Dev Container and use the AI tools |
| [docs/ui/](docs/ui/README.md) | Interface descriptions and mockup |
| [reports/](reports/) | Source research reports |
| [AGENTS.md](AGENTS.md) | Instructions for AI agents working on this repository |

## Contributing

Feedback on the specification is welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). For security issues, see [SECURITY.md](SECURITY.md).

## Support

If you find dothelm useful:

- [Sponsor the project](https://github.com/sponsors/hamza-saii) on GitHub Sponsors.
- Star the repository to help others discover it.
- Share ideas in [Discussions](https://github.com/hamza-saii/dothelm/discussions) or report problems in [Issues](https://github.com/hamza-saii/dothelm/issues).

## License

[Apache-2.0](LICENSE) — see [docs/decisions/0002-license.md](docs/decisions/0002-license.md).
