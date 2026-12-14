# On agent benchmarks' threshold tasks the quantity above the pass bar is set by the agent's stopping rule, which the instruction's stated bar controls, so a graded objective scored above the bar ranks how the instruction was written and how far past it a model keeps working, not the ability the bar was written to test.

`CL-W50-07` · lane **L1** · status **thought** · rank — · position both · refreshed 2026-12-13

## Status

A thought from `/capture`: not yet graded against the gates; its kill search has not run. Failing gate: none recorded. Next action: see First steps.

## The claim

- **Headline:** On agent benchmarks' threshold tasks the quantity above the pass bar is set by the agent's stopping rule, which the instruction's stated bar controls, so a graded objective scored above the bar ranks how the instruction was written and how far past it a model keeps working, not the ability the bar was written to test.
- **Current belief (the field's):** Two sides, both in print. The card: the quantity above the reference 'tracks what the task's author wanted' (load-bearing assumption; sec. 5 reads the tenfold as the models differing 'about tenfold per task'); its re-run instructions were the shipped ones and were not varied. The optimization-agent community: PerfAgent 2607.19653 (abstract, fetched 2026-12-13), agents 'stop after shallow speedups' and the remedy is a loop that improves 'beyond the first passing patch'; PERFOPT-Bench 2607.07744 (abstract, fetched 2026-12-13), 'changing the agent framework can materially change the same LLM's per-task speedup profile' and 'raw speedup is unsafe as a benchmark score'. Neither side has the instruction's bar as the lever or the ratio of its effect to the between-model spread.
- **If true:** If the bar moves level and order: the card's objective on T tasks is a score of the stopping rule, benchmark authors must state (or hide) the bar as a protocol choice that the board reports, and a graded speedup reward in RL recipes is a reward for overshooting a stated target; the Hub's recoverable quantity (stored artifacts regraded with a print line) is usable only within one instruction convention. If the bar is inert: the card's reading stands, the tenfold is the models', and the recipe consequence is the card's own (print $J$, score it); the footnote is the timing floor against the three-trial spread.
- **If false:** If the probe comes out the field's way: Judgment 0.5 that the bar moves the level on most tasks ($\Delta_{\mathrm{arm}} \ge 0.25\,\Delta_{\mathrm{model}}$ on $\ge 7$ of 13) with $B > 0.10$ in the stated arm, and 0.3 that within that the order also changes ($\tau_{SH} < 0.8$): PerfAgent's 'stop after shallow speedups' predicts bunching when the bar is visible, and the card's one-arm spread (1.3x against 10.9x medians on one task) is the 

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's load-bearing sentence and its 'borderline (three trials)' aggregate; PerfAgent's 'stop after shallow speedups'; PERFOPT's 'raw speedup is unsafe as a benchmark score'. Who pays: authors of threshold tasks (Terminal-Bench's 18 T tasks, SWE-fficiency, AlgoTune, PERFOPT-Bench, SWE-Perf) deciding whether the instruction names the bar; the card's authors (their objective's validity on agent benchmarks); the Terminal-Bench owners (whether a recovered-quantity column is instruction-dependent); RL trainers using speedup as a dense reward.
- **Impact ceiling:** **floor**: A 13-task table: $\Delta_{\mathrm{arm}}$ against $\Delta_{\mathrm{model}}$, $B$, $\tau_{SH}$, $\sigma_{\mathrm{time}}$, for three models; cited by the card's v2 and by threshold-task authors. Requires steps 0–2. Judgment 0.6.; **middle**: Threshold-task benchmarks state the bar convention in their protocol and graded boards report it; the card's objective is restated as 'quality above a stated bar under a declared stopping convention'. Requires level and order to move on most tasks, reproduced on a second benchmark (SWE-fficiency-Lite or PERFOPT). Judgment 0.2.; **ceiling**: Above-bar quantities are dropped as an ability axis on agent benchmarks in favour of a budgeted-optimization protocol (fixed wall-clock, no bar, best-so-far reported), and the card's two failures are joined by a third: the objective is the instruction's. Requires the middle result and adoption by two boards. Judgment 0.05.
- **Relevance:** L1 (benchmark validity; attribution of outcome variance to who moved — here the task author's sentence against the model): direct. HAL / evaluators route: direct. L2: indirect (a speedup reward's validity as a dense signal; score 1). L3: zero (timing noise is measured, not studied). L4, L5: zero. Narasimhan route: zero. Jacob's edge: a two-arm design, a bunching estimator imported in two sentences, and a timing floor measured on one core; no training.
- **Kill probe:** \$175, 0 GPU-h, 6 days; dead if the bar is inert ($\Delta_{\mathrm{arm}} < 0.25\,\Delta_{\mathrm{model}}$ on $\ge 9$ of 13, $B \le 0.10$) or if the level moves and the order does not ($\tau_{SH} \ge 0.8$); dead at step 0 if fewer than 6 tasks admit a stateable bar.
- **Density and ownership:** arXiv API, the optimization-agent community's words (SWE-fficiency / AlgoTune / SWE-Perf / performance optimization / code optimization AND coding agents / LLM agents AND speedup / performance target / stop / satisfic*): 9 hits (2026-12-13), two on target, neither with the instruction's bar as a lever. The two closest and their own words: 2607.19653 PerfAgent (abstract), 'Current agents often miss bottlenecks ..., stop after shallow speedups, or insufficiently test the code patches', 'improve beyond the first passing patch' — mechanism as motivation, remedy a loop, no bar manipulation; 2607.07744 PERFOPT-Bench (abstract), 'optimization performance is workload-dependent rather than determined by model identity alone', 'changing the agent framework can materially change the same LLM's per-task speedup profile', 'raw speedup is unsafe as a benchmark score' — framework as lever, 7 tasks × 7…
- **Why now:** The card's T-task census and print-line protocol (2026-11-10) make the quantity recoverable for \$0.74 a run; PerfAgent (2026-07-22) and PERFOPT-Bench (2026-07-08) printed the stopping mechanism and the framework lever without the instruction's bar; the Terminal-Bench 4.1 regrade (2026-11-09) showed the Hub regrades stored artifacts, so a recovered-quantity column is one convention away from being shipped — before anyone has asked whose quantity it is.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W50-07 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W50-07 | Above the bar the score is the stopping rule's: telling the agent a threshold task's bar moves the quantity its test di… | \$175, 0 GPU-h, 6 days; dead if the bar is inert ($\Delta_{\mathrm{arm}} < 0.25\,\Delta_{\mathrm{model}}$ on $\ge 9$ of 13, $B \le 0.10$) or if the level moves and the order does not ($\tau_{SH} \ge 0.8$); dead at step 0 if fewer than 6 ta… | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W50-07** (Sunday run), or run `/kill C-W50-07` in a session.
2. If it survives: `/redteam C-W50-07`, then the probe as pre-registered — \$175, 0 GPU-h, 6 days; dead if the bar is inert ($\Delta_{\mathrm{arm}} < 0.25\,\Delta_{\mathrm{model}}$ on $\ge 9$ of 13, $B \le 0.10$) or if the level moves and the order does not ($\tau_{SH} \ge 0.8$); dead at step 0 if fewer than 6 tasks admit a stateable bar.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- (none pending)

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-13 — claim thought: W50 claims stage: filed as a thought — third L1 claim this week (the stage's quota is two open claims per lane per week) and a probe of the card's load-bearing assumption rather than a fresh mechanism; its concept-level kill search runs this week within the kill budget; Jacob's `promote` opens it

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-07`, version 1)
- probe `C-W50-07`: `data/candidates/2026-W50.jsonl`
