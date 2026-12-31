# AI development automation — market study (merged reference)

**Date:** 31 December 2026 · **Status:** research, no decision validated · **Not legal advice.**

This document merges two independent studies run on the same brief on 31 December 2026:

- **Study A (Claude):** six parallel research notes plus a synthesis — [reports/AI dev automation market study.md](reports/AI%20dev%20automation%20market%20study.md). Its six raw research notes were removed after synthesis (still in Git history).
- **Study B (Gemini Deep Research):** [reports/market-study-ai-dev-automation-2026-12.md](reports/market-study-ai-dev-automation-2026-12.md).

Both source reports keep their inline citations; this document cites them as **[A]** and **[B]**. It supersedes the preliminary study of 2026-12-28 (removed; still in Git history), whose errors are listed in section 10.

**Confidence markers**

| Marker | Meaning |
|---|---|
| ✔ | Found by both studies, or spot-checked live on 2026-12-31 |
| ◐ | Found by one study only; plausible but not cross-checked |
| ✘ | The studies disagree, or a spot check contradicted a claim |

---

## 1. Executive summary

1. **No product covers the whole loop** ✔. The loop is: human-approved spec → AI breakdown into tasks → human moves tasks to *todo* → AI routes each task to an agent by category → agent executes → human (or AI) validates, across a portfolio of repos. Commercial agents start from an existing ticket and stop at a pull request. Open-source agent boards cover two or three layers. None takes specs as input, and none routes work by category.
2. **The bottleneck is human verification, not code generation** ✔. Agents started over 40% of GitHub PRs in September 2026, AI PRs wait several times longer for review, and most developers keep agents "on a leash". A tool built around cheap, spec-linked human validation matches how developers actually work.
3. **The layers below the work item are being commoditised or absorbed** ✔. In 2026 Cursor was sold to SpaceX (now Grok Build), Google Jules shut down, Conductor was acquired by Meta, Bloop (Vibe Kanban) closed, Roo Code closed, and Continue was acqui-hired. Swappable adapters are a selling point, not just an engineering preference.
4. **There is no open standard for the task itself** ✔. MCP, ACP, A2A, AGENTS.md and Agent Skills cover tools, agents and context, but nothing describes a backlog item with its spec link, acceptance criteria, gates and cost. The project's published task schema is its most defensible asset.
5. **Licensing is the one decision that cannot be quietly revised later** ✔. The studies disagree on which license to choose (section 7); both agree it must be decided before the repository goes public.

**Positioning that emerges from both studies:**

> An open-source, self-hostable, human-in-control control plane for advancing a portfolio of projects — anchored in Git specs, governed by verification gates and hard budgets, and built on swappable adapters so that no board, orchestrator, agent or model vendor can lock the user in.

---

## 2. The four layers and the kernel

| Layer | Responsibility | Lives in |
|---|---|---|
| Kernel | Task model, state machine, category routing, gates, cost ledger | The product itself |
| L1 Specification | Specs, design, acceptance criteria, task breakdown | Git (OpenSpec first) |
| L2 Human board | Portfolio view, statuses, assignment, review queue, multi-user | The product's own board, synced to external boards |
| L3 Orchestration | Queue, isolation (worktree / container / microVM), retries, CI feedback, budgets | Kernel + executor adapters |
| L4 Execution | Coding agents, non-code workers, model providers | Agent adapters (ACP / CLI / SDK), BYOK providers |

---

## 3. Competitive landscape

### 3.1 Commercial autonomous coding agents

All are proprietary. Prices are omitted on purpose: both studies took them from third-party sites that contradict each other, and token-based billing changed most plans in 2026 ✔.

