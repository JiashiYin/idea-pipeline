# A self-evolving lesson store's success-versus-size curve has a knee under a tenth of the store's tokens and the shipped stores operate above the hull: the best outcome-credited subset of a tenth of the store matches the full store on held-out tasks, so 'memory scaling law' and 'memory dilution' are one curve read at two rates.

`CL-W49-08` · lane **L4** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result equals the measured and proven position of the skill-library, context-file, scaffold-composition and memory-sufficiency communities); also Gate 1 (clauses unresolvable at the released band) and Gate 0 (premise sentences not size curves; temperature 0 not deterministic on the release; corpus built, not downloaded). Next action: see First steps.

## The claim

- **Headline:** A self-evolving lesson store's success-versus-size curve has a knee under a tenth of the store's tokens and the shipped stores operate above the hull: the best outcome-credited subset of a tenth of the store matches the full store on held-out tasks, so 'memory scaling law' and 'memory dilution' are one curve read at two rates.
- **Current belief (the field's):** Two positions, both operating-point readings. Rising: FLEX 2511.06449 'We further identify a clear scaling law of experiential growth'; 2510.09038 'we observe positive empirical scaling trends as we increase the number of in-context samples, the memory bank size, and the backbone model size'; ReMe 2512.10696 'we observe a significant memory-scaling effect'. Falling: Skill Shadowing 2605.24050 'performance degrades as libraries grow -- by up to 21% when scaling from a small set of helpful skills to a 202-skill library'; 2610.27406 'More Memory, Worse Agents'; MemSearch-o1 2604.17265 'memory dilution problem'; 2611.02216 'saturation of memory capacity'. Nearest to the hull: Skill Shadowing's 'pass rate drop between loading a library of known-helpful skills and the full library' (two points, the helpful set planted, not estimated from outcomes) and MemCredit 2611.15600 'memory utility is sparse, strongly state dependent, and poorly captured by semantic relevance' (one budget, 500 tokens, no curve). Nobody prints the hull, its knee, or the gap of the operating point to it. || The consolidation-scale reading (S9xF11's quoted position): That consolidation de-instantiates and keeps the rule: SkillGLoW 2609.02217 'compress each family into one de-instantiated prior' and '$|\mathcal{G}|$ tracks the number of distinct procedures found, not the number of tasks seen' (quoted in the W48 kill report sec. 3, fetched 2026-11-30); UMEM 2602.10652 fixes methods that 'accumulate instance-specific noise rather than robust memories'; Dual-Layer 2608.22215 'prunes up to 68% of redundant external memory'; 2607.17545 (abstract fetched 2026-12-06) 'cross-note abstraction and merging generally outperform local rewriting when compression is necessary'. In the import's words the field assumes $y_{\mathrm{id}} \approx -1$, $y_{\mathrm{rule}} > 0$ and $y_{\mathrm{gen}} \approx 0$ at whatever block size the merge threshold happens to pick, and reads the instance-bound state (CLR-Bench 2610.40758: the revealed member in 75-98% of final states, the class name in at most 3%) as a property of the writer rather than of the scale $b = 1$ at which it was read.
- **If true:** Lesson-store papers report the selection hull $D_{\mathrm{sel}}(R)$ (best size-$R$ subset by split-swapped outcome credit) beside their operating point, and a store is graded by its distance to the hull at its own rate; 'scaling law' (FLEX, ReMe) and 'dilution' (Skill Shadowing, 'More Memory, Worse Agents') papers are re-read as operating points of one write-plus-read policy; consolidators are graded by the scaling exponents of their content classes (S9xF11): a copy-like consolidator that keeps identifiers is the $b = 1$ end of the flow, and the procedural-family prior is the fixed point between instance and generic.
- **If false:** If the hull is flat at zero on held-out AppWorld tasks (no subset beats no-memory outside the band): nothing in the store carries information for the benchmark, WikiTrace's own Gain tables and CL-W46-04's reading are confirmed and the import is a note; if the hull keeps falling to the full store (no knee): a cache of instances is the optimal code and consolidation is wrong by construction (CL-W48-12's reading inverted) — each a citable footnote.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** —
- **Impact ceiling:** —
- **Relevance:** —
- **Kill probe:** {'design': "Pilot on AppWorld only, Qwen3-30B-A3B at $T_a = 0.7$: no-memory, instances-only at $(S, r) = (8\\text{k}, 4\\text{k})$, ReasoningBank at $(8\\text{k}, 4\\text{k})$ and its random-subset store, 3 seeded orders, a 100-episode stream, 40 held-out tasks x 3 samples at $N \\in \\{50, 100\\}$: 4 arms x 3 x (100 + 240) = 4,080 episodes on WikiTrace's released harness (ReasoningBank and the corpus path are already in it); Gain/Regression against the no-memory rerun floor printed first.", 'cost_gpu_hours': 120, 'kills_if': "ReasoningBank beats instances-only by more than 10 points and its random-subset store by more than 10 points with non-overlapping task-bootstrap bands on the [0.2, 0.8) pass-rate band at matched (S, r): the curator, not the store, carries the gain, the recipe authors' assumption holds at matched dose, and the comparison is a service rather than a paper. Dead as a design if the no-memory rerun floor on AppWorld at T_a = 0.7 exceeds 15% Regression, since no arm's band then resolves a 5-point difference at 40 tasks."}
- **Density and ownership:** —
- **Why now:** Four pieces in five weeks: WikiTrace's released harness with five recipes as plug-ins, true-outcome builders and the Gain/Regression protocol with a rerun floor (2611.14320, 2026-11-10); CLR-Bench's released harness with six recipes and a raw-history reference (2610.40758, 2026-10-29); per-entry counterfactual credits on a released store (MemCredit 2611.15600, 2026-11-11) and the held-out gate as a recipe (FGSE 2611.14326, 2026-11-10), which make the random-subset, split-swapped and matched-count controls computable; and DC-Bench's released matched-read-budget harness with every model output (2612.01503, 2026-12-01). Before November 2026 no released harness held more than one recipe.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Premise numbers fetched by the import agents: FLEX 2511.06449 'a clear scaling law of experiential growth'; 2510.09038 'positive empirical scaling trends as we increase ... the memory bank size'; ReMe 2512.10696 'a significant memory-scaling effect'; Skill Shadowing 2605.24050 and 'More Memory, Worse Agents' (falling curves); WikiTrace runs its actor at temperature 0 (configs/base.yaml, CL-W46-04) — Gate 0 pinned: the actor must sample above 0 or each (subset, task) pair is one deterministic bit; ranking fitted on split A and scored on B with swaps (ranking on the scoring tasks shows a knee o… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: steps 0-1 at $0 on a released harness (github.com/yukyeongleee/wikitrace, `kinj`, `--corpus`); full probe under 60 GPU-h / $700; kills pre-registered (knee instability, flat hull, no knee). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B: the selection hull as the ruler of a lesson store; pre-registered surprise: expected a knee under 10% of tokens with the operating point above the hull by half its gain (judgment 0.40), the field assumes a monotone operating curve on one slope or the other, belief-changing in both tails (flat hull: nothing to remember; no knee: instances are the optimal code). |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Consumers: lesson-store recipe authors (report the hull), memory-benchmark owners (a size-matched column), the definitive spec's controls, the consolidation papers (exponents per content class). One community must change a reported curve: proper breadth; Jacob's edge (reverse water-filling, RG exponents) is direct. |
| G4 | mechanism and consequence | Mechanism (reverse water-filling): a few lesson kinds move outcomes across many held-out tasks and most entries carry nothing or noise, so the hull saturates early while the operating point pays read-time dilution for the rest. Consequence: select by outcome credit to the knee; grade consolidators by whether they keep the relevant class. |
| G5 | durability; lab-adjacent | Durable (a curve definition for any store); lab-adjacent (measurement register in a dense lane; the race window is the risk). |
| G6 | ownership, density, race window; position clause | Open until the kill search: 2607.08032 (rate-distortion view, a bound and taxonomy, 'a small reference experiment'), MEMAUDIT 2605.02199 (budgeted write-selection optima under a proxy objective), MemCredit 2611.15600 (per-memory counterfactual credits at one budget), Retain or Consolidate 2607.17545, One Recipe Many Harnesses 2608.10178 are the nearest; the L4 lane publishes 8.4 papers/week (definitive agent's count) — the race window is the first objection. |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W49-DEF-L4M | Store size versus success: the compute-matched, dose-matched comparison of cross-episode memory recipes on a forced epi… | {'design': "Pilot on AppWorld only, Qwen3-30B-A3B at $T_a = 0.7$: no-memory, instances-only at $(S, r) = (8\\text{k}, 4\\text{k})$, ReasoningBank at $(8\\text{k}, 4\\text{k})$ and its random-subset store, 3 seeded orders, a 100-episode str… | parked | parked ([record](../../../data/reports/2026-W49-kill-CL-W49-08.md)) |

Also under this claim (no scorecard yet): import:2026-W49-S9xF5 (steps 0-1 at $0: ceiling check from WikiTrace's own Gain tables, then the release's `kinj` method with `--corpus PATH` as a subsetting s…; import:2026-W49-S9xF11 (step 1 at $0 GPU, about $40 API, 3 d: WenyiWU0111/reasoning_bank blocked at $b = 1$-$32$ under three consolidators at temperature 0, co…

## Kill search

### Concept level (CL-W49-08) — killed (2026-12-06)
The claim's expected result - a small outcome-credited subset matches the full store, the curve is flat beyond it, and the shipped operating point sits above the hull - is in print as a four-point measurement from an outcome-verified subset (Skill Shadowing 2605.24050, Definition 6 and Tables 1, 4), as a theorem for always-loaded context (2610.11007: the optimal file is bounded regardless of the candidate pool and accretion is arbitrarily worse than the optimal subset; irrelevant rules reduce compliance), as the finding of a full factorial over scaffold subsets with the claim's own main-effects estimator (2605.05716: 'the best proper subset matches or outperforms All-In in all 6 conditions tested'), and as a problem statement for memory records (2610.23266: 'selecting a small subset that preserves full-memory behavior', 87.8% savings); the sparsity mechanism is MemCredit's '86.9% of int…
Full record: [`data/reports/2026-W49-kill-CL-W49-08.md`](../../../data/reports/2026-W49-kill-CL-W49-08.md).
**Occupied by:** 2605.24050 (the falling curve from an outcome-verified oracle set at four library sizes); 2610.11007 (bounded optimal file, accretion arbitrarily worse than the optimal subset, as theorems); 2605.05716 (best proper subset matches or beats All-In in 6 of 6, main-effects regression over subsets); 2610.23266 (small sufficient subset preserves full-memory behaviour)
**Why not done before:** The shape is believed and in print in four communities, the per-entry credit four times, the datastore knee once, the matched-budget column once on AppWorld; the one unassembled piece (credit-ranked and random-subset prefix curves on a self-written lesson store, split-swapped) is underpowered on the data that exists (26 Gain-eligible AppWorld tasks; a 0.078 excess under a 0.068 band) and the released protocol puts the full store's Regression at the rerun floor; recipe authors have no incentive to print a random-subset tie. Why now (WikiTrace --corpus PATH 2026-11-10; MemCredit credits 2026-11-11) belongs equally to those authors, who hold the harness, the per-sample file and the credits.
Closest neighbors (one-sentence trick; one-line difference):
- `2605.24050` More Skills, Worse Agents? Skill Shadowing Degrades Performance When Expanding Skill Libr… — Test each skill in isolation to find the per-task oracle set, grow the library around it to 52, 102 and 202 skills, and decompose the pass-rate drop into wrong selection and context overhead. *Difference:* None for the shape - occupied: four points of the falling curve from an outcome-verified subset (Definition 6, tau = 0.04); the subset is per task, skills are authored instructions, the axis is skill count and there is no random-subset arm at fixed size.
- `2610.11007` Curating Always-Loaded Context for LLM Agents: A Capacitated Assortment Model with Censor… — Model an always-loaded instruction file as a capacitated assortment where instructions consume attention and each costs a per-session setup, and prove the optimal file is bounded and accretion is arbitrarily worse than the optimal subset. *Difference:* None for the operating-point clause - occupied as a theorem (Proposition 1: |S*| <= Q-bar/rho regardless of the pool) with the empirical 'irrelevant rules reduce compliance'; instructions, not outcome-credited lessons; no measured hull.
- `2605.05716` More Is Not Always Better: Cross-Component Interference in LLM Agent Scaffolding (2026-05… — Run all 2^5 subsets of five scaffold components, fit a main-effects regression and exact Shapley values, and show the all-on system loses to a task-specific subset. *Difference:* None for the estimator and the finding - occupied on scaffold components: 'the best proper subset matches or outperforms All-In in all 6 conditions tested'; five components not hundreds of entries; 'Non-prompt implementations (tool APIs, external memory) migh…
- `2610.23266` Beyond Marginal Influence: Interaction-Aware Memory Selection for LLM Agents (2026-10-16) — Find the minimum-cost subset of memory records under which the agent's decision is unchanged, with exact sufficient-set oracles on generated workflows. *Difference:* None for the headline's second clause as a problem statement: 'selecting a small subset that preserves full-memory behavior', 87.8% active-memory savings; per decision not held-out tasks, records not lessons, 'does not establish deployment-ready memory compre…
- `2611.15600` MemCredit: From Relevance to Utility for Decision-Time Memory in Long-Horizon Web Agents… — Estimate each memory's counterfactual marginal contribution by controlled withholding, distil into a utility estimator, and select under a token budget. *Difference:* The sparsity premise measured ('86.9% of interventions produce no measurable change ... a small subset accounts for most of the observed impact') at two budgets (500, 750 tokens); within-episode history on ALFWorld; no hull.
*Search degraded:* s2 (skipped); conference exports not built; repos/yukyeongleee/wikitrace/issues/2/comments 403 (repository not enabled for the scheduled run; search/issues and raw.githubusercontent.com served everything else)

### C-W49-DEF-L4M — parked (2026-12-06)
Unchanged: lab position, >= 10,000 GPU-h and a shared harness; this search's census supplies its pilot's AppWorld band (scenario-clustered half-width 0.068 on 111 tasks at the released protocol) and the per-suite rerun floors.
Full record: [`data/reports/2026-W49-kill-CL-W49-08.md`](../../../data/reports/2026-W49-kill-CL-W49-08.md).

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Read the kill section; the claim is closed unless a new probe or a new enabling piece re-opens it (write that in your section).

## Decisions for Jacob

- C-W49-DEF-L4M is parked — lab compute of >= 10000 GPU-hours and a shared harness (one open agent with a three-call memory interface write/consolidate/read, thirteen cross-episode recipes behind it, Gain/Regression with a reru…: fund it, or leave it parked?

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:

## Log

- 2026-12-06 — claim open: born W49 claims stage (bottom-up, from the S9xF5 and S9xF11 imports): the selection hull and the consolidation flow as one claim about lesson-store size; concept-level kill search scheduled this run
- 2026-12-06 — claim open: claims (W49): rank None -> 16; searched claims keep their order; the four W48 claims (kill search owed since 2026-11-29) rank above this week's eight, which are ordered by cheapest-probe cost and consumer breadth ($0 probes on released data first) — all twelve unsearched claims get their concept-level kill search this run (kill_budget_per_week = 12)
- 2026-12-06 — claim killed: concept-level kill search (data/reports/2026-W49-kill-CL-W49-08.md): killed — 2026-12-06 — killed at concept level (Gate 2B; Gate 1; Gate 0): the knee-plus-dilution shape is Skill Shadowing's four-point curve from an outcome-verified subset, 2610.11007's theorem, CCI's 6-of-6 and JointCore's problem statement; step 0 run on WikiTrace's released per-sample file (commit 9ee357f): full-store gain ou…
- 2026-12-06 — C-W49-DEF-L4M parked: W49 stage 9 part 3 (L4 cross-episode memory): six arXiv API calls (five window queries, one id_list; Q3 one 429 retried; 636 unique records; 26 recipes listed with fetched tricks); six full texts read from arxiv.org/html (2611.14320, 2610.40758, 2609.39148, 2605.24117, 2608.03874, 2610.08215) and DC-Bench from this week's full-text card; no definitive comparison exists (two closest 2611.14320 and…
- 2026-12-06 — C-W49-DEF-L4M parked: W49 concept-level kill search of CL-W49-08: probe verdict parked. Unchanged: lab position, >= 10,000 GPU-h and a shared harness; this search's census supplies its pilot's AppWorld band (scenario-clustered half-width 0.068 on 111 tasks at the released protocol) and the per-suite rerun floors.

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-08`, version 3)
- probe `C-W49-DEF-L4M`: `data/candidates/2026-W49.jsonl`; kill record `data/reports/2026-W49-kill-CL-W49-08.md`
