# In selection loops that promote an edited artifact on a few rollouts (harness self-editing, prompt optimisation) the noise that fools selection sits in the edit and the sampler's draw, not in the evaluation set: on Polyglot's held-out split two edits of one harness by one model differ more in held-out reward than two evaluations of one edit.

`CL-W49-01` · lane **L1** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 2B (the split, its estimators and its ordering are 2611.23068's method section and Table 6; the candidate-level form and n-curve are 2610.09239; the dice term is 2611.23068 sec. 5.3 and 2512.21326); Gate 0 on the headline's quantifier; Gate 4 on the if_true recipe. Next action: see First steps.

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
| C-W49-01 | The editor is the noise: splitting a self-editing loop's reward variance into the edit term and the evaluation term | 130 GPU-h, about $330, 9 days; dead if $\hat\lambda \leq 1$ with failed edits included, or if fewer than 8 of 10 edits run. | killed | killed ([record](../../../data/reports/2026-W49-kill-CL-W49-01.md)) |
| C-W49-16 | Dice or deck: how much of a prompt optimizer's selected gain is the sampler's draw, measured by scoring the winner in a… | 25-40 GPU-h, about $100, 5 days; dead if $s < 0.5$ on both tasks (pooled over seeds) or the gain is under 1 point on both. | killed | killed ([record](../../../data/reports/2026-W49-kill-CL-W49-01.md)) |
| C-W49-02 | Starved controls: how many released self-improvement loops measure their gain against an editor that was not told where… | $0, 2 days once five repositories are named; dead if $S < 0.5$. | parked | parked ([record](../../../data/reports/2026-W49-kill-CL-W49-01.md)) |

## Kill search

### Concept level (CL-W49-01) — killed (2026-12-06)
The claim's instrument is the method section of the paper it cites as the field's assumption: 2611.23068 writes the law-of-total-variance split of a measured score into evaluation noise $\sigma^2$ and run-to-run (artifact) variance $\tau^2$, gives both estimators, prints $\tau/\sigma$ for 117 configurations (three harness evolvers among seven methods, 1,030 evolution runs) and states the ordering the claim pre-registers as its surprise, measured the other way: '$\sigma^2$ ... is the larger component on three of the four benchmarks'; counted this session, $\tau > \sigma$ in 38 of 117 cells, 12 of 33 harness cells and 0 of 8 Terminal-Bench harness cells. At the prompt-optimiser site 2610.09239's Gaussian selection model is the candidate-level split (proposal spread $s$ of 7-8 points per setting against error $v/n$), with the heritability 0.01-0.51 at $n = 16$ and the curse falling from 13…
Full record: [`data/reports/2026-W49-kill-CL-W49-01.md`](../../../data/reports/2026-W49-kill-CL-W49-01.md).
**Occupied by:** 2611.23068 (the identity, both estimators, Table 6 with 117 cells, App. D.2's ordering, sec. 5.3's same-validation re-scoring); 2610.09239 (the candidate-level model, proposal spread, heritability and its n-curve); 2512.21326 (prediction noise vs data noise with the ordering); 2610.29121 (the 96-edit x 4-evaluation design on Polyglot, unreported); the recipe: 2612.06167 sec. 3.4, 2612.00629 sec.…
**Why not done before:** It was done: the identity and the run-level table (2611.23068, 2026-11-17), the candidate-level model with the n-curve (2610.09239, 2026-10-07), the no-edit-flip baseline with loop reruns (2611.39847, 2026-11-24), the eval-level split with its ordering (2512.21326, 2025-12-24), and the replicate-edit calibration on Polyglot itself (2610.29121, 2026-10-21, unreported). The single-edit split on a coding harness at n >= 100 is unprinted because the groups holding the data report what their questions need and the decision rule it would inform is already written (2611.23068 App. D.2): the owners have it and the rule is in print, not 'no reason'.
Closest neighbors (one-sentence trick; one-line difference):
- `2611.23068` The Resolution Hypothesis: Agent Evolution's Key Is Identifying Improvements — Evolve each of seven methods eight to sixteen times from the same start, evaluate every end artifact eight to sixteen times, and split the spread of a reported score into evaluation noise and run-to-run variance by the law of total variance. *Difference:* none - occupied: the identity, both estimators, Table 6 (117 cells of tau/sigma), the ordering ('sigma^2 is the larger component on three of the four benchmarks'), tau_t growing from 0 over rounds, and the same-validation re-scoring of GEPA artifacts (the dic…
- `2610.09239` The Winner's Curse in LLM Self-Improvement Loops: Selection Noise, Lock-in, and Acceptanc… — Model keep-if-better as selecting the maximum of K candidates whose true effects have a proposal spread s and whose measurement errors split into a shared and an idiosyncratic part, estimate both from item vectors, and predict the overstatement as (1 - h^2) t… *Difference:* none for the candidate-level split at the prompt-optimiser site - occupied, with the n-dependence the headline lacks (heritability 0.01-0.51 at n = 16); the task model decodes greedily so the dice term is absent by design and named as its limitation; instruct…
- `2611.39847` Where Self-Evolving Memory Systems Lose Their Gains: Failure Modes of the Evolution Loop — Evaluate each loop's selected version three more times and rerun each loop four times from the same root, then decompose every step's change into repairs, regressions and no-edit flips. *Difference:* both terms measured on memory loops (Table 1: 2 sigma of re-evaluation 1.4-5.3 points against rerun SD 0.5-1.6 on development); remedy 'evaluate each revision more than once'; LLM judge and F1, not a verifier; no per-edit split
- `2512.21326` Measuring all the noises of LLM Evals — Define prediction noise (fresh answers to the same question) and data noise (sampling questions) by the law of total variance and measure both over millions of question-level predictions. *Difference:* the dice/deck split of C-W49-16 for evaluations in general, with the ordering 'paired prediction noise typically exceeds paired data noise'; no optimiser, no winner
- `2612.06167` Waiting for Godel: Do Self-Improving Agents Improve at Improving? — Let the self-edited agent and its parent each edit a fresh copy of the same target under equal budget and logs; the children's held-out difference is the gain in editing ability. *Difference:* the premise holder and the if_true recipe: three independent edits per target 'rather than relying on a single, potentially noisy comparison'; no evaluation replicate, so its standard errors hold both terms unsplit
*Search degraded:* s2 (skipped); conference exports not built; Q5 and Q7 query defects (generic 'gauge'; quoted compounds in conjunction); gh repos/<owner>/<repo>/issues endpoint 403 for gepa-ai/gepa (issue #139 body unread; the task needs that repository granted); arxiv.org/html 404 for 2612.06134 and 2603.19461 (ab…

### C-W49-01 — killed (2026-12-06)
Its quantity is 2611.23068's tau^2/sigma^2 at the single-edit level, with the ordering measured against it on the nearest cells (0 of 8 Terminal-Bench harness cells) and the decision rule it would feed already printed (App. D.2); the $0 step 0 on the DGM archive finds no replicate rewards and a break-rate edit term.
Full record: [`data/reports/2026-W49-kill-CL-W49-01.md`](../../../data/reports/2026-W49-kill-CL-W49-01.md).

### C-W49-16 — killed (2026-12-06)
The dice term at fixed validation examples is 2611.23068 sec. 5.3's re-scoring of GEPA artifacts (in-loop 6.9-9.0 pp vs re-evaluated +0.4 to -3.2 pp: s about 1 at one rollout), the deck term at temperature 0 is 2610.09239's (13-20 points at n = 16, re-scoring moves 0.7: s about 0.05), the general ordering is 2512.21326's, and the share is a function of temperature and n (Gate 0).
Full record: [`data/reports/2026-W49-kill-CL-W49-01.md`](../../../data/reports/2026-W49-kill-CL-W49-01.md).

### C-W49-02 — parked (2026-12-06)
Not about the variance split; does not die with the claim. Re-attach as its own parked census; the DGM release carries the fixed-editor control arm (polyglot_dgm_noselfimprove, 81 children, the ADAS replica) the record said was not visible - one of the five named loops the reopen trigger needs.
Full record: [`data/reports/2026-W49-kill-CL-W49-01.md`](../../../data/reports/2026-W49-kill-CL-W49-01.md).

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Read the kill section; the claim is closed unless a new probe or a new enabling piece re-opens it (write that in your section).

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
- 2026-12-06 — claim killed: concept-level kill search (data/reports/2026-W49-kill-CL-W49-01.md): killed — 2026-12-06 kill search (claim level): killed at Gate 2B - the edit/evaluation split is 2611.23068 sec. 3.1/App. B/Table 6 (117 cells, sigma larger on three of four benchmarks, 0 of 8 Terminal-Bench harness cells with tau > sigma) and 2610.09239's heritability with its n-curve; dice term measured in 2611.23068 sec. 5.3 a…
- 2026-12-06 — C-W49-01 killed: W49 concept-level kill search of CL-W49-01: probe verdict killed. Its quantity is 2611.23068's tau^2/sigma^2 at the single-edit level, with the ordering measured against it on the nearest cells (0 of 8 Terminal-Bench harness cells) and the decision rule it would feed already printed (App. D.2); the $0 step 0 on the DGM archive finds no replicate rewards and a break-rate edit term.
- 2026-12-06 — C-W49-16 killed: W49 concept-level kill search of CL-W49-01: probe verdict killed. The dice term at fixed validation examples is 2611.23068 sec. 5.3's re-scoring of GEPA artifacts (in-loop 6.9-9.0 pp vs re-evaluated +0.4 to -3.2 pp: s about 1 at one rollout), the deck term at temperature 0 is 2610.09239's (13-20 points at n = 16, re-scoring moves 0.7: s about 0.05), the general ordering is 2512.21326's, and the s…
- 2026-12-06 — C-W49-02 parked: W49 mutate from card 2612.06167, operators 4, 5; from information_asymmetry (5) (the prompt as a hidden editor) and limitations_as_complaints[1]; parked at birth: no released loop with a control arm enumerated this session beyond DGM (README fetched, no control arm visible) and Hyperagents (not opened); reopen trigger: the claims stage names at least five released loops whose repositories hold a…
- 2026-12-06 — C-W49-02 parked: W49 claims stage: attached to CL-W49-01
- 2026-12-06 — C-W49-02 parked: W49 concept-level kill search of CL-W49-01: probe verdict parked. Not about the variance split; does not die with the claim. Re-attach as its own parked census; the DGM release carries the fixed-editor control arm (polyglot_dgm_noselfimprove, 81 children, the ADAS replica) the record said was not visible - one of the five named loops the reopen trigger needs.

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-01`, version 3)
- probe `C-W49-01`: `data/candidates/2026-W49.jsonl`; kill record `data/reports/2026-W49-kill-CL-W49-01.md`
- probe `C-W49-16`: `data/candidates/2026-W49.jsonl`; kill record `data/reports/2026-W49-kill-CL-W49-01.md`
- probe `C-W49-02`: `data/candidates/2026-W49.jsonl`; kill record `data/reports/2026-W49-kill-CL-W49-01.md`
