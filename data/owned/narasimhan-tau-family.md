# Owned-artifact portfolio — Karthik Narasimhan (τ-family simulated-user environments; Odysseus / EasyPPO critics)

Entry-ticket questions for the advisor conversation. Each question is owner-only because of a named data field or
configuration; "not published" is the strongest statement made about the owner. Stage 8, monthly.

## 2026-W44

**Artifact state (fetched 2026-11-02).** tau2-bench 2.0.0 released 2026-10-19 (0.1.0 2025-06-12 then 0.2.0 2025-10-06 then 
1.0.1 2026-07-15 then 2.0.0; about one minor release a quarter; an Unreleased section already adds `benchmark-quality.json`).
Released frames `text-v1` and `voice-v2`: 6 languages x3 domains x50 frozen tasks = 900 calls at one trial; `voice-v1`
278 calls; `banking_knowledge` 97 tasks; `intake` 200. Defaults for released runs: user simulator `openai/gpt-5.5` at
`reasoning_effort: low` (1.x: `gpt-4.1` at temperature 0), trials 1, seed 300, communication judge `gpt-5.5` low,
NL-assertion judge `gpt-5.4-mini` low. Submission rule: "The 2.0 benchmarks and voice-v1 are scored at one trial (pass@1).
For 1.x text, at least 4 trials per domain are strongly preferred." Log record (`SimulationRun`): `id, task_id, trial,
seed, duration, termination_reason, agent_cost, user_cost, agent_usage, reward_info{reward, db_check, env_assertions,
action_checks, nl_assertions, communicate_checks, reward_basis, reward_breakdown}, messages, ticks (voice),
review{agent_error, user_error, critical_user_error, errors[].source in{user, agent, unknown}, errors[].turn_idx},
user_only_review, hallucination_check, auth_classification, effect_timeline`. Public bucket `s3://sierra-tau-bench-public`:
29 submission folders, ~40,000 objects; Sierra-run 1.x cells carry 4 trials with a `gpt-5.2` low user and per-call seeds;
every `review` field opened is null. Limitation text, verbatim: τ²-bench §4.3 "Three primary sources of uncertainty can
impact benchmark reliability: implementation errors, task specification errors, and user simulator errors"; Table 2
critical user errors airline 13%, retail 12%, telecom 6% (gpt-4.1 user, 200 annotated conversations); §5 "Works remains
to be done to improve the user simulator." τ-Voice §6.1 "Our simulator is more patient than real users, with perfect
memory and instantaneous tool calls"; §5 "79–90% of failures stem from agent behavior". τ-Multilingual §5 "cost limited
additional languages, models, and trials. Simulated callers may not reproduce human timing or repair." EasyPPO §4 "we use
the same rollout group to estimate weights and train the critic, which can introduce bias but works well in practice
... we leave these alternatives to future work."

**Q1 (strongest; candidate C-W44-OWN-1; claim CL-W43-14, training consumer CL-W44-J01).** *Who moved in τ-bench 2.0: the
user-simulator share of pass@1 variance at the one-trial protocol.* Owner-only: the 2.0 matrix at $K$ trials, the
`review.errors[].source` labels (schema fields, null in public data), the Sierra-internal voice IDs. First measurement:
agent `gpt-4.1` at temperature 0, 150 English tasks x4 trials x3 user arms (2.0 default; `gpt-4.1` at 0 as floor;
`gpt-4.1` at 1 as calibration); $S_U = \overline{(V_A - V_B)}/\overline{V_A}$ with $V = \hat p(1-\hat p)$ per task; the
first-divergence turn and its party; about $750, two days, no GPU. Surprise — ours: $S_U \ge 0.3$ in airline and retail and
the per-task spread larger than the top-5 gaps; theirs: "a reliable user simulator" and one trial; belief-changing: an
interval column and pass^k re-read as user-draw consistency, or the 4-trial rule retired. Adoption: taubench.com, the gym's
RL users, τ-derived benchmarks, HAL's dashboard. Density (arXiv API, role words): 0 strict; nearest 2601.17087 (user-LLM
swap moves scores up to 9 points — a mean shift), 2604.21480 DIVERT, 2605.08545. Not published by the owner.

