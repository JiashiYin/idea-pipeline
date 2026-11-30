# Past the point where a long coding run's own checks all pass, the stall of a resumed session travels with the next-step line of its compaction summary, not with the conversation's length: a fresh session handed that summary stalls the same way, and a fresh session reading the same item from the notes on disk does not.

`CL-W48-10` · lane **L4** · status **killed** · rank None · position both · refreshed 2026-11-29

## Status

Killed — see the kill section. Failing gate: Gate 2B (both clauses: the length rival is dead in the seed's own protocol and record; 'the notes do not bind' is the seed's sec. 5.1 sentence on the only run with a margin; the channel mechanism is 2610.30571's attribution and Codex #63017's reproduction); Gate 0 ('the summary' is fifteen re-draws, and the seed dates the narrowing before the first post-restart compaction); Gate 6 (mechanism occupied; the owners' manifest holds an unreported short-notes arm on the claim's panel); Gate 1 weak (step 0 reproduces G.2 on n = 1; step 1 three replicates against 7.1-point rerun variation); Gate 4 (if_true is the one-sentence fix already in print and on the trackers). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** Past the point where a long coding run's own checks all pass, the stall of a resumed session travels with the next-step line of its compaction summary, not with the conversation's length: a fresh session handed that summary stalls the same way, and a fresh session reading the same item from the notes on disk does not.
- **Current belief (the field's):** 2611.33893 (card, full text) sec. 7: 'Why a fresh context helps is still open.'; G.1 for one run: 'Context loss is not the cause.'; G.2: the resumed session's summary 'named one open item' and 52 of its 55 first-hour comparisons replayed it while 'Only one of the 173 failing tests concerns language highlighting'; the notes the fresh session reads are 'never characterised or removed' (card weakest_component). CompAct-Bench 2611.25673 sec. 3.3 (CL-W47-04 record): '$M_b$ mainly needs to carry information that is not directly recoverable from the current state, such as prior decisions, rejected alternatives, and unresolved next steps.' 2610.20563 (card neighbour, abstract): forgetting works because agents 'anchored to their own past attempts make fewer and smaller edits' — the anchor is the whole session, unlocated. Complaint titles (CL-W47-04 record): anthropics/claude-code #75759 'Context compaction loses intra-session work memory', #91351 'Context Compaction Loses Task State and Recent Work Details'.
- **If true:** After self-check exhaustion the compaction rule inverts — carry the state, drop the plan — and a one-line edit of the compaction prompt replaces the three-hour wipe; 2610.20563's periodic forgetting is explained as deleting one carried line; CompAct-Bench's 'unresolved next steps' criterion gets a regime clause; harness builders (Codex, Claude Code) change the prompt, not the schedule.
- **If false:** If arm S gains like arm F in 3 of 3 replicates: the fresh-session gain is a context-load effect, the summary's content is exonerated, and the quantity to report for resume-versus-wipe is the Handoff Tax's attention-load term (2610.06069) — a citable negative for the forgetting line and the card's G.2 reading. If $m \le \delta_F$ in every released panel: the paper's RQ3 fresh-context result is inside the noise of two chains from one workspace — one citable sentence at $0.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: 2611.33893 sec. 7 'Why a fresh context helps is still open.', sec. 6 'fresh context is tested on Codex alone', G.2 'read the implementation notes and the manual' with the notes never characterised (card, weakest_component); 2610.20563's anchoring mechanism; CompAct-Bench's 'unresolved next steps' rule; the two claude-code complaint titles asking for more task state retained. Who pays: harness builders who write compaction prompts (Codex, Claude Code), the periodic-forgetting line (automated research teams), compaction evaluators whose criteria say what a summary must keep.
- **Impact ceiling:** **floor**: The $0 reading of the six released panels - what the notes and summaries carried, $\theta_R$ per panel, and the margin beside the replicate spread - cited by the paper's v2 and by the next fresh-context paper as the characterisation the paper omitted; requires step 0; judgment 0.6.; **middle**: The four-arm result on one task, cited by the next forgetting and compaction papers as 'the anchor is one carried line' (or as its negative); requires step 1 surviving its own replicate spread; judgment 0.25.; **ceiling**: Compaction prompts in two harnesses carry a state-not-plan rule after self-check exhaustion and forgetting schedules are replaced by summary edits; requires adoption by a product team; judgment 0.05.
- **Relevance:** Narasimhan route (self-evolving interest): indirect - the notes are a self-written memory and the summary a message to the agent's future self, the lane sentence's object. HAL route: zero. Systems route (L3): zero. Industry: direct - the compaction prompt and the resume behaviour are product knobs. Jacob's edge: the paired-replicate design and the count-matched edit are napkin-checkable; GPU numerics zero.
- **Kill probe:** Step 0: $0, 0 GPU-hours, 3 days; dead if $m \le \delta_F$ in all six panels or $\theta_R < 0.5$ wherever $m > \delta_F$; dead at unpacking if the chain arms' rollouts lack tool outputs or per-snapshot scores. Step 1: about $450, 0 GPU-hours, 6 days; dead if arm S gains like arm F in 3 of 3 replicates.
- **Density and ownership:** Not searched this session. From the card and the lane's kill records: 2610.20563 owns 'wiping helps because agents anchor to their past attempts' (whole-session anchor, periodic schedule, scored verifier); 2610.06069 owns the continue-versus-start-from-note measurement with the context-load term removed, the rival mechanism here; 2611.06545 owns the one-sentence summary edit replayed from the same snapshot with a count-matched control (permission ledgers, 8B-21B models); CompAct-Bench owns the 'unresolved next steps' criterion; 2605.23296 and TRACE Eq. 5 establish that a summary is one draw, so the resumed arm's summary must be re-drawn across replicates. Lane rate about 3-4 compaction papers a week (CL-W45-08, CL-W47-04). Owners: the UIUC group (Lyu, Yin, Zhang) holds the six seed workspaces and names the question open; OpenAI's Codex team holds the compaction prompt. Role words for th…
- **Why now:** The release (2026-11-25; supplement present 2026-11-29) is the enabling piece: six resume-versus-wipe pairs from identical workspaces with the notes and summaries inside the rollouts; CompAct-Bench's rule (2026-11-19) and 2611.06545's edit design (2026-11-04) are three weeks old.
- **Register, and what it is not:** Measurement with a recipe consequence (a compaction-prompt rule after self-check exhaustion), on a shipped product at dated versions. It is not a new compaction method, not the paper's chain on another benchmark, not a claim about subagents, and not a re-test of whether forgetting helps.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched from the card (margins 0.3-0.7 points on GPT-5.6 Sol panels and 3.5 on GPT-6.1 delta from one resumed run; 52 of 55 comparisons on the open item; 1 of 173 failing tests on it; rerun variation 7.1 points; two chains differ by 2.4 at the end on delta) and the release layout (supplement 973 MB with rollouts/, scores/, MANIFEST.tsv; tier3-raw listed and absent). Conditioning set: seed workspace, branch time and reference program fixed; each arm one draw of Codex CLI at the shipped configs/codex/ settings (sampling unstated, flagged); the margin is a property… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: step 0 at $0 and three days on public rollouts, step 1 at about $450 with no GPU; kills written at both steps; both outcomes informative (a compaction-prompt rule, or an exoneration of the summary with the attention-load term as the quantity). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A pressure (the card's open sentence; two claude-code complaint titles asking for more task state; CompAct-Bench's rule) with a Route B surprise: expected — $m > \delta_F$ in at most two of six panels, arm S stalls like R with $\theta_S \ge 0.7$ and $\bar G_{F-} \ge \bar G_F$ (judgment 0.5 / 0.6); field assumes — compaction must keep unresolved next steps, and the anchor is the whole session; belief-changing — S gains like F (context load, 0.3) or the notes name the same item so F and F- coincide and the channel binds (0.4; then that is the headline). Flag for the kill search: 2610.0606… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: harness builders writing compaction prompts (Codex, Claude Code), the periodic-forgetting line (automated research teams), compaction evaluators whose criteria say what a summary must keep (CompAct-Bench, Compact-Bench). Proper-shaped; golden only if two harnesses adopt a state-not-plan rule after self-check exhaustion. |
| G4 | mechanism and consequence | Mechanism: after signal exhaustion (every shipped check green, hidden-test gain 0.006 per cycle) the only external signal left is the open item the summary names, and a sentence in the conversation is read as a commitment while the same sentence in a file is read as advice, so the resumed session and the summary-handed session replay the item (52 of 55 comparisons) and the notes-reading session does not; length is not the carrier because arm S carries the content without the length. Consequences per outcome written above. |
| G5 | durability; lab-adjacent | Flag: a product-version result (Codex CLI at dated configs); the rule (what a compaction carries after exhaustion) survives the version, the margins do not. L4 is dense (3-4 compaction papers a week per CL-W45-08 and CL-W47-04) and the race window is checked at the kill search. |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words (fresh context, context reset, session restart, periodic forgetting, resume, handoff note, scratchpad, notes file, compaction summary, pending tasks, next steps, task state, anchoring, sunk cost, stagnation, plateau). Occupants: 2610.20563 (whole-session anchor, periodic schedule), 2610.06069 (continue-versus-note with context load removed), 2611.06545 (one-line summary edit with count-matched control), CompAct-Bench (the criterion), 2605.23296 and TRACE (a summary is one draw). Owners: the UIUC group (Lyu, Yin, Zhang) holds the six seed works… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-11 | Who carries the stall: the compaction summary as sole carrier against notes with the next-step line removed, on the rel… | Step 0: $0, 0 GPU-hours, 3 days; dead if $m \le \delta_F$ in all six panels or $\theta_R < 0.5$ wherever $m > \delta_F$; dead at unpacking if the chain arms' rollouts lack tool outputs or per-snapshot scores. Step 1: about $450, 0 GPU-hour… | killed | — |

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): the carrier of the resume-versus-wipe stall located by a four-arm branch on card 2611.33893's released chains; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-10.md): killed — gate Gate 2B (both clauses: the length rival is dead in the seed's own protocol and record; 'the notes do not bind' is the seed's sec. 5.1 sentence on the only run with a margin; the channel mechanism is 2; The claim's first clause, 'not with the conversation's length', is settled by the seed: the GPT-6.1 delta resumed…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-11 killed: W48 concept-level kill search of CL-W48-10: probe verdict killed. killed with the claim: step 0 reproduces G.2 on one resumed run (five of six panels are 'about half a point' by the seed; the sixth's resumed line is Single-Extended's own continuation, g61-ext-r1/r2); step 1's arm S tests 2610.30571's channel mechanism on a product whose retained-message channel is under patch, with three replicat…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-10`, version 3)
- probe `C-W48-11`: `data/candidates/2026-W48.jsonl`
