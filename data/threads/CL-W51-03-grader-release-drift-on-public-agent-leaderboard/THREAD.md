# Grader-release drift on public agent leaderboards is one-signed and instance-fixed at about one verdict in fifty, so rows graded under different harness releases can be aligned by a $0 re-grade of their stored logs instead of a rerun.

`CL-W51-03` · lane **L1** · status **killed** · rank 6 · position solo · refreshed 2026-12-20

## Status

Killed — see the kill section. Failing gate: Gate 2B (pre-registered surprise equals the field's stated knowledge; both Gate 1 kill clauses already fired on public data; Gate 0 premise defect: 2612.00693's 'harness version' is the agent scaffold, and tau2 2.0's boundary is an input change no re-grade aligns). Next action: see First steps.

## The claim

- **Headline:** Grader-release drift on public agent leaderboards is one-signed and instance-fixed at about one verdict in fifty, so rows graded under different harness releases can be aligned by a $0 re-grade of their stored logs instead of a rerun.
- **Current belief (the field's):** Two assertions, opposite in sign. (i) That the verdict depends on the surrounding code in a way an identity record is needed to control: the card, sec. 6.2, 'with the scorer file unchanged, verdicts still changed when the code around it changed' and 'a scorer-file hash does not identify the executable'; its recommendation 2 (sec. 8), 'record which scorer file and which code around it produced each verdict'. (ii) That rows under different harness versions are incomparable without reruns: 2612.00693 (abstract, fetched 2026-12-20), 'None of these entries has a square whose four submissions fall within 30 days and record matching harness versions, and every per-task contrast we could inspect mixes protocols' and 'A clean comparison under one protocol needs at least 28 and 20 runs'; tau2-bench README (fetched 2026-12-20), 'results from before 1.0.1 are not comparable on that domain', '2.0 scores are not comparable with the 1.x leaderboard'. The owners' CHANGELOG for swebench 5.0.0 lists four 'Fixed grading' items with no count of moved verdicts. Nearest measurement the other way: the step-0 census (this session) — the term on SWE-bench is 2.1% along the chain, 0.9% net, 0 for the 5.0.0 release on stored logs, and the current release cannot parse any 2024-era log (5 of 18 entries fail wholesale under the faithful region rule).
- **If true:** If true: If the band holds on tau2: a leaderboard owner's answer to 'which harness version' is a published per-release, per-instance drift table computed from logs already in the bucket, and 'record the version' (the card) and 'rerun under one protocol' (2612.00693) are both replaced for the deterministic part of a grader by a $0 alignment; the card's 673-verdict surrounding-code term reads as the ordinary per-release drift of a young grader (its 3.4% chain / 1.0% net against SWE-bench's 2.1% / 0.9%), not as a defect peculiar to private graders. If dead the other way: the deterministic checks of a user-simulator benchmark drift with the run, and the HAL/tau2 practice of mixing releases on one board is a measured error, not a bookkeeping one.
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-03's killing_experiment.kills_if; expected result on record: Judgment 0.45 that tau2-bench's deterministic checks drift 0.5-2% with $\phi \ge 0.5$ and one sign per release (the 1.0.1 banking-grading fix one-signed, the task-fix releases mixed by instance), i.e. SWE-bench-like and alignable; 0.30 that the 2512.07850 task fixes and the 1.0.1 grading fix move more than 5% on the affected domains with both signs, in which case the owners' 'not comparable' notice is right and the lookup table holds per domain only; 0.25 that drift is below 0.5% everywhere (ser

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's sec. 7 ('we measured no transfer') and recommendation 3 (report the two signs); 2612.00693's finding that no top-20 square records matching harness versions; the swebench 5.0.0 CHANGELOG's four unquantified grading fixes; tau2's two incomparability notices. Who pays: SWE-bench and tau2 maintainers (a drift table per release from their own buckets), HAL and Epoch (rows from mixed releases), anyone citing a 0.2-1 point gap on Verified (CL-W50-02: 0 of 9 adjacent top-ten pairs separate; the drift term is 0.8-1.6 points per entry over the harness's life).
- **Impact ceiling:** **floor**: The SWE-bench table (9 states, signed counts, the 3.0.0-3.0.14 regression, the 0-of-8,888 result for 5.0.0, the five 2024 entries today's harness cannot parse) as a note the maintainers and the card's author cite; requires nothing more than this session's output written up. Judgment 0.6.; **middle**: Two or three public graders with drift signatures; SWE-bench and tau2 publish a per-release drift table and a 'graded under' column; the card's number is placed on a scale. Requires steps 1-3 and the expected band. Judgment 0.25.; **ceiling**: 'Grader-release drift' becomes a standard row of a benchmark card (signed counts per release, instance-fixed share) across the agent-evaluation community, and alignment by re-grade replaces reruns for deterministic graders. Requires a third grader and adoption by a leaderboard outside the two. Judgment 0.08.
- **Relevance:** L1 (benchmark validity and churn; reliability across versions): direct, the lane sentence's 'pass^k across versions' read for the grader rather than the model. Narasimhan route (tau-family): direct — tau2's deterministic checks are the step-1 object. HAL route: rows from mixed harness releases. Industry: model-selection teams reading Verified gaps under one point. Jacob's edge: a deterministic re-computation with exact bookkeeping and a signed decomposition; no ML. Zero for L2, L3, L4, L5.
- **Kill probe:** $0, 0 GPU-h, 5 days CPU and reading; dead if tau2's deterministic drift is under 0.5% with $\phi \ge 0.8$ (service) or over 2% with $\phi < 0.5$ or two-signed with $n^- \ge n^+$ (not alignable).
- **Density and ownership:** arXiv API 2026-12-20 (eight agents on one rate limit; 429 on 9 of 13 attempts): id_list of 10 known occupants (1 call, 10 returned); Q2 twin query `all:"SWE-bench" AND ("harness version" OR "log parser" OR "evaluation harness" OR "grading script" OR "re-evaluation")` 17 hits, 2 on target (2612.00693: harness versions unrecorded on boards, no re-grade; 2610.05830: scorer validation against human labels, no release history), 1 occupying the mutation transfer (2604.01518 Probe to Generate: reference-patch variants that survive the tests, a test kept only if it passes the reference and fails a variant — the card's acceptance rule on SWE-bench, 77% of instances admit a surviving variant); Q3 role words (`evaluation harness` / `scoring script` / `grader` AND `version drift` / `harness version` / `re-scored` / `rescoring` / `regrading`) and Q4 (`mutation testing` / `mutant` AND `grader` / `eva…
- **Why now:** swebench 5.0.0 'Fixed grading' (2026-08-17); tau2-bench 2.0 with S3 trajectories and incomparability notices (2026); 2612.00693 (2026-12-01); the card's protocol (2026-12-15).
- **Register, and what it is not:** Measurement with a recipe consequence (a per-release drift table and alignment by re-grade). It is not a grader audit for false passes (SWE-ABS, UTBoost, Probe to Generate own that), not a mutation transfer (occupied by 2604.01518 on SWE-bench and BenchJack elsewhere), not the card's method on a new benchmark (no mutants; the object is release history on stored logs), not a reproducibility complaint (the 2024 logs' unparsability is reported, not pursued), and not a leaderboard re-ranking (the SWE-bench term moves no adjacent order among the 18 entries re-graded).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-03 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-03 | Re-grading SWE-bench Verified's stored test logs under every released harness since 2024: 184 of 8,888 verdicts move al… | $0, 0 GPU-h, 5 days CPU and reading; dead if tau2's deterministic drift is under 0.5% with $\phi \ge 0.8$ (service) or over 2% with $\phi < 0.5$ or two-signed with $n^- \ge n^+$ (not alignable). | killed | killed |

## Kill search

### Concept level (CL-W51-03) — killed (2026-12-20)

### C-W51-03 — killed (2026-12-20)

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

- 2026-12-20 — claim open: W51 claims stage (bottom-up): born from C-W51-03; rank 6 (after the five open claims of W45-W46); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-03.md): killed; gate: Gate 2B (pre-registered surprise equals the field's stated knowledge; both Gate 1 kill clauses already fired on public data; Gate 0 premise defect: 2612.00693's 'harness version' is the agent scaffold, and tau2 2.0's boundary is an input change no re-grade aligns); The tau2 half of the probe was run three times…
- 2026-12-20 — C-W51-03 killed: W51 kill search of CL-W51-03 (data/reports/2026-W51-kill-CL-W51-03.md): killed; Gate 2B (pre-registered surprise equals the field's stated knowledge; both Gate 1 kill clauses already fired on public data; Gate 0 premise defect: 2612.00693's 'harness version' is the agent scaffold, and tau2 2.0's boundary is an input change no re-grade aligns)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-03`, version 2)
- probe `C-W51-03`: `data/candidates/2026-W51.jsonl`