**Q2 (orphan).** *Does the 2.0 semantic communication judge reorder the 1.x leaderboard?* Partly solo-doable (1.x
trajectories are public; `tau2 evaluate-trajs`); 2.0 cells are the owner's. about $150, one day. Surprise: at least 3 top-10 rank
swaps from the judge alone. Adoption: a judge-version column.

**Q3 (CL-W44-J01).** *Reward noise per domain in the gym at $G = 8$:* the within-group variance share that is the user's
draw, user seed varied versus pinned (2.0 seeds simulations with 300; 1.x was unseeded). about 20 GPU-hours with a local user
model. Surprise: > 50% user share in airline and retail, < 20% in telecom (whose tools constrain the user). Adoption:
every RL paper on τ-bench (2610.24294, EAU 2610.16523).

**Q4 (CL-W43-06).** *Does the Odysseus turn-level critic beat its shuffled control in the first two thirds of a 100+ turn
episode?* Owner-only: checkpoints, trained critics, savestate hooks (the emulator is deterministic given savestate and
actions, so Monte-Carlo values are exact). 200 episodes x3 checkpoints x16 re-rolls about 20 GPU-hours. Surprise: explained
variance < 0.2 early, > 0.5 late; if informative early, CL-W43-06 is refuted on its best case.

**Q5 (orphan; lab-contested).** *EasyPPO's same-group weights:* noise normalization versus a larger group at matched
rollouts versus held-out weights, on Search-R1; about 600 GPU-hours. Surprise: the stabilizer is a group-size effect.

**Entry ticket (Q1).** Your 2.0 matrix can answer how much of a pass@1 score on the frozen 900-call frame is the simulated
user's draw now that the user is gpt-5.5 at low reasoning effort and every cell is scored once. The obvious design, swap
the user model and compare means, fails because it measures a bias between users (2601.17087 already shows up to 9 points)
and not the noise a single user adds to one score. The identifiable design holds a non-reasoning agent at temperature 0 and
runs four trials in three user arms — the 2.0 default, gpt-4.1 at temperature 0 as the floor, gpt-4.1 at temperature 1 as
the calibration — so the user share is the variance above the floor, with the first-divergence turn and your own
`review.errors[].source` labels saying which party moved: 1,800 calls, about $750, two days. Pre-registered: we expect the
user share above 0.3 in airline and retail and the per-task spread larger than your top-5 gaps; your papers assume the
simulator is reliable and that 79–90% of failures are the agent's. Do you want it, and is anyone doing it?

Solo entry point before asking: the first-divergence party on the public 4-trial Sierra cells (seeds and messages are
public), zero dollars. Records: `C-W44-OWN-1` (data/candidates/2026-W44.jsonl, once merged).

## 2026-W49

