---
name: brainstorming
description: Structured pre-specification brainstorming with human gates - explore problem framing, scope, non-goals, options, trade-offs, and open questions before writing formal requirements. Use when starting a new project, a new capability, or an ambiguous design decision.
---

# Brainstorming

Brainstorming is the optional **first step** of the specification phase — before writing formal requirements (`SHALL`/`WHEN`/`THEN`), design, or tasks.

Its goal is to align the human and the AI on **what we are solving and what we are not solving**, so formal specs do not bake in unvalidated guesses.

## When to use — and when to skip

- **Use** when creating a new project, scoping a new major capability, or choosing between competing tools/architectures.
- **Skip** for bug fixes, small well-defined changes, or imported specifications that are already clear. Never force ceremony (YAGNI / KISS).

## Process

1. **Frame the goal and boundaries:** state the core problem, who it is for, what is **in scope**, and what is explicitly **out of scope** (including future capabilities that must not be blocked by today's design).
2. **Challenge and complete the model:** spot missing states, edge cases, or hidden coupling (e.g., separating orthogonal concepts instead of mixing them).
3. **Propose options with trade-offs:** for every non-trivial choice, present 2–3 concrete options, pros/cons, and a clear recommendation. Never decide silently on the human's behalf.
4. **Check before you write:** verify claims about external tools against their own documentation, and compare the proposal with earlier decisions in the repository. Walk one concrete example through the states and rules: contradictions show up there first.
5. **Produce a concrete exit artifact:** write a short Markdown document in `docs/brainstorming/<topic>.md` containing:
   - Goal and scope / out-of-scope table
   - Core concepts and lifecycle / workflow
   - Options considered and recommendation
   - A numbered **Decisions for human validation** table (`Pending` until approved)
6. **Stop at the human gate:** wait for the human to validate or adjust the open decisions before moving to formal Requirements.

## Exit criteria (gate to Requirements)

- [ ] Goal and explicit out-of-scope items are agreed by the human.
- [ ] Every open question in the decision table has a human decision (or is explicitly deferred).
- [ ] No speculative features or premature implementation details remain.

## Anti-patterns

- Writing production code or scaffolding frameworks during brainstorming.
- Endless open-ended discussion with no structured decision table.
- Presenting only one option as a fait accompli.
- Skipping straight to formal `SHALL` requirements when key product choices are still ambiguous.
