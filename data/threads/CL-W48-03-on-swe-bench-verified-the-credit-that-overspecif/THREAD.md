# On SWE-bench Verified the credit that overspecified tests withhold is withheld by model family, not by scaffold or by headroom: the same model under different scaffolds misses the pinned choice at one rate, so a loosened board re-ranks families.

`CL-W48-03` · lane **L1** · status **killed** · rank None · position both · refreshed 2026-11-29

## Status

Killed — see the kill section. Failing gate: Gate 2B (the mechanism is the benchmark owner's stated position with per-model exhibits: OpenAI 2026-02-23; 2610.30635 states the same-model agreement as exploratory; 2609.17394 states interaction on the score; nobody asserts scaffold- or family-neutrality), Gate 6 (2610.30635 holds the rank null, the same-model agreement and the exposure test on SWE-Milestone), Gate 0 (the 'one rate' clause is false on the released file and the two-way family/scaffold split is unidentified on 19 entries). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** On SWE-bench Verified the credit that overspecified tests withhold is withheld by model family, not by scaffold or by headroom: the same model under different scaffolds misses the pinned choice at one rate, so a loosened board re-ranks families.
- **Current belief (the field's):** 2611.31839 (card, full text) sec. 7.2: 'These gains are an upper bound on the credit overspecified tests withhold, not corrected scores'; released report: 'Rank changed for 28 of 30; largest move 10 places', with no null; sec. 9 names three sources of a pinned-choice hit without weighing them: 'guessed those details, inferred them from the repository, or recalled them from training'; sec. 8: 'A flip is not a proof.' and 'No repository context [...] This can cause both false flags and misses.' SWE-ABS 2603.00520 and UTBoost 2506.09289 (abstracts, CL-W44-02 record) report test-side rank moves as counts ('the previous top-ranked agent dropping to fifth place'; '11 ranking changes') without a null.
- **If true:** The per-family pinned-choice hit rate $g_i$ becomes a contamination ruler on repository benchmarks computable from public results at $0 (any task whose test pins a choice the issue left open is a recall probe), reported beside resolve rate; audit tools that loosen tests report rank moves against a within-task exchangeable null; a lab's scaffold cannot buy the withheld credit.
- **If false:** If $D$ and $\rho_S$ sit inside the within-task null and the family component inside its label-permutation null: who recovers credit is exchangeable given the task, the 28-of-30 rank moves are what 1,331 flips do to any board whose top 30 span 43 tasks, and the card's upper bound gets its noise floor. If the scaffold component is the one outside: the pinned choice is settled by reading the repository, the flag is a property of the issue text, and the detector needs repository context — the paper's sec. 8 caveat becomes the mechanism.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: card sec. 7.2 ('an upper bound on the credit overspecified tests withhold, not corrected scores'), sec. 8 ('A flip is not a proof.'; 'No repository context [...] This can cause both false flags and misses.'), sec. 9 (the three unweighed sources of a hit); the released rank table with no null. Who pays: SWE-bench Verified's maintainers and the labs whose launch tables cite the top-30 ordering, contamination auditors, and the card's authors, whose v2 needs the null to say 'reorders'.
- **Impact ceiling:** **floor**: A four-day note: the exchangeable null for the released gain table, the vacuity-adjusted flip rate, and the per-family hit-rate table; cited by the card's v2 and by the next loosen-or-tighten audit. Requires steps 0 to 2. Judgment 0.6.; **middle**: The family hit rate becomes a reported column beside resolve rate on Verified-style boards, and audit tools that loosen tests report their rank moves against a within-task null. Requires the family outcome and one maintainer. Judgment 0.25.; **ceiling**: Pinned-choice recall is adopted as a contamination ruler for repository benchmarks (any task whose test pins a choice the issue left open is a free recall probe), computed by owners on every new board. Requires the family outcome to replicate on Pro once executed there. Judgment 0.1.
- **Relevance:** HAL route (Narayanan): direct, benchmark validity and a matched null on a public board. Narasimhan route: indirect (no tau-family object). Industry: the launch tables that cite Verified ranks. Jacob's edge: the null is a permutation identity a stranger can check on a napkin; GPU numerics zero.
- **Kill probe:** Steps 0 to 2: $0, 0 GPU-h, 4 days; dead if $D$ and $\rho_S$ are inside the within-task null's central 90% and the family component is inside its label-permutation null's central 90%; dead at step 0 if the per-task files do not reproduce the released table.
- **Density and ownership:** Not searched this session. From the card and the lane's kill records: the card's release occupies the loosened credit as pooled rates and a monotone gain table; SWE-ABS 2603.00520 and UTBoost 2506.09289 occupy test-side rank moves as counts; 2609.17394 (CL-W44-02 record: 'none of the 29 adjacent Verified top-thirty pairs' separate under paired McNemar; within-model scaffold ranges of 29.8 points) occupies the resolution floor of the top-30 ordering and is the paper that could already carry a model-versus-scaffold split of shared successes — its body must be read before this runs; 2608.18389 (CL-W45-02 record: 'no single model ranking by robustness holds across scaffolds') occupies the harness-by-change interaction; 2610.05830 occupies matched-control contamination re-evaluation on Verified; this repo refuted the repaired-subset ordering clause on Terminal-Bench 4.0 (C-W44-19). Nobody in…
- **Why now:** Release of per-task, per-submission loosened-test outcomes on 2026-11-24, five days old; the public per-task results of the same 30 entries already exist.
- **Register, and what it is not:** Measurement, a null and a split on a shipped artifact (the released gain table and the public board). It is not the card's judge on another benchmark, not a new auditor, and not a verdict on whether loosening is the right repair.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched from the card's release (117 flagged of 500; 93 valid loosened suites; 2,186 candidate pairs over 108 tasks; 1,331 flips; per-submission gains 33 to 60; 26 vacuous relaxations; forced-control flip rate 29%, flagged 61%). Conditioning set: task and each entry's candidate set fixed; the only randomness in the null is which candidates at a task flip; $g_i$ is a property of the (model, scaffold) pair's patches and the judge's temperature does not enter. Flag: entries whose id names no model are labelled from leaderboard metadata or dropped, which the record… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: $0, four days on released files; kill written for both clauses; both outcomes informative (a noise floor for the card's upper bound either way). Dead-at-step-0 clause: the per-task files must reproduce the released table. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler) with a Route A element (the card's own missing null; two audit papers reporting counts without one). Surprise three ways: expected — $D$ and $\rho_S$ inside the exchangeable null (headroom) with the family component outside its null and the scaffold component inside (judgment 0.6 / 0.5); field assumes — the gain table is a per-task property of the tests and the hit's source is unweighed; belief-changing — the scaffold component is the one outside (repository reading, 0.25) or everything inside (a task-level coin flip, 0.25). Flag for the kill search: 2609.17394 reports within-… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: SWE-bench Verified's maintainers and the labs citing the top-30 ordering, contamination auditors (2610.05830's matched-control re-evaluation), the card's authors (a null for 'reorders'), loosen-or-tighten audit tools. Proper-shaped; golden only if the family hit rate becomes a board column. |
| G4 | mechanism and consequence | Mechanism: a pinned choice is a detail the issue left open; a model that has seen the upstream fix recalls it at one rate under any scaffold (family-indexed), a scaffold that reads the repository infers it at a rate set by its retrieval (scaffold-indexed), and a guess is a coin at the task (exchangeable); conditioning on each entry's own candidate set removes headroom and difficulty exactly, so what remains splits by the label that carries it. Consequences per outcome written above. |
| G5 | durability; lab-adjacent | Flag: the numbers are one board's at one release; the ruler ($g_i$ per family) is durable only if pinned-choice tasks recur on refreshed boards, which the card's 23% prevalence suggests. |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words (overspecified, narrow tests, false negative tests, relaxed tests, rank stability, matched null, permutation, shared successes, scaffold versus model, contamination, memorised fix, upstream PR recall). Occupants to separate: 2609.17394 (paired McNemar; scaffold ranges), 2608.18389 (no single model ranking holds across scaffolds), 2609.00482 (matched-random subtests as a null), 2610.05830 (matched-control contamination), 2603.00520 and 2506.09289 (test-side counts). Owners: the card's authors (Purdue) hold the container caches. Why now: the rel… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-07 | Who gets the credit back: the within-task exchangeable null for the loosened SWE-bench Verified board, and the model-fa… | Steps 0 to 2: $0, 0 GPU-h, 4 days; dead if $D$ and $\rho_S$ are inside the within-task null's central 90% and the family component is inside its label-permutation null's central 90%; dead at step 0 if the per-task files do not reproduce th… | killed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): the within-task exchangeable null and the family-versus-scaffold split on card 2611.31839's released regrade file; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-03.md): killed — gate Gate 2B (the mechanism is the benchmark owner's stated position with per-model exhibits: OpenAI 2026-02-23; 2610.30635 states the same-model agreement as exploratory; 2609.17394 states interaction on ; The $0 census ran on the STCG release joined with the public per-task results (step 0 reproduces the released tabl…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-07 killed: W48 concept-level kill search of CL-W48-03: probe verdict killed. run inside the kill search at $0 (steps 0-2, one day): step 0 reproduces the release exactly; the headroom clause's kill did not fire (D = 108 vs null [64, 95], p = 0.002; rho_S = 0.872 vs [0.893, 0.949], p = 0.005; robust without the 26 vacuous suites); the two-way family/scaffold split is unidentified on 19 entries (saturated; bo…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-03`, version 3)
- probe `C-W48-07`: `data/candidates/2026-W48.jsonl`
