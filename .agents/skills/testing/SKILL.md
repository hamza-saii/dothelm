---
name: testing
description: Testing practices - what to test, test pyramid, TDD when useful, FIRST and Arrange-Act-Assert, contract tests for adapters. Use when writing, planning or reviewing tests.
---

# Testing

Tests prove the acceptance criteria and make change safe.

## What to test

- Every acceptance criterion has at least one test.
- The domain (state machine, routing, gates, budgets) is tested thoroughly with fast unit tests.
- Each adapter port has a **contract test suite** that every adapter passes.
- Integration tests cover the real boundaries (subprocess, HTTP) — few, but real.
- Test behaviour, not implementation details.

## Shape

- **Pyramid:** many unit tests, some integration tests, very few end-to-end tests.
- **FIRST:** Fast, Isolated, Repeatable, Self-validating, Timely.
- **Arrange-Act-Assert**, one behaviour per test, a name that states the expected behaviour (`rejects_transition_to_done_without_human_approval`).

## TDD

Use red → green → refactor when the behaviour is clear and the logic matters (state machine, rules, parsers). Skip strict TDD for spikes; delete spike code or rewrite it with tests.

## Rules

- No network or real LLM calls in unit tests; use fakes at the port level.
- No sleeping for timing; inject clocks.
- A bug fix starts with a failing test that reproduces it.
- Flaky tests are bugs: fix or delete, never ignore.
- Coverage is a signal, not a goal.
