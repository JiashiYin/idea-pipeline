# Robot policies trained on Newton before 1.8.0 with SolverXPBD at more than one solver iteration learned a stiffer world than their configuration states: re-evaluated under 1.8.0 at identical settings, at least one in three of the released affected policies loses more success than two re-seeded evaluations of the same policy differ, and raising the configured stiffness to the old effective value restores it.

`CL-W49-P2` · lane **L5** · status **killed** · rank — · position solo · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 0. Next action: see First steps.

## The claim

- **Headline:** Robot policies trained on Newton before 1.8.0 with SolverXPBD at more than one solver iteration learned a stiffer world than their configuration states: re-evaluated under 1.8.0 at identical settings, at least one in three of the released affected policies loses more success than two re-seeded evaluations of the same policy differ, and raising the configured stiffness to the old effective value restores it.
- **Current belief (the field's):** see data/reports/2026-W49-pressure-points.md Section 2 (the owners' own text quoted) and the red-team log
- **If true:** see the pressure synthesis Section 5
- **If false:** see the red-team log: the kill outcome is in print or in the owners' files

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** —
- **Impact ceiling:** —
- **Relevance:** —
- **Kill probe:** —
- **Density and ownership:** —
- **Why now:** —
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | untested |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |


## Kill search

### Concept level (CL-W49-P2) — killed (2026-12-06)
killed at the pressure red team (2026-12-06): Gate 0 — the affected population is empty with a structural reason (Newton's released policies are mjw/physx ONNX; Isaac Lab has 39 MJWarp task configs and 0 XPBD; GitHub-wide XPBD at iterations > 1 appears only in cloth/FEM demo and data-collection scenes; the 1.8.0 fix #2933 covers springs, bending and tetrahedra while the joint-drive counterpart #4315 is open, so the treatment is null on robot policies; the friction-creep line is SolverSteel's). The owner-side question survives as C-W49-OWN-E3 (parked, lab).
Full record: [`data/reports/2026-W49-pressure-redteam.md`](../../../data/reports/2026-W49-pressure-redteam.md).

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Read the kill section; the claim is closed unless a new probe or a new enabling piece re-opens it (write that in your section).

## Decisions for Jacob

- (none pending)

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-06 — claim killed: W49 top-down pass: seeded by the monthly pressure review and killed by its red team the same day; killed at the pressure red team (2026-12-06): Gate 0 — the affected population is empty with a structural reason (Newton's released policies are mjw/physx ONNX; Isaac Lab has 39 MJWarp task configs an

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-P2`, version 1)