| Product | Status (Dec 2026) | Covers | Bring your own key/model | Self-host | Notes |
|---|---|---|---|---|---|
| GitHub Copilot coding agent + Agent HQ | Active | L2–L4 | Partial (IDE/CLI) | No (SaaS) | Issues can be assigned to Copilot, Claude or Codex — GitHub-hosted agents only, paid Copilot plans ✔ |
| Devin (Cognition), incl. Devin Desktop (ex-Windsurf) | Active | L3–L4 | No | Enterprise VPC | Posts a plan before starting; Windsurf rebrand ◐ |
| Factory (Droids) | Active | L3–L4 | Yes | VPC / air-gapped | Most open commercial option on models ✔ |
| OpenAI Codex (cloud / CLI / app) | Active | L3–L4 | CLI only | CLI only | CLI is Apache-2.0; cloud requires a ChatGPT plan ✔ |
| Cursor → **Grok Build** | Renamed 30 Nov 2026 after SpaceX deal | L3–L4 | Tier-gated | No | ✔ |
| Claude Code (CLI / cloud / Actions / SDK) | Active | L3–L4 | Claude models only (API, Bedrock, Vertex) | CLI/SDK local | **Proprietary**; strongest human-in-the-loop controls (plan mode, checkpoints, hooks) ✔ |
| Google Jules | **Shuts down 31 Dec 2026** → Antigravity | L4 | No | No | ✔ |
| Amp (spun out of Sourcegraph) | Active | L3–L4 | Yes, 0% markup | Self-hosted runners | ✔ |
| AWS Kiro | Active | L1, L3–L4 | Bedrock only | No | Spec-first (`requirements.md`, `design.md`, `tasks.md`) ✔ |
| Augment Code | Assets acquired by Harness (Oct 2026) ◐ | L3–L4 | No | No | |
| Replit Agent | Active | L3–L4 | Enterprise | Enterprise | Reportedly acquired Cline (see 3.2) ✘ |
| Warp Oz, Cosine, Poolside, Ona (ex-Gitpod, acquired by OpenAI) | Active / enterprise | L3–L4 | Varies | Enterprise | ◐ (study B only) |
| Tembo, Cyrus | Active | L3 | Wrap other agents | Yes | ◐ (study A only) |

**Takeaway** ✔: commercial products own execution; the board stays in Linear, Jira or GitHub. None owns the spec-to-validation loop or a cross-repo portfolio view.

### 3.2 Open-source orchestrators, agent boards and execution agents

Star counts for the newest projects look inflated; health is judged on contributors and push activity ✔.

| Project | License | Covers | Health / status | Relevance |
|---|---|---|---|---|
| **kdlbs/kandev** | AGPL-3.0 | L2–L3 | 1.4k★, 119 contributors, very active | **Closest match**: board, review gates, different agent per step, multi-repo, executors, ACP, plugins. No spec layer; AGPL ✔ |
| **paperclipai/paperclip** | MIT | L2–L3 | 125.5k★ (checked), created 2026 | Only project with role/category agents (incl. non-code), budgets, approvals, RBAC, Docker+Postgres. Pitched as "autonomous companies" ✔ |
| **Tencent/LoopForge** | MIT | L2*–L3 | ~7.3k★, 29 contributors | Strongest explicit human approval gates, Docker sandboxes, RBAC; chat-driven, no board ✔ |
| OrchestratorInc/agent-orchestrator | Apache-2.0 | L2*–L3 | 16k★, 173 contributors, created Feb 2026 | CI-failure-back-to-owner loop, 35–45 agent adapters; lanes come from PR/CI state, not a human todo ✔ |
| getpaseo/paseo | Apache-2.0 | L3 | 29k★, 368 contributors | Plugins, SDK, MCP server; GitHub shows NOASSERTION because of a custom preamble ✔ |
| ParadevAI/Paradev | MIT (ex-ELv2) | L2–L3 | 17.7k★ | Team features in paid cloud ✔ |
| **openai/symphony** | Apache-2.0 | L3 | 28.8k★ (checked), **last push Sep 2026** | Daemon that polls an external tracker, provisions workspaces, runs agents per `WORKFLOW.md`. Validates separating board from orchestration ◐ |
| **gastownhall/beads** | MIT | L1*–L3 | 30k★ (checked), active | Versioned task dependency graph (Dolt) with CLI and MCP; candidate if `tasks.md` is too thin ◐ |
| gastownhall/gastown | MIT | L3 | ~19k★ | Multi-tier escalation to a human ◐ |
| generalaction/emdash | Apache-2.0 | L2*–L3 | ~6k★ | Tracker sync (Linear/Jira/GitHub) ◐ |
| BloopAI/vibe-kanban | Apache-2.0 | L2–L3 | Company shut down 10 Apr 2026; community-maintained | ✔ (primary source) |
| cline/kanban | Apache-2.0 | L2–L3 | Research preview, quiet since Nov 2026 | ✔ |
| emanuele-em/kanzo | AGPL-3.0 | L2 | Solo, ~2 months old | Single-binary idea worth keeping ✔ |
| Conductor (Melty Labs) | Closed | L3 | Acquired by Meta 4 Nov 2026, winding down | ✔ |
| Crystal → Nimbalyst | MIT | L1–L3 | Crystal dormant; Nimbalyst active | ✔ |
| Terragon | — | L3 | Shut down | ◐ (A) |
| Windmill | AGPL-3.0 + EE | L3 | Mature | Best non-code pipelines (FFmpeg, publishing) and approval pages; keep external ◐ |
| **Execution agents** | | | | |
| OpenCode (`anomalyco/opencode`) | MIT | L4 | ~230–238k★, leader | Headless (`opencode run`, `opencode serve`), repo config, widest provider support incl. DeepSeek ✔ |
| Codex CLI | Apache-2.0 | L4 | Active | `codex exec` ✔ |
| Claude Code | **Proprietary** | L4 | Active | Only as the user's own unmodified install ✔ |
| Pi (`earendil-works/pi`) | MIT | L4 + SDK | ~130k★ | Embeddable minimal agent core, unified LLM API ✔ |
| Goose (`aaif-goose/goose`) | Apache-2.0 | L4 | AAIF-governed | General-purpose recipes, 85+ providers ✔ |
| OpenHands | MIT core | L3–L4 | 96.7k★ (checked), active | Acquisition by micro1 ✘ (see section 9) |
| Cline | Apache-2.0 | L4 | Acquisition by Replit ✘ | |
| Aider | Apache-2.0 | L4 | **Dormant** — last release v0.86.0 (Aug 2025), last push May 2026 (checked) | Do not build on ✔ |
| Roo Code | Apache-2.0 | L4 | Archived May 2026 | ✔ |
| Crush (Charm) | FSL-1.1-MIT | L4 | Active | Source-available, not open source ◐ |

