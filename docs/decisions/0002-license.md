# 0002. License dothelm under Apache-2.0

Date: 2026-12-31 · Status: accepted

## Context

dothelm is open source first, should be tested by companies and solo developers, and has no business model yet. The license is the one decision that cannot be quietly revised later: users punish relicensing far more than the initial choice (Redis → Valkey, Terraform → OpenTofu). See [market-study-2026-12-31.md](../../market-study-2026-12-31.md), section 7.

## Options considered

| Option | For | Against |
|---|---|---|
| **Apache-2.0** | OSI open source; accepted by enterprise legal teams; explicit patent grant; easy for third parties to write adapters; open-core (`ee/`) possible later | No protection against a third party reselling a hosted version |
| AGPL-3.0 + CLA | Deters cloud resellers; keeps a dual-license path | Banned by many companies; dual licensing requires a CLA from the first contribution |
| FSL | Blocks competitors for two years | Not open source; contradicts the positioning |

## Decision

**Apache-2.0** for the whole repository. The project's protection comes from its name (trademark) and its pace, not from copyleft.

## Consequences

- `LICENSE` contains the Apache-2.0 text.
- Contributions use the **DCO** (`Signed-off-by:` in each commit); no CLA, since no dual licensing is planned.
- Paid features, if any, will live in a separate `ee/` folder under a different license — created only when the first paid feature exists (YAGNI).
- Dependencies must be compatible: no AGPL/GPL code linked into dothelm; copyleft tools are integrated out of process only (see `security-baseline` and `adapter-architecture` skills).
