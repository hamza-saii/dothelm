# Open Standards and Protocols for an Extensible AI Dev-Automation Platform (as of Dec 2026)

Scope: standards a kernel (task model) + replaceable adapters platform (spec tools, boards, orchestration, execution agents such as Claude Code, Codex, OpenCode, Cline, Gemini CLI) should build on. Research date: 2026-12-31. Several facts come from secondary blogs; these are flagged.

## Q1. Which standard best fits each adapter boundary?

### Takeaway
Each boundary has a clear best-fit standard. **Kernel to execution agent: ACP** (Agent Client Protocol, JSON-RPC over stdio, the "LSP for agents") for interactive coding agents. **Kernel to tools/context: MCP** (spec 2026-07-28). **Agent to agent and long-running remote delegation: A2A v1.0.** **Repo-level config sharing: AGENTS.md and Agent Skills (SKILL.md).** **Sandboxed execution: Dev Containers / OCI**, with OpenSandbox as an emerging API layer. **Telemetry: OpenTelemetry GenAI conventions.** The board/work-item boundary has no standard; the platform will have to define its own.

### Cited Findings

**Governance context: Agentic AI Foundation (AAIF)**
- AAIF launched on 2025-12-09 as a Linux Foundation directed fund. Its founding projects were MCP (from Anthropic), goose (from Block) and AGENTS.md (from OpenAI) — [AAIF Turns One](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents); [InfoQ](https://infoq.com/news/2025/12/agentic-ai-foundation/)
- After one year AAIF lists 10 projects: MCP, goose, AGENTS.md, Agent2Agent, Agent Skills, agentgateway, Agent Router, Open Responses, OpenEnv and OpenSandbox. Membership went from 49 founding members to 310 organizations — [AAIF Turns One](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents)
- The eight platinum members are AWS, Anthropic, Block, Bloomberg, Cloudflare, Google, Microsoft and OpenAI — [eeNews Europe](https://www.eenewseurope.com/en/linux-foundation-launches-agentic-ai-foundation-to-drive-open-agent-standards/)
- Contributors of later projects: Agent Skills (Anthropic), Open Responses (OpenAI), OpenEnv (Hugging Face), OpenSandbox (Alibaba) — [software-lifecycle.com](https://www.software-lifecycle.com/news/agentic-ai-foundation-four-projects-300-members) (secondary)
- In the 2026 AAIF Member Pulse Survey, 89% of respondents said they use or are evaluating MCP — [AAIF Turns One](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents)
- The AAIF working groups cover identity, trust, security, regulation and commerce. None covers tasks or work items — [AAIF Turns One](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents)

**MCP (Model Context Protocol): kernel to tools/context**
- The current stable revision is **2026-07-28**. Its release candidate was locked on 2026-05-21 — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/); [RC post](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/)
- The protocol is now stateless. The `initialize`/`initialized` exchange and the `Mcp-Session-Id` header are retired, and each request carries its protocol version and capabilities in `_meta`. As a result, "any request can now land on any server instance behind a plain round-robin load balancer." An optional `server/discover` call exists — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- New in this revision:
  - Multi Round-Trip Requests (MRTR): `resultType: "input_required"`, then the client retries with `inputResponses`.
  - `Mcp-Method` and `Mcp-Name` headers, so gateways can route without parsing bodies.
  - `ttlMs`/`cacheScope` cache hints on list calls.

  — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- **Tasks** moved out of the core into the official extension `io.modelcontextprotocol/tasks`, with `tasks/get`, `tasks/update` and a `subscriptions/listen` stream. A formal **extensions framework** now exists; MCP Apps and Enterprise Managed Authorization are other extensions — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Auth changes: RFC 9207 `iss` validation, and Dynamic Client Registration is deprecated in favor of Client ID Metadata Documents. Roots, Sampling, Logging and the legacy HTTP+SSE transport are deprecated, with at least a 12-month offramp — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- SDKs: the Tier 1 SDKs are TypeScript, Python, Go and C#. The **Rust SDK supports 2026-07-28 only in beta** — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/). The C# SDK v2.0 implements 2026-07-28 — [.NET Blog](https://devblogs.microsoft.com/dotnet/announcing-v20-of-the-official-mcp-csharp-sdk/)
- One secondary source says the next revision is planned for 2027-03-30 — [search aggregate / AAIF blog](https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate) (not confirmed on the official blog)
- **MCP Registry**: launched as a preview at registry.modelcontextprotocol.io on 2025-09-08 — [MCP blog](https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/). The working-group charter dated 2026-04-08 lists "Registry API v1 GA" as "Ideating", with no date — [Registry WG charter](https://modelcontextprotocol.io/community/registry/charter). I found no GA announcement. Third-party registries exist, e.g. the JFrog MCP Registry (GA) — [JFrog](https://jfrog.com/blog/announcing-general-availability-of-the-jfrog-mcp-registry/)
- MCP server config (`.mcp.json`) is described as the most portable plugin component across Codex, Claude Code and Cursor — [AWS Labs cross-tool comparison](https://awslabs.github.io/aidlc-workflows/reference/research/Cross-Tool%20Plugin%20Comparison/)

**ACP (Agent Client Protocol, Zed): kernel to execution agent**
- ACP "standardizes communication between code editors/IDEs and coding agents". Local agents run as subprocesses using "JSON-RPC over stdio". Remote agents use HTTP/WebSocket, but "full support for remote agents is a work in progress". ACP reuses MCP JSON representations where possible and uses Markdown for user-readable text. It is explicitly modeled on LSP — [agentclientprotocol.com](https://agentclientprotocol.com/)
- Zed created ACP in August 2025, and JetBrains joined as co-developer in October 2025 — [morphllm](https://www.morphllm.com/agent-client-protocol) (secondary)
- The ACP Registry was launched by JetBrains and Zed on 2026-01-28. It reportedly had over 40 agents by April 2026 and over 50 by late June 2026 — [Groundy](https://groundy.com/articles/acp-registry-is-live-zed-and-jetbrains-just-did-for-ai-agents-what-lsp-did/); [digitalapplied](https://www.digitalapplied.com/blog/zed-editor-ai-features-guide-2026) (secondary; the counts come from different snapshots)
- Listed agents include Claude Code (via an adapter), Codex, Gemini CLI, GitHub Copilot, Cursor and OpenCode. Clients include Zed, JetBrains IDEs and Android Studio — [stepto.net](https://stepto.net/blog/agent-client-protocol-bring-your-own-agent-ide-2026); [morphllm](https://www.morphllm.com/agent-client-protocol) (secondary). One source claims Anthropic has not natively adopted ACP and that Claude Code runs through a Zed-built adapter. This is unverified.
- Stable wire version is 1. A v2 draft landed on 2026-07-20 — (secondary search aggregate; not verified on the official site)
- Zed 1.0 shipped at the end of April 2026, with external agents over ACP as a headline feature — [builder.io](https://www.builder.io/blog/zed-ai-2026) (secondary)

**A2A (Agent2Agent): agent to agent and remote delegation**
- **v1.0.0** is the latest version ("first stable specification", March 2026). Earlier versions are 0.3.0, 0.2.6 and 0.1.0. Clients send an `A2A-Version` header — [A2A spec](https://a2a-protocol.org/latest/specification/); [AAIF](https://aaif.io/blog/a2a-joins-aaif)
- Three equivalent bindings: JSON-RPC, gRPC and HTTP+JSON/REST, plus custom bindings — [A2A spec](https://a2a-protocol.org/latest/specification/)
- The Task object has `id`, `contextId`, `status{state,message,timestamp}`, `artifacts`, `history` and `metadata` — [A2A spec](https://a2a-protocol.org/latest/specification/)
- TaskState values:
  - SUBMITTED and WORKING.
  - INPUT_REQUIRED and AUTH_REQUIRED, which are interrupted states.
  - COMPLETED, FAILED, CANCELED and REJECTED, which are terminal.

  — [A2A spec](https://a2a-protocol.org/latest/specification/)
- Push notifications are HTTP POST webhooks to a client URL with an optional token and auth. Streaming uses SendStreamingMessage/SubscribeToTask, and the stream closes at a terminal state. The Agent Card holds capabilities, skills, extensions, interfaces, signatures and securitySchemes; v1.0 adds signed cards, version negotiation and multi-tenancy — [A2A spec](https://a2a-protocol.org/latest/specification/); [AAIF](https://aaif.io/blog/a2a-joins-aaif)
- Governance history: Google launched A2A in April 2025 and donated it to the Linux Foundation in June 2025 — [LF press](https://linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents). It joined AAIF as a hosted project on 2026-08-17 — [AAIF](https://aaif.io/blog/a2a-joins-aaif); [Axios](https://axios.com/2026/08/17/a2a-agentic-ai-foundation-open-ai-standards)
- Adoption: backed by over 150 organizations — [LF press](https://linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year). Supported in Google ADK/Agent Engine, Azure AI Foundry and AWS Bedrock AgentCore — [AAIF](https://aaif.io/blog/a2a-joins-aaif)

**The other "ACP" (IBM/BeeAI Agent Communication Protocol)**
- IBM's ACP merged into A2A under the Linux Foundation (August 2025). The ACP team wound down development and contributes to A2A, BeeAI is now built on A2A, and IBM sits on the A2A TSC — [LF AI & Data](https://lfaidata.foundation/?p=7689); [IBM](https://www.ibm.com/think/topics/agent-communication-protocol)

**AGENTS.md: repo-level agent instructions**
- OpenAI contributed AGENTS.md to AAIF at launch — [AAIF Turns One](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents)
- One secondary source says it is used by "tens of thousands" of open-source projects — [danielvaughan](https://codex.danielvaughan.com/2026/04/07/agents-md-open-standard-cross-tool-portability/)
- Red Hat recommends standardizing project context with AGENTS.md plus Agent Skills — [Red Hat Developer](https://developers.redhat.com/articles/2026/07/27/standardize-project-context-agentsmd-and-agent-skills)

**Agent Skills (SKILL.md): reusable capability packages**
- Anthropic published Agent Skills as an open standard in December 2025, and it is now an AAIF project — [Simon Willison](https://simonwillison.net/2025/Dec/19/agent-skills); [AAIF Turns One](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents)
- Early adopters listed include OpenCode, Cursor, Amp, Letta, goose, GitHub, VS Code and Codex — [Simon Willison](https://simonwillison.net/2025/Dec/19/agent-skills)
- The minimal schema is name, description and a markdown body. A paper attributes adoption by more than 30 agent providers to that minimalism — [arXiv 2603.14805](https://arxiv.org/pdf/2603.14805)
- Tool counts range from 16+ to 32+ depending on the source — [noqta](https://www.noqta.tn/en/news/skill-md-open-standard-30-ai-coding-tools-adoption-2026) (secondary)
- Discovery paths differ per tool: Codex uses `.agents/skills/` (some guides say `.codex/skills/`) and Gemini CLI uses `~/.gemini/skills` — [danielvaughan](https://codex.danielvaughan.com/2026/05/05/agent-skills-open-standard-portable-skills-codex-cli-cross-agent/)

**Plugin ecosystems**
- Each tool has its own manifest:
  - Claude Code: `.claude-plugin/plugin.json` plus `marketplace.json` — [Claude Code plugins reference](https://code.claude.com/docs/en/plugins-reference)
  - Codex: `.codex-plugin/plugin.json`
  - OpenCode: code-first JS/TS modules in `.opencode/plugins/` or from npm, with no manifest

  Across tools, MCP is portable, skills are near-portable, and hooks and manifests are tool-specific — [AWS Labs comparison](https://awslabs.github.io/aidlc-workflows/reference/research/Cross-Tool%20Plugin%20Comparison/)
- An "Agent Plugins" cross-tool package format (skills plus MCP) is reportedly documented by Codex and Cursor as of November 2026, but not by Claude Code — [flaviocopes](https://flaviocopes.com/ai-glossary/agent-plugins/); [blakecrosley](https://blakecrosley.com/blog/agent-plugins-standard) (secondary)
- Codex reportedly ships a Claude Code marketplace source, and its `/import` migrates Claude Code settings, plugins and MCP servers — (secondary search aggregate; unverified)

**OpenTelemetry GenAI semantic conventions: tracing and cost**
- Agent spans and all `gen_ai.*` attributes are still at **Development** status, not stable. On 2026-06-12 (semconv v1.42.0) the GenAI conventions moved to a separate repo, `semantic-conventions-genai`, which had no tagged release as of mid-2026. There is no public stabilization timeline — [OTel agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/index.md); [dev.to analysis](https://dev.to/azena-ai/opentelemetrys-genai-semantic-conventions-are-not-stable-yet-heres-what-actually-shipped-in-2026-3mke); [Greptime](https://greptime.com/blogs/2026-05-09-opentelemetry-genai-semantic-conventions)
- Major observability vendors already map to these conventions — [Datadog](https://www.datadoghq.com/blog/llm-otel-semantic-convention.md); [Dynatrace](https://www.dynatrace.com/news/blog/opentelemetry-genai-semantic-conventions/)

**Sandboxed execution: Dev Containers, OCI, OpenSandbox**
- Thoughtworks Radar (April 2026) rates Dev Containers "Trial" for isolating coding agents from host files, credentials and network. It notes they are ephemeral by default and points to Sprites for persistent or checkpointed state — [Thoughtworks Radar](https://www.thoughtworks.com/radar/tools/dev-containers)
- OpenSandbox (Alibaba, Apache 2.0, now an AAIF project) is a set of OpenAPI specs for runtime-neutral sandbox provisioning over Docker or Kubernetes. AAIF frames the sandbox as a shared agent primitive — [AAIF](https://aaif.io/blog/the-sandbox-as-an-agent-primitive)
- I found no source linking OpenSandbox to the Dev Container spec — [AAIF](https://aaif.io/blog/the-sandbox-as-an-agent-primitive)

**AP2 (Agent Payments Protocol), brief**
- Google Cloud and PayPal are extending A2A into agentic commerce with AP2 — [AAIF](https://aaif.io/blog/a2a-joins-aaif). It is only relevant if the SaaS later meters or pays agents; YAGNI for now.

### Inferences
- **Kernel to execution agent:** ACP is the closest thing to an "LSP for coding agents". Implementing one ACP client adapter could drive Codex, Gemini CLI, OpenCode, Copilot and Claude Code (via adapter) from the platform, and the ACP Registry doubles as a discovery catalog. Keep a fallback "CLI headless" adapter (e.g. `claude -p`, `codex exec`) for agents or modes without ACP, and because remote ACP is not finished.
- **Kernel to tools/context:** Expose kernel capabilities (read task, update status, post artifact, request human approval) as an **MCP server**. Every major agent can then call back into the kernel without custom glue. The MCP Tasks extension and MRTR `input_required` map naturally onto human-in-the-loop approvals.
- **Agent to agent and remote workers:** A2A's Task lifecycle (submitted, working, input-required, completed, failed, canceled, rejected), push-notification webhooks and Agent Cards are a strong template for the kernel's own task-state machine and for remote or hosted worker adapters. Even if A2A is not used on the wire at first, aligning the state names costs nothing and keeps the option open.
- **Kernel to board (GitHub Projects, Linear, Jira, etc.):** No agent standard exists here. Use each board's API or webhooks behind an adapter interface, and normalize events internally. CloudEvents is a reasonable envelope, but I could not verify it in this session (see Gaps).
- **Config sharing:** Have the platform read and write AGENTS.md and `.agents/skills/` in target repos. Configuration then stays portable when an agent is swapped, which directly serves the "easily replaceable" requirement.
- **Plugin model for the platform itself:** Mirror the proven pattern. Use a declarative manifest (like `plugin.json`) plus MCP for tools and SKILL.md for know-how. Don't invent a proprietary plugin runtime early.
- **Backend language note:** Rust is the user's first choice, but the Rust MCP SDK is beta for 2026-07-28 while Python and C# are Tier 1. This is a factor if the kernel must host MCP servers or clients.

### Gaps
- I did not confirm on agentclientprotocol.com the ACP governance (whether it is still Zed/JetBrains-led or moved to a foundation), its exact current version, or an official agent list.
- I did not verify the next MCP revision date (2027-03-30) on official sources.
- I found no MCP Registry GA status beyond the April 2026 charter ("Ideating").
- CloudEvents (CNCF) status and use for agent or board events was not researched due to the tool budget. Treat it as a candidate, not a verified recommendation.
- I gathered no sources on the VS Code extension model, OCI spec versions, or Cline plugin/ACP support.
- I could not confirm whether Anthropic natively supports ACP in Claude Code.

## Q2. Which are stable and widely adopted, and which are hype or fragmented?

### Takeaway
**Stable and broadly adopted:** MCP (dated stable revisions, foundation-governed, 89% of AAIF members use or evaluate it), A2A v1.0 (stable since March 2026, backed by 150+ organizations, built into the three major clouds), AGENTS.md and Agent Skills (simple files, 30+ tools). **Maturing:** ACP (fast adoption via its registry, but remote support is incomplete and v2 is in draft). **Not yet stable:** OTel GenAI conventions (Development status), MCP Registry (preview). **Fragmented:** plugin manifests and hooks, and any work-item/task format.

### Cited Findings
- MCP has dated stable revisions, Tier 1 SDKs and a formal deprecation policy (12-month offramps) — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- A2A v1.0 is the "first stable specification" (March 2026) and has 150+ backing organizations — [AAIF](https://aaif.io/blog/a2a-joins-aaif); [LF press](https://linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)
- ACP: "Full support for remote agents is a work in progress" — [agentclientprotocol.com](https://agentclientprotocol.com/)
- OTel GenAI conventions are all at Development status — [dev.to analysis](https://dev.to/azena-ai/opentelemetrys-genai-semantic-conventions-are-not-stable-yet-heres-what-actually-shipped-in-2026-3mke)
- MCP Registry is still a preview, and its GA is "Ideating" — [Registry WG charter](https://modelcontextprotocol.io/community/registry/charter)
- Plugin manifests and hooks are tool-specific, and only MCP and skills port across tools — [AWS Labs comparison](https://awslabs.github.io/aidlc-workflows/reference/research/Cross-Tool%20Plugin%20Comparison/)
- Agent Skills "supported" means different things across tools, with different paths and partial implementations — [danielvaughan](https://codex.danielvaughan.com/2026/05/05/agent-skills-open-standard-portable-skills-codex-cli-cross-agent/)
- An authorization-architecture paper calls the agent standards landscape "pre-convergent" — [arXiv 2609.15906](https://arxiv.org/pdf/2609.15906)

### Inferences
- **Safe to depend on now:** MCP, AGENTS.md and SKILL.md.
- **Good bets behind an adapter:** ACP and A2A.
- **Use, but pin versions and isolate behind a telemetry abstraction:** OTel GenAI.
- **Avoid building on yet:** any single cross-tool plugin format. Agent Plugins is too early.
- MCP 2026-07-28 introduced breaking changes (stateless, deprecations), so the platform should pin a protocol version per adapter.

### Gaps
- There is no quantitative adoption data for ACP beyond registry counts from secondary sources.

## Q3. Is there an emerging standard for describing tasks/work items to agents?

### Takeaway
No. As of December 2026 there is no open standard for the work item itself (spec, acceptance criteria, status, assignee, approvals) exchanged between boards and coding agents. The nearest building blocks are the **A2A Task object and state machine**, the **MCP Tasks extension** (async execution handles, not work items), and AGENTS.md/SKILL.md (context and know-how, not tasks). This gap is a potential differentiation opportunity for the platform.

### Cited Findings
- A2A defines a Task (id, contextId, status, artifacts, history, metadata) with a lifecycle state machine. It models agent execution, not backlog items — [A2A spec](https://a2a-protocol.org/latest/specification/)
- MCP Tasks (`io.modelcontextprotocol/tasks`) provides `tasks/get` and `tasks/update` for long-running requests — [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
- Agent Skills is a folder-based instruction bundle, not a task or ticket format — [Red Hat Developer](https://developers.redhat.com/articles/2026/07/27/standardize-project-context-agentsmd-and-agent-skills)
- No AAIF working group covers tasks or work items — [AAIF Turns One](https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents)
- Open Agent Spec (2026) declares agents in YAML, including a tasks section. It is agent-as-code, not a work-item exchange format — [Medium](https://medium.com/@andrewswhitehouse/open-agent-spec-2026-578985f3d78e) (low authority)
- Research names "a standard task-scoped delegation vocabulary" as an open priority — [arXiv 2609.15906](https://arxiv.org/pdf/2609.15906)
- A "gated spec-driven workflow" audit-trail study of coding-agent work exists as research, not a standard — [arXiv 2611.05094](https://arxiv.org/pdf/2611.05094)

### Inferences
- The kernel's task model should be the platform's own, openly documented schema (e.g. JSON Schema). It should:
  - Borrow A2A TaskState names and its artifact/history concepts.
  - Reference repo context via AGENTS.md and skills.
  - Expose tasks to agents through an MCP server (and optionally the MCP Tasks extension for async runs).
- Publishing that schema openly could make the project a candidate standard ("the work-item layer missing from AAIF"). This also supports the open-source and commercialization angle.

### Gaps
- I did not check whether spec-driven tools (GitHub Spec Kit, Kiro, BMAD, etc.) are converging on a shared spec/task file format. This likely belongs to the spec-tools researcher.
- The 2026 arXiv papers cited are preprints; I have not verified their claims.
