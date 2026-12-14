# Only one or two numbers per scene are worth measuring, and which ones can be computed in simulation before any robot time: the value of calibrating each physical parameter under a material prior is concentrated in task-specific parameters, and for most tabletop tasks it is below the cost of measuring, so a material-prior database plus randomization is the right default and targeted calibration the exception.

`CL-W45-J01` · lane **L5** · status **open** · rank 1 · position both · refreshed 2026-12-13

## Status

Open claim. The claim survived its concept-level kill search (2026-11-03); no probe has run its own kill search yet — probe design comes after the kill search (rule 17). Failing gate: none at concept level; probe design owed after the full-text reads (rule 17); Gate 2B flagged. Next action: see First steps.

## The claim

- **Headline:** Only one or two numbers per scene are worth measuring, and which ones can be computed in simulation before any robot time: the value of calibrating each physical parameter under a material prior is concentrated in task-specific parameters, and for most tabletop tasks it is below the cost of measuring, so a material-prior database plus randomization is the right default and targeted calibration the exception.
- **Current belief (the field's):** Two camps, neither with a per-parameter number. Measure: 2606.22062 (sim-to-sim pendulum, two parameters: 'a small number of identification rollouts closed most of the transfer gap ... broad randomization that contained the true system still did not substitute for measurement'), Phys2Real 2510.11689 (VLM prior + online estimate beats DR 100 vs 79 and 57 vs 23 on CoM-offset pushing), ForceTwin 2609.21751 (probed mechanisms 87 vs 60 over a VLM prior), 2503.01255 (static joint friction left out of DR broke transfer). Randomize: Digital Cousins 2410.07408 (twins 'cannot produce cross-domain generalization'), co-training recipe 2503.24361 (+38 percent 'even with notable differences between the simulation and real-world data'), MetaGenSim 2610.19479 (optimises the generation distribution and 'matches expert manual alignment' with no alignment), InternData-A1 2511.16651 (synthetic-only pre-training matches the pi dataset), AutoRSR 2610.20336 (73-87 percent real success from randomized synthetic episodes). Pipelines that calibrate choose the parameters by VLM semantics (2601.08454: 'the minimal subset of missing physical parameters required for the simulation task'). In a 75-paper agent x real2sim2real list (2026-07-19 to 10-16) one paper (D-World) has an agent revise physical parameters on a real robot; about 16 identify parameters without an agent (deformables, tactile, actuators); about 24 are geometry only. Industry assigns, it does not measure (NVIDIA SimReady blog: friction 'assumed 0.8 / 0.6 ... not calibrated against physical measurements').
- **If true:** Real-to-sim pipelines run a simulated pre-flight check - the per-parameter value table under the scene's material prior - and spend robot time only on the one or two parameters above their measurement cost; a material-prior database becomes a first-class artefact; evaluation twins keep full calibration (where the sim must predict this scene) and training data keeps breadth (cousins); the collaborators' prior is confirmed for most tasks and bounded for the CoM / mechanism / static-friction class.
- **If false:** Either the value is spread across many parameters (then the only question is the budget split of 2606.22062 and 'targeted' is empty), or targeted calibration never beats a widened prior at any budget (then randomization is right everywhere and the result is a confirmation table), or a per-parameter value rule is already in print at full-text reading.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card paper's own definition of validity as a probability labelled by one execution along 'three hand-picked knobs' with no attribution (complaint 3 in the card); 2606.22062's open 'which parameters'; MetaGenSim's 'manual parameter alignment by domain experts' as the named cost (CL-W45-J01 thread). Who pays: every real-to-sim pipeline deciding which parameter to spend robot time on (75 papers in 13 weeks, CL-W45-J01), every group curating simulated demonstrations for a real robot, asset vendors who assign friction by assumption.
- **Impact ceiling:** **floor**: A stage-0 sim-to-sim table (concentration per task and twin, the knob per task, the second-engine check) cited by CL-W45-J01's report and by curation papers as the reason to attribute, not refit. Requires stage 0 only. Judgment 0.55.; **middle**: The replay-attribution pass adopted as a pre-flight script by one or two real-to-sim pipelines or a curation toolkit, with the stage-1 real table on four Franka tasks as the citation. Requires a Franka collaborator or the card paper's release, and $c \geq 0.8$ on most tasks. Judgment 0.2.; **ceiling**: Replay validity per knob becomes the standard real-side ground truth for 'which parameter is wrong', replacing policy pairs in real-to-sim validation papers. Requires the middle plus a second lab's replication. Judgment 0.05.
- **Relevance:** L5: direct, the lane's validation leg at trajectory granularity with reality as the reference. CL-W45-J01: its cheapest real-side ruler. Collaborators: direct (their prior tested on replays). Industry: direct (asset vendors, pipeline robot time). Jacob's edge: load-bearing, kappa and Sobol arithmetic, CRN, two-engine numerics, no robot in stage 0. Narasimhan, systems routes: zero. Robotics-flavoured, Jacob's 2026-10-29 objection applies; stage 1 needs a robot he does not have.
- **Kill probe:** Stage 0: 0 GPU-h, about 60 CPU-h, about $20, 5 days; dead if $c < 0.6$ in most (task, twin) pairs. Stage 1: 6 to 8 robot-hours on a Franka over 3 days, or $0 and one day on the card paper's released labels; dead if $c < 0.6$ on three of four tasks or $\kappa^{\ast} < 0.2$ with $\kappa_{rr} \geq 0.6$.
- **Density and ownership:** arXiv API this session (2026-12-06): open-loop replay of demonstrations in a real or target world, 13 hits all time, 9 in twelve months, 3 on target (the card paper; RESET 2611.31894, replay as a real-to-sim world check; DEXTERA 2609.21045, 'cross-domain trajectory replays validate strong physical interaction consistency', reported as a marginal); parameter sensitivity words (Sobol, 'which parameters', 'most sensitive parameter') with sim-to-real and manipulation, 2 hits, 0 on target; replay with parameter identification on a real robot, 2 hits, 0 on target (RFW-S 2611.23056 uses 'sim-to-real replay' as a realism demonstration). The CL-W45-J01 kill search (2026-11-03) found 0 for the Sobol / EVPI conjunction. Owners: the card paper's authors hold the only (sim demos, perturbed-domain labels, real labels) table and released nothing; Princeton IRoM (AdaptSim) owns the adjacent lineage. Ki…
- **Why now:** The card paper (2026-12-01) and RESET (2026-11-24) both made open-loop replay a label in the last two weeks and neither attributes; CL-W43-02's refutation removed the policy-pair route; the ManiSkill demonstrations are released (URL checked this session).
- **Register, and what it is not:** Measurement with a decision rule (which knob to calibrate), lab-adjacent, solo in stage 0. It is not a curation method, not a system-identification estimator (it ranks knobs by agreement with a binary real label, it does not estimate $\theta$), not a new simulator, and not the card's method on a new benchmark.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | premise checked against the 75-paper list and the vendor texts: calibration is assigned-not-measured in industry and a minority practice in the agentic wave; the collaborators' 'heavily adopted' is not supported, so the claim is a test of their prior, not a correction of the field's practice |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | pass: cheapest probe 40-60 GPU-h, no robot, under one GPU-week |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | route B (a ruler with a stated expected reading on both sides): the field's stated knowledge is 'measure what you can' (2606.22062) and 'task-relevant parameters exist' (RSS 2020); the concentration and the cost-side rule are not stated anywhere found - Gate 2B is the red team's first objection and is flagged |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | consequence named: pipelines spend robot time on one or two parameters; material-prior databases become artefacts; evaluation twins and training cousins separate |
| G4 | mechanism and consequence | mechanism: EVPI_k under the prior; Sobol proxy; mask-conditioned estimator (see the kill report, section 7) |
| G5 | durability; lab-adjacent | any engine; two engines required so the numbers are not one contact model's |
| G6 | ownership, density, race window; position clause | concept-level kill search (first pass) survived: exact shape unoccupied (Q3 = 0); adjacent concept occupied by 2006.01952 and 2302.04903 with a stated one-line difference; full texts owed |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| P-W45-J01-a | Tasks (MuJoCo Playground / ManiSkill / Genesis): CoM-offset T-block push (Phys2Real's class), box pick-and-place, sprin… | Pre-registered: dead if the top parameter carries under 35 percent of total value in most tasks (no concentration); dead if total value exceeds 5 success points on every task (prior + DR never suffices - the collaborators' half is false) A… | open - survived the concept-level kill search (first pass, 2026-11-03); design owed after the full texts of 2606.22062, 2006.01952 and 2302.04903 are read (rule 17) | not run (no candidate record yet) |
| P-W45-J01-b | A hidden-parameter twin stands in for the robot (as in 2606.22062). At identification budgets B in {0, 2, 5, 10, 20} ro… | Pre-registered: dead if V beats neither A nor C at any budget on any task. Expected (judgment): on the CoM and drawer tasks V matches C at B = 2-5 where C needs 10-20; on pick-and-place all three arms tie within the seed interval. Cost 20-… | open - runs only if P-W45-J01-a finds concentration | not run (no candidate record yet) |
| C-W46-19 | Ninety-eight numbers per arm, which ones moved the task? One-group-at-a-time revert of Genie Sim's robot identification… | Steps 0-2: about 100 GPU-h with the policy build (40 if shared with C-W46-18), about $300 or $0 on owned GPUs, 10 days; dead if no group moves any task above $\max(f_t, 1.96\,\mathrm{SE})$ or if the mechanical groups dominate the controlle… | proposed | — |
| C-W49-13 | One knob per scene: whether the real open-loop replay failures of a demonstration pool are the flip set of a single phy… | Stage 0: 0 GPU-h, about 60 CPU-h, about $20, 5 days; dead if $c < 0.6$ in most (task, twin) pairs. Stage 1: 6 to 8 robot-hours on a Franka over 3 days, or $0 and one day on the card paper's released labels; dead if $c < 0.6$ on three of fo… | killed | killed |
| C-W49-14 | Replays before policies (v2): whether the physical parameter a behaviour-cloned policy is sensitive to is the one its d… | 40 GPU-h, about 300 CPU-h, about $135, 10 days, no robot, physx_cpu only; step 0 at $0 in 2 days. Dead if fewer than five of eight tasks reach the nominal floor ($F_t \geq 0.8$, $\delta_t \leq 0.05$); dead if the replay ruler is blind ($\D… | proposed | survived-kill |
| C-W49-15 | Fragile or wrong: how much of a demonstration pool's real replay failure already fails in the calibrated twin under its… | $0 and one day on the card paper's release, or 6 robot-hours on a Franka; dead if $f < 0.25$ on three of four tasks with the gap set above half, or if nominal-twin AUROC is under 0.55. | parked | — |

## Kill search

### Concept level (CL-W45-J01) — survived (concept, first pass) (2026-11-03)
No fetched source computes or publishes the per-parameter value of measuring under a material prior, its concentration, or a rule with the measurement cost on the other side (arXiv conjunction with Sobol / variance-based sensitivity / value of information / EVPI and sim-to-real: 0 hits). The concept 'identify task-relevant parameters' is in print (2006.01952 RSS 2020, implicit in a regret objective; AdaptSim 2302.04903, distribution adaptation) and the budget question was answered on a two-parameter pendulum (2606.22062). Gate 2B flagged: the red team will ask whether 'friction and mass matter most' is folklore; the answer must be the pre-registered concentration number, not the sentence.
Full record: [`data/reports/2026-W45-kill-CL-W45-J01.md`](../../../data/reports/2026-W45-kill-CL-W45-J01.md).
**Occupied by:** concept of task-relevant identification: 2006.01952, 2302.04903; budget question on a toy: 2606.22062; exact shape (per-parameter value under a material prior, concentration, cost rule, sim-to-sim, manipulation): none found
**Why not done before:** Enabling pieces landed in 2025-26 (material priors as artefacts; parameter-conditioned policies; the agentic calibration wave made the choice a cost); the question sits between system-identification (identifiability), randomization (ranges) and pipeline builders (VLM picks). Not a 'no reason' case.
Closest neighbors (one-sentence trick; one-line difference):
- `2606.22062` How Should a Simulation-to-Reality Transfer Budget Be Spent? (2026-06-20) — Sim-to-sim pendulum with two hidden parameters: sweep identification rollouts against randomization width; a few rollouts close most of the gap and randomization containing the truth does not substitute. *Difference:* Two parameters, one toy; no per-parameter value, no material prior, no cost rule; leaves structural mismatch and 'which parameters' open in its own text.
- `2006.01952` Learning Active Task-Oriented Exploration Policies for Bridging the Sim-to-Real Gap (RSS… — Learn an exploration policy that minimises downstream task regret so it probes the parameters the task cost is sensitive to, then hand the estimates to a model-based optimizer. *Difference:* Relevance implicit in a learned policy, never reported per parameter; compared only to task-agnostic exploration, never to randomization.
- `2302.04903` AdaptSim: Task-Driven Simulation Adaptation for Sim-to-Real Transfer (Princeton IRoM) — Meta-learn a policy that adjusts the simulation parameter distribution from a few real rollouts to maximise task performance rather than dynamics match. *Difference:* Adapts the whole distribution with real data; no decomposition by parameter; no measure-or-not decision.
- `2610.19479` Active Generative Simulation / MetaGenSim (2026-10-14) — Meta-learn a rater over the simulator's generation distribution to maximise real success without manual parameter alignment. *Difference:* Generation-side, real rollouts in the loop, learned rater; not a measurement of what calibration is worth.
- `2510.11689` Phys2Real (2025-10) — VLM-inferred prior distributions over physical parameters fused with online estimates; policies conditioned on the parameters; beats DR on CoM-offset pushing. *Difference:* Picks the parameter (CoM) by hand; the 'calibration wins' datum, no rule for when randomization suffices.
*Search degraded:* ['s2 skipped (no key)', 'full texts of 2606.22062, 2006.01952, 2302.04903 unread (abstracts and one PDF summary)', 'GitHub complaint stream skipped', 'no conference-export index']

### C-W49-13 — killed (2026-12-13)

### C-W49-14 — survived-kill (2026-12-13)

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Read what killed **C-W49-13** before anything else.
2. Next probe by cost: **C-W46-19**; its kill search runs automatically or by `/kill`.

## Decisions for Jacob

- C-W49-15 is parked — $0 and one day on the card paper's release, or 6 robot-hours on a Franka; dead if $f < 0.25$ on three of four tasks with the gap set above half, or if nominal-twin AUROC is under 0.55.: fund it, or leave it parked?

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:

## Log

- 2026-11-03 — claim open: captured from Jacob's real-to-sim questions (2026-11-03) with a concept-level kill search run in the same session (first pass, abstract-level, 73 abstracts + 8 pages; report data/reports/2026-W45-kill-CL-W45-J01.md): survived - exact shape unoccupied, concept half occupied by RSS 2020 / AdaptSim with a stated difference; Gate 2B flagged; probe design owed after the full-text reads (rule 17); red…
- 2026-11-08 — claim open: claims (W45, 2026-11-08): rank None -> 1; ranked 1: the only open claim that has survived its concept-level kill search (2026-11-03); consumers are every real-to-sim pipeline (75 papers in 13 weeks) and the asset vendors; durable across engines; cheapest probe 40-60 GPU-h with no robot; probe design still owed after the full-text reads (rule 17)
- 2026-11-15 — claim open: claims (W46, 2026-11-15): rank 1 -> 1; the only open claim that has survived its concept-level kill search (2026-11-03); Jacob's capture; probe design still owed (C-W46-19 attached this week as a robot-parameter probe, flagged as a class extension)
- 2026-11-15 — claim open: re-ranked after the W46 kill searches and red teams: rank 1 -> 2: survived its concept-level kill search (2026-11-03); Jacob's capture; probe design still owed; C-W46-19 attached as a flagged robot-parameter probe
- 2026-11-29 — claim open: re-ranked at the W48 claims stage (fourteen new claims born): rank 2 -> 4: survived its concept-level kill search (2026-11-03) with a community-wide consumer (every group calibrating a simulator before robot time) and Jacob's capture; below the three new $0-to-$30 community-wide claims because its probe design is still owed and its cheapest probe is 40-60 GPU-h over three weeks
- 2026-11-29 — claim open: W48 re-rank after the kill searches: rank 4 -> 1 (open claims only; the four W48 claims owing their kill search sit below every kill-searched claim, checklist 2026-11-15)
- 2026-12-06 — claim open: claims (W49): probe design supplied for the rank-1 claim from card 2612.01738 (replay validity): C-W49-13 (stage 0 at $0 GPU, about 60 CPU-h, $20, 5 d on released ManiSkill motion-planning demos: a single-parameter shift of the calibrated twin recovers >= 80% of the agreement with replay failures — the 'one or two numbers per scene' clause by replays instead of P-W45-J01-a's mask-conditioned poli…
- 2026-12-06 — C-W49-15 parked: W49 mutate from card 2612.01738, operators 1, 5; from weakest_component (the planted stress-test half; the unreported overlap of Table II's marginals) and information_asymmetry (1); parked at birth: the headline needs real replay labels of simulated demonstrations and no release in the records read this session provides them; reopen trigger: the card paper releases its trajectories and 165 labels…
- 2026-12-06 — C-W49-15 parked: W49 claims stage: attached to CL-W45-J01
- 2026-12-13 — claim open: W50 probe-level kill search (data/reports/2026-W50-kill-CL-W45-J01-probes.md): C-W49-13 killed, C-W49-14 survived-kill (weak; four Gate 0 corrections owed before its design red team); claim narrowed: narrowed
- 2026-12-13 — C-W49-13 killed: W50 kill search of CL-W45-J01 (data/reports/2026-W50-kill-CL-W45-J01-probes.md): Killed as designed, both positions. Gate 2B: RESET 2611.31894 Table 2 (replay check flags friction x0.3 in 0/6, mass x3 in 0/6), sec. 3.4 ('mass and friction leave both channels almost unchanged'), Finding 3 — the probe's third branch in print, its expected branch contradicted; TwinScaler 2611.41005 sec. 3.3 and Tabl…
- 2026-12-13 — C-W49-14 survived-kill: W50 kill search of CL-W45-J01 (data/reports/2026-W50-kill-CL-W45-J01-probes.md): Weak survival, both positions. No fetched text computes a replay-side and a policy-side parameter ranking on the same demonstrations under one prior; the two printed positions (CAST's assumption; RESET's Table 2, replay blind to mass while a closed-loop skill breaks on 2/6) are the two sides of its pre-registered sur…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W45-J01`, version 8)
- `P-W45-J01-a`: seed or import record (no candidate yet)
- `P-W45-J01-b`: seed or import record (no candidate yet)
- probe `C-W46-19`: `data/candidates/2026-W46.jsonl`
- probe `C-W49-13`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-14`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-15`: `data/candidates/2026-W49.jsonl`
