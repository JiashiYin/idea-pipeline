# The prefix-cache trap of agentic serving is a metastable state with a barrier, not a load threshold: at a fixed working-set-to-capacity ratio the spontaneous time-to-trap grows exponentially with the active-session count, so the one-GPU testbeds (14-90 sessions) sit where traps are spontaneous and a pool ten times larger at the same ratio does not trap on its own inside a deployment horizon.

`CL-W49-06` · lane **L3** · status **open** · rank 14 · position both · refreshed 2026-12-06

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** The prefix-cache trap of agentic serving is a metastable state with a barrier, not a load threshold: at a fixed working-set-to-capacity ratio the spontaneous time-to-trap grows exponentially with the active-session count, so the one-GPU testbeds (14-90 sessions) sit where traps are spontaneous and a pool ten times larger at the same ratio does not trap on its own inside a deployment horizon.
- **Current belief (the field's):** The trap papers read the transition as a first-order (fluid) condition and the spread of outcomes as noise: 2611.13412 'a first-order workload-balance condition, calibrated independently, brackets when the regime can drain', with the trigger reported as '9 of 12 pairs; none in the reverse direction'; Metronome 2607.02640 'The collapse is metastable -- identical five-minute runs collapse or survive on run-to-run variance' and 'A first-order model predicts the collapse time within a few percent' (a time to exhaustion under sustained overload, not an exit from a stable state); 2611.02543 'A fluid model identifies the resource conditions for this feedback' with the cliff near $W \approx 1.9\,C$ and a '+100% for ten minutes' surge as the trigger, Poisson arrivals and a warm start of 42 sessions; 2611.08902 'a 200-session burst left the engine at zero hits to the end in all 30 runs, while every matched no-burst run stayed good', on engines running '14-90' requests, with the scope sentence 'model F describes the trap, not the transitions into and out of it'. None reports a time-to-trap, its dependence on pool size or population, or a burst-response curve; the trigger sizes (200 sessions; +100%) are stated in absolute units.
- **If true:** The trap literature's triggers transfer in population units, not working-set ratios: a per-engine session population and a burst size in units of that population replace $W/C$ as the published safe-load number; the W45 desynchronisation residue is re-read as barrier-raising; serving teams size pools by time-to-trap at their session count; the fluid models (2611.02543, model F of 2611.08902) gain a transition-rate term.
- **If false:** If the median time-to-trap changes under 2x across an 8x pool range, or the transition is a knife-edge: the first-order conditions are complete, the barrier is not the lever, and the lever is desynchronisation (the W45 residue) — a citable confirmation of the fluid reading.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** —
- **Impact ceiling:** —
- **Relevance:** —
- **Kill probe:** —
- **Density and ownership:** —
- **Why now:** —
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Premise numbers from the trap occupants (fetched in the W45 kill search and re-read by the import agent): onset near $W \approx 1.9 C$ (2611.02543, simulated); 0 spontaneous traps in 30 no-burst runs (2611.08902, measured); '9 of 12 pairs' (2611.13412); Metronome's identical five-minute runs collapse or survive. Conditioning set: a fixed engine build, scheduler policy and pool size $C$; a stated arrival law (Poisson sessions or a replayed trace with its own burst law); per-session prompt-growth, turn-count and tool-time laws named in the record. The time-to-trap is a property of (engine, poli… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: pass A at $0 and pass B at 70 GPU-h; kill pre-registered (under 2x across 8x, knife-edge, or no width shrink). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B: time-to-trap at stated population as the ruler of serving safety; pre-registered surprise: expected $\ln T = a + I N_s$ with more than 10x time-to-trap at 8x population (judgment 0.55) against the trap papers' first-order reading and 'run-to-run variance'; belief-changing either way. |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Consumers: serving teams (pool sizing by time-to-trap), engine authors (the fluid models' missing term), the trap papers' authors (triggers in population units). One community (LLM serving systems) must change a published number: proper breadth; Jacob's edge (large deviations, Arrhenius-type barriers) is direct. |
| G4 | mechanism and consequence | Mechanism: a bistable birth-death chain leaves its good basin by a rare fluctuation whose rate is exponentially small in the population at fixed load ratio (Freidlin-Wentzell); the testbeds are small populations. Consequence: report $N_s$ and the barrier; size bursts in population units. |
| G5 | durability; lab-adjacent | Durable (a law about queues, not a model); lab-adjacent (systems register). |
| G6 | ownership, density, race window; position clause | Open until the kill search: 2611.08902, 2611.02543, 2611.13412, 2607.02640 are the occupants of the trap; density field-words x lane-words 5 hits (2 on target), lane role words 29 (9 on the mechanism, 0 with an exit time); 'metastable failure' is the systems role word that found 2611.02543. Race: about one trap paper a month. |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |


Also under this claim (no scorecard yet): import:2026-W49-S11xF7 (pass A: $0, 2 d — birth-death chain and discrete-event simulation of 2611.02543's eqs. 1-4 with its Fig. 6b curve; quasi-potential $V =…

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **import:2026-W49-S11xF7** (Sunday run), or run `/kill import:2026-W49-S11xF7` in a session.
2. If it survives: `/redteam import:2026-W49-S11xF7`, then the probe as pre-registered — —
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-06 — claim open: born W49 claims stage (bottom-up, from the S11xF7 import): the trap as a metastable state with a population-scaled barrier; concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 14; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-06`, version 2)