**Takeaway** ✔: nothing has a spec stage or routes tasks by category. Three adapter slots are validated by the market: **agent**, **executor/sandbox**, **board/tracker**. ACP is becoming the standard way to wrap agent CLIs.

### 3.3 Spec-driven development tools (L1)

| Tool | License | Status | Fit |
|---|---|---|---|
| **Fission-AI/OpenSpec** | MIT | 78k★, v2.5.0 (29 Dec 2026) | **First adapter** ✔. Fixed layout (`openspec/specs/`, `changes/<id>/{proposal.md, design.md, tasks.md, specs/}`), strict Markdown grammar, delta specs. `tasks.md` has no ids, dependencies or assignees — the kernel needs its own task metadata. Multi-repo "Stores" in beta ◐. Telemetry on by default; pin versions |
| github/spec-kit | MIT | ~158k★ | Second adapter ✔ |
| BMAD-METHOD | MIT (API says NOASSERTION) | v7 ◐ | Rich roles, heavy ceremony ✔ |
| obra/superpowers | MIT | **346k★ (checked)** | Spec → plan → strict TDD → review, packaged as skills. Shows demand for executable discipline ◐ |
| AWS Kiro | Proprietary | Active | Import format only ✔ |
| task-master | **MIT + Commons Clause** | Last release Mar 2026 | **Do not bundle**: forbids selling services built on it ✔ |
| spec-kitty | EUPL-1.2 | Latest release v3.2.7 | Network copyleft; external CLI only ✔ |
| spec-workflow-mcp | GPL-3.0 | Active | External MCP only ✔ |
| get-shit-done | MIT | **Archived** (fork: `open-gsd/gsd-core` ◐) | ✔ |
| Tessl | Proprietary | Funded | Registry of versioned specs/skills ✔ |

### 3.4 Boards with agent support (L2)

| Board | License | Self-host | Agent model | Fit |
|---|---|---|---|---|
| GitHub Issues/Projects | Proprietary | No | Copilot / Agent HQ (hosted agents only) | **First sync adapter** (zero infra) ✔ |
| Plane | AGPL-3.0 CE + commercial | Yes | Native Agents since Sep 2026 (OAuth apps, agent runs, elicitation), MCP server | Second adapter, **API only, never embedded**. Paid self-host has a 10-seat minimum ◐; agents on free CE unconfirmed ✔ |
| Linear | Proprietary | No | Agent Sessions / interaction guidelines — the reference model | Later, for teams ✔ |
| Huly (`hcengineering/platform`) | EPL-2.0 | Yes (heavy: 8–16 GB RAM) | MCP SDK, agent identities | Alternative to Plane with weaker copyleft ✔ |
| Jira + Rovo | Proprietary | Data Center sales ended Mar 2026 ◐ | Rovo agents, MCP | Not a target |
| Kanboard | MIT | Yes | None | Only mature MIT board ◐ |
| Vikunja, Planka, Leantime | AGPL / non-OSI / AGPL | Yes | REST only | Minimal ◐ |
| Focalboard | MIT | — | — | Dead ✔ |

