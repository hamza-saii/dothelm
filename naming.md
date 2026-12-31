# Project naming

**Date:** 31 December 2026 · **Status:** decided — **dothelm** ([ADR 0001](docs/decisions/0001-project-name.md)).

## Brief

- Short, memorable, brandable; works for an open-source developer tool that orchestrates AI agents under human control.
- No constraint; the former company name *dotland* (products like *dot-copro*) is an optional lineage.
- Imagery explored: orchestra, hive, forge, foreman, workshop, and — the strongest fit — **a ship**:
  - **captain** = the human, who decides and validates;
  - **bosun** = the kernel, which receives orders, dispatches work to the crew and reports back;
  - **crew** = interchangeable agents;
  - **deck / helm** = the board and the control point;
  - **"aye"** = the sailor's "yes", i.e. human approval.
- Must not contain "Claude" or "Anthropic" (Anthropic terms).

## Method

101 candidates checked automatically on 2026-12-31 in three rounds (real words, compounds, then short coined names):

- **Domains:** `.com` (Verisign whois), `.dev` (Google Registry RDAP), `.io` and `.ai` (registry whois).
- **Namespaces:** GitHub user/organisation, npm, crates.io (Rust), PyPI.

Limits:

- "taken" for a domain often means parked: it may be for sale.
- GitHub "taken" means a user or organisation exists with that exact name; a repository name can still be used under another organisation.
- **No trademark search was done** (INPI, EUIPO, USPTO, WIPO). Required before choosing.
- `.dev` was not checked in round 1 (`unchecked`).

## Findings

- Every common English word tried (bosun, gaffer, tiller, forge, loom, foreman, conductor, quorum…) is taken everywhere.
- Every short name (4–5 letters) has its `.com` taken.
- The only names free on **all eight** checks are **dotbosun** and **taskbosun**.

## Shortlist

| Name | Meaning | Free | Taken |
|---|---|---|---|
| **dothelm** | "The human at the helm"; keeps the *dot* lineage | .dev .io .ai, GitHub, npm, crates, PyPI | .com |
| **dotbosun** | The bosun dispatches the crew; *dot* lineage | everything | — |
| **ayedeck** | "Aye" (approval) + deck (board) | .dev .io .ai, GitHub, npm, crates, PyPI | .com |
| **taskbosun** | Explicit version of the bosun image | everything | — |
| **bosunly** | Short bosun variant | .dev .io .ai, GitHub, npm, crates, PyPI | .com |
| **leashwork** | "Agents on a leash" — the human holds it | .dev .io .ai, GitHub, npm, crates, PyPI | .com |
| **signoffly** | Sign-off = human validation | .dev .io .ai, GitHub, npm, crates, PyPI | .com |
| **decklane** | Ship's deck + kanban lanes | .dev .io .ai, GitHub, npm, crates, PyPI | .com |
| **tasquire** | Task + squire (who serves the knight) | .dev .io .ai, GitHub, npm, crates, PyPI | .com |
| quayr | Quay, where ships are loaded (5 letters) | .dev .io .ai, npm, crates, PyPI | .com, GitHub |
| bosnr | Short bosun (5 letters) | .dev .io .ai, npm, crates, PyPI | .com, GitHub |
| keelr | Keel, what keeps the ship steady (5 letters) | .io .ai, npm, crates, PyPI | .com, .dev, GitHub |

**Recommendation:** **dothelm**. It carries the core promise (the human keeps control), keeps the *dot* lineage, reads well (`dothelm.dev`, `npx dothelm`, `cargo install dothelm`), and only the `.com` is taken. Runner-up: **dotbosun** (free everywhere, but the word "bosun" is less known outside sailing). Short names (≤ 5 letters) all lose the `.com` and mostly GitHub; none stands out enough to justify that.

## Next steps

1. ~~User picks a name~~ — **dothelm** chosen on 2026-12-31.
2. Trademark search on dothelm (EUIPO/INPI for France and the EU, USPTO, WIPO Global Brand Database) in software classes 9 and 42.
3. Check whether the `.com` is for sale, if wanted.
4. Reserve the domain(s), the GitHub organisation and the package names together.

## Appendix: all results

