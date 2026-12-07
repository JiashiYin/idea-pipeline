# At its own retrieval grain a self-evolving lesson store's coverage after one pass over its training tasks stays under 0.7: it accumulates task instances, not reusable strategies, and its reported growth is a log, not a library.

`CL-W48-12` · lane **L4** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 0 (object not released; 'its own retrieval grain' is the protocol's threshold, number moves 0.57 to 0.07 across cosine 0.70-0.95 with the median nearest-neighbour cosine 0.741 inside the band; the 'under 0.7' clause holds at every grain), Gate 2B (expected reading is the field's stated and measured position: SkillGLoW 2609.02217, CLR-Bench 2610.40758), Gate 4 (write gate shipped as ACE token budget and bulletpoint dedup, TrackRL/Library Drift caps, SkillBrew coverage objective), Gate 6 (nine instance-bound papers in the window; the estimator on LLM artefacts five times). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** At its own retrieval grain a self-evolving lesson store's coverage after one pass over its training tasks stays under 0.7: it accumulates task instances, not reusable strategies, and its reported growth is a log, not a library.
- **Current belief (the field's):** ReasoningBank 2509.25140 (abstract, fetched 2026-11-29): 'distills generalizable reasoning strategies from an agent's self-judged successful and failed experiences ... enabling it to become more capable over time'; UMEM 2602.10652: 'UMEM maintains a monotonic growth curve during continuous evolution'; PRECEPT 2611.33519: 'Improvement continues across evolution steps rather than saturating after the first'; SkillX 2604.04804 states the premise without a number: agents 'repeatedly rediscover similar behaviors from limited experience, resulting in redundant exploration'; DeltaMem 2606.03083: 'storing experiences as independent, flat units leads to substantial redundancy and retrieval conflicts'; STRATA: 'They never forget or deduplicate'. The field reads growth as learning; no fetched paper reports the store's coverage or a discovery curve (import S9xF10 record, 8 arXiv API queries 2026-11-29: 0 of 31, 0 of 34, 0 of 24 on coverage).
- **If true:** Memory-system papers report the store's coverage $\hat C$ and distinct-cluster curve at the retrieval grain beside the gain curve and add a write gate that stops consolidation when $f_1 / n$ falls under a threshold (the quantity today's prune-redundant recipes tune by hand); lifelong and self-evolving benchmark tracks compare stores at equal coverage, not equal run count (Chao and Jost 2012's rule), which changes which memory method 'scales'; 'generalizable strategies' is false at the grain the store retrieves with and consolidation is the whole game.
- **If false:** If $\hat C \ge 0.9$ after one pass with a final-quarter slope under 0.1 while the paper's gain curve keeps rising: the later writes are re-discoveries and the gains come from retrieval or verification, so the right default is the same write gate for the opposite reason — the 'continual accumulation' framing is decoration. If $\hat C(t)$ moves by more than 0.3 across the retrieval band on every store: the species has no natural grain and the number is the protocol's (Gate 0) — the import is dead and says so.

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
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper with the import's own flag: premise numbers fetched from the released store (1,452 takeaways from 1,010 task-runs; lexical census $S_{\mathrm{obs}} = 1266 / 836$, $f_1 = 1140 / 579$, $f_2 = 98 / 151$, $\hat C = 0.22 / 0.60$ at two Jaccard grains; the shipped FAISS index holds 2 distinct vectors for 262 items, so the paper's embedder at its threshold stands in and the substitution is written). Conditioning set: a lesson is a draw given the task distribution, the actor's temperature and the reflector prompt at its temperature; a reflector at temperature 0 on two runs of one task w… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: step 1 at $0 and two days on released stores; kills written including the Gate 0 kill; both outcomes informative (a log, or a saturated library with a write gate for the opposite reason). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): 'redundant' and 'keeps learning' made measurable as coverage and a discovery curve at the retrieval grain, computable from released stores. Surprise three ways: expected — $\hat C < 0.7$ after one pass, $\hat S_{\mathrm{Chao1}} \ge 2 S_{\mathrm{obs}}$, slope $\ge 0.5$ on step-level stores and the opposite on curated playbooks (judgment 0.55); field assumes — growth is learning (UMEM's 'monotonic growth curve'; PRECEPT); belief-changing — saturation within the first third while the gain curve keeps rising (0.25) or no natural grain (0.2). Flag for the kill search: the premise… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Community-wide in shape: memory-system authors (31 in-window papers on store-size-with-redundancy words), self-evolving and lifelong benchmark owners (LifelongAgentBench, EngramBench, BenchTrace), training teams learning what to remember (UMEM, RoMeRL, Auto-Dreamer), product teams shipping agent memory (Claude Code memory notes are a released store; the Narasimhan route's self-evolving interest). Golden if two tracks compare at equal coverage; proper on one. |
| G4 | mechanism and consequence | Mechanism: a reflector writes one lesson per task-run phrased in the run's own nouns, so at the grain the retriever matches on each run adds a new cluster (the curve is linear, $f_1 \approx n$) unless the store consolidates; a curated playbook (ACE, Dynamic Cheatsheet) rewrites in place and saturates. The identity $1 - \hat C = f_1 / n$ reads the chance that the next run teaches the store something new. Consequences per outcome written above; the recipe consequence is a write gate on $f_1 / n$. |
| G5 | durability; lab-adjacent | Durable: coverage at the retrieval grain applies to any store with run ids; the technique is 1953/1984 and the enabling piece is the released data (flagged in the import). Lab-adjacent (product teams hold the stores; the ruler is a column). |
| G6 | ownership, density, race window; position clause | Density measured at the import (8 arXiv API queries 2026-11-29): role words 31/31, 74/34, 29/24 in window with 0 reporting coverage; import words 25/13 with 3 on agents (2611.15835 failure modes; 2604.00477 judge issues; 2604.12015 demonstration selection) and 0 on lesson stores. Owed at the kill search in the role words (skill library, memory bank, playbook, experience memory, cheatsheet, procedural memory, redundant, duplicate, deduplication, saturate, diminishing returns, memory size, growth curve, rediscover) with 2611.15835's online novelty rule opened (it applies verbatim to lessons). O… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |


Also under this claim (no scorecard yet): import:2026-W48-S9xF10 (step 1 at $0, 0 GPU-h, 2 d: three released stores — WenyiWU0111/reasoning_bank (1,452 WebVoyager takeaways with task ids), EunsuKim/swe…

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

- 2026-11-29 — claim open: born W48 claims stage (import): import S9xF10 lifted into a claim with its own probe; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-12.md): killed — gate Gate 0 (object not released; 'its own retrieval grain' is the protocol's threshold, number moves 0.57 to 0.07 across cosine 0.70-0.95 with the median nearest-neighbour cosine 0.741 inside the band; th; The headline names ReasoningBank, ACE and Dynamic Cheatsheet stores; none is released (ACE and Dynamic Cheatsheet…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-12`, version 3)
