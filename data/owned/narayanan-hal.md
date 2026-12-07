# Owned-artifact portfolio — Arvind Narayanan (HAL: harness, leaderboard logs, Reliability Dashboard)

Entry-ticket questions for the advisor conversation. Each question is owner-only because of a named data field or
configuration; "not published" is the strongest statement made about the owner. Stage 8, monthly.

## 2026-W44

**Artifact state (fetched 2026-11-02).** `hal-harness` is archived: "HAL leaderboard results are no longer being updated
through this harness. We are focusing our current work on agent reliability"; "HAL is no longer accepting new result
submissions". The HAL paper (2510.11977, ICLR 2026): 21,730 rollouts, 9 models x9 benchmarks, about $40,000, "We share all
agent logs, comprising 2.5B tokens" (encrypted zips, `hal-decrypt`). Harness record per run: `config{agent_name,
benchmark_name, date, run_id, agent_args, run_command, prompt_sensitivity, agent_version}, results{…, total_cost,
latencies}, raw_eval_results, raw_logging_results (Weave: every API call), task_prompts, total_usage, total_cost,
git_info, agent_hash, wall_clock_times, task_step_counts, prompt_sensitivity_metrics{mean_variance, task_variances,
task_min_max_gaps, …}`. The live artifact is the AI Agent Reliability Dashboard (paper 2602.16666 v3, ICML 2026): 15
agents, GAIA (165 validation tasks) and τ-bench airline "clean" (26 tasks), 12 metrics in 4 dimensions, $K = 5$ runs per
task; outcome consistency corrected to $(2\hat p - 1)^2$; final results add GPT-5.5, Gemini 3.1 Pro / 3.5 Flash, Claude
Opus 4.7; "all new models make a noticeable jump in accuracy, but their reliability is not improving at nearly the same
rate." The τ-bench wrapper (`hal/benchmarks/taubench.py`) fixes `user_strategy: llm, user_model: gpt-4o`; upstream
tau-bench's user simulator calls `completion(model=…, messages=…)` with no temperature argument. Limitation text, verbatim:
HAL A3 "High evaluation costs prevent uncertainty estimation … For HAL, we were forced to rely on single runs without
statistical validation for most evaluations"; A4.1 "our cost calculations don't yet account for cache hits, reporting
full token prices instead"; A4.2 "Establishing true causal relationships between observed failures and task outcomes would
require checkpointing agent and environment states at each failure point, then replaying execution with the error
corrected, which is beyond our computational budget at the moment." Reliability §4.1 "We set the temperature to zero so
that any observed variance is attributable to non-sampling sources of stochasticity"; footnote "Reasoning models do not
expose a user-configurable temperature parameter"; §6 "Scaffold diversity … a single well-performing scaffold"; "Choice of
temperature … may overestimate the reliability achievable."

**Q1 (strongest; candidate C-W44-OWN-2; claim CL-W43-J01, also CL-W43-14).** *Where HAL's five temperature-zero runs first
diverge on τ-bench airline: the agent, the simulated user, or the stack.* Owner-only: the $K = 5$ x 15-model x 26-task
Weave traces (every user-simulator call logged; release not stated on the dashboard), the harness config, the budget.
First measurement: align the five transcripts per mixed-outcome cell, record the first differing turn $\tau^\ast$ and its
party; $U$ = share of cells diverging at a user turn; zero dollars, two days. Then three non-reasoning models x 26 x 5
with the user pinned (temperature 0, fixed seed), about $200, recomputing the consistency column. Surprise — ours: $U \ge 0.6$
and pinning lifts τ-bench consistency by at least 0.1; theirs: variance at temperature 0 is "non-sampling"; belief-changing: a
divergence-source column and user-pinned protocol, or the user cleared and the serving stack confirmed as the mechanism.
Adoption: the dashboard, METR-style consistency measurements, τ-bench 2.0's rules. Density: 0 strict; nearest 2609.33812
(identical runs vary more than agents differ; no party attribution), 2610.33012, 2602.07150. Not published by the owner.

**Q2 (CL-W43-14).** *Is the effort effect a single-run artifact?* "higher reasoning effort reducing accuracy in the
majority of runs" came from single runs. 4 effort levels x 5 runs x 2 benchmarks x 3 models about $1,500–3,000, one week.
Surprise: the sign flips in at least 40% of cells once intervals exist. Adoption: every leaderboard with an effort setting.

**Q3 (orphan; owner-cheap).** *Cache-aware re-pricing* of the SWE-agent runs from the Weave usage fields, if cached-token
counts are present; zero dollars, one day. Surprise: costs fall 40–60% (2601.06007 measured 41–80% from caching) and the
top of the SWE-bench Verified Mini frontier reorders. Adoption: the cost axis.

**Q4 (orphan).** *Replay with the error corrected* on τ-bench, the step A4.2 calls beyond budget: for each Docent-flagged
first failure (A7), replay from the step before with a corrected action; counterfactual yield per failure category. 200
replays about $100, three days (DIVERT 2604.21480 shows the state is snapshot-able). Surprise: under half of first failures
flip the outcome; the yield ranking differs from the frequency ranking. Adoption: the log-analysis principles (2605.08545).

**Entry ticket (Q1).** Your $K = 5$ temperature-zero traces can answer which party moves first when two runs of the same
τ-bench task come apart: your harness pins the agent at 0 but runs the gpt-4o user through tau-bench's simulator with no
temperature argument, so the user samples at the provider default. The obvious design, more runs and a wider interval,
fails because it never separates the user's draw from the serving stack's. The identifiable design is a diff: align the
five transcripts of every mixed-outcome cell, record the first differing turn and who wrote it, then re-run three
non-reasoning models with the user pinned and recompute your consistency column; zero dollars for the diff, about $200
for the re-run. Pre-registered: we expect the first divergence at a user turn in most mixed cells and a consistency gain
of 0.1 or more from pinning; your paper attributes the variance to non-sampling sources. Do you want it, and is anyone
doing it?

Solo entry point before asking: 26 tasks x 5 runs x 2 user settings on one cheap model (about $50) gives $U$ for one model.
Records: `C-W44-OWN-2`.

## 2026-W49

**Artifact state (fetched 2026-12-06).** Front page: "Note: We have paused updating HAL leaderboard with new models and are
currently focusing on measuring reliability in AI agents." Harness README (`princeton-pli/hal-harness`, archived): "HAL
leaderboard results are no longer being updated through this harness. We are focusing our current work on agent reliability
[...] we are retiring active PRs against this repository, and the repository is archived for historical reference." Hugging
Face `agent-evals/hal_traces`: 380 encrypted zips, last modified 2026-02-01; 47 τ-bench airline archives (5 unnamed, 15
Generalist, 15 Few-Shot, 12 Tool-Calling), 37 GAIA; **no archive of the dashboard's repeated runs** (issue #148, a request for a
structured release, closed 2026-02-19; the dashboard's "Code" link is the fork `steverab/hal-harness`). Dashboard final
version (ICML 2026): "all new models make a noticeable jump in accuracy, but their reliability is not improving at nearly the
same rate"; outcome consistency fixed to $(2\hat p - 1)^2$; three GAIA leak paths closed (harness PR #179, merged
2026-06-17: "surfacing 261 hidden OpenAI quota events — and emits a re-run list plus `redo_quota_damaged_runs.sh` for
`--continue_run` recovery"; "forcing `temperature=1.0` when reasoning is on" for Opus 4.7). The page's embedded table
(`_lbData`) carries per cell `num_runs`, `accuracy_se`, `consistency_outcome_se` and the per-task success rate $\hat p_t$.
**What the table says and the paper does not:** `num_runs` is 3 on all 15 τ-bench cells and 9 of 15 GAIA cells, 5 on the six
OpenAI GAIA cells (GPT-4 Turbo, GPT-4o Mini, o1, GPT-5.2, GPT-5.2 medium, GPT-5.5); the `reliability_eval` README's "Full GAIA
evaluation" command is `--n 3` (default 5); one o1 τ-bench task has $\hat p_t = 0.5$ (a missing run). The README calls
`C_res` "conditioned on SUCCESS"; the methodology page says "this is not conditioned on task outcome". Since W44: 2611.04399
(2026-11-03) found the cost column summing a tracing parent and its child ("exactly twice their root-span cost", 70 of 134
logged runs), the Generalist's airline episodes graded 51% of the time with the rest stored as reward 0, and grader-replayed
gold actions in 68% of 2,334 airline records; "HAL confirmed its three within five weeks"; the archives and rows are
unchanged. Open limitation text, verbatim: 2611.04399 §3.2 "A model's cell holds one or two runs of about 41 records each,
so the per-model gaps that end within a few points of zero are not resolved by these data"; §8 "The HAL re-grades use the
τ-bench commit HAL's setup pins with the user simulator stubbed, so they evaluate the database and output criteria only";
HAL A4.2 (replay "beyond our computational budget") and reliability §4.1 ("non-sampling sources of stochasticity") unchanged.

**Public finding first ($0, this session; a complaint seed, not a claim).** The consistency score's expectation depends on
$K$: for a task with pass probability $p$, $\mathbb{E}\bigl[(2\hat p - 1)^2\bigr] = 1 - 4p(1-p)\,(1 - 1/K)$, so at $p = 0.5$ a
three-run cell scores 0.333 in expectation and a five-run cell 0.200. On GAIA the six $K = 5$ cells are six of the seven
lowest `C_out` (mean 0.649 against 0.804 for the nine $K = 3$ cells). Down-sampling each five-run cell to three runs exactly
(hypergeometric over the stored pass counts) lifts them by 0.04–0.07 and moves GPT-4o Mini and GPT-4 Turbo above Claude
Sonnet 4; the OpenAI-at-the-bottom pattern survives (GPT-5.5 0.599 → 0.665 against Opus 4.7 0.844). The paper's "$K = 5$"
describes six cells of thirty. A "runs per cell" line belongs beside 2611.04399's five reporting checks.

**W44 questions re-checked.** *Q1 (C-W44-OWN-2, which party moves first) stands*, orphaned and amended: its claim CL-W44-07
was killed 2026-11-08 (Gate 2B on the serving-share clause, not on the party question); the traces are still owner-only
(archive untouched since February; no reliability archives); the diff runs over **three** transcripts per cell, not five, on
the Tool-Calling scaffold (graded fraction 0.98, so the trigger flips of CL-W45-01 are absent), on 122 mixed-outcome cells
(the 26-task per-model mixed shares run 0.115–0.538); grader-injected gold actions (2611.04399 mechanism c) must be stripped
before any action-list alignment, so the diff is over `messages`; the comparator for Step 1 is TRACE 2610.11678's rerun flip
rate of 14.7–16.3% with a temperature-0 GPT-4.1 Mini user, the floor pinning cannot go below; Opus 4.7 runs at a forced
temperature 1.0 and enters only the divergence table. Not published by the owner (arXiv author query 2026-12-06: nothing
from the SAgE group on HAL since 2607.27191). *Q2 (effort as a single-run artifact) is occupied*: 2610.34491 (2026-10-25)
measures the counterfactual effect of effort levels on agentic benchmarks ("higher effort [...] frequently fails on tasks
that lower effort solved"; "up to 42x"); the dashboard's one effort pair at $K = 5$ (GPT-5.2 vs GPT-5.2 medium) gives
$\Delta$accuracy $-1.4$ points on GAIA and $+7.6$ on τ-bench with `accuracy_se` about 0.04, a footnote already in the public
table. *Q3 (cache-aware re-pricing) is closed*: CL-W47-01 (2026-11-22) read `cache_read_input_tokens = 0` on every Anthropic
call (no `cache_control`) and the 2.00x double count on the OpenAI path; 2611.04399 published the double count and HAL
confirmed it. *Q4 (replay with the error corrected) is filed below as H3.*

**H1 (strongest; candidate C-W49-OWN-H1).** *Three runs, five runs, and a dated stack: are the dashboard's repeated runs
exchangeable?* Owner-only: the per-run outcome matrix $y_{t,k}$ and each run's `started_at` (the public table holds only
$\hat p_t$ and $K$); PR #179's quota recovery means OpenAI cells were completed across dates. First measurement: for each
cell the run means $\bar y_{\cdot k} = \frac{1}{T}\sum_t y_{t,k}$, their spread against a permutation of run labels within
task, the run's date as covariate; zero dollars, one day. Surprise — ours: the OpenAI GAIA cells show a run-mean spread
outside the permutation band aligned with the recovery dates; theirs: §4.1, temperature zero leaves non-sampling noise, the
runs are draws; belief-changing: a dated-run column and $K$ stated per cell, or exchangeability confirmed and the $K$
correction above is the only instrument term. Density (arXiv API 2026-12-06, run-to-run words with drift / dated /
temporal and leaderboard, 2025-12 to date): 4 hits, none on replicate exchangeability; nearest 2607.02577 (23 repeated
LiveMCPBench evaluations span 18.9 points, no date covariate) and 2611.04399 (instrument terms, no replicate). Adoption: the
dashboard, 2611.04399's checks, Terminal-Bench's `pass_at_k` schema.

**H2 (candidate C-W49-OWN-H2).** *The serving clock inside resource consistency.* $C_{\text{res}} = \exp(-\overline{\text{CV}})$
averages six coefficients of variation; two are wall time and per-call latency, 17–31% of the summed penalty on GAIA and
about two fifths on τ-bench (the errors term is empty there). Owner-only: per-call `started_at`/`ended_at` across the three
runs. Identifiable design: per task, the per-call latency CV across runs against the per-call latency CV across tasks within
one run on the same day; equality means the term is the provider's queue, not the agent. Zero dollars, one day. Surprise:
equality within 20% for every provider, and the Res column reorders at least three of fifteen agents when the clock is moved
to its own column. Density: no query run (the session's four were spent); nearest fetched text is the W49 pressure record on
derived latency (Anthropic Fable 5.2 system card prices latency from token counts at fixed reference rates "because serving
speed is a confound"). Adoption: the Res column; any reliability metric that includes time.

**H3 (candidate C-W49-OWN-H3; W44 Q4).** *Replay with the error corrected on τ-bench airline, the step A4.2 calls beyond
budget.* Fork from the step before the first flagged failure (A7's Docent categories), correct one action, re-simulate the
user three times; yield per category $Y_c$ = share of replays that flip the outcome, against the frequency ranking. 200
first failures, about $300, three days. Density (arXiv API 2026-12-06, counterfactual AND replay AND agent with τ-bench /
root cause / first failure / checkpoint): 11 hits, none on τ-bench; nearest RippleCP 2610.09088 (counterfactual checkpoint
advantage on 12 SWE-bench tasks, CP and SKIP branches driven to the same failure) and DIVERT 2604.21480 (W44; branching user
simulation from snapshots for discovery, not attribution). Surprise: $Y_c < 0.5$ overall and the yield ranking differs from
the frequency ranking at the top. Adoption: the log-analysis principles (2605.08545), A7's failure taxonomy.

**Entry ticket (H1).** Your dashboard's table says what your paper does not: three runs per cell on τ-bench and on nine GAIA
cells, five on the six OpenAI GAIA cells, and your `--continue_run` recovery patched 261 quota-killed OpenAI runs across
dates. Your consistency score $(2\hat p - 1)^2$ has expectation $1 - 4p(1-p)(1 - 1/K)$, so the six five-run cells sit
0.04–0.07 below where three runs would put them, and they are six of your seven least consistent GAIA agents. The obvious
design, report the standard error, fails because it assumes the runs are exchangeable draws, which is the thing in question
when one cell's runs were completed weeks apart on a stack that changed. The identifiable design is a permutation of run
labels within task against the spread of the run means, with each run's start date as the covariate; your Weave spans carry
`started_at` on every call, so it is a day and no dollars. Pre-registered: the OpenAI GAIA cells show a run-mean spread
outside the permutation band that lines up with the recovery dates; your paper says temperature zero leaves only
non-sampling noise. Do you want it, and is anyone doing it?

**Entry ticket (H2).** Two of the six coefficients of variation inside your resource-consistency score are wall time and
per-call latency, a fifth to a third of the summed penalty on GAIA and two fifths on τ-bench. Per-call latency at a fixed
prompt is the provider's queue on the day, not the agent's choice; your own §4.1 names "batch-size variation from concurrent
server load" as a noise source. The obvious design, drop the two terms, fails because a run that makes more calls also takes
longer, so part of the time CV is the agent's. The identifiable design compares, per task, the per-call latency CV across
your three runs with the per-call latency CV across tasks inside one run on the same day; equality means the term carries
no agent information. Your spans have `started_at` and `ended_at` on every call: one day, no dollars. Pre-registered:
equality within 20% for every provider, and the Res column reorders at least three of fifteen agents once the clock has its
own column. Do you want it, and is anyone doing it?

**Entry ticket (H3).** Your A4.2 says replaying with the error corrected is beyond budget. On τ-bench airline the environment
state is a JSON dictionary and the user simulator is a prompt, so a replay is a fork from the step before the first flagged
failure with one action corrected, re-simulated three times for the user's draw: 200 first failures, about $300, three
days. The obvious design, rank failure categories by frequency, fails because a category that is frequent and never
decisive outranks one that is rare and always decisive. The identifiable design is the counterfactual yield per category,
the share of replays that flip the outcome, set beside the frequency ranking you already publish. Pre-registered: under half
of first failures flip the outcome, and the yield ranking differs from the frequency ranking at the top. Do you want it, and
is anyone doing it?

Solo entry points before asking: the $K$ correction and the down-sampled GAIA table are computed from the page's embedded
`_lbData` ($0, one hour; done above); the H3 fork on one cheap model with the public τ-bench code (about $50). Blocked this
session: `github.com/princeton-pli/hal-harness` pages and `repos/` endpoints (no repository access for the scheduled task;
issues and PRs read through the search endpoint); `hal.cs.princeton.edu` read by curl. Records: `C-W49-OWN-H1`,
`C-W49-OWN-H2`, `C-W49-OWN-H3`; `C-W44-OWN-2` stands.
