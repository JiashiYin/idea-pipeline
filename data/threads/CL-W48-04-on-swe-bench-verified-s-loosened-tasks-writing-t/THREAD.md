# On SWE-bench Verified's loosened tasks, writing the pinned choice into the issue recovers under half of the credit that loosening the test grants, so most of that credit is not a specification gap an issue edit can close.

`CL-W48-04` · lane **L1** · status **open** · rank 9 · position both · refreshed 2026-11-29

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** On SWE-bench Verified's loosened tasks, writing the pinned choice into the issue recovers under half of the credit that loosening the test grants, so most of that credit is not a specification gap an issue edit can close.
- **Current belief (the field's):** 2611.31839 (card, full text) sec. 7.2: 'These gains are an upper bound on the credit overspecified tests withhold, not corrected scores'; sec. 9 names the tighten arm as the first open item: 'adding the missing requirement to the specification instead of loosening the test, and measuring how much of the gap agents close when they are told what the tests expect'. Two maintainer teams recommend opposite conventions without a number: 2611.08417 App. A.3 (CL-W45-02 record), 'stating the grader's expectation tells the agent part of the solution, while relaxing the grader leaves the task as hard as its contributor intended' (predicts $\kappa > 1$); 2610.24206 Lessons (CL-W45-02 record), 'weakening a test to fit an instruction changes what the benchmark measures'. 2610.22760 measures the tighten arm on 68 Pro instances with 'one trajectory per instance' and no loosen arm.
- **If true:** Maintainers choosing between repair conventions learn that loosening grants credit a correct issue would not return (Scale AI's lesson with a magnitude, the card's upper bound cut in half); the flipped patches become the set to strengthen tests against (SWE-ABS's direction on the same archive); repairs of instruction-test mismatches carry both arms with $\kappa$.
- **If false:** If $\kappa \ge 0.8$ for both models: the two conventions are interchangeable on this defect class within replicate noise, the Terminal-Bench team's spoiler reading is refuted in magnitude, the flips are validated as patches an informed agent produces, and CL-W45-02's residue ('two repairs lift different agents') loses its mechanism on Verified — the tighten-arm magnitude sec. 9 names exists either way.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: card sec. 9 (the tighten arm named as the first open item), sec. 8 ('A flip is not a proof.'; 'nothing stops it from being looser than the specification warrants'); 2611.08417 App. A.3 and 2610.24206 Lessons recommending opposite conventions; 2610.22760's own limitation ('one trajectory per instance'). Who pays: the maintainers of SWE-bench, SWE-Bench Pro and Terminal-Bench, who choose a convention on every repair; audit tools that propose repairs (ABA 2605.26079, card neighbour); labs whose launch tables cite a repaired version.
- **Impact ceiling:** **floor**: A per-task table of $\Delta^L_t$, $\Delta^T_t$ and $\sigma_t$ for two models on 93 Verified tasks with a replicate floor, cited by the card's v2 and by the next repair release. Requires steps 0 to 2. Judgment 0.5.; **middle**: One maintainer team adopts 'report $\kappa$ per repaired task' or chooses its convention by it; the loosened Verified board is re-read with the tighten arm beside it. Requires $\kappa$ well away from 1 and a maintainer. Judgment 0.25.; **ceiling**: Repairs of instruction-test mismatches carry both arms as a standard (the loosened suite and the tightened issue, with $\kappa$), and the convention fight between the Terminal-Bench and Scale AI teams is settled by a number on each benchmark. Requires replication on Pro once a loosen arm is executed there. Judgment 0.1.
- **Relevance:** HAL route (Narayanan): direct, benchmark validity with a recipe consequence for maintainers. Narasimhan route: indirect. Industry: the labs' repaired-version citations. Jacob's edge: the lift identity and the two-direction check are napkin-checkable; the run itself is agent plumbing; GPU numerics zero.
- **Kill probe:** Steps 0 to 2: about $1.5 to 2k plus about 130 GPU-h (judgment from the repo's prior costings), 12 days; dead if $\kappa$'s interval lies above 0.5 for both models; dead at step 0 below 60 writable tightening sentences; dead at step 1 if arm O does not reproduce the archived entry.
- **Density and ownership:** Not searched this session. From the card and the CL-W45-02 kill record: the two-convention comparison on matched arms with a replicate floor is the record's named residue ('What no one has done — matched arms of two conventions on the same tasks with a replicate floor and a band sign'), placed by that record on SWE-Bench Pro (Pro Verified versus Pro V2) where no loosen arm has been executed; the card's release moves the executed loosen arm to Verified. 2610.22760 occupies the tighten arm's model dependence without a loosen arm or replicates; 2607.07593 occupies instruction mutations with the task fixed; 2603.00520 and 2604.01518 occupy the test-strengthening direction on the same patch archive; 2611.08417 and 2610.24206 occupy the conventions as recommendations. Nobody in those records runs both repairs on the same tasks. Owners: the card's authors (hold the caches and the findings), Sc…
- **Why now:** Released loosened suites with per-submission outcomes on 93 Verified tasks (2026-11-24); the tighten arm is now a priced forward run against a fixed counterpart instead of a design.
- **Register, and what it is not:** Measurement with a recipe consequence (which repair, and what the loosened credit means). It is not a judgment of which convention is right, not a new auditor, and not a re-run of the card's judge on Pro.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (93 released suites; 1,331 of 2,186 flips; 29% forced control; 2610.22760's 68 instances at one trajectory each). Conditioning set: task, scaffold and model fixed; each trial one draw at the shipped temperature; the loosened suite and $\delta_t$ fixed objects; $\kappa$ a property of the (model, scaffold) pair on these tasks. Flag: $\delta_t$ is hand-written from the judges' findings and the test diff, never from the reference fix, with the step-0 drop rule written; the cost line is a judgment extrapolated from the repo's prior costings (CL-W44-02, CL-W45… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass with a flag: about 130 GPU-h and $1.5-2k, at the one-GPU-week edge; the step-1 pilot (120 trajectories) is the gate that keeps it under; kill written; both outcomes informative (a magnitude the two maintainer teams argue without). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A pressure (two maintainer teams' opposite conventions, quoted; the card's named open item). Surprise three ways: expected — $\kappa$ in 0.3-0.6 with $\sigma_t < 0$ on more than half of tasks (judgment 0.5); field assumes — the loosened credit is withheld credit (card) or tightening spoils (2611.08417); belief-changing — $\kappa \ge 0.8$ (interchangeable, 0.3) or $\kappa < 0.3$ (the judge named the wrong detail, 0.2). Flag for the kill search: a result at $\kappa < 0.5$ must be shown to be news and not 'instruction edits help less than test edits', the sentence 2610.22760 is read for fi… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community: benchmark maintainers choosing a repair convention (SWE-bench, Pro, Terminal-Bench), repair-proposing audit tools (ABA 2605.26079), labs citing repaired versions. Proper-shaped. |
| G4 | mechanism and consequence | Mechanism: loosening accepts every patch that satisfies the remaining tests, including patches wrong where the relaxation removed the check; tightening returns only the credit an agent can act on from a stated choice; the gap between them is the share of loosened credit that is not a specification gap. Consequences per outcome written above. |
| G5 | durability; lab-adjacent | Flag: one board, one release, two models; the shape (both arms with $\kappa$ on every repair) is what survives, the number does not. |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words (specification repair, instruction refinement, hint, spoiler, specification level, relaxed tests, narrow tests, instruction-test mismatch, repair convention, blind re-implementation). Occupants: 2610.22760 (tighten arm's model dependence, no loosen arm, one trajectory), 2607.07593 (instruction mutations with tests fixed), 2603.00520 and 2604.01518 (test strengthening), 2611.08417 and 2610.24206 (conventions as recommendations). Owners: the card's authors (caches and findings), Scale AI (V2 logs), the Terminal-Bench team. Why now: the released… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-08 | The other repair, priced: tightening the issue against the released loosened tests on the same 93 Verified tasks, with… | Steps 0 to 2: about $1.5 to 2k plus about 130 GPU-h (judgment from the repo's prior costings), 12 days; dead if $\kappa$'s interval lies above 0.5 for both models; dead at step 0 below 60 writable tightening sentences; dead at step 1 if ar… | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W48-08** (Sunday run), or run `/kill C-W48-08` in a session.
2. If it survives: `/redteam C-W48-08`, then the probe as pre-registered — Steps 0 to 2: about $1.5 to 2k plus about 130 GPU-h (judgment from the repo's prior costings), 12 days; dead if $\kappa$'s interval lies above 0.5 for both models; dead at step 0 below 60 writable tightening sentences; dead at step 1 if arm O does not reproduce the archived entry.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:

## Log

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): the tighten arm priced against card 2611.31839's released loosen arm on the same tasks with a replicate floor; concept-level kill search scheduled this run
- 2026-11-29 — claim open: W48 run: concept-level kill search owed (the week's budget of 12 went to the ten higher-ranked new claims and two owed thoughts); re-ranked below every kill-searched claim per checklist 2026-11-15 until it runs; no probe is designed before it (rule 17)
- 2026-11-29 — claim open: W48 re-rank after the kill searches: rank 19 -> 9 (open claims only; the four W48 claims owing their kill search sit below every kill-searched claim, checklist 2026-11-15)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-04`, version 3)
- probe `C-W48-08`: `data/candidates/2026-W48.jsonl`
