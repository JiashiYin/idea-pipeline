# The reliability a leaderboard shows among its top models is a property of its selection rule, not of the benchmark: a cohort picked by its scores and graded on the same scores understates its own signal by about two squared standard errors of a model mean, so published frontier-saturation numbers (the 44% and the 14 zeros of 2612.12308) are biased toward saturation.

`CL-W50-01` · lane **L1** · status **killed** · rank — · position solo · refreshed 2026-12-14

## Status

Killed — see the kill section. Failing gate: Gate 1 (the headline's own pre-registered strong-branch kill fired at $0 on the released data: 0 of the 3 boundary-zero benchmarks in hand reach G_S >= 0.8 under screening, and the G >= 0.9 share moves 0 of 18), then Gate 2B (sign, mechanism, split design and recipe in print: 2611.22227 with 200 half-splits on 14 leaderboards and a shipped library; the card's Table 2 / E.2 / E.5), Gate 4 (consequence = the card's 'independent screening is preferable'), Gate 6 (two incumbents: the card's authors with the matrices and the prescription; llm-wc with a monthly tracker); Gate 0 defect on the strong branch (impossible under the claim's own identity). Next action: see First steps.

## The claim

- **Headline:** The reliability a leaderboard shows among its top models is a property of its selection rule, not of the benchmark: a cohort picked by its scores and graded on the same scores understates its own signal by about two squared standard errors of a model mean, so published frontier-saturation numbers (the 44% and the 14 zeros of 2612.12308) are biased toward saturation.
- **Current belief (the field's):** That the top-ten numbers are benchmark properties, hedged as noisy: the card, sec. 4.1: 'Across the 108 benchmarks with at least 20 models, only 44% achieve $G \ge 0.9$ when comparing the top ten models' and 'On 14 benchmarks, estimated between-model variance among the top ten is zero'; Table 2: 'Selecting the cohort using the same noisy scores introduces selection uncertainty; independent screening is preferable.' (uncertainty, no sign, no size); App. E.5: 'small frontier cohorts provide limited information about between-model variance.'; App. E.2: 'Such estimates should be reported as boundary estimates, not interpreted as evidence that a source of variation is absent.' Agent side: 2610.00651 (abstract, fetched 2026-12-13) reports whole-board reliabilities ('Fixed model-scaffold systems are ranked reliably (0.935-0.994), while underlying-model reliability is substantially lower (0.148-0.841)') with no frontier cohort; 2608.11323 (abstract, fetched 2026-12-13) stratifies by task difficulty ('aggregate reliability collapses on the hardest task quartile: $E\rho^2$ on $\tau^2$ action_checks falls from 0.752 to 0.000') and by cell ('training-cell reliability negatively correlates with held-out reliability ($r = -0.90$)') and never screens a model cohort independently; 2611.39374 (abstract, fetched 2026-12-13) reports a top-five cohort at '96% to 98% pass@1' with gaps and no reliability. No fetched text states the sign or the size of the cohort-selection bias.
- **If true:** If the band holds: every frontier-reliability number (the card's 44%, its 14 zeros, any 'benchmark X cannot separate the top models' sentence) is read as biased toward saturation by about two $\epsilon$ and is reported under independent screening or with the closed-form correction; benchrel adds the screened fit; the zeros are retracted as zeros. If the strong branch holds: the saturation narrative for the top of leaderboards is partly the estimator's, and boards with few tasks (Terminal-Bench's 66) cannot report frontier reliability from their own ranking scores at all. If dead at the low end: the card's headline stands with an interval, and the footnote is the interval it owed plus the pool-size curve.
- **If false:** If the probe comes out the field's way: Judgment 0.55 that the median $\Delta\operatorname{SNR}$ over the 18 matrices lies in 1.2 to 2.0 (the normal-tail band: $(1 + r)(1 - V_{10}/V_{\mathrm{all}})$ at $r$ 0.95-0.99 and $V_{10}/V_{\mathrm{all}}$ 0.12-0.24; the simulation gave 1.4-1.7 at $n/2$), that the card's top-ten median SNR 5.7 ($G$ 0.85) reads about 7.4 ($G$ 0.88) screened, that the 14 zeros become SNR 0-1.8 ($G$ 0-0.64) and that 

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's headline on score-selected cohorts with its own prescriptions unrun (sec. 4.1; Table 2; App. E.5); 2610.00651's model-level reliability 0.148-0.841 on 22 agent boards; Terminal-Bench 4.0's board with a per-row trial-only interval (accuracy_ci95_half_width 2, CL-W48-01 record) and no frontier reliability at all. Who pays: benchmark owners who say 'separates the frontier' or 'saturated' (Terminal-Bench, HAL, Epoch's hub, Artificial Analysis, the Open LLM Leaderboard's successors), the card's authors (whose instrument this corrects at $0 with their own data), and every reader of a 'top-k' reliability number.
- **Impact ceiling:** **floor**: A per-benchmark bias and interval table for the card's 18 matrices and Terminal-Bench 4.0, with the identity, cited by the card's next version and the benchmark-statistics line. Requires steps 0-2. Judgment 0.6.; **middle**: Frontier reliability is reported under independent screening or with the closed-form correction as the default (benchrel, HAL, Terminal-Bench); the 14 zeros retracted; boards with fewer than about 100 tasks stop reporting frontier separability from their ranking scores. Requires median $\Delta\operatorname{SNR} \ge 1$ and a visible shift on the agent board. Judgment 0.25.; **ceiling**: 'Benchmark saturation at the frontier' claims across the evaluation-statistics community require a screened or corrected estimate, and the pool-size law ($G_S$ falls with board size by truncation) enters the methodology notes of Epoch and Artificial Analysis. Requires the strong branch reproduced by a second group. Judgment 0.07.
- **Relevance:** L1 (reliability, benchmark validity and saturation, psychometric): direct, the lane sentence's words. HAL route (Narayanan): direct, a column their board lacks and their own data supports. Evaluators and benchmark owners: direct. Industry: model-selection teams reading 'cannot separate the frontier'. Jacob's edge: a conditional-variance identity on a napkin, zero GPU, a simulation already run; no background beyond conditional expectation. Zero for L2, L3, L4. L5: the same bias applies to policy cohorts selected by return and graded on the same rollouts; not pursued here.
- **Kill probe:** $0 and 0 GPU-h, CPU only, 4 days; dead if the median $\Delta\operatorname{SNR}$ over the 18 matrices is below 0.5 or negative; the agent clause dead if Terminal-Bench's screened and naive top-ten $G$ are within 0.05.
- **Density and ownership:** arXiv API 2026-12-13: Q1 (range restriction / top models / frontier models AND reliability / variance components / SNR / separability AND benchmark / leaderboard AND LLM) 229 hits, a query defect (generic tokens; the 80 newest titles are benchmarks, none on cohort reliability); Q3 (range restriction / restricted range / regression to the mean / winner's curse / selection bias / post-selection AND leaderboard / top models / frontier models / best models AND reliability / confidence interval / error bars / variance / noise AND LLM / benchmark) 3 hits, 0 on target. Nearest occupants by id_list: the card (prescribes both fixes, runs neither); 2610.00651 (same first author; whole-board Bayesian decomposition, no cohort cut); 2608.11323 (difficulty-quartile and in-sample-versus-held-out collapses on three agent benchmarks; no cohort screen); 2512.21326 (all-pairs noise split, no selection); 2…
- **Why now:** The card's v2 (2026-12-10) with aggdf.csv released and the two prescriptions unrun; Terminal-Bench 4.0 per-trial records readable through the Harbor Hub API since the W49 census (2026-12-06).
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W50-01 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W50-01 | A leaderboard cannot grade its own frontier: the top-ten reliability fit on a score-selected cohort understates the coh… | $0 and 0 GPU-h, CPU only, 4 days; dead if the median $\Delta\operatorname{SNR}$ over the 18 matrices is below 0.5 or negative; the agent clause dead if Terminal-Bench's screened and naive top-ten $G$ are within 0.05. | killed | killed |

## Kill search

### Concept level (CL-W50-01) — killed (2026-12-13)
The $0 census ran the probe's steps (i)-(v) on all 18 released aggdf.csv matrices (MD5 verified) and the agent clause on Terminal-Bench 4.0's 72 x 66 x 5 trials, and the expected column came out as written: median dSNR 1.23 over the 18 (0 negative, 2 below 0.5), the card's top-ten median SNR 5.47 naive and 7.43 screened ('5.7 reads about 7.4'), Terminal-Bench top-ten G 0.27 naive and 0.43 screened ('naive < 0.3, screened 0.4-0.6'). The identity is right (simulation to +/-0.001) and the sign holds on every matrix, but the headline died by its own pre-registration: 0 of 3 zeros reach G 0.8 under screening (they read 0.21-0.33) and the share with G >= 0.9 moved 0 of 18; both were decidable from the identity (a naive zero bounds true SNR below 2). The remaining correction (about one SNR unit, not two: the normal-tail closed form over-predicts by a median factor 0.63 on 0/1 matrices because…
**Occupied by:** ['2611.22227', '2612.12308']
**Why not done before:** The owners have the pieces and the answer is immaterial at their threshold: 2611.22227 ran the 200-split design on 14 leaderboards and shipped the correction with a monthly tracker; the card prescribed screening and the selection-repeating bootstrap and read its zeros as boundary estimates; on the released data the cohort-variance bias is about one SNR unit and moves 0 of 18 benchmarks at G >= 0.9.
Closest neighbors (one-sentence trick; one-line difference):
- `2611.22227` SOTA or Luck? The Winner's Curse in LLM Leaderboards — Resample m < N tasks from the task x model matrix, re-rank inside each resample, read off how much sorting inflates the score at every leaderboard position, subtract it, and report rank intervals and tiers; validated by 200 task half-splits on 14 leaderboards. *Difference:* none for the mechanism, sign, split design and recipe (Gate 2B occupant); it corrects the score at a position, not the variance component of the selected cohort, and never names range restriction
- `2612.12308` Benchmarks as Measurement Instruments (the card) — Two-way random-effects split of 127 score matrices, re-fit on the top ten; 44% reach G >= 0.9; 14 boundary zeros. *Difference:* none for the recipe and the reading of zeros (Table 2 'independent screening is preferable'; E.2 'boundary estimates'; E.5 'rule must be repeated within each replicate'); prints no sign, size or interval — supplied by the census
- `2607.18545` Flexible Inference for Winners with Conditional Validity — Condition on the top-k selection event with adaptive exponential randomisation and give valid, shorter intervals for selected winners' effects. *Difference:* post-selection inference for winners' point estimates, naming 'the abilities of top-ranked models on leaderboards'; not a cohort's variance
- `2608.11323` Deployment Decision Reliability: A G-Theory Framework for Sizing Long-Horizon Agent Evalu… — Four-facet G-theory on three agent benchmarks; in-sample reliability anti-correlates with held-out (r = -0.90). *Difference:* selection on reliability, not on scores; no cohort screen
- `2610.00651` Agent Evaluation Reliability: More Tasks Won't (Always) Fix An Agent Leaderboard — Bayesian variance decomposition on 22 HAL and Harbor boards with scaffold as a facet. *Difference:* whole-board reliabilities, no cohort; same first author as the card
*Search degraded:* s2

### C-W50-01 — killed (2026-12-13)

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

- 2026-12-13 — claim open: W50 claims stage: born bottom-up from C-W50-01; $0 probe on the card's released aggdf.csv (18 complete matrices) and Terminal-Bench 4.0's per-trial records; concept-level kill search queued (rule 17)
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-01.md): killed; gate: Gate 1 (the headline's own pre-registered strong-branch kill fired at $0 on the released data: 0 of the 3 boundary-zero benchmarks in hand reach G_S >= 0.8 under screening, and the G >= 0.9 share move; The $0 census ran the probe's steps (i)-(v) on all 18 released aggdf.csv matrices (MD5 verified) and the agent…
- 2026-12-13 — C-W50-01 killed: W50 kill search of CL-W50-01 (data/reports/2026-W50-kill-CL-W50-01.md): step 0 run at $0 inside the search on all 18 matrices and Terminal-Bench 4.0; the expected column observed (median dSNR 1.23; 5.47 -> 7.43; TB 0.27 -> 0.43); the headline's strong-branch kill fired (0 of 3 zeros >= 0.8; share moved 0 of 18); sign, split design and recipe in print (2611.22227; card Table 2 / E.5); the residue…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-01`, version 2)
- probe `C-W50-01`: `data/candidates/2026-W50.jsonl`
