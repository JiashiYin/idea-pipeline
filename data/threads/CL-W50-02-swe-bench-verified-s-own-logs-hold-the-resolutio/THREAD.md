# SWE-bench Verified's own logs hold the resolution its leaderboard lacks: the share of required tests a failing patch passes, recorded in every submission's released report.json and discarded by the verdict, orders adjacent top-ten entries the pass/fail verdict ties, so the board's tie is a scoring-rule artefact on fixed-test tasks and not only on threshold tasks.

`CL-W50-02` · lane **L1** · status **open** · rank — · position both · refreshed 2026-12-13

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none recorded. Next action: see First steps.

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
| C-W50-06 | The board's logs hold the resolution the board lacks: the share of required tests a failing SWE-bench patch passes, rea… | $0, 0 GPU-h, 2 days; dead if $\pi < 0.10$ (step 0) or $k_{\mathrm{sep}} \le 1$ of 9 (step 1); the direction-two clause ($k_{\mathrm{rev}} \ge 3$) kills the headline's consequence, not the measurement. | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W50-06** (Sunday run), or run `/kill C-W50-06` in a session.
2. If it survives: `/redteam C-W50-06`, then the probe as pre-registered — $0, 0 GPU-h, 2 days; dead if $\pi < 0.10$ (step 0) or $k_{\mathrm{sep}} \le 1$ of 9 (step 1); the direction-two clause ($k_{\mathrm{rev}} \ge 3$) kills the headline's consequence, not the measurement.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-13 — claim open: W50 claims stage: born bottom-up from C-W50-06; $0 step 0 on the SWE-bench experiments repository's logs/<instance_id>/report.json; concept-level kill search queued

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-02`, version 1)
- probe `C-W50-06`: `data/candidates/2026-W50.jsonl`
