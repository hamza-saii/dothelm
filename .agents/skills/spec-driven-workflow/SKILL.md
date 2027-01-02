---
name: spec-driven-workflow
description: Spec-first workflow with human gates - writing proposals and specs, breaking work into small verifiable tasks, defining acceptance criteria. Use when writing or changing a spec, planning work, or splitting a feature into tasks.
---

# Spec-driven workflow

The spec is the source of truth. Code, tasks and reviews trace back to it.

## Flow and gates

```
[brainstorming] ──(human approves)──► requirements ──(human approves)──► design
   ──(human approves)──► tasks ──(human approves)──► [Realisation]
   proposed ──(human moves to todo)──► execution ──► automated checks ──(human validates)──► done
```

- `brainstorming` is optional: use it for new projects or ambiguous features (see `brainstorming` skill); skip it for small, clear changes.
- A gate is never skipped silently. If a gate is skipped on purpose, write down who decided and why.
- The AI proposes; the human decides at every gate.

## Writing a spec (OpenSpec style)

- One capability per spec file.
- Requirements use `### Requirement: <name>` and are stated with **SHALL/MUST**.
- Each requirement has at least one `#### Scenario:` written as **WHEN … THEN …**.
- Changes are written as deltas (ADDED / MODIFIED / REMOVED) in a change folder, then merged when done.
- State what is **out of scope** explicitly.

## Breaking work into tasks

A good task is:

| Property | Check |
|---|---|
| **Small** | Reviewable in one sitting (rule of thumb: under ~300 changed lines or one deliverable) |
| **Verifiable** | Has acceptance criteria a reviewer or a test can check |
| **Traceable** | References the requirement id(s) it implements |
| **Independent** | Can be done and validated without waiting on unfinished tasks, or declares its dependencies |
| **Categorised** | Has one category (dev, frontend, docs, …) so it can be routed |

Task template:

```markdown
- id: <stable id>
  title: <imperative, specific>
  category: <dev | frontend | docs | …>
  spec_ref: <requirement id>
  acceptance:
    - <observable, checkable criterion>
  depends_on: []
```

## Acceptance criteria

- Observable behaviour, not implementation ("returns 404 when…", not "uses a dict").
- Include the unhappy path.
- If a criterion cannot be checked, rewrite it until it can.

## Anti-patterns

- Specs that describe the solution instead of the need.
- Tasks named "implement feature X" with no criteria.
- Changing behaviour without updating the spec first.
