---
name: code-review
description: Review checklist for code, specs and documents - correctness against the spec, simplicity, design principles, tests, security, clarity. Use when reviewing a change, a pull request, a spec or a document, or before declaring a task done.
---

# Review

Review against the spec first, style last.

## Order

1. **Spec:** does the change do what the referenced requirement and acceptance criteria say — no more, no less?
2. **Correctness:** edge cases, error paths, concurrency, data loss.
3. **Simplicity:** anything speculative (YAGNI)? a simpler way (KISS)? duplicated knowledge (DRY)?
4. **Design:** right module? kernel free of vendor code? adapter rules respected?
5. **Tests:** do they prove the criteria? would they fail if the code were wrong?
6. **Security:** secrets, permissions, injection, untrusted input, licenses (see `security-baseline`).
7. **Clarity:** names, small functions, comments explain *why* not *what*.

## How to report

- Rank findings: **blocking** (wrong, unsafe), **should fix**, **nit**.
- Each finding: where, what is wrong, a concrete failing scenario, a suggested fix.
- Say plainly when nothing blocking was found.

## Self-review before handing over

- Re-read the diff as a stranger.
- Run the tests and linters; report results honestly, including failures.
- Confirm every acceptance criterion and list any that are not met.
