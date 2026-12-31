---
name: documentation
description: Documentation rules - English only, concise, audience-first, decision records (ADR), dated research with sources and confidence. Use when writing or editing any document, README, spec prose or decision record.
---

# Documentation

## Rules

- **English only** in the repository.
- Write for a named reader; lead with the conclusion, then the detail.
- Short sentences, active voice, concrete words. Tables for comparisons.
- One topic per document; link instead of repeating (single source of truth).
- Date research documents, cite sources inline, and mark confidence (verified / single source / conflicting). Never present an estimate as a fact.
- Do not edit source research in `reports/` or `research_notes/`; write a new document that supersedes it and say so.

## Decision records (ADR)

Record each significant decision in `docs/decisions/NNNN-title.md` when the first one is taken (create the folder then, not before):

```markdown
# NNNN. <Decision>
Date: YYYY-MM-DD · Status: proposed | accepted | superseded by NNNN

## Context
## Options considered
## Decision
## Consequences
```
