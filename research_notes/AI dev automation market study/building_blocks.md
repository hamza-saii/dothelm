# Building blocks for an extensible AI dev-automation platform (spec tools, boards, execution agents) — status as of 2026-12-31

Method note: Repo metadata was pulled live on 2026-12-31. Sources were the GitHub REST API (`api.github.com/repos/...`) for the first 14 repos (then rate-limited), the `ungh.cc` GitHub proxy for the rest and for "latest release", and license files read directly from `raw.githubusercontent.com`. `gh` CLI is not installed on this machine. The "pushed" date is the last push to any branch. The "release" is the latest GitHub Release, which can lag behind npm or other package publishing. Where a value came only from my training knowledge and was not re-verified live, it is marked "(not re-verified)".

## Master metadata table (live, 2026-12-31)

| Layer | Repo | Stars | License (verified) | Last push | Latest GH release |
|---|---|---|---|---|---|
| A | Fission-AI/OpenSpec | 78,128 | MIT | 2026-12-31 | v2.5.0 (2026-12-29) |
| A | github/spec-kit | 157,715 | **MIT** (resolves "n/c") | 2026-12-24 | v1.5.1 (2026-12-15) |
| A | bmad-code-org/BMAD-METHOD | 57,574 | **MIT** (GitHub API says NOASSERTION; LICENSE file is MIT, © BMad Code LLC) | 2026-12-31 | v7.3.0 (2026-12-23) |
| A | eyaltoledano/claude-task-master | 28,684 | **MIT + Commons Clause** (no right to "Sell"; NOT OSI open source) | 2026-12-15 | task-master-ai@0.43.1 (2026-03-31) |
| A | open-kitty/spec-kitty | 1,809 | EUPL-1.2 | 2026-12-31 | v3.2.7 (2026-09-09); v4.0.0rc9 per preliminary study |
| A | buildermethods/agent-os | 5,715 | MIT | 2026-10-07 | v3.0.0 (2026-01-20) |
| A | gsd-build/get-shit-done | 63,980 | MIT | 2026-05-31 | v1.42.3 (2026-05-16). **Repo is ARCHIVED (read-only)** |
| A | gemini-cli-extensions/conductor | 3,932 | Apache-2.0 | 2026-09-01 | conductor-v0.4.1 (2026-03-11) |
| A | kirodotdev/Kiro (issue tracker only; product is closed source) | 4,584 | none (no LICENSE, 404) | 2026-12-08 | — |
| B | makeplane/plane | 64,874 | AGPL-3.0 | 2026-12-31 | v1.5.3 (2026-12-21) |
| B | hcengineering/platform (Huly) | 28,426 | EPL-2.0 | 2026-11-09 | v0.7.426 (2026-07-05) |
| B | hcengineering/huly-selfhost | 3,623 | — | 2026-09-29 | — |
| B | mattermost-community/focalboard | 26,588 | Dual: AGPL-3.0 source / MIT for Mattermost-compiled binaries / commercial | 2026-05-18 | v8.0.0 (2024-06-13). Effectively unmaintained |
| B | go-vikunja/vikunja | 6,516 | AGPL-3.0 | 2026-12-31 | v2.9.1 (2026-12-18) |
| B | kanboard/kanboard | 10,029 | MIT | 2026-12-31 | v1.2.60 (2026-12-21) |
| B | opf/openproject | 18,662 | GPL-3.0 | 2026-12-30 | v18.0.3 (2026-12-21) |
| B | taigaio/taiga-back | 859 | MPL-2.0 | 2026-12-30 | — |
| C | anthropics/claude-code | 160,954 | **Proprietary** ("© Anthropic PBC. All rights reserved", Commercial ToS) | 2026-12-30 | v2.1.358 (2026-12-24) |
| C | anthropics/claude-agent-sdk-python | 8,920 | MIT (the SDK wrapper; it drives the proprietary CLI) | 2026-12-28 | v0.2.205 (2026-12-24) |
| C | openai/codex | 140,674 | Apache-2.0 | 2026-12-28 | rust-v0.180.0 (2026-12-23) |
| C | anomalyco/opencode (formerly sst/opencode; GitHub redirects) | 237,826 | MIT | 2026-12-30 | v2.7.0 (2026-12-29) |
| C | cline/cline | 72,444 | Apache-2.0 | 2026-12-23 | v4.1.30 (2026-12-16) |
| C | Aider-AI/aider | 50,654 | **Apache-2.0** (resolves "n/c") | 2026-05-22 | v0.86.0 (2025-08-09). Dormant |
| C | google-gemini/gemini-cli | 110,461 | Apache-2.0 | 2026-12-31 | v0.74.1 (2026-12-17) |
| C | QwenLM/qwen-code | 31,697 | Apache-2.0 | 2026-12-30 | sdk-typescript-v0.1.65 (2026-12-30) |
| C | aaif-goose/goose (formerly block/goose; GitHub redirects) | 58,387 | Apache-2.0 | 2026-12-29 | v1.64.0 (2026-12-17) |
| C | charmbracelet/crush | 29,901 | **FSL-1.1-MIT** (Functional Source License; source-available, becomes MIT after 2 years; NOT OSI open source) | 2026-12-30 | v1.2.1 (2026-12-24) |
| C | earendil-works/pi | 130,602 | MIT (© 2026 Earendil Inc.) | 2026-12-30 | v1.12.0 (2026-12-25) |
| C | musistudio/claude-code-router | 38,764 | MIT | 2026-12-30 | v3.1.6 (2026-11-21) |
| C | BerriAI/litellm | 66,410 | MIT outside `litellm/enterprise/`; enterprise dir under a commercial license | 2026-12-30 | v1.116.0 (2026-12-29) |