**Takeaway** ✔: Linear and Plane converged on the same agent pattern: **run → streamed activities → question to the human → terminal state**. The kernel's board-adapter interface should mirror it.

---

## 4. Market evidence and gaps

### 4.1 Evidence

| Source | Finding | Confidence |
|---|---|---|
| GitHub Octoverse 2026 | >40% of September 2026 PRs started by agents (17% in March) | ✔ (both via secondary coverage) |
| Stack Overflow 2026 | 63% rarely/never let agents run on autopilot; ~48% trust AI only when easily verifiable; agent use at work 31% → 59% | ✔ |
| JetBrains 2026 | ~90% use agents weekly; 58% spend more time reviewing agent code | ✔ (secondary) |
| LinearB 2026 (8.1M PRs) | AI PRs wait 4.6–5.3× longer for review; 32.7% merge within 30 days vs ~84% for human PRs | ◐ (B) |
| Faros AI | High-AI teams: +154% PR size, +91% review time, no company-level DORA gain | ◐ (B) |
| METR | 2025 RCT: experienced devs 19% slower with AI; 2026 update ~18% faster with wide uncertainty | ✔ |
| DORA 2025/2026 | Small batch size decides whether AI helps or hurts stability | ◐ (B) |
| HN thread (471 comments) | "I do not want to be a QA tester for an LLM" — review is the new bottleneck | ◐ (A) |
| Incidents | Agents deleted production databases (Replit 2025, PocketOS and DataTalks.Club 2026) | ✔ |
| HN sentiment analysis | Users switch harnesses often (Claude Code → Codex the largest flow); OpenCode and Pi praised for model choice | ◐ (A, single LLM-labelled analysis) |

### 4.2 Gaps a new entrant can occupy ✔

1. **Cross-repo portfolio board.** Dashboards see all projects but execute nothing; runners execute but one repo at a time. Nobody answers "what should agents do next, given my limited review time?"
2. **Gates that make verification cheap.** Small tasks, each linked to a spec requirement, with acceptance criteria and automated checks (tests, adversarial review agent) run *before* the human sees the diff.
3. **Agent- and model-agnostic execution with the user's own keys (BYOK).** Survives vendor churn and billing changes.
4. **Per-category permissions and hard budgets.** No production credentials by default; spending caps per task, category and project; cost recorded per task.
5. **Solo → team without a cliff** ◐ (B). Start single-user locally, grow into self-hosted multi-user (validator / executor / observer roles), then a hosted SaaS.

**Avoid as the main pitch** ✔: "run N agents in parallel" (crowded; its best-funded players died in 2026), a generic AI kanban, full autonomy. **Non-code categories** (KDP books, video) are good proof of extensibility, but there is no evidence of demand for one tool doing both — lead with development.

---

## 5. Standards and kernel boundaries

Most standards now sit under the **Agentic AI Foundation** (Linux Foundation, launched 9 Dec 2025) ✔.

| Boundary | Standard | Maturity | Use |
|---|---|---|---|
| Kernel → coding agent | **ACP** (Agent Client Protocol, Zed + JetBrains; JSON-RPC over stdio) | Production over stdio; remote still in progress ✔ | One generic ACP client; **fallback** to each agent's headless CLI |
| Agent → kernel, tools | **MCP** revision 2026-07-28 (stateless) | Stable ✔ | Expose the kernel as an MCP server: read task, update status, post artifact, request approval. Act as a **policy gateway** (per-task tool allowlists, token audience checks) — public MCP servers are often insecure ◐ (B) |
| Remote agents | **A2A v1.0** (Mar 2026) | Stable ✔ | Reuse its task-state vocabulary now; wire protocol later, optional |
| Repo context | **AGENTS.md**, **Agent Skills (SKILL.md)** | De facto stable ✔ | Shared repo config; **SKILL.md as the packaging format for category extensions**, code and non-code ◐ (B) |
| Sandbox | Git worktree → Dev Containers/Docker → microVM (Firecracker, gVisor; E2B, Daytona…) | Mature ✔ | `SandboxAdapter`. **A devcontainer is not a security boundary** for unattended runs ◐ (B) |
| Cost & tracing | OpenTelemetry GenAI (`gen_ai.*`) | Experimental ✔ | Behind an internal wrapper; pin the version |
| Kernel ↔ web UI | AG-UI | Maturing ◐ (B) | Optional, for live agent streams |
| Kernel ↔ board | **None** | — | One adapter per board |
| The task itself | **None** | — | **Define and publish our own schema** |

