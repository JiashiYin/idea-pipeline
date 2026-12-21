# The prefix-cache trap of agentic serving is a metastable state with a barrier, not a load threshold: at a fixed working-set-to-capacity ratio the spontaneous time-to-trap grows exponentially with the active-session count, so the one-GPU testbeds (14-90 sessions) sit where traps are spontaneous and a pool ten times larger at the same ratio does not trap on its own inside a deployment horizon.

`CL-W49-06` · lane **L3** · status **killed** · rank None · position both · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 2B; Gate 0; Gate 6. Next action: see First steps.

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

### Concept level (CL-W49-06) — killed (2026-12-06)
The claim's mechanism and its horizon-bounded measurement are the occupants' own: 2611.08902 App. E.4 defines its window by 'fluctuations can carry N past n_2 without a burst, and an experiment sees only escapes within its horizon', measures the from-empty edge at four pools on one GPU (Table 13: edge/peak 0.74 at 150k rising to 0.93 at 956k), predicts it with 'a one-dimensional diffusion of the demand' (H2) and the burst-response probability with H3 (bursts 25-200), and cites Carleial-Hellman 1975, Courtois 1975, Nelson 1987, Dong 2022; 2611.13412 writes 'leaves the good state on rare large fluctuations of its own arrivals' and times spontaneous degradations by load; 2611.02543 cites Gibbens-Hunt-Kelly 1990 and maps trap frequency by base load and surge size (Fig. 7). The Freidlin-Wentzell escape-probability treatment of metastable failures is in print (2510.03551) and the exponential-…
Full record: [`data/reports/2026-W49-kill-CL-W49-06.md`](../../../data/reports/2026-W49-kill-CL-W49-06.md).
**Occupied by:** 2611.08902 (mechanism, horizon-bounded edge at four pools, H2 diffusion, H3 burst probability); 2611.13412 (fluctuation reading, spontaneous degradation times); 2510.03551 (escape probabilities for metastable failures); 2008.08691 and 2201.03273 (exponential exit time as a theorem)
**Why not done before:** The owners have it and have measured it in horizon form; the un-run step (a fit of ln T to population across pools) is not a function of the population at fixed W/C on one GPU, and the occupants name the longer-horizon measurement as their own next step ('a longer horizon could find a lower edge'); the record's citation-gap why-now is false on both occupants' bibliographies
Closest neighbors (one-sentence trick; one-line difference):
- `2611.08902` Inside the Trap: A Renewal Law for Prefix-Cache Collapse in LLM Agent Serving — Idealize the trapped engine as a fluid FIFO server where every turn misses, prove its cycles obey a renewal recursion, and bracket the good state's window between the all-miss capacity and a measured from-empty edge predicted by a one-dimensional diffusion of… *Difference:* none for the mechanism, the horizon-bounded spontaneous time-to-trap and its pool dependence (Table 13, four pools) — occupied; not done: an exit-time distribution or the exponential law stated as such
- `2611.13412` Bursts That Outlast Themselves: Persistent Degradation in Prefix-Cached Agent Serving — Pair identical base workloads with and without a five-minute burst on vLLM and SGLang and show only the burst arm degrades persistently (9 of 12), with a first-order balance condition for drainage. *Difference:* none for the reading ('leaves the good state on rare large fluctuations of its own arrivals'; spontaneous degradations timed by load) — occupied; no pool scan
- `2611.02543` When Cache Pressure Becomes a Trap: Metastability in Agent Serving — Count tool-idle sessions' context as cache demand; a fluid model with a stable and an unstable equilibrium names vulnerable deployments; Basin admits by predicted peak context. *Difference:* occupies the fluid barrier and its load dependence, the trap-frequency map by base load and surge size (Fig. 7, simulated), the H100-to-H200 relative-trigger statement, and cites GHK 1990 and Carleial-Hellman 1975; no exit time
- `2510.03551` Formal Analysis of Metastable Failures in Software Systems — Compile a request-response server program into a CTMC, define metastability by escape probabilities and the eigenvalue cluster near zero, and compute recovery (hitting) times. *Difference:* the Freidlin-Wentzell step for metastable failures in the systems community; no population-scaling law; retries and timeouts, not caches
- `2008.08691` Metastability in Loss Networks with Dynamic Alternative Routing — Prove three phases of the GHK loss network in the traffic intensity, with mixing time exponential in the number of links inside the metastability phase, and that trunk reservation removes it. *Difference:* the claim's law as a theorem on the field source's model; pre-window precedent
*Search degraded:* s2 skipped; conference exports not built; OpenReview AgentKV page blocked (PROVENANCE_REQUIRED); Q4, Q6, Q7 density counts carry generic-token query defects (recorded)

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

- 2026-12-06 — claim open: born W49 claims stage (bottom-up, from the S11xF7 import): the trap as a metastable state with a population-scaled barrier; concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 14; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)
- 2026-12-06 — claim killed: concept-level kill search (data/reports/2026-W49-kill-CL-W49-06.md): killed — 2026-12-06 concept-level kill search: killed at Gate 2B (2611.08902 App. E.4 / H2 / Table 13 and 2611.13412 state and measure the fluctuation escape and its pool dependence), Gate 0 (fixed W/C on one GPU is not the self-similar invariant; the $0 chain gives a flat time-to-trap under the probe's protocol and no equilibri…
- 2026-12-20 — claim killed: W51 scoop watch: 2612.29390 (2026-12-17) proves the stability dichotomy (above lambda_c = mu_* lambda_miss the trap is certain, no barrier; below it the empty state recurs), proves lower bounds on the burst-free time to a first live eviction (App. E.2-E.3) and a post-burst trapping probability bound (E.5, E.9), measures the burst dose-response ladder in absolute session units (0 of 5 at 25 sessio…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-06`, version 4)
