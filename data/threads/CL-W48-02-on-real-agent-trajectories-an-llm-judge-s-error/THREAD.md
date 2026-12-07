# On real agent trajectories an LLM judge's error is indexed by the agent, not by the trajectory: one shared judge calibration cannot be repaired by logging covariates, and the judge that agrees most with the expert labels is not the judge that orders the agents right.

`CL-W48-02` · lane **L1** · status **killed** · rank None · position solo · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 6 (occupied: 2609.34198 for the agent-indexed residual and the transport failure; 2608.11434 for the accuracy-versus-ordering kill; 2609.07785 for the covariate-conditional repair) and Gate 2B (the field's stated position is the claim's content); Gate 4 fails behind them (if_true equals the seed's recommended fix and 2609.34198's conclusion; the ordering column already exists in 2608.11434 Table 7). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** On real agent trajectories an LLM judge's error is indexed by the agent, not by the trajectory: one shared judge calibration cannot be repaired by logging covariates, and the judge that agrees most with the expert labels is not the judge that orders the agents right.
- **Current belief (the field's):** 2611.30742 (card, full text) sec. 3: 'We assume throughout that the judge is blind given (X,Y)'; sec. 9: 'The main results are semi-synthetic; real agent data with live LLM judges is still needed'; sec. 1: a judge's two error rates 'are estimated once on a hand-labeled sample, and every agent's judged success rate is corrected with these two numbers'. 2511.21140 (card neighbour, abstract): one sensitivity and one specificity from a calibration set with a 'claim [of] unbiasedness under test-calibration shift'. 2504.08942 AgentRewardBench (abstract via the arXiv API, 2026-11-29): judges graded by agreement, 'no single LLM excels across all benchmarks'. The judge-bias community lists 'position, verbosity, self-preference, prompt and task-complexity effects' (2611.30742 sec. 2) as effects, never as a share left after conditioning on trajectory covariates.
- **If true:** Leaderboards scored by an LLM judge carry a per-agent audit column with recorded inclusion probabilities instead of one calibration table; judge benchmarks add an ordering column and a slope-over-covariates column beside agreement; boards choose the judge by flatness over the covariates on which their agents differ; the shared-calibration corrections (2511.21140, 2601.05420) are read as rescalings that inherit the judge's order and carry a per-agent bias $B_{aj}$.
- **If false:** If $\psi_j$ sits inside the permutation band for most judges and $\kappa_j$ tracks $J_{0j}$: judge blindness is validated on real agent data for the first time, a board can publish calibration cells once and correct every agent, and per-trajectory agreement is certified as a ranking criterion — a footnote the card's authors and the correction papers cite either way.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: 2504.08942 abstract, 'no single LLM excels across all benchmarks'; 2611.30742 sec. 1, a judge's two error rates 'are estimated once on a hand-labeled sample, and every agent's judged success rate is corrected with these two numbers'; 2605.06939, shared calibration flips the sign of comparisons. Who pays: judge-benchmark builders (AgentRewardBench and successors), every board that picks a judge, the judge-correction authors, and anyone reading a 'best judge' table.
- **Impact ceiling:** **floor**: A 12-judge table of $(J_0, \beta, \Delta, \kappa)$ with the two correlations and the reversal list, cited by the judge-benchmark and judge-correction papers. Requires steps 0-2. Judgment 0.55.; **middle**: A judge benchmark adopts an ordering metric beside agreement, or one board states its judge choice by slope over its agents' covariates. Requires the middle outcome and a maintainer. Judgment 0.25.; **ceiling**: 'Rank agents with a flat judge, not an accurate one' becomes the selection rule for LLM-judged agent leaderboards, and judge benchmarks report slope over trajectory covariates as a headline number. Requires adoption by two judge benchmarks. Judgment 0.1.
- **Relevance:** HAL route: moderate (judge choice for any judged benchmark they add). Narasimhan route: low (verifier benchmarks). Evaluators: direct. Industry: direct (choosing the grader for an internal eval across model versions). Jacob's edge: the rank-inertness identity and the reversal condition are napkin arithmetic; GPU numerics zero.
- **Kill probe:** Steps 0-2: $0, 0 GPU-h, 3 days; dead if Spearman$(J_0, \kappa) \geq 0.6$ and the top-accuracy judge is top-three by $\kappa$; parked if fewer than 12 of 30 pairs are resolved.
- **Density and ownership:** Not searched this session. From the card: 2605.06939 is the nearest (judge quality $J$ and instability $\Delta J$ as diagnostics; one judge at a time, no ordering criterion across judges); 2511.21140 and 2601.05420 own the corrections; 2504.08942 owns the agreement criterion and the data. From the lane's kill records: 2611.04090 (judge swap reorders nine systems; no accuracy or slope reading), 2608.22432 (judge-by-system interaction by double-centering), 2609.27787 (single-judge reliability ceiling). Owners: the AgentRewardBench authors hold the 12 judges' verdicts and have reported agreement only; 2611.30742's authors hold the slope analysis for three judges. Kill-search role words: judge selection, meta-evaluation of judges, judge agreement, rank correlation with human ranking, length bias, verbosity bias, judge calibration, evaluator validity, AgentRewardBench, web agent judge.
- **Why now:** 2611.30742 (2026-11) made ranking error a slope statement; AgentRewardBench (2025-04) has 12 judges on the same labelled trajectories; nobody has put the two criteria side by side.
- **Register, and what it is not:** Measurement with a selection consequence (which judge a board uses). It is not a new judge, not a bias catalogue, not a correction method, and not the card's audit protocol.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (1,302 trajectories, 4 agents, 5 benchmarks, 12 judges from 2504.08942's abstract; leave-one-agent-out biases +0.097 to -0.186 and sensitivity by length tercile 0.840/0.884/0.876 to 0.182/0.364/0.477 reported in 2611.30742 as a prior analysis, 'not independently rerun'). Conditioning set: expert labels fixed; each judge's verdict one draw at the release's documented settings; $\psi_j$ and $\kappa_j$ are properties of the (judge, agent panel) under those settings, with the permutation band and the paired task bootstrap carrying the finite counts. Judge an… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: both probes $0 (under $200 if re-judging) and under four days; kills written; both outcomes informative (blindness validated on real data, or a per-agent audit column justified). Parked clause written for an unresolvable panel. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): 'judge calibration' made measurable as the agent-indexed residual share $\psi_j$ and the ordering agreement $\kappa_j$, computable from a released triple. Surprise three ways: expected — $\psi_j > 0.5$ for at least 7 of 12 judges and Spearman$(J_0, \kappa) < 0.3$ (judgment 0.55 / 0.5); field assumes — blindness given $(X, Y)$ (2611.30742 sec. 3) and accuracy as the selection criterion (2504.08942); belief-changing — $\psi_j$ inside the null (the cells route works, 0.3) or accuracy predicts ordering (0.3). Flag for the kill search: 2605.06939's $\Delta J$ diagnostic and 2608.2… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: judge-scored agent boards (audit column), judge-benchmark builders (ordering and slope columns), judge-correction authors (2511.21140, 2601.05420, 2605.16354), internal evaluations grading successive model versions with one judge. Proper-shaped; golden only if two judge benchmarks adopt the ordering column. |
| G4 | mechanism and consequence | Mechanism: under one shared calibration the corrected score is affine in the raw judged rate, $\hat\theta^{RG}_{aj} - \hat\theta^{RG}_{bj} = (\hat p_{aj} - \hat p_{bj}) / J_{0j}$, so the correction never reorders and the order is the judge's; the ranking error between two agents is $B_{bj} - B_{aj}$, the covariance of the judge's sensitivity curve with the agents' trajectory shift (card Theorem 1), which is slope times shift, not level — so an accurate judge with a steep slope reverses pairs that a less accurate flat judge orders right; what covariates do not carry is the agent-indexed part.… |
| G5 | durability; lab-adjacent | Durable: the residual share and the ordering column apply to any judge on any agent panel; flag — AgentRewardBench is a 2025 web-agent corpus with four agents, so the numbers are one panel's and the parked clause fires if the panel cannot order the agents (fewer than 12 of 30 pairs resolved). |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the judge-evaluation role words (judge selection, meta-evaluation, judge agreement, rank correlation with human ranking, length bias, verbosity bias, self-preference, judge calibration, transportability, covariate shift, misclassification correction, AgentRewardBench, web agent judge). Known neighbours: 2605.06939 (calibration instability, one judge at a time), 2608.22432 (interaction by double-centering, no covariates), 2609.27787 (judge-by-system variance component), 2611.04090 (judge swap reorders), 2511.21140 and 2601.05420 (the corrections). Owners: 261… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-02 | The most agreeable judge ranks agents worst: judge selection by expert agreement versus by slope over the trajectory, o… | Steps 0-2: $0, 0 GPU-h, 3 days; dead if Spearman$(J_0, \kappa) \geq 0.6$ and the top-accuracy judge is top-three by $\kappa$; parked if fewer than 12 of 30 pairs are resolved. | killed | — |
| C-W48-01 | Does the judge's error run through the trajectory? The agent-indexed residual of LLM-judge sensitivity after conditioni… | Steps 0-2: $0 (under $200 if re-judging), 0 GPU-h, 4 days; dead if $\psi_j$ is inside the null band for at least 8 of 12 judges and the cell route corrects every agent within 0.03; dead at step 0 without verdicts or trajectories. | killed | — |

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): two probes from card 2611.30742, the blindness assumption and the reversal condition on the one public judge-agent-expert triple; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-02.md): killed — gate Gate 6 (occupied: 2609.34198 for the agent-indexed residual and the transport failure; 2608.11434 for the accuracy-versus-ordering kill; 2609.07785 for the covariate-conditional repair) and Gate 2B (t; The claim's first half (an LLM judge's error on agent trajectories is indexed by the agent after conditioning on l…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-02 killed: W48 concept-level kill search of CL-W48-02: probe verdict killed. Parked clause fires (11 of 25 cells resolved, not 12 of 30; Llama absent from VisualWebArena, GPT-4o shares no VisualWebArena task); kappa has eleven levels with seven evaluators tied at 1.0; Spearman(J0, kappa) = 0.13, Spearman(-beta, kappa) = -0.15 (wrong sign); the informative version of the table (30 judges x 24 agents, rho_s =…
- 2026-11-29 — C-W48-01 killed: W48 concept-level kill search of CL-W48-02: probe verdict killed. Design (leave-one-agent-out covariate prediction, agent-indexed remainder, within-cell permutation null, transport vs per-agent audit) is 2609.34198 sec. 4.4-4.5 and 5.1 on the same 15 evaluators with the task as the cell; run here with the probe's own cells the residual is inside the band for 13 of 15 evaluators (14-15 after Holm)…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-02`, version 3)
- probe `C-W48-02`: `data/candidates/2026-W48.jsonl`
- probe `C-W48-01`: `data/candidates/2026-W48.jsonl`
