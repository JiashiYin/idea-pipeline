# In coding agents, observation masking's resolution loss comes from the short tool outputs it hides, not from the long ones it saves tokens on: a keep-ten window that never masks outputs under 200 tokens recovers at least two thirds of the keep-ten rule's loss at no larger cumulative context.

`CL-W50-08` · lane **L4** · status **killed** · rank — · position both · refreshed 2026-12-14

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result in print on the card's own forks — CARTA's price keeps nothing over 224 tokens and resolves 71.7% vs 72.6% vs 61.3% keep-10 — and shipped as the default of the harnesses the if_true names: Hermes _PRUNE_MIN_CHARS = 200 plus dedup-keep-newest plus exit-code stubs, OpenDev's 100-character verbatim floor, OpenClaw's 4,000-character soft-trim); Gate 4 behind it (mechanism contradicted by CARTA's clearing arm, CARTA App. H 'Length moves p little', and the $0 census); Gate 6 solo (deployed code). Next action: see First steps.

## The claim

- **Headline:** In coding agents, observation masking's resolution loss comes from the short tool outputs it hides, not from the long ones it saves tokens on: a keep-ten window that never masks outputs under 200 tokens recovers at least two thirds of the keep-ten rule's loss at no larger cumulative context.
- **Current belief (the field's):** That the keep-$k$ rule's harm needs a model to fix. CARTA sec. 3.3: 'A fixed retention window does not account for a result's length, its likelihood of being needed again, or the cost of another request in the current session. CARTA instead prices each tool result using its expected contribution to cumulative context tokens over the rest of the session.' — a 30-value logistic fit (App. H: 'In total, the fit has about 30 values.'). Contexture (2611.26980) abstract: 'observation masking loses 3-28 points' and its remedy is provenance ('mark tokens superseded by later operations ... as removable') with residency-aware timing. TRACER (2608.29363) abstract: 'Existing compression strategies typically allocate retention budgets without accounting for the downstream consequences of removing individual tool outputs' — remedy a REINFORCE policy. Lindenbauer et al. (2508.21433) abstract: keep-ten masking 'halves cost relative to the raw agent while matching, and sometimes slightly exceeding, the solve rate of LLM summarization' — no harm to fix. 2606.00408 (search agents): 'masking removes observations the model has largely stopped attending to and pages the agent rarely re-opens' and fails 'when masking removes evidence the model would otherwise have used' — a regime map, no length split. None runs the window with a length floor.
- **If true:** If the floor recovers the loss: every harness that ships a keep-$k$ history processor (SWE-agent `LastNObservations`, the Hermes and OpenClaw variants Contexture names, OpenHands' condenser) adds a length floor and keeps its token saving; CARTA's plan becomes a two-number rule (window, floor) with no fit, so the serving lever is shippable by any harness without the 145-session calibration; 2611.22238's cost-optimal break-even rule, which already 'favours removing large blocks early and leaving small or late ones', is also the quality-safe rule, so the billing and the behaviour arguments converge on one default; and the card's $-4.3$ [$-13.0$, $+3.6$] held-out interval is replaced by a paired interval at $n = 500$. If the latest-copy exemption recovers it instead: Contexture's liveness reading holds for masking too, and the recipe is provenance, not length. If neither: the window is too short for this regime and the harm is a keep-$k$ curve, which is the next probe.
- **If false:** If the probe comes out the field's way: Judgment 0.5 that the surprising way holds (the floor recovers at least two thirds of an $H \ge 0.04$ loss, keep-3-with-floor is within 2 points of no masking, masking short results alone reproduces at least half the harm): the card's price keeps 2% of the tokens that mask-every-older-result removes (sec. 5.5), mostly short results (App. H), and loses nothing, while the keep-ten rule keeps 8% more

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: CARTA's 'The quality intervals do not establish equivalence to no compaction.' (sec. 5.5) and its $-11.3$ [$-20.5$, $-1.9$] for keep-ten against $-0.9$ for its price on the same 106 forks (Table 11); Contexture's '3-28 percentage points of accuracy loss across all configurations' for keep-ten (abstract); Lindenbauer's 'matching' (2508.21433); TRACER's compression-consequence gap. Who pays: every harness with a masking default (SWE-agent, mini-SWE-agent, OpenHands, Hermes, OpenClaw), every serving-lever paper that needs a quality study beside its throughput number (CARTA, Contexture, Aggron, MORI), and the billing line (2611.22238) whose cost-optimal rule is size-based.
- **Impact ceiling:** **floor**: A paired table at $n = 500$ on one model and harness: $H$, $R_{A_2}$, $R_{A_5}$, $\kappa$, $\sigma$, $\ell$ and the three-way split of extra steps, cited by CARTA's and Contexture's v2 and by harness maintainers choosing a window. Requires step 1. Judgment 0.6.; **middle**: Harnesses ship a length-floored window as the default masking rule; serving papers report masking's quality by length class; the re-fetch price and the provenance tracker are read as refinements of a one-parameter rule. Requires the surprising way on two models or two harnesses. Judgment 0.2.; **ceiling**: 'Keep the short ones' becomes the stated mechanism of observation masking's harm across coding, search and enterprise agents, and context-management papers are required to report the length composition of what they remove. Requires the middle result reproduced in a second domain (2606.00408's search scaffold). Judgment 0.05.
- **Relevance:** L4 (every lossy message an agent writes to its future self, measured for what it costs): direct; the harm of the field's simplest compaction, attributed. L3 (compaction as a serving and cost lever): direct; the plan behind CARTA's engine work becomes a fit-free rule, and the token saving per arm is the serving operator's input. L1 (cost accounting, scaffold sensitivity): indirect, a scaffold parameter's effect at a resolvable $n$. L2 (compaction as a training problem): indirect, which placeholders a rollout policy trains under. L5: zero. Routes: product teams and harness maintainers direct; the systems route (Netravali, Lloyd) through the serving lever; Narasimhan weak. Jacob's edge: none required beyond a paired factorial design and a power calculation; this is not a numerics or GPU result, and the record says so.
- **Kill probe:** 25 GPU-h, about $100, 8 days; dead if $H < 0.04$, or if neither exemption recovers half of $H$, or if the floor recovers it while masking short results alone does no harm (interaction).
- **Density and ownership:** arXiv API 2026-12-13, last twelve months, role words of the harness community (observation masking / observation pruning / history processor / tool output(s) / environment outputs / old observations / observation truncation) AND (length / long / short / truncation / size / large) AND agent AND (context / compaction / masking / pruning / compression): 68 hits; on target 2606.00408 (regime map and mechanism for search agents, released scaffold and trajectories), 2508.21433 (keep-ten versus summarization, released), 2608.29363 (TRACER, learned per-tool retention), 2604.04979 and 2609.26121 (pruning inside a long output), 2609.36319 (StateTape, write-conditioned staleness), 2611.06500 (latent tool outputs), 2610.36114 (attrition in harness pipelines); none runs a length-floored window. Owners: CARTA's authors hold the 106 forks, the price's per-result decisions (Fig. 20) and the rolling-mas…
- **Why now:** CARTA (2026-12-09) and Contexture (2026-11-26) both print keep-ten's harm on the same two weeks and prescribe a fitted price and a provenance tracker; the card's App. H shows the price's kept set is 2% of the tokens and mostly short results; Qwen/Qwen3.5-27B is ungated and mini-SWE-agent is released, so the card's quality protocol is reproducible solo at 25 GPU-h.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W50-05 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W50-05 | Short outputs, not long ones: where observation masking's resolution loss lives, by a length-floored window and a lates… | 25 GPU-h, about $100, 8 days; dead if $H < 0.04$, or if neither exemption recovers half of $H$, or if the floor recovers it while masking short results alone does no harm (interaction). | killed | killed |

## Kill search

### Concept level (CL-W50-08) — killed (2026-12-13)
The claim's expected result — a rule that keeps short results and masks long ones loses nothing at the keep-ten token saving — is CARTA's price on the same 106 forks ('The price model mainly retains short results'; 'No result that the price keeps on these forks is longer than 224 tokens'; 71.7% vs 72.6% pooled, 68.6% vs 72.9% vs 65.7% keep-10 on the 70 held-out forks, recovered share 0.92 pooled and 0.40 held out), and the recipe consequence (a length floor on keep-k) is shipped by the harnesses the claim names as consumers (Hermes context_compressor.py: _PRUNE_MIN_CHARS = 200, proactive_prune_min_result_chars = 8000, dedup that 'keeps the newest full copy', placeholders carrying exit code and line count; OpenDev 2603.05344: 'short outputs (<= 100 characters) are retained verbatim'; OpenClaw: soft-trim only over 4,000 characters; Cline: duplicate-read notice). The mechanism ('the loss l…
**Occupied by:** ['2612.14381', 'hermes-agent:agent/context_compressor.py@29112bef', '2603.05344', '2508.21433']
**Why not done before:** the owners have the logs and the harness builders have the rule: the floor was done as engineering (Hermes 200/8,000 chars, OpenDev 100 chars, OpenClaw 4,000 chars, Anthropic clear_at_least) and never measured against a window; the two papers that measured the window's harm (CARTA, Contexture) read it as re-fetch cost and liveness and had their own remedies to evaluate; the paper that measured keep-10 at n = 500 found no harm to attribute on four of five models; and the mechanism is not what the claim says (p flat in length; clearing hides short results and loses nothing; re-fetched masked outputs are the long ones)
Closest neighbors (one-sentence trick; one-line difference):
- `2612.14381` CARTA (the seed) — Plan which old tool results to blank while a session waits on its tool, admit new sessions as if the plan were applied, apply it only once the cache is gone; the price masks a result when its savings beat p times the re-fetch cost. *Difference:* none — occupied for the expected result: the price keeps nothing over 224 tokens on held-out forks and resolves 71.7/68.6 vs 72.6/72.9 vs keep-10 61.3/65.7; clearing (keep-3, hides short results too) loses 0.9; App. H: 'Length moves p little'; what it lacks i…
- `hermes-agent:agent/context_compressor.py@29112bef` Hermes context compressor (NousResearch; the file Contexture cites) — Dedup identical tool results keeping the newest, replace non-tail results over a character floor (200 default, 8,000 proactive) with a 1-line stub carrying exit code and line count. *Difference:* none for the recipe — the floor, the latest-copy exemption and the status placeholder are shipped and unmeasured against a window
- `2603.05344` OpenDev: Building Effective AI Coding Agents for the Terminal — Five-stage compactor by context pressure over tool results reduced at creation: short outputs (<= 100 characters) retained verbatim, longer ones report line counts. *Difference:* none for the floor as a design; no controlled comparison
- `2508.21433` The Complexity Trap — Keep the last ten observations and placeholder the rest in SWE-agent; halves cost and matches LLM summarisation. *Difference:* the probe's kill (a) in print: |H| < 0.04 at n = 500 on four of five models; release holds full .traj files (census run)
- `2611.26980` Contexture — Trace each context token to its tool operation, mark superseded tokens removable, let the runtime decide when removal pays. *Difference:* keep-10 at 3-28 points of loss attributed to liveness; no length split, no floor arm
*Search degraded:* s2

### C-W50-05 — killed (2026-12-13)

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

- 2026-12-13 — claim thought: W50 claims stage: filed as a thought — third L4 claim this week (quota two) and the closest of the week's claims to L4's out_of_scope ('another compaction recipe'): it is a controlled comparison with a one-parameter mechanism, but the consequence is a recipe; its concept-level kill search runs this week within the kill budget; Jacob's `promote` opens it
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-08.md): killed; gate: Gate 2B (expected result in print on the card's own forks — CARTA's price keeps nothing over 224 tokens and resolves 71.7% vs 72.6% vs 61.3% keep-10 — and shipped as the default of the harnesses the i; The claim's expected result — a rule that keeps short results and masks long ones loses nothing at the keep-te…
- 2026-12-13 — C-W50-05 killed: W50 kill search of CL-W50-08 (data/reports/2026-W50-kill-CL-W50-08.md): killed with the claim: step 0 ran at $0 on 1,000 released keep-10 runs and its pre-registered prior fired twice (re-fetched masked outputs longer, not shorter); kill (a) H < 0.04 at n = 500 is in print on SWE-agent for four of five models (2508.21433 Table 1); the expected result is CARTA's price on the same forks and the flo…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-08`, version 2)
- probe `C-W50-05`: `data/candidates/2026-W50.jsonl`
