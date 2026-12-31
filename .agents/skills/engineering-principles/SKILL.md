---
name: engineering-principles
description: Core design principles (YAGNI, KISS, DRY, SOLID, separation of concerns, composition over inheritance, fail fast) and when NOT to apply them. Use when designing, writing, refactoring or reviewing code, specs or architecture.
---

# Engineering principles

Principles are tools for trade-offs, not rules to maximise. The goal is code and designs that are **easy to change**.

## Priority order when principles conflict

1. **Correct** — it does what the spec says.
2. **Simple** — KISS and YAGNI beat DRY and SOLID when they disagree.
3. **Clear** — a reader understands it without the author.
4. **Changeable** — the next likely change is cheap.
5. **Fast** — only when measured.

## YAGNI — You Aren't Gonna Need It

Build only what the current, approved task requires.

- No speculative options, flags, abstractions, plugins or config "for later".
- No interface with a single implementation unless it is an **adapter boundary** named in the architecture (see `adapter-architecture`).
- Prefer deleting code to keeping it "just in case".
- Ask: *is there a task or acceptance criterion that needs this today?* If not, don't build it.

## KISS — Keep It Simple

- Choose the most boring solution that works: standard library before dependency, function before class, file before database.
- One way to do each thing.
- Short functions with one level of abstraction; early returns over nested conditions.
- If an explanation needs a diagram, the design may be too complex.

## DRY — Don't Repeat Yourself (knowledge, not text)

- DRY is about a **single source of truth for a piece of knowledge** (a rule, a schema, a constant), not about identical-looking lines.
- **Rule of three:** tolerate duplication twice; extract on the third occurrence, once the shared concept is clear.
- A wrong abstraction costs more than duplication. Prefer duplication over coupling two things that change for different reasons.

## SOLID

| Principle | Meaning | Practical check |
|---|---|---|
| **S** — Single responsibility | A module has one reason to change | Can you name it without "and"? |
| **O** — Open/closed | Extend behaviour by adding code, not editing stable code | New adapter = new file, kernel untouched |
| **L** — Liskov substitution | Any implementation of an interface is usable wherever the interface is expected | Adapters pass the same contract tests |
| **I** — Interface segregation | Small, focused interfaces | No adapter implements methods it does not need |
| **D** — Dependency inversion | Core depends on abstractions; details depend on the core | The kernel never imports a vendor SDK |

Apply SOLID at **boundaries** (kernel ↔ adapters). Inside a small module, plain functions are fine.

## Other principles

- **Separation of concerns:** domain logic, I/O and presentation live apart. The task state machine knows nothing about HTTP, GitHub or a specific LLM.
- **Composition over inheritance:** assemble behaviour from small parts; avoid deep class hierarchies.
- **Fail fast:** validate inputs at the boundary, raise clear errors early, never swallow exceptions silently.
- **Principle of least surprise:** names and behaviour match what a reader expects.
- **Law of Demeter:** talk to direct collaborators, not to their internals (`a.b().c().d()` is a smell).
- **Make illegal states unrepresentable:** encode rules in types and the state machine, not in comments.
- **Boy-scout rule:** leave touched code slightly better — within the scope of the task.

## Anti-patterns to flag

- Premature abstraction, generic "manager"/"helper"/"utils" modules.
- Configuration for things that never vary.
- Hidden global state; side effects in getters.
- Copy-paste of business rules across modules.
- Clever code that needs a comment to be understood.
