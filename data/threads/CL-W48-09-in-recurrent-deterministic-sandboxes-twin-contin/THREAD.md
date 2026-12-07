# In recurrent deterministic sandboxes twin continuations under the same sampling noise re-synchronise instead of diverging, so same-noise replay at a matched budget resolves early-step credit where the independent replay every published critic audit uses reads chance.

`CL-W48-09` · lane **L2** · status **open** · rank 7 · position both · refreshed 2026-12-06

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** In recurrent deterministic sandboxes twin continuations under the same sampling noise re-synchronise instead of diverging, so same-noise replay at a matched budget resolves early-step credit where the independent replay every published critic audit uses reads chance.
- **Current belief (the field's):** TWICE 2610.31544, Limitations (CL-W44-J01 kill record): 'The gain depends on the twin correlation, which is lower at high temperature and for long continuations, where divergence compounds' — decay with no floor, measured only at 0.57 mean on few-turn search; Probe-and-Resume 2610.21088 (abstract): 'At intermediate states, critics rank continuations only modestly better than chance, and environment access improves this little', read as a fact about critics with no reliability of the reference reported by depth; this repo's CL-W43-06 record: 'the ground truth's own resolution (SE ~0.08 per point at K = 32) caps attainable Spearman', read as a property of $K$; card 2611.31499 sec. 7: 'grading the order of an agent's actions will need larger replay budgets or estimates with less noise', and sec. 1: 'Even 256 replays per action ... leave the estimate too noisy to grade the order'.
- **If true:** The early-chance null in the audit register (CWGT, Probe-and-Resume, 2610.17633's judge grades, the S2xF4 and S2xF11 reference arms) is partly the reference's; every executed-replay audit on a deterministic sandbox owes a coupled reference and a split-half reliability column; $K = 8$ independent continuations is retired as a reference at depth; from a lab position the credit horizon becomes a tunable (continuations truncated where $\rho(H)$ reaches its floor).
- **If false:** If $\rho(H) < 0.15$ at every $H \ge 10$ under both key schemes: twins do not re-synchronise, coupling buys under 1.2x at the depths where the audits read chance, and the early-chance verdict is upgraded from 'critics cannot' to 'no reference under 1,000 continuations per state can' — the audit register's early-depth rows are retired as unanswerable rather than negative, and the imports' probes grade late depths only. If the split-half read on 2610.17633's released curves shows the independent reference already reliable early: the resolution premise is wrong and the probe stops at day 0.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** Asked in print: the card, sec. 7 ('grading the order of an agent's actions will need larger replay budgets or estimates with less noise') and sec. 1 ('Even 256 replays per action ... leave the estimate too noisy to grade the order'); TWICE's limitation sentence on long continuations; Probe-and-Resume's early-chance finding and the CL-W43-06 record's resolution cap. Who pays: every group auditing a critic against executed replay (CWGT, 2610.17633, Probe-and-Resume, the two W48 imports), and every training group that buys continuations for step credit (TWICE, VinePPO-style, GiGPO-style anchor methods) and needs to know the horizon within which the purchase resolves anything.
- **Impact ceiling:** **floor**: A table of $\rho(H)$ and the variance ratio by remaining horizon on one sandbox under two key schemes, plus the split-half reliability of 2610.17633's curves by depth: a footnote the audit papers and TWICE's follow-ups cite. Requires step 1 to run. Judgment 0.5.; **middle**: A measurement note: 'twins re-synchronise in recurrent sandboxes, and the early-chance verdict on step critics moves by five or more points under a same-noise reference', replicated on WebShop, with the coupled-reference protocol (same-draw pairs, cross-draw control, split-half column) as the recommended audit standard. Requires the floor and the critic move. Judgment 0.3.; **ceiling**: The audit register adopts coupled references and reliability columns as a reporting rule, the early-depth rows of published audits are re-read, and a training consequence follows from the lab position (credit horizon as a tunable: continuations truncated at the horizon where $\rho(H)$ reaches its floor). Requires adoption by two audit groups or one training group. Judgment 0.15.
- **Relevance:** Narasimhan route (Odysseus, EasyPPO) and any RL group: whether their executed-credit references resolve early steps is a yes/no they can act on. L1 evaluators: a reliability column for any replay-based grade. Industry: anyone buying continuations for critic validation. Jacob's edge: the variance law $\mathrm{Var}(Z) \approx |A|$ under perfect coupling, the $\Theta(\Delta^{-1})$ budget rule and the re-synchronisation reading as a mixing property of a recurrent chain are napkin-checkable; GPU numerics zero; L3, L4, L5: zero.
- **Kill probe:** Step 0 $0 1 day (split-half on released curves); step 1 about 20 GPU-h 2 days ($\rho(H)$, variance ratio); step 2 about 4 GPU-h 1 day (critic re-grade); dead if no floor ($\rho < 0.15$ at $H \ge 10$ under both schemes) or if the critic's early accuracy moves under five points; void if the released reference is already reliable early.
- **Density and ownership:** Not searched this session. What the card and the lane's kill records establish: TWICE 2610.31544 owns keyed-noise twins and the $1-\rho$ law for training credit on search agents (abstract fetched 2026-11-29); Luck Is Not Skill 2609.24144 owns event-keyed environment pairing for GRPO siblings; OSCC 2609.33543 owns coupling certification on tabular games (CL-W44-J01 kill record); the card owns the coupled-versus-independent variance measurement and the split-half instrument on a simulator with no LLM. The audit register (CWGT 2608.19760, 2610.17633, Probe-and-Resume 2610.21088) uses independent continuations throughout and reports no reference reliability by depth. No fetched or recorded paper measures twin correlation by remaining horizon on a long-horizon sandbox or uses a coupled reference to grade a critic. Owners to expect at the kill search: TWICE's authors (their limitation sentenc…
- **Why now:** TWICE 2026-10-22 (the sampler and the law); the card 2026-11-23 (the 934x measurement, the SNR threshold, the split-half instrument, the 'estimates with less noise' sentence); 2610.17633's release 2026-10-13 (the free day-0 read); the W48 imports (2026-11-29) planning K = 8 independent references.
- **Register, and what it is not:** Measurement / ruler (the reference's resolution as a protocol property) with a recipe consequence for audits and a horizon consequence for training. It is not a new credit estimator (TWICE's), not a training run, not the card's benchmark or critic on another environment, and not a claim about which critic is best.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (card: 934 [675, 1416] variance cut over 256 cases, 46.92% negative independent-draw credits turned to none, signal-to-noise 0.6-1.2 at 16 shared draws against a threshold of $\sqrt{2}$; TWICE: 0.57 and 0.36 twin correlation, $\Theta(\Delta^{-2}) \to \Theta(\Delta^{-1})$; Probe-and-Resume: 49-56% pairwise accuracy at 25% depth). Conditioning set: ALFWorld has no environment draw $\xi_t$ (checklist 2026-10-08), so the only randomness is the policy's token sampling at $T_p = 1$; $\rho(H)$ is a property of the (policy, $T_p$, environment, key scheme) protoc… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: 25 GPU-h, under one GPU-week; step 0 at $0 can void the premise before any run; kills written; both outcomes informative (a reference protocol, or the early-depth rows retired as unanswerable). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): the reference's resolution made a measured protocol property ($\rho(H)$, the variance ratio, the split-half column) instead of a property of $K$. Surprise three ways: expected — $\rho(H)$ falls from about 0.6 at $H \le 3$ to a floor of 0.3-0.45 for $H \ge 10$ under TWICE's keys, 0.1-0.2 higher observation-keyed; the first depth third of 2610.17633's increments has a split-half interval covering zero; the critic's 25%-depth accuracy rises five or more points (judgment 0.5 / 0.6 / 0.4); field assumes — decay with no floor (TWICE) and chance as a fact about critics (Probe-and-Re… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: the replay-audit register (CWGT, Probe-and-Resume, 2610.17633, the two W48 imports), training groups buying continuations for step credit (TWICE, VinePPO-style, GiGPO-style anchors), the Narasimhan route (Odysseus, EasyPPO). Proper-shaped; golden only if two audit groups adopt coupled references and reliability columns. |
| G4 | mechanism and consequence | Mechanism: under perfect coupling twins disagree with probability $|A_k|$, so $\mathrm{Var}(Z) \approx |A_k|$ and the budget to resolve a credit of size $\Delta$ falls from $\Theta(\Delta^{-2})$ to $\Theta(\Delta^{-1})$; in a recurrent sandbox (same room, same inventory, same observation text) two twins whose texts diverged reach the same observation at the same turn and, under the same key, emit the same actions again, which puts a floor in $\rho(H)$ — a mixing property of the closed-loop chain; the observation-keyed scheme forces the re-synchronisation and bounds the gain. Consequences per… |
| G5 | durability; lab-adjacent | Durable: the coupled-reference protocol applies to any deterministic sandbox and any critic; the floor's value is one environment's. Lab-contested lane: the solo position is the measurement; the horizon-as-tunable training consequence needs a lab. |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words (twin, coupled rollouts, common random numbers, keyed noise, counterfactual branching, continuation pass rate, critic access, intermediate states, test-time search, resolution, reliability of Monte Carlo value, split-half, re-synchronisation, coupling from the past). Occupants: TWICE (the sampler and the law on few-turn search), Luck Is Not Skill 2609.24144 (environment-noise pairing for GRPO siblings), OSCC 2609.33543 (coupling certification on tabular games), the card (the measurement on a simulator with no LLM), CWGT / Probe-and-Resume / 26… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-09 | Same noise at depth: the coupled executed-credit reference by remaining horizon on a deterministic sandbox, and whether… | Step 0 $0 1 day (split-half on released curves); step 1 about 20 GPU-h 2 days ($\rho(H)$, variance ratio); step 2 about 4 GPU-h 1 day (critic re-grade); dead if no floor ($\rho < 0.15$ at $H \ge 10$ under both schemes) or if the critic's e… | proposed | — |
| C-W49-17 | Re-convergence: how often an edited pipeline's calls coincide again with the base run's after the first changed request… | 12-15 GPU-h, about $40, 4 days; dead if $\kappa < 0.1$ on both pipelines or $\kappa$ carries neither gap. | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W48-09** (Sunday run), or run `/kill C-W48-09` in a session.
2. If it survives: `/redteam C-W48-09`, then the probe as pre-registered — Step 0 $0 1 day (split-half on released curves); step 1 about 20 GPU-h 2 days ($\rho(H)$, variance ratio); step 2 about 4 GPU-h 1 day (critic re-grade); dead if no floor ($\rho < 0.15$ at $H \ge 10$ under both schemes) or if the critic's early accuracy moves under five points; void if the released reference is already reliable early.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:

## Log

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): the coupled reference by remaining horizon, split from the operator's L2 grouping as its own object; concept-level kill search scheduled this run
- 2026-11-29 — claim open: W48 run: concept-level kill search owed (the week's budget of 12 went to the ten higher-ranked new claims and two owed thoughts); re-ranked below every kill-searched claim per checklist 2026-11-15 until it runs; no probe is designed before it (rule 17)
- 2026-11-29 — claim open: W48 re-rank after the kill searches: rank -> 7 (open claims only; kill-searched claims above the four W48 claims owing their search, checklist 2026-11-15)
- 2026-12-06 — claim open: claims (W49): C-W49-17 attached as a second-site probe (Copula's numbered reuse of stochastic call outputs in DSPy pipelines: after a query edit at least a tenth of downstream reads re-converge on the base run's samples; 12-15 GPU-h, $40, 4 d; the ledger-measured re-synchronisation of twin runs through coarse nodes, the same mechanism as keyed twin continuations); concept-level kill search owed s…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-09`, version 5)
- probe `C-W48-09`: `data/candidates/2026-W48.jsonl`
- probe `C-W49-17`: `data/candidates/2026-W49.jsonl`
