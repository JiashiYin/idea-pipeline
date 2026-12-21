# Policies remember the physics they learned in: after a staged-fidelity switch the switched policy's failure rate in the final physics sits more than halfway from the fine-trained toward the cheap-trained policy's in 3 of 5 seeds, and resetting the critic and actor head at the switch removes more than half of that residue.

`CL-W51-07` · lane **L5** · status **killed** · rank 12 · position solo · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 2B on the carrier clause (the final-layer reset is reported dead in on-policy RL by the mechanism owner, 2405.19153 sec. 4.4), with Gate 0 on the ruler (the scar fraction's denominator is a protocol choice) and Gate 6 (race against NVIDIA's announced five-seed / equal-time / direct-switch arms, on a deprecated MJX line). Next action: see First steps.

## The claim

- **Headline:** Policies remember the physics they learned in: after a staged-fidelity switch the switched policy's failure rate in the final physics sits more than halfway from the fine-trained toward the cheap-trained policy's in 3 of 5 seeds, and resetting the critic and actor head at the switch removes more than half of that residue.
- **Current belief (the field's):** That what a policy learns under cheaper physics carries over and the final stage finishes the job: the seed, Sec. VI, 'This can save training time if the early behavior remains useful after the switches', hedged in the same paragraph by 'Simplified contacts can also teach behavior that fails under the refined model, so speed alone does not establish a benefit', and in Sec. VIII 'One training seed per condition cannot establish preserved performance or training variance'; its recipe, App. G-E: 'At a physics switch, retain the policy, optimizer, normalization statistics, physical state and observation history.' The multi-fidelity RL side measures only the frozen-policy cell: MFPG 2610.02505 (abstract fetched 2026-12-20), 'most baselines that use LF data perform well only where direct LF-to-HF transfer succeeds', with no continued training in HF. The engine owners' side treats the knob as harmless: MJX documentation (grep-verified in the CL-W44-08 kill report, not re-fetched this session), 'Accurate solver forces are not so important in reinforcement learning in which domain randomization is often used to add noise'. The other side, with its setting: the plasticity community, on gridworlds, Montezuma and ProcGen, finds on-policy 'plasticity loss is pervasive under domain shift' (2405.19153) and the warm-start gap exists 'even though the final training losses are similar' (1910.08475); no fetched source puts a number on either side for a physics switch.
- **If true:** If true: If the band holds: a physics curriculum's budget is set by the scar curve (failure rate in the final model against the switch point), not by the cost model; curriculum recipes (the seed's App. G, Newton's successor of it, MFPG's budget allocation, DexScale's edit rules) state what to reset at a physics edit; sim-to-sim fine-tuning in the deployment simulator is reported with its residue, not assumed to be a cure; the lane's exploit question gains its time axis. If dead at the low end: physics curricula with a one-fifth final stage are free on contact-rich released tasks, a result engine teams and MFPG users cite when choosing the split. If the sign reverses: cheap contact first is a regulariser, which is a new claim with its step 0 in hand.
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-07's killing_experiment.kills_if; expected result on record: Judgment 0.4 that on the Leap cells (condim; time step) the median $\sigma$ lies in 0.4 to 0.9 with the reset arm removing more than half of it, and 0.25 that the same holds on a Go1 cell (locomotion under kicks has the smaller frozen-policy gap; the seed's Go2 nine-pair matrix saw no falls); 0.4 that the median $\sigma$ is below 0.25 on every cell (the field's reading); 0.1 that $\sigma < 0$ on two cells (the cheap stage as regulariser, the MicroDuck CPU-ruler sign); 0.1 for a residue that the 

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the seed (NVIDIA) asks the question in its own words and leaves it at one seed with both signs ('Simplified contacts can also teach behavior that fails under the refined model, so speed alone does not establish a benefit'; 'drops increased from 5.36% to 6.42%'; 'We plan at least five matched seeds, equal-transition and equal-time tests, and a direct switch'); MFPG 2610.02505 finds LF-data baselines work 'only where direct LF-to-HF transfer succeeds'; DexScale 2612.04162 must decide at every edit 'which parts of the running job it preserves and which it resets'; 2610.03196 argues 'a curriculum gate stands in for competence' and that 'curriculum state [is] treated as part of the model'. Who pays: engine builders writing curriculum recipes (NVIDIA Newton / MMP, whose App. G tells coding agents to schedule physics), multi-fidelity and live-editable RL stacks (MFPG, DexScale), robo…
- **Impact ceiling:** **floor**: A five-seed scar table on two released tasks and three nested knobs with the seed floor and the reset arm, cited by the seed's follow-up and by curriculum recipes as the number they lacked. Requires steps 0-3. Judgment 0.55.; **middle**: Physics-curriculum and sim-to-sim fine-tuning recipes report the final-model failure rate and set the switch point from the scar curve; the retain-everything rule gains a reset clause in at least one shipped recipe (Newton / MMP App. G successor, MFPG, DexScale edit defaults). Requires median $\sigma \ge 0.4$ on two cells and the reset arm removing half. Judgment 0.25.; **ceiling**: 'Policies remember the physics they learned in' becomes the stated reason sim-to-sim validation and fine-tuning do not remove coarse-simulator exploits, cited across sim-to-real and domain-randomisation curricula (narrow-to-wide schedules checked for the same residue). Requires the strong form on both tasks and a second group's replication on another engine. Judgment 0.08.
- **Relevance:** L5 direct: the lane's policy-consequence clause (engines trade physics, policies exploit) with a time axis, measured by the lane's own instrument (train-in / evaluate-in, extended across a switch) on released engines; zero for the lane's scheduler half. Robotics + learning faculty route: direct. Engine builders and robot-RL groups as consumers: direct. Systems route: zero. Industry: groups fine-tuning in a second simulator before hardware. L2 (training dynamics): the mechanism is L2's plasticity vocabulary, the object is physics; not an L2 claim. Jacob's edge: the knobs are numerics (integration step, constraint rows, collision geometry) and the analysis is seed-matched arithmetic; no mechanical engineering. Zero for L1, L3, L4.
- **Kill probe:** About 60 GPU-h, about $120, six days; dead if the median $\sigma$ is below 0.25 on every live cell; the carrier clause dead if the reset arm does not move $\sigma$ by one seed standard deviation; void on a cell whose gap does not clear three seed standard deviations.
- **Density and ownership:** arXiv API 2026-12-20 (six returned calls; one 429 burst on the first G2 attempt, re-run): G0 id_list of ten occupants (2610.06874, 2405.19153, 1910.08475, 2205.07802, 2207.03253, 2610.02505, 1907.04685, 2510.01708, 2610.32277, 2610.41857) returned 10; G1 concurrent twin ('physics curriculum' / 'fidelity curriculum' / 'staged fidelity' / 'progressive fidelity' / 'simulation fidelity' AND curriculum, AND reinforcement learning OR policy) 2 hits: the seed and a digital-twin chapter (2409.10784) - a rare phrase, a query defect, not evidence; G2 plasticity role words (plasticity / warm-start / primacy bias / shrink and perturb / periodic reset / resetting AND reinforcement learning AND simulator / dynamics change / environment change / domain shift / curriculum / sim-to-real) 161 hits, 0 on the exact shape ('resetting' matches environment resets); on-target neighbours 2610.03196 (proxy diver…
- **Why now:** The seed (2026-12-17) ships the retain-everything recipe at one seed with both signs; Playground's released tasks make the same knobs one XML attribute with minutes-scale training; Juliani and Ash 2024 put plasticity loss under domain shift in print for on-policy PPO; DexScale (2026-12-02) made 'what to preserve at an edit' a live operator decision.
- **Register, and what it is not:** Measurement with a recipe consequence (what a physics curriculum costs in the final model and what to reset at the switch), on released tasks. It is not a new curriculum method, not a plasticity cure, not the seed's own five-seed replication (the object is the residue, its carrier and the fresh-start control, on a released engine), not a claim that cheap physics is bad (the fresh arm can show positive transfer and a residue at once), and not the killed CL-W43-J02 dose curve or the CL-W44-08 frozen-policy 2x2 (this measures what survives continued training, with the knobs whose frozen-policy gaps are not flat).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-07 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-07 | Policies remember the physics they learned in: after a staged-fidelity switch the cheap stage's failure modes persist t… | About 60 GPU-h, about $120, six days; dead if the median $\sigma$ is below 0.25 on every live cell; the carrier clause dead if the reset arm does not move $\sigma$ by one seed standard deviation; void on a cell whose gap does not clear thr… | killed | killed |

## Kill search

### Concept level (CL-W51-07) — killed (2026-12-20)

### C-W51-07 — killed (2026-12-20)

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

- 2026-12-20 — claim open: W51 claims stage (bottom-up): born from C-W51-07; rank 12 (after the five open claims of W45-W46); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-07.md): killed; gate: Gate 2B on the carrier clause (the final-layer reset is reported dead in on-policy RL by the mechanism owner, 2405.19153 sec. 4.4), with Gate 0 on the ruler (the scar fraction's denominator is a protocol choice) and Gate 6 (race against NVIDIA's announced five-seed / equal-time / direct-switch arms, on a deprec…
- 2026-12-20 — C-W51-07 killed: W51 kill search of CL-W51-07 (data/reports/2026-W51-kill-CL-W51-07.md): killed; Gate 2B on the carrier clause (the final-layer reset is reported dead in on-policy RL by the mechanism owner, 2405.19153 sec. 4.4), with Gate 0 on the ruler (the scar fraction's denominator is a protocol choice) and Gate 6 (race against NVIDIA's announced five-seed / equal-time / direct-switch arms, on a deprecated MJ…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-07`, version 2)
- probe `C-W51-07`: `data/candidates/2026-W51.jsonl`
