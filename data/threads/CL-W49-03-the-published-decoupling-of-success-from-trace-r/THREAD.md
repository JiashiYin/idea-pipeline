# The published decoupling of success from trace reliability inside an RL checkpoint is the judge's blindness to state, not the policy's: checked against the simulator's own state by replay, the low-scoring trajectories of an RL-trained ScienceWorld agent are the ones whose running account is false, with a length-controlled high-minus-low gap of at least 0.15 where the LLM judge's gap was 0.013.

`CL-W49-03` · lane **L2** · status **open** · rank 15 · position both · refreshed 2026-12-06

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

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
| C-W49-05 | Judge-blind: whether the success-reliability decoupling of RL-trained text agents survives a reliability label built fr… | About 100 GPU-h, $350, 8 days; parked at step 0 (2 GPU-h) on coverage $< 0.3$ or replay failure; dead if $\Delta^{v}_{\mathrm{len}} \le 0.05$ with the band excluding 0.15, or if the judge arm does not reproduce the paper's band. | proposed | — |
| C-W49-06 | Rots at the window edge: whether an RL-trained text agent's false state beliefs are corrected while the falsifying feed… | About 100 GPU-h, $320, 8 days (shared with the sibling); parked at step 0 on fewer than 200 datable false-belief turns; dead if $\eta_{K} < 2$ with the band excluding 5 or if the placebo edges carry the drop. | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W49-05** (Sunday run), or run `/kill C-W49-05` in a session.
2. If it survives: `/redteam C-W49-05`, then the probe as pre-registered — About 100 GPU-h, $350, 8 days; parked at step 0 (2 GPU-h) on coverage $< 0.3$ or replay failure; dead if $\Delta^{v}_{\mathrm{len}} \le 0.05$ with the band excluding 0.15, or if the judge arm does not reproduce the paper's band.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-06 — claim open: born W49 claims stage (bottom-up): card 2612.06002, operator 1 (judge replaced by the simulator's state); concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 15; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-03`, version 2)
- probe `C-W49-05`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-06`: `data/candidates/2026-W49.jsonl`
