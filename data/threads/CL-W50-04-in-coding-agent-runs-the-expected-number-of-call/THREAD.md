# In coding-agent runs the expected number of calls still to come rises with the calls already made, so a token kept late in a run is dearer in expectation than one kept early, and the decreasing-horizon rule the cost literature prices write-time and removal decisions with has the sign of its age dependence wrong.

`CL-W50-04` · lane **L3** · status **killed** · rank — · position both · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 1 (the pre-registered Direction-1 kill fired at $0 on HarnessTax's released per-call records: no rise of the mean residual call count with age in 64 of 71 cells as the clause is written, 34 of 71 by point estimate, a resolved fall in 13 and a resolved rise in 7; the hazard rises with age in 18 of 24 SWE-bench Lite cells and falls in none); Gate 0 flagged (the headline's sign is the pool's, not the run's: within cells it is negative on SWE-bench Lite and unresolved on TB2/TB4, across cells it is positive, and between-task share of var(log N) is 0.83-0.93, so the pooled rise is frailty mixing); Gate 2B (the consequence, pricing kept context by an age-conditional continuation probability, is in print in serving: 2608.00101 last-turn classifier with turn index, 2611.34584 session continuation values, 2607.19214). Next action: see First steps.

## The claim

- **Headline:** In coding-agent runs the expected number of calls still to come rises with the calls already made, so a token kept late in a run is dearer in expectation than one kept early, and the decreasing-horizon rule the cost literature prices write-time and removal decisions with has the sign of its age dependence wrong.
- **Current belief (the field's):** That the remaining horizon shrinks with age: 2611.22238 App. I, '$R = \min(250 - t, \max(59 - t, 25))$ estimated from a pilot's remaining-step distribution' and the derived policy 'removing large blocks early and leaving small or late ones' (sec. 2); the card prices nothing by age and digests by size alone (long-output filter, test-run digest, sec. 7) while stating the gap: 'a change that saves tokens per call can add calls or writes, and in a long session those cost more' (sec. 10); harness step budgets treat remaining as cap minus age (Learn then Bet 2611.17662: 'practitioners use runtime monitors such as turn limits'). The nearest statistical neighbours know pooled durations are DFR for success-versus-task-length curves (Moss 2026-02-13 and 2610.12466 on METR horizons, CL-W43-04 record) and say nothing about call counts of runs or about pricing context by them.
- **If true:** If true: the write-time digest threshold and 2611.22238's break-even horizon become functions that rise with run age; late appends, not early ones, are where a size-only digest leaves money, and the card's 'decide once what the prefix depends on' rules gain an age clause; benchmark caps enter cost accounting as censoring rather than as endings. If false (direction 1): the field's rule is right, the pooled hazard of coding runs is flat or rising despite task heterogeneity (which means within-run finishing dominates mixing), and the per-cell $m(t)$ table with censoring rates is the footnote a cost paper cites for its horizon.
- **If false:** If the probe comes out the field's way: Judgment 0.6 that $\hat m(t_{80}) > \hat m(t_{20})$ in at least two thirds of qualifying cells on SWE-bench Lite and TB2 (long-tailed task pools, soft caps), 0.45 on TB4 (an 8-hour deadline with heavy censoring that bends $m$ down near the cap); judgment 0.5 that the ratio to the pilot rule at $t_{80}$ exceeds 1.5 in two thirds of qualifying cells, since a floor of $0.42\,\tilde N$ against a resid

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: 2611.22238 sec. 2, 'the controller can measure $B$ and $S$, but must estimate $R$', filled with a pilot median; the card sec. 10 negative results (reshaped grep output cut tokens 28% while calls rose from 47-52 to 57-60; prefetched files 'only added cache writes'); 2608.00101 sec. 3, 'a small fraction of requests trigger long execution chains that account for a disproportionate share of LLM serving load'. Who pays: every harness with a write-time digest or a removal rule (puq code, Claude Code's tool-output limits, Pi, SoL-Pi's observation handling, Self-GC 2607.00692), cost papers that need a horizon for a break-even rule, and benchmark owners whose caps censor the cost column.
- **Impact ceiling:** **floor**: A per-cell table of $m(t)$, censoring rates and the pilot-rule ratio across three harnesses, eight models and three benchmarks, cited as the horizon by the next break-even rule. Requires steps 0-1. Judgment 0.6.; **middle**: Break-even and digest rules in harnesses and cost papers take an age-dependent horizon, and cost benchmarks report the censoring rate beside the cost column. Requires the rise on two harnesses and two benchmarks with ratio above 1.5 and a re-priced saving above 5% of the read bill on at least one harness. Judgment 0.25.; **ceiling**: The lifetime view (survival of a run, residual horizon, censoring by caps) becomes the standard accounting for carried context, and provider price sheets or harness defaults expose a horizon-aware keep/digest knob. Requires the middle result reproduced on production traces by a trace owner (2608.00101's group or a harness vendor). Judgment 0.05.
- **Relevance:** L3 (the true cost structure of agentic workloads; the hindsight price of carried context): direct. L1 (cost accounting; benchmark caps as censoring of the cost column): indirect, one readout. L4 (what a compaction or masking lever saves is this horizon times the removed tokens): indirect. L2, L5: zero. Systems route (Netravali / Lloyd): direct as a cost-model primitive; Narasimhan route: zero. Industry: direct for harness builders and API cost tooling. Jacob's edge: a reliability-theory identity (hazard, mean residual life, censored estimation) and a numerical re-pricing on released records; no training, no new model.
- **Kill probe:** $0, 0 GPU-h, 5 days on the HarnessTax per-call release; dead if $\hat m(t_{80}) \le \hat m(t_{20})$ in half the qualifying cells, or if the rise is under 1.5x the pilot rule in two thirds of them.
- **Density and ownership:** W50 role-word query this session (remaining steps / trajectory length / session length / step budget / turn limit AND coding agent / LLM agent AND predict / distribution / heavy-tailed / survival / hazard / censored, 2026-12-13): 9 hits, none estimates a residual horizon or prices context by it; nearest are Learn then Bet 2611.17662 (stop/upgrade monitors on partial histories, no horizon) and 2610.09633 (session-length distributions across three corpora as a benchmark-realism point). Owners of the pieces: 2611.22238 (Huawei) owns the break-even rule and its pilot $R$, limitation: 'the controller can measure $B$ and $S$, but must estimate $R$' and 'does not model expiration or eviction' (sec. 2); 2608.00101 (GitHub and Microsoft) owns production distributions and built an idle-time predictor (87-89% of idle time), limitation: traces are sampled and 'We do not collect the prompt text' (se…
- **Why now:** HarnessTax's per-call release with ending labels (2026-12-03); 2611.22238's printed horizon rule (2026-11-17); the card's stated hindsight-$N$ gap (2026-12-07); 2608.00101's production skew (2026-07-30).
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W50-04 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W50-04 | The longer a coding-agent run has gone, the longer it has left: the residual call horizon that prices every kept token… | $0, 0 GPU-h, 5 days on the HarnessTax per-call release; dead if $\hat m(t_{80}) \le \hat m(t_{20})$ in half the qualifying cells, or if the rise is under 1.5x the pilot rule in two thirds of them. | killed | killed |

## Kill search

### Concept level (CL-W50-04) — killed (2026-12-13)
The $0 census on 5,823 end-to-end runs (3 harnesses x 8 models x 3 benchmarks, 71 cells with >= 60 runs) finds the mean residual call count m(t80) above m(t20) in 37 of 71 cells by point estimate and in only 7 with a bootstrap interval above zero; on SWE-bench Lite it falls in 20 of 24 cells (11 resolved) and the discrete hazard rises monotonically across age bands in 18 of 24 and falls in none, so the field's decreasing horizon is right there; TB2 and TB4 are unresolved at 60-90 runs per cell. The expected result ('rise in two thirds of SWE-bench Lite and TB2 cells') is false on SWE-bench Lite (4 of 24). Direction 2 did not fire as written (ratio to the pilot rule < 1.5 in 24 of 71), but the ratio is already 2.6 at t20 on TB2 (3.3 at t80) and 2.3 at t20 on TB4 (3.6 at t80): the pilot rule's error on heavy-tailed cells is a level error of the median-minus-age form present at every age,…
**Occupied by:** ['2611.22238', '2608.00101', '2611.34584']
**Why not done before:** Done in pieces by the people who needed each: 2611.22238 fits a per-model floored remaining-step rule and compares it to each run's hindsight remaining turns (Fig. 6, App. I); 2608.00101 learns an age-conditional continuation probability and prices cache residency with it; 2611.34584 writes the continuation value into the eviction price; 2611.11279, 2612.18160 and 2611.05860 put right-censoring by budget on run length and generation length. Nobody printed m(t) for calls within a run because within a cell it does not rise: on the one benchmark that resolves it (SWE-bench Lite) the hazard is IFR, and the pooled rise is task mixing. Not 'no reason'.
Closest neighbors (one-sentence trick; one-line difference):
- `2611.22238` Context Has a Price: Adding and Removing Context for LLM Coding Agents under Prefix Cachi… — Bill runs as uncached plus discounted cached plus output; a removal pays when R c B > (1-c) S with R the remaining requests, filled by a floored per-model median from a pilot. *Difference:* Occupies the premise and the rule graded: 'the controller can measure B and S, but must estimate R'; R = min(250-t, max(59-t, 25)) 'from the remaining-step distribution of a pilot', re-fitted per model (L = 167 for GLM); the floor is a non-vanishing residual;…
- `2608.00101` Agentic Coding in the Wild: Characterizing GitHub Copilot Traces at Production Scale — Characterise 5.7B Copilot calls, train an idle-time predictor and a last-turn classifier with turn index among its dominant features, and use them to keep prefixes alive and rank idle KV prefixes for eviction. *Difference:* Occupies the consequence: keep-alive acts when 'the last-turn classifier gives p_last < theta_last', eviction at h = infinity 'ranks prefixes by the probability that the session ends', 'turn index account[s] for over half of feature importance'; user turns of…
- `2611.34584` Routing and Cache Retention for Multi-Turn LLM Inference: Theory and Implementation — Fluid model of multi-turn serving where admission, routing and eviction follow shadow prices plus 'session continuation values'; PARK ranks idle KV prefixes 'by expected reuse value per byte-epoch' on SWE and Terminal-Bench trajectories. *Difference:* Occupies the consequence in serving theory; no per-call horizon table and no cost-paper rule.
- `2612.18160` SurvGL: Dynamic Distributional Forecasting of Remaining Generation Length in Large Langua… — An MLP on decoder hidden states estimates the discrete-time hazard of EOS to forecast the distribution of remaining generation length, with right-censoring from truncated requests. *Difference:* The same estimator one level down (tokens within a response), two days before this search; state-conditioned, for scheduling, not pricing.
- `2611.11279` How Efficient Is Your Agent? Online Predictive Bounds under Budget Constraints — Calibrated upper predictive bounds on time-to-success in interactions, with budget-stopped runs treated as right-censored, under inverse-probability weighting. *Difference:* Run length as a censored lifetime on SWE tasks in print; pre-run and per task, not age-conditional; nothing priced.
*Search degraded:* s2

### C-W50-04 — killed (2026-12-13)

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

- 2026-12-13 — claim open: W50 claims stage: born bottom-up from C-W50-04; $0 probe (Kaplan-Meier mean residual life on HarnessTax's released per-call records with endings as censoring); concept-level kill search queued
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-04.md): killed; gate: Gate 1 (the pre-registered Direction-1 kill fired at $0 on HarnessTax's released per-call records: no rise of the mean residual call count with age in 64 of 71 cells as the clause is written, 34 of 71; The $0 census on 5,823 end-to-end runs (3 harnesses x 8 models x 3 benchmarks, 71 cells with >= 60 runs) finds…
- 2026-12-13 — C-W50-04 killed: W50 kill search of CL-W50-04 (data/reports/2026-W50-kill-CL-W50-04.md): Direction 1 fired at $0 on the released records (64/71 cells as written; 34/71 by point estimate; SWE-bench Lite 20/24 falls, hazard IFR in 18/24); the expected result on SWE-bench Lite is the opposite sign; Direction 2 did not fire but the ratio is a level error present at t20 (2.6 on TB2) and m(t) mis-prices the per-run rea…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-04`, version 2)
- probe `C-W50-04`: `data/candidates/2026-W50.jsonl`
