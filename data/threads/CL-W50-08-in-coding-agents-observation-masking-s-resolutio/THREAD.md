# In coding agents, observation masking's resolution loss comes from the short tool outputs it hides, not from the long ones it saves tokens on: a keep-ten window that never masks outputs under 200 tokens recovers at least two thirds of the keep-ten rule's loss at no larger cumulative context.

`CL-W50-08` · lane **L4** · status **thought** · rank — · position both · refreshed 2026-12-13

## Status

A thought from `/capture`: not yet graded against the gates; its kill search has not run. Failing gate: none recorded. Next action: see First steps.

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
| C-W50-05 | Short outputs, not long ones: where observation masking's resolution loss lives, by a length-floored window and a lates… | 25 GPU-h, about $100, 8 days; dead if $H < 0.04$, or if neither exemption recovers half of $H$, or if the floor recovers it while masking short results alone does no harm (interaction). | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W50-05** (Sunday run), or run `/kill C-W50-05` in a session.
2. If it survives: `/redteam C-W50-05`, then the probe as pre-registered — 25 GPU-h, about $100, 8 days; dead if $H < 0.04$, or if neither exemption recovers half of $H$, or if the floor recovers it while masking short results alone does no harm (interaction).
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- (none pending)

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-13 — claim thought: W50 claims stage: filed as a thought — third L4 claim this week (quota two) and the closest of the week's claims to L4's out_of_scope ('another compaction recipe'): it is a controlled comparison with a one-parameter mechanism, but the consequence is a recipe; its concept-level kill search runs this week within the kill budget; Jacob's `promote` opens it

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-08`, version 1)
- probe `C-W50-05`: `data/candidates/2026-W50.jsonl`
