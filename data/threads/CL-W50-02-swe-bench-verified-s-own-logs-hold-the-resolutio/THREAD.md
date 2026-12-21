# SWE-bench Verified's own logs hold the resolution its leaderboard lacks: the share of required tests a failing patch passes, recorded in every submission's released report.json and discarded by the verdict, orders adjacent top-ten entries the pass/fail verdict ties, so the board's tie is a scoring-rule artefact on fixed-test tasks and not only on threshold tasks.

`CL-W50-02` · lane **L1** · status **killed** · rank — · position both · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 1 (pre-registered step-1 kill fired at $0 on the released data: k_sep = 0 of 9 adjacent top-ten pairs); also Gate 2B (the category and its census are in SWE-bench's own Table 22-23 and in the harness's ResolvedStatus.PARTIAL; the mechanism is CodeLift's multiplicity imbalance; the if-true reward is shipped in 2610.00890 and judged in 2605.02944) and Gate 0 (the 0.80-vs-0.20 pilot premise is guard-test mass with F2P 0/1, 0/2, 0/4, 0/1; the 0.5-point standard-error premise is 1.1-1.6 measured). Next action: see First steps.

## The claim

- **Headline:** SWE-bench Verified's own logs hold the resolution its leaderboard lacks: the share of required tests a failing patch passes, recorded in every submission's released report.json and discarded by the verdict, orders adjacent top-ten entries the pass/fail verdict ties, so the board's tie is a scoring-rule artefact on fixed-test tasks and not only on threshold tasks.
- **Current belief (the field's):** The card, sec. 5: SWE-bench Verified's sampled tests are type F 'with no quantity at all'; sec. 4 on ALE-Bench: 'the capped score still gives one tier' (partial credit below the reference does not help), against its own SWE-fficiency row where 'partial credit below the reference helps most'. 2609.17394 (abstract, fetched 2026-12-13): the remedy for the tie is 'reporting comparison-set-specific resolution and model-scaffold provenance', not a finer score. 2608.14711 (abstract, fetched 2026-12-13): a test-level pass rate is a misapplied pass@k that 'inflates reported scores'. The board's rule (the harness's `resolved` bit: every required and guard test passes; not quoted from the main README this session) treats a partial fix as no fix.
- **If true:** If it orders: SWE-bench's maintainers add a $0 column from files they already hold, 2609.17394's 'converged' reading becomes a scoring-rule artefact on fixed-test tasks (the card's two failures extend to type F), and dense required-test rewards in SWE RL recipes are shown to track the ability the board ranks. If it does not: the card's F-type census gains its number ($\pi$, $k_{\mathrm{sep}}$), 'partial credit below the reference does not help' is confirmed on the board everyone reads, and a required-test share used as a dense reward is a reward for a coin.
- **If false:** If the probe comes out the field's way: Judgment 0.45 that $k_{\mathrm{sep}} \ge 2$ with $k_{\mathrm{rev}} \le 2$: each top-ten entry fails about 100 of 500 instances (the leaders resolve 396; 2609.17394), the 2608.14711 pilot puts the test-level pass rate far above the verdict (0.80 against 0.20 on five tasks, guard tests included), and a paired continuous score on 500 instances has a standard error near 0.5 points where the verdict's 

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's 'no quantity at all' for F tasks and its split evidence on partial credit below the reference (ALE: no help; SWE-fficiency: helps most); 2609.17394's 'none of the 29 adjacent Verified top-thirty pairs'; 2608.14711's 0.80-against-0.20 pilot. Who pays: SWE-bench's maintainers (a column from their own logs), evaluators and model cards that quote top-ten order (57 flagship cards over 2024–2026 cite benchmarks the card finds tied, card Fig. 1), and RL trainers whose dense reward is a required-test share (SWE-RL-type recipes; whether the share tracks the ability the board ranks is their reward's validity).
- **Impact ceiling:** **floor**: A table over the top thirty: $\pi$, $|F_i|$ census, $k_{\mathrm{sep}}$ and $k_{\mathrm{rev}}$ under $c$ beside $y$, split-half reliability of both; cited by the card's v2 and by 2609.17394's authors. Requires steps 0–1. Judgment 0.7.; **middle**: SWE-bench Verified's board (and Multilingual, same file layout) reports the graded share beside resolved; the tier count of the top ten changes from one to two or more. Requires $k_{\mathrm{sep}} \ge 2$ with the verdict's order kept, and the maintainers' adoption. Judgment 0.2.; **ceiling**: Fixed-test agent benchmarks (SWE-bench family, Terminal-Bench's S/F tasks with multi-assertion verifiers) report graded required-test credit as a standard column and the card's 'no objective unless the task is restated' is retired for F tasks. Requires the middle result reproduced on a second board. Judgment 0.05.
- **Relevance:** L1 (benchmark validity, saturation, resolution of a leaderboard): direct. HAL / evaluators route: direct (a column computable from released artifacts). Narasimhan route: indirect (the same share as a dense reward for SWE RL is a training question, L2 score 1). L3, L4, L5: zero. Industry: direct for any team reading top-ten order from SWE-bench. Jacob's edge: a paired permutation test and a split-half reliability on 15,000 cells; no model is run.
- **Kill probe:** $0, 0 GPU-h, 2 days; dead if $\pi < 0.10$ (step 0) or $k_{\mathrm{sep}} \le 1$ of 9 (step 1); the direction-two clause ($k_{\mathrm{rev}} \ge 3$) kills the headline's consequence, not the measurement.
- **Density and ownership:** Two arXiv API queries in the board's and the test community's words (abs:'SWE-bench' AND partial credit / test-level / fraction of tests / per-test / graded credit: 4 hits; abs:'SWE-bench' AND test pass rate / tests passed / Fix Rate / partial / FAIL_TO_PASS AND leaderboard / ranking / resolve rate / binary: 16 hits; 2026-12-13): none computes a required-test share on the live board's ranking. Closest two and their own words: 2608.14711 (abstract) 'a preliminary 5-task SWE-bench Verified pilot observes the same core concern ... macro-averaged hidden-test pass rate was 0.80 while strict task resolution was 0.20' — five tasks, read as inflation; 2610.13563 (abstract) 'leaving the runtime performance of different test-passing patches largely unexplored ... nearly reversed model rankings' — the quantity above the gate, 262 cases, four models. Also 2512.18470 SWE-EVO's 'Fix Rate, a metric ca…
- **Why now:** The card's F-type census (2026-11-10) and the experiments repository's required `report.json` per instance (README, fetched 2026-12-13) together make the share a download; 2608.14711's pilot (2026-08-11) says the share is far from the verdict and stops at five tasks.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W50-06 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W50-06 | The board's logs hold the resolution the board lacks: the share of required tests a failing SWE-bench patch passes, rea… | $0, 0 GPU-h, 2 days; dead if $\pi < 0.10$ (step 0) or $k_{\mathrm{sep}} \le 1$ of 9 (step 1); the direction-two clause ($k_{\mathrm{rev}} \ge 3$) kills the headline's consequence, not the measurement. | killed | killed |

## Kill search

### Concept level (CL-W50-02) — killed (2026-12-13)
The $0 census on 15,000 released report.json files of the SWE-bench Verified top thirty reproduces the board to one cell, finds the near-miss share above the step-0 line (pi = 201/1134 = 0.177 of the top ten's failing cells; 0.169 of the top thirty's), and then finds the graded credit orders nothing: 0 of 9 adjacent top-ten pairs separate under c (smallest uncorrected sign-flip p 0.28) as under the verdict (0.47), paired standard errors are 1.10-1.59 points under c against 1.22-1.63 under y, k_rev = 0, split-half reliability 0.50 vs 0.44 inside noise, tier count unchanged (2 and 2 under a leader step-down walk). The lift c - y is 1.83-2.56 points for every entry (top-thirty mean 2.21, SD 0.28) with 68.4% of its variance an instance main effect and 0.04% an agent main effect; 345 of 500 instances have one required test; the top ten's 229 partial cells sit on 54 instances and on 49 of the…
**Occupied by:** ['2310.06770', 'swebench/harness/grading.py (ResolvedStatus.PARTIAL, compute_fail_to_pass)', '2610.17224', '2609.17394', '2608.26218', '2610.00890', '2605.02944']
**Why not done before:** Done at the benchmark's birth by its authors (2310.06770 Tables 22-23, 'Partially Resolved', October 2023), who found the category small for the models of the time and built the board on FULL; named PARTIAL in the harness since the original metrics.py; measured as F2PF on Verified by 2608.26218; used as a reward by 2610.00890 and found miscalibrated by CodeLift (2610.17224) and 2605.02944. The share is larger on the frontier (17.7% of the top ten's failures) and still orders nothing because it is the same subset of tests for every entry (an instance property: 68.4% instance / 0.04% agent variance), which 2609.17394's nesting argument predicts. The record's why-now (the card's F-type census…
Closest neighbors (one-sentence trick; one-line difference):
- `2310.06770` SWE-bench: Can Language Models Resolve Real-World GitHub Issues? (App. Tables 22-23) — Cross the number of required tests passed (all/partial/none) with the number of guard tests passed into six outcomes and count each model's applied patches by outcome. *Difference:* none - the Gate 2B occupant: 'Partially Resolved' is 0 < f < 1 with p = 1, counted per model in 2023 (Claude 2: 15 of 1,078 applied); the board was built on the FULL cell by the authors who counted the others; it does not rank entries by the share
- `swebench/harness/grading.py` SWE-bench harness, get_resolution_status / compute_fail_to_pass (main, fetched 2026-12-13) — Compute the fail-to-pass fraction and the pass-to-pass fraction, map them to FULL / PARTIAL / NO, set resolved only on FULL, write tests_status beside it. *Difference:* none for 'computed and discarded' - the harness names the discarded cell PARTIAL; 30 repositories inherit it
- `2610.17224` CodeLift: Your Test Suite Is Secretly a Dense SWE Curriculum — Group tests that kill the same patches and patches that pass the same tests and weight test groups few patch groups pass, so a pass-rate reward stops counting multiplicity. *Difference:* none for the mechanism - 'different test cases may check the same functionality and fail together'; 'The raw PassRate collapses very fast'; RL on R2E-Gym, no board ranking
- `2609.17394` Coding Agents Have Converged: Why the SWE-bench Leaderboard Can No Longer Order Its Top E… — Audit 254 submissions' published verdicts; exact paired McNemar separates none of 29 adjacent Verified top-thirty pairs; tiers; an instance budget. *Difference:* the analytic reason the probe fails: 'the paired tests ... already discard degenerate instances, so separable pairs stay at zero'; 'What buys resolution is instances that break the nesting'; verdict only
- `2608.26218` Same Model, Different Harness: Different Coding-Agent Results — Compare two configurations of one harness on SWE-bench Verified and Pro, scoring each task by the fail-to-pass fraction (F2PF) beside complete solutions. *Difference:* none for the metric's existence on this board (F2PF 28% to 49% on 169 Verified tasks); not on the leaderboard's entries
*Search degraded:* ['s2', 'conference exports not built', 'repos/SWE-bench/experiments/contents 403 (session grant); served instead by raw.githubusercontent.com, gh api search/code and the public S3 bucket']

### C-W50-06 — killed (2026-12-13)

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

- 2026-12-13 — claim open: W50 claims stage: born bottom-up from C-W50-06; $0 step 0 on the SWE-bench experiments repository's logs/<instance_id>/report.json; concept-level kill search queued
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-02.md): killed; gate: Gate 1 (pre-registered step-1 kill fired at $0 on the released data: k_sep = 0 of 9 adjacent top-ten pairs); also Gate 2B (the category and its census are in SWE-bench's own Table 22-23 and in the har; The $0 census on 15,000 released report.json files of the SWE-bench Verified top thirty reproduces the board t…
- 2026-12-13 — C-W50-06 killed: W50 kill search of CL-W50-02 (data/reports/2026-W50-kill-CL-W50-02.md): Run at $0 inside the search: pi = 0.177 (alive at step 0); k_sep = 0 of 9 adjacent top-ten pairs at family-wise 5% (the pre-registered direction-one kill, k_sep <= 1, fired); k_rev = 0; the lift is a constant 1.8-2.6 points per entry with 0.04% of its variance between agents; the census numbers are the footnote (sec. 3 and 7…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-02`, version 2)
- probe `C-W50-06`: `data/candidates/2026-W50.jsonl`
