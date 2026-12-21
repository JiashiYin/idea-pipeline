# No public agent benchmark has ever measured the same frozen system twice, so every cross-date comparison on a leaderboard omits the gauge's stability term; on a frozen Terminal-Bench panel the week-to-week spread of a pinned system exceeds its displayed sampling interval by 1.5 to 3 times.

`CL-W51-09` · lane **L1** · status **open** · rank 9 · position both · refreshed 2026-12-20

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none recorded. Next action: see First steps.

## The claim

- **Headline:** No public agent benchmark has ever measured the same frozen system twice, so every cross-date comparison on a leaderboard omits the gauge's stability term; on a frozen Terminal-Bench panel the week-to-week spread of a pinned system exceeds its displayed sampling interval by 1.5 to 3 times.
- **Current belief (the field's):** {"statement": "Check panel: the 20 Terminal-Bench 4.1 tasks on which the check-standard system's first-week pass rate lies in $[0.2, 0.8]$ (chosen once, then frozen). Check standard: mini-SWE-agent at a pinned commit, an open-weights model of mid-band ability (GLM-5.3-Flash class, 35-45% on the full 4.1 board) served locally with a pinned vLLM build in batch-invariant mode on one H100 with fixed seeds, task images by digest, verifier by commit, host and region fixed. Schedule: $J = 5$ trials per task on one day each week for $L = 8$ weeks (weeks 1-4 the baseline, 5-8 the monitoring stage), plus a control arm at $0.1\\times$ the cost: the same panel and harness with a cheap API model under the same name each week. Quantities: the weekly panel mean $\\bar y_l$; $\\mathrm{SE}_1^2 = T^{-2}\\sum_{j=1}^{T} s_j^2/J$ with $T = 20$ (the board's own displayed rule); $s_3$ the standard deviation of the eight $\\bar y_l$; $R = s_3/\\mathrm{SE}_1$; $s_{\\mathrm{drift}} = \\sqrt{\\max(0, s_3^2 - \\mathrm{SE}_1^2)}$; the per-task share of the excess, $\\sum_l (\\bar y_{jl} - \\bar y_{j\\cdot})^2$ ranked over tasks; the cross-date comparison interval $\\sqrt{\\mathrm{SE}_{1,a}^2 + \\mathrm{SE}_{1,b}^2 + 2 s_{\\mathrm{drift}}^2}$ against the displayed $\\sqrt{\\mathrm{SE}_{1,a}^2 + \\mathrm{SE}_{1,b}^2}$. Pre-registered: (1) $1.5 \\le R \\le 3$ on the local frozen arm; (2) at least half of the excess sits in at most five tasks, and those tasks are ones whose instruction, tests or image reach the network, a package index, a public API or wall-clock time (coded before the runs from the task files); (3) the API arm's $R$ exceeds the local arm's (model-side drift adds to gauge drift); (4) under (1), the cross-date interval for two rows at the board's median displayed half-width (3.2 points) widens by at least a third.", "expected": "Judgment, not evidence: probability 0.45 for (1), placed by the owners' own defect taxonomy ('task drift: the task changed after release because of mutable external state, such as package versions, network resources, public APIs, or web content'; 'auditing alone did not capture task drift reliably in the pilot runs', 2611.08417 sec. 5 and App. A) and by the fact that 2.0's trackers held 'over 50 open reports tagged as task defects' within months; probability 0.5 for (2), the assignable-cause structure Shewhart charts exist to find; probability 0.6 for (3), given the API-drift line (2307.09009; 2512.03816 detects 'changes as small as one step of fine-tuning' in served models); (4) is arithmetic from (1). The verifier stage contributes little: the owners' 4.1 regrade of 11,550 stored trials produced 28 non-determinism flips (0.24%), so the excess, if any, is in the agent-run stage.", "field_assumes": "That a pinned benchmark version with a pinned harness reproduces a frozen agent to within sampling noise, $R \\approx 1$, so that the displayed half-width is the comparison interval across dates and drift is an event to be found by audit and repaired, not a quantity to be charted: 2611.08417 handles task drift by repair convention ('make the dependency reproducible where possible and remove any dependency that prevents the oracle from running reliably') and revalidates on events ('as models improve, both evaluation assumptions and resource settings may need to be revalidated'); 2611.04399 asks to 'pin evaluator versions with a published re-grade diff', a changelog, not a monitor; the Terminal-Bench 4.x board displays one row per system with a same-day replicate interval and no re-measured row (census above); 2610.00651 and 2612.12308 decompose variance into task, run, scaffold and judge facets and have no occasion facet because no board has supplied one. None of the four states $R$; the assumption is implicit in the interval and the one-row-per-system design.", "would_change_belief": "If $R \\ge 2$ with the excess in a few network- or clock-dependent tasks: a benchmark version drifts under a frozen agent by more than its displayed interval, the cross-date comparisons that every launch table and every 'rank moved' sentence rests on carry an unaccounted term, and the fix is the metrology one \u2014 a check-standard row re-measured on a schedule, control limits from its spread, a quarantine list of the assignable tasks, and $s_{\\mathrm{drift}}$ in every cross-date interval \u2014 which continuous benchmarks (Terminal-Bench, Harbor-Index, HAL) adopt and the G-theory line adds as an occasion facet. If $R \\le 1.2$: the gauge is stable within a version, the displayed interval is the cross-date interval, 'benchmark maintenance debt' is the deliberate version changes alone, and a citable null tells the churn line that only the version pair needs a bias term (the W44 and W49 objects). If $R \\ge 1.5$ but diffuse across tasks with no assignable cause: the host is the gauge (timeouts under load, 2611.08417's wall-clock result), the lever is the resource specification, and the check-standard chart becomes the owner's host-health monitor rather than a task audit."}
- **If true:** If true: [{"class": "Continuous-benchmark owners and hosts (Terminal-Bench / Harbor Hub, Harbor-Index, SWE-bench, HAL)", "action_changed": "Add a check-standard row \u2014 one frozen open-weights system re-measured on a schedule \u2014 with its control chart and limits published beside the board, re-baselined at each version; report $s_{\\mathrm{drift}}$ and widen every cross-date comparison interval by it; quarantine or repair the tasks that carry the assignable excess before the next version rather than after a tracker report."}, {"class": "Third-party evaluators and labs reading boards across dates (Epoch, Artificial Analysis, vendor launch tables, 'moved three ranks' sentences)", "action_changed": "Compare a new row with an old one using $\\sqrt{\\mathrm{SE}_{1,a}^2 + \\mathrm{SE}_{1,b}^2 + 2 s_{\\mathrm{drift}}^2}$ instead of the displayed replicate interval, and date-stamp every quoted scor
- **If false:** If false: {"design": "Step 0, $0, done inside this stage (2026-12-20): the public-board census above, which establishes that no board holds the measurement and fixes the premise numbers. Step 1, about $40 and 0 GPU-hours, four calendar weeks, half a day of work: the API control arm alone \u2014 the 20-task panel on Terminal-Bench 4.1 under pinned mini-SWE-agent with a cheap API model (DeepSeek V4.1 Flash class: $69 per 330 trials on the 4.1 board through Claude Code, so about $5-10 per 100-trial weekly measurement), once a week for four weeks; this arm cannot attribute drift (model and gauge move togeth

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** Asked for in print: 2611.08417's own taxonomy and admission ('auditing alone did not capture task drift reliably'; 'Freezing environments trades fidelity for reproducibility' with no number); 2611.04399's closing demand that 'the next silent error is caught by the leaderboard itself instead of by an outside reader'; the Terminal-Bench team's position post 'Reuse, regrade, and rerun trials as necessary' (B05, quoted on CL-W44-02); 2610.00651 and 2612.12308, whose variance decompositions stop at the facets the boards supply. Who pays: every board that compares a December row with a September row, every launch table that quotes a board number months after it was measured, and the owners whose trackers fill with 'task defect' reports that a charted check standard would have dated.
- **Impact ceiling:** **floor**: {'result': '$R \\le 1.2$ on both arms: a citable null — within a version a frozen agent reproduces to sampling noise over two months, the displayed interval is the cross-date interval, and benchmark churn is the deliberate version changes alone; the check-standard design survives as the recipe the owners can run for one row a week.', 'requires': 'Step 1 (API arm, $40) or step 2 on one host.', 'pr…; **middle**: {'result': "$1.5 \\le R \\le 3$ with the excess in a handful of network- or clock-dependent tasks: a check-standard row with a chart and $s_{\\mathrm{drift}}$ on Terminal-Bench or Harbor-Index, an occasion facet in the reliability line's decompositions, and a quarantine list that moves task drift from tracker reports to a dated signal.", 'requires': 'Step 2 (eight weeks, about 110 GPU-hours) with…; **ceiling**: {'result': "$R \\ge 3$, the stability term comparable to typical neighbour gaps on the board (the W48 result put the top-ten gaps at 0-5.8 points): cross-date orderings on continuous boards carry an unaccounted interval of the board's own scale, and measurement process control — check standard, chart, re-baseline at each version, drift in every interval — becomes the published practice of continu…
- **Relevance:** **routes**: HAL (Narayanan) and the evaluators: direct — the boards' own interval and the reliability line's missing facet. Narasimhan (tau-family): moderate — a simulator-backed benchmark drifts with its simulator model, and the same check standard applies. Systems route: low-moderate (host load and timeouts as the diffuse-drift reading).; **industry**: Every lab quoting a board number in a launch table; Harbor / Terminal-Bench, SWE-bench and HAL as hosts; Epoch and Artificial Analysis as re-measurers.; **jacob_edge**: A Shewhart chart, a nested variance table and the subtraction formula are hand-checkable; the frozen serving arm rests on his own batch-arithmetic claim (temperature-0 variance is the serving stack's), which here becomes a design requirement; the census and the chart are scripts. Zero in L5 and in RL training dynamics.; **zero_where**: Robot simulators; critics and credit; compaction and memory; a new benchmark or a repair workflow.
- **Kill probe:** **step**: Step 1: the API control arm alone, 20-task Terminal-Bench 4.1 panel under pinned mini-SWE-agent, 100 trials a week for four weeks; then step 2, the local frozen arm for eight weeks with the API arm continued.; **cost**: about $40 then about $150 and 110 GPU-hours; **criterion**: R = s_3 / SE_1 <= 1.2 over eight weekly measurements on the frozen arm with no point outside the k = 3 limits set from weeks 1-4 (or R <= 1.2 on the API arm alone over four weeks); footnote if 1.2 < R < 1.5 or if the excess is on the API arm only; **time**: 4 calendar weeks for step 1, 8 for step 2; half a day plus three days of work
- **Density and ownership:** Density: Q1 28 (0 on target), Q2 15 (0), Q3 368 (over-broad; 1 near), Q4 30 (0), Q5 33 (3 model-side), Q6 148 (3 near), 14 abstracts by id, two HTML full texts grep-read. The continuous-benchmark and instrument line runs about one paper a fortnight (2611.04399 11-03, 2611.08417 11-05, 2612.12308 12-08, picoVMs 12-10, 2612.15434 12-09). Ownership in their words: 'auditing alone did not capture task drift reliably in the pilot runs' and 'Freezing environments trades fidelity for reproducibility' (2611.08417); 'the infrastructure of agent evaluation ... is part of the measurement and fails silently' and 'pin evaluator versions with a published re-grade diff' (2611.04399); 'users expect the served model to remain consistent over time' (2512.03816, the model side); the boards themselves own the one-row-per-system design and the same-day replicate interval (census: 0 repeated frozen systems o…
- **Why now:** The enabling pieces and dates: Terminal-Bench 4.x on the Harbor Hub (board 4.0 2026-08-27; 4.1 regrade 2026-11-09 to 11-16) stores every trial with its date and exposes rows through a public API, so the census is a script and the verifier stage's repeatability is already bounded (28 flips in 11,550); open-weights models of mid-band ability on the 4.1 board (GLM-5.3-Flash 37%, DeepSeek V4.1 Flash 57%) exist, so a frozen check standard with headroom on the panel exists; batch-invariant inference (2025) and the lane's own serving-arithmetic result make a truly frozen serving arm possible, which an API model never was (2307.09009; 2512.03816); 2611.08417 (2026-11-05) named task drift and said its audit could not see it reliably; 2611.04399 (2026-11-03) asked for pinned versions without a monitor. Not done because leaderboards are built as one row per system (census: 0 repeated frozen system…
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe import:2026-W51-S5xF9 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |


Also under this claim (no scorecard yet): import:2026-W51-S5xF9 (import probe: {"design": "Step 0, $0, done inside this stage (2026-12-20): the public-board census above, which establishes that no boar…

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **import:2026-W51-S5xF9** (Sunday run), or run `/kill import:2026-W51-S5xF9` in a session.
2. If it survives: `/redteam import:2026-W51-S5xF9`, then the probe as pre-registered — —
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:


## Log

- 2026-12-20 — claim open: W51 claims stage (top-down): born from import:2026-W51-S5xF9; rank 9 (after the five open claims of W45-W46); concept-level kill search runs this week

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-09`, version 1)