**Backend language note** ✔: the Rust MCP SDK supports the 2026-07-28 revision only in beta; Python and C# are fully supported. Not a blocker (MCP is JSON-RPC), but relevant to the Rust > Python > C# preference.

### 5.1 Starting point for the task schema

Fields proposed by study B, completed with study A: `id`, `project/repo`, `category`, `spec_ref` (requirement id), `deliverable_type`, `status`, `assignee` (human or agent profile), `acceptance_criteria`, `budget_cap`, `actual_cost`, `approval_history`, `artifacts`.

Draft status cycle (B), to align with A2A states and Linear/Plane agent runs:

```
draft → spec_approved → todo → queued → active ⇄ awaiting_input → in_review → done
                                            ↘ failed / canceled
```

Human-owned transitions: `draft → spec_approved`, `→ todo`, `in_review → done`. A category maps to an **agent profile**: harness, model, skills, permission profile, budget.

---

## 6. First adapters (v1, YAGNI)

| Layer | Default | Next | Guardrail |
|---|---|---|---|
| L1 Spec | **OpenSpec** | spec-kit; Beads if a task graph is needed | Truth stays in Git; AI proposes the breakdown, a human approves it |
| L2 Board | **The product's own board** | GitHub Issues sync → Plane (API) → Linear / Huly | The portfolio view and gates are the product; external boards are sync targets, not the system of record |
| L3 Orchestration | **Thin kernel state machine** + local git worktree | Dev Container → GitHub Actions → microVM | Study kandev, agent-orchestrator, LoopForge and Symphony for design; do not depend on them |
| L4 Execution | **OpenCode, Claude Code, Codex** via ACP / headless CLI | Goose or Pi for non-code; LiteLLM or OpenRouter as model router when needed | BYOK only; Claude Code as the user's own unmodified install; DeepSeek via its official Anthropic-compatible endpoint or a Western host (section 8) |

**Study B's divergence on the board** ✘: B lists Plane next to the built-in board and GitHub as secondary, while also calling GitHub a "mandatory day-one adapter". Study A's order (own board → GitHub → Plane) is kept: GitHub costs no infrastructure and matches the solo, many-repos starting point.

---

## 7. Business model and license

### 7.1 Business model ✔

- **Works:** open core + paid hosted cloud + enterprise features (SSO, SCIM, audit, approval policies, air-gap). Examples: GitLab, Supabase, PostHog, n8n, Langfuse, Plane, Sentry.
- **Works badly:** open-source agents living on BYOK or inference resale (Roo Code closed, Continue absorbed, Cline sold). Value sits in orchestration, approvals, multi-repo state and integrations.
- **Plugin marketplace:** a distribution channel, not an early revenue source. Launch an open, free extension registry; monetise much later if ever.
- **Go-to-market:** a runnable Show HN (`docker compose up`, no signup), then 3–10 design partners (solo developers and small agencies with many repos). Expect 1–3% free-to-paid conversion of *active* users. Name the first persona now: the solo developer with a portfolio of repos.

### 7.2 License — the open decision ✘

| Option | For | Against | Recommended by |
|---|---|---|---|
| **Apache-2.0 core + `ee/` folder** (proprietary or FSL) | Maximum adoption; explicit patent grant; no enterprise procurement bans; community contributions need no CLA | No protection against cloud resellers | **Study B** |
| **AGPL-3.0 core + MIT/Apache SDK + CLA** | Still OSI open source; deters resellers; keeps a dual-license path | Many large companies ban AGPL; dual licensing requires a **CLA** (a DCO is not enough) from the first external PR | **Study A** |
| FSL for the core | Blocks competitors for 2 years, then Apache | Not open source; contradicts "open source first" | Neither |