Sources: GitHub REST API (e.g. https://api.github.com/repos/Fission-AI/OpenSpec), ungh.cc proxy (e.g. https://ungh.cc/repos/anomalyco/opencode), and LICENSE files (e.g. https://raw.githubusercontent.com/eyaltoledano/claude-task-master/main/LICENSE, https://raw.githubusercontent.com/bmad-code-org/BMAD-METHOD/main/LICENSE, https://raw.githubusercontent.com/Aider-AI/aider/main/LICENSE.txt, https://raw.githubusercontent.com/charmbracelet/crush/HEAD/LICENSE.md, https://raw.githubusercontent.com/anthropics/claude-code/HEAD/LICENSE.md, https://raw.githubusercontent.com/mattermost-community/focalboard/main/LICENSE.txt, https://raw.githubusercontent.com/BerriAI/litellm/HEAD/LICENSE).

**Corrections to the preliminary study (2026-12-28):**
- spec-kit is MIT, BMAD-METHOD is MIT, and Aider is Apache-2.0. The "n/c" entries are resolved.
- task-master is **not** plain MIT. It is MIT + Commons Clause, which forbids selling a product or service "whose value derives, entirely or substantially" from it. That is a real constraint for a project that may be commercialized as SaaS.
- get-shit-done is not just dormant. The repository is **archived**.
- Crush is FSL-1.1-MIT, not open source today.
- Claude Code itself is proprietary. Only the Agent SDK wrappers are MIT.
- OpenCode now lives at `anomalyco/opencode` (237k stars, the most-starred tool in this study). Goose moved to `aaif-goose/goose`, presumably the Agentic AI Foundation. I did not verify the governance details.
- task-master's last GitHub Release is March 2026, although commits continued until 2026-12-15.

---

## Q1. Which spec tool has the most stable, machine-readable output to build a kernel on?

### Takeaway
OpenSpec is the best kernel candidate. Its output has a fixed directory contract (`openspec/specs/`, `openspec/changes/<id>/{proposal.md, design.md, tasks.md, specs/}`, `changes/archive/`) and a constrained Markdown grammar (`### Requirement:` / `#### Scenario:` with WHEN/THEN). It is MIT, very active (v2.5.0, 2026-12-29), and supports 30+ agents. task-master's `tasks.json` is more machine-readable but carries a Commons Clause and has slowed releases. spec-kit is the largest and is MIT, but it has a heavier, more template-driven output.

### Cited Findings
**OpenSpec (Fission-AI)**
- Layout: `openspec/specs/` holds the live specs. `openspec/changes/<change-name>/` holds `proposal.md` (why/what), `specs/` (requirement deltas), `design.md` (technical approach) and `tasks.md` (implementation checklist). Archived changes go to `openspec/changes/archive/YYYY-MM-DD-<change-name>/`, and archiving merges the deltas into the specs — [OpenSpec README](https://github.com/Fission-AI/OpenSpec)
- Spec grammar is plain Markdown: `## ADDED Requirements` → `### Requirement: <name>` → `#### Scenario: <name>` with bold **WHEN**/**THEN**. The README shows only ADDED. MODIFIED/REMOVED are not shown on the README page — [OpenSpec README](https://github.com/Fission-AI/OpenSpec)
- The CLI documented on the README covers `openspec init`, `install`, `update`, `config profile` and `config set telemetry.enabled false`. Agent "skills" include `/openspec-propose`, `/openspec-apply-change`, `/openspec-archive-change` and `/openspec-verify-change`. The README says "30+" supported tools. Install is via npm `@fission-ai/openspec` (Node ≥ 22.20), Homebrew, or a standalone script. Version 2.0 renamed the 1.x `/opsx:*` commands, so the command surface has broken at least once. "Stores" (cross-repo planning) are in beta. Telemetry is on by default and auto-disabled in CI — [OpenSpec README](https://github.com/Fission-AI/OpenSpec)
- Metadata: 78,128 stars, MIT, v2.5.0 released 2026-12-29 — GitHub API / ungh (see table)

**GitHub spec-kit**
- CLI `specify` (Python 3.11+, `uv tool install specify-cli`). Example: `specify init my-project --integration copilot`. It has an extension, preset, workflow and bundle system (`specify extension add …`, `specify preset search`), with hooks and runtime events. Slash commands: `/speckit-constitution`, `/speckit-specify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-implement`, `/speckit-converge`, plus bug and assessment flows. State lives under `.specify/` (`.specify/memory`, `.specify/bugs/<slug>/`, `.specify/assessments/<slug>/decision.md`) — [spec-kit README](https://github.com/github/spec-kit)
- License is MIT ("Spec Kit is MIT licensed") — [spec-kit README](https://github.com/github/spec-kit)
- The per-feature `specs/NNN-feature/{spec.md, plan.md, tasks.md}` layout and `constitution.md` are well known from earlier versions, but the current README page did not confirm them (not re-verified).

**Kiro (AWS) specs**
- Each spec writes `.kiro/specs/<feature>/requirements.md` (user stories with acceptance criteria in EARS notation, "WHEN … THE SYSTEM SHALL …"), `design.md` and `tasks.md`. Workflows: Requirements-First, Design-First, and "Quick Spec" (all three files with no approval gates) — [Kiro docs: specs concepts](https://kiro.dev/docs/specs/concepts); [Kiro quick spec](https://kiro.dev/docs/specs/quick-spec/); [Kiro feature specs](https://kiro.dev/docs/specs/feature-specs/)
- Kiro advertises a headless CLI for CI/CD (PR review, bug fixes). I found no official docs for running *spec* workflows non-interactively. A community `kspec` npm package exists for spec-driven work with Kiro CLI — [kiro.dev](https://kiro.dev/?via=aiwebtools); [kspec README](https://cdn.jsdelivr.net/npm/kspec@2.3.2/README.md)
- The product is closed source. The GitHub repo is an issue tracker with no LICENSE file — raw LICENSE 404 / GitHub API

**task-master (claude-task-master)**
- License is "MIT" plus a "Commons Clause" License Condition v1.0. The grant "does not grant to you, the right to Sell the Software", and that covers hosting and consulting fees for products whose value derives substantially from it. The scope is the whole repo and the npm package `task-master-ai` — [LICENSE](https://raw.githubusercontent.com/eyaltoledano/claude-task-master/main/LICENSE)
- Output is `.taskmaster/tasks/tasks.json`, with ids, dependencies, subtasks, status and priority, and the PRD lives at `.taskmaster/docs/prd.txt`. Both a CLI (`task-master parse-prd`, `next`, `set-status`, `expand`) and an MCP server exist (not re-verified live this session).
- Last GitHub Release task-master-ai@0.43.1 was on 2026-03-31. The last push was 2026-12-15 — ungh/GitHub API

**BMAD-METHOD**
- MIT (© 2025 BMad Code, LLC). It is v7.3.0 (2026-12-23) and very active (pushed 2026-12-31) — [LICENSE](https://raw.githubusercontent.com/bmad-code-org/BMAD-METHOD/main/LICENSE); GitHub API
- BMAD is a role- and persona-based method (analyst, PM, architect, dev, QA) that outputs PRD, architecture and story markdown files. Its output is prompt or agent definitions rather than a stable data schema (not re-verified live).

**spec-kitty, agent-os, get-shit-done, conductor, Tessl**
- spec-kitty: EUPL-1.2. The latest GH release is v3.2.7 (2026-09-09); the preliminary study cites v4.0.0rc9. EUPL is a copyleft license, compatible with GPL — GitHub API / ungh
- agent-os: MIT, v3.0.0 (2026-01-20). No push since 2026-10-07 — GitHub API / ungh
- get-shit-done: **archived**, last release v1.42.3 (2026-05-16) — GitHub API
- conductor (gemini-cli-extensions): Apache-2.0, last release 0.4.1 (2026-03-11), last push 2026-09-01. Low activity — GitHub API / ungh
- Tessl: the Spec Registry launched in open beta on 2025-09-16 (free). The Framework was announced as closed beta, and sources conflict on whether it was paused or is still pre-GA. One 2026 review says the registry was repositioned as a "skills" registry (3,000+ skills). The platform appears proprietary, and no OSS license was found — [Tessl blog](https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry/); [codemyspec review 2026](https://codemyspec.com/blog/tessl-review); [rywalker research](https://rywalker.com/research/tessl)

### Inferences
- OpenSpec, spec-kit and Kiro all converge on the same three artifacts: requirements/spec, design, tasks. A kernel can define its own neutral internal model (Spec, Change, Task, AcceptanceCriterion) and write adapters that parse each tool's Markdown. That makes the spec tool replaceable, which fits the user's extensibility goal.
- OpenSpec's structured headings and delta model (ADDED/MODIFIED/REMOVED, archive) are the most parseable of the Markdown-based tools. Its `tasks.md` is just a checkbox list, though, with no ids, dependencies or assignees. The platform will likely need its own task metadata, either in a sidecar file or on the board.
- task-master's JSON is the most machine-friendly task format. Because of the Commons Clause, it should be treated as an *optional* adapter, and its code should not be bundled into a commercial SaaS. Re-implementing a compatible `tasks.json`-style schema is the safer route.
- Avoid building on get-shit-done (archived), Tessl (proprietary, unclear status) and Kiro (closed source; usable only as an import/export format target).

### Gaps
- I could not confirm from the README whether OpenSpec has `openspec list/show/validate --json` flags in v2.x. Its CLI reference docs (openspec.dev/docs) should be checked.
- spec-kit's full list of supported agents (whether it includes OpenCode, Qwen or DeepSeek-based tools) is on its integrations page, which I did not fetch.
- The exact current `tasks.json` schema of task-master was not re-verified live.

---

## Q2. Which board best supports "assign to an agent" plus multi-user, with a clean API and permissive license?

### Takeaway
No board has all of these at once. Linear has the cleanest agent API (Agent Sessions/Activities), but it is proprietary SaaS. Plane copied that model in September 2026 (agents as OAuth apps, Agent Runs, webhooks, non-billable bot users) and is self-hostable, but it is AGPL-3.0 and Plane AI is not on Free workspaces. GitHub Issues/Projects lets you assign issues to Copilot, Claude or Codex through the API, but only for GitHub-hosted agents and on paid Copilot plans. Kanboard is the only mature MIT-licensed board, and it has no agent features. Treat the board as an adapter, and default to GitHub Issues/Projects (zero infrastructure, close to the repo), with Plane as the self-hosted adapter.

### Cited Findings
**Plane**
- Agents are OAuth apps created with "Enable App Mentions". On install, Plane creates a bot user. An @mention in a work-item comment creates an **Agent Run** and sends an `agent_run_activity` webhook containing the prompt, work item, project and workspace context. Agents post back activities of type Prompt, Thought, Action, Response (creates a comment), Elicitation (asks the user) and Error. Run states are created, in_progress, awaiting, completed, stopping, stopped, failed and stale (5 min without update). Installed agents are **not billable users** — [Plane developer docs: Agents overview](https://developers.plane.so/dev-tools/agents/overview)
- Plane Agents launched in September 2026. They can be assigned to a work item or @mentioned, and changes appear in activity under the agent's name — [Plane changelog 2026-09-30](https://plane.so/changelog/2026-09-30-plane-agents-propel-new-ai-models); [Agents are now live in Plane](https://plane.so/blog/agents-are-now-live-in-plane)
- Plane also ships an MCP server — [Plane blog: enterprises run AI agents self-hosted](https://plane.so/blog/how-enterprises-run-ai-agents-in-self-hosted-project-management)
- "Plane AI is not currently available on Free workspaces" (search snippet from Plane material). Whether the agent-app framework works on the self-hosted Community Edition is **not stated** in the developer docs — [plane.so/agents](https://plane.so/agents)
- Pricing: Community Edition is free, AGPL-3.0, with unlimited seats. Cloud/commercial Pro costs $6/user/month and Business $13/user/month (annual), or $8/$15 billed monthly. Self-hosted commercial (Pro/Business) has a 10-seat minimum for new purchases since 2026-04-24 — [Plane pricing](https://plane.so/pricing.md); [Plane billing docs](https://docs.plane.so/core-concepts/workspaces/billing); [Plane forum seat minimums](https://forum.plane.so/t/new-seat-minimums-on-self-hosted-commercial-and-air-gapped-starting-april-24/96)
- A third-party review says paid self-hosted licenses unlock automations, SSO, RBAC and AI — [productgrowth.in](https://productgrowth.in/tools/product-management/plane/) (secondary)

**GitHub Issues / Projects**
- Issues can be assigned to Copilot through the GraphQL or REST issues API. GraphQL needs the header `GraphQL-Features: issues_copilot_assignment_api_support,coding_agent_model_selection`, uses `replaceActorsForAssignable` or `updateIssue`, and should check `suggestedActors` first — [GitHub docs: use cloud agent via the API](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-via-the-api)
- Third-party agents (Claude, Codex) are installed as GitHub Apps when partner agents are enabled. Listed models include Claude Opus/Sonnet 4.5/4.6 and GPT-5.x-Codex. The Codex integration is in public preview — [GitHub docs: third-party coding agents](https://docs.github.com/en/copilot/concepts/agents/about-third-party-coding-agents)
- Agent HQ lets you assign an issue to Copilot, Claude, Codex, or several at once to compare. It requires Copilot Pro+ or Enterprise, and each session costs one premium request — [GitHub blog: Pick your agent](https://github.blog/news-insights/product-news/pick-your-agent-use-claude-and-codex-on-agent-hq/)
- I found no official API example for assigning Claude or Codex specifically. The `gh issue assign --assignee @codex` syntax appears only in unverified third-party blogs — [codex.danielvaughan.com](https://codex.danielvaughan.com/2026/03/28/codex-github-copilot-coding-agent-issue-assignment/) (unverified)

**Linear**
- The Agent Session is the core primitive tracking an agent run, triggered by assignment, mention or other events. Agents emit semantic activities (thought, tool call/action, elicitation, response, error), and Linear infers session status from the last activity. Mutations include `agentSessionCreateOnIssue`, `agentSessionCreateOnComment` and `agentSessionUpdate`. `promptContext` provides formatted issue context, and `issueRepositorySuggestions` ranks repos for an issue. The Agent Interaction SDK has been in developer preview since July 2025 — [Linear developers: agent interaction](https://linear.app/developers/agent-interaction); [Linear changelog 2025-07-30](https://linear.app/changelog/2025-07-30-agent-interaction-guidelines-and-sdk); [Linear blog](https://linear.app/now/our-approach-to-building-the-agent-interaction-sdk)
- Plane's model (Run, activity types, Elicitation, stale state) closely mirrors Linear's. Inferred from comparing the two docs above.

**Other boards (metadata from the live table)**
- Huly (hcengineering/platform): EPL-2.0 (weak copyleft), 28.4k stars, last release v0.7.426 (2026-07-05), last push 2026-11-09. Self-host repo last pushed 2026-09-29. Release cadence has slowed.
- Focalboard: last release v8.0.0 in June 2024 and last push 2026-05-18. Dual AGPL/commercial. Effectively unmaintained, so avoid it.
- Vikunja: AGPL-3.0, active (v2.9.1, 2026-12-18). It has a REST API and webhooks (not re-verified).
- Kanboard: **MIT**, active (v1.2.60, 2026-12-21). It has a JSON-RPC API and plugins (not re-verified). It is single-tenant and has a dated UI.
- OpenProject: GPL-3.0, active (v18.0.3, 2026-12-21). It has a HAL+JSON API v3 (not re-verified).
- Taiga: MPL-2.0. The backend repo has 859 stars but is still pushed (2026-12-30).
- Jira / Rovo: proprietary SaaS. I did not research Rovo agents this session (gap).

### Inferences
- The Linear/Plane "Agent Session/Run + activities + elicitation" pattern is becoming the de-facto shape of "assign to agent". The platform's board-adapter interface should mirror it (start run, stream activity, ask the human, complete or fail). Then Plane, Linear and a GitHub adapter can all implement the same interface.
- AGPL (Plane, Vikunja) is fine if the platform talks to an unmodified board over HTTP. It only becomes an issue if the platform embeds or modifies the board code or ships a modified hosted version. MIT/Apache users who self-host the platform will not be forced into AGPL by an API integration.
- GitHub's assign-to-agent only dispatches to GitHub-hosted cloud agents and needs paid Copilot plans. For a "bring your own agent and key" design, GitHub Issues should be treated as a plain board (labels, assignee, comments, webhooks via Actions/App), with the platform's own runner doing the work.

### Gaps
- Whether Plane's Agents/app framework works on the free self-hosted Community Edition was not confirmed.
- Plane's REST rate limits and exact webhook event list were not retrieved.
- Agent features of Huly, Vikunja, OpenProject and Taiga were not found. Most likely they have none natively.
- Jira Rovo agents were not researched.

---

## Q3. Which execution agents can run fully headless with a shared repo-level config, so any user can clone and run the same agent with their own key?

### Takeaway
Most mature CLIs now have a headless mode and a repo-level config: Claude Code (`claude -p`, `.claude/settings.json`, `CLAUDE.md`, plus an MIT Agent SDK), Codex (`codex exec`, `AGENTS.md`), OpenCode (`opencode run`, `opencode.json`, MIT), Gemini CLI (non-interactive prompt mode, `.gemini/`), Qwen Code (a Gemini CLI fork with a TS SDK), Goose (`goose run`, recipes), Cline (CLI and SDK), and pi. On licenses, OpenCode, pi, Codex, Gemini CLI, Qwen Code, Goose and Cline are OSI open source. Claude Code is proprietary and Crush is FSL. For DeepSeek, DeepSeek now offers an official Anthropic-compatible endpoint (`https://api.deepseek.com/anthropic`), so Claude Code no longer strictly needs claude-code-router. OpenAI-compatible agents can use it directly or through LiteLLM/OpenRouter.

### Cited Findings
- DeepSeek exposes an Anthropic-compatible API at `https://api.deepseek.com/anthropic`. Model names starting with `claude-opus` map to `deepseek-v4-pro`, and `claude-sonnet`/`claude-haiku` map to the flash model. Unknown non-"claude" names return 400 — [DeepSeek docs: Anthropic API](https://api-docs.deepseek.com/guides/anthropic_api); [DeepSeek docs zh-cn](https://api-docs.deepseek.com/zh-cn/guides/anthropic_api)
- DeepSeek has an official Claude Code integration guide that sets env vars for the Sonnet, Haiku and subagent models (e.g. `deepseek-v4-pro[1m]`, `deepseek-v4-flash`) — [DeepSeek docs: Claude Code integration](https://api-docs.deepseek.com/guides/agent_integrations/claude_code). Community reports say subagents 404 unless all model variables are set — [dev.to](https://dev.to/max_quimby/deepclaude-run-claude-code-on-deepseek-for-90-less-ac8)
- A SitePoint tutorial claims only an OpenAI-compatible endpoint exists and recommends LiteLLM. This conflicts with DeepSeek's own docs and looks outdated — [SitePoint](https://www.sitepoint.com/how-to-route-deepseekv4-through-claude-code-for-local-agentic-coding/)
- Codex CLI reads a single `OPENAI_BASE_URL`, and Claude Code a single `ANTHROPIC_BASE_URL`. I found no official Codex+DeepSeek configuration — [dev.to](https://dev.to/codekingai/i-wired-deepseek-v4-into-claude-code-and-codex-cli-without-touching-the-tools-64d) (secondary)
- OpenCode can register DeepSeek as a custom provider via `@ai-sdk/openai-compatible` in `opencode.json` — [dev.to](https://dev.to/liandanxiaai/how-to-use-deepseek-in-claude-code-and-opencode-db7) (secondary)
- Claude Code's license is proprietary ("© Anthropic PBC. All rights reserved. Use is subject to Anthropic's Commercial Terms of Service"). The Python Agent SDK is MIT — [claude-code LICENSE.md](https://raw.githubusercontent.com/anthropics/claude-code/HEAD/LICENSE.md); [claude-agent-sdk-python LICENSE](https://raw.githubusercontent.com/anthropics/claude-agent-sdk-python/HEAD/LICENSE)
- Crush is "Functional Source License, Version 1.1, MIT Future License" — [crush LICENSE.md](https://raw.githubusercontent.com/charmbracelet/crush/HEAD/LICENSE.md)
- LiteLLM is MIT outside `litellm/enterprise/`, which has its own commercial license — [litellm LICENSE](https://raw.githubusercontent.com/BerriAI/litellm/HEAD/LICENSE)
- Activity, from the live table: Aider has had no GH release since v0.86.0 (2025-08-09) and no push since 2026-05-22. Every other agent in scope released in December 2026.

**Headless modes and repo config, from my knowledge of the official docs (not re-verified live this session; confirm before relying on them):**

| Agent | Headless entry point | Programmatic SDK | Repo-level shared config | DeepSeek path |
|---|---|---|---|---|
| Claude Code | `claude -p "<prompt>" --output-format json/stream-json` | Claude Agent SDK (TS/Python, MIT) | `.claude/settings.json`, `.claude/agents/`, `.mcp.json`, `CLAUDE.md` | Official DeepSeek Anthropic endpoint (env vars), or claude-code-router |
| OpenAI Codex CLI | `codex exec` (JSON events) | Codex SDK / MCP server mode | `AGENTS.md`; `~/.codex/config.toml` (user-level; project-level support unverified) | Custom `model_providers` (OpenAI-compatible) |
| OpenCode | `opencode run`; `opencode serve` (HTTP server) | JS SDK | `opencode.json` + `AGENTS.md` in repo | Native provider list via models.dev / AI SDK |
| Cline | Cline CLI (headless) | Cline SDK | `.clinerules/` | OpenAI-compatible / DeepSeek provider |
| Aider | `aider --message ... --yes` | Python (unofficial scripting) | `.aider.conf.yml` | Native `deepseek/` via LiteLLM |
| Gemini CLI | `gemini -p` (non-interactive), `--output-format json` | — | `.gemini/settings.json`, `GEMINI.md`, extensions | Not native (Gemini-only by design) |
| Qwen Code | `qwen -p` (Gemini CLI fork) | TypeScript SDK (releases confirmed live: sdk-typescript-v0.1.65) | `.qwen/settings.json` | OpenAI-compatible env vars |
| Goose | `goose run -t/-i`, recipes | — | recipes YAML, `.goosehints` | Multi-provider incl. OpenAI-compatible |
| Crush | `crush run` (non-interactive) | — | `.crush.json` / `crush.json` | Multi-provider config |
| pi | `pi -p` / RPC / JSON mode | `pi-ai` unified LLM API + agent core (TS) | project `.pi/` settings, `AGENTS.md` | Unified API includes OpenAI-compatible providers |
| claude-code-router | proxy (`ccr code`), Docker | — | `~/.claude-code-router/config.json` | Routes Claude Code to DeepSeek/OpenRouter/etc. |
| LiteLLM | proxy server, OpenAI-compatible | Python SDK | `config.yaml` | Native DeepSeek |
| OpenRouter | hosted API (OpenAI-compatible, also Anthropic-style) | — | — | DeepSeek models listed |

### Inferences
- The best adapter targets for "clone the repo, add your key, run the same agent" are agents whose config lives in the repo and whose keys come from env vars: **OpenCode** (MIT, `opencode.json` + `opencode serve` HTTP API, the most stars, the broadest provider support), **Claude Code** (most mature headless mode and SDK, but proprietary and Anthropic-API-shaped), **Codex** (Apache-2.0, `codex exec`) and **pi** (MIT, unified LLM API, a good fit for embedding as a library).
- `AGENTS.md` is emerging as a cross-agent instruction file (Codex, OpenCode, pi and others). The platform could treat `AGENTS.md` plus a small per-agent adapter config as the shared, repo-level contract.
- Because DeepSeek now has an official Anthropic-compatible endpoint, claude-code-router is no longer required for the DeepSeek use case. It remains useful for per-task model routing. LiteLLM (self-hosted, MIT core) or OpenRouter (hosted) can be the single "model router" adapter for everything else, including cost tracking.
- For a project that may be commercialized, prefer Apache/MIT agents as defaults (OpenCode, Codex, Cline, Goose, Qwen Code, Gemini CLI, pi). Claude Code fits better as a user-supplied adapter than a bundled dependency. Crush's FSL forbids competing commercial use for 2 years per release.

### Gaps
- Headless flags, output formats and config filenames in the table above were not re-fetched live due to the tool-call budget. Each needs a check against current docs (Claude Code headless docs, Codex `exec` docs, OpenCode CLI/server docs, Cline CLI docs, Gemini/Qwen CLI docs, Goose CLI docs, pi README).
- Whether Codex supports a project-level (repo-committed) `config.toml` was not confirmed.
- DeepSeek's "coding agents" index page returned 404. Official DeepSeek integration guides beyond Claude Code (OpenCode, Cline, etc.) were not retrieved.
- OpenRouter's current pricing and Anthropic-compatible endpoint status were not verified this session.
- Model routers' DeepSeek support (LiteLLM native provider, OpenRouter model listing) is from prior knowledge (not re-verified).
