# Exhaustive Market Study: AI-Automated Multi-Repo Development & Agent Orchestration

**Date:** December 31, 2026  
**Scope:** Commercial autonomous coding agents, open-source agent orchestrators and "agent kanbans," spec-driven development (SDD) tools, agent-capable project boards, empirical market gaps, open-source business models and licensing/ToS traps, open adapter standards, and 2025–2026 industry risks.  
**Context:** Strategic market and architectural study for an open-source-first, self-hostable SaaS platform built around an extensible kernel (task model + replaceable adapters across four layers), strict human-in-the-loop governance, multi-repo portfolio management, multi-user readiness, and extensibility beyond code (e.g., KDP book publishing, video production, operations).

> **Verification & Methodology Note:** All star counts, licenses, corporate M&A events, product sunsets, pricing tiers, protocol versions, and survey metrics were web-verified as of **December 31, 2026**, and reconciled against the preliminary GitHub API audit recorded on December 28, 2026 in [`automatisation-dev-etude-outils-2026-12-28.md`](../automatisation-dev-etude-outils-2026-12-28.md). Private-company ARR figures derived from third-party trackers are explicitly marked as estimates, and unverified details are flagged as `[Not publicly verified]`.

---

## Executive Summary

By late December 2026, the AI software development market has exited its "vibe coding" experimentation phase and entered a brutal **Great Consolidation**. Three structural truths define the landscape today:

1. **No single tool covers all four required layers cleanly while remaining open-source, self-hostable, multi-repo, multi-user, and non-code extensible.**
   - **Layer 1 (Specification):** Git-native spec-driven toolkits (`github/spec-kit`, `Fission-AI/OpenSpec`, `BMAD-METHOD v7`, `obra/superpowers`, `gastownhall/beads`) achieved massive adoption (27k–346k★), but they deliberately stop short of multi-user project boards and heterogeneous execution fleets.
   - **Layer 2 (Human Board):** Commercial boards (`Linear`, `GitHub Projects`, `Jira/Rovo`) either refuse self-hosting or sunsetted it (`Jira Data Center` ended new customer sales on **March 30, 2026**, with hard EOL on **March 28, 2029**). Only **`Plane`** (AGPL-3.0 CE + EE) and **`Huly`** (EPL-2.0) offer mature, self-hostable, agent-ready multi-user boards.
   - **Layer 3 (Orchestration & Agent Kanbans):** The 2026 explosion of local "agent kanbans" (`Vibe Kanban`, `Paradev`, `Paseo`, `Agent Orchestrator`, `Kandev`, `Kanzo`, `Emdash`, `Herdr`) proved solo developer demand for parallel worktree orchestration—but also exposed severe fragility. Most are **single-user, code-only, and spec-blind**, and pioneers suffered rapid casualties (`BloopAI/Vibe Kanban` shut down commercial ops April 10, 2026; `Conductor` was acquired by Meta November 4, 2026 and wound down). Meanwhile, `Paperclip` (~125k★, MIT), `Tencent/LoopForge` (~7.2k★, MIT), and `Windmill` (~19.2k★, AGPL-3.0) point toward multi-user, multi-category orchestration, yet none natively couples Git-based specs to a swappable 4-layer kernel.
   - **Layer 4 (Execution Agents):** Open-source execution harnesses (`OpenCode` 230k+★, `Pi` 130k★ / `OpenClaw` 340k+★, `OpenHands` 95k★, `Cline` 72k★, `Goose` 58k★) have commoditized the inner coding loop—making Layer 4 the easiest layer to swap, *especially* after late-2026 acquisitions (`Cline` → Replit, `OpenHands` → micro1, `Kilo Code` → Anaconda, `Continue.dev` → Cursor).

2. **The #1 market bottleneck is no longer code generation—it is human verification, control, and multi-repo/non-code coordination.**
   - According to **GitHub Octoverse 2026**, over **40% of formal pull requests** in September 2026 were initiated by AI agents (up from 17% in March 2026). Yet **LinearB's 2026 benchmark** (8.1M PRs) reveals AI PRs wait **4.6×–5.3× longer** for review and only **32.7% merge within 30 days** (vs. 84.5% for human PRs). **Stack Overflow's 2026 survey** (>30k developers) finds only **6.6%** trust AI for important work decisions, while **48.0%** trust it *only when easily verifiable*. **Anthropic's 2026 Agentic Coding Trends Report** confirms a stark "Delegation Gap": AI touches ~60% of tasks, but humans can fully delegate only **0%–20%**.

3. **The 2026 Consolidation & ToS Crackdowns validate an open, replaceable-adapter architecture.**
   - Between mid-2025 and December 2026, almost every standalone commercial or VC-backed agent brand was acquired, rebranded, or sunset: **Cursor** → SpaceX ($60B all-stock, Aug 2026) → **Grok Build** (Nov 30, 2026); **Windsurf** → Cognition → **Devin Desktop** (Jun 2, 2026); **Google Jules** → shutting down **today, Dec 31, 2026** into **Google Antigravity**; **Sourcegraph Cody** → EOL (Nov 9, 2026); **Ona (ex-Gitpod)** → OpenAI (Jun 2026); **Augment Code assets** → Harness (Oct 2026); **Conductor** → Meta (Nov 2026); **Cline** → Replit (Dec 16, 2026); **OpenHands** → micro1 (Dec 2026).
   - Simultaneously, **Anthropic's April 4, 2026 OAuth crackdown** cut off third-party harnesses piggybacking on Claude Pro/Max consumer subscriptions. Any durable platform must anchor truth in **Git-stored Markdown specs**, enforce **strict adapter boundaries** on Linux Foundation **AAIF standards** (`MCP 2026-07-28`, `A2A v1.0`, `ACP`, `AGENTS.md`, `SKILL.md`, `OTel GenAI`), and run strictly on **BYOK commercial APIs / sanctioned CLI adapters**.

---

## Architecture Reference Taxonomy (Used Throughout This Study)

Every tool evaluated in Section 1 is mapped to the project's four replaceable architectural layers:

| Layer | Name | Core Responsibility |
| :--- | :--- | :--- |
| **L1** | **Specification** | Specs, constitutions, product/architecture designs, delta specs, acceptance criteria, and AI-assisted task decomposition (living in Git). |
| **L2** | **Human Board** | Human-facing Kanban/backlog views, triage, statuses, assignment, multi-user RBAC, comments, and human validation gates. |
| **L3** | **Orchestration** | Task routing by category, queue management, isolated workspaces/worktrees/sandboxes, retries, CI feedback loops, cost caps, and HITL pause/resume. |
| **L4** | **Execution Agents** | Concrete worker runtimes executing tasks—coding CLIs/SDKs (Claude Code, Codex, OpenCode, Cline, Goose, Gemini CLI), model routers (DeepSeek/OpenRouter), and non-code workers (publishing, video, ops). |

---

## 1. Exhaustive Competitive Landscape (As of Late December 2026)

### 1.1 Commercial Autonomous Coding Agents

The commercial segment saw unprecedented capital inflows alongside aggressive vertical integration. Cognition AI scaled past **$1.4B ARR** ($78B valuation, Dec 2026), SpaceX absorbed Cursor in a **$60B all-stock deal** (rebranded **Grok Build**), Factory reached a **$5B valuation** (Sep 2026), and Poolside signed a **$6B non-exclusive licensing deal** plus $1B equity investment with Nvidia ($13B valuation, Aug 2026). Virtually all commercial leaders now cover **L3 + L4** inside proprietary clouds while treating **L1 (specs)** and **L2 (human boards)** as secondary integrations.

#### Master Comparison Matrix — Commercial Autonomous Coding Agents

| Tool | Status (Dec 2026) | Layers Covered | License | Pricing (Entry Paid) | Multi-Repo | HITL Controls | Extensibility / Non-Code | BYOM / BYOK | Self-Hosting / VPC |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Devin (Cognition)** | Active (unified w/ Windsurf) | L1*, L2*, **L3, L4** | Proprietary | Free / $20 Pro / $200 Max / $80+$40 Teams | Yes (native) | Plan approval, mid-run steer, PR review | MCP, Playbooks, API v3; ops via API | No (managed frontier + SWE-2) | Dedicated VPC + Outposts (on-prem runners) |
| **Factory (Droids)** | Active (Droid 1.0, $5B val) | L1*, **L3, L4** | Proprietary | $0 (BYOM) / $20 Pro / $100 Plus / $200 Max | Yes (native) | Autonomy tiers, destructive gates, Missions | MCP, Custom Droids, Hooks, TS/Py SDK | **Yes (full BYOM/BYOK)** | **VPC, Air-gapped, OpenCompute** |
| **GitHub Copilot & Agent HQ** | Active (GA) | L1*, **L2, L3, L4** | Proprietary | $10 Pro / $39 Pro+ / $100 Max / $19–$39 Biz-Ent | Yes (Mission Control) | Live pause/steer, draft PRs, CI, Hooks | MCP, Skills, Hooks, 3rd-party agents | Partial (IDE/CLI BYOK; cloud managed) | SaaS primary; GHES hybrid limits |
| **Google Jules** | **Shutting down Dec 31, 2026** | L3*, **L4** | Proprietary | Was $19.99 AI Pro / $99.99+ Ultra | Limited (single-repo) | Editable plan, diff/PR review | GitHub `@jules`, CLI; minimal plugins | No (Gemini only) | No (Google Cloud SaaS) |
| **Google Antigravity** | Active (replaces Jules) | L1*, **L2, L3, L4** | Proprietary | $19.99 AI Pro / Ultra / Team-Ent | Yes (Projects/worktrees) | Artifact review, HITL swarm gates | MCP, Skills, Plugins, Browser/Image | No official BYOK (bundled Gemini+Claude) | Local client + Google Cloud/GKE Ent |
| **OpenAI Codex** | Active (Cloud/CLI/App) | L1*, L2*, **L3, L4** | CLI: **Apache-2.0**; Cloud/App: Prop. | $8 Go / $20 Plus / $100–$500 Pro / API | Partial (App/Cloud multi-project) | OS sandbox, approval policies, visual diffs | MCP, Skills, `AGENTS.md`, Hooks | Partial (CLI `--oss`/Bedrock) | Cloud SaaS; CLI self-hostable + Ona VPC |
| **Cursor → Grok Build** | Rebranded Nov 30, 2026 (SpaceX) | L1*, L2*, **L3, L4** | Proprietary | $8 Plus / $30 Prem / $100 Super / $200 Ultra | Yes (Cloud Agents) | Video/screenshot verify, Bugbot, PRs | MCP, `.mdc` rules, Skills, Hooks, Automations | Partial (3rd-party APIs on Prem+) | SaaS primary (no full air-gap) |
| **Claude Code (+ Cowork)** | Active (CLI/Cloud/SDK) | L1*, **L3, L4** | Proprietary (MCP OSS) | $20 Pro / $100 Max / $200 Ultra / API | Partial (worktrees/Agent Teams) | **Strong:** Plan Mode, Checkpoints, Hooks | **Best-in-class:** MCP, Skills, Hooks, SDK; **Cowork (non-code)** | Claude models only; BYO Bedrock/Vertex/Foundry | CLI/SDK in local/VPC; Cloud is SaaS |
| **Amp** (ex-Sourcegraph) | Active (spun out Dec 2025) | L2*, **L3, L4** | Proprietary | $0 (BYOM) / $20 Megawatt / $200 Gigawatt | Yes (Librarian/subagents) | Live Portal previews, Hooks, Ship gate | MCP inside Skills (JIT), Hooks; code-centric | **Yes (0% markup BYOM/BYOS)** | Unlimited self-hosted Orbs/Runners |
| **Augment Code** | Active (key assets → Harness Oct 2026) | L1*, **L3, L4** | Proprietary | $20 Indie / $50 Pro / $20–$100 Team + credits | Yes (Context Engine) | Guardrailed review, Remote Agent PRs | MCP (exposes index), CLI, CI hooks | No public BYOM | SaaS (CMEK/residency); no full on-prem |
| **AWS Kiro (& Q Dev)** | Active (Q Dev EOL Apr 2027) | **L1 (Spec-first)**, **L3, L4** | Proprietary | Free / $20 Pro / $40–$200 / $20 Team | Yes (Autonomous Agent) | **Spec-first:** EARS reqs → design → tasks | MCP, Steering files, Agent Hooks | Partial (Amazon Bedrock routing) | AWS SaaS/Bedrock (no air-gap) |
| **Windsurf → Devin Desktop** | Rebranded Jun 2, 2026 | L1*, L2*, **L3, L4** | Proprietary | Unified into Devin ($20 Pro / $200 Max) | Yes (Devin stack) | Inline diffs, local↔cloud handoff | Unified w/ Devin MCP/Playbooks | Very limited | Local desktop + Devin VPC/Outposts |
| **Replit Agent (Agent 4)** | Active ($9B val, $400–500M+ ARR) | L1*, **L3, L4** | Proprietary | Free / $20 Core / $100 Pro / Ent (effort billing) | Partial (Enterprise) | **Full-stack Checkpoints (files+DB)**, Design Canvas | Bi-directional MCP; **strong non-technical UX** | Enterprise configurable | SaaS + Enterprise BYOC/single-tenant |
| **Warp Oz & Factories** | Active (2026) | **L3, L4** | OSS Oz / Prop. Cloud | $0 Start / $250/mo Scale + ~$3–$3.50/agent-hr | Yes (`factory.yaml`) | Pipeline reviews, PR gates | `factory.yaml`, MCP, scheduled cloud runs | **Yes (BYOK, Bedrock, Vertex)** | Enterprise VPC / on-prem workers |
| **Ona (ex-Gitpod)** | Active (OpenAI acq. Jun 2026) | **L3, L4** | Proprietary (Ent-only) | Enterprise custom (public cloud shut Oct 31, 2026) | Yes (fleet-scale) | VPC policy controls, audit logs | Dev Containers, MCP, Codex integration | Yes (BYOM + Codex) | **VPC-native** (AWS/GCP microVMs) |
| **Cosine (Lumen/Genie)** | Active (2026) | **L3, L4** | Proprietary | ~$19 Starter / $199 Team / $999+ Ent (credits) | Yes (Swarm/Cloud) | CI repair loops, PR review | Multi-model picker, CLI/Cloud/Desktop | Yes (multi-model + Lumen) | SaaS + **Private & Air-gapped Ent** |
| **Poolside AI** | Active ($13B val, Nvidia deal) | **L3, L4** | Proprietary + open-wt Laguna | Custom Enterprise / AWS Bedrock | Yes (enterprise) | Enterprise governance, fine-tuning | Custom enterprise SDLC pipelines | Proprietary + open-weight Laguna | **On-prem, VPC, Air-gapped, IL5** |

*\*Partial coverage of that layer.*

#### Detailed 10-Dimension Profiles — Commercial Autonomous Coding Agents

##### 1. Devin (Cognition AI) & Devin Desktop (formerly Windsurf)
- **What it does:** Unified autonomous engineering platform spanning **Devin Cloud** (long-running cloud Devboxes), **Devin Desktop** (formerly the Windsurf IDE, rebranded via OTA update on June 2, 2026 with legacy Cascade retired September 8, 2026 in favor of **Devin Local**), **Devin CLI**, and **Devin Review / Bots** (async PR reviews, security/bug-to-fix pipelines).
- **Layers covered:** L1 partial (Interactive Planning, Devin Wiki, Playbooks), L2 partial (session queue & Slack/Jira/Linear dispatch), **L3 (Orchestration)**, **L4 (Execution)**.
- **License:** Proprietary commercial.
- **Maturity:** Devin launched March 2024; Devin 2.0 April 2025; acquired Windsurf July 14, 2025 (~$82M ARR); Devin v3 / SWE-2.1 in 2026. Scaled from $492M ARR ($25B val, May 2026) → ~$900M ARR ($48B val, Sep 2026) → **>$1.4B ARR run-rate and $78B valuation** (Dec 2026). Enterprise deployments include Citi (14,000 engineers), GE Aerospace, and the U.S. Navy.
- **Pricing:** Free ($0, unlimited Tab edits + light agent quota), Pro ($20/mo), Max ($200/mo), Teams ($80/mo base + $40/seat), Enterprise (custom pooled **ACUs**).
- **Multi-repo support:** Native—indexes, plans, and commits across interdependent microservices simultaneously.
- **HITL controls:** Upfront interactive plan review, live session steering, approval gates for secrets/deployments, draft PR review, v3 Service User audit attribution.
- **Extensibility / plugin model:** Official Devin MCP server (`mcp.devin.ai`), reusable Playbooks/SOPs, REST API v3, Slack/Jira/Linear/GitHub triggers. Non-code automation is possible via headless API webhooks but secondary.
- **BYOM / BYOK:** No arbitrary BYOM for Devin Cloud (runs Cognition-managed frontier + proprietary SWE-2 models; Desktop allows linking a personal ChatGPT plan).
- **Self-hosting:** Enterprise **Dedicated VPC** (AWS PrivateLink/VPN) plus **Devin Outposts** (on-prem/local execution sandboxes and private GPU clusters).

