# A video world model's false failures on twinned real-robot successes are mostly bad draws, not a missing capability: re-sampling the same trial under new generator noise renders the success within four more rollouts for at least 40% of them beyond the judge's own flip rate.

`CL-W51-04` · lane **L1** · status **killed** · rank 13 · position solo · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 2B (StressDream 2606.00267 ran the claim's measurement on the claim's model family: Ctrl-World open-loop replay, nominal vs best-of-20, human labels; Fig. 21), with Gate 1/Gate 0 as written (under TwinTrial's own S6 judge rates a purely systematic world scores F_noise = 0.36-0.42, inside the claim's 'holds' cell, and the pair guard admits both worlds) and Gate 6 (the owners' afternoon: S9 names u_seed and 'regenerate with new sampling noise' as unrun extensions). Next action: see First steps.

## The claim

- **Headline:** A video world model's false failures on twinned real-robot successes are mostly bad draws, not a missing capability: re-sampling the same trial under new generator noise renders the success within four more rollouts for at least 40% of them beyond the judge's own flip rate.
- **Current belief (the field's):** That the error is a property of the video, not of the draw: TwinTrial sec. 4.2, 'these errors are rarely degraded videos ... Instead, the typical one is a clean, plausible video in which the success simply does not happen' and 'rendering contact-induced changes of object state, rather than image quality, is what limits these evaluators'; sec. 5, 'The missing successes point to contact-induced changes of object state as the next target'; the protocol generates 'one rollout per trial and setting' (sec. 4.1) and lists the $K$-seed signal only as a trust signal that 'isolates the world model in open loop but multiplies the cost by $K$' (S9). The stochasticity the paper models is the robot's: 'because policy and world are stochastic, even a perfect world model would not reproduce every verdict. We therefore take the agreement between repeated real trials as the ceiling' (sec. 3.3), with no proxy-side repeat. The other side, from the steering community: StressDream (2606.00267, abstract fetched 2026-12-20), 'WMs can model distributions over futures, policy evaluation and improvement typically rely on nominal imaginations, which can miss high-impact outcomes of robot actions unless prohibitively many samples are drawn' (a distribution, but no measurement of verdict repeatability). No fetched paper reports the test-retest of a world-model verdict (density below).
- **If true:** If true: If the mixed-or-noisy cell holds: 'the world model fails to render the success' becomes 'the world model renders it with probability $\pi$ set too low', the estimand of a world-model evaluation becomes the re-sampled $\hat\pi$ rather than one thresholded draw, every world-model evaluator reports its own test-retest beside the real-repeat ceiling and the attenuation bound replaces the '52% against 71%' sentence, and builders (Ctrl-World, DreamDojo, GigaWorld-1, Ego-100k) target the sampler's calibration (outcome-balanced post-training, guidance on the action condition) before contact architecture. If systematic: the first measured world-model test-retest, the attenuation identity then locates the deficit in the mean, TwinTrial's contact target stands with a number, and $K > 1$ is shown to be wasted compute. If a coin: verdict-level world-model evaluation is shown to be impossible for this model at any budget, which is the stronger version of the paper's 'a correct policy ranking says little about trust on a task, let alone on a trial'.
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-04's killing_experiment.kills_if; expected result on record: Judgment 0.45 that $F_{\mathrm{noise}} - F_{\mathrm{judge}}$ lies in 0.35-0.60 (the mixed world: a third of real successes rendered in no draw, a third in some, a third in most) with $T_s$ 0.70-0.80 and $\mathrm{ICC}_s$ 0.30-0.50 for Ctrl-World in open loop, i.e. the world model repeats itself about as well as TwinTrial's robot repeats itself (71.4%); 0.30 that it is at or below 0.15 (systematic: $T_s \ge 0.90$, $\mathrm{ICC}_s \ge 0.7$); 0.25 in between. For the guard, 0.55 that $a_{\mathrm{pai

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: TwinTrial's unrun extension (S9) and its 'one rollout per trial and setting' protocol (sec. 4.1); StressDream's 'unless prohibitively many samples are drawn'; the CL-W43-02 red team's finding that chance-corrected agreement 'is not identified without repeats of the criterion' (data/reports/2026-W43-redteam-C-W43-13.md, T-O2), of which the proxy-side repeat is the missing half. Who pays: every group that reads a world-model verdict as a measurement (Physical Intelligence and the DROID/RoboArena community selecting checkpoints; Ctrl-World, DreamDojo, GigaWorld-1, GE-Sim 2.0, ProWorld, SC3-Eval, RoboWorld builders), benchmark owners of world-model evaluators (WorldOracle, WMBench, MiraBench, WorldFailBench), and anyone budgeting $K$ rollouts per trial.
- **Impact ceiling:** **floor**: A measured test-retest and $F_{\mathrm{noise}}$ for one public world model on 400 public twinned episodes, with the attenuation bound and the identity, cited as the proxy-side number TwinTrial lacked; requires steps 1-3. Judgment 0.6.; **middle**: World-model evaluation papers report $\hat\pi$ over $K$ seeds and their own test-retest beside the real-repeat ceiling; WorldOracle or WMBench adds a repeatability column; TwinTrial's v2 runs $K = 5$ on its 419 trials. Requires the mixed-or-noisy cell with $a_{\mathrm{pair}} \ge 0.65$ and one benchmark owner's adoption. Judgment 0.25.; **ceiling**: The capability-versus-calibration split becomes the standard diagnosis of world-model pessimism, and sampler calibration (not contact architecture) is shown to close most of the open-loop gap on a second model; requires a second public world model (GigaWorld-1 or DreamDojo checkpoints) reproducing the split and a calibration intervention. Judgment 0.08.
- **Relevance:** L1 (simulator fidelity; attribution of outcome variance to who moved: here the generator's noise versus the renderer's mean, with the judge's share measured): direct. L5 (validation of a learned simulator against real executions; the repeat floor before any fidelity reading, the lane's own lesson from C-W49-14): direct as a template, zero for the physics-engine program itself. Routes: evaluators and benchmark owners (a column); robotics-and-learning faculty (the DROID/RoboArena community); HAL and the tau-family only as the same attenuation template for simulated users. Industry: checkpoint-selection teams reading world-model verdicts. Jacob's edge: the attenuation identity and the beta-binomial dispersion are napkin statistics; GPU inference budgeting is his; no robotics background needed beyond running a released checkpoint. Zero for L2, L3, L4.
- **Kill probe:** 70 GPU-hours on one H100 (about $210 at $3/h) plus about $70 of API judging, 10 days; dead if $F_{\mathrm{noise}} - F_{\mathrm{judge}} \le 0.15$ (systematic) or $a_{\mathrm{pair}} \le 0.55$ (a coin); step 0 and step 1 are $0.
- **Density and ownership:** arXiv API 2026-12-20 (newest first, max 50; ten calls sent, six returned, four 429s): Q0 id_list of eight occupants (TwinTrial's neighbours plus RoboArena, AutoEval, R2S-Eval); Q1 twin 'world model' AND 'policy evaluation' AND robot: 63 hits, all 50 returned from 2026, about 1.5 papers a week; Q2 the sampling role words ('sampling noise', 'random seed', 'multiple rollouts', 'test-retest', repeatability, 'self-consistency', stochasticity, 'majority vote') with 'world model' AND robot AND evaluation: 19 hits, 0 on target (SC3-Eval's self-consistency is forward-inverse and cross-view, not across draws); Q3 adapter and proprioception words with closed loop: 11 hits (ProWorld 2610.15294 and GE-Sim 2.0 2605.27491 predict their own state; none measures the adapter's share or seed repeatability); Q4 judge words ('success detection', 'VLM judge', 'as a judge') with world models: 28 hits (Ninety-…
- **Why now:** TwinTrial's protocol and unrun $u_{\mathrm{seed}}$ (2026-12-16); RoboArena's 2026-07-17 dump with per-step states and human labels for 5,582 three-view episodes (read this session); Ctrl-World's public checkpoint (2025-11-03) already used by TwinTrial on RoboArena with the same interface; GE-Sim 2.0's '25-frame rollout in 2.3 seconds on a single H100' (2026-05-26) shows $K$-fold sampling is cheap for the next generation of evaluators.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-04 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-04 | A false failure is a bad draw: re-sampling the same twinned trial renders the success the first rollout missed, so worl… | 70 GPU-hours on one H100 (about $210 at $3/h) plus about $70 of API judging, 10 days; dead if $F_{\mathrm{noise}} - F_{\mathrm{judge}} \le 0.15$ (systematic) or $a_{\mathrm{pair}} \le 0.55$ (a coin); step 0 and step 1 are $0. | killed | killed |

## Kill search

### Concept level (CL-W51-04) — killed (2026-12-20)

### C-W51-04 — killed (2026-12-20)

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

- 2026-12-20 — claim thought: W51 claims stage (bottom-up): born from C-W51-04; rank 13 (after the five open claims of W45-W46); held as a thought: third L1 claim of the week (quota two); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-04.md): killed; gate: Gate 2B (StressDream 2606.00267 ran the claim's measurement on the claim's model family: Ctrl-World open-loop replay, nominal vs best-of-20, human labels; Fig. 21), with Gate 1/Gate 0 as written (under TwinTrial's own S6 judge rates a purely systematic world scores F_noise = 0.36-0.42, inside the claim's 'holds…
- 2026-12-20 — C-W51-04 killed: W51 kill search of CL-W51-04 (data/reports/2026-W51-kill-CL-W51-04.md): killed; Gate 2B (StressDream 2606.00267 ran the claim's measurement on the claim's model family: Ctrl-World open-loop replay, nominal vs best-of-20, human labels; Fig. 21), with Gate 1/Gate 0 as written (under TwinTrial's own S6 judge rates a purely systematic world scores F_noise = 0.36-0.42, inside the claim's 'holds' cell,…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-04`, version 2)
- probe `C-W51-04`: `data/candidates/2026-W51.jsonl`
