# 0001. Name the project "dothelm"

Date: 2026-12-31 · Status: accepted

## Context

The project needed a short, brandable name for an open-source developer tool that orchestrates AI agents under human control. The founder's former company, *dotland*, offered an optional lineage. 101 candidates were checked across domains (.com, .dev, .io, .ai) and namespaces (GitHub, npm, crates.io, PyPI) — see [naming.md](../../naming.md).

## Options considered

| Option | For | Against |
|---|---|---|
| **dothelm** | States the core promise (the human stays at the helm); *dot* lineage; free on .dev, .io, .ai, GitHub, npm, crates.io, PyPI | .com taken |
| dotbosun | Free everywhere; the bosun dispatches the crew | "Bosun" is little known outside sailing |
| ayedeck | "Aye" = approval, deck = board | Less obvious meaning; .com taken |
| Short names (≤ 5 letters) | Short | .com and usually GitHub taken everywhere |

## Decision

**dothelm.** The helm is where a ship is steered from: the human keeps control while agents crew the ship. That is the product's main differentiator, so the name carries the pitch. The *dot* prefix keeps continuity with *dotland*.

## Consequences

- Reserve `dothelm.dev` (primary), `dothelm.io` / `dothelm.ai` if wanted, the `dothelm` GitHub organisation and the npm, crates.io and PyPI names together.
- **Still to do before any public use:** a trademark search (EUIPO/INPI, USPTO, WIPO, classes 9 and 42). If it finds a conflict, this decision is superseded.
- `dothelm.com` is taken; check later whether it is for sale.
- The name must never include "Claude" or "Anthropic" (Anthropic terms).