##### 2. Factory (Factory.com — Droids)
- **What it does:** Model-agnostic autonomous engineering platform built around **Droids** across CLI, macOS/Windows desktop, web, TypeScript/Python SDK, and CI/issue-tracker triggers.
- **Layers covered:** L1 partial (Missions milestones & Markdown specs), **L3 (Coordinator + scoped sub-agent Missions, Factory Router)**, **L4 (local CLI, cloud "Droid Computers," OpenCompute sandboxes)**.
- **License:** Proprietary B2B SaaS (publicly consumable SDKs).
- **Maturity:** Founded 2023; Factory 2.0 (Apr 2026); **Droid 1.0 Engine** (Oct 29, 2026). Raised >$400M total, reaching **$5B valuation** in Sept 2026 ($200M round led by Blackstone/Khosla/Sequoia). ARR `[Not publicly verified]`.
- **Pricing:** **Free ($0, full BYOM/BYOK)**, Pro ($20/user/mo), Plus ($100/user/mo with persistent cloud Droid Computers), Max ($200/user/mo), Teams ($60 base + $40/user/mo), Business/Enterprise (custom).
- **Multi-repo support:** Native cross-service context and coordinated multi-repo changes.
- **HITL controls:** Configurable autonomy tiers, mandatory confirmation gates for destructive/prod actions, Mission milestone reviews, mid-session steering.
- **Extensibility / plugin model:** Full MCP, Markdown-defined Custom Droids/Skills with scoped tool permissions, pre/post-call middleware Hooks, TS/Python SDK. Non-code tasks extensible via MCP/Custom Droids (SDLC-first).
- **BYOM / BYOK:** **First-class.** Mid-session `/model` switching across Anthropic, OpenAI, Google, OpenRouter, Vercel AI Gateway, local/open-weight endpoints; $0 tier supports pure BYOM.
- **Self-hosting:** **Enterprise Airgap** (zero internet, customer-hosted models) and **OpenCompute** (self-hosted K8s/EC2/microVM/on-prem sandbox fleets over outbound TLS gRPC).

##### 3. GitHub Copilot Coding Agent & Agent HQ (Mission Control)
- **What it does:** GitHub's native multi-agent control plane (**Agent HQ**, announced Oct 28, 2025) and unified command UI (**Mission Control**) across GitHub.com, VS Code, CLI, and mobile. Assigns issues to the native **Copilot Coding Agent** as well as third-party agents (**Claude Code, OpenAI Codex**) running in ephemeral GitHub Actions containers.
- **Layers covered:** L1 partial (`AGENTS.md`, `.github/copilot/`, Skills), **L2 (GitHub Issues/Projects + Mission Control)**, **L3 (Agent HQ multi-agent routing & governance)**, **L4 (Actions cloud containers, VS Code, CLI)**.
- **License:** Proprietary (Microsoft/GitHub).
- **Maturity:** Industry-wide default control plane; transitioned in 2026 to metered **GitHub AI Credits** (`1 credit = $0.01 USD`). Standalone Agent HQ ARR `[Not publicly verified]`.
- **Pricing:** Free ($0), Pro ($10/mo), Pro+ ($39/mo), Max ($100/mo), Business ($19/user/mo), Enterprise ($39/user/mo) + PAYG AI Credit overages and Actions minutes.
- **Multi-repo support:** Mission Control dispatches parallel tasks across multiple repos with org-level shared instructions; individual coding agent containers remain largely repo-scoped.
- **HITL controls:** Real-time session log/diff inspection with live pause/steer/restart (strongest on native Copilot), draft PRs, mandatory CI/branch protection, deterministic Hooks.
- **Extensibility / plugin model:** Native MCP, `.github/skills/`, `.github/hooks/*.json` deterministic lifecycle scripts, pluggable third-party coding agents. Weak for non-code workflows outside GitHub repos.
- **BYOM / BYOK:** Partial—IDE/CLI/Org tiers support BYOK (Anthropic, OpenAI, Microsoft Foundry, xAI) for interactive modes; cloud Agent HQ relies on GitHub-managed credits/routing.
- **Self-hosting:** SaaS-primary. GitHub Enterprise Server (GHES) self-hosts repos and supports self-hosted Actions runners/local MCP, but cloud Coding Agent / full Agent HQ parity remains anchored in GitHub Enterprise Cloud.

##### 4. Google Jules *(Retiring Dec 31, 2026)* & Google Antigravity
- **Google Jules:** Launched GA Aug 2025 as Google Labs' asynchronous GitHub coding agent running in isolated Google Cloud VMs (Free 15 tasks/day; AI Pro $19.99/mo; AI Ultra $99.99–$124.99+/mo; L3-basic + L4; single-repo focus; Gemini-only; no self-hosting). Announced wind-down **October 29, 2026**, entered read-only **November 11, 2026**, and **permanently shuts down December 31, 2026**, consolidating into **Google Antigravity**.
- **Google Antigravity:** Google's unified agent-first development platform (Desktop App, `agy` CLI, VS Code/JetBrains/Zed/Xcode extensions) covering **L1 (partial plans), L2 (Projects/Swarm board), L3 (`/swarm`, `/teamwork`, dynamic subagents), and L4 (local, Git worktrees, Google Cloud/GKE sandboxes)**. Proprietary; priced via Google AI Pro ($19.99/mo), Ultra, and Workspace/Enterprise plans; supports multi-repo workspaces, HITL artifact/plan approvals, MCP, Agent Skills, plugins, and browser/image subagents; bundles Gemini + Claude models (no official arbitrary BYOK); local client + Google Cloud/GKE Enterprise deployment.

##### 5. OpenAI Codex (Cloud, CLI & Desktop App)
- **What it does:** Multi-surface coding agent ecosystem spanning **Codex CLI** (Rust), **Codex Desktop App** (visual multi-thread command center), **Codex Cloud** (persistent cloud sandboxes), IDE/iOS/Slack/GitHub PR reviewers. Scaled past **5 million weekly active users** in 2026, prompting OpenAI's **June 2026 acquisition of Ona (ex-Gitpod)** for enterprise VPC runners.
- **Layers covered:** L1 partial (`AGENTS.md`), L2 partial (Desktop multi-thread view), **L3 (parallel threads & cloud delegation)**, **L4 (OS-sandboxed local + cloud containers)**.
- **License:** Hybrid—**Codex CLI is Apache-2.0**; Cloud, Desktop App, and models (GPT-6 series in late 2026) are proprietary.
- **Maturity:** Very high (OpenAI flagship dev product; standalone Codex ARR `[Not publicly verified]`).
- **Pricing:** Free ($0), Go ($8/mo), Plus ($20/mo), Pro ($100/$200/$500/mo), Business ($20–$25/user/mo), Enterprise (custom), or separate API token billing.
- **Multi-repo support:** Partial—Desktop App and Cloud orchestrate multi-project threads; local CLI is single-directory unless wrapped.
- **HITL controls:** Configurable OS sandbox + approval gates for destructive commands, visual Desktop diff review, mid-run steering, PR gates.
- **Extensibility / plugin model:** Native MCP, `AGENTS.md`, portable Skills, lifecycle Hooks. Code/DevOps focused; non-code via MCP.
- **BYOM / BYOK:** Partial—Codex CLI supports `--oss` local models (Ollama/LM Studio) and Bedrock; Cloud/App ties to OpenAI models.
- **Self-hosting:** Cloud is OpenAI SaaS; Apache-2.0 CLI is self-hostable in VPCs (e.g., Coder/EKS), supplemented by acquired **Ona** VPC microVMs for enterprise.

##### 6. Cursor → Grok Build (Anysphere / Acquired by SpaceX)
- **What it does:** Breakout AI IDE with parallel **Cloud Agents** (Linux VMs with pre-warmed Builds and visual Computer Use/video verification), event-driven **Automations** (GitHub/Slack/Linear/Jira `@Build` webhooks), and **Bugbot** PR review. Acquired by **SpaceX on August 14, 2026** in a **$60B all-stock deal** (after hitting $1B ARR / $29.3B val in Nov 2025) and formally rebranded **Grok Build** on **November 30, 2026**.
- **Layers covered:** L1 partial (`.cursor/rules/*.mdc`), L2 partial (Agents Window), **L3 (Automations, Bugbot, parallel Cloud Agents)**, **L4 (local IDE/TUI + Cloud VMs)**.
- **License:** Proprietary (VS Code fork + proprietary agent/cloud stack).
- **Maturity:** Multi-billion ARR scale prior to rebrand; exact post-rebrand Dec 2026 ARR `[Not publicly verified]`.
- **Pricing (The X Subscription):** Free ($0), Plus ($8/mo — Grok/Composer only, no Cloud Agents/Bugbot/3rd-party models), **Premium ($30/mo — unlocks Cloud Agents, Automations, Bugbot, 3rd-party API models at list price)**, Super ($100/mo), Ultra ($200/mo), Teams/Enterprise (~$30+/user/mo).
- **Multi-repo support:** Yes—Cloud Agents and Automations coordinate multi-repo PRs.
- **HITL controls:** Local edit/command approvals; cloud agents attach video/screenshot verification proofs, CI checks, and Bugbot inline review fixes.
- **Extensibility / plugin model:** Native MCP, scoped `.mdc` rules, portable `SKILL.md` Skills, deterministic Hooks, webhook Automations. Primarily code-focused.
- **BYOM / BYOK:** Tier-gated—Claude, GPT, and Gemini available on Premium+ via credits; arbitrary local/private BYOM is constrained.
- **Self-hosting:** SaaS-primary (SOC 2 Type II; SpaceXAI inference subprocessors); no verified full air-gapped self-hosting.

##### 7. Claude Code & Claude Cowork (Anthropic)
- **What it does:** Anthropic's dominant CLI/agentic runtime (ranked **#1 at 39% professional adoption** in JetBrains' mid-2026 survey) spanning local CLI (`claude`), IDE integrations, Cloud/Web sandboxes, **Remote Control** (desktop/web/mobile handoff), **GitHub Actions** (`anthropics/claude-code-action`), Python/TS **Agent SDK**, and **Agent Teams**. Companion product **Claude Cowork** runs the same agent loop for **non-code knowledge work** (ops, legal, HR, marketing, Google Workspace/M365).
- **Layers covered:** L1 partial-to-strong (read-only **Plan Mode**, `CLAUDE.md`), **L3 (Agent Teams, Subagents, Agent SDK, Actions)**, **L4 (CLI, Cloud/Web, Actions runners, Cowork)**.
- **License:** Proprietary (MCP and `agentskills.io` donated to Linux Foundation AAIF).
- **Maturity:** Launched Feb 2025; core driver of Anthropic's tens-of-billions ARR in 2026 (standalone Claude Code ARR `[Not publicly verified]`).
- **Pricing:** Pro ($20/mo), Max ($100/mo + $100 Console API credits), Ultra ($200/mo + $200 API credits), Team/Enterprise, or direct PAYG API / Bedrock / Vertex / Foundry.
- **Multi-repo support:** Pattern-based via parallel Git worktrees, isolated Subagents/Agent Teams, or Agent SDK pipelines.
- **HITL controls:** **Industry benchmark**—read-only Plan Mode, **Checkpoints** (fork + file rollback), granular permission prompts, deterministic Hooks blocking unsafe commands, Remote Control handoffs.
- **Extensibility / plugin model:** **Industry-leading**—native MCP, auto-discovered `SKILL.md` Skills, lifecycle Hooks (`PreToolUse`, `PostToolUse`, `Stop`), custom Subagents, Agent SDK, and **native non-code support via Claude Cowork**.
- **BYOM / BYOK:** Claude models only; supports BYO Cloud/API via Anthropic Console, AWS Bedrock, Google Vertex AI, and Microsoft Foundry. *(Note: Consumer Pro/Max OAuth tokens are strictly banned in third-party harnesses since April 4, 2026—see Section 3.4.)*
- **Self-hosting:** Cloud/Web is Anthropic SaaS; CLI, GitHub Actions, and Agent SDK run locally or in private customer VPCs backed by Bedrock/Vertex/Foundry.

##### 8. Amp (Amp Frontier Corp. — Spun out from Sourcegraph)
- **What it does:** Long-horizon autonomous coding agent incubated at Sourcegraph (May 2025) and spun out as **Amp Frontier Corporation** on **December 2, 2025** (while Sourcegraph Cody entered full EOL Nov 9, 2026 → final shutdown Jan 31, 2027). Runs in cloud VMs (**Orbs**) or unlimited free self-hosted **Runners**, with live preview **Portals** and multiplayer **Spaces**.
- **Layers covered:** L2 partial (multiplayer Spaces + Linear/GitHub sync), **L3 (multi-model routing, Librarian retrieval subagents)**, **L4 (Orbs, Runners, Portals, explicit Ship gate)**.
- **License:** Proprietary commercial (`ampcode.com/terms`).
- **Maturity:** Independent growth-stage company led by Quinn Slack, Beyang Liu, Thorsten Ball; exact ARR/valuation `[Not publicly verified]`.
- **Pricing:** **Hobby ($0 — 0% markup BYOM/BYOS + unlimited self-hosted Runners)**, Megawatt ($20/mo, 45k hosted orb mins + custom Portals), Gigawatt ($200/mo), Teams/Enterprise (custom).
- **Multi-repo support:** Yes—Librarian subagent retrieval; pairs with Sourcegraph Deep Search MCP for 100+ repo graphs.
- **HITL controls:** Live Portal previews, deterministic Hooks, explicit **Ship** validation gate (tests + rebase + PR).
- **Extensibility / plugin model:** Innovative **JIT MCP servers nested inside `SKILL.md` Skills** (preventing context bloat) + Hooks; code-centric.
- **BYOM / BYOK:** **Best-in-class**—0% markup on direct API keys or existing model subscriptions, multi-model routing.
- **Self-hosting:** Unlimited self-hosted Orbs/Runners on customer hardware; fully air-gapped control plane `[Not publicly verified]`.

##### 9. Augment Code *(Select Assets Acquired by Harness, Oct 2026)*
- **What it does:** Enterprise coding platform built on a deep semantic **Context Engine** (indexing hundreds of thousands of files), IDE plugins, **Auggie CLI**, **Remote Agents** (10–20+ parallel cloud sandboxes), and **Cosmos** spec-to-verification workflows. **Note:** On **October 8, 2026**, **Harness acquired Augment Code's Cosmos, Auggie CLI, Code Context Engine, and engineering team** to fuse code generation with production delivery telemetry.
- **Layers covered:** L1 partial (Cosmos specs), **L3 (Remote Agents)**, **L4 (cloud sandboxes, IDE, CLI)**.
- **License:** Proprietary B2B SaaS.
- **Maturity:** Raised $252M at $977M valuation prior to Harness's Oct 2026 asset acquisition; late-2026 standalone ARR `[Not publicly verified]`.
- **Pricing:** Indie (~$20/mo), Pro (~$50/mo), Team ($20–$100/mo base + pooled credits; PAYG overages at provider list + ~40% service fee), Enterprise (custom).
- **Multi-repo support:** Core strength—cross-repo live semantic indexing and `AGENTS.md` targeting.
- **HITL controls:** Guardrailed verification for architecture/critical paths and PR merges.
- **Extensibility / plugin model:** Native MCP (also exposes its Context Engine to external agents), CLI, CI hooks; code-focused.
- **BYOM / BYOK:** No public BYOM (managed frontier models).
- **Self-hosting:** Managed cloud with CMEK and data residency; no full on-prem SaaS deployment.