**Artifact state (fetched 2026-12-06; README, CHANGELOG, docs and source from raw.githubusercontent.com at `main`; tracker through
`gh api search/issues`; taubench.com/leaderboard by curl, WebFetch blocked).** Still 2.0.0 (2026-10-19); no tag since. `Unreleased`
changes the scoring convention: "2.0 scoring excludes infrastructure-errored calls from the denominator instead of blocking the cell
... its score averages the scored calls only, and a task whose calls all errored drops out of the cell mean" (CHANGELOG); the submission
guide: "They are harness faults, not model failures, so they are excluded from the score's denominator". The 1.x boards keep the v1.0.1
convention that an infrastructure error is a failed trial (#821 quotes it). Also new: `benchmark-quality.json` with five deterministic
Interaction flags per voice call; Crossed Pass³ for voice, "one trial per task in each of three pinned conditions: R (regular channel and
speech), C (heavy channel, light speech) and S (light channel, heavy speech). The result is the share of tasks passed in all three. This is
a different metric from `pass_hat_3`; do not pool the two" (docs/running-the-benchmark.md), catalog `voice-v2-rcs-v3`, whole-run seeds
42, 401, 16319; `tau2 run-pass3` for text. Seeds: `--num-trials N runs each task N times with different seeds` (glossary); the seed is
written into `llm_args["seed"]` for both agent and user (`LLMConfigMixin.set_seed`, `Orchestrator` lines 542-545), and "Gymnasium
environments seed simulations with `300` by default (1.x was unseeded)". Board (tau3-Banking tab): 27 rows, every row `gpt-5.2` user,
Pass^1..4, no interval, error-count or grading-revision column; newest submission folders dated 2026-08-04; no entry since. Tracker since
2026-11-01: 46 issues, 0 maintainer comments on #821, #791, #788, #753; #799-#806 (eight banking gold fixes) closed 2026-11-29 without
comment or regrade. Audits: #821 (2026-12-03) "Recomputing pass¹ from the linked trajectory archives puts GPT-5.5 ahead ... Archive
infrastructure errors: GPT-5.6-sol 41, GPT-5.5 2, Claude Fable 5 53"; asks for "the score-producing simulation IDs ... including the
grading revision and the rule used to select retries and count infrastructure errors". #791 (2026-11-25): "23 of their 24 cells differ
from the recomputation beyond rounding tolerance (±0.05), by up to -17.9 points". #764: airline trajectories in the bucket predate the
#334 rerun. #805: "The outcome depends on how the simulator happens to split the speech and the tool call." #769: "an agent that takes no
action receives reward 1 on 23 of the 50 current airline tasks". Limitation text unchanged since W44 (τ²-bench §4.3, τ-Voice §6.1, §5).

**W44 questions.** Q1 (C-W44-OWN-1) **stands**: arXiv (tau-family AND user simulator AND variance/trials/pass^k, 2026-11-01 to 12-06)
returns 0; the nearest new neighbour, HSA 2612.06911 (2026-12-04), uses reruns of the unchanged harness as the floor on τ²-bench and
attributes nothing to the user; not published by the owner. One correction: the 2.0 user is not "unpinnable" — every call carries
`seed=300` best-effort, so arm A is the seed-300 draw and the trials differ by seed; $S_U$ is unchanged. Q2 (judge reorder of 1.x): open,
orphan, no entry on the 1.x board since August. Q3 (CL-W44-J01): killed 2026-11-22, Gate 0 (the luck share is an ICC with no $G$ in it;
2609.24144 holds the instrument) — retired here; N4 below is a different object (a protocol fact) and says so. Q4 (CL-W43-06) and Q5
(EasyPPO weights): unchanged, not re-checked this run.

