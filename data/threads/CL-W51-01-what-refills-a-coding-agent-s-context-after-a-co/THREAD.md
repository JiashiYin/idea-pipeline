# What refills a coding agent's context after a compaction is the agent's own reasoning, not the files it re-reads: in Claude Code with Claude models 60-85% of the refill is model output and under 7% is re-read files, so compaction thrash at a tight trigger is a reasoning-budget collision and not a working set that does not fit.

`CL-W51-01` · lane **L4** · status **killed** · rank 7 · position solo · refreshed 2026-12-20

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result equals the field's stated knowledge), with Gate 4 (if_true equals shipped levers: clear_thinking_20251015, 2610.31778's reasoning-block discarding arm) and a Gate 0 defect on the effort clause (no effort contrast in HarnessTax: one level per benchmark). Next action: see First steps.

## The claim

- **Headline:** What refills a coding agent's context after a compaction is the agent's own reasoning, not the files it re-reads: in Claude Code with Claude models 60-85% of the refill is model output and under 7% is re-read files, so compaction thrash at a tight trigger is a reasoning-budget collision and not a working set that does not fit.
- **Current belief (the field's):** That the cycle is read-driven: the seed, sec. 1, 'compaction provokes a read and the read provokes compaction'; its governor's diagnosis 'most often a working set that does not fit above the floor (nine loops)' (sec. 6.1) and its re-acquisition estimate 'its volume per epoch estimates the working set the model tries to hold' (App. G); its $g$ is 'an upper bound on growth in one step' used only as the trigger's reserve (sec. 4.1). The shipped guard: 'A file being read or a tool output is likely too large for the context window. Try reading in smaller chunks' (Claude Code 2.1.280, in every thrash-stopped run's final result). HarnessTax B.3.7: 'After a compaction, the context still holds 28-45K tokens, and the largest turn in each run that Claude Code stops adds 22-70K, so a 64.8K threshold fills again almost at once' — a turn, with no composition; and 'extra cost therefore comes from output and cache writes rather than accumulated context' (on cost, not on the refill). Tracker: #85489 'That diagnosis was wrong in every case we investigated ... What refilled the context was the harness re-injecting the project's instruction files' and asks for 'a per-category breakdown (instruction re-injection: N tokens; tool results: M tokens; file reads: K tokens)' — a breakdown with no model-output category; #100932 'the window left after fixed context ... is tiny'. Pointing our way: 2612.11850's growth law ('thinking included') and its 'dropping effort from high to medium cut cost by 17-40%'.
- **If true:** If true: If the band holds: a thrash guard reports the refill by term (fixed load, re-injection, model output, tool results, re-reads) instead of blaming a file; compaction triggers for reasoning models are set so that $U = \theta' - c_{\mathrm{post}}$ holds at least a handful of the effort level's p90 steps (at 200K / max effort that is the shipped 167K; at a 64.8K or local 32-64K window it is not satisfiable at max effort and the recipe is to cut effort or strip thinking from the tool loop, not files); the seed's governor diagnosis and its $g$ gain a model-output term; HarnessTax's 64.8K arm is read as a thrash-guard arm. If the strong branch holds: 'aggressive compaction lowers success' is retracted for this harness and replaced by 'a trigger below a few reasoning steps trips the guard'. If dead at the low end: the seed's read-evict cycle is the wild mechanism and the guard's message is right; the footnote is the per-model $\phi$ table and the 0-of-49 governor false-positive count.
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-01's killing_experiment.kills_if; expected result on record: Judgment 0.55: $\phi_{\mathrm{model}}$ 0.55-0.85 for every Claude model in Claude Code (step 0: Opus 5.5 at max effort 0.59-0.67 with thinking 76-87% of output; Opus 4.8, Sonnet 4.6 and Kimi K3 at the default 0.82-0.84 on 7-21 runs), 0.3-0.45 for GPT-5.6 through Claude Code whose reasoning is not returned to the context (step 0: 0.37 and 0.39 on 6 runs each, wide); $\phi_{\mathrm{reread}}$ under 0.10 everywhere; at low effort the 64.8K thrash stops fall to 2-6 of 45, calls per epoch rise from 5 

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the seed's model with $g$ as a constant and its governor's working-set diagnosis; HarnessTax's 24-point drop at 64.8K with 15 guard stops counted as failures and 'the largest turn ... adds 22-70K' unexplained; Claude Code's guard message; tracker #85489 and #100932 asking for a refill attribution and reporting the diagnosis wrong; the seed's 'cannot measure a false-positive rate' (sec. 1). Who pays: harness builders setting triggers and writing guards for reasoning models (Claude Code, Codex, pi, OpenClaw, Hermes: every harness that keeps thinking blocks in the tool loop), local-model deployers at 32-64K windows, the seed's authors (the governor's diagnosis and the $g$ term), HarnessTax's readers, and the reasoning-history-compaction line (2611.03852) whose lever is exactly the term found here.
- **Impact ceiling:** **floor**: A per-model, per-trigger refill table ($c_{\mathrm{post}}$, $g$, $\phi$ shares, steps per epoch) with the identity and the two guard replays on 300 released runs, cited by HarnessTax's and the seed's next versions and by the two tracker issues; requires step 1. Judgment 0.6.; **middle**: The effort arm shows thrash is a reasoning-budget collision; Claude Code's guard attributes the refill by term and its trigger documentation states the step budget; the seed's governor adds a model-output clause; small-window deployments of reasoning models carry an effort or thinking-stripping rule. Requires step 2 in the expected band. Judgment 0.25.; **ceiling**: Compaction studies report the refill composition beside the compaction count, triggers are specified in reasoning steps across harnesses, and 'compaction harms success' results are re-read as guard and re-reasoning effects. Requires the strong branch and a second harness. Judgment 0.08.
- **Relevance:** L4 (compaction summaries measured for what they cost): direct — the summary's settled size and the refill it leaves room for. L3 (compaction as a cost lever; true cost structure): direct — the refill is the re-billed output HarnessTax priced. L1 (attribution to who moved): direct — harness guard versus model output. L2: zero. L5: zero. Routes: product teams and harness builders direct; systems route (Netravali, Lloyd) through the serving cost of re-reasoned epochs; Narasimhan weak; HAL zero. Industry: direct (a guard message and a trigger rule). Jacob's edge: a token-budget identity checked on usage records, zero GPU, no background beyond conservation arithmetic.
- **Kill probe:** Step 0 $0 (run); step 1 $0, 2 days; step 2 about $500, 0 GPU-h, 4 days; dead if Claude-model $\phi_{\mathrm{model}} < 0.50$ or $\phi_{\mathrm{reread}} > 0.20$, or if the 64.8K arm at low effort still ends 10 or more of 45 runs at the thrash guard; demoted if the stops vanish without a success change.
- **Density and ownership:** arXiv API 2026-12-20 (7 calls sent, 5 returned; two 429s): id_list of 14 occupants (all abstracts read; HarnessTax and the seed in full text); Q1 twin 'compaction AND (thrashing | thrash | livelock | repeated compaction | compaction loop)' 23 hits, 4 in window on compaction (the seed; 2607.20972; 2607.08032; 2603.09023), none decomposing a refill; Q2 '(reasoning tokens | thinking tokens | thinking blocks | extended thinking | reasoning effort) AND agent AND (context window | compaction | context management | context length)' 18 hits, 3 on target (2611.03852 reasoning-history compaction; 2608.01347 effort x harness cost; 2612.29781), none crossing trigger with effort; Q3 guards '(stuck detection | loop detection | no-progress | progress detection | circuit breaker | infinite loop) AND agent AND (compaction | context window | harness)' 523 hits, a query defect (generic tokens), 2612.27532…
- **Why now:** HarnessTax's release (2026-12-03) with compaction metadata and per-call thinking counts; the seed (2026-12-17) with the arithmetic and the governor; 2612.11850's growth law (2026-12-07); the tracker's two misattribution reports (2026-08, 2026-10).
- **Register, and what it is not:** Measurement with a mechanism and a recipe consequence (a refill ruler, a trigger rule in steps, a guard attribution) on a shipped harness at dated versions, with an identity. It is not a new compaction method, not a re-run of HarnessTax's sweep, not a claim that compaction is harmless (the 100.8K arm's 13 points stand), not a claim about the summary's content, and not the seed's governor on a new harness.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-01 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-01 | Agents thrash on their own thinking, not their files: after a compaction the model's output refills 60-85% of a Claude… | Step 0 $0 (run); step 1 $0, 2 days; step 2 about $500, 0 GPU-h, 4 days; dead if Claude-model $\phi_{\mathrm{model}} < 0.50$ or $\phi_{\mathrm{reread}} > 0.20$, or if the 64.8K arm at low effort still ends 10 or more of 45 runs at the thras… | killed | killed |

## Kill search

### Concept level (CL-W51-01) — killed (2026-12-20)

### C-W51-01 — killed (2026-12-20)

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

- 2026-12-20 — claim open: W51 claims stage (bottom-up): born from C-W51-01; rank 7 (after the five open claims of W45-W46); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-01.md): killed; gate: Gate 2B (expected result equals the field's stated knowledge), with Gate 4 (if_true equals shipped levers: clear_thinking_20251015, 2610.31778's reasoning-block discarding arm) and a Gate 0 defect on the effort clause (no effort contrast in HarnessTax: one level per benchmark); The headline share is HarnessTax'…
- 2026-12-20 — C-W51-01 killed: W51 kill search of CL-W51-01 (data/reports/2026-W51-kill-CL-W51-01.md): killed; Gate 2B (expected result equals the field's stated knowledge), with Gate 4 (if_true equals shipped levers: clear_thinking_20251015, 2610.31778's reasoning-block discarding arm) and a Gate 0 defect on the effort clause (no effort contrast in HarnessTax: one level per benchmark)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-01`, version 2)
- probe `C-W51-01`: `data/candidates/2026-W51.jsonl`