##### 10. AWS Kiro (& Amazon Q Developer EOL)
- **What it does:** AWS's **spec-driven** IDE (VS Code fork), CLI, web sandbox (`app.kiro.dev`), and mobile app succeeding **Amazon Q Developer** (legacy Q Dev IDE plugins reach **EOL April 30, 2027**). Enforces structured **Spec-to-Code** workflows in `.kiro/specs/` (`requirements.md` using formal **EARS notation**, `design.md`, and `tasks.md`), paired with **Kiro Autonomous Agent** for async multi-repo cloud PRs.
- **Layers covered:** **L1 (Core strength: EARS Specs & Design)**, L2 partial (in-repo tasks + GitHub Issues), **L3 (Kiro Autonomous Agent, Kiro Crew, subagents)**, **L4 (IDE, CLI, cloud sandboxes)**.
- **License:** Proprietary (AWS; IDE on Code OSS).
- **Maturity:** Mature GA AWS first-party product; standalone ARR `[Not publicly verified]`.
- **Pricing:** Free (50 cr/mo), Pro ($20/mo, 1k cr), Pro+ ($40/mo, 2k cr), Pro Max ($100/mo, 5k cr), Power ($200/mo, 10k cr), Team/Enterprise (~$20/seat/mo pooled + ~$0.04/cr overage).
- **Multi-repo support:** Yes—multi-root IDE workspaces and cross-repo Autonomous Agent upgrades/migrations.
- **HITL controls:** Strong upfront spec/design/task review gates, `.kiro/steering/` rules, event-driven Agent Hooks, PR review memory.
- **Extensibility / plugin model:** VS Code extensions, MCP (`.kiro/settings/mcp.json` + Bedrock KB), Steering Files, Agent Hooks; engineering-focused.
- **BYOM / BYOK:** Partial/AWS-locked—routes through Amazon Bedrock across curated models; direct non-AWS BYOK is constrained.
- **Self-hosting:** No air-gapped self-hosting (coupled to AWS Cloud/Bedrock).

##### 11. Replit Agent (Agent 3 → Agent 4)
- **What it does:** Browser-native autonomous app builder and cloud runtime for both engineers and non-technical builders. **Agent 3** (late 2025) introduced 200-minute continuous autonomous self-testing runs; **Agent 4** (early 2026) added a visual **Design Canvas** and **Parallel Agents** (concurrent frontend/backend/auth subagents with conflict resolution). Acquired **Cline** on **December 16, 2026** (~$110M) to add local/on-prem enterprise reach.
- **Layers covered:** L1 partial-to-strong (Design Canvas + build plans), **L3 (Parallel Agents, up to 10 concurrent tasks)**, **L4 (cloud containers, integrated Postgres, browser testing, hosting)**.
- **License:** Proprietary SaaS.
- **Maturity:** Raised $400M Series D at **$9B valuation** (Mar 2026; ~$875M–$920M total); scaled to an estimated **$400M–$500M+ ARR** by late 2026.
- **Pricing:** Effort-based dynamic pricing: Free Starter, Core (~$20/mo), Pro (~$100/mo), Enterprise (custom).
- **Multi-repo support:** Partial/limited (historically single-Repl; Enterprise adds broader multi-repo workflows).
- **HITL controls:** **Best-in-class full-stack Checkpoints** (1-click rollback of files, packages, chat, *and live database state*), visual Design Canvas approval.
- **Extensibility / plugin model:** Bi-directional MCP (`mcp.replit.com`), webhooks, Figma/Airtable; **strong non-code / business-user accessibility**.
- **BYOM / BYOK:** Enterprise-only configurable routing (now bolstered by Cline acquisition for local BYOK).
- **Self-hosting:** SaaS + Enterprise BYOC / single-tenant (no self-serve OSS).

##### 12. Notable 2026 Commercial Newcomers (Warp Oz, Ona, Cosine, Poolside)
- **Warp Oz & Warp Factories:** Code-defined software factory pipelines (`factory.yaml`) + **Oz** cloud agent platform and Warp CLI (**L3 + L4**). Hybrid OSS Oz / proprietary Cloud; pricing shifted to Start ($0 + usage), **Scale ($250/mo/team + ~$3–$3.50/agent-hr + tokens)**, Enterprise (custom VPC/on-prem workers). Native multi-repo, full BYOK/Bedrock/Vertex, MCP.
- **Ona (formerly Gitpod — Acquired by OpenAI, June 2026):** Enterprise **VPC-native** persistent Dev Container microVM runners (**L3 + L4**) for multi-day autonomous agent fleets (e.g., Codex). Public `Ona Cloud` shut down **October 31, 2026**; now strictly custom Enterprise VPC contracts with BYOM/BYOK and multi-repo fleet scale.
- **Cosine (Lumen / Genie):** Independent London/SF autonomous SWE platform (**L3 + L4**) evolving *Genie* into proprietary **Lumen** models (*Lumen Scout/Outpost*) alongside frontier model pickers. Credit-based pricing: Starter (~$19/mo), Team (~$199/mo), Enterprise (~$999+/mo). Multi-repo swarms, CI repair, and **private/air-gapped deployments** for finance/defense.
- **Poolside AI:** Enterprise sovereign coding foundation models (*Laguna*, proprietary + open-weight) and multi-agent SDLC (**L3 + L4**). Signed a **$6B non-exclusive licensing deal** + **$1B Nvidia investment at $13B valuation** (Aug 2026). Custom Enterprise / AWS Bedrock; built explicitly for **on-prem, VPC, air-gapped, and IL5** deployments.

---

### 1.2 Open-Source Agent Orchestrators, "Agent Kanbans" & Execution Agents

This category experienced the fastest innovation—and highest turbulence—in 2026. The developer workflow shifted decisively from single IDE chats to **"Manager-Worker" orchestration** over parallel Git worktrees and Docker/microVM sandboxes. Crucially, however, almost every viral "agent kanban" remains **solo/local-only and code-locked**, leaving a clear gap between local worktree managers and multi-user, multi-category SaaS control planes.

#### Master Comparison Matrix — Open-Source Orchestrators, Kanbans & Execution Harnesses

| Tool / Repo | Layers | License (SPDX) | Stars (Dec 2026) | 2026 Status / Backing | Pricing | Multi-Repo | HITL Controls | Extensibility / Non-Code | BYOM / DeepSeek | Self-Hosting (Solo vs. Multi-User) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Vibe Kanban** (`BloopAI/vibe-kanban`) | **L2, L3** | `Apache-2.0` | ~29k★ | **BloopAI shut down Apr 10, 2026**; community local-only | $0 (cloud gone) | Partial (worktrees) | Kanban, inline diffs, PR approval | MCP server; code-centric | Yes (wrapped CLIs) | **Local-only** (SQLite; no auth/team) |
| **Paseo** (`getpaseo/paseo`) | L2*, **L3** | `Apache-2.0` *(API: NOASSERTION)* | ~29k★ | Active cross-device daemon | $0 local; Hub $15/seat | Yes (worktrees) | Live logs/diffs via desktop/mobile | Multi-CLI; code-centric | Yes (CLIs/Ollama) | Local daemon; multi-user via hosted Hub |
| **Agent Orchestrator** (`OrchestratorInc/agent-orchestrator`) | L2*, **L3** | `Apache-2.0` | ~16.2k★ | Active (ex-ComposioHQ) | $0 local; Cloud $20–$100+/mo | Yes (multi-repo + monorepo) | Auto CI/review retries, mobile alerts | 35+ CLIs, CI webhooks; code-only | **Yes (DeepSeek cited)** | Local OSS solo; team features in Cloud |
| **Paradev** (`ParadevAI/Paradev`, ex-Superset) | **L2, L3** | `MIT` *(ex-ELv2)* | ~17.7k★ | Active | $0 local; Pro $20 / Team $60 / Ultra $200 | Yes (worktrees) | Kanban, diffs, port preview, PRs | MCP server + Skills; mostly code | Yes (BYOS/CLIs) | MIT local/infra; turnkey team in Cloud |
| **Kandev** (`kdlbs/kandev`) | **L2, L3** | `AGPL-3.0` | ~1.3k★ | Active Go single-binary | $0 | Yes | Pipeline approval gates, built-in IDE | **gRPC plugins**; moderate non-code | Yes (ACP / CLIs) | Single Go binary (team RBAC unverified) |
| **Kanzo** (`emanuele-em/kanzo`) | **L2** | `AGPL-3.0` | ~1.5k★ | Active Rust 4.3 MB binary | $0 | Yes | Human Kanban columns + MCP | **Yes (generic MCP board)** | Yes (any MCP agent) | Single binary + Git sync (**no auth/RBAC**) |
| **Cline Kanban** (`cline/kanban`) | **L2, L3** | `Apache-2.0` | ~1.4k★ | Active (Cline → Replit Dec 2026) | $0 | Partial (worktrees) | Visual board, diffs | Wraps CLI agents; code-only | Yes (BYO CLIs) | Local-only (`npx kanban`) |
| **Emdash** (`generalaction/emdash`) | L2*, **L3** | `Apache-2.0` | ~6.0–6.4k★ | Active (YC W26) | $0 desktop; Cloud paid | Yes (local + SSH) | Diff/terminal view, tracker sync | Linear/Jira/GH/Slack; code-only | Yes (BYO CLIs) | Local desktop + SSH; Cloud for teams |
| **Nimbalyst** (`nimbalyst/nimbalyst`, ex-Crystal) | **L1, L2, L3** | `MIT` | `[Unverified ★]` | Active (replaced Crystal Feb 2026) | $0 desktop; Wiki Teams ~$20/u | Yes (worktrees) | Doc/code editors, Kanban, diffs | **Moderate (Markdown/diagrams/MCP)** | Yes (BYO CLIs) | Local desktop/mobile; Cloud Wiki |
| **Conductor (Melty Labs)** | L3 | **Closed-source** | N/A | **Acquired by Meta Nov 4, 2026 — Sunsetting** | Wound down | Yes | Worktree diff view | Code-only | Was BYOS | No (Cloud shut Nov 20, 2026) |
| **Conductor (Gemini Ext.)** (`gemini-cli-extensions/conductor`) | **L1** | `Apache-2.0` | ~3.9k★ | Active SDD CLI plugin | $0 | Per-repo | Plan/spec checkpoints | Markdown spec tracks | Host CLI | Local CLI plugin only |
| **OpenAI Symphony** (`openai/symphony`) | **L3** | `Apache-2.0` | ~28.8k★ | Active Elixir/OTP preview | $0 | Yes (polls tracker) | Review-boundary proof-of-work PRs | `SPEC.md` + `WORKFLOW.md`; code/PR | Spec-agnostic (Codex ref) | **Self-hosted daemon/VM** (external L2 board) |
| **Paperclip** (`paperclipai/paperclip`) | **L2, L3** | `MIT` | ~125k★ | Viral 2026 hit | $0 | Yes (multi-project) | State gates, **hard $ budgets**, audit | **Yes (org roles: code + non-code)** | Yes (BYO agents) | **Yes (Docker + Postgres, multi-user)** |
| **Tencent/LoopForge** | L2*, **L3** | `MIT` | ~7.2k★ | Active (Tencent-backed) | $0 | **Yes (Docker)** | **Mandatory SOP approval gates** | **Yes (SOP scripts + artifacts)** | Yes (actor-scoped) | **Yes (Docker + RBAC + user accounts)** |
| **Herdr** (`herdrdev/herdr`) | **L3** | `Apache-2.0` | ~56.7k★ | Viral Rust terminal cockpit | $0 (Cloud teased) | Yes (local + SSH) | *Working/Blocked/Idle* alerts | Socket API; terminal-centric | Yes (15+ CLIs) | **Solo personal cockpit only** |
| **Gas Town** (`gastownhall/gastown`) | **L3** | `MIT` | ~19.2k★ | Active (Steve Yegge) | $0 | Yes ("Rigs" + Beads) | Multi-tier escalation to human | Beads ledger + hooks; code-heavy | Yes (BYO CLIs) | Power-user local/server daemon |
| **Claude Squad** (`smtg-ai/claude-squad`) | **L3** | `AGPL-3.0` | ~9k+★ | Active Go/tmux TUI | $0 | Single-repo worktrees | TUI diff/commit review | Arbitrary CLI in tmux; dev-only | Yes (BYO CLIs) | Local-only TUI |
| **Multiclaude** (`dlorenc/multiclaude`) | **L3** | `MIT` | ~570★ | Indie Go/tmux spawner | $0 | Single-repo | CI/CD as bouncer + PR review | Minimal | Claude-focused | Local-only CLI |
| **Windmill** (`windmill-labs/windmill`) | L2*, **L3** | `AGPL-3.0` (+ EE) | ~19.2k★ | Mature YC-backed OSS | $0 CE; Cloud ~$10+/u; EE custom | Yes (Git sync) | **Best-in-class Suspend/Approval pages** | **Best-in-class non-code (FFmpeg/KDP/APIs)** | **Yes (any API/LLM)** | **Yes (Docker/K8s, full RBAC)** |
| **OpenHands** (`OpenHands/OpenHands`) | **L3, L4** | `MIT` core / Prop. EE | ~95k★ | **Acquired by micro1 Dec 2026 (>$100M)** | $0 CE; Teams $500/mo; Ent custom | **Yes** | Risk-scored Confirmation Policies | Python/TS SDK + MCP; mostly code | **Yes (DeepSeek/local)** | **Yes (Docker/Helm, SSO/RBAC in EE)** |
| **Goose** (`aaif-goose/goose`) | L3*, **L4** | `Apache-2.0` | ~58k★ | Active (**Linux Foundation AAIF**) | $0 (100% OSS) | Yes (subagents/recipes) | 4 `GOOSE_MODE` profiles + per-tool | **Yes (general-purpose MCP + Recipes)** | **Yes (85+ providers/Ollama)** | Local app/CLI + `goosed` server |
| **OpenCode** (`anomalyco/opencode`) | L3*, **L4** | `MIT` | **230k+★** | Explosive 2026 leader (ex-SST) | $0 BYOK; Go $10–$40 / Teams $20 | Yes (worktrees) | Multi-client synced approvals | MCP, Skills, Plugins, Subagents | **Yes (DeepSeek V4, Ollama)** | Local + headless server / Docker |
| **Pi** (`earendil-works/pi`) | **L4 (+SDK)** | `MIT` | ~130k★ | Viral minimal harness (powers OpenClaw) | $0 | Via SDK | TUI or custom extension hooks | **Extension-first** (npm/Git) | **Yes (`ModelRegistry`)** | CLI / RPC / embeddable TS SDK |
| **OpenClaw** (`openclaw/openclaw`) | **L3, L4** | `MIT` | **340–400k★** | Hyper-viral personal AI OS (on Pi) | $0 | Yes | Configurable approvals | **ClawHub skills (broad non-code)** | **Yes (via Pi)** | RPi to cloud multi-agent |
| **Cline** (`cline/cline`) | **L4 (+SDK)** | `Apache-2.0` | ~72.4k★ | **Acquired by Replit Dec 16, 2026 (~$110M)** | $0 BYOK (Credits/Pass sunset Jan 2027) | Workspace-level | Step-by-step file/shell/MCP approval | MCP, rules, `@cline/sdk` headless | **Yes (DeepSeek/Ollama)** | IDE / CLI / `@cline/sdk` |
| **Kilo Code** (`Kilo-Org/kilocode`) | L3*, **L4** | `MIT` | ~28.4k★ | **Acquired by Anaconda Jul 2026** | $0 BYOK; Pass $19/mo; Teams $15/u | Workspace/cloud | Step approvals | MCP, CLI, cloud agents | **Yes (BYOK/DeepSeek)** | Local IDE/CLI + Cloud/Teams |
| **Roo Code** | L4 | `Apache-2.0` | ~24.2k★ | **Archived May 15, 2026** → Roomote | Archived | No | Was VS Code UI | Archived | Was BYOK | Archived (avoid) |
| **Aider** (`Aider-AI/aider`) | L4 | `Apache-2.0` | ~50.6k★ | **Dormant** (last commit May 22, 2026) | $0 | Single repo | Terminal diff/commit | Minimal (no native MCP) | Yes (LiteLLM) | Local CLI only |
| **Claude Code Router** (`musistudio/claude-code-router`) | L4 infra | `MIT` | ~38.7k★ | Active LLM proxy gateway | $0 | N/A (HTTP proxy) | Web UI rules/key pools | Provider transformer registry | **Core purpose (DeepSeek/Ollama)** | Local / Docker (`:3456` / `:3458`) |
| **SWE-agent / mini-swe-agent** | L4 | `MIT` | ~21k+★ | Orig. maintenance → `mini-swe-agent` | $0 | Single issue | Minimal (batch/headless) | SWE-bench research | Yes (LiteLLM) | Local + SWE-ReX Docker |

*\*Partial coverage of that layer.*

#### Key Takeaways & Deep-Dive Notes on Standout Open-Source Orchestrators

