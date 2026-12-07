# In asynchronous agentic RL, closing a prompt group when its first $r$ of $G$ rollouts finish is a selection on outcome and not a throughput device: because failing rollouts run two to three times longer than successful ones, the kept members' group baseline is off from the pass rate by at least 0.10 at $G = 16$ on mid-difficulty prompts.

`CL-W49-05` · lane **L3** · status **open** · rank 12 · position solo · refreshed 2026-12-06

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** In asynchronous agentic RL, closing a prompt group when its first $r$ of $G$ rollouts finish is a selection on outcome and not a throughput device: because failing rollouts run two to three times longer than successful ones, the kept members' group baseline is off from the pass rate by at least 0.10 at $G = 16$ on mid-difficulty prompts.
- **Current belief (the field's):** The field's own rules assume exchangeable arrival: Reinforce-Ada 2510.04996 ('a model-free sequential sampling approach'), C-GRPO 2611.05591 (a calibrated stopping rule with 'finite-sample coverage') and OptPO 2512.02882 ('a Bayesian sequential probability ratio test' that 'dynamically halts sampling') all stop in synchronous waves or rounds and never name completion order; CARAT 2612.05757 prices failing traces at 2-3x the tokens and adds 'a wave-causal baseline that eliminates optional-stopping gradient bias' while waiting for whole waves, so it pays the straggler wait in full and carries no completion-order term; CoPRIS 2511.05589 closes in completion order and corrects only the off-policy age of the deferred remainder ('Cross-stage Importance Sampling Correction'), never the selection of the kept $r$; prime-rl 0.10 and DeepSeek-V4.1-Flash state their cut rules with no fraction (W44 #10). The implicit assumption on every side: which rollouts finish first is noise with respect to the outcome. || The policy-side consequence (C-W49-08's quoted position): ROLLART (OSDI 2026; W49 pressure record, quoted): aborting is a window-keeping device whose quality effect is not measured, with the authors' own caution that 'throughput gains do not necessarily improve time-to-score'; prime-rl 0.10 (W44 L24): 'Timed-out rollouts are now their own outcome: scored in evals, and kept out of training batches' with no measurement; DeepSeek-V4.1-Flash (W44 L21) names a length-distribution bias at the short end early in training and fixes it by discarding short samples, so the field's stated knowledge is about the short end; the card states for single-turn code that 'Hard rejection at every threshold we tried lost to no rejection' (App. D) on pass rate and reports no length readout. No fetched source states what the abort rule does to the trained policy's episode length; W44 pressure point 10 recorded the drift question as unposed.
- **If true:** Every partial-rollout and early-termination stack (CoPRIS, prime-rl timeouts, ROLLART aborts, wall-clock caps) owes a completion-rank log and an index-order close with the unfinished kept as censored; the advantage bias $\delta_r$ becomes a reported column; the field's sequential allocators (Reinforce-Ada, C-GRPO, OptPO, CARAT) state their exchangeability assumption; the trained policy's episode length is checked for the censoring drift.
- **If false:** If $|\delta_8| < 0.02$ on both a math set and ALFWorld: completion-order closes are free at the group level despite the length gap, the straggler wait in synchronous RL is removable at no statistical price, and the abort rule's effect on episode length (C-W49-08) is the only remaining question — a citable confirmation for every stack.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: ROLLART's abort rule with its quality effect unmeasured and its own caution about time-to-score; prime-rl's default; DeepSeek's unreported fractions; the card's finding that rejection loses and that FIFO allocates staleness to the hardest samples; W44 pressure point 10 (four source types) with its drift question unposed. Who pays: RL-infrastructure teams setting staleness windows and timeout rules (ROLLART, prime-rl, AReaL, SkyRL), anyone comparing an asynchronous run's episode length with a synchronous one, and benchmark owners who score timed-out episodes as failures in evaluation while training never saw them.
- **Impact ceiling:** **floor**: A two-arm table (length by stratum, success at matched updates, aborted-set composition) on one environment and model, cited by the abort-rule and timeout-rule owners as the first quality reading of the rule. Requires steps 0-2. Judgment 0.5.; **middle**: The drift and its sign are shown on two environments with opposite tail advantages (ALFWorld, where the tail fails, and a tool-math task, where the tail succeeds), and open stacks add a per-rollout fate log and report $c(\ell)$ by length decile beside throughput. Requires a second environment (another GPU-week). Judgment 0.2.; **ceiling**: Asynchronous agentic-RL papers report the length and advantage composition of what they abort, mask or drop, and the episode-length trajectory of the trained policy, as a standard column; the staleness window is set from the measured $c(\ell)$ rather than by hand. Requires the middle result plus adoption by one open stack. Judgment 0.05.
- **Relevance:** L3 direct (asynchronous RL infrastructure and what its defaults do to the workload). L2 direct (what changes when agents are trained over long horizons: here the horizon itself). Systems route (Lloyd / Netravali / Dao): the abort rule is their design space. Narasimhan route: indirect (long-horizon runs are consumers). Industry: open stacks and infra teams. Jacob's edge: the censored-distribution identity and the emulation are numerics and identities; load-bearing. Zero for L1 (no leaderboard reading), L4, L5.
- **Kill probe:** About 150 GPU-h, about $375, 7 days; dead if $|\Delta \ell| < 5\%$ in both strata; dead at step 0 if the aborted set carries no advantage; uninformative at one seed if the length curves cross more than twice.
- **Density and ownership:** W44 pressure point 10 (2026-11-02): P10a (asynchronous AND reinforcement learning AND staleness AND timeout) = 0; P10b (... rollout AND length AND bias) = 1 (VESPO, off-policy stability, no length-fate accounting). This session's role-word query (importance sampling AND staleness AND distribution words AND LLM, 2026-12-06): 6 hits, none on the abort or timeout rule's quality or length effect. Incumbents: ROLLART (the rule, no quality readout), prime-rl 0.10 (the default), DeepSeek-V4.1-Flash (discard-short and mask-stale, no fractions), ReFlow 2610.21640 (replay with a per-length weight not reported), the card (rejection loses on single-turn pass rate; length not read), Kimi K3 partial rollouts (resume rather than abort; the design that avoids the question). Owners who hold the artifact: ROLLART's authors (HKUST / Alibaba Tongyi) and Prime Intellect, who can read the drift off their own…
- **Why now:** ROLLART (2026-07-13) put abort at the centre of a production stack and left quality unmeasured; prime-rl 0.10 (2026-10-19) made drop-and-backfill a default; the card (2026-11-30) supplies the exact-lag emulation that puts the two-arm comparison under a GPU-week.
- **Register, and what it is not:** Measurement on an open stack with a recipe consequence (the staleness window and its overrun rule set from a measured $c(\ell)$). It is not a new scheduler, not a replay or resume design, and not the card's gate study rerun (the treatment is the stack's abort rule on an agentic environment and the readout is behaviour, not pass rate).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Premise numbers fetched by the import agent: CARAT 2612.05757 prints failing traces 2-3x longer than successful ones (reported); CoPRIS 2511.05589 closes in completion order and corrects only the deferred remainder's staleness (abstract); prime-rl 0.10 'Timed-out rollouts are now their own outcome: scored in evals, and kept out of training batches'. Conditioning set: the $G$ members are i.i.d. draws from the policy at its training temperature on a fixed prompt with a deterministic verifier (math) or a seeded environment (ALFWorld), so $(Y_i, L_i)$ are i.i.d. pairs and $\delta_r = \mathbb{E}[\… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: 15 GPU-h generation-only probe with the kill pre-registered at $|\delta_8| < 0.02$; both outcomes informative (a free close or a bias column). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A: the W44 pressure point #10 (four source types) and this month's Q records (ROLLART, prime-rl); Route B: $\delta_r$ as the ruler of a completion-order close. Pre-registered surprise: expected $\delta_8 \ge 0.10$ (judgment 0.55) against the allocators' exchangeability assumption; belief-changing either way. |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Consumers: every async or partial-rollout stack's close rule (verl, AReaL, prime-rl, ROLLART, CoPRIS), the sequential-allocation recipe authors (an exchangeability clause), the definitive spec's control. Community-wide if the bias is real (every stack logs completion rank). |
| G4 | mechanism and consequence | Mechanism: selection by finishing time is selection by length, and length is correlated with outcome, so the kept members are an outcome-biased sample and their mean is not the pass rate. Consequence: close in rollout-index order and keep the unfinished as censored (the field's fix), at a computable saving share. |
| G5 | durability; lab-adjacent | Durable (an identity about censoring, independent of model); lab-adjacent (systems labs publish rollout-engine measurements). |
| G6 | ownership, density, race window; position clause | Open until the kill search: Reinforce-Ada 2510.04996, C-GRPO 2611.05591, OptPO 2512.02882 (prompt-level sequential stopping), CARAT (optional-stopping term), CoPRIS (completion-order close) are the occupants of the parts; the import's density on completion-order and censoring words returned 3 hits, 0 on target. Race risk: CARAT's authors. |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W49-08 | What the abort rule teaches: the episode-length drift an asynchronous agentic-RL stack induces by aborting the trajecto… | About 150 GPU-h, about $375, 7 days; dead if $|\Delta \ell| < 5\%$ in both strata; dead at step 0 if the aborted set carries no advantage; uninformative at one seed if the length curves cross more than twice. | proposed | — |

Also under this claim (no scorecard yet): import:2026-W49-S11xF3 (about 15 GPU-h, $45, 5 d, generation only: $G = 16$ rollouts per prompt on a DAPO-difficulty math set with Qwen2.5-7B-Instruct and on 2…

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **import:2026-W49-S11xF3** (Sunday run), or run `/kill import:2026-W49-S11xF3` in a session.
2. If it survives: `/redteam import:2026-W49-S11xF3`, then the probe as pre-registered — —
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-06 — claim open: born W49 claims stage (bottom-up, from the S11xF3 import with C-W49-08): completion-order closes as outcome selection; concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 12; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-05`, version 2)
- probe `C-W49-08`: `data/candidates/2026-W49.jsonl`
