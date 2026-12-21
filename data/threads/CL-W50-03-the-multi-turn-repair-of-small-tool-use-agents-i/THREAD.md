# The multi-turn repair of small tool-use agents is a state-coverage effect, not an execution effect: single-turn RLVR on logged mid-trajectory prefixes, with no tool executed during training, recovers at least half of the executed loop's loop-closure gain at the same completion count, because the cross-turn reward terms that are inert under task prompts fire under prefixes.

`CL-W50-03` · lane **L2** · status **killed** · rank — · position both · refreshed 2026-12-20

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result and if_true consequence in print: COBALT 2602.03806 Table 2 and Theorem 3.1; IterPO, SAPD, ReOPD); also Gate 0 (the 'inert under task prompts' clause is the 4B sweep's sentence while the card's sec. 3 says the 2B's reload failure appears inside single completions) and Gate 6 (density 27/12 and 62/9 on target; the probe's exact model-environment pair is a group's live training run with 61 released dumps; loop closure at the site is 93.9% after one RL epoch). Next action: see First steps.

## The claim

- **Headline:** The multi-turn repair of small tool-use agents is a state-coverage effect, not an execution effect: single-turn RLVR on logged mid-trajectory prefixes, with no tool executed during training, recovers at least half of the executed loop's loop-closure gain at the same completion count, because the cross-turn reward terms that are inert under task prompts fire under prefixes.
- **Current belief (the field's):** Two sides in print. The executed-loop side: the card, 'Single-turn rollouts contain neither, so the integrity channel is inert from step one' (sec. 4) and the repair attributed to 'closing the causal loop' (abstract); MURPHY (2511.07833): 'GRPO and its variants are inherently single-turn: they optimize from terminal rewards on isolated prompt-response pairs, leaving them poorly suited to agentic settings where models must iteratively refine solutions in response to environmental feedback'. The logged-prefix side: IterPO (2511.21638): 'running standard token-level, single-turn GRPO with a learned turn-level $Q$-function as the reward model is a policy improvement step for the multi-turn problem', shown on 'six multi-turn negotiation environments' with no executable tool and no verifiable per-turn reward. Neither side has the number $\rho$ on a tool environment.
- **If true:** If $\rho \geq 0.5$: the small-agent multi-turn gain is bought by the prompt distribution, so a training stack needs no tool execution inside the rollout engine for the structural half of the repair (an L3 consequence: prefixes are a dataset, not a sandbox), and the card's 'single-turn RLVR is null' reads as 'task-prompt RLVR is null'. If $\rho < 0.25$: execution is the mechanism, IterPO-style approximate policy iteration does not transfer to verifiable tool rewards without the loop, and the $S_k$ table says which terms needed it.
- **If false:** If the probe comes out the field's way: Judgment 0.45 that $\rho \geq 0.5$ on loop closure (the cross-turn terms carry the repair and they fire from prefixes: the card's redundant-reload share fell from 70.9% to 1-7% under the loop, and a reload is a one-completion event given its prefix); 0.35 that $0.25 \leq \rho < 0.5$ (prefixes revive the terms but the policy's own later states matter: the fixed prefixes are the untrained policy's s

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's own gap, 'no 2B single-turn RL arm ... and no 4B multi-turn arm — so the single- vs. multi-turn contrast is cross-scale rather than size-matched' (sec. 5) and no completion-matched control; MURPHY's and IterPO's opposite premises. Who pays: every group post-training a small tool agent that must choose between an executed-loop rollout engine and single-turn training on logged states; rollout-engine builders (the executed loop is the expensive path, VerlTool 2509.01055 names 'synchronous execution bottlenecks' as the cost).
- **Impact ceiling:** **floor**: A three-arm matched table ($s$, $\rho$, $S_k$, $\iota$) on one environment and one 4B model, cited by the card's v2 and by small-agent recipe papers as the size-matched control the card lacked. Requires steps 0-3. Judgment 0.6.; **middle**: Small-agent tool-use RL recipes report the inert share of their reward stack under their prompt distribution and train from logged prefixes before buying an executed loop; the 'single-turn is null' sentence is rewritten as 'task-prompt rollouts are null'. Requires $\rho \geq 0.5$ on two environments or two model sizes. Judgment 0.2.; **ceiling**: The state-coverage / execution decomposition becomes the standard ablation for any multi-turn agentic RL claim, and rollout engines ship a prefix-replay mode as the cheap default. Requires the middle result reproduced by a second group at 7B+. Judgment 0.05.
- **Relevance:** L2 (what changes when agents are trained with RL over turns; definitive comparison): direct. L3 (rollout engines and cost): direct consequence, no execution in the loop for the structural half if the claim holds. L1: indirect (the inert-share ruler grades reward stacks). Narasimhan route (Odysseus, EasyPPO): direct. Industry: direct for any small-agent post-training team. Jacob's edge: the group-signal identity $S_k$ and the matched-budget accounting are a one-line variance argument and a token count; no other background assumed. Zero for L4 and L5.
- **Kill probe:** 140 GPU-h, about $400, 12 days; dead if $\rho < 0.25$ on both seeds at both matched budgets, or if arm A alone recovers half the loop's gain, or if the loop's gain is under 10 points.
- **Density and ownership:** arXiv API, 2026-12-13, abs:'multi-turn' AND 'single-turn' AND (tool OR function calling OR agentic) AND (GRPO OR RLVR OR reinforcement learning) AND (rollout OR environment feedback OR tool execution OR interleaved): 21 hits all time, none a matched three-arm comparison; the two closest opened: IterPO (2511.21638) and MURPHY (2511.07833). Owners: the card's author (holds the environment, the SFT trajectories and both trainers; the 4B multi-turn arm is one run away), IterPO's authors (hold the logged-prefix machinery, in negotiation environments). Nearest limitation text: the card, 'The causal demonstration is nonetheless established on the collapse model itself—no 2B single-turn RL arm (its rollouts sit on a $4.3\%$ floor) and no 4B multi-turn arm—so the single- vs. multi-turn contrast is cross-scale rather than size-matched' (sec. 5); IterPO's abstract names its scope as 'six multi-tur…
- **Why now:** The card (2026-12-07) and IterPO (2025-11-26) put the two mechanisms in print within a fortnight of each other with no shared experiment; AppWorld's train split and verl-agent's executed-loop GRPO make the three arms runnable solo on one 4B model.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W50-02 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W50-02 | State coverage or execution: how much of a multi-turn RLVR repair single-turn rollouts from logged mid-trajectory state… | 140 GPU-h, about $400, 12 days; dead if $\rho < 0.25$ on both seeds at both matched budgets, or if arm A alone recovers half the loop's gain, or if the loop's gain is under 10 points. | killed | killed |

## Kill search

### Concept level (CL-W50-03) — killed (2026-12-13)
The claim's expected result - single-step RL on logged partial trajectories, no loop executed during training, recovers the executed multi-turn gain - is in print with the probe's three arms: COBALT (2602.03806, 2026-02-03) cuts reference-model trajectories into partial trajectories, trains single-step GRPO to complete them, and on LiveCodeBench multi-turn with Qwen3 8B reports 34.9+/-0.3 against multi-turn GRPO 30.5 and VeRPO 33.1, with the task-prompt single-step arm as its FT reference and a theorem bounding the gap to the multi-turn objective linearly in the horizon; rho > 1 on its site against the claim's rho >= 0.5. The record's field_assumes quoted MURPHY's 'inherently single-turn' sentence from the same task family COBALT overturns. The if_true consequence (prefixes are a dataset, not a sandbox) is the stated purpose of IterPO ('without an interactive environment ... inside the…
**Occupied by:** ['2602.03806', '2610.27847', '2607.04763', '2511.21638']
**Why not done before:** It has been: single-step RL on logged partial trajectories against executed multi-turn GRPO is COBALT's Table 2 on code with a verifiable test reward and a linear-in-horizon theorem (2026-02-03); environment-free training of small agents from decision prefixes within 3.5 points of executed GRPO is SAPD (2026-10-20) and ReOPD (2026-07), with SAPD carrying the claim's 'terms that fire from the recorded history' as rule rewards. The unprinted triple (tool-API environment, zero-execution reward, per-term S_k table) is a reward-stack ablation the owners can run in one day, and the two nearest papers say why its halves are not results on their own: code correctness needs one execution, and repeat…
Closest neighbors (one-sentence trick; one-line difference):
- `2602.03806` COBALT: Contextual Bandit Learning with Offline Trajectories for Multi-Turn Code Generati… — Log multi-turn code-repair trajectories from a reference model once, cut them into partial trajectories, and run ordinary single-step GRPO to complete each partial trajectory, so multi-turn training needs no loop in the training step. *Difference:* Gate 2B occupant of the expected result and the three-arm design: Cobalt 34.9 vs GRPO-MT 30.5 vs VeRPO-MT 33.1 (Qwen3 8B, LiveCodeBench multi-turn), FT models as the task-prompt arm, linear-in-horizon bound. Lacks: a reward that executes nothing (it runs publ…
- `2610.27847` SAPD: Learning from Agent Experience without Environment Interaction — Cut offline multi-turn trajectories into decision contexts, sample the student at each recorded history, and train with group-relative step advantages from a frozen teacher plus rule rewards, with no environment call. *Difference:* Occupies the consequence and carries the mechanism as an auxiliary ('penalties for repeated actions detectable from the recorded history ... require no environment execution'); ALFWorld 69.3 vs executed GRPO 72.8, WebShop 53.4 vs 56.8 (1.5B). Teacher likeliho…
- `2607.04763` Multi-Turn On-Policy Distillation with Prefix Replay (ReOPD) — Replay a teacher's recorded prefixes as the student's prompts and distil per step with a step-decaying weight, so the environment is alive only while the teacher's trajectories are collected. *Difference:* Occupies 'prefixes are a dataset, not a sandbox' verbatim ('zero tool calls during student training'; 'reusable offline resource'); names the prefix trap. Distillation on math-with-Python and search; no reward arm.
- `2511.21638` Iterative Policy Optimization: Batch-Online Multi-Turn RL via Single-Turn RL — Fit a turn-level Q from logged Monte Carlo returns and run single-turn GRPO on logged prefixes against it. *Difference:* The record's logged-prefix side; its ST-GRPO ablation is arm B with an immediate reward ('improves over the initial policy in some environments but falls short of IterPO'); no executed-loop arm; negotiation, no tool.
- `2607.19395` From Trajectories to Prefixes: Reusing Teacher Trajectories via Replayed Prefixes and Onl… — Replay teacher prefixes to recover an intermediate environment state, continue online, and put the prefix tokens into the clipped loss with an SFT old-policy anchor. *Difference:* The state-coverage half with execution, pointing the other way on ALFWorld: Replay-GRPO (prefix starts, executed continuation) 52.62 Avg@8 vs GRPO from the initial state 63.55 (Qwen3-1.7B, single run); teacher prefixes, evaluation from the initial state.
*Search degraded:* s2

### C-W50-02 — killed (2026-12-13)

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

- 2026-12-13 — claim open: W50 claims stage: born bottom-up from C-W50-02 (140 GPU-h, $400; $0 step 0 is the base failure taxonomy); concept-level kill search queued
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-03.md): killed; gate: Gate 2B (expected result and if_true consequence in print: COBALT 2602.03806 Table 2 and Theorem 3.1; IterPO, SAPD, ReOPD); also Gate 0 (the 'inert under task prompts' clause is the 4B sweep's sentenc; The claim's expected result - single-step RL on logged partial trajectories, no loop executed during training,…
- 2026-12-13 — C-W50-02 killed: W50 kill search of CL-W50-03 (data/reports/2026-W50-kill-CL-W50-03.md): Killed with the claim: its three-arm design is COBALT's Table 2 and FT reference on code (rho > 1 there) and SAPD/ReOPD's off-environment recipe on ALFWorld/WebShop; its primary metric (loop closure) sits at 93.9% after one RL epoch on the named site (released Stage-org dump), so the pre-registered 'loop gain under 10 points'…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-03`, version 2)
- probe `C-W50-02`: `data/candidates/2026-W50.jsonl`