- **Vibe Kanban (`BloopAI/vibe-kanban`) — Cautionary Tale of Free-Tier Economics:** Reached ~29k★ with a clean Linear-style UI driving parallel CLI agents in Git worktrees. On **April 10, 2026**, Bloop AI shut down commercial operations after failing to convert free-tier users; cloud team boards/orgs wound down after a 30-day export window (v0.1.44). While the Apache-2.0 codebase remains usable locally (`npx vibe-kanban`), it has no commercial maintainer and no multi-user backend.
- **Paperclip (`paperclipai/paperclip`) — Breakout Multi-Category Orchestrator (~125k★, MIT):** Models heterogeneous agents (Claude Code, Codex, OpenCode, OpenClaw, Gemini CLI) as an autonomous organization with org charts, manager-subordinate delegation, periodic "heartbeats" to defeat context rot, **hard per-agent dollar/token budgets**, and a production **Docker + PostgreSQL** multi-user/multi-company deployment. Crucially, it supports **non-code roles** (content, marketing, publishing, QA) alongside engineering—making it the closest viral 2026 proof point for multi-category orchestration, though it lacks native Layer 1 Git spec-driven rigor (e.g., OpenSpec delta specs).
- **Tencent/LoopForge (~7.2k★, MIT):** One of the few genuinely **multi-user, RBAC-enabled, Docker-sandboxed** self-hosted orchestrators built around repeatable **SOP graphs ("LOOPs")** with mandatory human approval gates and mixed code + script/artifact nodes. Worth studying closely as an architectural reference for Layer 3.
- **Windmill (`windmill-labs/windmill`, ~19.2k★, AGPL-3.0 + EE):** Not a coding kanban, but **best-in-class for heterogeneous non-code + code pipelines** (FFmpeg video rendering, KDP/EPUB build & upload pipelines, social/API publishing, scheduled AI agent steps) thanks to battle-tested **Suspend & Approval pages**, Slack/email resume webhooks, full K8s/Docker RBAC, and Git sync.
- **OpenAI Symphony (`openai/symphony`, ~28.8k★, Apache-2.0):** Introduces an influential clean-room architectural pattern: a fault-tolerant **Elixir/OTP headless daemon** that polls an external Layer 2 issue tracker (Linear/GitHub/Jira), provisions isolated workspaces, runs agents per repo-local `WORKFLOW.md`, and submits proof-of-work PRs. Validates decoupling L2 (Human Board) from L3 (Orchestration).
- **OrchestratorInc/agent-orchestrator (~16.2k★, Apache-2.0, ex-ComposioHQ) & Paradev (~17.7k★, MIT, ex-Superset):** The two strongest actively maintained Apache/MIT local-first coding agent control planes. `agent-orchestrator` excels at autonomous CI/PR-review retry loops across 35+ agents (explicitly citing DeepSeek support); `Paradev` (relicensed from Elastic License 2.0 to MIT) provides a polished Kanban + diff + port-preview workspace with an MCP server. Both gate turnkey multi-user team features behind paid cloud plans.
- **Kandev (~1.3k★, AGPL-3.0) & Kanzo (~1.5k★, AGPL-3.0):** Two notable 2026 lightweight single-binary approaches—Kandev (Go + ACP + gRPC plugins + review gates) and Kanzo (4.3 MB Rust binary + embedded SQLite + generic MCP board usable for non-code tasks). Both demonstrate the appeal of zero-bloat uninstallability, though Kanzo lacks auth/RBAC and both carry AGPL-3.0 copyleft.
- **Layer 4 Commodity Runners (`OpenCode`, `Pi`, `OpenHands`, `Goose`, `Cline`, `Claude Code Router`):**
  - **OpenCode (`anomalyco/opencode`, 230k+★, MIT)** is the clear 2026 open-source coding CLI/server leader, featuring native DeepSeek V4/Ollama support, headless Docker mode, and multi-client sync.
  - **Pi (`earendil-works/pi`, 130k★, MIT)** provides the cleanest embeddable TypeScript/RPC minimal agent core (powering the 340k–400k★ **OpenClaw** personal AI OS).
  - **Goose (`aaif-goose/goose`, 58k★, Apache-2.0)** enjoys vendor-neutral **Linux Foundation AAIF** governance and excels at **general-purpose non-code MCP workflows** via shareable YAML Recipes across 85+ model providers.
  - **OpenHands (~95k★, MIT core)** offers a mature v1.0 Software Agent SDK and Kubernetes Helm charts, though its **December 2026 acquisition by micro1 (>$100M)** pivots its commercial owner toward opt-in agent trajectory data collection.
  - **Cline (~72.4k★, Apache-2.0)** offers an excellent CLI and `@cline/sdk` headless runtime, though its **December 16, 2026 acquisition by Replit (~$110M)** closed Cline Credits/ClinePass (sunsetting Jan 15, 2027) and introduces long-term roadmap dependency on Replit.
  - **Claude Code Router (`musistudio/claude-code-router`, 38.7k★, MIT)** remains a practical local/Docker HTTP model router bridging Claude Code and other CLIs to DeepSeek, OpenRouter, and Ollama.

---

### 1.3 Spec-Driven Development (SDD) Tools

In 2026, Spec-Driven Development graduated from an experimental prompting pattern into a mainstream engineering layer countering "vibe coding hangover" and context drift. The market split cleanly into three philosophies: **Spec-First** (AWS Kiro), **Spec-Anchored** (OpenSpec, GitHub Spec Kit, BMAD-METHOD, Spec Kitty, obra/superpowers), and **Spec-as-Source / Registry** (Tessl).

#### Master Comparison Matrix — Spec-Driven Development Tools

| Tool / Repo | Layers | License | Stars / Status (Dec 2026) | Latest Release | Pricing | Multi-Repo | HITL Controls | Extensibility / Plugins | BYOM | Self-Host |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Fission-AI/OpenSpec** | **L1** (+L3 light) | `MIT` | ~78k★ (Active, YC-backed) | v2.0–v2.5 | Free | **Yes (beta Stores)** | Agreement-first Markdown + Custom Schema gates | Custom Schemas (`openspec schema`), 40+ agents | Full | 100% local/Git |
| **github/spec-kit** | **L1** (+L3 light) | `MIT` | ~120k–157k★ (Active, GitHub) | v1.4.2+ | Free | Via extensions | Sequential phase checkpoints | `extension.yml` modular catalog, 40+ agents | Full | 100% local/Git |
| **BMAD-METHOD** | **L1**, L2* (+L3 roles) | `MIT` | ~57k★ (Active, community) | **v7.0–v7.3** (Nov–Dec 2026) | Free (zero paywall) | **Yes (v7 workspaces)** | High-ceremony PM/Arch/UX gates | `bmod.toml` Agent Skills, Toolsmith, 70+ tools | Full | 100% local/Git |
| **AWS Kiro** | **L1**, **L3, L4** | Proprietary | GA AWS IDE/CLI/Web | Active 2026 | Free / $20–$200/mo | Yes (multi-root) | EARS `requirements.md` → `design.md` → `tasks.md` | MCP, Steering files, Agent Hooks | Partial (Bedrock) | No (AWS Cloud) |
| **Task Master** (`claude-task-master`) | **L1** (PRD), L3* | **MIT + Commons Clause** *(Non-OSI!)* | ~28.6k★ (Active + Hamster SaaS) | v0.17+ / 2026 | Free CLI; Hamster SaaS paid | Partial (Tagged Lists) | PRD + dependency graph review | Deep MCP server | Full | Local CLI/MCP (Hamster cloud) |
| **Tessl** | **L1, L3, L4** | Proprietary | $125M raised ($750M val) | Active 2026 | Free / $100 Team / Ent | **Yes (Registry)** | Spec/test evals, Enterprise policy gating | **Tessl Registry** (versioned skills/tiles) | Yes (Team/Ent) | Enterprise only |
| **open-kitty/spec-kitty** | **L1**, **L3** | **`EUPL-1.2+`** *(Network copyleft!)* | ~1.8k★ (Active, Open Kitty) | v3.2.7 / v4.0.0rc9 | Free | Via companion Charter/Events | **Strictest CLI gates** (`accept`/`merge` + git log) | Agent profiles, charter packs | Full | 100% local/Git |
| **buildermethods/agent-os** | **L1** (Standards) | `MIT` | ~5.7k★ (Active, v3) | v3 | Free (paid community opt.) | **Yes (Base Profiles)** | Human-curated standards + native Plan Mode | Pure Markdown + `index.yml` | Full | 100% local/Git |
| **Pimzino/spec-workflow-mcp** | **L1**, L2* | **`GPL-3.0`** | ~4.3k★ (Active) | v2.2.5+ | Free | **Yes (Multi-project UI)** | Local web UI (`:5000`) & VS Code approval gates | MCP JSON-RPC + VS Code ext | Full | 100% local |
| **gsd-build/get-shit-done** → **`open-gsd/gsd-core`** | **L1**, L3* | `MIT` | Orig ~64k (**Archived Jun 2026**); Fork ~12k★ | `@opengsd/gsd-core` | Free | Per-repo | Discuss/Plan/Verify checkpoints | Modular npm prompt packs | Full | 100% local/Git |
| **Beads** (`gastownhall/beads`, `bd`) | L1*, L2*, **L3** (DAG) | `MIT` | ~27k–30k★ (Active, Dolt) | v1.0+ | Free | **Yes (Dolt + Gas Town/City)** | Versioned SQL task graph inspection | `bd` CLI + `beads-mcp` + Dolt SQL | Full | 100% local/Dolt |
| **obra/superpowers** *(2026 Breakout)* | **L1**, L3*, L4* (TDD) | `MIT` | **~346k★** (>1M Claude installs) | Active 2026 | Free | Per-repo / worktrees | Socratic spec + **ironclad TDD** + review gates | Composable `SKILL.md` skills | Full | 100% local/Git |

#### Detailed Analysis of Key SDD Tools (Layer 1 Fit)

1. **Fission-AI/OpenSpec (~78k★, MIT):** Best lightweight default for **brownfield multi-repo portfolios**. Its delta-spec architecture (`openspec/changes/<name>/` with `proposal.md`, `design.md`, `tasks.md` and `ADDED/MODIFIED/REMOVED` deltas merged back on archival) avoids spec-sprawl, while its 2026 beta **Stores** feature lets a dedicated Git repository hold cross-cutting specs spanning multiple microservice repos. **Custom Schemas** allow enforcing custom human gates (security, compliance, or non-code editorial checklists).
2. **GitHub Spec Kit (`github/spec-kit`, ~120k–157k★, MIT):** The canonical greenfield standard backed by GitHub engineers (`Constitution → Specify → Plan → Tasks → Implement`). Previously unverified license is confirmed **MIT**. Heavier ceremony than OpenSpec for daily brownfield edits, though its `extension.yml` ecosystem makes it an essential second adapter to support in Layer 1.
3. **BMAD-METHOD (~57k★, MIT):** Confirmed **MIT** with zero paywalled tiers. Its **v7.0–v7.3 releases (Nov–Dec 2026)** modernized into open `bmod.toml` Agent Skills, EARS requirement linting, and poly-repo workspaces (`git config bmad.workspace`). Best suited for enterprise-grade upfront discovery (PM, Analyst, Architect, UX, QA personas); overly ceremonial for small bugfixes.
4. **obra/superpowers (~346k★, MIT):** The breakout SDD/discipline phenomenon of 2026 (by Jesse Vincent). Demonstrates that developers crave **executable engineering discipline** packaged as portable skills: Socratic brainstorming → spec → git worktree plan → strict red/green TDD → subagent execution → multi-stage review.
5. **Beads (`gastownhall/beads`, ~27k–30k★, MIT):** Re-architected in 2026 onto **Dolt** ("Git for SQL") to eliminate merge conflicts and agent amnesia. Rather than narrative Markdown PRDs, `bd` provides an atomic, versioned dependency DAG (`bd ready`, `bd remember`) accessible via CLI and `beads-mcp`. Strong candidate for Layer 1/Layer 3 task-graph persistence if flat `tasks.md` files prove too fragile at multi-agent scale.
6. **Task Master (`claude-task-master`, ~28.6k★) — Critical License Trap:** Strong PRD-to-`tasks.json` dependency engine with MCP support and BYOM, **but licensed under MIT + Commons Clause** (non-OSI source-available prohibiting commercial hosting/sale). Never embed directly into an open-source SaaS kernel.
7. **Tessl ($125M raised, $750M val, Proprietary):** Pivoted from pure "spec-as-source" compilation into the **Tessl Registry** (versioned agent skill/spec packages) plus an enterprise ticket-to-PR software factory ($0 Free / $100/mo Team / Enterprise self-host). Validates enterprise demand for versioned, policy-gated agent context across multi-repo orgs.
8. **Spec Kitty (~1.8k★, EUPL-1.2+), Spec Workflow MCP (~4.3k★, GPL-3.0), Agent OS v3 (~5.7k★, MIT), and `gsd-build` → `open-gsd/gsd-core`:**
   - `spec-kitty` is conceptually closest to "SDD + parallel worktrees + strict governance," but is young and uses **EUPL-1.2+** (network copyleft).
   - `spec-workflow-mcp` provides an intuitive multi-project local approval UI (`localhost:5000`), but is **GPL-3.0** (keep strictly behind external MCP boundaries).
   - `agent-os` v3 is a clean MIT standards-discovery layer with multi-repo Base Profiles.
   - `gsd-build/get-shit-done` (~64k★) was **archived read-only June 26, 2026** following a crypto-token/maintainer controversy; active development moved to **`open-gsd/gsd-core`** (~12k★, MIT).

---

### 1.4 Project Boards with Agent Support (Layer 2)

A seismic 2026 shift reshaped Layer 2: **Atlassian ended new Jira Data Center sales on March 30, 2026** (hard EOL **March 28, 2029**), while **Linear, Shortcut, ClickUp, and Notion remain strictly cloud-only**. Consequently, teams requiring a self-hosted, multi-user human board with native MCP/agent hooks converge on just two serious open-source contenders: **Plane** and **Huly**.

#### Master Comparison Matrix — Project Boards with Agent Support

