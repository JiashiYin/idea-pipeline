# On agent benchmarks' threshold tasks the quantity above the pass bar is set by the agent's stopping rule, which the instruction's stated bar controls, so a graded objective scored above the bar ranks how the instruction was written and how far past it a model keeps working, not the ability the bar was written to test.

`CL-W50-07` · lane **L1** · status **thought** · rank — · position both · refreshed 2026-12-20

## Status

A thought from `/capture`: not yet graded against the gates; its kill search has not run. Failing gate: none recorded. Next action: see First steps.

## The claim

- **Headline:** On agent benchmarks' threshold tasks the quantity above the pass bar is set by the agent's stopping rule, which the instruction's stated bar controls, so a graded objective scored above the bar ranks how the instruction was written and how far past it a model keeps working, not the ability the bar was written to test.
- **Current belief (the field's):** Two sides, both in print. The card: the quantity above the reference 'tracks what the task's author wanted' (load-bearing assumption; sec. 5 reads the tenfold as the models differing 'about tenfold per task'); its re-run instructions were the shipped ones and were not varied. The optimization-agent community: PerfAgent 2607.19653 (abstract, fetched 2026-12-13), agents 'stop after shallow speedups' and the remedy is a loop that improves 'beyond the first passing patch'; PERFOPT-Bench 2607.07744 (abstract, fetched 2026-12-13), 'changing the agent framework can materially change the same LLM's per-task speedup profile' and 'raw speedup is unsafe as a benchmark score'. Neither side has the instruction's bar as the lever or the ratio of its effect to the between-model spread.
- **If true:** If the bar moves level and order: the card's objective on T tasks is a score of the stopping rule, benchmark authors must state (or hide) the bar as a protocol choice that the board reports, and a graded speedup reward in RL recipes is a reward for overshooting a stated target; the Hub's recoverable quantity (stored artifacts regraded with a print line) is usable only within one instruction convention. If the bar is inert: the card's reading stands, the tenfold is the models', and the recipe consequence is the card's own (print $J$, score it); the footnote is the timing floor against the three-trial spread.
- **If false:** If the probe comes out the field's way: Judgment 0.5 that the bar moves the level on most tasks ($\Delta_{\mathrm{arm}} \ge 0.25\,\Delta_{\mathrm{model}}$ on $\ge 7$ of 13) with $B > 0.10$ in the stated arm, and 0.3 that within that the order also changes ($\tau_{SH} < 0.8$): PerfAgent's 'stop after shallow speedups' predicts bunching when the bar is visible, and the card's one-arm spread (1.3x against 10.9x medians on one task) is the 

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's load-bearing sentence and its 'borderline (three trials)' aggregate; PerfAgent's 'stop after shallow speedups'; PERFOPT's 'raw speedup is unsafe as a benchmark score'. Who pays: authors of threshold tasks (Terminal-Bench's 18 T tasks, SWE-fficiency, AlgoTune, PERFOPT-Bench, SWE-Perf) deciding whether the instruction names the bar; the card's authors (their objective's validity on agent benchmarks); the Terminal-Bench owners (whether a recovered-quantity column is instruction-dependent); RL trainers using speedup as a dense reward.
- **Impact ceiling:** **floor**: A nine-task table: variance shares (model / arm / arm x model), $p_A$, $p_I$, $\tau_{SH}$ against $\tau_{HH}$, $B$ on the open-ended strata, the between-session floor per speed task, the stopping-step readout per model; cited by the card's v2 and by threshold-task authors. Requires steps 0-2. Judgment 0.6.; **middle**: Threshold-task benchmarks state the bar convention in their protocol and graded boards report it; the card's objective is restated as 'quality above a stated bar under a declared stopping convention'. Requires level and order to move on most tasks, reproduced on a second benchmark (SWE-fficiency-Lite or PERFOPT). Judgment 0.2.; **ceiling**: Above-bar quantities are dropped as an ability axis on agent benchmarks in favour of a budgeted-optimization protocol (fixed wall-clock, no bar, best-so-far reported), and the card's two failures are joined by a third: the objective is the instruction's. Requires the middle result and adoption by two boards. Judgment 0.05.
- **Relevance:** L1 (benchmark validity; attribution of outcome variance to who moved — here the task author's sentence against the model): direct. HAL / evaluators route: direct. L2: indirect (a speedup reward's validity as a dense signal; score 1). L3: zero (timing noise is measured, not studied). L4, L5: zero. Narasimhan route: zero. Jacob's edge: a two-arm design, a bunching estimator imported in two sentences, and a timing floor measured on one core; no training.
- **Kill probe:** $260, 0 GPU-h, 8 days; dead if the arm is inert under the permutation null ($p_A \ge 0.10$, $p_I \ge 0.10$, arm share under a quarter of the model's) or if the shift is constant ($p_A < 0.05$, $p_I \ge 0.10$, $\tau_{SH}$ inside the test-retest band); parked if the placebo rewording carries half the effect; alive only on the interaction with the stopping-step readout agreeing.
- **Density and ownership:** arXiv API, the optimization-agent community's words (SWE-fficiency / AlgoTune / SWE-Perf / performance optimization / code optimization AND coding agents / LLM agents AND speedup / performance target / stop / satisfic*): 9 hits (2026-12-13), two on target, neither with the instruction's bar as a lever. The two closest and their own words: 2607.19653 PerfAgent (abstract), 'Current agents often miss bottlenecks ..., stop after shallow speedups, or insufficiently test the code patches', 'improve beyond the first passing patch' — mechanism as motivation, remedy a loop, no bar manipulation; 2607.07744 PERFOPT-Bench (abstract), 'optimization performance is workload-dependent rather than determined by model identity alone', 'changing the agent framework can materially change the same LLM's per-task speedup profile', 'raw speedup is unsafe as a benchmark score' — framework as lever, 7 tasks × 7…
- **Why now:** The card (2026-11-10) reads a tenfold spread above the bar among pass/fail-tied models as resolution and builds its objective on 'tracks what the task's author wanted' while its sec. 7 prescribes the hidden arm it did not run; its print-line protocol makes the two-arm version about $0.74 a run. The optimization-agent community holds the mechanism in print without the lever (PerfAgent 2607.19653: 'without a concrete target to optimize toward, it tends to stop again'; Autoresearch 2607.18064: one sentence erased a tenfold gap, four factors varied at once; PERFOPT-Bench 2607.07744: the framework as lever). The owners' tracker made the stated bar a protocol object (#2579, 2026-11-04; Preference Model audit test_instruction_states_the_graded_speed_threshold, 2026-10-20) and priced the timing floor on one gate (#2740, 2026-11-11), and the 4.x boards store verifier stdouts that print the speed…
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
| C-W50-07 | Above the bar the score is the stopping rule's: writing a threshold task's bar into the instruction or leaving it out m… | $260, 0 GPU-h, 8 days; dead if the arm is inert under the permutation null ($p_A \ge 0.10$, $p_I \ge 0.10$, arm share under a quarter of the model's) or if the shift is constant ($p_A < 0.05$, $p_I \ge 0.10$, $\tau_{SH}$ inside the test-re… | red-teamed | survived-kill |

## Kill search

### Concept level (CL-W50-07) — survived-kill (2026-12-13)
The step-0 census run inside the search finds the shipped Terminal-Bench 2.0 instructions state the bar on 10 of 13 strict threshold tasks (equal to the test's bar on all 10) and hide it on 3, so the pre-registered step-0 kill (fewer than 6 stateable) does not fire. The mechanism (model-specific stopping rules, tenfold spreads above the bar) is in print three times (PerfAgent 2607.19653 'premature termination after the first passing patch'; GSO 2505.23671 'trivial code changes to meet performance targets'; Autoresearch 2607.18064 'Claude stops at a plateau ... Codex continues to the budget', a tenfold gap erased by one instruction sentence about a held-out set), but no paper varies a stated numeric bar on a threshold task and reads the discarded quantity against the between-model spread; the bunching import has zero hits with agent words. Two Gate 0 corrections: the Hub stores 0 trials…
**Why not done before:** an enabling piece landed: the card's print-line protocol and T-task census (2026-11-10) made the 2.0 quantity recoverable at $0.74 a run; the Preference Model audit (2026-10-20) and tracker #2579 (2026-11-04) made the stated bar a protocol object; #2740 (2026-11-11) priced the timing floor. The optimisation-agent community studies the loop and hides the target; the audit community checks that the stated bar equals the graded one, not what it does to the quantity above it.
Closest neighbors (one-sentence trick; one-line difference):
- `2607.18064` Autoresearch with Coding Agents: Generalizers and Metric-Maximizers — Run two coding agents under one instruction and budget on a score-improving loop and read what each optimises from its artifacts. *Difference:* The claim's shape with a different sentence and no pass bar: model-specific stopping ('Claude stops at a plateau ... Codex continues to the budget'), a tenfold gap, one sentence (a held-out set exists) erases it; four harness factors varied at once, no bar, n…
- `2607.19653` PerfAgent — Intercept the agent's STOP, re-test and re-profile, and ask it to keep optimising, keeping the fastest correct patch. *Difference:* Names 'premature termination after the first passing patch' and 'without a concrete target to optimize toward, it tends to stop again'; the lever is a loop controller, the target is hidden; no instruction arm.
- `2505.23671` GSO — 102 optimisation tasks scored against a hidden expert commit at a 95% threshold with a threshold sweep. *Difference:* 'Agents consistently favor trivial code changes to meet performance targets' under a target never shown to the agent; direction one's prior; no stated arm.
- `harbor-framework/terminal-bench #2740, #2579; Preference Model audit 2026-10-20` stated-target audits and the regrade flip table — Check that the instruction's stated speed target is the graded one; re-time stored submissions across regrades. *Difference:* The stated-bar norm is an auditor's test and the timing floor is measured (8880x to 3673x); neither reads the quantity above the bar against the instruction.
- `2611.16289` Eliciting and Mitigating Specification Satisficing in Coding Agents — Ask the agent to report the choices it considered and dropped, then check each against the task description. *Difference:* Satisficing on correctness requirements, pass@1; no quantity, no bar.
*Search degraded:* s2

### C-W50-07 — survived-kill (2026-12-13)

## Red team

**C-W50-07** — {"date": "2026-12-13", "rounds": 1, "defender": "degraded single-agent", "objections": [{"persona": "systems", "objection": "The hidden arm does not hide the bar on the two numeric speed tasks: the container ships the bar in its own tools and the instruction tells the agent to run them. tune-mjcf `eval.py`: `pctg = 0.6`, \"(need 60.00%)\"; portfolio-optimization `benchmark.py`: `required_speedup = 1.2`, \"Must be 1.2x+ faster for portfolios with 5000+ assets\". largest-eigenval `eval.py` prints the reference median, so \"faster than the reference\" is visible by construction. The treatment is null on 2 of the 7 clean tasks and undefined on a third, and no image rebuild is costed.", "evidence": "`legacy/tune-mjcf/environment/src/eval.py`, `legacy/portfolio-optimization/environment/benchmark.py`, `legacy/largest-eigenval/environment/src/eval.py` (harbor-framework/terminal-bench, main, fetched 2026-12-13); the shipped instructions (\"you can test it using `python3 benchmark.py`\"; \"`/app/eval.py` can help you iterate\").", "answer": "Conceded on the manipulation as written, compelled by the fetched tools. Fix written in: arm H rebuilds the two images from the legacy Dockerfiles (5 l…

## First steps if pursued

1. Wait for the automatic kill search on **C-W50-07** (Sunday run), or run `/kill C-W50-07` in a session.
2. If it survives: `/redteam C-W50-07`, then the probe as pre-registered — $260, 0 GPU-h, 8 days; dead if the arm is inert under the permutation null ($p_A \ge 0.10$, $p_I \ge 0.10$, arm share under a quarter of the model's) or if the shift is constant ($p_A < 0.05$, $p_I \ge 0.10$, $\tau_{SH}$ inside the test-retest band); parked if the placebo rewording carries half the effect; alive only on the interaction with the stopping-step readout agreeing.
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
- 2026-12-13 — claim thought: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-07.md): survived-kill; gate: none (Gate 0 carries two corrections; Gate 1 step-0 kill did not fire); The step-0 census run inside the search finds the shipped Terminal-Bench 2.0 instructions state the bar on 10 of 13 strict threshold tasks (equal to the test's bar on all 10) and hide it on 3, so the pre-registered step-0 kill (fewer…
- 2026-12-13 — claim thought: W50 design red team of C-W50-07 (data/reports/2026-W50-redteam-C-W50-07.md): red-teamed, {"answered": 16, "conceded": 8, "open": 0, "killing": 6, "limiting": 18}; graded proper (narrow, weak); stays a thought over the L1 quota (two open claims per lane per week) until Jacob's `promote`
- 2026-12-13 — C-W50-07 survived-kill: W50 kill search of CL-W50-07 (data/reports/2026-W50-kill-CL-W50-07.md): step 0 run at $0: 10 of 13 state the bar (kill line 6 not reached); design corrections: shrink to 12 (query-optimize's bar is relative to a hidden reference), stratify byte-cap and table tasks, condition B on sigma_time (tracker #2740: 0.88 in z on a speed gate), write the vf2 one-arm counts beside the judgment column

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-07`, version 3)
- probe `C-W50-07`: `data/candidates/2026-W50.jsonl`
