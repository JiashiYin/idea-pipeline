# The best training-free step-credit signal on a 7B math policy is worth about one on-policy continuation per step, the credit a GRPO return already gives every step, so the 512-draw oracle it is called unreliable against is a ruler no trainer uses.

`CL-W51-05` · lane **L2** · status **killed** · rank 11 · position solo · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 0 (coordinate mismatch: Spearman-Brown transports to the uncentered pooled Pearson, not to CA-VAL's within-state centered rows; the seed's own M = 1 row contradicts the 'a return is one draw of Q' bridge: predicted BA 63-75 vs printed 48.6), then Gate 1 (the probe cannot resolve its own kill line: the printed CI on r is a factor of 23 on r^2/(1-r^2)) and Gate 2B (the trainer-side value of draws is 2611.13560's ladder; PAV's sentence makes the 'so' clause a restatement). Next action: see First steps.

## The claim

- **Headline:** The best training-free step-credit signal on a 7B math policy is worth about one on-policy continuation per step, the credit a GRPO return already gives every step, so the 512-draw oracle it is called unreliable against is a ruler no trainer uses.
- **Current belief (the field's):** CA-VAL abstract: 'even the best signal reaches a within-prefix correlation of only $0.246$ with the Monte Carlo advantage estimate ... Taken together, our findings suggest that the empirical gains of such methods may stem from mechanisms other than accurate credit assignment' (2612.23691, 2026-12-15). VinePPO sec. 6.1: 'While high variance of MC estimation could theoretically hinder training, our results show that even small $K$ values work well in this setting' (2410.01679). Qwen PRM lessons sec. 3.1.4: 'only 8 completions for step correctness estimation exhibit high variance and are relatively crude. Although we can achieve better estimation accuracy by increasing the number of completions, the associated costs may outweigh the incremental benefits' (2501.07301). PAV sec. 1: 'regardless of the strength of the base policy, using its own per-step advantages as process rewards in RL will result in base policy updates equivalent to only using outcome rewards for RL (since a standard policy gradient algorithm already computes advantages)' (2410.08146) — the sentence that makes variance, i.e. draws, the only thing a signal faithful to $A^{\pi}$ can buy. The other side: CWGT 2608.19760 measured 'cross-bank replay-contrast associations are Pearson 0.736' at 16 continuations per arm on ALFWorld, a higher 16-draw reliability than CA-VAL's OLMo mapping gives (0.42), so the curve is policy- and task-dependent and the mapping is per oracle.
- **If true:** If true: Below 0.25 draws: the paper's negative reading survives against the trainer's real alternative and 'self-derived credit' is a regulariser by measurement, not inference. Above 4 draws: the free signal is a four-rollout VinePPO for one forward pass and the audit register's 'weak correlation' verdicts are the wrong ruler. Either way the audit register (CA-VAL, CWGT, Probe-and-Resume, 2609.11061's value-curve validation) gains a column: the oracle's own reliability at the trainer's $M$ and each signal in draws.
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-05's killing_experiment.kills_if; expected result on record: Judgment 0.5 that the best signal's within-state draw-equivalent lies in 0.5 to 1.5 on both models (OLMo near 1.0-1.5, Qwen near 0.4-0.8), that the Step-2 subsampled curve follows Spearman-Brown within 0.05, and that the $M = 1$ row's centered Pearson is 0.2-0.35 with BA 0.55-0.65 on resolved candidates; 0.3 that the within-state reliability is well below the uncentered 0.958 (siblings chosen for distinctness still share most of their $Q$), which raises every draw-equivalent by 2-3x and puts DCS

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: CA-VAL's verdict rests on a 512-draw oracle and reports its reliability without saying what the same oracle is worth at the group sizes its audited recipes train with; VinePPO's $K$-sweep stops at training accuracy; the Qwen PRM authors state the 8-completion crudeness and stop at a cost remark; 2609.11061 builds 'ground-truth' value curves from 16 completions per boundary and excludes flat problems. Who pays: the audit register (benchmark authors who grade signals against MC oracles), the authors of CPO / RLCSD / DCSD / OPSD who are told their signals are unreliable, trainers deciding between a forward-pass weight and VinePPO-style branching, and L2's own records (CL-W43-06, CL-W48-08) which graded agent critics against replay oracles at $K = 4$-$32$ without a draw mapping.
- **Impact ceiling:** **floor**: The step-0 table with the within-state correction on the released counts: a note that CA-VAL's rows read 0.0-1.5 draws and that the oracle is at reliability 0.26 at $M = 8$; a footnote the audit papers cite. Requires the release or a reply. Judgment 0.5.; **middle**: A measurement note on two policies with the Spearman-Brown line verified by subsampling, the $M = 1$ row measured, and every self-derived signal placed in draws: 'a free forward pass is worth one rollout'; the audit register adopts the oracle-reliability-at-trainer-$M$ column and the draw-equivalent column. Requires Step 2 and the expected band. Judgment 0.3.; **ceiling**: From a lab position the compute-matched training comparison (signal-weighted GRPO against VinePPO at $K$ equal to the signal's draw-equivalent, about 150 GPU-hours) shows the two match, so 'self-derived credit' and 'cheap Monte Carlo' become one recipe class graded in draws. Requires the middle result and a training run. Judgment 0.15.
- **Relevance:** Narasimhan route (Odysseus, EasyPPO) and any RL group: a $0 column that says what their per-step target is worth at their $G$; L1 evaluators: the reliability-at-$M$ line for any MC-graded ruler; industry: anyone paying for branching rollouts (VinePPO, tree RL) against a forward-pass weight. Jacob's edge: the identity is classical test theory applied to Bernoulli means, checkable on a napkin, and the subsampled curve is a hypergeometric computation. L3, L4, L5: zero.
- **Kill probe:** Step 1: $0, one CPU day once counts exist (letter to the authors is the $0 trigger); Step 2: about 20 GPU-hours, about $80, 7 days; dead below 0.25 draws on both models or above 4 on either; dead as a measurement if the subsampled curve leaves the Spearman-Brown line by 0.1.
- **Density and ownership:** arXiv API, 2026-12-20, six calls: Q0 id_list (8 occupants fetched); Q1 concurrent twin 'credit assignment' AND 'Monte Carlo' AND (step-level OR per-step OR intermediate step) AND (advantage OR value): 3 hits (CA-VAL, LVRL 2610.15840, RTMC 2604.11037) — a tight conjunction, query defect noted; Q2 process-reward role words ('prover policy' OR completer OR 'completion model' OR policy-dependent OR 'number of completions') AND ('process reward' OR PRM) AND (rollouts OR completions OR 'Monte Carlo'): 429 three times; Q2b with ('process reward' OR 'step-level'): 163 hits, 3 on target (generic 'completion model' + 'step-level': query defect, ninth occurrence); Q3 reliability words ('Spearman-Brown' OR 'split-half' OR 'test-retest' OR 'sampling noise' OR 'number of rollouts' OR 'number of samples') AND (advantage OR 'credit assignment' OR 'process reward' OR 'value estimate') AND (reasoning OR…
- **Why now:** CA-VAL's Table 2 (2026-12-15) is the first printed two-round reliability of a step-advantage oracle on a 7B math policy; CWGT's 16-continuation Pearson (2026-08-20) and 2609.11061's 16-completion value curves (2026-09-10) are the consumers that lacked the mapping.
- **Register, and what it is not:** Measurement / ruler (draw-equivalents of a credit signal; the oracle's reliability at the trainer's $M$) with a reporting consequence for the audit register. It is not a new credit signal, not a training run, not a new oracle, and not the flat-step base rate (in print: PAV, 2609.11061, CL-W48-08's kill record).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-05 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-05 | Draw-equivalents: a step-credit signal's correlation with a Monte Carlo advantage oracle is a count of on-policy contin… | Step 1: $0, one CPU day once counts exist (letter to the authors is the $0 trigger); Step 2: about 20 GPU-hours, about $80, 7 days; dead below 0.25 draws on both models or above 4 on either; dead as a measurement if the subsampled curve le… | killed | killed |

## Kill search

### Concept level (CL-W51-05) — killed (2026-12-20)

### C-W51-05 — killed (2026-12-20)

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

- 2026-12-20 — claim open: W51 claims stage (bottom-up): born from C-W51-05; rank 11 (after the five open claims of W45-W46); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-05.md): killed; gate: Gate 0 (coordinate mismatch: Spearman-Brown transports to the uncentered pooled Pearson, not to CA-VAL's within-state centered rows; the seed's own M = 1 row contradicts the 'a return is one draw of Q' bridge: predicted BA 63-75 vs printed 48.6), then Gate 1 (the probe cannot resolve its own kill line: the prin…
- 2026-12-20 — C-W51-05 killed: W51 kill search of CL-W51-05 (data/reports/2026-W51-kill-CL-W51-05.md): killed; Gate 0 (coordinate mismatch: Spearman-Brown transports to the uncentered pooled Pearson, not to CA-VAL's within-state centered rows; the seed's own M = 1 row contradicts the 'a return is one draw of Q' bridge: predicted BA 63-75 vs printed 48.6), then Gate 1 (the probe cannot resolve its own kill line: the printed CI…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-05`, version 2)
- probe `C-W51-05`: `data/candidates/2026-W51.jsonl`
