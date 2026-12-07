# Shipped lesson-store consolidators are copy-like for task identifiers and generative for generic discipline: blocked at increasing block size $b$, the identifier share of a consolidated lesson decays slower than $b^{-0.5}$ while the generic-rule share grows, so the flow runs from the instance end to the generic end without a procedural-family fixed point.

`CL-W49-09` · lane **L4** · status **thought** · rank — · position both · refreshed 2026-12-06

## Status

A thought from `/capture`: not yet graded against the gates; its kill search has not run. Failing gate: none graded; thought (kill search owed). Next action: see First steps.

## The claim

- **Headline:** Shipped lesson-store consolidators are copy-like for task identifiers and generative for generic discipline: blocked at increasing block size $b$, the identifier share of a consolidated lesson decays slower than $b^{-0.5}$ while the generic-rule share grows, so the flow runs from the instance end to the generic end without a procedural-family fixed point.
- **Current belief (the field's):** That consolidation de-instantiates and keeps the rule: SkillGLoW 2609.02217 'compress each family into one de-instantiated prior' and '$|\mathcal{G}|$ tracks the number of distinct procedures found, not the number of tasks seen' (quoted in the W48 kill report sec. 3, fetched 2026-11-30); UMEM 2602.10652 fixes methods that 'accumulate instance-specific noise rather than robust memories'; Dual-Layer 2608.22215 'prunes up to 68% of redundant external memory'; 2607.17545 (abstract fetched 2026-12-06) 'cross-note abstraction and merging generally outperform local rewriting when compression is necessary'. In the import's words the field assumes $y_{\mathrm{id}} \approx -1$, $y_{\mathrm{rule}} > 0$ and $y_{\mathrm{gen}} \approx 0$ at whatever block size the merge threshold happens to pick, and reads the instance-bound state (CLR-Bench 2610.40758: the revealed member in 75-98% of final states, the class name in at most 3%) as a property of the writer rather than of the scale $b = 1$ at which it was read.
- **If true:** Either direction changes a belief. (a) All three consolidators are faithful ($y_{\mathrm{id}} \le -0.8$), the two writers' stores converge above $b^* \le 8$, and on AppWorld stripping identifiers from a scale-16 lesson leaves success at $r = 1$ unchanged within 0.03 while stripping rules lowers it by at least 0.05: the lane's instance-specific complaint is the $b = 1$ reading of an append-only store, the fix is a block size equal to the family scale, not a new curator, and CLR-Bench's member-not-class result is a statement about scale, not about models. (b) Stripping identifiers from a scale-$b$ lesson lowers success at $r = 1$ by at least 0.05 for $b \ge 4$: identifiers carry cross-task information on this benchmark (the 'ecosystem margin' of 2608.10178, an irrelevant operator the outcome depends on), de-instantiation is harmful, and the dedup and abstraction line is removing signal.
- **If false:** If all three consolidators are faithful ($y_{\mathrm{id}} \le -0.8$) and identifier stripping is outcome-neutral at family distance 1: de-instantiation is what consolidators do and the lane's instance-specific complaint is a $b = 1$ artefact fixed by a block size — a note for the consolidator authors.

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
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe import:2026-W49-S9xF11 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |


Also under this claim (no scorecard yet): import:2026-W49-S9xF11 (step 1 at $0 GPU, about $40 API, 3 d: WenyiWU0111/reasoning_bank blocked at $b = 1$-$32$ under three consolidators, content-class scali…

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **import:2026-W49-S9xF11** (Sunday run), or run `/kill import:2026-W49-S9xF11` in a session.
2. If it survives: `/redteam import:2026-W49-S9xF11`, then the probe as pre-registered — —
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- (none pending)

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:

## Log

- 2026-12-06 — claim thought: filed at the W49 kill search of CL-W49-08 as the detached S9xF11 half with the inherited band finding; concept-level kill search owed (next run's budget)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W49-09`, version 1)
