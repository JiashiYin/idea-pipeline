# Compaction's serving value is priced in all-miss work, not in cached tokens: a 12k-token context ceiling changes a healthy prefix-cached engine's work per turn by under 10% but about doubles the load at which a collapsed engine recovers, so switching compaction on inside an established trap restores hits.

`CL-W51-06` · lane **L3** · status **killed** · rank 10 · position solo · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 2 (both routes: the first clause is Theorem 1 restated with the compacted cost schedule as its input; the in-trap switch is a rate cut in all-miss units that the card's Table 1 ran; CARTA App. D.1/F.2 prints the miss-cost ruler beside its memory equivalence), with two Gate 0 premise defects (the warm-work band dropped its own d = 0 row at 0.815; 'hit cost flat in context' is a two-point fit form, false on 8-KV-head models at 43k). Next action: see First steps.

## The claim

- **Headline:** Compaction's serving value is priced in all-miss work, not in cached tokens: a 12k-token context ceiling changes a healthy prefix-cached engine's work per turn by under 10% but about doubles the load at which a collapsed engine recovers, so switching compaction on inside an established trap restores hits.
- **Current belief (the field's):** Three asserted readings, one per ruler, each quoted. Cost ruler: 2611.22238 (abstract, fetched 2026-12-20): 'removing old observations can either save money or increase cost: the same approach saves 19--36% without a cache discount but increases cost by 38--116% with a tenth-price cache'; TurnCost 2610.15093 (abstract, fetched 2026-12-20): '98.6% of input tokens are served from a prefix cache, so flat input pricing overestimates loop cost by roughly 7x on average under near-ideal caching' and 'observation-focused methods target a secondary cost factor'. Memory ruler: CARTA 2612.14381 (abstract, fetched 2026-12-20): 'Context compaction reduces per-session memory footprints to enable higher concurrency, but the modified contexts may no longer match cached prefixes, triggering KV state recomputation', with the card's compaction-equals-memory equivalence (App. F.2, from data/cards/2612.14381.json) and an engine rule that applies a plan 'only if it preserves all reusable cached tokens'. Stability ruler: the card 2612.29390 treats contexts as exogenous and names only gates ('Operators should benchmark cache-disabled $\lambda_{\mathrm{ref}}$, provision below it with margin given slow near-threshold drain, and size per-replica session gates to tool dwell times', sec. 8; 'growing contexts require between-turn pausing to recover active collapses', sec. 6); its nine controllers (Table 3) and the four levers it tests mid-trap (cuts, pausing caps, parking, headroom) leave every context as sent; the word compaction does not occur in its 15,000 lines. None of the three states that the same policy reads 1x, 2x and 3x on the three rulers, and none runs compaction as a rescue inside a trap.
- **If true:** If true: If the band holds: the cost line's verdict ('costs money under caching') and the serving line's verdict ('raises throughput 14-73%') are both right in their units and both wrong for a self-hosted fleet's safe load, which moves by $R_{c}$ (all-miss) and not by $F$ (footprint) nor $H$ (warm); harness builders expose the ceiling as a gateway lever, and the trap benchmark gains a lossless-to-the-queue rescue arm that needs no shedding or parking. If dead by $R_{c}<1.4$ or a failed rescue: compaction is not a serving-stability lever on real engines and the memory-equivalence reading is the whole story (a sentence CARTA can cite). If dead by $H\leq 0.7$: the warm cost of context is decode attention, and the cached-price bills understate what compaction saves on a healthy engine by that factor.
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-06's killing_experiment.kills_if; expected result on record: Judgment 0.5: $R_{c}$ in 1.7-2.2, $H$ in 0.85-1.1 on the trace-fitted shape, the rescue arm returns hits in 3 of 3 seeds with first sustained hits 6,000-14,000 s after the switch and the raw controls trapped 2 of 2, the threshold check trapped 2 of 2. Judgment 0.2: $R_{c}$ in 1.4-1.7 (the per-request overhead larger than the model's $a$ on our rental) with the rescue still 2-3 of 3. Judgment 0.2: rescue in at most 1 of 3 although $R_{c}\geq 1.7$ (engine-model gap: the switch's summarizer request

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: three communities pricing one policy in three units without noticing (quotes above); the card's own controller benchmark with no context-side arm and the sentence 'growing contexts require between-turn pausing to recover active collapses'. Who pays: self-hosted agent fleets (enterprise coding agents, RL rollout services, supercomputing centres per SALT's abstract) choosing between shedding, parking and a context policy; harness builders setting compaction ceilings (Claude Code's auto-compact, OpenHands condensers, Hermes/OpenClaw per Contexture) who today set them by quality and token price; the trap theorists, who gain a lever that moves $\lambda_{c}$ itself rather than the load.
- **Impact ceiling:** **floor**: A three-ruler table on one engine and the rescue result, cited by the card's successors and by CARTA's as 'compaction moves the recovery edge by the all-miss ratio, not the footprint ratio'. Requires Steps 1-2. Judgment 0.55.; **middle**: Serving papers report compaction gains in all-miss units beside throughput; the trap benchmark's next version carries a compaction-rescue arm; one harness (OpenHands or Hermes) exposes a load-driven ceiling. Requires the rescue in 3 of 3 and $R_{c}\geq 1.7$. Judgment 0.25.; **ceiling**: The cost line adopts a fleet-capacity column beside token price (2611.22238's six-point checklist gains a seventh), and 'compaction is admission control' becomes the stated design rule for self-hosted agent serving. Requires a second group reproducing the rescue on a second engine (vLLM) and a real harness. Judgment 0.08.
- **Relevance:** L3 (lane sentence: 'compaction as a serving and cost lever', 'prefix and KV-cache reuse', 'the true cost structure of agentic workloads'): direct. L4 (compaction): the consumer side, a column its cost analyses lack. Routes: Lloyd / Netravali / Tri Dao (systems): a measurement with a recipe consequence on public engines. Industry: self-hosted agent fleets and RL rollout services. Jacob's edge: a napkin identity ($W_{h}$ flat in context, $W_{m}$ quadratic in horizon; Theorem 1 reads only $W_{m}$) checked by a $0 computation and a rented-GPU test; numerics and limits, no ML background needed. Zero for L1, L2 (the rollout version is MISA-T's and QwenKeep's territory and is not pursued), L5.
- **Kill probe:** 85 GPU-h on one rented A100 (about $170 at $2/h; about $60 on an A40 with its own recalibration), 3 weeks; dead if measured $R_{c}<1.4$, if the rescue returns hits in at most 1 of 3 seeds while the model predicts return within 15,000 s, or if the warm ratio $H$ falls below $1.25/R_{c}$.
- **Density and ownership:** arXiv API 2026-12-20 (export.arxiv.org, max_results 50, newest first; four of six calls returned on the first attempt, two after 429 retries, the rollout-words query twice refused): Q0 id_list of 10 occupants fetched in one call; Q1 concurrent twin (prefix cache / KV cache AND collapse / thrashing / trap / overload / surge AND agent / multi-turn): 34 hits, 8 on target (the five trap papers, CARTA 2612.14381, MARS 2604.26963, CONCUR 2601.22705); Q2 queueing role words (admission control, session cap, stability threshold, all-miss, bistable, metastable, hysteresis, busy period, re-entrant, stability region): 21 hits, 9 on target (the five trap papers, CARTA, MARS, CONCUR, Metronome 2607.02640); Q3 claim words (compaction / context compression / context management / summarization / context length AND prefix cache / KV cache / radix AND serving / throughput / admission / stability / capacit…
- **Why now:** Theorem 1 with printed calibration constants (2026-12-17) made $R_{c}$ a napkin number; CARTA's memory-equivalence (2026-12-09) and the cost line's cached-price verdicts (2026-10-10, 2026-11-17) printed the other two rulers within ten weeks; the workload is fully parameterized in Table 7 so no release is awaited.
- **Register, and what it is not:** Measurement with a recipe consequence on public engines, plus an identity. It is not a new compaction method (the policy is the plainest summarize-at-a-ceiling), not CARTA's method on a new benchmark (CARTA preserves cached prefixes and runs closed cohorts under caps; this breaks prefixes and measures open-loop edges), not a tenth controller for Table 3 (the rescue arm is the probe of a unit claim, scored by whether hits return, not by goodput), not a claim about task quality (synthetic tokens; the quality price of a 12k ceiling is CARTA's and 2508.21433's question), and not a claim about provider-billed agents (where the fleet's capacity is the provider's problem and the cost papers' unit is the right one for the customer).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-06 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-06 | Compaction is invisible on a healthy engine and decisive in a collapse: its serving value is the all-miss work it remov… | 85 GPU-h on one rented A100 (about $170 at $2/h; about $60 on an A40 with its own recalibration), 3 weeks; dead if measured $R_{c}<1.4$, if the rescue returns hits in at most 1 of 3 seeds while the model predicts return within 15,000 s, or… | killed | killed |

## Kill search

### Concept level (CL-W51-06) — killed (2026-12-20)

### C-W51-06 — killed (2026-12-20)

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

- 2026-12-20 — claim open: W51 claims stage (bottom-up): born from C-W51-06; rank 10 (after the five open claims of W45-W46); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-06.md): killed; gate: Gate 2 (both routes: the first clause is Theorem 1 restated with the compacted cost schedule as its input; the in-trap switch is a rate cut in all-miss units that the card's Table 1 ran; CARTA App. D.1/F.2 prints the miss-cost ruler beside its memory equivalence), with two Gate 0 premise defects (the warm-work…
- 2026-12-20 — C-W51-06 killed: W51 kill search of CL-W51-06 (data/reports/2026-W51-kill-CL-W51-06.md): killed; Gate 2 (both routes: the first clause is Theorem 1 restated with the compacted cost schedule as its input; the in-trap switch is a rate cut in all-miss units that the card's Table 1 ran; CARTA App. D.1/F.2 prints the miss-cost ruler beside its memory equivalence), with two Gate 0 premise defects (the warm-work band dr…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-06`, version 2)
- probe `C-W51-06`: `data/candidates/2026-W51.jsonl`
