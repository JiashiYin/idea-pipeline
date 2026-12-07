# Token-level importance sampling corrects the token and not the history, and at agentic horizons the history shift is where staleness costs: with kernels aligned, lag 32 trails lag 2 at matched updates by at least 3 points of training reward, at a per-episode divergence of 5 to 20 nats.

`CL-W49-04` · lane **L2** · status **open** · rank 17 · position both · refreshed 2026-12-06

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** Token-level importance sampling corrects the token and not the history, and at agentic horizons the history shift is where staleness costs: with kernels aligned, lag 32 trails lag 2 at matched updates by at least 3 points of training reward, at a per-episode divergence of 5 to 20 nats.
- **Current belief (the field's):** REINFORCE Zero (README and PDF, fetched 2026-12-06): 'ordinary importance sampling corrects weight lag' and 'REINFORCE Zero sustains learning at policy lag 64 for 6,000 updates with Qwen3-4B in non-thinking mode and Python tools', with 'Token-level IS reweights conditional actions under the fixed rollout-history distribution' stated as the design and no matched-update control on that task. The theory side predicts a cost without a number: 2512.01374 (fetched abstract) 'this surrogate becomes increasingly valid only when both the training-inference discrepancy and policy staleness are minimized'; MinPRO 2601.22718 (fetched abstract) 'Token-level weighting does not explicitly correct for this prefix distribution shift', measured as 'unstable training dynamics ... under large policy lag' on math with standard kernels. The card (sec. 6) states the extrapolation as open: 'a system with far more actors per learner would go beyond them, and there a threshold might earn its keep.'
- **If true:** 'Lag N is free with the clipped ratio' is re-read as a nats budget, not a version count: async stacks (REINFORCE Zero, AReaL, verl async, prime-rl) report per-episode divergence beside lag and set the staleness window in nats; the prefix-ratio literature's kernel-mismatch chase is separated from the history-shift cost; the definitive spec C-W49-DEF-L3 gets its first agentic-horizon data point.
- **If false:** If lag 32 is within 1 point of lag 2 at median divergence $\ge 5$ nats: the history shift at full-fine-tuning drift rates is harmless at agentic horizons, the single-turn law does not transport, and the staleness window can be set by throughput alone — a citable negative for every async stack.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: REINFORCE Zero's uncontrolled lag-64 tool run and its sentence that token IS leaves the history distribution fixed; the card's open extrapolation (sec. 6) and its law; MinPRO's prefix-shift sentence; the W49 pressure record on the vLLM post ('long asynchronous runs on the flagship models are listed as next, not done'). Who pays: every stack choosing a staleness setting for agentic RL (AReaL's version cap, prime-rl's async level, REINFORCE Zero's lag 64), the vLLM / NVIDIA / Inferact recipe owners, and the lane's definitive-comparison consumer CL-W44-04 (a tuned asynchronous baseline needs a known lag cost).
- **Impact ceiling:** **floor**: A two-arm table (reward at matched updates, AIME, $\hat D$ in nats) for one small model and one tool task, cited as the missing control of the lag-64 run and as the first agentic point on the card's law. Requires steps 0-2. Judgment 0.55.; **middle**: The cost of lag at agentic horizons is shown to be a function of per-episode nats, not lag count, across two lags and two models; async stacks report $\hat D$ beside their lag setting and the card's dispatch rule gets its first implementation. Requires a second model and a $\tau = 8$ arm (another GPU-week). Judgment 0.2.; **ceiling**: A nats-per-episode staleness budget becomes the reported quantity in asynchronous agentic-RL papers, replacing 'lag k', and 'stable at lag k' claims carry a matched-update control by venue norm. Requires the middle result plus adoption by one open stack. Judgment 0.05.
- **Relevance:** L2 direct (the definitive-comparison shape the lane allows: an existing recipe at two exact lags, no new estimator). L3 direct (asynchronous RL infrastructure: what a lag setting costs). Narasimhan route: indirect (Odysseus-style long-horizon runs are consumers of a lag budget). Systems route (Lloyd / Netravali / Dao): aligned kernels and lag are their vocabulary. Industry: the recipe owners (NVIDIA / Inferact) and every open stack. Jacob's edge: the identity $D = \sum_t \mathrm{KL}_t$ and the exactness condition at $\tau = 0$ are numerics and identities; load-bearing. Zero for L1, L4, L5.
- **Kill probe:** About 160 GPU-h, about $400, 8 days; dead if the lag-32 arm is within 1 point at median $\hat D \geq 5$ nats; dead at step 0 if the small-model aligned path cannot reach a $k(y)$ floor under 0.1 nats per episode.
- **Density and ownership:** This session's role-word query (importance sampling AND staleness/asynchronous AND state/history/sequence/token-level distribution AND LLM, 2026-12-06): 6 hits, 4 on target (MinPRO 2601.22718 prefix ratio; VESPO 2602.10693 sequence-level weights 'staleness up to 64x' on math and code; SORL 2511.20718 turn-level IS for agents; 2512.01374 formulation at 30B MoE), none measuring the matched-update cost of lag on a tool task with kernels aligned. Incumbents: REINFORCE Zero (recipe, lag-64 run without control), GSPO 2507.18071 (sequence-level ratio, fetched abstract), ReFlow 2610.21640 ('aggressive asynchrony can degrade model quality', replay instead), the card (single-turn law and exact-lag design). Owners who hold the artifact: NVIDIA / Inferact (the lag-64 run and Molt); the reopen test is the issue in step 0. Pre-window precedents: IMPALA 1802.01561 (V-trace truncation; card neighbour),…
- **Why now:** REINFORCE Zero's lag-64 tool run (code 2026-11; post 2026-11-06) and the card's law and design (2026-11-30) landed within a month of each other and contradict each other's extrapolation; MinPRO (2026-01-30) supplies the mechanism sentence.
- **Register, and what it is not:** Measurement: a definitive comparison (one released recipe at two exact lags) with a recipe consequence (a nats budget). It is not a new estimator, not MinPRO-versus-token-IS (that is the lab-position follow-up arm), and not the card's gate study on a new benchmark (no gate, no rejection, one treatment: lag).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Premise numbers fetched by the card and mutate agents: 2612.00091 Table 4 clipped-ratio lags 2/4/8 at 82.2/83.2/81.1 vs 80.8 on-policy, lags 16/32 cost 2.5/7.7 points (reported, MBPP, 1.5B LoRA, $\le 256$ generated tokens); $D$ grows as $L^{0.98}\tau^{1.30}$ (fitted); REINFORCE Zero per-token KL 3.43e-4 at measured lag 10.5 (reported) vs the card's 1.6e-3 at lag 1 (reported) — a 100x per-token drift gap at matched lag that the claim's nats axis absorbs; the lag-64 run's 7-22 nats per episode is a computed extrapolation, flagged. Conditioning set: staleness imposed exactly per sample; kernels… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: 160 GPU-h (just under a GPU-week), $400, 8 d; step 0 at $0 (zero-mismatch check, implied-$D$ arithmetic); kill pre-registered. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A: the W44 pressure point #10 and this month's Q records (ROLLART aborts stale trajectories with the quality effect unmeasured; the vLLM post's lag-64 claim without a control); Route B: divergence in nats as the staleness ruler. Pre-registered surprise: expected a 2-5 point loss at $\hat D$ 5-20 nats (judgment 0.45) against REINFORCE Zero's 'sustains learning at policy lag 64'; belief-changing either way. |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Consumers: every async RL stack's staleness default (verl, AReaL, prime-rl, REINFORCE Zero), the IS-correction recipe authors (MinPRO, VESPO, GSPO), the definitive-comparison spec. One community (async RL infrastructure) must change a default: proper breadth, community-wide if the nats budget is adopted. |
| G4 | mechanism and consequence | Mechanism: token-level IS reweights the conditional action under the stale rollout history; the history itself is never reweighted, and at agentic horizons the history carries most of the divergence. Consequence: set the window in nats; reweight or truncate by history divergence. |
| G5 | durability; lab-adjacent | Durable (a law in nats transports across models); lab-contested in L2's recipe sense but filed as a definitive-comparison tranche (position both; solo probe is the first tranche). |
| G6 | ownership, density, race window; position clause | Open until the kill search: MinPRO 2601.22718 names the mechanism without the agentic number; REINFORCE Zero has no control; ENTR 2607.22186 and VCPO 2602.17616 (from the definitive spec) are the nearest comparisons, system-set staleness only. Race: 1.9 papers/week in the lane (spec's count). |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W49-07 | Lag 64 without a control: what the uncorrected history shift costs the aligned-kernel token-IS recipe at agentic horizo… | About 160 GPU-h, about $400, 8 days; dead if the lag-32 arm is within 1 point at median $\hat D \geq 5$ nats; dead at step 0 if the small-model aligned path cannot reach a $k(y)$ floor under 0.1 nats per episode. | proposed | — |
| C-W49-08 | What the abort rule teaches: the episode-length drift an asynchronous agentic-RL stack induces by aborting the trajecto… | About 150 GPU-h, about $375, 7 days; dead if $|\Delta \ell| < 5\%$ in both strata; dead at step 0 if the aborted set carries no advantage; uninformative at one seed if the length curves cross more than twice. | proposed | — |
| C-W49-DEF-L3 | Lag at matched updates: the definitive comparison of staleness corrections for asynchronous agentic RL under an imposed… | {'design': "C-W49-07 as filed, the spec's smallest cell: the aligned-kernel unclipped token-IS recipe at exact lags 2 and 32 on the tool-math environment (Qwen3-1.7B, Python tool, 2,000-problem DAPO-Math subset, at most 8 tool turns, 8K ge… | parked | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W49-07** (Sunday run), or run `/kill C-W49-07` in a session.
2. If it survives: `/redteam C-W49-07`, then the probe as pre-registered — About 160 GPU-h, about $400, 8 days; dead if the lag-32 arm is within 1 point at median $\hat D \geq 5$ nats; dead at step 0 if the small-model aligned path cannot reach a $k(y)$ floor under 0.1 nats per episode.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- C-W49-DEF-L3 is parked — lab compute of >= 24000 GPU-hours and a shared harness (one verl-based stack with aligned rollout and trainer kernels, the exact-lag delay buffer, and the recipes as plug-in weight and keep rules on…: fund it, or leave it parked?

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-06 — claim open: born W49 claims stage (bottom-up): card 2612.00091 carried to the agentic horizon; concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 17; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)
- 2026-12-06 — C-W49-DEF-L3 parked: W49 stage 9 part 2, lane L3 (with L2): six arXiv API calls (one id_list, five searches, 10 s apart), 146 unique hits, 115 in window, 38 recipes listed with fetched tricks; experimental sections of 2607.22186, 2602.17616 and 2612.02058 read from arxiv.org/html, the card's from its W49 card; the vLLM post of 2026-11-06 fetched for REINFORCE Zero; no definitive comparison exists (the two closest nam…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-04`, version 2)
- probe `C-W49-07`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-08`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-DEF-L3`: `data/candidates/2026-W49.jsonl`
