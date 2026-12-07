# The published decoupling of success from trace reliability inside an RL checkpoint is the judge's blindness to state, not the policy's: checked against the simulator's own state by replay, the low-scoring trajectories of an RL-trained ScienceWorld agent are the ones whose running account is false, with a length-controlled high-minus-low gap of at least 0.15 where the LLM judge's gap was 0.013.

`CL-W49-03` · lane **L2** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 4 (mechanism false for the SciWorld judge template, which infers the location from the window and agrees with humans at 0.99; the seed's headroom checkpoints show no gap; consequence is the owners' README and 2601.14691's fix); Gate 0 (0.013 is the score split, success split 0.061; 0.15 line above the late-third ceiling 0.04); Gate 6 (owners hold checkpoints and the replay written for this validation). Next action: see First steps.

## The claim

- **Headline:** The published decoupling of success from trace reliability inside an RL checkpoint is the judge's blindness to state, not the policy's: checked against the simulator's own state by replay, the low-scoring trajectories of an RL-trained ScienceWorld agent are the ones whose running account is false, with a length-controlled high-minus-low gap of at least 0.15 where the LLM judge's gap was 0.013.
- **Current belief (the field's):** 2602.03978 (abstract): 'monitorability is orthogonal to capability--improvements in reasoning performance do not imply increased transparency'; the card, sec. 1: 'within a fixed checkpoint, individual trajectories that perform better are at best only slightly more reliable', measured with a judge whose state slot 'was empty for every turn in every run reported in this paper' (App. C.5). The nearest paper that names the mechanism in another domain, 2606.10315: the judge 'catches turn-local issues ... but misses cross-turn state issues ... stale referents', on a production ordering agent with human review as ground truth and no RL series, no simulator.
- **If true:** 'Reasoning reliability' results measured by a state-blind LLM judge are re-read as judge findings; trace-quality claims in agentic RL papers owe a replay-checked state column (the card's own released checker does it); 'monitorability is orthogonal to capability' (2602.03978) is bounded to judge-measured monitorability; the credit-assignment community gets a free turn-level state-truth signal from the environment.
- **If false:** If the state-checked gap is also near zero ($\Delta^v_{\mathrm{len}} \le 0.05$ with the band excluding 0.15): the decoupling holds on the state axis and the judge was right; the footnote is the judge-versus-state disagreement table, and the orthogonality reading stands with a mechanical ground.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's App. C.5 (the slot 'was empty for every turn in every run'), its Limitations ('their bias may still depend on the chosen judge, prompt, and rubric definitions'), and its README's own advertisement of 'Non-LLM ScienceWorld checks and trajectory replay [that] provide ground truth for validating the judge itself'; 2606.10315's production finding that judges miss cross-turn state. Who pays: anyone auditing agent traces with an LLM judge where a simulator or log holds the state (RL groups training on ALFWorld / ScienceWorld / Sokoban; monitorability and CoT-faithfulness measurers; production teams running judge gates on stateful agents).
- **Impact ceiling:** **floor**: A replication-with-verifier note on one SciWorld-3B run: the three-label table, the disagreement table, the per-checkpoint curves; cited by the card's v2 and the monitorability line. Requires steps 0-2. Judgment 0.5.; **middle**: Trace-reliability and monitorability papers on simulator agents report a state-checked column beside the judge, and the owners' template slot ships filled by default; one community (agent-RL trace measurement). Requires the expected outcome and the ALFWorld extension (one more run, about 100 GPU-h). Judgment 0.2.; **ceiling**: Judge-measured decoupling results on agents are re-read as judge-window artefacts; trace monitors for agents with simulator access are verifier-first and the judge is the fallback for unverifiable claims. Requires two environments, two seeds and a second judge model. Judgment 0.05.
- **Relevance:** L1 (attribution of a measured effect to who moved: the judge): direct. L2 (what RL changed in the trace): direct as the object. L4: the 'Location:' line is a self-written memory whose truth is measured here, secondary. Narasimhan route (multi-turn RL evaluation): indirect. HAL / evaluators: direct, the lesson is which label to trust. Industry: direct for judge-gated stateful agents (2606.10315). Jacob's edge: rank-partial statistics, bootstrap bands, the replay as a deterministic re-simulation (the L5 audit idea on a text simulator); physics zero. L3, L5: zero.
- **Kill probe:** About 100 GPU-h, $350, 8 days; parked at step 0 (2 GPU-h) on coverage $< 0.3$ or replay failure; dead if $\Delta^{v}_{\mathrm{len}} \le 0.05$ with the band excluding 0.15, or if the judge arm does not reproduce the paper's band.
- **Density and ownership:** Role-word density (arXiv API, 2026-12-06, all time): ('state tracking' OR 'world state' OR 'belief state' OR 'ground-truth state' OR 'simulator state' OR 'stale belief') AND ('reasoning trace' OR 'chain-of-thought' OR reflection OR faithfulness OR grounding) AND (ALFWorld OR ScienceWorld OR 'text game' OR 'embodied agent' OR 'multi-turn agent'): 23 hits, 5 on target (2606.10315, 2605.08747, 2606.18847, 2606.29745, 2410.02810), none with a judge-vs-verifier contrast on an RL training series. Owners: the Hamburg authors (five runs' checkpoints, judged records, the replay; a day's work for them and the race), the VIGIL authors (deterministic report checks at the terminal turn), the 2606.10315 authors (production, no simulator). Kill-search role words for the claims stage: trace reliability, grounding, hallucinated state, stale belief, state tracking, chain-of-states, world-state, terminal…
- **Why now:** Card 2026-12-03 with the slot-empty admission; release 2026-12-06 with replay and mechanical checks but no checkpoints; 2606.10315 (2026-06) and 2605.08747 (2026-05) as the mechanism and the protocol precedent in other domains.
- **Register, and what it is not:** Measurement with a mechanism (the judge's history window and empty state slot) and a recipe consequence (which label to report; fill the slot). It is not a new judge, not a training method, not reward shaping, and not the card's method on a new benchmark: the label is replaced and the contrast between labels on the same trajectories is the object.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Premise numbers fetched from the card's full text: per-trajectory success-reliability coupling 0.013 after length control (reported, LLM judge gpt-5.4-nano-2026-03-17, human-validated on 465 turns, kappa 0.42-0.89); stuck-without-adaptation 3.0% -> 26.4% beyond turn 15; the judge's state slot 'was empty for every turn in every run reported in this paper' (App. C.5). Conditioning set: within checkpoints at fixed weights on sampled evaluation trajectories at the paper's sampling temperature (to be read from the release config); the state label is a verifier (replay on a fresh ScienceWorld), the… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: 100 GPU-h, $350, 8 d, kill pre-registered at $\Delta^v_{\mathrm{len}} \le 0.05$; parked at step 0 if the mechanical checker covers under 30% of turns. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B: a state-truth ruler for trace reliability, identifiable by replay on a deterministic text simulator; pre-registered surprise: expected gap $\ge 0.15$ (judgment 0.45) against the card's near-zero coupling and 2602.03978's orthogonality; belief-changing either way (judge findings re-read, or orthogonality grounded). |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Consumers: authors measuring reasoning reliability with judges (one community must add a state column), monitorability researchers (bound the claim to judge-measured), credit-assignment recipes (a free turn-level truth signal). Proper breadth. |
| G4 | mechanism and consequence | Mechanism: a judge reading the trace alone cannot see that a claimed location or inventory is false; the simulator can; the policy's low-scoring trajectories are the ones that act on false state. Consequence: replace judge labels with replay-checked labels wherever the environment is replayable. |
| G5 | durability; lab-adjacent | Durable as a method (replay checks exist for any deterministic text environment); lab-adjacent. |
| G6 | ownership, density, race window; position clause | Open until the kill search: 2606.10315 (production judge 'misses cross-turn state issues') is the mechanism carrier in another domain; density on 'grounding / hallucinated state / replay verification / trace faithfulness' with the agent-evaluation role words owed; the card's authors hold the checker and are the race. |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W49-05 | Judge-blind: whether the success-reliability decoupling of RL-trained text agents survives a reliability label built fr… | About 100 GPU-h, $350, 8 days; parked at step 0 (2 GPU-h) on coverage $< 0.3$ or replay failure; dead if $\Delta^{v}_{\mathrm{len}} \le 0.05$ with the band excluding 0.15, or if the judge arm does not reproduce the paper's band. | killed | killed ([record](../../../data/reports/2026-W49-kill-CL-W49-03.md)) |
| C-W49-06 | Rots at the window edge: whether an RL-trained text agent's false state beliefs are corrected while the falsifying feed… | About 100 GPU-h, $320, 8 days (shared with the sibling); parked at step 0 on fewer than 200 datable false-belief turns; dead if $\eta_{K} < 2$ with the band excluding 5 or if the placebo edges carry the drop. | proposed | — |

## Kill search

### Concept level (CL-W49-03) — killed (2026-12-06)
The claim's mechanism is contradicted by the seed's own template and headroom checkpoints: the SciWorld grounding prompt reads 'ONLY verify: current location claim' and 'location should match the LAST VALID location inferred from movement history', the judge agrees with humans at 0.99 on 201 grounding turns, and Figure 10 shows the length-controlled gap 'flat at approximately +0.01 in the length-matched SciWorld runs' at every checkpoint, including the early third where grounding YES is 0.77 and temporal 0.52. A replay label can differ from that judge only on turns whose location the five-turn window hides, so the claim needs window-hidden false claims to be concentrated in the low group by at least 0.14 per checkable turn while the window-visible ones (23% early) are not concentrated at all; no record sentence or neighbour gives a reason. The headline's 0.013 is the score-median split…
Full record: [`data/reports/2026-W49-kill-CL-W49-03.md`](../../../data/reports/2026-W49-kill-CL-W49-03.md).
**Occupied by:** none on the exact statistic; mechanism and consequence occupied by 2612.06002 (App. C.5 template, Fig. 10, README 'validating the judge itself'), 2601.14691 (judge assumes CoT reflects environment state; fix is verification against observations), 2605.20061 (observation-checked belief reward on ALFWorld; premise 'correct action based on hallucinated state representations')
**Why not done before:** the owners have it and advertise it: the replay and mechanical checks were written 'for validating the judge itself' and the owners hold the checkpoints and judged records; their own saturation paragraph, Fig. 10 and Table 7 bound what the arm can show on the location axis; the recipe community holds the opposite premise in print (RAGEN, GTR, RLVMR, ReBel) and the judge community the fix (2601.14691, 2611.02624)
Closest neighbors (one-sentence trick; one-line difference):
- `2612.06002` RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably (the seed) — Judge every turn of five PPO agents on three rubrics post hoc and correlate with success at checkpoint, trajectory and turn level. *Difference:* The Gate 0 and Gate 4 occupant: its SciWorld judge already infers the location from the window (App. C.5) and agrees with humans at 0.99; its Fig. 10 gap is flat at about 0.01 at every checkpoint including the early ones with headroom; Table 9 prints 0.013 (s…
- `2605.20061` Rewarding Beliefs, Not Actions (ReBel) — Make the agent write a structured belief vector each step, reward each predicate the next observation confirms, and group trajectories by belief for GRPO advantages. *Difference:* Occupies the if_true recipe consequence (observation-checked belief reward on ALFWorld, +20.4 pp) and asserts the claim's if_false as premise ('correct action based on hallucinated state representations'); checks against observations, not simulator state; pri…
- `2601.14691` Gaming the Judge: Unfaithful Chain-of-Thought Can Undermine Agent Evaluation — Rewrite only the agent's chain-of-thought with actions and observations fixed and measure how often VLM judges flip to success. *Difference:* Occupies the mechanism statement ('implicitly assumes that the agent's CoT faithfully reflects ... the underlying environment state') and the fix ('explicit grounding mechanisms that verify reasoning claims against observations'); web tasks, frozen agents, no…
- `2606.09863` From Confident Closing to Silent Failure: Characterizing False Success in LLM Agents — Compare judge verdicts with text-independent ground truth on 9,876 tau2-bench and 1,879 AppWorld trajectories and fit TF-IDF detectors. *Difference:* The judge-blind-to-state result for terminal success ('Judges rely on surface completion proxies ... rather than verified state changes', AUROC <= 0.65); not per-turn trace truth, no RL.
- `2611.02624` Widening Harm Evaluation Coverage with a Judge that Reads the World — Hold the judge fixed and vary only what it sees: the trajectory, read-only state tools, or both. *Difference:* The q+ arm's precedent: state-only plus trajectory judges recall 94% of harms versus 53% for the trajectory judge alone; harm detection on OSWorld and DecodingTrust-Arena, no RL.
*Search degraded:* s2 skipped; conference exports not built; GitHub comment and repository endpoints 403 in this session (ScienceWorld #33 fix status unverified); arXiv 10/10 calls HTTP 200

### C-W49-05 — killed (2026-12-06)
Killed with the claim: its location-axis label is the judge's SciWorld grounding rubric with the simulator in place of the window-inferred location (0.99 human agreement), its 0.15 line exceeds the late-third ceiling of 0.04, its inventory parser does not exist in the release, and the design is the owners' advertised validation of their own judge.
Full record: [`data/reports/2026-W49-kill-CL-W49-03.md`](../../../data/reports/2026-W49-kill-CL-W49-03.md).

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

- 2026-12-06 — claim open: born W49 claims stage (bottom-up): card 2612.06002, operator 1 (judge replaced by the simulator's state); concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 15; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)
- 2026-12-06 — claim killed: concept-level kill search (data/reports/2026-W49-kill-CL-W49-03.md): killed — 2026-12-06 concept-level kill search: killed, both positions (Gate 4 mechanism; Gate 0 headline numbers and ceiling; Gate 6 owners) — the SciWorld judge already checks the location claim against the window and agrees with humans at 0.99, the seed's gap is flat at 0.01 even at early checkpoints with 23% judged location f…
- 2026-12-06 — C-W49-05 killed: W49 concept-level kill search of CL-W49-03: probe verdict killed. Killed with the claim: its location-axis label is the judge's SciWorld grounding rubric with the simulator in place of the window-inferred location (0.99 human agreement), its 0.15 line exceeds the late-third ceiling of 0.04, its inventory parser does not exist in the release, and the design is the owners' advertised validation of…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-03`, version 3)
- probe `C-W49-05`: `data/candidates/2026-W49.jsonl`; kill record `data/reports/2026-W49-kill-CL-W49-03.md`
- probe `C-W49-06`: `data/candidates/2026-W49.jsonl`
