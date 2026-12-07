# Agent leaderboards count the unit they score, not the unit they sample: SWE-bench Verified's 500 instances and Terminal-Bench 4.0's 330 trials per entry each resolve like fewer than half as many independent draws, because instances of one repository and trials of one task move together.

`CL-W48-01` · lane **L1** · status **killed** · rank None · position solo · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 6 (occupied on both halves: 2611.33622 2026-11-25 for the repository design effect on SWE-bench Verified with the widened-interval recipe; LessWrong 2026-08-05 for the task ICC 0.5-0.8 and 'half the size' on Terminal-Bench 2.0; 2610.05830 2026-10-05 for the repository-hierarchical bootstrap on Verified) and Gate 2B (the claim's expected column equals the evaluation-statistics community's stated position with numbers on both boards; both $0 censuses observed the expected band); Gate 4 on the SWE-bench consequence (the instance-level audits separate 0 of 29 adjacent pairs, so a wider interval changes no verdict); Gate 0 on the conditioning sentence (the design effect at m~=129 is a super-population reading; with all 12 repositories drawn the finite-population correction zeroes the between-repository term, 2611.33622). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** Agent leaderboards count the unit they score, not the unit they sample: SWE-bench Verified's 500 instances and Terminal-Bench 4.0's 330 trials per entry each resolve like fewer than half as many independent draws, because instances of one repository and trials of one task move together.
- **Current belief (the field's):** 2611.21515 (card, full text) sec. III-C: an 'exact two-sided McNemar test on $Y_{ij}$ versus $Y_{i'j}$ over shared tasks' with the floor written in instances ('$m \ge 6$ is needed at $\alpha = 0.05$ and the smallest resolvable observed gap is $6/n$'); 2609.17394 (abstract, CL-W44-02 kill record): 'exact paired McNemar tests' on 254 SWE-bench submissions, 'none of the 29 adjacent Verified top-thirty pairs' separate; card 2611.31619 (full text) states the source rule by fiat and never tests it — App. A.4: 'Datasets are the independent unit, and configurations of one dataset are correlated.' and 'Rolling windows and repeat runs vary inside a configuration's score, so the standard error between datasets already contains their variation.'; App. C: sources 'fixed before any of its scores was analysed'. Terminal-Bench 4.0's board columns show n_trials = 330 beside accuracy_ci95_half_width of 2.45 to 3.94 points (C-W44-19 red team record, fetched 2026-11-02), and the W44 pressure reading R03 read the top three effort levels as 'inside one interval at n = 330 trials'.
- **If true:** Boards report the sampled unit beside the scored unit: SWE-bench shows $n_{\mathrm{eff}}$ or a repository-clustered resolution and stratifies Verified-style subsets by repository; Harbor replaces the trial-counted half-width with the task-clustered interval and the paired resolution; the instance-level McNemar audits (2611.21515, 2609.17394) are re-read at the repository level; the refresh question (more instances from the same repositories, more trials per task, or new sources) is answered per board from $\rho$.
- **If false:** If median $\rho_{ab} < 0.005$ on Verified and Terminal-Bench's half-width reproduces under a task-level rule: instances are exchangeable for paired differences, the published audits are certified at their own unit, the cheap refresh (more instances from the same repositories) is the right one, and the record is a one-table certificate for both boards — the first clustered reading of an agent board either way.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: card 2611.31619's resolution-versus-gap reading and its disclosure list, with the sentence that boards 'rank 3.6-19 times finer' than they resolve; the Terminal-Bench 4.0 release note's 'TB 4.0 has fewer agent timeouts and errors than 3.0, reducing measurement noise' (CL-W44-02 kill record), a noise statement with no unit named; R03's effort-level reading at 'n = 330 trials'. Who pays: Harbor and the Terminal-Bench team (the column), every lab whose launch table cites a Terminal-Bench gap of one to three points, and the effort-level readers (R03; the Haiku 5.5 card's under-2-point band per the CL-W43-14 record).
- **Impact ceiling:** **floor**: A one-table note: the unit the board counts, $\rho^{\mathrm{tr}}$ per entry, the two standard errors, $R$ and $R^{\mathrm{disp}}$, the tier; cited by Harbor and by Vernier's v2 as the agent-board replicate case. Requires steps 0-1. Judgment 0.55.; **middle**: Harbor replaces or supplements accuracy_ci95_half_width with the task-clustered interval and displays the board's paired resolution; the effort-level readings are re-stated at the task unit. Requires the expected outcome and one maintainer. Judgment 0.25.; **ceiling**: Agent boards with replicates (Terminal-Bench, tau-bench's pass^k boards, HAL once it replicates) report the task-level interval and the replicate design effect as a rule, and the refresh question (more trials or more tasks) is answered per board from $\rho^{\mathrm{tr}}$. Requires adoption by two boards. Judgment 0.1.
- **Relevance:** HAL route (Narayanan): indirect now (HAL has one run per configuration, 'Only four repeated-configuration groups', card 2611.21515), direct once it replicates; the identity tells HAL what five trials would buy. Narasimhan route (tau-family): direct in form, pass^k boards replicate within tasks and the same identity applies. Evaluators: direct. Industry: direct, launch tables cite Terminal-Bench gaps of one to three points. Jacob's edge: the variance identity and the design effect are napkin-checkable; the reproduction of a displayed number from a record is numerics; GPU zero.
- **Kill probe:** Steps 0-1: $0, 0 GPU-h, 2 days (3 with the 3.0 snapshot); dead if $h_a$ reproduces under a task-level rule and $R \le 1.3\,R^{\mathrm{disp}}$; dead at step 0 if the per-trial action is gone or no rule reproduces $h_a$.
- **Density and ownership:** Not searched this session. What the card and the lane's records establish: 2611.31619 owns the resolution definition, the replicate-inside-the-unit rule and the disclosure checklist on forecasting boards with one run per entry (no replicate design effect is in its text); the C-W44-19 red team (this repo, 2026-11-02) owns the Hub payload method and the counting-rule facts but computed a version-pair DiD, not an interval audit; CL-W43-14 (killed 2026-11-02) establishes that the run-to-run term is stated knowledge and lists the task-first position (L08, pressure #7) and the nested-bootstrap method (2605.08261) as the field's; 2512.06710 (ICC on GAIA and FRAMES) owns the trial-in-query ICC as a replicate rule on non-agent-board data; 2609.26826 (CL-W44-02 record) owns the all-fail task census on the 3.0 production record. Nothing in the records reproduces a board's displayed interval from i…
- **Why now:** 2611.31619 (2026-11-23) for the definition and the replicate rule; the Hub's per-trial record established as public on 2026-11-02 (C-W44-19); Terminal-Bench 4.0's board filled 2026-10-06 with a displayed interval column, the first agent board in the lane's records to display one beside a per-trial record.
- **Register, and what it is not:** Measurement: a ruler on one shipped column with a reporting consequence (which interval to display; whether to buy trials or tasks). It is not Vernier on a new board (Vernier has no replicate layer and never reproduces a displayed interval), not a version-pair or repair claim (CL-W44-02's territory), not the run-to-run term as a headline (CL-W43-14), and not a claim about which agent is best.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched with denominators (500 instances in 12 repositories, django/django 231, from the Hugging Face datasets-server statistics 2026-11-29; $\tilde m = 64{,}600 / 500 = 129.2$; 35 x 66 x 5 trials with 32 reward-None trials and half-widths 2.45-3.94 from the C-W44-19 record; floor $6/n$ and MDE 20.7 pp from 2611.21515). Conditioning sets written in both candidates: on Verified the repositories are the draw and instances are fixed within them, with the run term inside the within-repository residual; on Terminal-Bench the 66 tasks are the draw and each entry's fiv… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: both probes $0 and under four days on public files; kills written; both outcomes informative (a certificate of the published audits' unit, or the first clustered resolution of an agent board). Dead-at-step-0 clauses written (results.json completeness; the Hub action). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): 'how many independent tasks a board has' made measurable as $n_{\mathrm{eff}} = n / \mathrm{DEFF}$ from data the boards already publish. Surprise three ways: expected — median $\rho_{ab}$ 0.01-0.03 on Verified ($n_{\mathrm{eff}}$ 100-220) and $\rho^{\mathrm{tr}}$ 0.5-0.7 on Terminal-Bench (interval 1.7-1.95x too narrow) (judgment 0.5 each); field assumes — instances and trials are the unit (2611.21515 sec. III-C; the board's n_trials column); belief-changing — $\rho_{ab} < 0.005$ (the cheap refresh is right, 0.2) or $\rho^{\mathrm{tr}} < 0.3$ (trials buy more than tasks, the… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Community-wide in shape: SWE-bench's maintainers (unit to add at refresh; stratified subsets), Harbor (the displayed column), HAL (Mini subset composition; what five trials would buy), every instance-level audit author (2611.21515, 2609.17394, UTBoost, ABA), every launch table citing a one-to-three-point gap. Golden only if two boards adopt the sampled-unit line; proper on one. |
| G4 | mechanism and consequence | Mechanism: paired differences on instances from one repository share the repository's shift ($u_g$) and trials of one task share the task's shift ($v_j$), so the variance of a board mean is $\frac{1}{T}\big(\sigma_v^2 + \sigma_w^2 / k\big)$, not $A(1 - A) / (Tk)$; the ratio is $1 + (k - 1)\rho$, and with one repository holding 46% of Verified the Kish cluster size is 129, so even $\rho = 0.01$ more than doubles the variance. Consequences per outcome written in if_true and if_false. |
| G5 | durability; lab-adjacent | Durable: the design effect applies to any board with nested units or replicates; the numbers are the boards' at one snapshot, the ruler survives the refresh. Not head-to-head with a lab. |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the eval-statistics role words (clustered standard errors, design effect, intraclass correlation, effective sample size, hierarchical bootstrap, 'how many trials', pass^k, 'confidence interval' on leaderboards) and the board words ('SWE-bench Verified', 'Verified Mini', repository, Django, 'Terminal-Bench', Harbor, trials). Occupants to separate first: 2610.00651 ('More Tasks Won't (Always) Fix An Agent Leaderboard', a scaffold-coverage mechanism, not nesting), 2512.06710 (ICC on the run facet), 2605.08261 (nested bootstrap as method), 2411.00640 (clustered… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-06 | Five trials are not five tasks: the unit behind Terminal-Bench 4.0's displayed interval against its paired, task-cluste… | Steps 0-1: $0, 0 GPU-h, 2 days (3 with the 3.0 snapshot); dead if $h_a$ reproduces under a task-level rule and $R \le 1.3\,R^{\mathrm{disp}}$; dead at step 0 if the per-trial action is gone or no rule reproduces $h_a$. | killed | — |
| C-W48-05 | Twelve repositories, not five hundred instances: the sampled unit of SWE-bench Verified and what the instance-level McN… | Steps 0-2: $0, 0 GPU-h, 3 days (4 with HAL); dead if median $\rho_{ab} < 0.005$ and the Django-versus-rest reversals sit inside the random-subset null; dead at step 0 if fewer than 20 top-thirty entries publish complete results.json. | killed | — |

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): two probes from card 2611.31619 on one identity, the source facet on SWE-bench Verified and the replicate facet on Terminal-Bench 4.0; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-01.md): killed — gate Gate 6 (occupied on both halves: 2611.33622 2026-11-25 for the repository design effect on SWE-bench Verified with the widened-interval recipe; LessWrong 2026-08-05 for the task ICC 0.5-0.8 and 'half ; The SWE-bench half was published four days before the claim was born: 2611.33622 estimates the within-repository i…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-06 killed: W48 concept-level kill search of CL-W48-01: probe verdict killed. Run at $0 inside the search (public Harbor API, 67 entries x 66 tasks x 5 trials, 22,110 trials, None=0, last attempt): the displayed half-width reproduces on 58 of 67 rows within 0.05 points under h = 1.96 (1/T) sqrt(sum_j s_j^2/k) — replicate noise with tasks fixed, a rule not on the probe's list; trial-binomial is 1.43x the disp…
- 2026-11-29 — C-W48-05 killed: W48 concept-level kill search of CL-W48-01: probe verdict killed. Run at $0 inside the search (top 40 of the 2026-11-29 Verified board, 39 complete; 31 results.json + 8 page-embedded per-instance rows): paired within-repository rho_ab median 0.013 over 29 top-thirty adjacent pairs (0.016 top ten; 17 of 29 above 0.01, 10 below 0.005), Kish DEFF 2.6 and n_eff 189 under the random-repository reading…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-01`, version 3)
- probe `C-W48-06`: `data/candidates/2026-W48.jsonl`
- probe `C-W48-05`: `data/candidates/2026-W48.jsonl`
