---
name: adapter-architecture
description: Ports-and-adapters rules for this project's kernel - how to design adapter interfaces (spec, board, executor, agent, model provider), keep tools replaceable, and isolate third-party code. Use when designing the kernel, an adapter, a plugin boundary or an integration.
---

# Adapter architecture

Any external tool must be replaceable without touching the kernel.

## Rules

1. **The kernel owns the domain:** task model, state machine, gates, routing, cost ledger. It depends on **ports** (interfaces), never on vendor SDKs.
2. **One port per concern**, kept small: `SpecSource`, `Board`, `Executor` (sandbox), `Agent`, `ModelProvider`. Do not add a port until a task needs it (YAGNI).
3. **Adapters translate**, they hold no business rules. If an adapter needs a rule, the rule belongs in the kernel.
4. **Out of process by default:** adapters talk to tools over MCP, HTTP or a subprocess (ACP / CLI). This isolates crashes and license obligations (AGPL, GPL).
5. **Standards first:** ACP for coding agents (with a headless-CLI fallback), MCP for tools and for exposing the kernel, A2A state names for task states, `AGENTS.md` / `SKILL.md` for repo context.
6. **Pin versions** of every protocol and tool per adapter; upgrade deliberately.
7. **Contract tests:** every adapter of a port passes the same test suite (Liskov substitution).
8. **Data stays portable:** business truth lives in plain Markdown/JSON in Git. Removing the tool must leave usable repos and specs.

## Designing a port

- Start from what the kernel needs, not from what the tool offers.
- Use the smallest set of operations that covers the current tasks.
- Return domain types, not vendor payloads.
- Make failure explicit (typed errors, timeouts), never vendor exceptions.

## Checklist for a new adapter

- [ ] Implements an existing port; no kernel change required.
- [ ] Runs out of process, or is justified in writing if not.
- [ ] License checked (no AGPL/GPL code linked in; Commons Clause / non-OSI flagged).
- [ ] Credentials come from the user (BYOK); nothing stored in the repo.
- [ ] Protocol/tool version pinned.
- [ ] Passes the port's contract tests.
