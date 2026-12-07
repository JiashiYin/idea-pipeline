# The hour at which wiping a coding agent's conversation pays is set by when its own checks stopped failing, not by how full its context is: branched before that hour a fresh session gains no more than a resumed one, and branched after it the fresh session wins by more than two reruns of the same arm differ.

`CL-W48-11` · lane **L4** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 0 (the ruler is undefined on the motivating run and the detector does not emit outcomes; pre-registered kill fired at $0); also Gate 2B (the seed's sec. 7 sentence; no asserter for 'period or window fill') and Gate 6 (2611.22901, 2609.15309, 2610.13494, 2611.40186, 2611.22888). Next action: see First steps.

## The claim

- **Headline:** The hour at which wiping a coding agent's conversation pays is set by when its own checks stopped failing, not by how full its context is: branched before that hour a fresh session gains no more than a resumed one, and branched after it the fresh session wins by more than two reruns of the same arm differ.
- **Current belief (the field's):** 2611.33893 (card, full text) sec. 5.1: the chain is 'clearing its context every 3 h' — a fixed period; G.1: on delta the Single-Extended run matched all 34 shipped examples byte for byte at 6 h and 'from then on the agent has no external signal', with hidden-test gain 0.69 per cycle before and 0.006 after; G.2: 'This is one task with one resumed run.'; sec. 7: 'Why a fresh context helps is still open.' and 'On lightningcss and solar, the continued session keeps gaining, and the early lead of a fresh session is about half a point.' 2610.20563 (card neighbour, abstract): 'periodically throw away every agent's session'; 2609.26779 CliffCompaction (abstract): compaction 'under a bounded context' — the window-fill trigger. The release README's RQ2 sentence (fetched 2026-11-29), 'single agents often stop after shallow checks pass', is about the natural stop, not about when to wipe.
- **If true:** A $0 run-time signal — the agent's own differential comparisons going mismatch-free for an hour — replaces the 3-hour and window-fill schedules as the wipe trigger in chain-of-sessions and forgetting recipes, and the same signal triggers the subagent probe wave that the card's D.1 shows buys the hard-task gain; every forgetting recipe gets a stopping-time rule instead of a period.
- **If false:** If $m(+2) - m(-2) < \delta_F$: the fresh-session gain does not turn on the agent's own checks, the fixed-period rule stands, the gain is a context-load effect, and 'the agent is stuck on its own cases' is removed as the explanation of G.1 — a citable negative for the stopping-time reading. If $t_e$ is undefined in every seed while margins vary: the ruler does not exist on these runs.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: 2611.33893 sec. 7 'Why a fresh context helps is still open.' and G.2 'This is one task with one resumed run.'; G.1's exhaustion datum (byte-identical on all shipped examples at 6 h; 0.69 to 0.006 hidden tests per cycle); 2610.20563's fixed-period forgetting; sec. 7 'self-checking can be trained'. Who pays: harness builders choosing when to compact or restart long runs (Codex, Claude Code), the forgetting line, anyone buying subagents for hard tasks (the probe wave's trigger), compaction evaluators deciding where to cut (CompAct-Bench cuts at 25/50/75% of a run, a position rule).
- **Impact ceiling:** **floor**: The $t_e$ reading of the six released seeds set beside the six margins and spreads - a footnote the paper's v2 cites as the reading of its own RQ3; requires step 0 and the seeds' rollouts being released; judgment 0.55.; **middle**: The branch-time result on one task adopted as a wipe trigger in one open harness or one chain-of-sessions recipe; requires step 1 surviving; judgment 0.2.; **ceiling**: 'Wipe on green' becomes the default restart rule for long-run modes in two products and the forgetting line's schedule; requires product adoption; judgment 0.05.
- **Relevance:** Narasimhan route: indirect. HAL route: zero. Systems route (L3): weak - a trigger rule for a long-running agent is scheduler-shaped. Industry: direct - a harness trigger that costs nothing to compute. Jacob's edge: a stopping-time quantity defined from the run's own observables, napkin-checkable; GPU numerics zero.
- **Kill probe:** Step 0: $0, 0 GPU-hours, 3 days; dead if the ordering fails in both directions on the released panels or $t_e$ is undefined everywhere. Step 1: about $500, 0 GPU-hours, 7 days; dead if $m(+2) - m(-2) < \delta_F$.
- **Density and ownership:** Not searched this session. From the card and the lane's kill records: the paper owns the natural-stop finding (RQ2: single agents stop after shallow checks pass; a probe sentence recovers 6.7 of 8.8 points for GPT-5.6 and nothing for GPT-6.1) and the fixed-period chain; 2610.20563 owns periodic forgetting; 2609.26779 owns budget-triggered compaction; 2608.16370 (CL-W47-04 record) owns reacquisition cost after compression. No fetched text defines an exhaustion time from a run's own checks or branches a run around it. Owners: the UIUC group holds the seeds and the detector; OpenAI holds the product. Role words for the kill search: early stopping, natural stop, self-verification, differential testing, context reset, restart schedule, plateau detection, stagnation, no-progress detection, stuck detection, periodic forgetting, checkpoint restart.
- **Why now:** The release (2026-11-25) with the detector and six branched seeds; the G.1 and G.2 case studies that put the only clear margin on an exhausted run; 2610.20563 (2026-10) making the schedule question live.
- **Register, and what it is not:** Measurement register: a ruler ($t_e$) that any agent with its own checks exposes at run time, with a trigger rule as the consequence. It is not a new compaction method, not RQ2's probe sentence (which creates checks; this keys the wipe to their exhaustion), and not a claim about what the conversation carries (that is C-W48-33893-1).

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (34 of 34 examples byte-identical at 6 h; 0.69 to 0.006 hidden tests per cycle; margins 0.3-0.7 and 3.5; rerun variation 7.1; chains differ by 2.4). Conditioning set: seed and branch times fixed; arms are product draws on dated versions; $t_e$ is a property of the run (its own checks, detected by command-text rules with stated precision and recall), the margin a property of the handoff protocol; $\lambda$ is defined per panel from the released branch time. Flag: the GPT-5.6 Sol seeds sit in tier3-raw.tar.zst, listed in both READMEs and absent from the tr… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: step 0 at $0 and three days; step 1 at about $500 with no GPU; kills written at both steps; both outcomes informative (a stopping-time trigger, or the context-load mechanism supported and the fixed period kept). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A pressure (the card's open sentence; the fixed-period chain; CliffCompaction's window-fill trigger; the forgetting line's schedule) with a Route B ruler ($t_e$ computable at run time from the agent's own tool outputs). Surprise three ways: expected — the six panels order by $\lambda$ (delta past $t_e$ with its 3.5-point margin above $\delta_F$; lightningcss and solar before $t_e$ inside $\delta_F$) and $m(+2) - m(-2) \ge 2$ points with $m(-2) \le 0$ (judgment 0.5 / 0.45); field assumes — a period or a window fill; belief-changing — flat in $\lambda$ (context load, 0.35). Flag for the k… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: harness builders choosing when to compact or restart long runs (Codex, Claude Code), the forgetting line, subagent-wave buyers (the trigger), compaction evaluators choosing where to cut (CompAct-Bench cuts at 25/50/75% of a run, a position rule). Proper-shaped; golden only if two products adopt the trigger. |
| G4 | mechanism and consequence | Mechanism: before exhaustion the resumed session's plan still has a use (its checks still fail and point somewhere), so a wipe pays the reacquisition cost (2608.16370) for nothing; after exhaustion the only signal left is the carried item, the resumed session replays it (G.2), and a wipe trades a plan with no use for a fresh reading of the notes — so the margin turns on the sign of $\lambda$, not on context fill. Consequences per outcome written above. |
| G5 | durability; lab-adjacent | Flag: a product-version result; the ruler ($t_e$ from the run's own checks) applies to any agent with its own checks and survives the version. L4 density as in CL-W48-10. |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words (early stopping, natural stop, self-verification, differential testing, context reset, restart schedule, plateau detection, stagnation, no-progress detection, stuck detection, periodic forgetting, checkpoint restart). Occupants: the card (natural-stop finding, fixed-period chain, the detector), 2610.20563 (periodic forgetting), 2609.26779 (budget-triggered compaction), 2608.16370 (reacquisition cost). Owners: the UIUC group (seeds and detector), OpenAI (the product). Why now: the release with the detector and six branched seeds (2026-11-25). R… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-12 | Wipe on green: the signal-exhaustion time of a coding run's own checks as the ruler that keys the fresh-versus-resumed… | Step 0: $0, 0 GPU-hours, 3 days; dead if the ordering fails in both directions on the released panels or $t_e$ is undefined everywhere. Step 1: about $500, 0 GPU-hours, 7 days; dead if $m(+2) - m(-2) < \delta_F$. | killed | killed ([record](../../../data/reports/2026-W49-kill-CL-W48-11.md)) |

## Kill search

### Concept level (CL-W48-11) — killed (2026-12-06)
The claim's object does not exist as defined on the run it was read from. The seed's G.1 says that after the 34 shipped examples matched at 6 h the agent 'turns to inputs that it generates itself' and spends 79% of its last cycles fixing mismatches on them; the released tier-2 comparison records (checks_delta_solo.json, 1,278 comparisons) joined to the released tool outputs show 56-89 comparisons an hour through hour 18 with explicit mismatch markers in every hour from 3 to 17, so 'the first hour in which every check came back clean' is undefined for at least 18 of 20 hours on the seed the GPT-5.6 delta panel branched from at 8-12 h, and the probe's own kill clause fires. The instrument is borrowed: the seed's 'precision 1.00 and recall 0.96' is for detecting that a comparison ran from command text, and the release carries no outcome field, so the '$0, 3 days' step is a sketch needing a…
Full record: [`data/reports/2026-W49-kill-CL-W48-11.md`](../../../data/reports/2026-W49-kill-CL-W48-11.md).
**Occupied by:** 2611.33893 sec. 7 (the consequence and the mechanism, the seed's own sentences) and G.1 (the premise contradicted); 2611.22901 (own-tests-pass as the trigger, value of continued work measured); 2609.15309 (signal-keyed per-session budget with a positive result); 2610.13494 (session-cap theory, interruption advantage); 2611.40186 and 2611.22888 (stagnation- and stop-burst-keyed context interventio…
**Why not done before:** The premise is false on the owners' data (self-generated mismatches continue past the hour the claim names) and the trigger is occupied as a stopping rule; the fresh-versus-resumed branch keyed to check outcomes needs an outcome parser over free-form outputs nobody has built, and the only group with the seeds wrote the plateau version of the rule as its own next step. Why now (the 2026-11-25 release) is also the owners' head start.
Closest neighbors (one-sentence trick; one-line difference):
- `2611.33893` When Are Parallel Subagents Effective for Coding? (the seed) — Branch an 8-12 h Codex run into a chain of fresh sessions and a compaction-resumed session on the same code, score every snapshot on hidden tests, and read the resumed run's comparisons feature by feature. *Difference:* none - occupied by its own sentences: sec. 7 'Clearing the context when the score stops rising should help a single agent on any long task' and 'This resembles a random restart that escapes a local minimum'; G.1 contradicts the premise ('It then turns to inpu…
- `2611.22901` Done, But Still Working: Anytime Evaluation of When Coding Agents Should Stop — Replay about 6,000 recorded SWE-bench Verified runs, score every intermediate patch on hidden tests, and compare stop-at-first-pass and stop-after-two-passes with running to the end, decomposing the loss as Delta Q = -r u delta. *Difference:* none for the trigger (own tests pass) and the quantity (value of continued work after it) - occupied; action is stop not wipe, no fresh-session arm ('We do not pursue restarts'), short runs, open models
- `2609.15309` When Agents Slow Down: Elo-per-token Analysis — Track the best solution at each token budget, rate it by Elo against an independent-sampling reference, and set the per-session budget where marginal gain falls to the reference. *Difference:* none for 'wipe when the run's marginal gain dies, not on a clock' - occupied with +264 Elo over one long session; signal is the external score, the claim's is the agent's own checks
- `2610.13494` Humanize MLE Agents: Multi-Agent Session Alternation Beyond Single-Agent Limits — Alternate two agents on a shared workspace, cap each session at k experiments, reset the context between sessions, and prove when the cap beats natural termination through an interruption advantage. *Difference:* the frame (context-reset SMDP, interruption advantage A(x) = V(reset) - Q(continue)); trigger is a count cap chosen over a signal; the deceleration signal is observed, not used; MLE-bench
- `2611.40186` DUPLEX: A Dual-Plane Architecture for Monitored and Staged Repo-Level Code Repair — Every five steps have an evaluator read the last fifteen and, on a repeated error loop or task drift, roll the context and the repository back to a checkpoint. *Difference:* the stagnation-triggered context intervention measured (+2.4 points ablation); rollback not wipe; an LLM judge not check outcomes; SWE-bench Verified
*Search degraded:* s2 (Semantic Scholar skipped); conference exports not built; Q5 and Q6 defective breadth (1,247 and 1,117), on-target hits read by hand; sst/opencode search returned 422 (repository now anomalyco/opencode, searched there); tier3-raw.tar.zst still absent from the Hugging Face tree

### C-W48-12 — killed (2026-12-06)
Killed with the claim: step 0 reads an outcome column the release does not carry (checks_<cell>.json has text, min, actor, verify and no outcome; the detector's precision 1.00 / recall 0.96 is for detecting that a comparison ran), and its own kill clause ('$t_e$ undefined ... while margins vary') fires at $0 on the G.1 run, whose self-generated comparisons mismatch in every hour 3-17.
Full record: [`data/reports/2026-W49-kill-CL-W48-11.md`](../../../data/reports/2026-W49-kill-CL-W48-11.md).
Per position — **solo**: not yet kill-searched; **lab**: not yet kill-searched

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): the exhaustion time of a run's own checks as the ruler that keys the wipe, read first on card 2611.33893's released panels; concept-level kill search scheduled this run
- 2026-11-29 — claim open: W48 run: concept-level kill search owed (the week's budget of 12 went to the ten higher-ranked new claims and two owed thoughts); re-ranked below every kill-searched claim per checklist 2026-11-15 until it runs; no probe is designed before it (rule 17)
- 2026-11-29 — claim open: W48 re-rank after the kill searches: rank 18 -> 8 (open claims only; the four W48 claims owing their kill search sit below every kill-searched claim, checklist 2026-11-15)
- 2026-12-06 — claim killed: concept-level kill search (data/reports/2026-W49-kill-CL-W48-11.md): killed — 2026-12-06 — concept-level kill search (W49, owed from W48): killed, both positions. Gate 0: $t_e$ undefined on the G.1 run — the released tier-2 comparison outputs show self-generated mismatches in every hour 3-17 of 20 ('It then turns to inputs that it generates itself'); the detector's precision is for whether a comp…
- 2026-12-06 — C-W48-12 killed: W49 concept-level kill search of CL-W48-11: probe verdict killed. Killed with the claim: step 0 reads an outcome column the release does not carry (checks_<cell>.json has text, min, actor, verify and no outcome; the detector's precision 1.00 / recall 0.96 is for detecting that a comparison ran), and its own kill clause ('$t_e$ undefined ... while margins vary') fires at $0 on the G.1 run, whose s…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-11`, version 4)
- probe `C-W48-12`: `data/candidates/2026-W48.jsonl`; kill record `data/reports/2026-W49-kill-CL-W48-11.md`
