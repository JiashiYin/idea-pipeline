# The context saving credited to isolated-context delegation is gross, not net: after a sub-agent returns, the lead re-reads a measurable share of what the sub-agent already read (the memory kernel of eliminating the sub-agent, in the Mori-Zwanzig sense), and the net saving is the gross times $(1-\kappa)$ minus the brief and return tokens.

`CL-W50-06` · lane **L4** · status **killed** · rank — · position solo · refreshed 2026-12-14

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result in print: Librarian 2605.27787 thesis and Table 3; DeLM 2606.10662; Claude Code's launch instruction and tracker #115291/#104543); also Gate 4 (mechanism sentence wrong-signed on the released data: named files re-read 3.9x more than unnamed, the reverse of the pre-registration). Next action: see First steps.

## The claim

- **Headline:** The context saving credited to isolated-context delegation is gross, not net: after a sub-agent returns, the lead re-reads a measurable share of what the sub-agent already read (the memory kernel of eliminating the sub-agent, in the Mori-Zwanzig sense), and the net saving is the gross times $(1-\kappa)$ minus the brief and return tokens.
- **Current belief (the field's):** That delegation saves context by construction: 'subagents ... return only summarized results, conserving the main agent's context budget' (SearchSwarm 2606.09730); full traces 'would undermine the context-saving benefits of delegation' (Lost in Delegation, the CL-W46-03 card); 'effective context offloading' (MS-Eval 2610.22869). The one lead-side number in print is uninterpreted: Delegent (2611.33098) prints that sub-agents read about 30 files per DeepSWE task while the lead 'reads and edits code about as often as before' (sec. 5), and never asks whether the lead's reads are the sub-agent's files again. Fetched by the W50 stage-7 agent, 2026-12-13.
- **If true:** Orchestration-harness builders (Claude Code's Agent tool and Delegent's report format; Codex; SearchSwarm's harness; MS-Eval's MAD-SAE harness): Report the net context saving of delegation as gross tool-output tokens offloaded times $(1-\kappa)$ minus brief and return tokens, and add a touched-set field (files read with ranges, commands run with exit status, URLs fetched) to the sub-agent return so the lead reads by path instead of searching again.; Cost-accounting and benchmark owners (HarnessTax's per-run tables; MS-Eval's OU and MSQ; ACEM 2608.02582; the lane's S6 cost shape): A re-acquisition column beside the sub-agent token column, so that 'context offloading' is netted per task and per lead model before it enters a cost-per-task comparison.; The inter-agent communication-format line (PACT 2606.05304; Attention Tax, Handoff Tax 2610.06069; Routed Graph Handoff 2608.25277): Grade a return or handoff note by the kernel it leaves (how much the receiver pulls back from the sender's dropped trajectory) as a second axis beside accuracy-versus-tokens, which turns 'what should agents say' into 'what must the receiver never have to re-read'.
- **If false:** Dead if $\kappa_{\mathrm{file}} < 0.05$ and $\kappa_{\mathrm{tok}} < 0.05$ on both lead models (the elimination is clean; the memoryless delegation model holds and the lane's gross saving is net — a citable confirmation that the delegation-cost line's ledgers are complete). Also dead as a lever if $r_{\mathrm{unnamed}}$ and $r_{\mathrm{named}}$ are within 1.2x of each other (the kernel does not depend on the return's content; no schema shortens it; the finding reduces to Delegent's 'reads about as often as before'). Demoted to a footnote if $0.05 \le \kappa_{\mathrm{file}} < 0.2$: a correction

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
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe import:2026-W50-S10xF11 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |


Also under this claim (no scorecard yet): import:2026-W50-S10xF11 (0 GPU-h, about $100, 3 d; Delegent rerun on 50 SWE-bench Verified tasks x 2 repeats x 2 arms with Claude Code session JSONL; Dead if:…

## Kill search

### Concept level (CL-W50-06) — killed (2026-12-13)
The claim's expected result (after a return the lead re-reads a measurable share of what its sub-agent read, so delegation's context saving is overstated) is the stated thesis of Librarian (2605.27787, 2026-05-27: 'agents repeatedly re-explore overlapping repository regions'), whose Table 3 prints the orchestrator's duplicate reads of the navigator's regions (9.9% of BOAD's file-read output tokens) by source role and whose lever (pointer-only sub-agent answers that the harness expands into verbatim excerpts so the orchestrator never re-reads) is shipped; DeLM (2606.10662) names the same cost ('redoing a peer's work', agents 'rediscover what their peers have already found') on Claude Code and Codex and removes it with a shared context; Claude Code's own launch text tells the lead 'Do not duplicate this agent's work' and its tracker asks for a shared file-read cache. The $0 census on 345…
**Occupied by:** ['2605.27787', '2606.10662', '2611.33893', '2612.11850', '2607.20972']
**Why not done before:** It has been done under other communities' words: Librarian (2026-05-27) measured cross-agent duplicate reads by source role including the orchestrator and shipped the pointer-expansion lever; DeLM (2026-06-09) named 'redoing a peer's work' on product harnesses and removed it with a shared context; 2612.11850 and 2607.20972 measured the same kernel on the summary and compaction boundaries; 2611.33893 Table 17 measured the lead's re-check after hand-backs and called it routine. The per-lead-model share on Claude Code's shipped sub-agents and the sign of the naming effect were not in print and took one afternoon at $0 on HarnessTax (released 2026-12-03), which is the enabling piece the record…
Closest neighbors (one-sentence trick; one-line difference):
- `2605.27787` Long Live the Librarian! A Persistent Search Sub-Agent for Energy-Efficient Multi-Agent S… — One long-lived search sub-agent keeps a cumulative record of every line it has viewed across invocations and answers the orchestrator with pointers the harness expands into verbatim excerpts, so no role re-reads or re-emits the same regions; GPU energy per ep… *Difference:* none for the mechanism, the measurement (Table 3: orchestrator re-reading the navigator's regions at 9.9% of file-read output tokens, cross-agent and within-invocation cells) and the lever — occupied; open by its own text: models over 27B active parameters, p…
- `2611.33893` When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Constr… — Compare one agent against a lead with parallel sub-agents at equal time and cost on repository construction, with intervention experiments and trajectory reading. *Difference:* Table 17 measures the lead's re-check after 562 hand-backs (97% within 10 min) and attributes it to routine ('90% of hand-backs already had a comparison in the 10 minutes before them') — the record's own 'kernel is the lead's habit' kill, on the test channel;…
- `2612.11850` Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Age… — Measure inside a production coding agent what the harness bills and name the defects that re-bill paid context. *Difference:* the kernel of a lossy read-summary measured at 100% ('Every summarized read of a 100-400-line file was followed by a ranged re-read of the same file') and fixed by reading whole; its sub-agent arm never delegated
- `2607.20972` Delivery, Not Storage: Cue-Anchored Working Memory as a Harness Property for Coding Agents — Harness-injected cue-anchored memory, with a measurement of what a session re-buys after compaction. *Difference:* the same quantity on the compaction boundary with a number (39% of 61 intra-session re-reads cross a compaction; 10.9% re-exploration share of exploration calls); no sub-agents
- `2606.10662` Decentralized Multi-Agent Systems with Shared Context — Replace the main agent with a shared context and a task queue so parallel agents publish findings as they go and never wait on or redo a peer. *Difference:* names the cost ('bubbles ... redoing a peer's work'; agents 'rediscover what their peers have already found') on Claude Code and Codex and ships the structural lever; measured as time and accuracy, not as a re-read share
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

- 2026-12-13 — claim open: W50 claims stage: born from the S10xF11 import (the only one of four W50 imports filed; S10xF4, S7xF1, S7xF10 already-made); concept-level kill search queued
- 2026-12-13 — claim killed: W50 concept-level kill search (data/reports/2026-W50-kill-CL-W50-06.md): killed; gate: Gate 2B (expected result in print: Librarian 2605.27787 thesis and Table 3; DeLM 2606.10662; Claude Code's launch instruction and tracker #115291/#104543); also Gate 4 (mechanism sentence wrong-signed; The claim's expected result (after a return the lead re-reads a measurable share of what its sub-agent read, s…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-06`, version 2)
