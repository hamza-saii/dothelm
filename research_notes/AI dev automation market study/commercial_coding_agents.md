# Commercial / Hosted Autonomous AI Coding Agents (status as of 31 Dec 2026)

> Method note: ~17 web searches/fetches on 31 Dec 2026. Most pricing sources found are third-party review/SEO sites, often contradicting each other; official pricing pages were not fetched directly (budget). Every price below should be re-checked on the vendor page. Items marked **[unverified]** come from a single secondary source. Replit, Lovable and Bolt were not researched (see Gaps).

## Product-by-product snapshot (what each does, pricing, hosts, task intake, HITL, extensibility, lock-in, self-hosting, 2026 news)

### Takeaway
The market consolidated hard in 2026: Cursor was bought by SpaceX and renamed "Grok Build", Windsurf became "Devin Desktop", Google shut down Jules (today, 31 Dec 2026), and Amp spun out of Sourcegraph. Pricing moved almost everywhere from per-request/ACU units to token-based credits at API rates. Almost every vendor is GitHub-centric, takes work from issues/Slack/Linear/Jira, and returns a PR for human review.

### Cited Findings

**Devin (Cognition) + Windsurf / Devin Desktop**
- Cognition signed a definitive agreement to acquire Windsurf in July 2025; in June 2026 Windsurf was rebranded "Devin Desktop" — [Wikipedia: Cognition AI](https://en.wikipedia.org/wiki/Cognition_AI); [augmentable.ai](https://augmentable.ai/blog/devin-desktop-pricing)
- Self-serve tiers reported as Free, Pro $20/mo, Max $200/mo, Teams ~$80/mo (seat terms conflict between sources: "flat $80 shared credits up to 100 users" vs "$80 + $40/dev seat up to 200 users"), Enterprise custom — [aicoderscope](https://aicoderscope.com/blog/devin-review-2026/); [omidsaffari](https://omidsaffari.com/blog/devin-pricing); [usecarly](https://www.usecarly.com/blog/devin-pricing/)
- Self-serve ACU billing reportedly replaced by daily/weekly token quotas in March 2026 with overage at API list prices; ACUs remain only on Enterprise contracts. Older "$500/mo Team, 250 ACUs, $2.00–2.25/ACU" figures are outdated — [vdf.ai](https://vdf.ai/blog/windsurf-enterprise-pricing/); [usagepricing.com](https://www.usagepricing.com/blueprint/cognition)
- Cognition's own SWE-2 / SWE-2.1 / SWE-2 Flash models: one source says free indefinitely in Devin Desktop/CLI on paid plans, another says the free offer ended 16 Oct 2026 — conflicting — [augmentable.ai](https://augmentable.ai/blog/devin-desktop-pricing); [continuumcode](https://continuumcode.ai/guides/cognition-ai)
- Integrations: Linear, Slack, Teams, Jira mappings (2026 release notes); Linear team two-way state/priority sync for security findings — [Devin Docs release notes 2026](https://docs.devin.ai/release-notes/2026)
- Slack, Linear, MCP and API from Pro up; Jira and MS Teams Enterprise-only **[unverified]** — [sinatra.dev](https://www.sinatra.dev/blog/devin-review)
- HITL: from a Linear issue, Devin can post an implementation plan as a comment before starting — [tooliverse](https://tooliverse.ai/tools/devin)
- Reliability: reviewers recommend narrow, well-scoped tasks (migrations, bug fixes, test backfills); quoted HN comment: "session reliability can be spotty… loses context halfway through a complex refactor" (second-hand quote) — [sinatra.dev](https://www.sinatra.dev/blog/devin-review); [trustvector](https://trustvector.guard0.ai/agents/devin); [morphllm](https://www.morphllm.com/comparisons/devin-vs-claude-code)

**GitHub Copilot coding agent ("cloud agent") + Agent HQ / mission control**
- Agent HQ = GitHub's "mission control" to assign, monitor and steer agent tasks across GitHub, VS Code, mobile and CLI; Anthropic Claude and OpenAI Codex agents entered public preview inside it on 4 Feb 2026 — [creati.ai](https://creati.ai/ai-news/2026-02-04/github-agent-hq-claude-codex-ai-integration/); [runtheeval](https://runtheeval.com/github-copilot-agent-hq-explained/)
- Billing: on 1 June 2026 GitHub replaced premium requests with "AI Credits" billed by actual tokens at per-model API rates; Agent HQ has no separate fee; paid plans start at Pro $10/mo. Included credit allowances conflict across sources (Pro: $10 vs $15; Pro+ $39) — [runtheeval pricing](https://runtheeval.com/ai-coding-agents-pricing-explained/); [nxcode](https://www.nxcode.io/resources/news/github-copilot-complete-guide-2026-features-pricing-agents)
- Business $19/seat, Enterprise $39/seat (older guide); whether Pro includes the cloud agent conflicts between sources — [baeseokjae](https://baeseokjae.github.io/posts/github-copilot-coding-agent-guide-2026/)
- Task intake: assign GitHub issues; Copilot cloud agent for Linear reported GA ~23 July 2026 (assign Linear issues, model selection, custom agents from repo, branch config, mid-session steering via comments); another Nov 2026 guide still calls issue assignment "public preview" — conflict — [byteiota](https://byteiota.com/copilot-cloud-agent-linear-ga/); [aq.dev](https://aq.dev/docs/linear-integration/)
- Copilot for Jira reported GA 25 June 2026 with model selection, Confluence context via MCP, custom agents — [tech.hub.ms roundup](https://tech.hub.ms/github-copilot/roundups/weekly-github-copilot-roundup-2026-06-29)
- BYOK support reported in the Copilot app (agent sessions against external providers); not confirmed for cloud agent / Linear / Jira flows **[unverified]** — [tech.hub.ms roundup](https://tech.hub.ms/github-copilot/roundups/weekly-github-copilot-roundup-2026-07-27)

**Google Jules → Antigravity (shut down)**
- Google announced 29 Oct 2026 that Jules winds down 31 Dec 2026; read-only after 11 Nov 2026; no automatic migration (settings, env vars, session history must be exported manually); Google points users to Antigravity "remote agents" — [The Machine Herald](https://machineherald.io/article/2026-12/20-google-will-shut-down-jules-its-ai-coding-agent-on-december-31-as-it-consolidates-around-antigravity/); [timesofai](https://www.timesofai.com/news/google-jules-antigravity/); [thebeat.dev](https://thebeat.dev/deep-dives/google-shuts-down-jules/)
- Who gets Antigravity cloud agents conflicts (free + AI Plus + Pro trial vs paid personal plans only) — [BigGo Finance](https://finance.biggo.com/news/1b1893d4-6b39-4364-9a99-bf7298334f16); [cryptobriefing](https://cryptobriefing.com/google-winds-down-jules-ai-antigravity/)
- Historical Jules pricing (now moot): free 15 tasks/day, 3 concurrent; AI Pro $19.99 → 100/day, 15 concurrent; Ultra → 300/day, 60 concurrent; no standalone plan; paid only for personal @gmail accounts — [activepieces](https://www.activepieces.com/blog/google-jules-pricing-free-pro-and-ultra-plans-2026); [inferrealm](https://inferrealm.com/pricing/google-jules/)

**OpenAI Codex (cloud)**
- Codex cloud included in ChatGPT Plus ($20), Pro, Business ($20/user/mo annual, $25 monthly, 2+ users), Enterprise/Edu; not Free, Go ($8) or API-key mode. API-key users get CLI/SDK/IDE only, no cloud tasks, GitHub review, Slack or Linear — [sinatra.dev](https://www.sinatra.dev/blog/openai-codex-cloud-pricing-explained); [agentrunnersapi](https://agentrunnersapi.com/runners/codex-cloud/); [layer3labs](https://www.layer3labs.io/guides/openai-codex-pricing)
- Paid features include GitHub code review, Slack and Linear integrations, scheduled tasks, skills, plugins, MCP connections — [eesel.ai](https://www.eesel.ai/blog/codex-pricing)
- On 2 Apr 2026 OpenAI moved Plus/Pro/Business/new Enterprise from per-message to token-based credit billing **[unverified, single source]** — [eesel.ai](https://www.eesel.ai/blog/openai-codex-pricing)

**Cursor → Grok Build (SpaceX)**
- Cloud Agents released 30 Oct 2025 (Cursor 2.0 introduced parallel agents on worktrees or remote machines); Bugbot PR review Jul 2025; agreed to acquire Graphite (code review) Dec 2025 — [Wikipedia: Cursor](https://en.wikipedia.org/wiki/Cursor_(company))
- SpaceX acquisition closed 14 Aug 2026 (~$60B, all-stock), folded into SpaceXAI; app renamed "Grok Build" 30 Nov 2026; integration handle changed from @Cursor to @Build on 7 Dec 2026 — [Wikipedia: Cursor](https://en.wikipedia.org/wiki/Cursor_(company)); [ustechautomations](https://ustechautomations.com/resources/blog/cursor-agents-in-slack-teams-linear-jira)
- Composer 2 (Mar 2026) built on Moonshot's open-weight Kimi 2.5, not disclosed at launch, later acknowledged — [Wikipedia: Cursor](https://en.wikipedia.org/wiki/Cursor_(company))
- ARR ~$3B in spring 2026 — [Wikipedia: Cursor](https://en.wikipedia.org/wiki/Cursor_(company))
- Pricing: two generations reported. Older: Pro $20, Pro+ $60, Ultra $200, Teams $40/user. Newer (post-SpaceX, "X Subscription"): Plus $8, Premium $30, Super $100, Ultra $200; Cloud Agents start at Premium, billed at the chosen model's API rate against a usage pool, with on-demand overage — [therundown](https://www.therundown.ai/tools/cursor-agents); [tokenforgecloud](https://www.tokenforgecloud.com/blog/cursor-cloud-agent-pricing); [techjacksolutions](https://techjacksolutions.com/ai-tools/cursor/cursor-agent-and-composer-pricing-and-api/)
- Intake: Linear (delegate issues / mention in comments), Slack (mention in channel), GitHub, Jira, Teams; "Automations" launch agents on Linear/Slack events — [Cursor help](https://cursor.com/help/integrations/third-party); [Cursor docs: Automations](https://cursor.com/docs/cloud-agent/automations)

**Claude Code (web / cloud sessions, GitHub Actions)**
- Cloud sessions included in Pro, Max, Team and certain Enterprise seats with no separate VM charge; draw from plan usage limits; require a claude.ai account (not available when configured for Bedrock / Google Cloud / other third-party providers); not on Free — [agentrunnersapi](https://agentrunnersapi.com/runners/claude-code-web/); [madrobot.blog](https://madrobot.blog/2026/09/27/claude-code-cloud-session-pricing-cost-vs-local/)
- Triggers listed: web, mobile, CLI, schedule, API, webhook, Slack, GitHub PR comments — [agentrunnersapi](https://agentrunnersapi.com/runners/claude-code-web/)
- Launch credits ($100 Pro / $250 Max) claim closed 7 Oct 2026 — [prosperinai](https://prosperinai.substack.com/p/claude-code-cloud-sessions)
- Web version launch date conflicts (Oct 2025 per Wikipedia vs Sept 2026 per blogs) — [Wikipedia: Claude](https://en.wikipedia.org/wiki/Claude_(language_model))

**Factory (Droids)**
- Pro $20, Plus $100 (~5x), Max $200 (~10x); Teams $60/mo + $40/seat; Business/Enterprise custom — [techpresso](https://academy.techpresso.co/reviews/is-factory-worth-it); [usagepricing](https://www.usagepricing.com/blueprint/factory)
- BYOK: some sources report a $0 "free forever" BYOK tier (terminal UI, own keys/local models), others say no free plan; BYOK usage beyond an unpublished allowance is charged per plan — [fritz.ai](https://fritz.ai/factory-ai-review/); [codetoolpilot](https://codetoolpilot.com/factory-review/)

**Amp (ex-Sourcegraph)**
- Spun out of Sourcegraph Dec 2025 as Amp Frontier Corporation — [codetoolpilot](https://codetoolpilot.com/amp-review/)
- Remote agents run on "orbs" (a0.tiny $0.08/hr to a0.large $1.32/hr) or on your own runners — [recatools](https://recatools.com/ai-directory/sourcegraph-amp/)
- Pricing restructured mid-Sept 2026: free Hobby tier lets you bring your own ChatGPT/Claude subscription or API keys with no Amp token fees; paid $20 (Megawatt) and $200 (Gigawatt); included orb allowances inconsistent across sources — [codetoolpilot](https://codetoolpilot.com/amp-review/); [codeassistreview](https://codeassistreview.com/review/sourcegraph-amp-review/)

**Augment Code**
- Reported plans Standard $20/mo and Business $100/mo (flat, up to 50 seats); products include "Cosmos" agents, CLI, IDE agents, code review; its Context Engine is sold as an MCP server for other agents (Claude Code, Cursor) **[secondary sources only]** — [stack18](https://www.stack18.com/marketplace/ai-agents/amp); [theaiagentindex](https://theaiagentindex.com/compare/augment-code-vs-sourcegraph-cody)

**Tembo**
- Pivoted from managed Postgres to an orchestration layer that runs third-party agents (Claude Code, Cursor, Codex) in the background across multiple repos, triggered from Slack, Linear or GitHub; can pick up CodeRabbit/Graphite review comments and open fix PRs — [tembo.io blog](https://www.tembo.io/blog/ai-agent-orchestration-platforms); [noriagentic](https://noriagentic.com/newsletter/2026-07-07-unattended-ai-coding-agents.html)
- Cloud or self-hosted (single VM in customer cloud behind VPC); pricing reported as Free / ~$60 / $200 on credits (conflicting) — [tembo.io blog](https://www.tembo.io/blog/ai-agent-orchestration-tools); [noriagentic](https://noriagentic.com/newsletter/2026-07-07-unattended-ai-coding-agents.html)

**Sweep**
- No longer a GitHub-issue-to-PR bot: now a JetBrains-only autocomplete + coding agent plugin (latest marketplace release seen 1.29.3, 5 Feb 2026) — [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/26860-sweep-ai-autocomplete--coding-agent/); [sweep.dev](https://sweep.dev/)

**CodeRabbit**
- Per-dev pricing reported late 2026: Essentials $24 (annual)/$30, Team $48/$60, Advanced $72/$90, Enterprise custom; agent add-on reported at $0.40/agent-minute, agent credits $1 each **[unverified]** — [macroscope](https://macroscope.com/content/coderabbit-pricing-2026); [agenticindex](https://agenticindex.io/vendors/coderabbit/pricing)
- Primarily posts review comments; acting on findings is often delegated to other agents (e.g., Tembo) — [tembo.io blog](https://www.tembo.io/blog/ai-agents-for-code-review)

**Kiro (AWS, spec-driven)** — newcomer relevant to "spec → tasks"
- Free 50 credits/mo, Pro $20, team $20/seat (2-seat min) **[unverified, aggregator]** — [agenticindex](https://agenticindex.io/vendors/coderabbit/pricing)

### Inferences
- Vendor churn is extreme (3 major rebrands/acquisitions + 1 shutdown in a single year). For a solo dev, betting on any single hosted agent is risky; an adapter layer that can swap agent backends is a real differentiator.
- The universal billing move to "tokens at API rates" means hosted agents no longer offer a flat-price advantage; cost now tracks model usage, which strengthens the BYOK case.

### Gaps
- Official pricing pages (devin.ai, github.com/features/copilot/plans, cursor.com/pricing, factory.ai/pricing, ampcode.com, augmentcode.com, tembo.io) were not fetched directly; all numbers come from secondary sources.
- Claude Code GitHub Actions (claude-code-action) details — auth modes, pricing via API key/Bedrock/Vertex — not verified in this session.
- Replit Agent, Lovable, Bolt: not researched (time budget).
- Augment "remote agents"/Cosmos feature details and 2026 news not verified from primary sources.
- No adoption metrics (users, PR counts) found except Cursor ARR.

## Which products already cover "spec → task breakdown → agent assignment → human validation"?

### Takeaway
No commercial incumbent found covers the full loop end-to-end as a first-class workflow. Commercial agents start at "a task already exists" (issue/Linear/Jira/Slack) and end at "PR for review". Spec-to-task decomposition lives in IDE-style tools (Kiro) or small open-source kanban tools (agtx).

### Cited Findings
- Devin can post an implementation plan as a Linear comment before coding (plan-then-execute, but not spec decomposition into many tasks) — [tooliverse](https://tooliverse.ai/tools/devin)
- Copilot cloud agent: assignment from GitHub issues, Linear, Jira; steering via comments; output is a PR for review — [byteiota](https://byteiota.com/copilot-cloud-agent-linear-ga/)
- Tembo orchestrates multiple third-party agents from Slack/Linear/GitHub but emphasises chat triggers and PRs; no board UI found — [tembo.io blog](https://www.tembo.io/blog/ai-agent-orchestration-platforms)
- agtx (open source, terminal kanban): Backlog → Planning → Running → Review → Done, spec-driven workflow, each agent in its own git worktree/tmux window, optional coordinator agent that advances phases, detects stuck agents and escalates to a human — [brightcoding blog](https://www.blog.brightcoding.dev/2026/11/22/fynnflueggeagtx-terminal-kanban-board-for-parallel-coding-agents)

### Inferences
- The "spec → breakdown → categorised assignment → human gate at each step" loop is the least-served part of the market, and it is the user's proposed differentiator. The closest are agtx (local, single-user, terminal) and the Copilot+Linear/Jira combo (where the tracker, not the agent, holds the board).

### Gaps
- Kiro's spec → requirements → design → tasks flow and whether it runs autonomously in the cloud were not verified in this session.

## Which support multiple repos/projects from one place and a kanban/board view?

### Takeaway
Multi-repo "control planes" exist (Agent HQ, Tembo, Devin), but board views are delegated to Linear/Jira/GitHub Projects. Native kanban UIs for agents are found almost only in open-source/indie tools, and the best-known one (Vibe Kanban) is being sunset.

### Cited Findings
- GitHub Agent HQ: one interface to assign, monitor and steer tasks across Copilot, Claude and Codex agents — [runtheeval](https://runtheeval.com/github-copilot-agent-hq-explained/)
- Tembo: background mode, multi-repo support — [tembo.io blog](https://www.tembo.io/blog/ai-agent-orchestration-platforms)
- Vibe Kanban (runs Claude Code, Codex, Gemini CLI in separate worktrees) is sunsetting and moving to community maintenance; ~5 months without commits in 2026 — [vibekanban.com](https://vibekanban.com/); [dev.to](https://dev.to/backmeupplz/best-kanban-boards-for-ai-coding-agents-in-2026-2h1c)
- AI Agent Board (DanWahlin): drag-and-drop kanban delegating to Copilot, Claude Code, Codex, OpenCode with worktree isolation — [GitHub](https://github.com/DanWahlin/ai-agent-board)
- KanBots: MIT-licensed desktop app with a cloud team tier; Nimbalyst workspace; agentboard for agents across machines — [dev.to](https://dev.to/backmeupplz/best-kanban-boards-for-ai-coding-agents-in-2026-2h1c); [nimbalyst](https://nimbalyst.com/blog/best-agent-management-tools-2026/)
- Cyrus: open-source background agent for Linear/Slack/GitHub/GitLab, deploy anywhere, supports Claude Code, Codex, Cursor, Gemini, OpenCode harnesses — [GitHub cyrusagents/cyrus](https://github.com/cyrusagents/cyrus)

### Inferences
- A hosted + self-hostable multi-repo board with agent-agnostic dispatch appears to be an open niche, especially with Vibe Kanban winding down.

### Gaps
- Whether Devin or Agent HQ offer a native board/kanban view was not confirmed.

## Which allow bring-your-own model/API key (e.g., DeepSeek) and which lock you in?

### Takeaway
Hosted cloud agents mostly lock you to the vendor's account and model menu. Real BYOK is found in Amp (free BYOK tier), Factory (BYOK tier/allowance, local models) and partially Copilot (BYOK in the app). Codex cloud and Claude Code cloud explicitly require a vendor subscription.

### Cited Findings
- Codex: API-key mode gives no cloud features; cloud requires a ChatGPT plan — [agentrunnersapi](https://agentrunnersapi.com/runners/codex-cloud/)
- Claude Code cloud sessions: claude.ai account required; not available with Bedrock / Google Cloud / third-party providers — [agentrunnersapi](https://agentrunnersapi.com/runners/claude-code-web/)
- Amp: free Hobby tier with your own ChatGPT/Claude subscription or API keys, no Amp token fees; can run on your own runners — [codetoolpilot](https://codetoolpilot.com/amp-review/)
- Factory: BYOK incl. local models, but BYOK usage beyond an unpublished allowance is charged per plan — [codetoolpilot](https://codetoolpilot.com/factory-review/); [fritz.ai](https://fritz.ai/factory-ai-review/)
- Copilot: model selection per task (curated list); BYOK reported only in the Copilot app — [tech.hub.ms](https://tech.hub.ms/github-copilot/roundups/weekly-github-copilot-roundup-2026-07-27)
- Cursor/Grok Build: cloud agents billed at chosen model's API rate from a vendor pool; in-house Composer 2 is based on Kimi 2.5 — [tokenforgecloud](https://www.tokenforgecloud.com/blog/cursor-cloud-agent-pricing); [Wikipedia: Cursor](https://en.wikipedia.org/wiki/Cursor_(company))
- Devin: own SWE-2 family + quotas; enterprise on ACUs — [augmentable.ai](https://augmentable.ai/blog/devin-desktop-pricing)
- Tembo and Cyrus are agent-agnostic (wrap Claude Code, Codex, Cursor, etc.) and self-hostable — [tembo.io blog](https://www.tembo.io/blog/ai-agent-orchestration-tools); [GitHub cyrus](https://github.com/cyrusagents/cyrus)

### Inferences
- DeepSeek or other open models are realistically reachable only through BYOK-friendly or open-source harnesses (Amp BYOK, Factory, or OSS CLIs like OpenCode wrapped by Cyrus/agent boards), not through Copilot/Codex/Claude cloud.

### Gaps
- No source explicitly confirmed DeepSeek support for any listed commercial product.

## What are the common complaints from users (cost, reliability, lack of control)?

### Takeaway
The evidence found is thin and mostly from review sites. Recurring themes: unpredictable cost after the move to token billing, reliability limited to well-scoped tasks, opaque pricing changes and rebrands, and model opacity.

### Cited Findings
- Devin: reliability good only on bounded tasks; context loss mid-refactor (second-hand HN quote) — [sinatra.dev](https://www.sinatra.dev/blog/devin-review); [morphllm](https://www.morphllm.com/comparisons/devin-vs-claude-code)
- Devin pricing: "$20 is the entry, not the budget" (quota/overage at API rates) — [omidsaffari](https://omidsaffari.com/blog/devin-pricing)
- Pricing confusion: contradictory allowances across sources for Copilot AI Credits, Devin Teams seats, Factory free tier, Amp orb hours — sources above
- Transparency: Cursor did not disclose that Composer 2 was built on Kimi 2.5 until later — [Wikipedia: Cursor](https://en.wikipedia.org/wiki/Cursor_(company))
- Platform risk: Jules shutdown with manual export of settings/env vars/history — [thebeat.dev](https://thebeat.dev/deep-dives/google-shuts-down-jules/)
- Sweep plugin reviews report incompatibility with the newest Rider builds — [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/26860-sweep-ai-autocomplete--coding-agent/)

### Inferences
- "Lack of control" and "vendor churn" are likely the strongest selling points for an open-source, human-in-the-loop, swappable-backend tool.

### Gaps
- No systematic Reddit/HN sentiment pass was done (r/ChatGPTCoding, r/ClaudeAI, r/cursor); complaints above are anecdotal.
