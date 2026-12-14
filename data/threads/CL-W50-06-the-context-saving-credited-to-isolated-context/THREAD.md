# The context saving credited to isolated-context delegation is gross, not net: after a sub-agent returns, the lead re-reads a measurable share of what the sub-agent already read (the memory kernel of eliminating the sub-agent, in the Mori-Zwanzig sense), and the net saving is the gross times $(1-\kappa)$ minus the brief and return tokens.

`CL-W50-06` · lane **L4** · status **open** · rank — · position solo · refreshed 2026-12-13

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none recorded. Next action: see First steps.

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

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **import:2026-W50-S10xF11** (Sunday run), or run `/kill import:2026-W50-S10xF11` in a session.
2. If it survives: `/redteam import:2026-W50-S10xF11`, then the probe as pre-registered — —
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-13 — claim open: W50 claims stage: born from the S10xF11 import (the only one of four W50 imports filed; S10xF4, S7xF1, S7xF10 already-made); concept-level kill search queued

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W50-06`, version 1)
