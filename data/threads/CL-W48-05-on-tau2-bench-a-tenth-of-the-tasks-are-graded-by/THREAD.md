# On tau2-bench a tenth of the tasks are graded by the order in which the harness lists the tools, not by the agent: the same tasks flip for every model when the list is reordered and nothing else changes.

`CL-W48-05` · lane **L1** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result is the tool-selection community's documented position bias and the seed's own sentence; no asserter of the assumption); Gate 0 (mechanism names `think`, which tau2 does not ship, and a free first action the retail policy fixes; 'a tenth of tasks' is a zero-floor-protocol quantity on a benchmark whose published files show 33-55% per-task replicate flips); Gate 4 (if_true equals the seed's sec. 7.2 fix and the community's 'randomize order'); Gate 6 (same method, new benchmark: TARE's examples/ plus 2609.34971's tau2-retail variant framework one operator short). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** On tau2-bench a tenth of the tasks are graded by the order in which the harness lists the tools, not by the agent: the same tasks flip for every model when the list is reordered and nothing else changes.
- **Current belief (the field's):** tau2 2506.07982 sec. 4.3 (quoted in the CL-W47-02 record) names three sources of benchmark unreliability, 'implementation errors, task specification errors, and user simulator errors', with no content-free harness term; HAL 2602.16666 sec. 4 (CL-W43-J01 record): 'We set the temperature to zero so that any observed variance is attributable to non-sampling sources of stochasticity [17] (e.g., floating-point non-associativity, batch-size variation from concurrent server load, non-deterministic kernel scheduling in attention and matrix multiplication)', a replicate protocol that never redraws the list; card 2611.30259 (full text) sec. 7.2: 'any harness that derives the order of what the model sees from a hash, a set, or a sort on names exposes its verdicts to the same state', and sec. 7.3: 'Our deepest analysis concerns one benchmark, ASB, whose harness exposes the hash seed directly.' The tau family's order is an author constant (tau-bench tools/__init__.py: a hand-written alphabetical list with Think 10th and TransferToHumanAgents 11th of 14; tau2 toolkit.py: source-definition order; both fetched 2026-11-29).
- **If true:** tau2's unreliability list gains a fourth, model-free source; the harness ships a keyed tool order or quarantines order-fragile tasks as software testing quarantines order-dependent tests; HAL reports a keyed average for Tool-Calling cells; every scaffold comparison on the tau family (Tool-Calling against Generalist, harness contrasts) carries an order term no replicate protocol sees, because a rerun never redraws it.
- **If false:** If $\bar I - I^0 < 0.05$ for every model: tau2 is order-clean, the first non-security negative control for the card's 'any harness' sentence, worth a footnote in its v2 with the eight-harness exposure census. If flips are large but spread and model-specific: order sensitivity is a position bias of the agent, the ruler grades agents, and boards should report the keyed average rather than one author's order.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's sec. 7.2 sentence and its limitation (one seed-exposed security benchmark); 2609.25173 (card neighbour): ASR is six unstated design choices and 58-65% of 259 papers report no variance; tau2-bench tracker #540 asking for a 'minimum meaningful gap' in the leaderboard docs (CL-W47-02 record) and tau-bench #57 'High Variance in final accuracy' open since 2025-07-04 (CL-W45-01 record); Rollout Cards 2605.12131: none of 50 repositories report failed, errored or skipped runs. Who pays: the tau owners (Sierra; the Narasimhan route), HAL for its Tool-Calling cells, every scaffold-comparison paper on the tau family, and benchmark builders choosing between a fixed and a keyed list.
- **Impact ceiling:** **floor**: A table: three models by shipped-versus-keyed influence, $\kappa$, fragile sets with their overlap, the first-action mechanism on the fragile tasks, and the exposure census of eight harnesses; cited by the card's v2 and tau2's docs. Requires steps 0-2. Judgment 0.5.; **middle**: tau2-bench adopts a keyed tool order or labels order-fragile tasks; HAL reports a keyed average for Tool-Calling cells; one published scaffold contrast on the tau family is re-read with an order term. Requires the expected outcome and one maintainer. Judgment 0.25.; **ceiling**: Content-free invariance becomes a task-validity check on agent benchmarks (an order-dependent task is a benchmark defect, as an order-dependent test is in software testing), adopted by two boards and the next tau release. Requires adoption beyond the tau family. Judgment 0.08.
- **Relevance:** Narasimhan route (tau family): direct, it is their harness's list and their task set. HAL: direct for Tool-Calling cells. Evaluators: direct, a validity ruler with a model-free fix. Industry: indirect (tool-order sensitivity of function-calling agents in production). Jacob's edge: the identity $\bar I = \frac{2}{|C|}\sum_c p_c(1-p_c)$ and its variance consequence $\mathrm{Var}(\mathrm{ASR}_K) = \bar I / (2|C|K)$ are napkin-checkable, and the zero-floor serving recipe (one sequence, no prefix caching, greedy) is a GPU-numerics claim he can audit. Zero for L2 training, L3 serving design (the serving channel stays with CL-W44-07's record), L4 and L5.
- **Kill probe:** Steps 0-1: 90 GPU-h, about $200, 7 days; dead if $\bar I - I^0 < 0.05$ for every model, or flips spread ($\kappa \geq 0.35$) with $J < 0.2$ for every model pair; dead at step 0 without tau2-format tool calls from open-weight agents or without an identical same-order rerun.
- **Density and ownership:** Not searched this session. From the card and the lane's kill records: the card paper owns the instrument, the ASB measurement (seed influence, sort direction, CamelCase mechanism), the AgentDojo exposure (35 of 726 cases, 6 flips) and the InjecAgent negative control; 2608.22331 (card neighbour) separates rerun flips (0.7-2.7%) from semantics-preserving prompt perturbations on BFCL through provider APIs, content changes on a single-turn benchmark; 2606.20695 (CL-W44-07 record) measures the paired disagreement of two 'configuration-equivalent protocols' on tau2 retail with a hosted Claude Haiku 4.5 at provider defaults, an envelope of [-3, +18] points across two seeds that pools every source, the nearest shape, with no isolated content-free factor, no zero floor and no per-task reading; TRACE 2610.11678 (CL-W45-01 record) reruns tau2 with the user at temperature 0 and finds 14.7-16.3% fli…
- **Why now:** The card (2026-11-23) supplied the keyed-order instrument and the zero-floor recipe and stopped at one security benchmark; tau2-bench pins the user and grades every episode; the tau family's order is verified today to be an author constant, the state a replicate protocol cannot see.
- **Register, and what it is not:** Measurement: a validity ruler on a shipped benchmark with a recipe consequence (keyed list or quarantine of order-fragile tasks). It is not the card's TARE on a new benchmark (the quantity is per-task concentration and cross-model sharing, read as a property of the task set, and the consequence is a task label, not an attribution bound), not a new estimator, not a scaffold-design comparison, and not a claim about which agent is best.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched from the card (ASB seed influence 2.3-14.2% of 400 verdicts, up to 17.0%; sort direction 6.5-18.8 ASR points; AgentDojo 6 flips among 35 seed-exposed cases; zero same-state floor on vLLM) and from the harness sources fetched 2026-11-29 (tau-bench 14 hand-listed tools; tau2 source-definition order; HAL's adapter pins user_model gpt-4o and never touches the list). Conditioning set: the per-case key is the only redrawn state; both parties decode greedily on a server whose same-order rerun is checked verdict-identical at step 0 (measured, not assumed); $q_c$… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: 90 GPU-h and about $200, under one GPU-week; kills written for both readings; both outcomes informative (a fourth unreliability source, or the first non-security negative control for the card's sentence). Dead-at-step-0 clauses written. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): task validity made measurable as a content-free invariance with a model-free fix, plus Route A (tau2 tracker #540 'minimum meaningful gap', tau-bench #57 'High Variance in final accuracy' open since 2025-07-04; the card's own limitation). Surprise three ways: expected — $\bar I - I^0 \ge 0.10$ for two of three models with $\kappa \le 0.2$ and $J \ge 0.3$ (judgment 0.55 / 0.5); field assumes — three sources of unreliability, all content; belief-changing — order-clean (0.25) or agent-specific position bias (0.25). Flag for the kill search: 2608.22331 (rerun flips versus semanti… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: the tau owners (Sierra; the Narasimhan route), HAL's Tool-Calling cells, scaffold-comparison authors on the tau family, benchmark builders choosing fixed versus keyed lists. Proper-shaped; golden only if content-free invariance becomes a task-validity check on two boards. |
| G4 | mechanism and consequence | Mechanism: the first action on a multi-tool task is a choice among a lookup tool, think and the terminal transfer_to_human_agents, and the list position of the terminal tool moves that choice for a model that reads the list in order; tasks whose first action is such a branch point flip under reordering for every model (a task property), tasks with one obvious first tool do not. Identity: $\bar I = \frac{2}{|C|}\sum_c p_c(1 - p_c)$ and $\mathrm{Var}(\mathrm{ASR}_K) = \bar I / (2|C|K)$. Consequences per outcome written above. |
| G5 | durability; lab-adjacent | Durable: the keyed-order ruler applies to any function-calling harness; the tau2 numbers are one benchmark's at one release. Not head-to-head with a lab; hosted agents' floors (15-20%) make the owners' version an adoption, not a measurement. |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words (tool order, tool position, position bias, function calling, tool selection, permutation invariance, order-dependent, flaky test, test-order dependency, prompt sensitivity, semantics-preserving, nuisance factor, keyed, shuffle, invariance). Occupants: the card (instrument, ASB, AgentDojo, InjecAgent), 2608.22331, 2606.20695, 2610.11678 TRACE (tau2 rerun flips 14.7-16.3% hosted), 2605.23950 (harness variance as content), 2610.03585 (tool renaming), 2605.08545 (hand audit of tau-bench airline). Owners: Sierra, the card's group, HAL. Why now: the… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-03 | The harness lists the tools and the list grades the task: content-free tool order as a task property on tau2-bench | Steps 0-1: 90 GPU-h, about $200, 7 days; dead if $\bar I - I^0 < 0.05$ for every model, or flips spread ($\kappa \geq 0.35$) with $J < 0.2$ for every model pair; dead at step 0 without tau2-format tool calls from open-weight agents or with… | killed | — |
| C-W48-04 | Trained to the list: whether RL inside one harness makes a tool-use policy more order-sensitive than the model it start… | 30 GPU-h, about $80, 4 days once the pair exists; dead if $\Delta I < 0.03$ and the reward-drop difference is under 2 points; dead at step 0 without a parseable base. | killed | — |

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): card 2611.30259's keyed-order instrument read on tau2's author-fixed list as a task property; C-W48-04 attached as a parked probe; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-05.md): killed — gate Gate 2B (expected result is the tool-selection community's documented position bias and the seed's own sentence; no asserter of the assumption); Gate 0 (mechanism names `think`, which tau2 does not sh; The reorder-moves-verdicts expectation is in print four times with the fix attached: BiasBusters 2510.00307 ('disp…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-03 killed: W48 concept-level kill search of CL-W48-05: probe verdict killed. killed with the claim at Gate 2B/0/4/6: the direction and fix are in print (2605.23916, 2510.00307, 2610.14334, card sec. 7.2); the pre-registered first-action mechanism is void on tau2 retail (no think tool; policy fixes the first call); the step-0 exposure census was run at $0 (0 of 8 harnesses seed-exposed) and is the probe's wh…
- 2026-11-29 — C-W48-04 parked: W48 mutate from card 2611.30259, operators 2, 5; from information_asymmetry (2) (the state is chosen, not only drawn) and the card's regime (instruct models only); parked at birth: no named released (base, RL-on-multi-tool) checkpoint pair with its training serialization in the repo's fetched records, and no quoted field belief; reopen trigger: such a pair is named (cost on reopen 30 GPU-h, 4 day…
- 2026-11-29 — C-W48-04 parked: W48 claims stage: attached to CL-W48-05
- 2026-11-29 — C-W48-04 killed: W48 concept-level kill search of CL-W48-05: probe verdict killed. parked-at-birth probe whose missing field belief is now supplied and is its expected result: 2610.20576 CIPR ('Post-training binds the competence of an LLM agent to the interface it was trained on'; 'interface randomization only broadens this dependence') and 2609.34971 ('Training repairs a schema variant only when that variant app…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-05`, version 3)
- probe `C-W48-03`: `data/candidates/2026-W48.jsonl`
- probe `C-W48-04`: `data/candidates/2026-W48.jsonl`
