# On long-horizon casework the per-event rate at which an agent's carried value goes wrong is set by how many other cases its turn handles and is flat in the case's own age, so the rise of wrong values with depth that 2612.11030 reports is a load curve read along time.

`CL-W50-05` · lane **L4** · status **killed** · rank — · position both · refreshed 2026-12-13

## Status

Killed — see the kill section. Failing gate: Gate 2B (both halves of the headline are the stated position of a community: breadth moves the error rate — CORPGEN 2602.14229, Switch-SWE 2611.02017, 2409.20222, 2402.18216, 2509.19517, 2611.26346; hazard flat in age — 2609.19113 verbatim and 2609.01660's one-parameter geometric law); Gate 0 on the headline's 'so' clause (contradicts the record's own step 0) and on the step-0 fit (one parameter to one point with a guessed exposure). Next action: see First steps.

## The claim

- **Headline:** On long-horizon casework the per-event rate at which an agent's carried value goes wrong is set by how many other cases its turn handles and is flat in the case's own age, so the rise of wrong values with depth that 2612.11030 reports is a load curve read along time.
- **Current belief (the field's):** Age: the seed, 'Carry failures rise with depth' and 'the rise holds at both breadths that have deep actions (Table 16)' (sec. 3.2), 'The other models act on wrong values, more often at greater depth' (sec. 6); 2609.01660 (abstract fetched 2026-12-13): 'Task success follows a geometric law governed by a single per-step reliability parameter, which rises with model scale', 'Degradation is driven by step count rather than context length', measured with one task per run; 2509.09677 (abstract fetched 2026-12-13): 'the per-step accuracy of models degrades as the number of steps increases', with 'a self-conditioning effect' from the model's own earlier errors in context. Load as context: CORPGEN 2602.14229 (abstract fetched 2026-12-13): CUAs 'degrade from 16.7% to 8.7% completion as load scales 25% to 100%' through 'context saturation (O(N) vs O(1) growth), memory interference', remedied by 'sub-agent isolation'; 2409.20222 (abstract fetched 2026-12-13): 'LLMs in general perform well on single-task interactions, but they struggle on the same tasks when they are interleaved', with no per-step rate. No source puts breadth and age on separate axes of a per-event rate.
- **If true:** If breadth and not age: the per-step reliability that 2609.01660 projects onto production horizons is a per-(model, events-per-turn) number, and reliability budgeting is indexed by breadth; the seed's depth curve is re-read as $1-(1-q(\lambda))^{n-1}$ with $q$ a load parameter; the recipe for long-horizon casework is to bound the events a turn handles (batching within one session), which costs calls and no context, ahead of use-time source checks (the seed's recommendation) and sub-agent isolation (CORPGEN's). If age and not breadth: the horizon law holds with breadth as a nuisance, the hazard-by-exposure curve is the footnote, and the seed's use-time check is the right lever. If context and not events (step 2): CORPGEN's context-saturation diagnosis is confirmed on an exact-reference testbed, which is a footnote they would cite.
- **If false:** If the probe comes out the field's way: Judgment 0.55 that $\rho_\lambda(d) \ge 1.5$ at every $d$ for GLM (breadth moves the hazard), with the point estimate near 2 to 3 at $d = 0.7$ from Table 16's 1.9/7.8/10.8 read as mostly breadth; judgment 0.5 that $\rho_n(\lambda) < 1.5$ at every $\lambda$ (hazard flat in age) given that a constant $q$ already fits the printed depth curve; judgment 0.6, conditional on the breadth effect, that $\ga

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the seed's open design, 'checking what an agent holds against its source when it is used' (sec. 4), priced at 'a check without freed context is paid in missed actions'; 2609.01660's 'reliability budgeting in place of aggregate pass-rate metrics' for 'teams responsible for agent orchestration and reliability at scale'; CORPGEN's load degradation 'consistent across three independent implementations'. Who pays: anyone deploying one agent over many open threads (case handling, inbox agents, ticket queues) who must choose between batching, isolation and source checks; the seed's authors, whose Table 16 holds the unread axis; 2609.01660's authors, whose reliability parameter is indexed by this result.
- **Impact ceiling:** **floor**: A hazard table (two models, nine cells, two seeds) with the geometric-law fit and the breadth and age ratios on an exact-reference testbed; cited by the seed's v2 and by the horizon-law line as the breadth control. Requires step 1. Judgment 0.6.; **middle**: The per-step reliability parameter is reported per events-per-turn, and long-horizon evaluations state their breadth beside their horizon; batching within a session enters the recipe set beside isolation. Requires the breadth result on both models and step 2 favouring events over context. Judgment 0.2.; **ceiling**: Long-horizon reliability is modelled as a two-axis hazard (breadth, age) across testbeds, and a harness default caps events per turn. Requires the middle result reproduced on a second testbed by a second group. Judgment 0.05.
- **Relevance:** L4 (self-written and carried state measured for what it costs): direct, the carried value is the lossy message the agent writes to its next turn. L1 (attribution of outcome variance; benchmark validity): direct, a horizon-law parameter shown to be a protocol property of breadth. L3: the batching recipe trades calls for context, a cost lever, indirect. L2: zero. L5: zero. Narasimhan route: the reliability-parameter reading. Industry: direct for inbox and case-handling agents. Jacob's edge: a one-parameter survival identity and a two-factor identification; no domain background assumed.
- **Kill probe:** About $360 of API, 0 GPU-h, 10 days; dead if the breadth ratio is under 1.5 at every $d$, or the age ratio is 2 or more at two of three $\lambda$, or (consequence clause) the matched-context arm equals the all-cases arm.
- **Density and ownership:** arXiv API, 2025-12-13 to 2026-12-13, sorted by date: the breadth community's words (interleaved / concurrent tasks / task switching / task interference / multiple tasks AND agent AND long-horizon / multi-session / breadth) returned 82 hits, generic tokens, with CORPGEN 2602.14229 the one on target; the horizon community's words (per-step accuracy / self-conditioning / long-horizon execution / compounding errors / error accumulation AND agent AND state / memory / bookkeeping) returned 235 hits, with the occupants reached by id_list (2609.01660, 2509.09677). Owners: the seed's authors (NTU, Bo An), who hold the testbed, the grid and Table 16 and name GLM and Opus interventions as future work; 2609.01660's authors, who hold the geometric law with trajectories released. Their own limitation words: the seed, 'The compaction and rebuild interventions cover Terra/Codex, and the record interven…
- **Why now:** The testbed and byte-exact tapes released 2026-12-07; the grid run on the two models that cannot show the effect; Table 16's unread axis; 2609.01660's single-parameter law (2026-08-31) as the asserter to test against.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W50-03 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W50-03 | Wrong held values are born under breadth, not age: the per-event hazard of a carried value against how much else is open | About $360 of API, 0 GPU-h, 10 days; dead if the breadth ratio is under 1.5 at every $d$, or the age ratio is 2 or more at two of three $\lambda$, or (consequence clause) the matched-context arm equals the all-cases arm. | killed | killed |

## Kill search

### Concept level (CL-W50-05) — killed (2026-12-13)
The breadth half of the headline is the measured position of six papers in two communities (CORPGEN's 16.7 to 8.7% completion as load scales 25 to 100%; Switch-SWE's 11.5-point matched switched-session gap with 'cross-task requirement confusion and loss of task state'; 2409.20222's interleaving drop; 2402.18216's task-switch interference; 2509.19517's cognitive-load import with 'Context Saturation' and 'Attentional Residue' and a per-%-load slope; 2611.26346's 'cross-topic constraint bleed'), and the age half is in print at breadth one in the community the claim named as its opponent (2609.19113: 'Per-round failure rates are flat across the horizon'; 2609.01660's single per-step reliability parameter is a constant hazard, so 'degradation is driven by step count' is a cumulative-curve sentence the record misread as a rising hazard; the contested asserter is 2509.09677's self-conditioning…
**Occupied by:** ['2611.02017', '2609.19113', '2602.14229', '2609.01660', '2509.19517', '2612.11030']
**Why not done before:** The owners have it and read it the other way: the seed printed the joint table (Table 16), named the day-bin confound in its caption, read the depth direction its thesis needed, and ran the load grid on the stack that stops and the stack with zero carry failures; their fact table was built for depth and now carries exposure in events per action, so the joint hazard is a groupby for them. Why now is the 2026-12-07 release, for the owners as much as for anyone. Not 'no reason'.
Closest neighbors (one-sentence trick; one-line difference):
- `2612.11030` Remembering Is Not Being Right (the seed) — Replay a fixed email tape whose state machine fixes every required action, place each failure on its first broken link, and set depth and breadth by separate knobs. *Difference:* none for the breadth axis as a confound — Table 16's caption gives the day bins and Figure 10's caption concedes 'time, event type, state and workload co-vary'; the text reads the depth direction only; runs unreleased; its analysis code carries exposure in ev…
- `2611.02017` Switch-SWE: Do Coding Agents Hold Focus When Switching Between Unfinished Tasks? — Pair each focus task with a matched uninterrupted session and a session interleaving stages of other unfinished tasks, and score only the final focus patch with executable verifiers. *Difference:* none for 'breadth moves the error rate' in matched-pair form (11.5-point gap, 'cross-task requirement confusion and loss of task state'); task-level, no per-event hazard, no age axis; its context-selection module recovers 5.5-15.5 points under fixed interleav…
- `2609.19113` Playing log(N)-Questions over Wikipedia Abstracts: How Per-Round Errors Compound Under In… — Play a two-agent binary-question game at horizons 2 to 10 and fit the win rate to p^(log2 N). *Difference:* none for 'hazard flat in age' — 'Per-round failure rates are flat across the horizon' verbatim, at breadth one
- `2609.01660` How Fast Do Agents Rot? — Fit task success over five horizons on nine models to a geometric law with one per-step reliability parameter and bound the context to separate step count from context length. *Difference:* the claim's named opponent is a constant-hazard model; its bounded-context control (decay steepens) is step 2's control at breadth one with the opposite sign to the claim's expectation; breadth never varied
- `2602.14229` CORPGEN — Run computer-use agents over 45+ interleaved tasks and raise the load from 25% to 100%. *Difference:* none for the breadth effect and the recipe (sub-agent isolation = arm B); no per-step rate, no exact reference
*Search degraded:* s2

### C-W50-03 — killed (2026-12-13)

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

- 2026-12-13 — claim open: W50 claims stage: born bottom-up from C-W50-03 (about $360 API, 0 GPU-h, 10 d on the released testbed); concept-level kill search queued
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-05.md): killed; gate: Gate 2B (both halves of the headline are the stated position of a community: breadth moves the error rate — CORPGEN 2602.14229, Switch-SWE 2611.02017, 2409.20222, 2402.18216, 2509.19517, 2611.26346; h; The breadth half of the headline is the measured position of six papers in two communities (CORPGEN's 16.7 to…
- 2026-12-13 — C-W50-03 killed: W50 kill search of CL-W50-05 (data/reports/2026-W50-kill-CL-W50-05.md): Its claim is killed at Gate 2B on both axes and Gate 0 on the step-0 fit; the $0 step 0 the record implied has no object (runs unreleased); the only unoccupied piece, the matched-context arm C (events per turn vs context size), has asserters on both sides (2609.01660, CORPGEN, Switch-SWE) and is detached as a thought for /cap…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-05`, version 2)
- probe `C-W50-03`: `data/candidates/2026-W50.jsonl`
