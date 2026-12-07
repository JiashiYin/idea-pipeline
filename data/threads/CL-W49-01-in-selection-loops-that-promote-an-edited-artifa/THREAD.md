# In selection loops that promote an edited artifact on a few rollouts (harness self-editing, prompt optimisation) the noise that fools selection sits in the edit and the sampler's draw, not in the evaluation set: on Polyglot's held-out split two edits of one harness by one model differ more in held-out reward than two evaluations of one edit.

`CL-W49-01` · lane **L1** · status **open** · rank 13 · position both · refreshed 2026-12-06

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** In selection loops that promote an edited artifact on a few rollouts (harness self-editing, prompt optimisation) the noise that fools selection sits in the edit and the sampler's draw, not in the evaluation set: on Polyglot's held-out split two edits of one harness by one model differ more in held-out reward than two evaluations of one edit.
- **Current belief (the field's):** That the evaluation is the noise. 2611.23068 (fetched in the W48 kill search of CL-W48-06): 'agent evolution stalls not because methods fail to propose better artifacts, but because noisy evaluations cannot reliably identify them'; 'We define the resolution of an evaluation pipeline as the smallest true improvement it can reliably distinguish from noise'; its remedy is '$16\times$ rollout validation'. 2611.39968 (abstract fetched 2026-12-06): 'reported improvements often overlook generalization, inference costs, and evaluation noise'. 2612.04773 (abstract fetched 2026-12-06): 'exploratory retests pointed to possible evaluation noise'. The card names both terms and splits neither: 'As both editing and evaluation can be stochastic' (sec. 3.2). || Second site (prompt optimisers), C-W49-16's quoted position: The nearest community states selection noise without a split: 'agent evolution stalls not because methods fail to propose better artifacts, but because noisy evaluations cannot reliably identify them' and 'published rankings often rest on luck' (2611.23068, abstract); BudgetAPO treats the noise as a per-task property to size the evaluation slice by ('compare candidates on fixed-size minibatches, regardless of each task's noise', 2610.05671, abstract). The card paper states the rule without measuring it ('winners are scored in a new group', Table 2) and measured the collapse of a request-keyed cache on votes (agreement 0.777 to 1.000, sec. 2.2), not on an optimizer's promotion. No source read this session attributes the promoted candidate's optimism to the draw rather than to the examples.
- **If true:** The Resolution Hypothesis's remedy (more validation rollouts per candidate) buys nothing where the edit is the larger term; self-improvement loops report replicate edits and re-score winners in a fresh draw group (Copula's rule) instead of multiplying validation; benchmark papers on self-improvement (Gödel 2612.06167, SealedLoop, StageGate-RSI) owe an edit-replicate column; prompt-optimiser papers owe a re-scored validation gain.
- **If false:** If the evaluation is the larger term (C-W49-01's $\hat\lambda \le 1$) and the draw share $s < 0.5$ (C-W49-16): 2611.23068's location of the noise stands with a number, the field's remedy is right, and the footnote is the paired/unpaired variance split on one loop — a calibration of the resolution ruler.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: 2611.23068's two findings (selection no better than random; rankings rest on luck) and its call for 'making true improvements detectable'; 2610.05671's noise-sized slices; the card's unmeasured new-group rule and its Table 11 correlation of 0.31/0.30 between candidate and competitor under sharing. Who pays: optimizer authors (GEPA, DSPy, ProTeGi), teams running self-improving loops over prompts, skills and memories, anyone promoting a prompt by its validation score.
- **Impact ceiling:** **floor**: A two-task, four-seed table of the split for GEPA, cited by the card's authors and the resolution line. Requires steps 0-1. Judgment 0.5.; **middle**: Optimizers add a fresh-draw re-score before promotion and report draw-averaged validation scores; DSPy documents that its default cache fixes the draw. Requires $s \geq 0.5$ on both tasks and one more optimizer. Judgment 0.2.; **ceiling**: Evaluation protocols for self-improving agents report a draw budget and an example budget separately, and the resolution literature adopts the split. Judgment 0.05.
- **Relevance:** L1 (attribution of variance, resolution of comparisons): direct. L4 (self-written artifacts' evaluation): indirect. L3: indirect, through the card's closure pricing of the re-score. Narasimhan route (self-evolving interest): indirect. Industry: direct for prompt-optimization products. Jacob's edge: the identity and the operations-research import, moderate; no GPU or numerics content. Zero for L2 and L5.
- **Kill probe:** 25-40 GPU-h, about $100, 5 days; dead if $s < 0.5$ on both tasks (pooled over seeds) or the gain is under 1 point on both.
- **Density and ownership:** This session's role-word query (common random numbers / shared randomness / coupled sampling / variance reduction / paired comparison with LLM and agent or prompt optimization or evaluation): 131 all time, 60 fetched in the 12-month window, 5 on target (2610.05671 BudgetAPO, 2609.36043 SAGE, 2608.06362 AV-AIVAT, 2606.07726 SySRs, 2607.14604), none measuring a promoted candidate's draw-versus-example optimism. Nearest and youngest: 2611.23068 (2026-11-17), whose authors hold the logs of over 10M calls and could read the split from them if their runs were not cached; its data release was not checked this session. The optimizer's owners (GEPA, DSPy) and the card's authors (the rule) are the incumbents. Kill-search role words: winner's curse, selection bias, optimistic bias, sample average approximation, regression to the mean, validation overfitting, re-evaluation, racing, successive halvi…
- **Why now:** Copula's released new-group rule and GEPA adapter (2026-12-01); 2611.23068 (2026-11-17) posed the unsplit problem; DSPy's rollout_id makes the redraw a one-line change.
- **Register, and what it is not:** Measurement with a recipe consequence (a re-score step before promotion).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Premise numbers fetched by the mutate agents: Gödel sec. 3.2 ('individual comparisons measure realised advantage'; 3 edits per editor per target; 6 h wall-clock matching, no token limit); StageGate-RSI 2612.06134 '14%-15% per-sample trajectory flip rate'; Copula sec. 3.3 'winners are scored in a new group' with no number; 2611.23068 '16x rollout validation'. Conditioning set: edits and evaluations are both draws of the editor model and the policy at their shipped temperatures (DGM: unstated — to be read from the release before step 1); the variance split is a property of (editor, harness, pol… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: C-W49-16 at 25-40 GPU-h and C-W49-01 at 130 GPU-h, both under a GPU-week; kills pre-registered on $\hat\lambda$ and $s$; both outcomes informative (a calibration of the resolution ruler either way). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): the edit/evaluation/draw variance split of a selection loop, identifiable from paired replicates; pre-registered surprise: expected $\hat\lambda > 1$ and $s \ge 0.5$ (judgment 0.6 / 0.4), field assumes the evaluation is the noise (2611.23068), belief-changing either way (remedy changes from validation rollouts to replicate edits and fresh-group re-scoring). Route A partial: the W49 pressure review's #2 and the acceptor community's own text. |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Consumers: self-improvement loop authors (report replicate edits), prompt-optimiser builders (DSPy/GEPA default cache=True hides the draw: re-score in a new group), evaluators of RSI claims (an edit-replicate column); one community (self-improvement) must change, prompt optimisers a second — proper-level breadth. |
| G4 | mechanism and consequence | Mechanism: an edit is a sample from the editor model over a large artifact space, an evaluation a Bernoulli mean over a fixed split; the editor's spread grows with artifact size while the evaluation's shrinks with split size. Consequence: replicate the edit, not the evaluation. |
| G5 | durability; lab-adjacent | Durable: a ruler for any selection loop; survives model generations. Lab-adjacent: labs run such loops but do not publish the split. |
| G6 | ownership, density, race window; position clause | Open until the kill search: the Resolution Hypothesis (2611.23068, 2026-11-17), 2612.04773 (fixed-driver controls, 2026-12-03), 2611.39968 and the Copula rule are the nearest; density on 'selection noise / winner's curse / replicate edits / evaluation noise' owed with the acceptor community's role words. Race: the lane publishes about one self-improvement-measurement paper a week. |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W49-01 | The editor is the noise: splitting a self-editing loop's reward variance into the edit term and the evaluation term | 130 GPU-h, about $330, 9 days; dead if $\hat\lambda \leq 1$ with failed edits included, or if fewer than 8 of 10 edits run. | proposed | — |
| C-W49-16 | Dice or deck: how much of a prompt optimizer's selected gain is the sampler's draw, measured by scoring the winner in a… | 25-40 GPU-h, about $100, 5 days; dead if $s < 0.5$ on both tasks (pooled over seeds) or the gain is under 1 point on both. | proposed | — |
| C-W49-02 | Starved controls: how many released self-improvement loops measure their gain against an editor that was not told where… | $0, 2 days once five repositories are named; dead if $S < 0.5$. | parked | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W49-16** (Sunday run), or run `/kill C-W49-16` in a session.
2. If it survives: `/redteam C-W49-16`, then the probe as pre-registered — 25-40 GPU-h, about $100, 5 days; dead if $s < 0.5$ on both tasks (pooled over seeds) or the gain is under 1 point on both.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- C-W49-02 is parked — $0, 2 days once five repositories are named; dead if $S < 0.5$.: fund it, or leave it parked?

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-06 — claim open: born W49 claims stage (bottom-up): cards 2612.06167 and 2612.00629 — the noise decomposition of a selection loop, the Resolution Hypothesis's remedy as the belief at stake; concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 13; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)
- 2026-12-06 — C-W49-02 parked: W49 mutate from card 2612.06167, operators 4, 5; from information_asymmetry (5) (the prompt as a hidden editor) and limitations_as_complaints[1]; parked at birth: no released loop with a control arm enumerated this session beyond DGM (README fetched, no control arm visible) and Hyperagents (not opened); reopen trigger: the claims stage names at least five released loops whose repositories hold a…
- 2026-12-06 — C-W49-02 parked: W49 claims stage: attached to CL-W49-01

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-01`, version 2)
- probe `C-W49-01`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-16`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-02`: `data/candidates/2026-W49.jsonl`