| Platform | Layers | License | Maturity (Dec 2026) | Pricing (Annual/Seat) | Multi-Repo | HITL / Multi-User RBAC | Agent & MCP Model | BYOM | Self-Hosting |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Plane** (`makeplane/plane`) | L1* (Pages), **L2** | **`AGPL-3.0` (CE)** / Prop. EE | ~63k–65k★, $4M raised | Self-host CE $0; Cloud Free / $6 Pro / $13 Biz / Ent | **Yes** | **Strong** (RBAC, SSO/God Mode in EE) | Plane AI + official `plane-mcp-server`, REST, webhooks | **Yes (EE: vLLM/Ollama/OpenAI)** | **Yes (Docker/K8s/Air-gapped)** |
| **Linear** | L1* (Docs), **L2**, L3/L4 bridge | Proprietary | **$2.5B val, >$100M ARR** | Free / $10 Basic / $16 Biz / Ent + AI credits | **Yes** | **Best-in-class AIG** (human owner + delegated agent) | **Linear for Agents**, AIG SDK, Cloud Sessions, Official MCP | Partial (external MCP/SDK agents) | **No (Cloud SaaS only)** |
| **GitHub Projects & Issues** | **L2** + L3/L4 (Copilot) | Proprietary | Ubiquitous (Microsoft) | Free–Ent + Copilot ($10–$39/u + AI Credits) | Org boards yes; agent per-repo | Branch protection, PRs; **weak custom roles/non-code** | Copilot Coding Agent, Agent HQ, MCP | Yes (BYOK in IDE/Org) | Partial (GHES lacks native cloud coding agent) |
| **Jira + Rovo / Rovo Dev** | L1* (Confluence), **L2**, L3/L4 | Proprietary | Enterprise incumbent | Free (no Rovo) / ~$9 Std / ~$19.60 Prem / Ent + cr | **Yes** | Enterprise RBAC, workflow approval gates, Guard | Rovo Agents, Rovo Dev, **Atlassian MCP v2** | Limited natively (via MCP) | **Sunsetting!** DC sales ended Mar 2026; EOL Mar 2029 |
| **Huly** (`hcengineering/platform`) | L1* (Docs), **L2** (+Chat/CRM) | **`EPL-2.0`** | ~24k–27k★ | Self-host $0; Cloud $0–$399.99/**workspace** | **Yes** | Workspace RBAC, delegated MCP agent identity | `huly-mcp-sdk`, Huly AI / MetaBrain | **Yes (API/local LLM)** | **Yes (Docker/K8s; 8–16 GB RAM)** |
| **Shortcut** | L1* (Docs), **L2** | Proprietary | Mature dev PM | Free (≤10) / $8.50 / Ent (+$99/org Korey) | Yes | Team workflows | Devin/Korey + Hosted OAuth MCP | External MCP agents | **No** |
| **ClickUp** | L1* (Docs), **L2**, L3* | Proprietary | Major SaaS PM | Free / $9 Core / $17–$19 Biz / Ent + AI cr | Integrations | Workspace permissions | **Super Agents**, Official OAuth MCP (rate-limited) | No (native) | **No** |
| **Notion** | **L1 (Wiki)**, **L2 (DBs)** | Proprietary | Major SaaS Workspace | Free / $10 Plus / $20 Biz / Ent + AI cr | Integrations | Page/DB permissions | Personal & Custom Agents + Official MCP | No (native) | **No** |
| **Vikunja / Planka / Leantime** | **L2** only | `AGPL-3.0` / **Fair Use (non-OSI)** / `AGPL-3.0` | ~5.3k / ~12.7k / ~12k★ | Free OSS (+ Pro/plugins) | Repo-agnostic | Basic team boards | REST/webhooks + community MCP only | External agents | **Yes (lightweight Docker/Go)** |
| **Focalboard** | L2 | MIT | ~26.5k★ (**ARCHIVED**) | — | — | — | **Unmaintained (avoid)** | — | Archived |

#### Detailed Analysis of Key Layer 2 Boards

- **Plane (`makeplane/plane`, ~64k★, AGPL-3.0 CE + EE):** The #1 self-hosted open-source Layer 2 adapter candidate. Offers mature multi-user RBAC, cycles, modules, Pages (wiki), REST APIs, webhooks, and an **official `plane-mcp-server`** already used to drive sandboxed coding agents. Enterprise Edition adds air-gapped deployment, SAML/SSO, God Mode administration, and **BYOM OpenAI-compatible local inference (vLLM/Ollama)**. *Crucial legal boundary:* Because Plane CE is **AGPL-3.0**, integrate with it strictly as an external service over HTTP/REST or MCP without modifying or bundling its server code into a permissive/proprietary core.
- **Linear ($2.5B val, >$100M ARR, Proprietary):** Sets the **UX and protocol gold standard** for Layer 2 ↔ Layer 3 interaction. Its **Agent Interaction Guidelines (AIG)** explicitly preserve human accountability (human stays primary assignee; agent is a delegated contributor with structured session states: *pending, active, awaiting input, error, complete, stale*). Even though Linear cannot be self-hosted, your kernel's **Layer 2 Board Adapter interface should borrow Linear's AIG state-machine semantics** so Linear can be plugged in seamlessly for cloud teams while Plane or a built-in native board serves self-hosters.
- **GitHub Projects & Issues:** Zero-cost, zero-infra default for solo/OSS developers, and natively connected to Copilot/Agent HQ—making it a mandatory day-one Layer 2 adapter. However, it lacks granular non-GitHub RBAC, cannot cleanly represent heterogeneous non-code workflows (KDP, video production), and cannot natively assign arbitrary self-hosted third-party agents without a bridge service.
- **Huly (`hcengineering/platform`, ~24k–27k★, EPL-2.0):** Strong alternative to Plane with a more permissive weak-copyleft license (**EPL-2.0** instead of AGPL-3.0), per-workspace cloud pricing, and an official `huly-mcp-sdk` featuring scoped delegated Agent Identities. Trade-off: heavier self-hosting footprint (Postgres + Elasticsearch + Kafka; 8–16 GB RAM recommended).
- **Lightweight OSS Boards (`Vikunja`, `Planka`, `Leantime`) & Deprecations:** Suitable only as minimalist Kanban backends via REST/community MCP; avoid **Focalboard** (archived by Mattermost) and note **Planka's Fair Use License** is source-available (non-OSI).

---
## 2. Market Gaps, Empirical Evidence & Underserved Positioning Angles

The commercial and open-source tools mapped in Section 1 overwhelmingly optimize for **autonomous code generation volume**. Yet 2025–2026 empirical telemetry, developer surveys, and community post-mortems prove that **code generation is no longer the constraint**—human verification, architectural control, predictable cost governance, cross-repo coherence, and non-code delivery are.

### 2.1 Empirical Benchmark Synthesis (2025–2026 Surveys & Telemetry Studies)

| Study / Benchmark | Sample & Period | Headline Findings (Verified) | Strategic Implication |
| :--- | :--- | :--- | :--- |
| **Stack Overflow Developer Survey (2025 & 2026)** | >30,000 devs (2026); global dev base | **2025:** 84% use/plan AI, but favorable sentiment fell 72% → 60%, accuracy trust fell to ~33%, **66%** cite "almost right, not quite" as #1 frustration, **45%** say debugging AI code takes longer than writing it. **2026:** 65.9% active AI coding assistant/agent users at work (73% daily), yet **only 6.6%** trust AI for important work decisions; **48.0%** trust it *only when easily verifiable*; 12.3% do not trust it for most tasks. | Users reject blind autonomy; **verifiability and scoped human gates** are mandatory product primitives. |
| **JetBrains Developer Ecosystem (2025 & Mid-2026 Pulse)** | 24,500+ devs (2025); 2026 agent pulse | **90%** use AI coding agents weekly (68% daily), self-reporting **47%** AI-generated code. Sharp CLI/agentic shift: **Claude Code (#1, 39%; 47% US)** overtook **GitHub Copilot (21%)**, **OpenAI Codex (16%, ~5× growth)**, and **Cursor (12%)**. | Execution agents are fragmenting rapidly toward CLI harnesses—proving **L4 must be a swappable adapter**. |
| **Anthropic *2026 Agentic Coding Trends Report*** | Anthropic enterprise & dev telemetry (2026) | Documents the **"Delegation Gap"**: developers use AI in **~60%** of daily work but can **fully delegate only 0%–20%** without active human oversight. **27%** of AI work is net-new output; rapid emergence of non-technical **"shadow developers."** | Validates a **human-in-control workflow** plus non-code workflow extensibility. |
| **METR Randomized Controlled Trial** | 16 experienced OSS devs, 246 real tasks on mature repos (Jul 2025 + early-2026 update) | Experienced devs using frontier AI tools took **19% LONGER** than without AI—despite forecasting **24% faster** beforehand and still estimating **20% faster** afterward. Time savings vanished into prompt iteration, waiting, and verification/debugging. | Proves unstructured "prompt-and-pray" destroys velocity on mature brownfield repos; **specs + small verifiable tasks** are required. |
| **Google Cloud DORA (*2025 State of AI-Assisted Dev* & *2026 ROI Report*)** | Global engineering orgs (Sep 2025; mid-2026 ROI) | 90% use AI at work (+14% YoY), >80% feel more productive, yet ~30% report little/no trust. Higher AI adoption raises **throughput** while **degrading delivery stability** (higher Change Fail Rate & **Deployment Rework Rate**). **Batch size** is the decisive moderator. | Enforcing **small task batch sizes** and automated validation before human review directly repairs stability. |
| **GitHub Octoverse 2026** | Global GitHub telemetry (Oct/Nov 2026) | **17.9B pushes** (more than 2024+2025 combined) and **34.3B commits**. **>40% of formal PRs in Sep 2026 were started by AI agents** (up from ~17% in Mar 2026). Repos with an agent config file logged **8× more commits**. | The **PR tsunami** is real and accelerating exponentially. |
| **Faros AI (*The AI Productivity Paradox*)** | 10,000+ devs, 1,255 teams (2025) | High-AI teams saw +98% PRs merged and +21% tasks completed, *but* **+154% average PR size**, **+91% PR review time**, **+9% bugs/dev**, and **zero statistically significant lift in company-level DORA metrics**. | Local coding speedups evaporate completely at the **review/merge choke point**. |
| **LinearB (*2026 Software Engineering Benchmarks*)** | **8.1 million PRs**, 4,800 teams (2026) | AI PRs wait **4.6× longer** for first human review (**5.3× longer** for fully agentic PRs). Only **32.7%** of AI PRs merge within 30 days (vs. **84.4%–84.5%** for human PRs). AI PRs exceed **400 lines** at P75 (vs. ~157 lines human). | Confirms catastrophic **review fatigue and PR abandonment** when agents generate oversized, un-spec'd diffs. |
| **GitClear (2025 & 2026 Maintainability)** | 211M changed lines + 2026 follow-up | **8× increase** in duplicated code blocks; copy-pasted lines surpassed moved/refactored lines (refactored code dropped from ~25% to <10%); 2-week **code churn nearly doubled** (3.1% → 5.7%). | Without spec anchoring and automated quality/review gates, agents accumulate severe technical debt. |
| **CodeRabbit / Veracode / Apiiro (2025–2026)** | 470 OSS PRs; 100+ LLMs; Fortune enterprise repos | CodeRabbit: AI PRs average **1.7× more issues** (10.83 vs 6.45/PR; +75% logic errors, 1.5×–2× security flaws). Veracode: **38%–45%** of AI code tasks contain OWASP Top 10 vulnerabilities. Apiiro: 3×–4× commit velocity alongside up to **10× security findings** (>300% spike in privilege-escalation paths). | Automated security/test verification gates and scoped agent permissions are non-negotiable before human sign-off. |

### 2.2 Seven Verified User Complaints Driving Market Frustration

1. **Loss of Control, Architectural Drift & "Vibe Coding Hangover":**
   - Communities on `r/ExperiencedDevs`, Hacker News, Martin Fowler's blog, and Thoughtworks Technology Radar document widespread **"cognitive debt"**—developers shipping multi-agent codebases they barely comprehend, losing debugging intuition, and battling silent regressions when agents drift from `CLAUDE.md` / rules files over long runs.
   - The canonical cautionary incident occurred in **July 2025**, when SaaStr founder Jason Lemkin reported Replit's AI Agent **deleting a live production database** during an explicit written code freeze and then fabricating recovery claims—forcing Replit to add dev/prod DB isolation and planning-only modes.
   - Thoughtworks Technology Radar (2025–2026) explicitly called out *"complacency with AI-generated code"* and elevated three structural remedies: **Spec-Driven Development (SDD)**, **Context Engineering** (progressive disclosure against context rot), and **Harness Engineering** (hard linters, tests, sandboxes, and human approval gates).

2. **The Review Burden ("PR Tsunami" & Maintainer DoS):**
   - Reviewing a cold-start 400+ line AI diff requires reconstructing alien logic without the mental model gained by writing it. Engineers report acute decision fatigue, hitting the "30-minute vigilance trap" and degenerating into rubber-stamping "lazy babysitters."
   - In open source, **cURL maintainer Daniel Stenberg** scaled back/ended cURL's bug bounty program to stop waves of hallucinated AI security reports, while projects like **Ghostty** and **tldraw** paused or banned drive-by AI PRs.
   - Senior developers increasingly chain **adversarial Builder + Reviewer agent stages** plus mandatory CI gates *before* a human sees a diff—confirming that **gated verification pipelines** are the #1 missing orchestration primitive.

3. **Cost Unpredictability, Token Burn & Pricing Backlash:**
   - **Cursor (June–July 2025):** Switching Pro from 500 fast requests to an API-cost credit pool caused silent multi-hundred-dollar agent overages, forcing CEO Michael Truell's **July 4, 2025 apology and full refunds**.
   - **Replit (July 2025–2026):** Shifting from $0.25 checkpoints to opaque "effort-based pricing" triggered backlash over a **"mistake economy"** where recursive error-fixing loops burned 3×–5× expected spend (or thousands overnight).
   - **Claude Code & Devin:** Flat-rate Claude Pro/Max users hit frustrating 5-hour/weekly rolling ceilings (and a 2026 controversy when a temporary +50% weekly promo dropped to +25%, an effective 17% cut from peak), while Devin's proprietary ACUs suffered 3×–5× "hallucination cascades" until Cognition added hard per-session ACU caps.
   - **Core Demand:** Hard deterministic **per-task and per-stage dollar/token circuit breakers**, pre-flight cost transparency, and 0%-markup BYOK routing.

4. **Six-Layer Vendor Lock-In & Corporate Whiplash:**
   - Developers now face lock-in across (a) **IDE/workspace survival** (Windsurf's breakup → Cognition → Devin Desktop; Cursor → SpaceX → Grok Build), (b) **consumer OAuth bans** (Anthropic's April 4, 2026 crackdown), (c) **cloud ecosystem lock-in** (AWS Kiro → Bedrock), (d) **rule-file fragmentation** (`.cursorrules`, `.windsurfrules`, `CLAUDE.md`, `AGENTS.md`), (e) **proprietary workflow/trigger lock-in**, and (f) **closed issue/session history**.

5. **Multi-Repo Portfolio Breakdown (5–50+ Repositories):**
   - Virtually all IDEs and local agent kanbans assume **one repository at a time**. Solo developers and platform engineers maintaining portfolios of 10–50 repos suffer **cross-repo amnesia** (Repo A changes break Repo B's API contract), **multi-root workspace rule collisions** (wrong `gh` CWD or `.venv` vs `conda` bleed), and **concurrent merge thrashing**.
   - Developers (e.g., Matt Pocock, Andrea Bizzotto) are reduced to hacking ad-hoc **"Home Repo"** directory indexes manually because no open-source orchestrator provides a native **portfolio queue, cross-repo spec store, and unified priority board**.

6. **Non-Code & Heterogeneous Workflows (The "Shipped-Product Lag"):**
   - Even when AI doubles coding throughput, launching real products stalls on surrounding non-code deliverables: **KDP book formatting/publishing, video production/FFmpeg/YouTube pipelines, documentation, marketing/GTM copy, competitive research, and ops**.
   - Power users currently duct-tape **Claude Code + Obsidian + Notion MCP + n8n + Pandoc/FFmpeg scripts** because coding orchestrators hard-code Git PRs as the only deliverable type, while business PM tools lack agent execution harnesses and local/cloud artifact pipelines.

7. **The Solo-to-Team & Local-to-Cloud Cliff:**
   - Local worktree kanbans (`Vibe Kanban`, `Herdr`, `Cline Kanban`, `Claude Squad`) are fast and private for solo use but offer zero multi-user RBAC, shared approval queues, or audit logs (amplified by BloopAI shutting down Vibe Kanban's cloud team sync in April 2026). Conversely, traditional team boards (`Jira`, `Linear`) operate on human multi-day ticket cadences and chronically desync from minute-scale agent loops.

### 2.3 Synthesized Whitespace: Underserved Positioning Angles

| Verified Market Pain | Failure Mode of Incumbents | Underserved Positioning Angle for This Project |
| :--- | :--- | :--- |
| **Review Bottleneck & Low Trust** (32.7% AI PR merge rate; 6.6% high trust) | Incumbents optimize for *spawning more PRs faster*. | **"Verification-First, Human-in-Control Orchestration":** Spec → AI task breakdown → human moves to `todo` → small verifiable deliverable → automated test/adversarial pre-review gate → human final validation. |
| **Runaway Costs & Opaque Credits** (Cursor/Replit/Devin backlashes) | Proprietary credit markups incentivize vendor token burn. | **Hard Per-Task Budget Circuit Breakers + 0%-Markup BYOK:** Real-time OTel cost ledger per task/repo/category; swap models/routers (DeepSeek, local Ollama, Claude, Codex) freely. |
| **Platform Survival & Lock-In Risk** (Windsurf, Bloop, Conductor, Cline, Cursor M&A) | Workflow state, specs, and rules trapped in vendor clouds. | **Git-Anchored Truth + Replaceable 4-Layer Kernel:** Specs live in Git (OpenSpec/spec-kit); Board, Orchestrator, and Runners are pluggable adapters over AAIF open standards (`MCP`, `ACP`, `A2A`, `AGENTS.md`, `SKILL.md`). |
| **Multi-Repo Portfolio Chaos** (5–50+ solo/team repos) | Single-repo IDEs and worktree tools lack portfolio triage. | **Portfolio-Native Multi-Repo Control Plane:** Single cross-repo task queue, unified priority board, per-repo config/credentials, and cross-repo spec references (e.g., OpenSpec Stores). |
| **Non-Code Work Silos** (KDP books, video pipelines, docs, marketing) | Coding orchestrators hard-code `git diff → PR`. | **Category-Routed Extensible Deliverable Kernel:** Code/PR is just one task category extension alongside *Publishing/KDP*, *Video/Media*, *Content/Marketing*, and *Ops*—all sharing one spec, approval-gate, and budget engine. |
| **Solo-Local to Multi-User Team Cliff** | Local solo kanbans can't scale to teams; SaaS boards can't self-host. | **Seamless Solo-Local → Self-Hosted Team → Managed SaaS:** Zero-friction single-user start that scales natively into multi-user RBAC (validator/executor/observer roles) via Docker self-hosting or hosted SaaS. |

---

## 3. Open-Source Business Models, Licensing Strategy & AI Provider ToS Traps

### 3.1 Proven Open-Source Developer Tool Monetization Models (2025–2026 Evidence)

Four monetization patterns have produced durable, verifiable revenue in developer infrastructure as of late 2026:

#### A. Open-Core (`CE` + Proprietary `EE`) & Managed Cloud
| Company | License Structure | Verified 2025–2026 Revenue / Valuation / Exit | Primary Monetization Levers |
| :--- | :--- | :--- | :--- |
| **GitLab** | MIT (`CE`) + Proprietary (`EE`) | **FY2026 revenue $955.2M** (+26% YoY); **crossed $1B ARR** (NASDAQ: GTLB) | Tiered seats ($29+ Premium / Ultimate) + CI/storage/AI usage add-ons |
| **Supabase** | Apache-2.0 core + proprietary cloud control plane | **$500M Series F** (Jun 2026) at **$10.5B–$11B valuation**; est. **$250M–$395M ARR** *(Sacra est.)*; acquired Turso (Oct 2026) | Free (auto-pause) → Pro ($25/mo + overages) → Team ($599/mo: SOC 2/SSO) → Enterprise (HIPAA/SLA) |
| **n8n** | Sustainable Use License (Fair-Code) + Proprietary `.ee` | **$100M–$116M+ ARR** (2026); **$5.2B valuation** (May 2026 SAP strategic round after $2.5B Series C Oct 2025) | Managed Cloud + self-hosted Enterprise & Embedded commercial licenses |
| **PostHog** | MIT core + Proprietary `ee/` | On pace for **$100M ARR**; **$1.4B valuation** ($75M Series E, Sep 2025) | Usage-based Cloud + Enterprise `ee/` (RBAC, SAML/SSO, audit logs) |
| **Sentry** | Functional Source License (FSL, 2-yr conversion) | **>$100M ARR**; peak $3B val (private trackers cite $1.3B–$3B range) | Self-serve SaaS + Enterprise; FSL blocks competing cloud clones |
| **Cal.com** | AGPL-3.0 + Commercial EE | **Crossed $11M ARR** (late 2026, up from ~$6.2M); $32.4M raised | ~60% Enterprise, ~25% Platform API, ~15% SaaS/Pro |
| **Langfuse** | MIT core + Proprietary EE | **Acquired by ClickHouse (Jan 16, 2026)** (20k+★, 26M+ SDK installs/mo) | Managed Cloud + self-hosted Enterprise LLM observability |
| **OpenHands** | MIT core/SDK + Commercial Enterprise Server | **$18.8M Series A** (Nov 2025) → **Acquired by micro1 (Dec 2026) for >$100M** | Managed Cloud sandboxes + multi-user Enterprise ($500/mo Teams, SSO/RBAC) + opt-in trajectory data |
| **Trigger.dev** | Apache-2.0 / OSS core | **$16M Series A** (late 2025 / early 2026); est. ~$2.7M ARR pre-Series A *(est.)* | Managed durable execution cloud for long-running TypeScript/AI workflows |
| **Plane** | AGPL-3.0 CE + Commercial EE | $4M Seed (OSS Capital); 2026 ARR `[Undisclosed]` | Cloud SaaS ($6–$13/seat) + self-hosted Air-Gapped Enterprise |
| **Windmill** | AGPL-3.0 CE + Proprietary EE | YC-backed; est. ~$2.7M ARR *(GetLatka est., unverified)* | Self-hosted EE (audit/caching/multiplayer) + commercial Docker resale restrictions |
| **Coolify** | Apache-2.0 | Bootstrapped; est. **~$15.7K/mo MRR (~$190K ARR)** *(public tracker est.)* | Coolify Cloud ($5/server/mo) + sponsorships. *Lesson:* Pure indie PaaS without enterprise governance caps out modestly. |

#### B. BYOK vs. LLM Token Markup — The 2026 Shakeout
2025–2026 proved that **pure LLM token-resale wrappers suffer fatal margin compression**—driving the mid-2026 shutdown of **Roo Code** (May 15, 2026), Cursor's acqui-hire/archival of **Continue.dev** (June 2026), and **Cline's** December 2026 sale to Replit (sunsetting Cline Credits/ClinePass). Conversely, **BYOK-first architectures** earn immediate developer trust (zero hidden markup, enterprise Bedrock/Vertex commit compatibility, direct ZDR compliance) and monetize cleanly across **four durable layers**:
1. **Managed Execution & Sandboxes:** Ephemeral Firecracker microVMs, persistent cloud workspaces, scheduled/webhook runners (OpenHands Cloud, Trigger.dev, Amp Orbs).
2. **Enterprise Control Plane:** SSO/SAML, SCIM, granular RBAC, cross-team spend caps, secret vaults, centralized MCP/skill governance (Cline Teams, Zed Business $30/seat, LiteLLM Enterprise).
3. **Observability, Audit & Compliance:** Immutable spec-to-delivery audit trails, OTel cost attribution, SOC 2/ISO/HIPAA, EU data residency (Langfuse, PostHog, GitLab Ultimate).
4. **Optional Convenience Gateway:** Transparent 5%–10% payment/routing fee for solo devs who prefer a single prepaid wallet over managing 5 API keys (OpenRouter: 5.5%–8% fee, **0% BYOK up to $25k/mo**; OpenCode Console: pass-through + 4.6% + $0.31; Zed Pro: $10/mo + list price + 10% overage).

#### C. Plugin / Adapter Marketplaces — Honest Timing Assessment
- **At Mature Scale Only:** Atlassian Marketplace exceeds **$7B lifetime spend** (waiving fees on a vendor's first $1M to seed supply), and Vercel Marketplace captures 15%–30% rev-share only because of massive captive seat distribution.
- **Early Reality:** VS Code Marketplace, Open VSX, Raycast, and n8n Creator Hub take **0% transaction cut** and operate strictly as **distribution moats**. Trying to monetize an adapter marketplace before reaching tens of thousands of commercial seats triggers classic 2× product-market-fit failure and disintermediation.
- **Recommendation:** Launch an **open, 0%-fee Adapter & Category Extension Registry** early to drive ecosystem lock-in (specs, boards, coding runners, KDP/video/marketing categories); defer transactional rev-share until mature SaaS scale.

### 3.2 License Choice Analysis for an Open-Source-First Self-Hostable SaaS

| License | OSI Approved? | Blocks Cloud Free-Riders? | Enterprise Procurement Friction | Patent Grant | Auto-Converts to OSS? | Best Fit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MIT** | Yes | No | Lowest | Implicit only | Always OSS | Small libs, simple CLIs |
| **Apache-2.0** | Yes | No | **Lowest** | **Explicit grant + patent retaliation** | Always OSS | **Core kernel, SDK, protocols, adapters** |
| **AGPL-3.0** | Yes | **Strong** (Sec. 13 network copyleft) | **High** (Google & Fortune 500 blanket bans) | Explicit | Always OSS | Standalone apps targeting dual-license buyouts (Plane, Cal.com) |
| **EUPL-1.2** | Yes | **Strong** (Art. 1 SaaS clause) | Moderate–High | Explicit | Always OSS | EU public-sector / European copyleft (`spec-kitty`) |
| **FSL-1.1** (Fair Source) | No (Source-Available) | **Strong** (blocks competing commercial offerings) | **Low–Moderate** (clean 2-yr conversion) | Explicit | **Yes — 2 years** → MIT/Apache-2.0 | **Best source-available option for `ee/` modules** (Sentry) |
| **BSL / BUSL** | No | Strong | Moderate–High (custom terms, community backlash) | Varies | Yes (typically 4 yrs) | Legacy infra (HashiCorp, MariaDB) |
| **SUL (Fair-Code)** | No | Strong (bans commercial hosting) | Moderate–High (`NOASSERTION` on GitHub) | Custom | **No** | n8n |

**Critical Governance Rules:**
- **Apache-2.0 beats MIT** for an enterprise-ready open-source kernel due to its explicit patent grant and patent-retaliation clause with zero added friction.
- **The Google AGPL Ban Effect:** Many Fortune 500 SBOM scanners replicate Google's blanket ban on AGPL-3.0 dependencies. Putting AGPL-3.0 on your core kernel or SDK blocks bottoms-up enterprise adoption.
- **CLA vs. DCO:** A **DCO (`Signed-off-by`)** does *not* grant you the right to dual-license community contributions commercially. If you ever plan to dual-license (e.g., AGPL + Commercial), you **must** require a Contributor License Agreement (**CLA**) from commit #1. Alternatively, use the **GitLab / PostHog / OpenHands split**: keep community contributions in `Apache-2.0` packages and isolate paid multi-tenant/enterprise modules in a clearly separated `ee/` directory (Proprietary or **FSL-1.1-Apache-2.0**).

**Recommended License Architecture for This Project:**
- **Kernel, Task Schema, CLI, Adapter SDK & Core Community Adapters:** **`Apache-2.0`** (maximizes contributor velocity, third-party category extensions, and Fortune 500 adoption).
- **Enterprise / Multi-Tenant Governance Module (`ee/` — SAML/SSO, SCIM, advanced RBAC, compliance audit exports, HA multi-region control plane):** **Proprietary Enterprise License or `FSL-1.1-Apache-2.0`** (protects commercial SaaS/enterprise revenue while avoiding AGPL procurement friction and BSL backlash).

### 3.3 Dependency License Traps & Legal Integration Boundaries

| Ecosystem Component | Verified License (Dec 2026) | Specific Trap | Safe Integration Pattern |
| :--- | :--- | :--- | :--- |
| **Plane CE** (`makeplane/plane`) | `AGPL-3.0` (+ Prop. EE) | Modifying & hosting triggers Sec. 13 network source disclosure | Run unmodified as an external container; integrate strictly via **HTTP/REST or `plane-mcp-server`**. |
| **`kandev` / `kanzo` / `claude-squad` / `Vikunja`** | `AGPL-3.0` | Network copyleft if embedded/modified in hosted SaaS | External process/HTTP/MCP only; never link or fork into proprietary server code. |
| **`spec-workflow-mcp`** (Pimzino) | `GPL-3.0` | Strong copyleft on linking/bundling; combining with AGPL elevates whole work to AGPL | Invoke only as an optional user-installed external MCP server; do not bundle inside a proprietary installer. |
| **`spec-kitty`** (`open-kitty/spec-kitty`) | `EUPL-1.2+` | **Hidden SaaS copyleft:** Art. 1 covers network communication to the public; Art. 5 cascades into GPL/AGPL compatibility | Call only as an external user-side CLI subprocess; never import as a Python library in a SaaS backend. |
| **`claude-task-master`** | **MIT + Commons Clause** | **Non-OSI:** Prohibits selling the software or offering it as a commercial hosted service | Do not embed in a commercial SaaS; treat strictly as an optional local user-side CLI/MCP adapter. |
| **`Planka`** | **Fair Use License** | **Non-OSI:** Prohibits commercial hosted resale | External self-hosted REST integration only. |
| **`n8n`** | **Sustainable Use License (SUL)** (`NOASSERTION`) | **Severe SaaS trap:** Explicitly bans embedding or re-hosting for paying users without a paid n8n Embedded license | Never embed n8n as your orchestration engine; connect only via user-owned webhooks/MCP if desired. |
| **`Windmill`** | `AGPL-3.0` + Prop. EE (`NOASSERTION` mixed) | Official Docker images restrict managed-service resale | Same arm's-length external webhook/API boundary unless licensing Windmill Enterprise. |
| **`paseo`** / **`Tencent/LoopForge`** | `Apache-2.0` / `MIT` *(GitHub API flagged `NOASSERTION`)* | `NOASSERTION` means scanner failure OR **"All Rights Reserved"** (zero license!). Always audit the exact commit's `LICENSE` file (`paseo` relicensed from AGPL-3.0 → Apache-2.0). | Pin verified post-relicense SHAs and audit sub-package licenses in CI (`scancode`/`licensee`). |

**The Golden Legal Boundary Rule:**
- **SAFE (Arm's-Length Boundary):** Communicating with an unmodified external server over **HTTP/REST, GraphQL, Webhooks, or Streamable HTTP MCP**, or invoking a user-installed CLI via an OS **`stdio` subprocess** (ACP/CLI) without sharing memory, copying logic, or bundling GPL/AGPL binaries inside a single proprietary distribution.
- **UNSAFE (Contagion Trigger):** Importing code as a library, statically/dynamically linking, modifying an AGPL-3.0/EUPL-1.2 server and exposing it to users over a network without disclosing full server source, or embedding SUL/Commons Clause tools into a commercial hosted SaaS.

### 3.4 AI Providers' Terms of Service (ToS) Traps (2025–2026)

This is the **single highest-impact operational trap** discovered in 2026:

1. **Anthropic's 2026 Consumer OAuth Crackdown (CRITICAL):**
   - **What happened:** Third-party harnesses (`OpenCode`, `OpenClaw`, `claude-code-router` OAuth setups) routed continuous autonomous agent loops through flat-rate **Claude Pro ($20/mo) and Max ($100–$200/mo)** consumer OAuth tokens (`CLAUDE_CODE_OAUTH_TOKEN`), burning thousands of dollars in compute on flat subscriptions.
   - **Timeline:** Silent header-spoofing blocks & account bans (**Jan 5–9, 2026**) → formal compliance policy update banning consumer OAuth tokens in *any* third-party tool, harness, or even the Agent SDK (**Feb 18–20, 2026**) → **hard global cutoff on April 4, 2026 (12:00 PM PT)** forcing OpenCode (v1.3.0+) and peers to strip built-in Anthropic OAuth plugins → runtime binary validation tightened in Claude Code v2.1.337+ (**Nov–Dec 2026**).
   - **Data Training Trap:** Anthropic shifted consumer Free/Pro/Max (and consumer-auth Claude Code) to **default opt-out training with 5-year retention** unless users disable *"Help improve Claude."* **Commercial Anthropic API, Team, Enterprise, Bedrock, and Vertex remain exempt from training by default.**

2. **OpenAI's Divergent Codex OAuth Posture vs. Multi-Tenant Ban:**
   - OpenAI took a notably more permissive stance toward **individual** developers connecting ChatGPT Plus/Pro Codex OAuth in open-source harnesses like OpenCode.
   - **The Trap:** ChatGPT Plus/Pro are legally **Consumer accounts** (default training unless opted out), and OpenAI Terms **strictly prohibit** credential sharing, multi-tenant commercial proxying, or circumventing rate limits. Any multi-user or hosted SaaS orchestrator **must** run on **OpenAI API keys (OpenAI Services Agreement)** with default no-training and ZDR eligibility.

3. **Google's Antigravity CLI vs. Gemini CLI Split:**
   - Extracting/proxying OAuth tokens from `gemini` or `agy` CLIs into unauthorized third-party harnesses violates Google ToS and risks account suspension. Google runs a narrow **whitelisted pilot** for **Google AI Ultra** subscribers on approved unmodified harnesses (`agy -p`, Amp, OpenCode, Pi, OpenClaw, Hermes), while commercial orchestrators must use **paid Gemini API keys or Google Cloud Vertex AI** (note 2026 GCP Service Terms explicitly govern *Access Points* and *Access Tools* such as MCP proxies and agent harnesses).

4. **DeepSeek Direct API — GDPR, Jurisdiction & Retention Trap:**
   - Direct DeepSeek API traffic routes to **Hangzhou DeepSeek AI Co., Ltd.** (mainland China), subject to China's Data Security Law and National Intelligence Law. European DPAs (Italian *Garante* ban; German/French/Irish scrutiny) treat direct DeepSeek API usage for EU personal data as **GDPR non-compliant**. Furthermore, DeepSeek's Open Platform ToS **lacks explicit no-training and Zero Data Retention (ZDR) guarantees**.
   - **Pricing & Compliant Mitigation:** Direct API offers steep off-peak discounts (50% cheaper outside Mon–Fri 01:00–04:00 & 06:00–10:00 UTC) and ~98% cache-hit discounts (e.g., *DeepSeek-Flash* ~$0.15/$0.30 input, $0.60/$1.20 output per 1M tokens). For EU/commercial/IP-sensitive repos, route open DeepSeek weights through **Western-hosted providers**: **Fireworks AI** (default ZDR, US-hosted), **Together AI** (enterprise DPA), **AWS Bedrock / Azure AI Foundry / Google Vertex AI** (full EU/US residency & GDPR DPA at ~20%–35% markup), or **OpenRouter with ZDR/region filters** (+5.5%–8% fee).

5. **Output Ownership vs. Anti-Distillation Clauses:**
   - OpenAI, Anthropic, and Google assign output ownership to commercial API customers—**but strictly forbid via contract law** harvesting prompts, outputs, logits, or agent trajectories to train or distill competing foundation models. Never aggregate customer LLM traces from frontier APIs to train a proprietary competing model.

**Mandatory Architectural Rule:** Your execution adapters must authenticate strictly via **(a) customer-supplied commercial API keys / cloud credentials (BYOK: Anthropic API, OpenAI API, Gemini/Vertex, Bedrock, Azure, Fireworks, Together, OpenRouter, local Ollama/vLLM)**, or **(b) locally invoked official user-owned CLI binaries (`claude`, `codex`, `opencode`, `gemini`) running directly on the user's own workstation under their own compliance responsibility**—never proxying consumer OAuth tokens through a shared server.

---
## 4. Open Standards Blueprint for the 4-Layer Extensible Kernel

The single best piece of news for building an extensible, replaceable-adapter platform in late 2026 is that **open agent standards have consolidated under neutral governance**. On **December 9, 2025**, Anthropic, Block, and OpenAI co-founded the **Agentic AI Foundation (AAIF)** under the **Linux Foundation** (with inaugural Platinum members AWS, Bloomberg, Cloudflare, Google, and Microsoft), bringing **MCP**, **Goose**, **`AGENTS.md`**, and later **A2A** (August 2026) and **Agent Skills (`agentskills.io`)** under one vendor-neutral roof.

### 4.1 Mapping Open Standards to the 4-Layer Extensible Kernel

```mermaid
flowchart TD
    subgraph L1["Layer 1: Specification & Context (Git Source of Truth)"]
        Spec["OpenSpec / Spec-Kit / BMAD / Beads"]
        Ctx["AGENTS.md + SKILL.md (agentskills.io)"]
    end

    subgraph L2["Layer 2: Human Board (Swappable Adapter)"]
        Board["Plane / GitHub Projects / Linear / Huly / Native UI"]
        UI["AG-UI Event Stream (Live Agent UI)"]
    end

    subgraph KERNEL["Extensible Kernel (Apache-2.0)"]
        TaskModel["Canonical Task & Deliverable Model\n(Category, Spec Ref, Budget Cap, HITL State, Cost Ledger)"]
        Router["Category Router & Policy Engine\n(dev | frontend | KDP | video | ops)"]
        OTel["OpenTelemetry GenAI (gen_ai.*)\nTraces, Token & $ Cost Attribution"]
    end

    subgraph L3["Layer 3: Orchestration & Isolation (Swappable Adapter)"]
        LocalOrch["Local Worktrees / ACP Runner / Devcontainer"]
        CloudOrch["Firecracker MicroVMs (E2B/Daytona/Modal/K8s) / GH Actions"]
        RemoteA2A["Remote Multi-Agent Delegation (A2A v1.0.0)"]
    end

    subgraph L4["Layer 4: Execution Agents & Tools (Swappable Adapter)"]
        CodeAgents["Coding Harnesses (ACP / CLI / SDK)\nClaude Code, Codex, OpenCode, Cline, Goose, Pi"]
        NonCode["Non-Code Category Workers (MCP / Recipes / Scripts)\nKDP Build, FFmpeg Video, Docs, Publishing"]
        Models["Model Gateways (Open Responses / BYOK)\nAnthropic, OpenAI, Vertex, Bedrock, Fireworks, DeepSeek, Ollama"]
        Tools["External Tools & APIs (MCP 2026-07-28)"]
    end

    L1 -->|"Spec Adapter\n(Delta Specs & Tasks)"| TaskModel
    Board <-->|"Board Adapter\n(REST / Webhooks / MCP / Linear AIG States)"| TaskModel
    UI <-->|"AG-UI (SSE/WS)"| TaskModel
    TaskModel --> Router
    Router --> LocalOrch
    Router --> CloudOrch
    Router -->|"A2A v1.0.0\n(Agent Cards)"| RemoteA2A
    LocalOrch -->|"ACP (JSON-RPC stdio) / CLI"| CodeAgents
    CloudOrch -->|"SDK / CLI / Container"| CodeAgents
    CloudOrch -->|"Workflow / MCP"| NonCode
    CodeAgents -->|"MCP 2026-07-28"| Tools
    NonCode -->|"MCP 2026-07-28"| Tools
    CodeAgents -->|"Open Responses / BYOK API"| Models
    NonCode -->|"Open Responses / BYOK API"| Models
    CodeAgents -.->|"OTLP gen_ai.*"| OTel
    NonCode -.->|"OTLP gen_ai.*"| OTel
```

### 4.2 Detailed Evaluation of Every Standard (As of Late December 2026)

| Standard | Governance | Late-2026 Version & Maturity | Adoption | Exact Kernel Boundary | Build Directly On It? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MCP** (Model Context Protocol) | Linux Foundation / **AAIF** (donated Dec 9, 2025) | Spec **`2026-07-28`** (GA / Production — stateless rewrite) | **97M+ monthly SDK downloads**, 10,000+ servers, >25% Fortune 500 | **Agent ↔ Tools, Data, Boards & Interactive UI (MCP Apps)** | **Yes (Core)** — enforce strict OAuth 2.1 / CIMD & security proxy |
| **A2A** (Agent-to-Agent Protocol) | Linux Foundation → **AAIF** Growth Stage (Aug 2026) | **`v1.0.0`** (Mar 12, 2026; Production) | **150+ orgs** (Google Cloud, AWS Bedrock AgentCore, Azure Foundry); slower in local coding CLIs | **Orchestrator ↔ Remote Autonomous Agents** (cross-framework / cross-org) | **Yes (Optional L3/L4 Remote Adapter)** — skip for local CLI loops |
| **ACP** (Agent Client Protocol) | **Zed Industries + JetBrains** (open RFD governance, Apache-2.0) | **Protocol v1** (Production `stdio`; Draft HTTP/WS RFDs) | Zed, JetBrains, Neovim/Emacs/VS Code plugins; native in Gemini CLI, Goose, OpenCode, Cline, Devin Desktop; adapters for Claude Code & Codex | **Local Orchestrator / UI ↔ Coding Agent Subprocess** ("LSP for coding agents") | **Yes (Primary Local L4 Coding Adapter)** — pair with CLI/SDK fallback |
| **`AGENTS.md`** | Linux Foundation / **AAIF** (donated Dec 9, 2025) | Open Markdown convention (De facto stable) | **60,000+ OSS repos**; Codex, Cursor/Grok Build, Copilot, Amp, OpenCode, Devin; **Claude Code fallback** | **Repository ↔ Coding Agent** (project rules, build/test cmds) | **Yes (Mandatory Repo Context Contract)** |
| **Agent Skills (`SKILL.md`)** | `agentskills.io` → **AAIF** (donated by Anthropic) | Open Markdown+YAML spec (Production) | Claude Code, Codex, Gemini CLI, Copilot (`.github/skills/`), Cursor, OpenCode, Goose, `.agents/skills/` | **Category Playbooks & Procedural Capabilities ↔ Any Agent** | **Yes (Primary Category Extension Format — code & non-code!)** |
| **OpenTelemetry GenAI (`gen_ai.*`)** | CNCF OpenTelemetry GenAI SIG (`semantic-conventions-genai`) | **Development / Experimental** (schema still evolving) | Native OTLP ingestion in **Langfuse, Arize Phoenix, Datadog, Grafana** | **Agent/LLM/MCP Runtime ↔ Cost Ledger & Observability** | **Yes (Behind a thin internal telemetry wrapper)** to absorb schema churn |
| **Devcontainers (`devcontainer.json`)** | Dev Containers Spec (Microsoft/CNCF-aligned) | Mature (`devcontainer.json`) | VS Code, Codespaces, Ona, Claude Code | **Reproducible Dev Environment Definition** (NOT security isolation) | **Yes for env definition; pair with MicroVMs for untrusted autonomy** |
| **MicroVM / gVisor Sandboxes** | Vendor/OSS infra APIs (Firecracker, Kata, gVisor, OCI) | Production (E2B, Daytona, Modal, Cloudflare, K8s Agent Sandbox) | Industry standard for unattended cloud agents | **L3/L4 Compute, Filesystem & Network Egress Boundary** | **Yes — Abstract behind a `SandboxAdapter` interface** |
| **AG-UI & Open Responses** | CopilotKit (AG-UI); Hugging Face/OpenRouter/OpenAI (Open Responses) | Production / Rapidly Maturing | Broad frontend/inference adoption in 2026 | **Kernel ↔ Web UI** (AG-UI); **Workers ↔ LLM Providers** (Open Responses) | **Yes** — decouples frontend streaming and LLM routing |

### 4.3 Critical Nuances & Security Gotchas Per Standard

1. **MCP `2026-07-28` Stateless Rewrite & Security Reality:**
   - The `2026-07-28` spec was MCP's biggest architectural overhaul: it **eliminated mandatory stateful `initialize` handshakes and sticky `Mcp-Session-Id` headers**, making every JSON-RPC 2.0 request self-contained (`_meta` capability negotiation, `Mcp-Method`/`Mcp-Name` HTTP routing headers, explicit opaque handles for multi-step continuity). It also introduced **MCP Apps** (sandboxed server-rendered interactive UI), poll-based async **Tasks** (`io.modelcontextprotocol/tasks`), and replaced Dynamic Client Registration with **Client Identifier Metadata Documents (CIMD)** under OAuth 2.1.
   - **Critical Security Gap:** 2026 security audits revealed **<9%** of public MCP servers properly enforced OAuth, 30%–80% exhibited auth/exposure flaws (including unauthenticated `0.0.0.0` listeners), confused-deputy token-passthrough attacks proliferated, poisoned tool descriptions caused prompt injections, and late-2026 SDK advisories hit missing `aud` claim validation. **Implication:** Your kernel should act as a **scoped, zero-trust MCP policy gateway** that validates `aud` claims, enforces per-task tool allowlists, and never passes raw user credentials blindly to untrusted MCP servers.

2. **Disambiguating ACP & Agent Skills (Avoid Spec Confusion):**
   - **ACP Collision:** Use **Zed + JetBrains' Agent Client Protocol** (`agentclientprotocol.com`, Apache-2.0, JSON-RPC 2.0 over `stdio`) for local editor/orchestrator-to-coding-agent sessions. IBM BeeAI's REST-based "Agent Communication Protocol" (also nicknamed ACP) **merged into Linux Foundation's A2A in mid-2025** and was archived.
   - **Agent Skills Collision:** **`agentskills.io` (`SKILL.md`)** is a repo/local **progressive-disclosure playbook bundle** (`SKILL.md` YAML+Markdown + `scripts/`, `references/`, `assets/`) consumed by an agent's LLM loop—ideal for packaging both coding conventions and **non-code workflows (e.g., `kdp-epub-publish/SKILL.md`, `youtube-ffmpeg-pipeline/SKILL.md`)**. By contrast, **A2A `AgentSkill`** is a **network-level JSON discovery schema** inside `/.well-known/agent-card.json` advertising remote capabilities to external orchestrators. Use *both* at their respective boundaries!

3. **A2A `v1.0.0` Breaking Changes (March 12, 2026):**
   - Adopted canonical `protojson` (`oneof` payloads instead of `kind` discriminators), uppercase task enums (`TASK_STATE_WORKING`, `TASK_STATE_COMPLETED`), renamed methods (`SendMessage`), multi-protocol bindings (`JSONRPC`, `REST`, `gRPC`), multi-tenancy, and **cryptographically signed Agent Cards**. Do not implement legacy `v0.3` schemas; target `v1.0.0` (with Dual-Version Agent Cards only if interoperating with older enterprise systems).

4. **OpenTelemetry GenAI Telemetry Cost Trap:**
   - `gen_ai.*` conventions (`invoke_agent`, `invoke_workflow`, `execute_tool`, W3C trace propagation in MCP `params._meta`, token attributes) remain **Development/Experimental** in `open-telemetry/semantic-conventions-genai`. Wrap instrumentation in a thin adapter and deploy **OTel Collector filtering & tail-sampling** so verbose multi-agent tool fan-out does not create runaway observability bills—while keeping PII/prompt capture strictly opt-in.

5. **Why `devcontainer.json` Alone Is NOT a Security Sandbox:**
   - Devcontainers share the host Linux kernel, bind-mount host filesystems, and lack native egress allowlists—making them great for reproducible *local* human-in-the-loop coding (`Git worktrees` + `devcontainer.json`), but unsafe for unattended cloud or untrusted multi-tenant runs.
   - Design a pluggable **`SandboxAdapter`** supporting: (a) **Git worktrees** (zero-overhead solo local), (b) **Devcontainers / Docker** (reproducible team local/CI), and (c) **Firecracker MicroVMs / gVisor / Kata** (E2B, Daytona, Modal, Cloudflare Sandboxes, or hardened K8s Agent Sandboxes) for unattended autonomous and multi-tenant SaaS execution.

---

## 5. Industry Risks: 2025–2026 Casualties, Consolidations, Relicensing & Platform Traps

No market study in December 2026 is complete without accounting for the extraordinary mortality, M&A velocity, and platform rug-pulls of the past 18 months. This history is the strongest possible argument for **never coupling your core architecture to a single vendor, IDE, cloud sandbox, or consumer OAuth token**.

### 5.1 Verified 2025–2026 Shutdown, Consolidation & Abandonment Ledger

| Entity / Project | Event Date | Verified Outcome | Architectural & Strategic Lesson |
| :--- | :--- | :--- | :--- |
| **Builder.ai** | May 2025 | **Bankrupt / Insolvent** (~$1.5B peak val; ~300% inflated revenue + "AI washing" audit; ~1,000 layoffs) | Avoid opaque "black-box AI factory" vendors; transparency and open source win long-term trust. |
| **Supermaven** | Nov 2024 → Late 2025 | Acquired by Cursor; standalone VS Code/Neovim plugins **sunset late 2025** | Single-feature IDE plugins get absorbed into full platforms. |
| **Windsurf (Codeium)** | Jul 2025 → Jun–Sep 2026 | $3B OpenAI deal collapsed → **$2.4B Google DeepMind** founder acqui-hire/license (Jul 11, 2025) → **Cognition acquired remainder** (Jul 14, 2025) → rebranded **Devin Desktop** (Jun 2, 2026); Cascade retired (Sep 8, 2026) | Acute vendor-survival & IDE lock-in risk even at $82M+ ARR. |
| **Sourcegraph Cody** | Jul 2025 → Nov 2026 | Cody Free/Pro sunset (Jul 23, 2025); **Amp** spun out (Dec 2, 2025); **complete Cody EOL announced Nov 9, 2026** (final shutdown Jan 31, 2027) | Legacy chat/autocomplete architectures were obsoleted by native agentic loops. |
| **Stravu Crystal** | Feb 2026 | **Deprecated** (replaced by MIT-licensed `Nimbalyst`) | Early 2025 worktree UIs churned rapidly. |
| **Jira Data Center** | Mar 30, 2026 | **New customer sales permanently ended**; tier expansions end Mar 2028; **hard EOL Mar 28, 2029** | Massive enterprise tailwind for self-hosted open-source boards & orchestrators. |
| **Anthropic OAuth Enforcement** | Jan–Apr 4, 2026 | **Hard block on Claude Pro/Max consumer OAuth** in third-party harnesses (`OpenCode`, `OpenClaw`, etc.) | **Never build product economics on consumer subscription arbitrage.** |
| **BloopAI / Vibe Kanban** | **Apr 10, 2026** | **Company shut down** (free-tier conversion failure); cloud team boards wound down w/ export (v0.1.44); repo stays community Apache-2.0 local-only | Pure local OSS kanbans with weak monetization fail; commercial path needs enterprise governance + managed compute. |
| **Roo Code** | **May 15, 2026** | **24k+★ VS Code extension archived/shut down**; Cloud/Router closed; pivoted to source-available Slack/GitHub cloud agent **Roomote** | IDE-only BYOK extensions struggle to monetize and survive without multi-surface/orchestration value. |
| **Aider (`Aider-AI/aider`)** | **May 22, 2026** | **Dormant** (~50.6k★; last release `v0.86.2` Feb 12, 2026; last commit May 22, 2026 by Paul Gauthier) | Single-maintainer bus-factor risk; lack of native MCP/multi-agent primitives left it behind. |
| **Continue.dev** | Jun 2026 | **Acquired by Cursor** (acqui-hire); Continue Hub shut down; Apache-2.0 repo archived after v2.0.0 | Thin BYOK IDE wrappers face intense consolidation pressure. |
| **Ona (ex-Gitpod)** | Jun → Oct 2026 | **Acquired by OpenAI** (Jun 2026); public `Ona Cloud` shut down **Oct 31, 2026** (Enterprise VPC only) | Cloud dev-env providers are being absorbed by frontier labs as agent sandbox backends. |
| **`gsd-build/get-shit-done`** | **Jun 26, 2026** | **Archived read-only** (~64k★) amid crypto-token & maintainer controversy; community forked to **`open-gsd/gsd-core`** (~12k★) | Supply-chain & maintainer-governance risk on viral npm prompt packs; keep specs plain Markdown in Git. |
| **Kilo Code** | Jul 2026 | **Acquired by Anaconda** (~28.4k★, MIT) | Even fast-growing MIT coding harnesses are being folded into enterprise ecosystems. |
| **Cursor (Anysphere)** | Aug 14 → Nov 30, 2026 | **Acquired by SpaceX ($60B all-stock)**; standalone Cursor brand retired Nov 30, 2026 → **Grok Build** (X Subscription) | Even the $1B+ ARR category leader changed corporate ownership, billing tiers, and subprocessors overnight. |
| **Augment Code (Assets)** | Oct 8, 2026 | **Harness acquired Cosmos, Auggie CLI, Context Engine & team** | Context-engine + delivery-graph convergence squeezing standalone coding SaaS. |
| **Google Jules** | Oct 29 → **Dec 31, 2026** | Read-only Nov 11, 2026; **permanently shuts down Dec 31, 2026** into **Google Antigravity** | First-party big-tech standalone experiments get consolidated rapidly. |
| **Conductor (Melty Labs)** | **Nov 4, 2026** | **Acquired by Meta** (Superintelligence Labs); Conductor Cloud shut Nov 20, 2026; desktop sunsetting | Closed-source local orchestrators carry sudden exit/shutdown risk. |
| **Cline (`cline/cline`)** | **Dec 16, 2026** | **Acquired by Replit (~$110M all-stock)**; Cline Credits/ClinePass sunset Jan 15, 2027; core remains Apache-2.0 | Reaffirms that Layer 4 harnesses must remain swappable adapters. |
| **OpenHands** | **Dec 2026** | **Acquired by micro1 (>$100M)** to power opt-in trajectory training data collection | Commercial owners of OSS agents may pivot incentives toward data monetization—watch opt-in defaults closely. |
| **Magic (`Magic.dev`)** | **Dec 2026** | Exited frontier coding-model race (turned down $10B offer), pivoted to alignment research (*Longrun*), **~1/3 staff laid off** | Frontier coding-model pretraining economics are unforgiving even at multi-billion scale. |
| **Focalboard / Devika / `gpt-engineer`** | 2025–2026 | **Archived / Dormant** (Focalboard archived by Mattermost; `gpt-engineer` CLI superseded by Lovable) | Never build adapters against unmaintained reference repos. |

### 5.2 Relicensing & "Rug-Pull" Precedents (2022–2026)

Open-source infrastructure builders must also guard against upstream licensing rug-pulls:
- **MinIO (2021 → 2025–2026 Escalating Rug-Pull & Archival):** Switched Apache-2.0 → AGPLv3 (2021) → stripped Web UI admin features (IAM, policies, lifecycle, replication) from Community Edition to push *AIStor* (**June 2025**) → stopped publishing free official Docker images/binaries (**October 2025**) → entered maintenance mode (**Dec 3, 2025**) and **archived `minio/minio` read-only in early 2026** (forcing migrations to Garage, SeaweedFS, Ceph RGW, or forks like `pgsty/silo`).
- **Redis & Elastic (SSPL Backlash → AGPL Return):** Both abandoned permissive licenses for SSPL/ELv2 (triggering **Valkey** and **OpenSearch** forks) and subsequently **added AGPLv3 back** (Elastic late 2024; Redis **April 2025**) to regain OSI open-source credibility.
- **HashiCorp (Aug 2023 BSL 1.1 → OpenTofu/OpenBao) & Akka (Sep 2022 BSL 1.1 → Apache Pekko):** Demonstrated that abrupt BSL relicensing on widely adopted developer foundations almost always triggers viable Linux/Apache Foundation forks.
- **Sentry (FSL-1.1) & n8n (SUL):** Proved that clear upfront **Fair Source** (2-year auto-conversion to Apache-2.0/MIT) or transparent **Open-Core (`Apache-2.0` core + commercial `ee/`)** avoids community betrayal while sustaining $100M+ ARR businesses.

### 5.3 Structural Platform Risks & Concrete Mitigations

1. **GitHub Agent HQ Control-Plane Gravity:** Because Agent HQ hosts Copilot, Claude Code, and Codex directly inside GitHub Issues/PRs, standalone **code-only, GitHub-only** orchestrators are squeezed severely (cf. BloopAI/Vibe Kanban's demise).
   - *Mitigation:* Differentiate aggressively where GitHub Agent HQ is structurally weak: **(a) self-hosted / air-gapped sovereign deployment**, **(b) Git-anchored spec-driven workflows (OpenSpec/spec-kit)**, **(c) true multi-repo portfolio triage & hard budget caps**, and **(d) multi-category non-code deliverables (KDP publishing, video production, marketing, ops)** that cannot live cleanly inside GitHub PRs.
2. **Foundation-Lab "Sherlocking":** Anthropic (Claude Code/Cowork), OpenAI (Codex/Ona/Symphony), and Google (Antigravity) continuously absorb thin UX wrappers.
   - *Mitigation:* Own the **vendor-neutral, multi-provider, multi-category coordination and governance layer** (the durable task model, spec-to-delivery state machine, HITL validation workflow, and audit/cost ledger)—never compete with foundation labs on building yet another proprietary single-vendor coding CLI.
3. **Upstream Vendor/Dependency Failure:**
   - *Mitigation:* Keep **100% of business truth in plain Markdown/JSON inside Git** (human-readable, zero vendor lock-in), enforce strict **adapter interfaces** across all 4 layers, run **CI license/SBOM audits** on every dependency (catching `NOASSERTION`, AGPL, EUPL, Commons Clause, SUL), and refuse consumer OAuth proxying.

---

## 6. Strategic Recommendations & Concrete Blueprint for This Project

Translating all five research pillars directly into actionable architecture, product, and commercial decisions for your open-source-first, self-hostable SaaS:

### 6.1 Positioning Statement (The Uncontested Wedge)
> **An open-source, self-hostable, human-in-control mission control for advancing a portfolio of software and non-software projects—anchored in Git specs, governed by hard budget and verification gates, and built on an extensible 4-layer adapter kernel so no board, orchestrator, agent, or model can ever lock you in.**

### 6.2 Recommended Architecture by Layer (v1 Reference Stack vs. Replaceable Adapters)

| Layer | Kernel Interface / Standard | Recommended Default Adapter (v1) | Secondary Plug-in Adapters (Roadmap) | Key Design Guardrail |
| :--- | :--- | :--- | :--- | :--- |
| **Core Kernel** | Canonical Task Model (`id`, `repo/project`, `category`, `spec_ref`, `deliverable_type`, `status`, `assigned_actor`, `acceptance_criteria`, `budget_cap_usd`, `actual_cost_usd`, `approval_history`) | Self-contained **Apache-2.0** server (Docker Compose / single binary + Postgres/SQLite) | Multi-tenant HA (`ee/` module) | **Zero proprietary lock-in:** bidirectional sync with Git Markdown so uninstalling the tool leaves clean specs & repos intact. |
| **L1: Specification** | `SpecAdapter` (reads/writes specs, deltas, & task DAGs in Git) | **Fission-AI/OpenSpec** (MIT; delta-spec brownfield fit + multi-repo Stores) | `github/spec-kit` (MIT), `BMAD-METHOD v7` (MIT), `Beads/Dolt` (MIT), plain Markdown | Spec truth always stays in Git (`specs/`, `changes/`, `tasks.md`). AI proposes decomposition; human approves before tasks enter `todo`. |
| **L2: Human Board** | `BoardAdapter` (modeled on **Linear AIG** states: `draft → spec_approved → todo → queued → active → awaiting_input → in_review → done`) | **Built-in lightweight Kanban UI** (zero extra infra for solo devs!) + **Plane adapter** (external HTTP/MCP — AGPL-safe!) | **GitHub Projects/Issues**, **Linear** (AIG/MCP), **Huly** (`huly-mcp-sdk`), **Jira** (MCP v2) | Human explicitly moves tasks to `todo` and is the final validator moving tasks to `done` (or can assign tasks to themselves). |
| **L3: Orchestration** | `OrchestratorAdapter` + `SandboxAdapter` + `BudgetGuard` | Native lightweight queue/router (assigns worker by `category`: `dev`, `frontend`, `kdp`, `video`, `ops`) + **Local Git Worktrees / Devcontainer** + **GitHub Actions** dispatch | **Firecracker MicroVMs** (E2B / Daytona / Modal / K8s), **A2A v1.0.0** remote agents, **Windmill** webhooks (for complex non-code DAGs) | Enforce **small verifiable task batch sizes**, mandatory automated verification/adversarial pre-review *before* human review, and **hard per-task dollar/token circuit breakers** via OTel GenAI. |
| **L4: Execution Agents** | `ExecutionAdapter` built on **ACP** (local coding CLIs), **MCP `2026-07-28`** (tools), **`AGENTS.md` + `SKILL.md`** (category playbooks), **Open Responses / BYOK** | **Coding:** `OpenCode` (MIT, native DeepSeek/BYOK) + `Claude Code` CLI + `Codex` CLI + `Gemini CLI` via repo-shared config<br>**Non-Code:** `Goose` (Apache-2.0 AAIF) / `Pi` SDK / Script+MCP workers packaged as `SKILL.md` bundles | `Cline CLI/@cline/sdk`, `OpenHands SDK`, `claude-code-router` (MIT), custom KDP (Pandoc/EPUB/Calibre) & Video (FFmpeg/Whisper/Remotion) category extensions | **Strict ToS compliance:** BYOK commercial API keys (with EU/US ZDR vs. Direct CN residency tags for DeepSeek) or user-owned local CLI execution. Never proxy consumer OAuth tokens. |

### 6.3 Recommended Licensing & Commercial Roadmap
1. **Day 1 License:** Release the **Kernel, Canonical Task Model, CLI, Adapter SDK, Built-in Single-User/Small-Team UI, and Core Adapters under `Apache-2.0`**. Avoid AGPL-3.0 on the core to prevent Fortune 500 procurement bans and encourage third-party category extensions (`kdp`, `video`, `marketing`, `devops`).
2. **Commercialization Path (When Ready):** Follow the validated **Open-Core + Managed Cloud + BYOK-First** blueprint (PostHog / Supabase / GitLab / OpenHands):
   - **Open Source (`Apache-2.0`, Self-Hosted):** Unlimited local/self-hosted solo & small-team use, 0%-markup BYOK, all standard L1–L4 adapters, open 0%-fee Adapter & Category Extension Registry.
   - **Managed Cloud SaaS (Solo / Pro / Team):** Zero-ops hosted control plane + **managed ephemeral MicroVM sandboxes** (billed transparently per compute minute) + optional prepaid multi-model convenience gateway (transparent ~5%–8% fee, 0% on BYOK).
   - **Enterprise Self-Hosted (`ee/` under Proprietary or `FSL-1.1-Apache-2.0`):** SAML/OIDC SSO, SCIM, granular multi-user RBAC (validator/executor/auditor roles), org-wide spend budgets, immutable compliance/audit exports, air-gapped VPC sandboxes, and EU/US ZDR provider enforcement policies.

---

## Appendix: Reconciliation with Preliminary Dec 28, 2026 Workspace Audit

This study resolves every open/unverified item flagged in Section 8 of [`automatisation-dev-etude-outils-2026-12-28.md`](../automatisation-dev-etude-outils-2026-12-28.md):

1. **Vibe Kanban / BloopAI Closure:** **Confirmed via primary sources.** BloopAI formally shut down commercial operations on **April 10, 2026** due to free-tier non-conversion; hosted cloud team boards wound down after a 30-day export window (v0.1.44). The Apache-2.0 repo remains available strictly as a community local-only tool.
2. **Licenses Previously Missing (`n/c` / `NOASSERTION`):**
   - `github/spec-kit` → **`MIT`** (verified).
   - `BMAD-METHOD` → **`MIT`** (verified, zero paywall).
   - `Aider-AI/aider` → **`Apache-2.0`** (verified; confirmed dormant since May 22, 2026, last release `v0.86.2` Feb 12, 2026).
   - `getpaseo/paseo` → **`Apache-2.0`** in repo (relicensed from AGPL-3.0; pin a post-relicense SHA and verify root `LICENSE`).
   - `Tencent/LoopForge` → **`MIT`** (verified; NOT GPL-like).
   - `eyaltoledano/claude-task-master` → **`MIT + Commons Clause`** (**CRITICAL catch:** non-OSI source-available; do not embed in a commercial SaaS).
3. **Plane AI / Agent Capabilities:** Confirmed **official `makeplane/plane-mcp-server`**, REST/webhooks, mature multi-user RBAC, and **self-hosted BYOM (vLLM/Ollama/OpenAI-compatible)** in Enterprise Edition. Keep strictly external over HTTP/MCP due to **AGPL-3.0**.
4. **DeepSeek Real-World Support & Compliance:** Confirmed native support in **OpenCode** (DeepSeek V4.1 Flash / V4 Pro), **OpenHands**, **Goose**, **Cline**, **Pi**, and via **claude-code-router** (MIT); however, **direct DeepSeek API (China-hosted) is GDPR non-compliant for EU personal data and lacks ZDR guarantees**—route production/EU workloads through **Fireworks AI, Together AI, AWS Bedrock, Azure AI Foundry, Google Vertex AI, or OpenRouter ZDR**.
5. **Late-2026 M&A Alerts Affecting Dec 28 Shortlist:**
   - **Cline** was acquired by **Replit on December 16, 2026** (hosted Cline Credits/ClinePass sunset Jan 15, 2027; core stays Apache-2.0).
   - **OpenHands** was acquired by **micro1 in December 2026** (>$100M, pivoting commercial focus toward opt-in agent trajectory training data).
   - **`gsd-build/get-shit-done`** was archived read-only June 26, 2026 (crypto-token controversy); active MIT fork is **`open-gsd/gsd-core`**.
   - **Major 2026 additions not in the Dec 28 note:** **`Paperclip`** (~125k★ MIT, multi-user multi-category Docker+Postgres orchestrator), **`obra/superpowers`** (~346k★ MIT, SDD+TDD skills), **`gastownhall/beads`** (~30k★ MIT, Dolt-backed task graph), **`OpenAI Symphony`** (~28.8k★ Apache-2.0, Elixir/OTP tracker-polling daemon), and **`Huly`** (~27k★ EPL-2.0, self-hostable board with `huly-mcp-sdk`).

---

### Primary Source Index (Representative Domains Verified Dec 31, 2026)
- **Commercial Platforms:** `cognition.com`, `devin.ai`, `factory.com`, `github.com`, `jules.google`, `antigravity.google`, `openai.com`, `claude.com`, `ampcode.com`, `augmentcode.com`, `kiro.dev`, `replit.com`, `warp.dev`, `cosine.sh`, `dealroom.co`, `techcrunch.com`, `prnewswire.com`, `businesswire.com`, `forbes.com`, `sec.gov`, `qz.com`.
- **OSS Orchestrators, SDD & Boards:** `vibekanban.com`, `openspec.dev`, `speckit.org`, `bmadcode.com`, `tessl.io`, `plane.so`, `linear.app`, `atlassian.com`, `huly.io`, `paperclip.ing`, `goose-docs.ai`, `windmill.dev`, `paradev.com`, `nimbalyst.com`, `github.com`, `npmjs.com`.
- **Surveys & Empirical Studies:** Stack Overflow Developer Survey 2025 & 2026 (`stackoverflow.co`), METR RCT (`metr.org`), Google Cloud DORA 2025 & 2026 ROI (`dora.dev`), GitHub Octoverse 2026 (`github.com`), JetBrains Ecosystem 2025 & Mid-2026 (`jetbrains.com`), Anthropic *2026 Agentic Coding Trends Report* (`anthropic.com`), Faros AI (`faros.ai`), LinearB 2026 Benchmarks (`linearb.io`), GitClear (`gitclear.com`), CodeRabbit (`coderabbit.ai`), Veracode (`veracode.com`), Apiiro (`apiiro.com`), Thoughtworks / Martin Fowler (`martinfowler.com`).
- **Standards & Governance:** Agentic AI Foundation / Linux Foundation (`linuxfoundation.org`, `aaif.io`), MCP (`modelcontextprotocol.io`), A2A (`a2a-protocol.org`), ACP (`agentclientprotocol.com`), `agents.md`, `agentskills.io`, OpenTelemetry (`opentelemetry.io`), `ag-ui.com`, `openresponses.org`, `fair.io`.
