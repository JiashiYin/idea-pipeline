# On DC-Bench the gap between what a memory holds and what the policy does with it is the policy's bias toward its no-history default, not lost information: with the whole history in context the policy overrides a wrong default on fewer than half of the histories, at one to four steps back as at twenty or more, and that bias is the same across memories while sensitivity is what ranks them.

`CL-W49-07` · lane **L4** · status **open** · rank 10 · position both · refreshed 2026-12-06

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** On DC-Bench the gap between what a memory holds and what the policy does with it is the policy's bias toward its no-history default, not lost information: with the whole history in context the policy overrides a wrong default on fewer than half of the histories, at one to four steps back as at twenty or more, and that bias is the same across memories while sensitivity is what ranks them.
- **Current belief (the field's):** The card paper reads the same-action failure as a failure of the memory or its use: 'Scoring each history separately can hide failures to distinguish histories that require different actions' (sec. 5.2) and 'Information that the reader can recover does not always lead to correct decisions. Because L1 and L2 use different models and prompts, these outcomes do not isolate the cause of each error.' (sec. 5.3); its README: 'An agent that ignores its history therefore scores 0 at L2.' The lane's nearest sentence reads use failure as a property of the written state: 'a configuration that preserves more recurring strings can still supply a less effective state for task continuation' (Compact-Bench 2610.31710, quoted in data/reports/2026-W47-kill-CL-W47-04.md sec. 3). The nearest decomposition in print is on personalisation, not agent history: 2609.34284 (abstract fetched 2026-12-06) locates the failure 'in the decision, which breaks once the model is also asked to answer' and finds 'a generation-induced Apply bias: merely stating an answer-generation objective shifts the decision score toward Apply while sensitivity is largely preserved'. No agent-memory paper found states a no-history default bias as the decision-level term. || The read-prompt consequence (C-W49-12's quoted position): The card paper fixes the decision prompt and reads the level as a property of the memory: 'testing whether the same memory supports recovery of decision-critical information and correct action selection' (sec. 1) and 'At L2, the agent receives the task, rules, memory, and current observation, without the L1 question or answer' (sec. 5.1); its event-log ablation is read as a memory-side limit: 'better recovery need not produce a comparable improvement in decisions' (sec. 5.5). The lane's recipes put the fix at write time: DC-Ledger 'retains it when it judges that changing the value would change the correct action' (sec. 4); ACON refines compression guidelines 'based on failure analysis of the agent' (2510.00615, quoted in the W47 kill record). The nearest read-side fix in print is on personalisation: 2609.34284's 'subtracting a single bias scalar, estimated on a held-out split, from the decision score at decoding time' (abstract fetched 2026-12-06).
- **If true:** Memory benchmarks report a policy-bias row (the no-history default's override rate) beside the paired accuracy, and rank memories by sensitivity with bias held fixed; the lane's 'memory loses what decisions depend on' finding (DC-Bench 27.9% paired accuracy, Compact-Bench, CL-W47-04's hindsight-need ruler) is split into a memory term and a reader term; one line in the read prompt (C-W49-12) moves the paired score more than the best-versus-second memory gap, so the decision level is graded with the reader named.
- **If false:** If the full-history policy overrides a wrong default on 60% or more of histories ($\omega_{\mathrm{full}} \ge 0.6$), or the bias spreads across LLM-written memories by more than 0.4: the paired ceiling is lost information after all, DC-Bench's reading stands, and the footnote is the oracle ceiling the release ships and the paper never states.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: DC-Bench sec. 5.3 ('do not isolate the cause of each error') and its Limitations ('their score difference does not directly count failures to use remembered information'); the README's oracle condition, computed as 'the ceiling' and unreported; 2609.34284's finding that a decision-stage bias with preserved sensitivity explains a failure other benchmarks score only at the output. Who pays: memory-method authors reporting an L2 number on DC-Bench (281 dataset downloads in the four days after release); benchmark owners (a bias column beside paired accuracy); policy trainers for whom the override rate is a training target.
- **Impact ceiling:** **floor**: A note with the decomposition table (override, retention, collapse, $d'$, $\beta$, oracle ceiling, by distance and type), cited by DC-Bench v2 and by the next memory paper that uses the benchmark. Requires step 1. Judgment 0.55.; **middle**: Paired decision benchmarks report sensitivity and bias separately, and a 'decision use' number carries the policy's override rate beside it; the lane reads 'recovered but not used' as a policy term. Requires the expected outcome and one further paired set or policy (C-W49-2612.01503-2 or a second model). Judgment 0.2.; **ceiling**: 'The agent does the default thing' becomes a named failure mode with the override rate as its ruler across agent benchmarks, moved by read-prompt or training fixes rather than by memory design. Requires the expected outcome, a prompt lever (C-W49-2612.01503-2) and a second model family. Judgment 0.05.
- **Relevance:** L4 direct: what a lossy message costs at the decision, with the policy's share removed; L1 direct: what a benchmark's decision level ranks; L2 indirect: the override rate as a training target. Routes: Narasimhan (tau-family tool-use agents show the same default-following on failed calls); HAL and evaluators (a bias column). Industry: direct for teams shipping a memory and reading L2-style numbers. Jacob's edge: a decomposition identity and bootstrap numerics, an afternoon of code. Zero for L3 and L5.
- **Kill probe:** $0, two days; dead if $\omega_{\mathrm{full}} \geq 0.6$, if the bias spread across LLM-written memories exceeds 0.4, if the distance gradient exceeds 20 points, or at step 0 if the default is undefined on more than 40% of pairs.
- **Density and ownership:** arXiv API 2026-12-06: signal-detection and response-bias words with agent and memory or history: 20 results all time, none on paired-history agent benchmarks; nearest 2603.14893 (SDT on LLM factual discrimination, temperature as criterion; abstract fetched) and 2609.34284 (apply bias in personalisation; abstract fetched). History-blind and default-action words with agent and memory: 9 results all time; 2612.05412 (2026-12-03, 'When Action History Overrides Vision', the reverse effect in game agents; title only) and 2606.22953 ('Plans Fade Fast'; title only). Owners: the DC-Bench authors hold the same files and reported Pair, One and Same but not the oracle ceiling or any bias term; CLR-Bench's base-model dependence (6% versus 58% naming the class; W48 kill record) is the lane's precedent that the policy sets a memory reading. Risk named: 'agents proceed past failed steps' is folk knowle…
- **Why now:** The release of per-history predictions for a no-history arm and an all-facts-stated arm beside fourteen memory conditions (2026-12-02); 2609.34284's decomposition form (2026-09-28); the card paper's own statement that the cause is unisolated (2026-12-01).
- **Register, and what it is not:** Measurement with a decomposition identity and a consequence (which owner the fix belongs to). It is not a new memory method, not the card's method on another benchmark, not a long-context position study, and not a claim that DC-Bench rankings predict task completion.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Premise numbers fetched from the card's full text: Pair Acc = $(1/N)\sum \mathbf 1[$both halves' predicted next action equal the programmed label$]$, $N = 800$ pairs (500 web, 100 each desktop / mobile / tool), multiple-choice; Magentic-One 27.9%, full history 41.7%, no history 0.0% (reported); rules-withheld ablation L2 37.7 -> 28.0 with L1 flat; Qwen3.8-27B writes memory and selects actions, Qwen3.5-9B the L1 reader, vLLM temperature 0, no training. Conditioning set: at temperature 0 each (memory, history) pair is one deterministic bit, so $\omega$, $\beta_\phi$ and $d'_\phi$ are properties… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: C-W49-11 at $0 with four pre-registered kill clauses on released files; C-W49-12 at 15 GPU-h; both outcomes informative. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B: a bias/sensitivity split of a memory benchmark's decision level, identifiable from the released per-pair predictions; pre-registered surprise: expected $\omega_{\mathrm{full}}$ 0.35-0.50 with $\delta_{\mathrm{full}} \ge 0.85$ and bias flat across memories (judgment 0.55) against the card's reading of same-action failures as the memory's; belief-changing either way (a reader row on every memory benchmark, or the lost-information reading grounded). |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Consumers: memory-benchmark owners (DC-Bench, Compact-Bench, CLR-Bench: a bias row and a reader-named decision level), memory-recipe authors (sensitivity is what they can move), the definitive spec. One community (agent-memory evaluation) must change a reported number: proper breadth. |
| G4 | mechanism and consequence | Mechanism: the L2 policy, shown two histories and a multiple-choice action set, falls back to the action it would take with no history unless the memory's evidence is strong enough to move it; the fallback is a property of the reader, the strength of the memory. Consequence: grade memories by $d'$ with the reader's bias reported, and tune the reader prompt before the memory. |
| G5 | durability; lab-adjacent | Durable (a signal-detection split applies to any paired memory benchmark); lab-adjacent (measurement register). |
| G6 | ownership, density, race window; position clause | Open until the kill search: the card is the occupant of the data; density on 'response bias / signal detection / history-blind default' returned 20 and 9 hits with 0 on paired-history agent benchmarks (mutate agent); the memory-evaluation community's role words (instance-specific, answer-bearing, decision utility) owed in the kill search. Race: DC-Bench's authors hold the release (2026-12-02) and the obvious next table. |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W49-11 | The default stays: splitting DC-Bench's decision level into the policy's bias toward its no-history action and each mem… | $0, two days; dead if $\omega_{\mathrm{full}} \geq 0.6$, if the bias spread across LLM-written memories exceeds 0.4, if the distance gradient exceeds 20 points, or at step 0 if the default is undefined on more than 40% of pairs. | proposed | — |
| C-W49-12 | Told what to check: whether one deviation-check line in the decision prompt moves DC-Bench's decision level more than t… | 15 GPU-hours, about $40, four days; dead under 5 points on both the full history and DC-Ledger; dead at step 0 on a failed reproduction. | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W49-11** (Sunday run), or run `/kill C-W49-11` in a session.
2. If it survives: `/redteam C-W49-11`, then the probe as pre-registered — $0, two days; dead if $\omega_{\mathrm{full}} \geq 0.6$, if the bias spread across LLM-written memories exceeds 0.4, if the distance gradient exceeds 20 points, or at step 0 if the default is undefined on more than 40% of pairs.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-06 — claim open: born W49 claims stage (bottom-up): card 2612.01503 via a bias/sensitivity split; $0 probe on the release; concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 10; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-07`, version 2)
- probe `C-W49-11`: `data/candidates/2026-W49.jsonl`
- probe `C-W49-12`: `data/candidates/2026-W49.jsonl`