**Merged recommendation:** **Apache-2.0 core, SDK and adapters, with paid features isolated in `ee/`.** It fits the stated goals best: open source first, companies invited to test, business model still open. The risk of a reseller hosting the project is lower than the risk of enterprises refusing an AGPL tool. Rules in every case:

- decide before the repository goes public, and publish a commitment that the core stays open;
- choose CLA or DCO before the first external contribution;
- keep the plugin SDK permissive.

---

## 8. Risks to design around

### 8.1 Provider terms of service ✔

- **Anthropic:** third-party products may not offer Claude.ai login or route requests through users' Free/Pro/Max subscriptions, nor store those credentials (enforced Jan–Apr 2026). Allowed: the user runs the unmodified Claude Code binary with their own account or API key. The product may not use "Claude" or "Anthropic" in its name.
- **OpenAI / Google:** consumer subscriptions are not for multi-user or hosted proxying; hosted use needs API keys. OpenAI cut model access for Cursor; Google moved most Gemini CLI users to a closed tool.
- **DeepSeek** ◐ (B): the direct API is operated from mainland China, with no zero-retention or no-training guarantee; European data protection authorities consider it problematic for personal data. For EU users or sensitive repos, route DeepSeek models through a Western host (Fireworks, Together, Bedrock, Azure, Vertex, OpenRouter with zero-retention filters). Tag each provider adapter with its data residency.
- **Anti-distillation clauses** ◐ (B): never use customer traces from frontier APIs to train a competing model.

**Design rule:** BYOK API keys by default; the user's own official CLI as an opt-in adapter; no subscription-token handling in the hosted product, ever.

### 8.2 License contamination ✔

| Component | License | Safe pattern |
|---|---|---|
| Plane, kandev, kanzo, claude-squad, Vikunja, Windmill | AGPL-3.0 | Separate process over HTTP/MCP, unmodified |
| spec-workflow-mcp | GPL-3.0 | User-installed external MCP server |
| spec-kitty | EUPL-1.2 | External CLI subprocess |
| task-master | MIT + Commons Clause | Optional user-side adapter, never bundled |
| n8n | Sustainable Use License | Never embed |
| Planka | Non-OSI "fair use" | External only |
| LiteLLM | MIT except `enterprise/` | Use the MIT part |
| Repos shown as NOASSERTION | Unknown | Read the LICENSE file; pin the verified commit |

**Rule:** every adapter runs out of process (MCP, HTTP, subprocess). This is also the GPL plugin firewall. Run a license scanner in CI.

### 8.3 Other risks

- **Dead or dying projects** ✔: get-shit-done, Aider, Focalboard, Crystal, Terragon, Conductor, Roo Code, Continue; Vibe Kanban community-only.
- **Ownership changes** ✘: Cline and OpenHands acquisitions are reported but not confirmed by study A. Either way they stay replaceable adapters.
- **Protocol churn** ✔: MCP 2026-07-28 was breaking; ACP has a v2 draft; OTel GenAI is unstable. Pin a protocol version per adapter.
- **Agent safety** ✔: no production credentials by default; destructive actions require an explicit human gate.
- **Platform gravity** ◐ (B): GitHub Agent HQ squeezes GitHub-only, code-only orchestrators. Differentiate on self-hosting, spec-driven flow, portfolio triage, budgets and non-code categories.
- **Data lock-in:** keep all business truth in plain Markdown/JSON in Git; uninstalling must leave clean repos and specs.

---

## 9. Where the two studies disagree

| Topic | Study A | Study B | Resolution |
|---|---|---|---|
| Core license | AGPL + CLA | Apache-2.0 + `ee/` | Apache + `ee/` recommended (7.2); **user decision** |
| Board order | Own board → GitHub → Plane | Own board + Plane; GitHub secondary (but also "mandatory") | A's order kept (section 6) |
| Aider last release | v0.86.0, Aug 2025 | v0.86.2, Feb 2026 | **A is right**: GitHub's latest release is v0.86.0 (checked 2026-12-31) |
| Cline acquired by Replit | Reported, unconfirmed | Stated as fact (16 Dec 2026, ~$110M) | Unverified |
| OpenHands acquired by micro1 | Single tracker claim | Stated as fact (>$100M) | Unverified |
| Paperclip | Autonomous-company tool, opposite of human-gated | Closest multi-category orchestrator, multi-user | Both true: closest *model*, different *philosophy* |
| Symphony status | Not covered | "Active" | Last push Sep 2026 (checked) — slowing |
| Tone and certainty | Flags unverified claims | Says "all verified", but contains at least one error | Treat B's precise figures (ARR, valuations, prices) as estimates |

