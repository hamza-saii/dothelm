# Brainstorming: project lifecycle and spec-to-development workflow

Date: 2027-01-02 · Status: brainstorming, awaiting human validation

This brief covers two linked questions: which spec-to-development tool to use, and how a project moves through dothelm. The second is the test scenario for the first. Nothing here is final: answer the [decisions in section 6](#6-decisions-for-human-validation), then we write formal requirements.

**In short**

- Test **OpenSpec, GitHub Spec Kit and Superpowers** on the same scenario, "create a new project". All three go as far as approved tasks; only the best two go on to code. Then use the winner unmodified and extend it when needed.
- A project has a **phase** (`specification`, `realisation`) and a **status** (`stand_by`, `running`, `blocked`, `completed`, `archived`). They are independent.
- `blocked` is computed, never set by hand: the project is meant to run, but nothing can move without a human or a missing resource.
- Each phase has its own board. Brainstorming is worth adding before Kiro's three steps, as an optional step.

---

## 1. Scope

| Item | In scope now | Later |
|---|---|---|
| Onboarding | Create a new project | Import an existing project, from its specifications or its source code (**required in the final version**) |
| Lifecycle | Two phases, five statuses | Maintenance phase, releases, milestones |
| Boards | One board per phase | Sync with GitHub Issues or Plane, live agent output |
| People | One human who decides | Roles, approval policies |

**What import requires from today's design:** a project or a spec card must be able to start at any step, so no rule may assume that everything began in Brainstorming. Nothing else needs to be built for import now.

---

## 2. Which spec-to-development tool?

### 2.1 Candidates

Stars, licenses and versions were read from the GitHub API, and workflows from each project's own documentation, on 2027-01-02. BMAD and Kiro come from the [market study](../../market-study-2026-12-31.md), section 3.3.

| Tool | License, version | Strengths | Weaknesses for us | Role |
|---|---|---|---|---|
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | MIT, v2.5.0, 78k★ | Changes are written as deltas against living specs; strict format, easy to parse; has an exploration step (`/openspec-explore`) | Describes itself as having "no rigid phase gates": by default, one command writes every document. Telemetry is on by default | **Trial A** |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | MIT, v1.5.1, 158k★ | One command per step, which matches our gates; `clarify` and `analyze` checks; optional idea assessment | More documents per feature; needs Python 3.11+ and `uv` | **Trial B** |
| [Superpowers](https://github.com/obra/superpowers) | MIT, v7.1.0, 347k★ | Strongest brainstorming; strict test-first execution and review | No separate requirements document, so tasks are harder to trace; free-form Markdown, harder to parse | **Trial C** |
| AWS Kiro | Proprietary | Clear three-step structure, which we reuse for our board | Cannot be embedded; Bedrock models only | Model for the board, not a trial |
| BMAD-METHOD | MIT (the API reports `NOASSERTION`) | Rich discovery roles | Heavy for one developer | Not tested |
| Plain Markdown and our own skills | Ours | No dependency | We would maintain every convention ourselves | Fallback if all three fail |

### 2.2 Side-by-side comparison

Based on each tool's documentation and templates, read on 2027-01-02. We have not run them yet: the trial will confirm or correct this table.

| | OpenSpec | GitHub Spec Kit | Superpowers |
|---|---|---|---|
| **Main idea** | Specs describe the current system; each change is a delta | Each feature goes through a fixed series of commands | Skills that make the agent think, plan and test before coding |
| **Written in** | TypeScript | Python, with Shell and PowerShell scripts | Mostly Markdown skills, with Shell and JavaScript helpers |
| **Needs** | Node.js 22.20+ | Python 3.11+ and `uv` | A plugin or extension in each agent |
| **Works with Claude Code, Codex, Gemini CLI, OpenCode** | Yes, all four | Yes, all four | Yes, all four |
| **Requirements format** | `SHALL` requirements with WHEN/THEN scenarios | User stories and requirements in `spec.md` | Free-form design document |
| **Human approval** | Left to the user: no fixed gates | Review after each command; checks are optional | Required for the design, then the plan |
| **Task format** | Numbered checkboxes, each with a way to verify it | Checkboxes with an ID, a user story and a "can run in parallel" mark | Detailed tasks: files, interfaces, test-first steps |
| **Link from task to requirement** | Not in the template | To the user story | Not in the template; the agent checks coverage itself |
| **Changing an approved spec** | **Built in:** ADDED, MODIFIED, REMOVED, then merged into the main specs | Revise each document; `analyze` reports mismatches but does not fix them | No dedicated mechanism found |
| **Development discipline** | Light: follows the task list | Medium: implement, then `converge` until no gap remains | **Strong:** test first, with code review |
| **Existing projects** (future import) | Specs grow one change at a time | Has a guide for existing projects | Reads the existing code; no import step found |
| **Telemetry** | On by default, can be disabled | None mentioned in the pages we read | Only a logo loaded by the optional visual companion; can be disabled |
| **Expected best at** | Keeping specs correct over time | Step-by-step control and traceability | Brainstorming and code quality |
| **Main risk for dothelm** | Gates must be added by us | Heavier; documents can drift apart | Hardest to read from an adapter |

No tool gives a task a category, which dothelm needs to choose an agent. The kernel will have to add it in every case.

### 2.3 How each tool fits our board

| Our step | OpenSpec | Spec Kit | Superpowers |
|---|---|---|---|
| Brainstorming | `/openspec-explore`, then `proposal.md` | `assess` extension (optional) | `brainstorming` skill |
| Requirements | `specs/**/*.md` | `/speckit.specify` and `/speckit.clarify` → `spec.md` | Combined in one design document |
| Design | `design.md` | `/speckit.plan` → `plan.md` | Same design document |
| Tasks | `tasks.md` | `/speckit.tasks` → `tasks.md` | `writing-plans` → a plan file |
| Realisation | `/openspec-apply-change` | `/speckit.implement` and `/speckit.converge` | `subagent-driven-development` or `executing-plans` |

Two consequences:

- **The gates belong to dothelm, not to the tool.** None of the three enforces a human approval at each of our steps. For OpenSpec, use the expanded workflow (`openspec-new-change`, then `openspec-continue-change`) to produce documents step by step.
- **The board shows neutral step names.** File names depend on the adapter.

### 2.4 The trial

**Shared input:** this brief, once validated. **Scenario:** "create a new project" and its lifecycle (sections 3 to 5).

| Stage | Who takes part | Output | Ends when |
|---|---|---|---|
| 1. Specification | A, B and C | Requirements, design, tasks | You have scored all three |
| 2. Realisation | The best two | The project state machine with its tests, no interface | You choose the winner |

Stage 2 produces the first code in this repository. It needs your explicit go and a language choice (Q10).

**Keeping it fair**

- One branch per trial, created from the same commit: `exp/spec-openspec`, `exp/spec-speckit`, `exp/spec-superpowers`.
- Same agent, model and starting prompt. Pin each tool's version and turn telemetry off.
- Our own `brainstorming` and `spec-driven-workflow` skills would distort the result: the second teaches OpenSpec's format, and the first has the same name as a Superpowers skill. Remove both **on the trial branches only**.
- Superpowers commits its design document by itself. Tell it not to: our rule is to commit only when asked.
- Install each tool in the Dev Container, not on the host. Node.js 26.15.1 is already installed there (covers OpenSpec); Spec Kit also needs `uv` (and Python 3.11+ if absent).
- The third review is easier than the first because you know the subject by then. Run OpenSpec first so the default hypothesis does not benefit from this effect, note the order, and treat a gap of 3 points or less as a tie.

**Must pass** (otherwise the tool is out): a human can stop and correct it at every step; its output is plain files in Git; it works with Claude Code and at least one other agent we use.

**Score from 1 to 5:**

| Criterion | Question | Evidence to record |
|---|---|---|
| Clarity | Can you review the spec quickly and trust it? | Review time in minutes |
| Questions | Did it find real gaps in this brief, instead of guessing? | Useful questions; silent assumptions |
| Task quality | Are tasks small, checkable and linked to a requirement? | Share of tasks with criteria and a requirement |
| Change handling | Change one requirement after approval: is the update small and correct? | Files changed; leftovers |
| Parsing | Can an adapter read it without guessing? | Fields we would have to add |
| Effort | What did it cost? | Tokens, money, correction rounds |
| Extension | Can we add a `category` field to every task without changing the tool's code? | Files added; whether it survives a tool update |

Stage 2 adds one criterion: does the code meet the acceptance criteria, and how many corrections did it need?

**Result:** record it in `docs/decisions/0003-spec-workflow.md`. On a tie, choose OpenSpec, already planned as the first adapter. The result decides how we build dothelm; it also informs which adapter dothelm supports first, but the two can differ.

### 2.5 After the trial: start with one tool, extend when needed

Use the winner as it is, then add features only when a real need appears. All three tools allow this without changing their code:

| Tool | How to extend it |
|---|---|
| OpenSpec | Project settings, and custom workflows (our own steps and templates) in `openspec/schemas/`, kept in Git |
| Spec Kit | Extensions (commands, checks), presets (templates, terms) and workflows |
| Superpowers | Our own skills next to its skills |

**Where each feature goes:**

1. **In dothelm:** task categories (owned and validated by the kernel, even if an adapter omits them), human approvals, budgets and the choice of agent. They keep working if we change tools.
2. **In the tool's own customisation:** the content of documents only, such as a brainstorming brief or an optional inline `category` hint proposed in the task template.
3. **In our skills:** good practices borrowed from the other tools, such as Spec Kit's `clarify` (surfacing ambiguities before approval) and `converge` (auditing finished code against specs), plus Superpowers' brainstorming and test-first methods. All three are MIT-licensed: if we copy text, we keep the license notice.

**What to avoid:**

- **Forking a tool.** These projects change quickly, and we would have to merge every update ourselves.
- **Installing two full tools together.** Each brings its own workflow, and the agent would receive conflicting instructions.

**The tool's language does not limit ours.** dothelm runs external tools as separate processes and reads the files they produce, so it can be written in any language. Only the tool's runtime must be installed.

**Current hypothesis (to test, not assume):** OpenSpec plus borrowed skills. Its delta-spec model matches our rule that approved specs stay fixed and changes are new cards, and a custom schema can cover brainstorming. Spec Kit should win instead if its `clarify` and `converge` loops and richer task metadata cut human review time noticeably more during the trial.

---

## 3. Creating a project

| Field | Required | Default |
|---|---|---|
| Name (unique, lowercase, used in URLs) | Yes | – |
| Description | Yes | – |
| Repository | Yes | – |
| Monthly budget | Yes | Workspace default |
| Spec tool | Yes | Workspace default |
| First step | Yes | Brainstorming |
| Initial status | Yes | `stand_by` |

**Result:** the project opens on its Specification board with one first card.

**Cases to handle:**

- The name is already used: refuse and say so.
- The repository already contains code or specs: refuse and explain that import comes later. Creating over it would ignore existing work.
- The repository cannot be reached: save nothing, keep the form filled in.

**Import, later.** From specifications: cards land on the step that matches the documents found, and a human confirms before anything counts as approved. From source code: an agent drafts requirements and design, which always start unapproved.

---

## 4. Phase and status

The **phase** says what kind of work the project is doing. The **status** says whether it can move.

### 4.1 Phase

| Phase | Purpose | Default board |
|---|---|---|
| `specification` | Turn an idea into approved requirements, design and tasks | Specification |
| `realisation` | Carry out approved tasks and validate the results | Realisation |

| Option | For | Against |
|---|---|---|
| A. One phase at a time; the other board is closed | Simplest to explain | Specifying the next feature stops all development |
| **B. The phase sets the default board; both stay open (recommended)** | New features can be specified while tasks run | The phase is a summary, not a lock |

With option B, the project moves to `realisation` when its first spec is approved. The human can change the phase back.

### 4.2 Status

You proposed `stand_by`, `running` and `blocked`. Two are missing: `completed` and `archived`.

| Status | Meaning | Set by |
|---|---|---|
| `stand_by` | Paused on purpose: no agent starts. Humans can still review and approve | Human |
| `running` | Agents may work, and something can move | Human |
| `blocked` | Meant to run, but nothing can move | **Computed** from `running` |
| `completed` | All planned work is done. Can be reopened | Human; suggested when everything is done |
| `archived` | Read-only and hidden from active lists. Its costs still count | Human |

Considered and rejected: `draft` (same as `specification` + `stand_by`), and `error` or `budget_exceeded` (these are reasons for being blocked).

| From | To | Trigger |
|---|---|---|
| `stand_by` | `running` | Human resumes |
| `running` or `blocked` | `stand_by` | Human pauses |
| `running` | `blocked`, and back | Computed |
| `running`, `blocked` or `stand_by` | `completed` | Human; refused while a task is in progress or in review |
| `completed` or `archived` | `stand_by` | Human reopens or restores |
| `stand_by` or `completed` | `archived` | Human |

### 4.3 When is a project blocked?

A `running` project is `blocked` when one of these is true:

1. its budget is used up; or
2. **no** card or task can move by itself, and at least one is waiting for something.

One failed task does not block a project whose other tasks are still running. The failure appears on the task and in the Home alerts. Otherwise most active projects would show `blocked` most of the time, and the status would stop meaning anything.

A blocked project lists every reason that applies:

| Reason | Example | How to unblock |
|---|---|---|
| `awaiting_validation` | A spec step or a task needs review; proposed tasks have not been moved to To do | Approve, request changes, or choose tasks |
| `awaiting_input` | An agent asked a question | Answer |
| `execution_error` | A run failed after its retries | Retry or change the task |
| `budget_reached` | 100% of the monthly budget is used | Raise the budget or wait for the next month |
| `resource_unavailable` | Missing API key, rate limit, local model offline | Fix the provider or assign another agent |

If nothing is left to do at all, the project is not blocked: dothelm suggests marking it as completed.

---

## 5. The two boards

### 5.1 Is brainstorming worth adding?

**Yes, as an optional step.** Kiro's steps assume you already know what you want. Without an earlier step, the AI fills the gaps in a vague idea by itself, which breaks the rule that the human decides. All three tools we will test offer an exploration step before requirements.

Two limits keep it light:

- **It can be skipped** for a small, clear change. The card then starts in Requirements.
- **It ends with something concrete:** a short brief with the goal, scope, out of scope and decisions. It cannot be approved while a question is open.

### 5.2 Specification board

One card is one **spec**: a capability or a change, such as "Project lifecycle". A project usually has several, at different steps.

```
Brainstorming ─► Requirements ─► Design ─► Tasks ─► Approved
  (optional)       (Kiro 1)     (Kiro 2)  (Kiro 3)
               each arrow is a human approval
```

| Column | What the AI prepares | What the human approves |
|---|---|---|
| Brainstorming | Questions, options, a brief | The goal, the limits and the decisions |
| Requirements | Testable requirements with scenarios | What will be built |
| Design | Architecture, risks, test approach | How it will be built |
| Tasks | Small tasks with category, criteria and dependencies | The breakdown |
| Approved | – | – (the tasks are now on the Realisation board) |

Inside a column, a card is in one of three states:

| State | Who acts next |
|---|---|
| Drafting | AI |
| Needs approval | Human: approve, request changes, or answer open questions |
| Changes requested | AI |

**Going back.** A card can return to an earlier step. The later documents are kept, but each must be approved again, because they were based on something that changed.

**After approval.** An approved spec does not move again. A later change is a new card that refers to it, so running tasks keep a stable reference.

### 5.3 Realisation board

```
Proposed ─► To do ─► In progress ─► Review ─► Done
        human    system        checks     human
```

| Column | Meaning |
|---|---|
| Proposed | Created from an approved spec, not yet allowed to run |
| To do | Chosen by the human; starts when the project is `running` and an agent is free |
| In progress | An agent is working; may show **Error** or **Needs answer** |
| Review | Automated checks passed; waiting for validation |
| Done | Validated against the acceptance criteria |

### 5.4 Risk: too many approvals

A new feature goes through four spec approvals, then a choice of tasks, then one review per task. The README names review as the real bottleneck, so this must stay cheap:

- one **Reviews** page lists everything waiting, specs and tasks together, oldest first;
- small changes skip brainstorming;
- measure review time during the trial. If four approvals prove too many, merging Requirements and Design for small changes is the first thing to try.

### 5.5 Example

1. You create `billing-portal`. It opens in `specification`, `stand_by`, with one card in Brainstorming.
2. You resume it. It is `running`: the AI drafts the brief.
3. The brief is ready and nothing else can move: `blocked`, reason `awaiting_validation`.
4. You answer the open questions and approve. The AI drafts the requirements: `running` again.
5. You approve the tasks. They appear in Proposed and the phase becomes `realisation`.
6. You move two tasks to To do. One fails while the other still runs: the project stays `running`, with an alert on Home.

---

## 6. Decisions for human validation

Answer with "OK" or a change for each line. Q1 to Q7 keep their original numbers; Q8 to Q14 are new.

| # | Question | Recommendation | Your decision |
|---|---|---|---|
| Q1 | Which tools do we test? | OpenSpec, Spec Kit, Superpowers; code only for the best two | *Pending* |
| Q2 | Keep Brainstorming as the first step? | Yes, optional, ending with a brief | *Pending* |
| Q3 | Keep Approved as the last column? | Yes: it marks the handoff to Realisation | *Pending* |
| Q4 | Can new specs be written during `realisation`? | Yes: both boards stay open (option B) | *Pending* |
| Q5 | Which statuses? | `stand_by`, `running`, `blocked`, `completed`, `archived` | *Pending* |
| Q6 | How does a project become `blocked`? | Computed only, when nothing can move. To stop a project by hand, use `stand_by` | *Pending* |
| Q7 | Initial status of a new project? | `stand_by`, so nothing is spent before you start it | *Pending* |
| Q8 | What happens to running agents when you pause a project? | They finish their current run and nothing new starts. The alternative, stopping them at once, loses paid work | *Pending* |
| Q9 | If an earlier step changes, are later approvals still valid? | No: later documents are kept but must be approved again | *Pending* |
| Q10 | Which language for stage 2 of the trial? | Your choice; it can wait until stage 1 is scored. The market study notes a preference for Rust, then Python, then C# | *Pending* |
| Q11 | What do we specify first? The market study (D4) recommends the task schema and its state machine | The project lifecycle, as you asked, then the task schema | *Pending* |
| Q12 | Does the phase change by itself when the first spec is approved? | Yes: the approval is already a human decision | *Pending* |
| Q13 | Where does a new project's repository come from? | An existing empty repository. Creating one on GitHub needs extra permissions and can come later | *Pending* |
| Q14 | How do we add features to the chosen tool? | Use it unmodified, with a pinned version. Extend it through its own customisation and our skills; keep categories, approvals, budgets and routing in dothelm. No fork ([section 2.5](#25-after-the-trial-start-with-one-tool-extend-when-needed)) | *Pending* |

**Next step:** once these are answered, prepare the three trial branches and start stage 1.
