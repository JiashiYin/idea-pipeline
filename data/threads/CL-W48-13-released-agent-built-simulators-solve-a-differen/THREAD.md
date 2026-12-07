# Released agent-built simulators solve a different equation from the one their own reports state: at least one in three of their certifiable implicit field steps is refuted or unsupported against the report's model while converging under refinement, and only a reference-free certificate sees it.

`CL-W48-13` · lane **L5** · status **killed** · rank None · position solo · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 0 (the named object does not exist: the welding enthalpy solver is explicit in time, the 'backward-Euler cloth' is engine code or a non-convex contact potential); Gate 1 (the probe's own step-0 census returns zero certifiable sub-steps against a threshold of three, with a structural reason); Gate 2B (no asserter for 'the field assumes convergence is the check'; the welding report verifies against two closed forms and a ledger); Gate 6 (the reaction-term majorant is in print in four fetched forms). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** Released agent-built simulators solve a different equation from the one their own reports state: at least one in three of their certifiable implicit field steps is refuted or unsupported against the report's model while converging under refinement, and only a reference-free certificate sees it.
- **Current belief (the field's):** Card 2610.40565 Gym-Anything (W44 card): the adversarial auditor 'found a real defect in about three quarters of our simulations' and the repaired simulations win 76% of blind physics comparisons judged by the same model; one named convergence check in 25 ('ink timestep and resolution convergence'). 2605.09360 (card neighbour, abstract): 39-40% of 220 single-shot LLM-generated MOOSE cases 'run and converge while solving the wrong physics', by a structural read. Card 2611.31211 (full text) sec. 1: 'a solver of the wrong equations converges just as well', shown on one problem with hand-planted bugs; sec. 7: 'Three LLM-written programs and five plausible bugs are a case study, too few for statistics' and 'A certificate bounds numerical error only; whether the stated model describes tissue is a question of validation'. The CL-W44-09 kill record: the released hack auditor 'Read[s] the code ... Actually run[s] the environment' and 'If you did not find a failure, say that; it does not establish that the environment cannot break'. No fetched source states a post-audit, output-level rate for agent-built simulators.
- **If true:** The audit loop and the lane's refinement audit (C-W44-14, the $d_t$ re-step) both pass the wrong-equation class on released code people train policies in; the verifier of record for agent-written field solves becomes a certificate against the report, and every release of an agent-built simulator owes a reference-free bound per solver, the way the card asks of PDE solvers; the proposed L6 lane gets its instrument.
- **If false:** If zero of three or more certifiable sub-steps are unsupported or refuted and the refinement audit agrees on every one: a model-written audit loop reaches certified correctness on its convex field solves, the L6 verifier question for field steps is answered by the auditor the owners already run, and 2605.09360's single-shot rate does not survive an audit loop — the first certificate-grade statement about an audit loop, cited by both owners. Parked at step 0 if fewer than three certifiable sub-steps exist (reopen trigger: a corpus with three or more).

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: card 2611.31211 sec. 7, 'Three LLM-written programs and five plausible bugs are a case study, too few for statistics', and sec. 1, 'a solver of the wrong equations converges just as well'; card 2610.40565 (Gym-Anything), the 75% pre-repair defect rate, the same-model judge and one convergence check in 25; 2605.09360's 39-40% silent wrong physics; the W47 digest's L6 proposal ('which verifiers catch the drift'); the CL-W44-05 residue ('physical invariants rather than a judge deciding validity') and the CL-W44-09 kill (an optimiser's null is uninformative). Who pays: groups training policies in agent-built worlds (Gym-Anything's 200 RL environments; RoboWorld; Alloy's audience), benchmark owners grading agent-written physics by execution or convergence, engine teams adding agent-written tasks.
- **Impact ceiling:** **floor**: A table of certifiable sub-steps with verdicts and the refinement comparison, cited by the Gym-Anything authors' next version and by the card's author as the first certificate audit of agent-built code. Requires steps 0-2. Judgment 0.5.; **middle**: The L6 lane's verifier of record for field solves becomes a certificate against the report; one agent-built-simulator pipeline adds it to its audit loop; C-W44-14 is re-filed as this probe's comparison arm. Requires one in three or more and a maintainer. Judgment 0.3.; **ceiling**: 'Converged is not correct' becomes a reporting rule for agent-built simulators: every release states, per solver, a reference-free bound against its stated model. Requires adoption by two pipelines. Judgment 0.1.
- **Relevance:** Robotics and learning faculty route: direct if L6 is adopted (the audit instrument for agent-built worlds), indirect otherwise (L5's verification leg, done the card's way). Systems route: zero. Engine builders: audience for the oracle ladder, not competitors (the J05 kill: optimisation is theirs; verification of agent-written code is not). Industry: groups using agent-generated environments for RL. Jacob's edge: direct, convex duality, a posteriori bounds, rounding enclosure; GPU work zero.
- **Kill probe:** Steps 0-2: 10 GPU-h, about $30, 12 days; dead if zero of three or more certifiable sub-steps are unsupported or refuted and the refinement audit agrees; parked at step 0 if fewer than three exist.
- **Density and ownership:** Not searched this session. From the card and the lane's kill reports: card 2611.31211 owns the certificate, the checker, the five-bugs-converge finding and the LLM case study on its one problem, and names 'a second test problem, localized bounds, a formally verified checker, and three-dimensional certificates' as his next steps (sec. 8) — Gate 6 risk: a 3-D cartesian heat-step checker is a 'three-dimensional certificate'; the differences are the object (released agent-built code audited against its own report, no reference) and the reaction-term majorant that needs no exactly conserving flux. 2605.09360 owns the structural rate on single-shot MOOSE inputs (card neighbour). 2611.12308 PDEViBench (abstract fetched 2026-11-29) owns the shortcut-solution audit by tracing the computation and rerunning on changed data, on 290 manufactured-solution tasks graded against the exact solution; refe…
- **Why now:** 2611.31211 (2026-11-23) shipped the checker and the taxonomy; Gym-Anything (2026-10-29) shipped agent-written custom solvers with reports; CL-W44-09 (2026-11-08) killed the optimiser version on the informativeness of its null, which a certificate's null does not share.
- **Register, and what it is not:** Measurement: a ruler on shipped artifacts (released agent-built simulators) with a verifier-choice consequence for L6 and for C-W44-14. It is not a new simulator, not a new certificate theory (the reaction-diffusion majorant is the classical form written for one step), not an optimiser search, and not a claim about rigid-contact steps, which the card's taxonomy says have no steady convex certificate outside the engine's own model.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (75% pre-repair defect rate, 76% blind win rate, one convergence check in 25 from 2610.40565; 39-40% of 220 from 2605.09360; five of five planted bugs converge with $R = 0.29$-$0.45$ and one of three LLM solvers certified from 2611.31211). Conditioning set: a property of (released code, stated model as read, logged state), deterministic given the state; the only random element is the reading of the report, handled by two readers whose disagreement is logged as 'spec ambiguous', never as 'refuted'. The majorant is written out in the candidate's glossary w… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: 10 GPU-h and about $30, under one GPU-week; kill written; both outcomes informative (a certificate audit of released code either way); the parked clause at step 0 and its reopen trigger written. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A pressure (the W47 digest's proposed L6, 'which verifiers catch the drift'; the CL-W44-05 residue 'physical invariants rather than a judge'; the card's 'too few for statistics'; 2605.09360's silent wrong physics) with a Route B ruler. Surprise three ways: expected — at least one in three sub-steps unsupported or refuted, every flagged one converging under refinement, the failing mode a boundary condition the report states and the code does not impose (judgment 0.35 for the quantifier, 0.6 for at least one, 0.8 for convergence, 0.5 for the mode); field assumes — audited simulations are… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: groups training policies in agent-built worlds (Gym-Anything's 200 RL environments; RoboWorld; Alloy's audience), benchmark owners grading agent-written physics by execution or convergence, engine teams adding agent-written tasks, the L6 lane's verifier choice. Proper-shaped; golden only if 'converged is not correct' becomes a reporting rule for two pipelines. |
| G4 | mechanism and consequence | Mechanism: a mesh study compares a solver with itself, so a wrong equation that converges to its own solution passes it; a certificate pairs the solver's field with a flux and bounds the distance to the stated equation's solution from both sides, so a dropped boundary condition or a swapped coefficient shows as a large $\eta$ or a refuted region quantity whatever the convergence order; agent-written solvers are checked by same-model auditors and at most one convergence study, which is why the class survives the audit loop. Consequence: the verifier of record changes (certificate against the r… |
| G5 | durability; lab-adjacent | Durable: the certificate audit applies to any agent-built simulator with a stated model and a convex field step; the count is one corpus's. Off-radar for frontier labs; lab-adjacent to engine builders (audience for the oracle ladder, not competitors — the J05 kill). |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words (a posteriori error estimate, guaranteed bound, functional majorant, equilibrated flux, hypercircle, reaction-diffusion, 'code verification', 'intent verification', 'agent-generated simulation', 'LLM-generated solver', 'wrong physics', 'silent failure', 'audit loop', 'self-run measurement', REPORT). Occupants: the card (certificate, checker, five-bugs-converge, three-program case study; next steps named), 2605.09360 (structural rate on single-shot inputs), 2611.12308 PDEViBench (shortcut audit, reference-graded), 2611.09038 (neural-operator ce… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-15 | The equations their reports state: a reference-free certificate audit of the implicit field solves inside released agen… | Steps 0-2: 10 GPU-h, about $30, 12 days; dead if zero of three or more certifiable sub-steps are unsupported or refuted and the refinement audit agrees; parked at step 0 if fewer than three exist. | killed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): card 2611.31211's certificate carried to released agent-built code against its own reports, with C-W44-14's refinement audit as the comparison arm; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-13.md): killed — gate Gate 0 (the named object does not exist: the welding enthalpy solver is explicit in time, the 'backward-Euler cloth' is engine code or a non-convex contact potential); Gate 1 (the probe's own step-0 c; The $0 census was run on all 25 released RoboWorld REPORTs: zero sub-steps state an implicit diffusion-type field…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-15 killed: W48 concept-level kill search of CL-W48-13: probe verdict killed. step 0 census run on all 25 RoboWorld reports and on Real2SimLab's deliverable conventions: zero sub-steps state an implicit diffusion-type field equation with a convex energy (threshold three); the welding instance is explicit in time and closed-form-verified; the cloth instance is engine code (laundry) or a non-convex contact pot…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-13`, version 3)
- probe `C-W48-15`: `data/candidates/2026-W48.jsonl`
