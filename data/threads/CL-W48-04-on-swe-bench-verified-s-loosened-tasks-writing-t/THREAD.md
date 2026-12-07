# On SWE-bench Verified's loosened tasks, writing the pinned choice into the issue recovers under half of the credit that loosening the test grants, so most of that credit is not a specification gap an issue edit can close.

`CL-W48-04` · lane **L1** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: 2B (with 4 and 6). Next action: see First steps.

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
| C-W48-08 | The other repair, priced: tightening the issue against the released loosened tests on the same 93 Verified tasks, with… | Steps 0 to 2: about $1.5 to 2k plus about 130 GPU-h (judgment from the repo's prior costings), 12 days; dead if $\kappa$'s interval lies above 0.5 for both models; dead at step 0 below 60 writable tightening sentences; dead at step 1 if ar… | killed | killed ([record](../../../data/reports/2026-W49-kill-CL-W48-04.md)) |

## Kill search

### Concept level (CL-W48-04) — killed (2026-12-06)
The expected result (kappa in 0.3-0.6; most loosened credit not a specification gap) is priced by the card's own forced control (29% pooled, 8% outside five near-threshold tasks, read by the card as patches that 'miss a related case that the removed requirement covers'), which caps the gap share of the loosened credit at 0.60-0.89, multiplied by the recovery rates in print (2610.30635: runs reproduce 45% of hard hidden names untold; Ambig-SWE: 'up to 74%' recovered when told); 2610.22760 states of exactly this arm that 'Higher solve rates alone cannot distinguish between resolving guesswork and supplying spoilers', so neither the if_true nor the if_false consequence follows from kappa; the design is the named next step of two author teams holding both arms (card sec. 9; 2610.30635: 153 addenda released, 'whose effect we have not yet measured with new agent runs') and IBM ships the pipel…
Full record: [`data/reports/2026-W49-kill-CL-W48-04.md`](../../../data/reports/2026-W49-kill-CL-W48-04.md).
**Occupied by:** none for the exact two-arm ratio; 2610.22760 (tighten arm vs empty, three models, released pipeline) and 2610.30635 (both arms designed, addenda released, unmeasured) occupy the design; the seed's sec. 9 names it
**Why not done before:** the owners have it and the field has priced the answer: the card holds arm O caches for 30 submissions and names 'the other repair' first; 2610.30635 released 153 addenda 'not yet measured with new agent runs'; IBM ran the tighten arm vs empty at one trajectory ('Budget constraints') and released swe-hints; the recovery band is three published numbers multiplied
Closest neighbors (one-sentence trick; one-line difference):
- `2610.22760` Between Spoilers and Guesswork: Avoiding Over-Specification in Coding Benchmarks — Separate which identifiers a hint discloses from how much it says about each, run three models through mini-SWE-agent on five benchmarks at each level, and read resolve rate beside a disclosure judge. *Difference:* The tighten arm executed against an empty baseline (Declaration lifts Pro resolve 10.3->29.4, 2.9->14.7, 55.9->73.5), one trajectory per instance, no loosen arm, Pro not Verified; its sentence 'Higher solve rates alone cannot distinguish between resolving gue…
- `2610.30635` What the Specification Did Not Say: Specification-Oracle Gaps in Test-Graded Coding-Agent… — Statically classify every name, path and literal a scored test depends on, re-score 35 published runs with the affected tests waived against a matched-removal null, and release addenda stating what the tests need. *Difference:* Both arms designed on SWE-Milestone: loosen arm executed on published runs, tighten arm released (153 addenda) and 'not yet measured with new agent runs'; bounds the told-arm's recoverable share (runs reproduce 45% of hard dependencies untold).
- `2611.31839` Spec-Test Coverage Gap (the seed) — Two judges flag tests that pin unstated choices; a relaxer loosens them; 2,186 archived failed patches are regraded. *Difference:* The loosen arm on Verified, released; the tighten arm named as the first future-work item; the forced control (29%; 8% outside five tasks) and 'miss a related case that the removed requirement covers' are the claim's expected mechanism and band in the seed's…
- `2502.13069 / 2603.26233` Ambig-SWE; Ask or Assume? — Remove information from Verified issues, then measure how much an agent recovers by asking and being answered. *Difference:* The clarification community's recovery rate for supplied missing information ('up to 74%'; 'closing the performance gap with ... fully specified instructions'); removed information, not pinned tests; no loosen arm.
- `2607.07882` TrajSpec: Bug Report Specification Refinement with Trajectory Guidance — Run an agent once, mine its trajectory for repository evidence, rewrite the bug report, run again with tests fixed. *Difference:* A machine-tightened issue with tests fixed on SWE-Bench Lite (Pass@1 41.00->59.67, 54.67->64.33); no loosen arm, no pinned-choice population.
*Search degraded:* s2 skipped; conference exports not built; one arXiv 429 on Q8 recovered after 20 s; WebFetch refused the Ganhotra blog on provenance (fetched by curl); task-supplied id defect (2610.30635 named as the card; the card is 2611.31839)

### C-W48-08 — killed (2026-12-06)
Killed with the claim: its kill line sits inside the ceiling the card's own control arithmetic allows (0.6-0.9) and its expected band is three published numbers multiplied; kappa does not identify the specification gap (2610.22760); the run is the owners' named v2 step.
Full record: [`data/reports/2026-W49-kill-CL-W48-04.md`](../../../data/reports/2026-W49-kill-CL-W48-04.md).
Per position — **solo**: not yet kill-searched; **lab**: not yet kill-searched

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): the tighten arm priced against card 2611.31839's released loosen arm on the same tasks with a replicate floor; concept-level kill search scheduled this run
- 2026-11-29 — claim open: W48 run: concept-level kill search owed (the week's budget of 12 went to the ten higher-ranked new claims and two owed thoughts); re-ranked below every kill-searched claim per checklist 2026-11-15 until it runs; no probe is designed before it (rule 17)
- 2026-11-29 — claim open: W48 re-rank after the kill searches: rank 19 -> 9 (open claims only; the four W48 claims owing their kill search sit below every kill-searched claim, checklist 2026-11-15)
- 2026-12-06 — claim killed: concept-level kill search (data/reports/2026-W49-kill-CL-W48-04.md): killed — 2026-12-06 W49 concept-level kill search: killed both positions — Gate 2B (expected kappa band is the card's forced-control arithmetic times the published recovery rates: 2610.30635's 45% untold reproduction, Ambig-SWE's 74%), Gate 4 (2610.22760: 'cannot distinguish between resolving guesswork and supplying spoilers'),…
- 2026-12-06 — C-W48-08 killed: W49 concept-level kill search of CL-W48-04: probe verdict killed. Killed with the claim: its kill line sits inside the ceiling the card's own control arithmetic allows (0.6-0.9) and its expected band is three published numbers multiplied; kappa does not identify the specification gap (2610.22760); the run is the owners' named v2 step.

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-04`, version 4)
- probe `C-W48-08`: `data/candidates/2026-W48.jsonl`; kill record `data/reports/2026-W49-kill-CL-W48-04.md`
