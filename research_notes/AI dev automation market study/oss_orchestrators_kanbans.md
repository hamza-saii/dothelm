# Open-source AI agent orchestrators and "agent kanban" boards for software development (status: 31 Dec 2026)

Method: GitHub REST API (unauthenticated `curl`, pulled 2026-12-31) for stars, SPDX license, created date, last push date (`pushed_at`, used as a stand-in for the last commit), and contributor count (from the pagination `Link` header of `/contributors?per_page=1&anon=1`, so it includes anonymous contributors). READMEs come from raw.githubusercontent.com. Company and funding facts come from web search plus primary pages where I could fetch them. I hit the API rate limit (60/h) before getting contributor counts for the newest repos. Those cells read "n/a".

## Master catalog (live GitHub data, 2026-12-31)

| Repo | Stars | License (API → actual) | Created | Last push | Contributors | Layers | Deployment | Backing |
|---|---|---|---|---|---|---|---|---|
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 29,124 | Apache-2.0 | 2025-06-14 | 2026-12-05 | 69 | Board + orchestration + worktree exec | `npx`, self-host Docker server | Bloop shut down Apr 2026, now community maintained |
| [getpaseo/paseo](https://github.com/getpaseo/paseo) | 29,462 | NOASSERTION → **Apache-2.0** (LICENSE: "Paseo is licensed under the Apache License, Version 2.0", © Mohamed Boudra) | 2025-10-13 | 2026-12-31 | 368 | Orchestration + exec + review UI (no real board) | Desktop, mobile, web, CLI daemon, Docker | Sponsors; solo copyright holder |
| [OrchestratorInc/agent-orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | 16,350 | Apache-2.0 | 2026-02-13 | 2026-12-31 | 173 | Planner + orchestration + session board + CI loop | Desktop (mac/win/linux), mobile, `ao` CLI, remote Linux host, hosted cloud agents | Orchestrator.inc; reported $280k pre-seed (aggregator only) |
| [ParadevAI/Paradev](https://github.com/ParadevAI/Paradev) | 17,782 | MIT | 2025-10-21 | 2026-12-31 | 186 | Orchestration + exec (worktrees) | Desktop; remote access on "Pro plan" | Paradev (open-core) |
| [kdlbs/kandev](https://github.com/kdlbs/kandev) | 1,365 | **AGPL-3.0** | 2026-01-09 | 2026-12-31 | 119 | Board + workflows/gates + orchestration + exec | Single Go binary with embedded web UI, Homebrew/Scoop/npx, desktop, self-host | Unknown |
| [emanuele-em/kanzo](https://github.com/emanuele-em/kanzo) | 1,543 | **AGPL-3.0** | 2026-10-25 | 2026-12-28 | 26 | Board only (shared by humans and agents) | Single 4.7 MB binary, self-hosted | Individual |
| [cline/kanban](https://github.com/cline/kanban) | 1,409 | Apache-2.0 | 2026-03-09 | 2026-11-13 | 19 | Board + worktree exec | `npx kanban` local web app | Cline (funded company); research preview |
| [smtg-ai/claude-squad](https://github.com/smtg-ai/claude-squad) | 9,036 | **AGPL-3.0** | 2025-03-09 | 2026-12-31 | 22 | Terminal session manager (tmux + worktrees) | TUI binary | Small team |
| [stravu/crystal](https://github.com/stravu/crystal) | 3,135 | MIT | 2025-06-05 | **2026-02-26** | 15 | Parallel worktree sessions | Desktop | Renamed **Nimbalyst** (commercial), OSS repo dormant |
| Conductor ([conductor.build](https://www.conductor.build)) | closed source | proprietary | — | — | — | Parallel worktree agents (Mac) | Mac app + cloud | **Acquired by Meta 2026-11-04, product winding down** |
| [terragon-labs/terragon-oss](https://github.com/terragon-labs/terragon-oss) | 267 | Apache-2.0 | 2026-01-16 | 2026-02-10 | n/a | Cloud background agents | was SaaS | **Shut down**, code dump "as-is" |
| [imbue-ai/sculptor](https://github.com/imbue-ai/sculptor) | 293 | MIT | 2025-08-07 | 2026-12-30 | 12 | Parallel agents in workspaces | Desktop; Docker/remote backend experimental | Imbue (funded AI lab) |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) (formerly All-Hands-AI) | 96,753 | MIT | 2024-03-13 | 2026-12-31 | 619 | Agent + runtime sandbox + cloud | Docker, cloud SaaS, self-host enterprise | All Hands AI; $18.8M Series A (Nov 2025) |
| [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent) | 21,056 | MIT | 2024-04-02 | 2026-12-21 | 101 | Agent (issue → fix) | CLI, Docker | Academic (Princeton/Stanford) |
| [block/goose → aaif-goose/goose](https://github.com/aaif-goose/goose) | 58,414 | Apache-2.0 | 2024-08-23 | 2026-12-29 | 740 | Agent (MCP extensions) | Desktop + CLI | Repo moved from `block` to `aaif-goose` org |
| [Tencent/LoopForge](https://github.com/Tencent/LoopForge) | 7,403 | NOASSERTION → **MIT** (+ third-party components) | 2026-07-28 | 2026-12-31 | 29 | Workflow engine with human gates + orchestration + Docker sandbox exec | Self-hosted Docker Compose (MySQL) | Tencent |
| [herdrdev/herdr](https://github.com/herdrdev/herdr) | 57,005 | Apache-2.0 | 2026-03-27 | 2026-12-05 | 91 | Runtime/terminal multiplexer for agents | Single Rust binary, no Electron | Unknown |
| [windmill-labs/windmill](https://github.com/windmill-labs/windmill) | 19,318 | NOASSERTION (mixed OSS + enterprise, see Gaps) | 2022-05-05 | 2026-12-31 | 193 | General workflow orchestrator + AI agents | Self-host Docker/K8s, cloud | Windmill Labs |
| [mastra-ai/mastra](https://github.com/mastra-ai/mastra) | 30,439 | NOASSERTION | 2024-08-06 | 2026-12-31 | 706 | TS agent framework (not a coding-agent orchestrator) | Library | Mastra (VC) |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 47,054 | MIT | 2023-08-09 | 2026-12-31 | 297 | Agent graph framework | Library + platform | LangChain (VC) |
| **New 2026 projects found by GitHub topic search** | | | | | | | | |
| [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | 125,816 | MIT | 2026-03-02 | 2026-12-31 | n/a | Task manager + org chart + budgets + governance + adapters | Node.js server + React UI, self-hosted | Pseudonymous creator "@dotta", no funding found |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 118,827 | MIT | 2026-02-08 | 2026-12-31 | n/a | Remote control UI for Claude Code/Codex | "any computer or phone" | Ping Labs (T3) |
| [omnigent-ai/omnigent](https://github.com/omnigent-ai/omnigent) | 11,998 | Apache-2.0 | 2026-06-11 | 2026-12-31 | n/a | Meta-harness: orchestration + policies + cloud sandboxes | CLI/server; sandboxes on Modal, Daytona, E2B, K8s… | Unknown |
| [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) | 10,367 | NOASSERTION | 2026-10-29 | 2026-12-31 | n/a | Team engine: requirements → agent execution → acceptance, plugins | Self-hosted Docker | Unknown |
| [mvschwarz/openrig](https://github.com/mvschwarz/openrig) | 9,220 | Apache-2.0 | 2026-04-01 | 2026-12-31 | n/a | Agent teams defined in YAML + "Needs you" inbox | Local web "Studio" | Individual |
| [manaflow-ai/cmux](https://github.com/manaflow-ai/cmux) | 29,358 | NOASSERTION | 2026-01-28 | 2026-12-31 | n/a | Terminal for agents (macOS) | Native app | Manaflow |
| [trailhq/Trail-Code](https://github.com/trailhq/Trail-Code) | 11,914 | MIT | 2026-07-03 | 2026-12-31 | n/a | Session manager for many Claude Code/Codex sessions | — | Unknown |
| [worksonmyai/kontora](https://github.com/worksonmyai/kontora), [arconw/Kanbeat](https://github.com/arconw/Kanbeat) | 4 each | Apache-2.0 | 2026 | Dec 2026 | — | Agent kanban | — | Hobby (noise) |

Source for the 2026 rows: GitHub search API `topic:agent-orchestration|coding-agents|ai-kanban created:>2025-12-31`, sorted by stars (run 2026-12-31).

## Which projects are closest to the described workflow (spec → AI tasks → human todo → AI assigns agent by category → execute → human/AI validate), and what is each missing?

### Takeaway
No project covers the full loop. **kandev** comes closest: kanban, multi-step workflows with review gates, a different agent per step, multi-repo tasks, pluggable executors and a plugin marketplace. It is AGPL, though, and it has no spec layer. **agent-orchestrator** is the most complete "task → merged PR" engine, but it has no human-owned board. **Tencent/LoopForge** has the most explicit human gates. **Paperclip** is the only one with a model of role/category agents that is not limited to code, but it is aimed at "autonomous companies", not human-gated development. A spec layer (OpenSpec-like) and assignment of agents by category (dev, frontend, books, video) are missing almost everywhere. That is the gap the planned tool could fill.

### Cited Findings
- **kandev**: "Humans stay in control. Define tasks, build agentic workflows with gates, review every change." Kanban and pipeline views, and "multi-step pipelines that mix-and-match agents per step (Claude Code Opus to plan, Copilot to implement, Codex to review)". Multi-repository tasks with one worktree, branch and PR per repo. Automations on schedules or webhooks. Agents can spawn sub-tasks through a task MCP. — [kandev README](https://github.com/kdlbs/kandev)
- kandev integrates GitHub, GitLab, Jira, Linear and Sentry to pull issues into the board. Workflows export and import as portable YAML. An experimental "Office mode" adds agent roles, permissions, inbox/approvals and routines. — [kandev README](https://github.com/kdlbs/kandev)
- kandev executors: local process, Docker, Kubernetes pods, SSH, Sprites cloud, with "private executor ownership" on shared instances (some multi-user notion). — [kandev README](https://github.com/kdlbs/kandev)
- **agent-orchestrator**: "Tell a project's main agent what you want built. It plans the work, starts a worker for each piece in its own worktree." Sessions are sorted into lanes based on the PR, CI and reviews. Failed CI checks, review comments and merge conflicts go back to the worker that owns the branch. An optional reviewer agent reads each PR. Adapters for 45 agents. Mobile push notifications for approvals. — [agent-orchestrator README](https://github.com/OrchestratorInc/agent-orchestrator)
- **LoopForge**: "approval gates stop the run where a human must decide: approve, or send the work back to a chosen step". The engine runs Agent, Script and Human steps. Ten agent CLIs, including Claude Code, Codex, OpenCode and **DeepSeek Harness**. Docker sandbox per conversation workspace. Built for teams ("your team ships software"). — [LoopForge README](https://github.com/Tencent/LoopForge)
- **Paperclip**: "Agentic Task Manager. Declare intent. Agents work. You verify the output." Tasks with approvals and review gates, a mixed human and agent org chart, budgets, RBAC/SSO. "If it can receive a heartbeat, it's hired." It is extended through "custom processes, HTTP endpoints, and external adapter packages". Its positioning is "manage business goals, not pull requests". — [Paperclip README](https://github.com/paperclipai/paperclip)
- **SoduWork**: "Create a requirement when you need assignment and acceptance… choose an Agent and model, and inspect the delivery before acceptance". Plugins are reviewed before sharing and can be granted to teams. Supports DeepSeek Harness, OpenCode, Codex, Qwen and others. Self-hosted with Docker. — [SoduWork README](https://github.com/mdiri-ai/SoduWork)
- **kanzo** is a board only, with no executor. Tasks have a `human` flag ("mark a task Human and agents leave it to you"), `waiting_on` dependencies and priority. Agents drive it from a CLI. — [kanzo README](https://github.com/emanuele-em/kanzo)
- **Vibe Kanban**: kanban issues, a workspace per issue (branch, terminal, dev server), inline diff comments sent back to the agent, PR creation, 10+ agents (Claude Code, Codex, Gemini, Copilot, Amp, Cursor, OpenCode, Droid, CCR, Qwen). — [vibe-kanban README](https://github.com/BloopAI/vibe-kanban)
- **cline/kanban**: each card gets an ephemeral worktree and terminal. Commit/Open PR sends a prompt to the agent to finish the work. — [cline/kanban README](https://github.com/cline/kanban)
- **Paseo** is not a board. It is an orchestration environment: agents can create worktrees, start other agents and message them across providers. "Paseo Hub" starts agents from a GitHub issue. — [paseo README](https://github.com/getpaseo/paseo)
- **openrig** defines agent teams in YAML and has a "Needs you" inbox for questions and permission prompts. — [openrig README](https://github.com/mvschwarz/openrig)

### Inferences
- What each one is missing:
  - kandev: spec stage, category routing beyond software, permissive license.
  - agent-orchestrator: human-owned todo column and spec stage. Its board is derived from session state, not a planning board.
  - LoopForge: kanban and spec. It is chat-driven.
  - Paperclip: dev-specific worktree/PR review and a human gate on each step by default.
  - Paseo, Paradev, Conductor-likes: planning and board altogether.
  - kanzo: execution.
  - Vibe Kanban and cline/kanban: orchestration and auto-assignment.
- No project offers "AI assigns task to an agent by *category* (dev/frontend/books/video)". The closest primitives are kandev's per-step agent profiles, Paperclip's org-chart roles and openrig's YAML teams.
- Specs as first-class input (OpenSpec, spec-kit) do not show up in any of these READMEs. This looks like a real differentiator for the kernel.

### Gaps
- I did not install or test any tool, so usability and the real behavior of the gates are unverified.
- Paperclip's coding-specific depth (worktrees, PR review) was not checked beyond the README.

## Which are healthy (active, multiple maintainers, funded) vs. risky (solo maintainer, dormant, company closed)?

### Takeaway
The study's Vibe Kanban claim is **confirmed by a primary source**, with one correction: the company shut down on 10 Apr 2026, and the repo lives on as a community project, still pushed in Dec 2026. **Conductor** (the closed-source reference product) was acquired by Meta in Nov 2026 and is winding down. **Terragon** shut down and **Crystal** went dormant. Healthy picks: OpenHands, Goose, Paseo, agent-orchestrator, Paradev, kandev (very active, 100+ contributors each). agent-orchestrator's "maturity" is real in activity (173 contributors, daily pushes) but young: created Feb 2026, with only an aggregator-reported $280k pre-seed. Paseo's license is **Apache-2.0**, not unclear. GitHub just fails to detect it because of a custom preamble.

### Cited Findings
- Bloop post (10 Apr 2026): "Today we're shutting down bloop, the company behind Vibe Kanban… The Vibe Kanban project will live on, open source and community maintained." Remote services were kept for 30 days, then the app moved to a fully local architecture. Cloud kanban issues, projects and organisations were removed. "Local workspaces will continue to function." — [vibekanban.com/blog/shutdown](https://vibekanban.com/blog/shutdown)
- The Vibe Kanban README now carries the banner "Vibe Kanban is sunsetting". Last push 2026-12-05, 69 contributors. — [vibe-kanban README](https://github.com/BloopAI/vibe-kanban); GitHub API
- Conductor raised a $22M Series A (Spark, Matrix) in March 2026 — [Conductor blog](https://www.conductor.build/blog/series-a). Meta acquired it on 2026-11-04. The team joins Meta Superintelligence Labs. Cloud went read-only on 13 Nov and its data deletion started on 20 Nov. The Mac app gets fixes until early 2027. New sign-ups are closed. — [SiliconANGLE](https://siliconangle.com/2026/11/04/meta-acquires-ai-coding-startup-conductor-whose-app-runs-several-coding-agents-at-once/), [InfoWorld](https://www.infoworld.com/article/4245065/meta-acquires-conductor-as-ai-coding-shifts-toward-multi-agent-development.html)
- Terragon: the README of the OSS dump describes it as "the website formally known as Terragon Labs… was a remote background agent orchestrator". The code is provided as-is, with no maintenance. Last push 2026-02-10. — [terragon-oss](https://github.com/terragon-labs/terragon-oss)
- Crystal's repo description reads "(Crystal is now Nimbalyst)". Last push 2026-02-26. — [stravu/crystal](https://github.com/stravu/crystal)
- Paseo LICENSE: "Copyright (c) 2025-present Mohamed Boudra… Except for those third-party components, Paseo is licensed under the Apache License, Version 2.0". 368 contributors, pushed 2026-12-31. — [paseo LICENSE](https://github.com/getpaseo/paseo/blob/main/LICENSE)
- Tencent/LoopForge LICENSE: "LoopForge is licensed under MIT, except for the third-party components listed below". — [LoopForge LICENSE](https://github.com/Tencent/LoopForge/blob/main/LICENSE)
- Orchestrator.inc funding: $280k pre-seed (Dec 2026), founded 2026, Lewes, US. Source is a generated aggregator profile, not confirmed. — [FundedIQ](https://fundediq.co/orchestrator-inc-orchestrator-inc-funding/)
- OpenHands: $18.8M Series A in Nov 2025, $23.8M raised in total — [BusinessWire](https://www.businesswire.com/news/home/20251118768131/en), [pulse2](https://pulse2.com/openhands-18-8-million-series-a-to-bring-open-source-cloud-coding-agents-to-enterprises). Cloud runs pay-as-you-go with $20 of starting credits — [OpenHands docs](https://docs.all-hands.dev/openhands/usage/cloud/pro-subscription). One tracker claims OpenHands is "joining micro1" (Dec 2026). That claim is **unverified**. — [latent.space wiki](https://latent.space/wiki/all-hands-ai/)
- Paperclip: MIT, self-hosted, made by a pseudonymous developer "@dotta", launched 2026-03-02. No funding found. — [search summary of Medium/Hostinger coverage](https://medium.com/neuralnotions/paperclip-ai-open-source-platform-focused-on-turning-ai-agents-into-a-company-de3ed4066edf)
- Activity and contributor counts (GitHub API, 2026-12-31): OpenHands 619, Goose 740, Mastra 706, Paseo 368, LangGraph 297, windmill 193, Paradev 186, agent-orchestrator 173, kandev 119, SWE-agent 101, herdr 91, vibe-kanban 69, LoopForge 29, kanzo 26, claude-squad 22, cline/kanban 19, crystal 15, sculptor 12.
- cline/kanban: last push 2026-11-13, labelled a research preview in the original study. herdr: last push 2026-12-05, despite 57k stars. — GitHub API

### Inferences
- Healthy: OpenHands, Goose (moved to the `aaif-goose` org, which suggests foundation governance), Paseo, agent-orchestrator, Paradev, kandev, LangGraph, Mastra, windmill.
- Medium risk:
  - LoopForge: corporate but young (Jul 2026), 29 contributors.
  - Paperclip: huge stars, unknown governance.
  - herdr: no push in about 4 weeks.
  - cline/kanban: about 7 weeks without a push, side project of Cline.
- High risk:
  - kanzo: 2 months old, essentially solo.
  - claude-squad: small team, AGPL.
  - Sculptor: 293 stars.
  - Vibe Kanban: community-only.
  - Crystal: dormant.
  - Terragon and Conductor: dead or winding down.
- The pattern matters for the planned project. Two of the best-known products in this category (Vibe Kanban, Conductor) died in 2026 despite traction and funding. This supports the "replaceable adapters, truth in Git" strategy from the study.
- Star counts in this category look inflated. Paperclip (126k) and t3code (119k) were both created in Feb–Mar 2026. Use contributors and push cadence, not stars, as the health signal.
- License watch:
  - AGPL-3.0: kandev, kanzo, claude-squad. Fine to self-host unmodified, but a problem to embed in a commercial SaaS.
  - NOASSERTION, actually permissive: Paseo (Apache-2.0), LoopForge (MIT).
  - NOASSERTION, still to verify: SoduWork, cmux, windmill, Mastra.

### Gaps
- No primary funding sources for Orchestrator.inc, Paradev, kandev or Paseo.
- Contributor counts for Paperclip, t3code, omnigent, SoduWork and openrig were not retrieved because of the API rate limit.
- Windmill and Mastra license details were not re-verified in this session. From memory, both are mixed licenses (OSS core plus enterprise-licensed directories). Check the LICENSE files.
- The OpenHands/micro1 claim needs an official confirmation.
- The original study lists vibe-kanban's last update as 2026-12-05. That matches `pushed_at`. I did not check whether recent commits are meaningful or only maintenance.

## Which have a real plugin/adapter architecture that a new tool could learn from?

### Takeaway
Five adapter designs are worth studying:
1. **kandev**: ACP-based agent adapters, executor profiles (local/Docker/K8s/SSH/cloud), a plugin marketplace, portable workflow YAML.
2. **agent-orchestrator**: 45 agent adapters with a capability matrix (worker/chat/reviewer), documented architecture and contracts.
3. **Paseo**: plugins that add UI, change agent behavior or add providers, installable from a registry or Git.
4. **Paperclip**: "heartbeat" adapter contract, so any process or HTTP endpoint can be an agent.
5. **omnigent**: pluggable sandbox providers and policies.

Agent Client Protocol (ACP) is emerging as the de facto standard for wrapping agent CLIs.

### Cited Findings
- kandev: "Most structured agent integrations communicate via ACP (Agent Client Protocol)". Agents ship as packages such as `@agentclientprotocol/claude-agent-acp` and `codex-acp`. "Bring your own TUI agents" runs any CLI in a PTY as a fallback. Its plugin marketplace has install, update, enable, disable and configure, with a Bitbucket plugin as an example. External MCP lets other tools manage kandev. — [kandev README](https://github.com/kdlbs/kandev)
- agent-orchestrator: "ships adapters for the 45 agents… Worker, Chat, and reviewer support differ by agent". The docs include `architecture.md` (lifecycle, persistence, CDC, status derivation, daemon boundaries) and machine-readable contracts. — [agent-orchestrator README](https://github.com/OrchestratorInc/agent-orchestrator)
- Paseo plugins can add UI (screens, panels, slash commands, themes), change agent behavior (config, env, MCP servers, answering permission requests, follow-ups when a turn ends) and add providers. They install with `paseo plugin add owner/slug`, from Git, or from a local directory. Automation goes through the CLI, a TypeScript SDK and an MCP server. — [paseo README](https://github.com/getpaseo/paseo)
- Paperclip: "If it can receive a heartbeat, it's hired… Custom processes, HTTP endpoints, and external adapter packages extend the roster." — [Paperclip README](https://github.com/paperclipai/paperclip), [adapter docs](https://docs.paperclip.ing/reference/adapters/overview/)
- omnigent: a common orchestration layer over Claude Code, Codex, Cursor, OpenCode, Goose and others. Sandbox providers: modal, daytona, blaxel, boxlite, microsandbox, cwsandbox, e2b, openshell, kubernetes. Policies can pause a run for approval. — [omnigent README](https://github.com/omnigent-ai/omnigent)
- LoopForge treats agent CLIs as "executors" and GitHub, Skills and MCP as "tools". — [LoopForge README](https://github.com/Tencent/LoopForge)
- herdr has a plugin marketplace for panes and workflows. — [herdr README](https://github.com/herdrdev/herdr)
- SoduWork turns a successful chat into a reviewed, revocable plugin granted to teams. — [SoduWork README](https://github.com/mdiri-ai/SoduWork)

### Inferences
- For the planned kernel, three adapter slots look validated by the market:
  1. **Agent adapter**: ACP first, PTY passthrough as fallback.
  2. **Executor/sandbox adapter**: local, worktree, Docker, SSH, K8s, cloud sandbox.
  3. **Tracker/board adapter**: GitHub, GitLab, Jira, Linear, as in kandev.
- No project has a **spec adapter** or a **category router** slot. These two would be new.
- Making the kernel an ACP client and an MCP server, as kandev and Paseo do, would let existing orchestrators sit on top of it or below it. That fits the "easily replaceable" goal.
- DeepSeek support: LoopForge and SoduWork both name "DeepSeek Harness" as an executor. agent-orchestrator was cited for DeepSeek in the original study. I did not re-verify that in the README excerpt I read.

### Gaps
- I did not read the actual plugin API docs (paseo.sh/docs/plugins, docs.orchestrator.inc/plugins/agents, docs.paperclip.ing adapters). The descriptions above come from READMEs only.
- Multi-user support was not systematically verified. Explicit team or multi-user claims appear for LoopForge, SoduWork, Paperclip (RBAC/SSO), kanzo ("sharable") and kandev (shared instances). Vibe Kanban needs a self-hosted server for team sharing. Paseo, agent-orchestrator, Paradev, claude-squad and cline/kanban look single-user.
- Mastra and LangGraph are general agent frameworks. Neither orchestrates coding-agent CLIs, so they are relevant only as possible kernel building blocks. They were not analyzed further.