| Name | .com | .dev | .io | .ai | GitHub | npm | crates | PyPI |
|---|---|---|---|---|---|---|---|---|
| gaffer | taken | unchecked | taken | taken | taken | taken | taken | taken |
| bosun | taken | unchecked | taken | taken | taken | taken | taken | taken |
| atelier | taken | unchecked | taken | taken | taken | taken | taken | taken |
| apiary | taken | unchecked | taken | taken | taken | taken | taken | taken |
| cadenza | taken | unchecked | taken | taken | taken | taken | taken | **free** |
| tutti | taken | unchecked | taken | taken | taken | taken | taken | taken |
| kiln | taken | unchecked | taken | taken | taken | taken | taken | taken |
| loom | taken | unchecked | taken | taken | taken | taken | taken | taken |
| capstan | taken | unchecked | taken | taken | taken | taken | taken | taken |
| taskwright | taken | unchecked | **free** | taken | taken | taken | **free** | taken |
| overseer | taken | unchecked | taken | taken | taken | taken | taken | taken |
| muster | taken | unchecked | taken | taken | taken | taken | taken | taken |
| roster | taken | unchecked | taken | taken | taken | taken | taken | taken |
| shipwright | taken | unchecked | taken | taken | taken | taken | taken | taken |
| podium | taken | unchecked | taken | taken | taken | taken | taken | taken |
| cadre | taken | unchecked | taken | taken | taken | taken | taken | taken |
| foreman | taken | unchecked | taken | taken | taken | taken | taken | taken |
| quorum | taken | unchecked | taken | taken | taken | taken | taken | taken |
| hivewright | taken | unchecked | taken | taken | taken | **free** | **free** | **free** |
| forgewright | taken | unchecked | taken | taken | taken | **free** | taken | **free** |
| dotcrew | taken | unchecked | taken | taken | **free** | **free** | **free** | **free** |
| dotforge | taken | unchecked | taken | taken | taken | **free** | **free** | **free** |
| dothive | taken | unchecked | **free** | **free** | taken | **free** | **free** | **free** |
| dotbosun | **free** | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| specwright | taken | taken | taken | taken | taken | taken | **free** | taken |
| specforge | taken | taken | taken | taken | taken | taken | **free** | taken |
| coxswain | taken | taken | **free** | taken | taken | taken | taken | taken |
| tiller | taken | taken | taken | taken | taken | taken | taken | taken |
| helmwork | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| steerly | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| taskbosun | **free** | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| crewdeck | taken | taken | taken | taken | taken | taken | **free** | taken |
| hivekeep | taken | **free** | **free** | **free** | taken | **free** | **free** | **free** |
| combwork | taken | **free** | **free** | **free** | taken | **free** | **free** | **free** |
| forgeline | taken | taken | taken | taken | **free** | taken | **free** | **free** |
| orkestr | taken | taken | taken | taken | taken | taken | **free** | taken |
| taskara | taken | **free** | **free** | taken | taken | taken | **free** | taken |
| spekto | taken | taken | **free** | taken | taken | **free** | **free** | **free** |
| gantro | taken | taken | taken | **free** | taken | **free** | **free** | **free** |
| conducto | taken | taken | taken | taken | taken | taken | taken | taken |
| wrightly | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| dotspec | taken | taken | **free** | taken | taken | taken | taken | **free** |
| dothelm | taken | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| leashwork | taken | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| reinly | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| helmsy | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| taskgate | taken | **free** | taken | taken | taken | taken | **free** | taken |
| specgate | taken | taken | **free** | taken | taken | **free** | taken | taken |
| gatewright | taken | **free** | taken | taken | taken | taken | **free** | **free** |
| repofleet | taken | **free** | **free** | taken | **free** | **free** | **free** | taken |
| fleetdeck | taken | taken | taken | taken | taken | taken | **free** | taken |
| shipdeck | taken | taken | taken | taken | taken | taken | **free** | **free** |
| vettr | taken | taken | taken | **free** | taken | **free** | **free** | **free** |
| signoffly | taken | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| delegent | taken | taken | taken | taken | taken | taken | **free** | taken |
| opifex | taken | taken | taken | taken | taken | taken | taken | taken |
| kairn | taken | taken | taken | taken | taken | taken | **free** | taken |
| praetor | taken | taken | taken | taken | taken | taken | taken | taken |
| orrery | taken | taken | taken | taken | taken | taken | taken | taken |
| charterly | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| gatelog | taken | **free** | taken | **free** | taken | **free** | **free** | **free** |
| tasquire | taken | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| cairnly | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| decklane | taken | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| helmly | taken | taken | **free** | taken | taken | **free** | **free** | **free** |
| bosunly | taken | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| bosn | taken | taken | taken | taken | taken | taken | taken | taken |
| ayeo | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| ayex | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| kelo | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| keelr | taken | taken | **free** | **free** | taken | **free** | **free** | **free** |
| rudr | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| helmr | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| helmo | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| jibr | taken | taken | taken | taken | **free** | **free** | **free** | **free** |
| tackl | taken | taken | taken | taken | taken | taken | **free** | **free** |
| mastr | taken | taken | taken | taken | taken | taken | taken | **free** |
| dekko | taken | taken | taken | taken | taken | taken | **free** | taken |
| navo | taken | taken | taken | taken | taken | **free** | **free** | taken |
| crewo | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| oarly | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| spekt | taken | taken | taken | taken | taken | **free** | taken | **free** |
| speq | taken | taken | taken | taken | taken | taken | taken | taken |
| tasq | taken | taken | taken | taken | taken | taken | **free** | taken |
| tazk | taken | taken | **free** | taken | taken | taken | taken | **free** |
| kanbo | taken | taken | taken | **free** | taken | **free** | **free** | **free** |
| gatr | taken | taken | taken | taken | taken | **free** | taken | **free** |
| vetto | taken | taken | taken | taken | taken | **free** | taken | taken |
| signo | taken | taken | taken | taken | taken | taken | taken | **free** |
| nodd | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| warda | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| quayr | taken | **free** | **free** | **free** | taken | **free** | **free** | **free** |
| kerno | taken | taken | taken | taken | taken | taken | taken | taken |
| kernl | taken | taken | taken | taken | taken | taken | taken | taken |
| duxo | taken | **free** | taken | taken | taken | **free** | **free** | **free** |
| taska | taken | taken | taken | taken | taken | taken | taken | taken |
| mando | taken | taken | taken | taken | taken | taken | **free** | taken |
| skipr | taken | taken | taken | taken | taken | **free** | **free** | **free** |
| bosnr | taken | **free** | **free** | **free** | taken | **free** | **free** | **free** |
| ayedeck | taken | **free** | **free** | **free** | **free** | **free** | **free** | **free** |
| ayeops | taken | taken | **free** | **free** | taken | **free** | **free** | **free** |