**N1 (C-W49-OWN-N1).** *Infrastructure errors are not missing at random: the retry outcome of errored calls and the two conventions of the
τ boards.* Owner-only: the score-producing simulation IDs, the retry rule and grading revision per row (asked in #821, unanswered), and
retries at the original snapshots with the pinned `gpt-5.2` user. Measurement: retry every errored call in the 27 banking rows (about
800 calls at the three audited rows' rate), pass rate of retried calls $r_m$ against the row's scored rate $p_m$; recompute the board
under both conventions. About $600, one day. Surprise: $r_m \le p_m - 15$ for the high-error rows and at least two top-10 orderings
depend on the convention; theirs: "harness faults, not model failures". Density: 2611.04399 (graded fraction), 2605.12131 ("none report
how many runs failed, errored, or were skipped"), HSA (retry as a harness setting) — the convention point is in print; the retry-outcome
test on τ is not. Adoption: an `error_trials` column on the board (the package already carries it) and one convention for both boards.

**N2 (C-W49-OWN-N2).** *Gold, simulator or agent: what moved on the τ³-Banking board after the November repairs.* Owner-only: the grading
revision each row was scored under, and reruns of the 9 repaired tasks (#799-#806, #805) under the fixed simulator at each row's agent
snapshot. Measurement: `tau2 evaluate-trajs --fresh-tasks` over 27 x 388 archived trajectories (87 of 97 tasks are DB-scored: replay, no
model call, hours), then 27 x 9 x 4 = 972 reruns, about $800, two days. Surprise: at least 3 top-10 rank changes on regrade alone and
per-row movement on the rerun spread over 10 points (agents differ on empty user turns); theirs: one number per row, no version.
Density: 2612.04609 and 2611.04399 ("a correct and announced fix reorders a leaderboard") say regrades move boards; nobody has split
the movement by moving part on τ. Solo entry point: the gold-only regrade on the public archives, zero dollars.

**N3 (C-W49-OWN-N3).** *Is Crossed Pass³ three conditions or three draws?* Owner-only: catalog `voice-v2-rcs-v3`, the whole-run seeds,
the Sierra-internal voices, the condition directories. Measurement: one agent, 100 English tasks, plain pass^3 (three seeds, regular)
beside crossed (R shared through `--regular-results`): about 500 voice calls, about $1,500, two days; $\Delta = \widehat{\text{pass}}^3_{\text{plain}}
- \widehat{\text{pass}}^3_{\text{crossed}}$ with a task bootstrap. Surprise: $|\Delta|$ inside the bootstrap interval in airline and retail;
theirs: "a different metric ... do not pool the two". Density: 0 in the W49 queries; τ-Voice §6.1 names the simulator's patience, not
the condition design. Adoption: whether the voice board carries a crossed column or an interval.

**N4 (C-W49-OWN-N4; L2).** *Seed 300: the gym pins the simulated user across every RL rollout; gain or leak?* Owner-only: the Odysseus /
EasyPPO stacks and the gym default. Measurement: (a) $\rho$ = share of identical first user turns over 8 rollouts of a fixed agent prefix,
seed 300 vs none vs per-rollout, 20 tasks, about $10; (b) two GRPO runs (8B policy, $G = 8$, retail, 200 steps), seed pinned vs
per-rollout, evaluated at seed 300 and at 8 fresh seeds, about 150 GPU-hours. Surprise: $\rho_{300} \ge 0.6$ against $\rho_{\text{none}}
\le 0.3$ and the pinned run scores 3 points higher in-seed than at fresh seeds while the per-rollout run shows no gap; theirs: RL papers
on τ-bench report the default. Density: arXiv (τ-bench AND RL AND seed/determinism, 12 months) 2, neither on seeding; 2609.24144 owns
paired rollouts as a recipe — this is a measurement of an undeclared instance of it, not the recipe. Not CL-W44-J01.

**Entry ticket (N1, strongest this month).** Your two boards now count an infrastructure error two ways — a failed trial on 1.x, excluded
from the denominator on 2.0 — and #821 shows the 1.x rule flips GPT-5.6-sol and GPT-5.5 on 41 errors against 2. Your archives can answer
whether either rule is right: the obvious design, pick a convention and recompute, fails because both rules assume the errored call would
have scored like the row's average, which nobody has measured. The identifiable design retries every errored call in the 27 banking rows at
the pinned user and compares the retried pass rate with the row's scored rate, then recomputes the order under both rules: about 800
calls, about $600, one day, with your score-producing IDs and retry rule as the manifest. Pre-registered: retried calls pass at least 15
points below the row (errors sit on the long, hard calls) and the error count is a model property, so the 2.0 rule inflates high-error
rows and the 1.x rule deflates them. Do you want it, and is anyone doing it?

Records: `C-W49-OWN-N1..N4` (scratchpad `owned/narasimhan.jsonl`, to be merged into data/candidates/2026-W49.jsonl).
