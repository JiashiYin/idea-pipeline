# On DABStep's hard split a sixth of the tasks (the 60-of-378 'delta' template family: 'imagine the merchant changed its MCC code ... delta') is capped at 0.42 for every one of the top twenty public systems that score 0.95-1.00 on the other fee families, which reads as a reference-key or convention defect in the benchmark and not as an ability gap.

`CL-W50-09` · lane **L1** · status **killed** · rank — · position solo · refreshed 2026-12-14

## Status

Killed — see the kill section. Failing gate: Gate 0 (headline names the wrong template, population and numbers), then Gate 2B (owner-answered on the dataset board #11/#15, rescored in harbor #4437, isolated by family in 2609.22259's released script) and Gate 6 (owners hold the private key, declined rescoring, announced v2). Next action: see First steps.

## The claim

- **Headline:** On DABStep's hard split a sixth of the tasks (the 60-of-378 'delta' template family: 'imagine the merchant changed its MCC code ... delta') is capped at 0.42 for every one of the top twenty public systems that score 0.95-1.00 on the other fee families, which reads as a reference-key or convention defect in the benchmark and not as an ability gap.
- **Current belief (the field's):** That the hard split's residual is ability: the DABStep paper (2506.23719, abstract fetched by the W50 mutate agent) presents the hard split as the frontier of multi-step data analysis; the leaderboard (adyen/DABstep on Hugging Face, 2,357 public submissions with per-task scores and answers in data/task_scores/*.jsonl) reports one hard-split number per system. Observed by the mutate agent on 2026-12-13 over 70 submissions since 2026-09 with full coverage: top-20 systems pass the total-fees day template at 0.95-1.00 and the month and MCC templates at 0.85-1.00, and the delta template at <= 0.42 with the wrong answers clustered on the family, not scattered.
- **If true:** The benchmark owners (Adyen) re-key or re-specify 60 tasks and every published DABStep hard-split number moves by up to 16 points; the memory and self-evolving papers that use DABStep as their head benchmark (DejaVuBench 2612.10884, 2609.22259, 2608.18066) re-read their seed spread on that family as a reference artefact; L1's benchmark-validity ruler gains a $0 template-level audit (per-template pass ceiling across independent top systems) that any public per-task archive supports.
- **If false:** If the top systems' delta answers disagree with each other (a convention fork among systems, not a single wrong key) or a reading of the reference key shows the 0.42 ceiling is a genuine two-step difficulty (the family needs a join the others do not), the footnote is the per-template ceiling table itself, which the owners can publish from the files they hold.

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
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe the $0 template audit (to be written as a candidate if the claim survives its kill search) (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |


Also under this claim (no scorecard yet): $0 step 0 (1 day): on adyen/DABstep's data/task_scores and the public answers, tabulate per-template pass rates for the top 20 systems, read the delta family's…

## Kill search

### Concept level (CL-W50-09) — killed (2026-12-13)
The $0 census ran on 2,348 of the 2,357 public per-task files (2025-01-23 to 2026-12-14). The MCC-change template the headline quotes is passed at 1.00 by every one of the twenty best submissions; 17 distinct ids score 1.000 on the whole hard split (2025-12 to 2026-09, one named 'test gold'), so 'capped for every top-20 system' is false on the stated population; the 0.42 reproduces only as 17/40 on the two relative-fee delta templates among submissions dated after 2026-09-30, where 18 of 19 best systems sit at exactly 14/20 and 3/20. The mechanism is right on those 23 tasks and already reported: one consensus answer per task (376-500 submissions at 14 decimals, no scatter), hand re-derivation from the manual equals the consensus on 11 of 11 (8 of 10 test tasks scored wrong by the hidden key), the key interval fitted under the fetched comparator sits within 0.0003 of a two-decimal number…
**Occupied by:** ['adyen/DABstep discussion #11 (2025-10-02; owner reply 2025-10-20)', 'adyen/DABstep discussion #15 (2026-02-19)', 'harbor-framework/harbor #4437 (2026-11-22)', 'harbor-framework/harbor #4438 (2026-11-22)', '2609.22259', "adyen/DABstep commit e68a4553 (2026-04-23, 'Update task 1871 answer (rounding fix)')"]
**Why not done before:** It was done: reported on the owners' board with task id and count (#11, 2025-10-02), answered and closed by the owners (2025-10-20), rescoring declined (#15, 2026-02-19), v2 announced; the harness community rescored all 2,315 submissions and named the comparator's root causes (harbor #4437, 2026-11-22); 2609.22259 isolated the '14 decimals' family in a released script. The only unwritten sentence (the manual sides with the consensus, not the key, on the 23 tasks) is one e-mail; the owners applied exactly that fix to the dev instance (commit e68a4553) and not to the hidden 23. 'The owners have it and have said no.'
Closest neighbors (one-sentence trick; one-line difference):
- `adyen/DABstep discussion #11 + #15` some correct submissions' answer may have some problems, not complying with the guideline… — Report that a two-decimal answer is scored correct while the 14-decimal answer the guideline asks for is scored wrong on 17 questions; the owner states the key format and tolerance and later declines rescoring. *Difference:* none — the Gate 2B occupant and the owner's answer
- `harbor-framework/harbor #4437 + #4438` DABstep scorer accepts incorrect answers: sign dropping, label-blind numeric match, negat… — Re-run the official scorer and a strict comparator over all 2,315 public submissions, count false accepts and rejects, name five root causes, flag 722 boundary rows unadjudicable without the private key. *Difference:* none for the archive audit; adds no key-interval fit or manual re-derivation
- `2609.22259` Which Part of the Context Layer Does the Work? Separating Semantic Content from Retrieval… — Reconstruct DABStep golds by plurality over grader-accepted public answers, compile fee semantics into views for a per-family ceiling, grade with the vendored scorer. *Difference:* none for identifying the '14 decimals' family; reads the 25 failures as wrong values where the census reads a wrong key
- `2506.23719` DABstep: Data Agent Benchmark for Multi-step Reasoning — Expand question templates over merchants, schemes and months, hide the keys, grade by a quasi-exact comparator with a 1e-4 tolerance. *Difference:* the owners' text promises a tolerance the comparator does not deliver on this family and blames rounding on agents; no per-template table
- `2611.27622` Benchmarks' Last Exam — Synthesise task-level validity reviews of 749 tasks across eight benchmarks and classify defects by grading architecture and score direction. *Difference:* the community frame ('prompt, environment and grader agree'); DABStep not among its eight
*Search degraded:* s2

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

- 2026-12-13 — claim thought: W50 claims stage: filed as a thought — fourth L1 claim of the week (quota two) and a census with no candidate record yet; its concept-level kill search runs this week within the kill budget; Jacob's `promote` opens it
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-09.md): killed; gate: Gate 0 (headline names the wrong template, population and numbers), then Gate 2B (owner-answered on the dataset board #11/#15, rescored in harbor #4437, isolated by family in 2609.22259's released scr; The $0 census ran on 2,348 of the 2,357 public per-task files (2025-01-23 to 2026-12-14). The MCC-change templ…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-09`, version 2)