---

## 10. Corrections to the preliminary study (2026-12-28)

| # | Preliminary claim | Correction |
|---|---|---|
| 1 | spec-kit, BMAD licenses unknown | Both MIT ✔ |
| 2 | Aider license unknown | Apache-2.0; dormant (last release Aug 2025) ✔ |
| 3 | task-master as a neutral brick | MIT + Commons Clause — not open source, do not bundle ✔ |
| 4 | get-shit-done dormant | Archived ✔ |
| 5 | Paseo license unclear | Apache-2.0 ✔ |
| 6 | LoopForge "GPL-like" | MIT ✔ |
| 7 | Vibe Kanban closure unconfirmed | Confirmed by Bloop's own post (10 Apr 2026) ✔ |
| 8 | Huly as `hardcoreeng/huly`, license unknown | `hcengineering/platform`, EPL-2.0 ✔ |
| 9 | GitHub cannot assign tasks to agents | It can (Copilot, Claude, Codex) — hosted agents, paid plans only ✔ |
| 10 | Plane agent features unverified | Native Agents since Sep 2026 + MCP server ✔ |
| 11 | DeepSeek needs claude-code-router | Official Anthropic-compatible endpoint exists ✔ — but see the data-residency risk (8.1) |
| 12 | Architecture C tools all single-user, all from 2026 | kandev, LoopForge, Paperclip have team features; Paseo and Paradev date from Oct 2025 ✔ |
| 13 | kandev "young, Go, AGPL" | Closest match to the workflow; AGPL is the blocker ✔ |
| 14 | Missing projects | Paperclip, superpowers, Beads, Symphony, Gas Town, Emdash, SoduWork, openrig, omnigent ✔ |
| 15 | OpenCode / Goose locations | `anomalyco/opencode`, `aaif-goose/goose` ✔ |
| 16 | Claude Code as an open runner | Proprietary; subscription logins must never be intermediated ✔ |
| 17 | agent-orchestrator "most complete for L3" | Active but young; study for design ✔ |
| 18 | spec-kitty v4.0.0rc9 | Latest release v3.2.7 ✔ |
| 19 | Architecture B: Plane as board of truth | The product's own board is the system of record; Plane and GitHub are sync adapters ✔ |
| 20 | Commercial landscape, standards, business model missing | Covered in this document |

---

## 11. Unverified claims

Re-check before any of these drives a decision.

- All commercial prices and plan allowances.
- Funding, ARR and valuation figures (both studies rely on aggregators such as Sacra, GetLatka, FundedIQ).
- Cline → Replit and OpenHands → micro1 acquisitions; Augment → Harness; Ona → OpenAI.
- Windsurf → Devin Desktop rebrand details; Codex token-credit switch date.
- ACP registry size and v2 draft; Claude Code reaching ACP only through an adapter.
- Plane Agents on the free self-hosted edition.
- Headless flags and config filenames of each CLI.
- Survey figures quoted via secondary coverage (JetBrains, Octoverse); LinearB, Faros and DORA figures (B only).
- Jira Data Center end of sales (B only).
- DeepSeek GDPR position of European authorities (B only).
- Whether API-only integration with AGPL services stays outside the network clause — needs a lawyer.
- Amazon KDP rules on AI-generated content (not checked).

---

## 12. Decisions for the user

| # | Decision | Recommendation |
|---|---|---|
| D1 | Core license | **Decided: Apache-2.0** ([ADR 0002](docs/decisions/0002-license.md)) |
| D2 | Contributor policy | **Decided: DCO** ([ADR 0002](docs/decisions/0002-license.md)) |
| D3 | First persona | Solo developer with a portfolio of repos |
| D4 | First specification artifact | The task schema and its state machine, written in OpenSpec format (the project uses its own spec layer from day one) |
| D5 | Project name | **Decided: dothelm** ([ADR 0001](docs/decisions/0001-project-name.md)) |
