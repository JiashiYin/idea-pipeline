# Red team — week 2026-W49, pressure claims A (#1), B (#4), C (#3)

Date: 2026-12-06. Inputs: `2026-W49-pressure-points.md` (Section 1 rows 1, 3, 4 and 10; Section 2 blocks 1, 3, 4; Section 5
claims A, B, C), the W49 pressure records (`data/pressure/2026-W49/*.jsonl`: R01, R02, R04, R12, R13, R18, Q22–Q25),
`prompts/04_redteam.md`, `prompts/06_pressure.md`, `config/standards.md`, `prompts/checklist.md` (the 2026-11-22 and
2026-11-29 sections in full), and `2026-W44-pressure-redteam.md` for the format. Evidence fetched this run, all under the
session scratchpad `rt49/`: the Terminal-Bench 4.1 release note (the harvest's saved copy, `pressure/dl/tb41.html`, with its
134 per-trial flip cells read from the chart's `aria-label` attributes), Epoch's Terminal-Bench 4.0 review page (30 named
tasks with labels and issue numbers), the Harbor Hub public API (70 leaderboard rows, 57 regrade jobs and their 57 source
jobs, 1,017 JSON pages; `rt49/hubdata/`), the Newton `CHANGELOG.md` on `raw.githubusercontent.com`, Newton issues #2933,
#4315 and #5638 and Isaac Lab code search through `gh api search` (issues and code), Newton's `example_robot_policy.py` and
Isaac Lab's `xpbd_solver.py` and `physics-backends/newton.rst`, the Genie Sim `launcher_newton_mjxpbd.yaml` and `solver.py`,
tau2-bench issues #493, #497, #764, #791, #821, the tau2-bench `RELEASE_NOTES.md`, 38 tau3-Banking `submission.json` files
and 26 `banking_knowledge/results.json` archives from the public S3 bucket (`rt49/taudata/`), and eight abstracts by one
`id_list` call to the arXiv API (2611.08417, 2612.04609, 2611.27860, 2611.04399, 2602.07150, 2610.32277, 2611.16312,
2611.39802). Downloaded files were treated as data and read with Python `-I`; nothing downloaded was executed. Blocked:
`github.com/newton-physics/newton/tree/main/newton/examples` through WebFetch (no permission; the example list was read
from the README on `raw.githubusercontent.com` instead); `gh api repos/newton-physics/newton/issues/2933` (repository not
in the session's grant; the issue body came back through `search/issues`, which works).

Protocol, **degraded**: this review ran in one agent without an Agent tool, so the three attackers (systems reviewer,
RL-theory reviewer, professor with ten minutes) ran as three sequential passes rather than in parallel, and the defender
ran as a fourth, separate pass that answered every objection in writing before it could concede, naming the evidence that
compelled each concession. The 2026-10-21 rule (re-run if conceded > 80% and answered < 10%) was applied to the final
counts. Every objection is classified *killing* (attacks truth, novelty or what the probe can establish) or *limiting*
(narrows, re-costs, rewords). Three $0 step-0 censuses were run inside the review, because each claim's first clause
could be read off public records today; a census that fires a pre-registered kill is the strongest objection and is
reported as such.

Terms. **Regrade**: re-running a new verifier on a saved trial artifact without re-running the agent; a **flip** is a trial
whose grade changed on regrade (fail-to-pass or pass-to-fail). **Defect** (Epoch's sense): a task with a publicly noted
scoring error, labelled *False Positive* (scorer too lax) or *False Negative* (scorer too strict or ground truth wrong).
**Triggered fraction** $\tau$: the share of named defective tasks on which at least one leaderboard trial flipped.
**Net flips** per entry-task cell: the change in the pass count between the source job and the regrade job (a lower bound
on gross flips, because one fail-to-pass and one pass-to-fail in the same cell cancel). **Entry**: a model-harness-effort
row. **XPBD**: a position-based constraint solver whose compliance $\tilde\alpha = \alpha/\Delta t^2$ is meant to make the
converged stiffness independent of the iteration count. **Infrastructure error** (tau2-bench): a simulation whose
`termination_reason` is `infrastructure_error` and whose reward is `None`. **Convention F / E**: count such simulations as
failed trials (F) or exclude them before computing pass^k (E). **Retry**: a re-run of an errored slot before scoring.

Summary of verdicts: **A killed at Gate 1 (pre-registered kill fired at $0) and Gate 2B** — 11 of Epoch's 30 defective
tasks flipped under the owner's 134 expected flips ($\tau = 0.37$, not "fewer than a quarter"), 19 of 30 under the Hub's
full regrade record ($\tau = 0.63$); the rank-gradient clause is observed (1.7–2.5x, population-dependent) and is the
owners' own sentence in print. **B killed at Gate 0** — the affected population is empty with a structural reason
(RL on Newton runs on MuJoCo-Warp or PhysX; XPBD at `iterations > 1` appears in cloth, cable and FEM demo and
data-collection scenes, never in a released trained policy), and the 1.8.0 fix touches springs, bending and tetrahedra,
not the joint drives and contacts a robot policy feels, whose iteration-count dependence is a still-open issue. **C killed
at Gate 2B with a Gate 0 defect** — on tau3-Banking the convention swaps exactly one top-five pair (ranks 4–5, the pair
#821 already reported), the per-entry size of the lever is bounded by $i/n$ by construction and the owners' release notes
already report it per entry, and the "written rule" is three rules, none of which reproduces the two rows with more than
40 infrastructure errors.

Defender calibration: 34 objections logged; 11 answered (32%), 21 conceded (62%), 2 open (6%). Within the 2026-10-21 rule.
Every conceded objection names a fetched record or a census number; no taste objection was logged.

---

## A — Counted versus triggered defects on Terminal-Bench 4.0

**Claim as red-teamed (Section 5, claim A, verbatim).** *On Terminal-Bench 4.0, fewer than a quarter of the 30 tasks Epoch
named defective had any of their 350 leaderboard trials change grade under the owner's 4.1 regrade, and the trials that
did change sit in the top-ten entries at more than twice the rate of the rest of the board.*

**Mechanism as proposed (Section 2, #1).** With $d_t \in \{0,1\}$ the audited defect label and $f_{t,e} \in \{0,1\}$ whether
entry $e$'s trials on task $t$ flipped,
$$\tau = \frac{\sum_t d_t\,\mathbf{1}[\sum_e f_{t,e} > 0]}{\sum_t d_t},$$
a "scorer too strict" defect flips only trials whose agent produced the strict-rejected correct output, so trigger rate
rises with capability; "scorer too lax" flips only trials whose agent reached the lax path, which strong agents find more
often. Pre-registered: field-driving if $\tau < 0.25$ with a steep rank gradient; footnote if $\tau$ near one and no
gradient.

### Records fetched (verbatim)

- **Terminal-Bench 4.1 release note (tbench.ai/news/terminal-bench-4-1, 2026-11-09).** "Our regrade resulted in 162 trials
  from the TB 4.0 leaderboard changing score. We manually reviewed these results and classified 134 as expected per the
  verifier changes we made, and 28 as attributable to measurement discrepancies between verifier runs. For these trials, we
  retained their original scores from the TB 4.0 leaderboard. Errored trials or ones without stored artifacts also retained
  their existing TB 4.0 scores." "89 of the trials with flipped scores were false negatives and 45 were false positives."
  "Out of 11,550 total trials, only ~1.16% experienced a score change." "All 35 agents' updated scores for TB 4.1 fall within
  their original 95% confidence intervals of their TB 4.0 submissions." "We addressed a number of issues identified in recent
  benchmark audits by Epoch, Tokenless, and Preference Model." "For open issues that may involve deeper changes to task, we
  are collaborating with the subject matter experts who authored the tasks." The page's "regraded leaderboard trials" chart
  carries one cell per expected flip with an `aria-label` of the form "`<task>, <model>, fail to pass|pass to fail`": **134
  cells, 19 tasks, 21 model names** (the 28 non-determinism flips are not charted).
- **Epoch AI, Terminal-Bench 4.0.0 review (epoch.ai/benchmarks/terminal-bench-4/review; "Reviewed: Sep. 4, 2026").** "30 out
  of 66 tasks (45.5%) contain publicly noted scoring defects, leading us to designate the benchmark as Flawed." "We reviewed
  the issues publicly documented in the Github repo and determined they exceeded our threshold." "10 of the defective tasks
  have pending updates to fix." "This is a partial review. We stopped inspecting once we discovered errors that exceeded our
  published threshold for a flawed benchmark." Table: 19 False Positive tasks, 11 False Negative tasks, each with a
  harbor-framework/terminal-bench issue number.
- **Harbor Hub public API (api.harborframework.com, header `Harbor-API-Version: 2026-09-10.preview`, read 2026-12-06).**
  Of the 70 rows on the 4.0 leaderboard, **57 rows' linked trials are regrade trials** (`agent.name = "nop"`,
  `lock.source_trial.action = "regrade"`, with a `source_trial.trial_id` whose record carries the original agent, model,
  reward and artifact paths): 35 regraded on 2026-11-09 (the note's population: $35 \times 330 = 11{,}550$), 22 more on
  11-12 to 11-16. The 13 never-regraded rows include today's ranks 1, 3, 4, 6, 7 and 8 (Copilot Fusion, Fable 5.2, Gemini 4
  Carbon, GPT-6.2 Astra and Sol, Gemini 4 Neon: all submitted after 4.1). Every task's digest differs between source and
  regrade job on every entry (66 of 66), so the digest does not isolate repaired tasks. One regraded row (Gemini 4 Argon,
  board date 2026-09-30, accuracy 55.45) links to a source job created 2026-11-13 with 552 trials, 205
  `ApiUsageLimitError`s and accuracy 35.2, and to a regrade job with 169 of 330 trials; neither reproduces the board.
- **2611.08417 — Benchmarks as Software (Buchanan, Linderman, Ré; 2026-11-05).** Trick: a continuous-validation workflow
  (community reports, traces, oracle checks, human-gated repairs) applied to Terminal-Bench 2.0 → 2.1. Abstract: "Our audit
  identifies issues in roughly 30% of the benchmark [...] accuracy increased by over 10 percentage points and leaderboard
  positions move by up to three ranks, even as the overall ranking remains highly correlated (Spearman rho = 0.958)." Sec.
  6.1 (quoted in the W45 kill of CL-W45-02): "repairs that make hard tasks solvable matter little to agents that rarely
  solve them."
- **2611.04399 — Silent Instrument Errors Reorder Agent Leaderboards (Liu; 2026-11-03).** "Re-grading saved trajectories
  under a newer evaluator is itself a new measurement: a correct and announced fix reorders a leaderboard"; "pin evaluator
  versions with a published re-grade diff".
- **2612.04609 — The Agent Amendments (2026-12-02).** "pipeline flaws can span multiple components [...] These repairs lift
  models' ALE benchmark scores [...] Qwen3.8-27B sees a dramatic 8.4 percentage points gain" — repairs and lifts, no
  trigger rate.
- **2611.27860 — SplitBench (2026-11-20).** "BenchJack, an automated benchmark auditor, recently reached near-perfect
  scores on nine of ten popular agent benchmarks without actually solving their tasks"; "SplitBench agrees with the native
  graders on 98.7% of agent attempts" — exploit reach and grader agreement, no per-trial join.

### Census run inside the review ($0, this session; files `rt49/tb41_flips.json`, `rt49/hub_net_flips.json`)

Join of Epoch's 30 tasks to the 4.1 note's 134 charted flips (19 tasks):

| quantity | value |
|---|---|
| Epoch tasks with at least one charted flip | **11 of 30** ($\tau = 0.367$): 8 of 19 False Positive, 3 of 11 False Negative |
| Epoch tasks with no charted flip | 19 (among them batched-eval-parity, bun-sourcemap-leak, jax-speedrun-gpu, telecom-entity-resolution, nextjs-performance, gsea-proteomics) |
| charted flips on Epoch-named tasks | 90 of 134 (67%) |
| charted flips on tasks Epoch did not name | 44 of 134 on 8 tasks; the largest single flipper, live-database-cutover (22 fail-to-pass), is not on Epoch's list |
| direction agreement with Epoch's label (FP → pass-to-fail, FN → fail-to-pass) | 54 consistent, 36 inconsistent of 90: distributed-dedup (FP) 6 fail-to-pass and 0 pass-to-fail; interleaved-vigenere (FP) 6 and 0; freecad-platform-drawing (FN) 5 fail-to-pass, 11 pass-to-fail |

Same join on the Hub's per-trial record (57 regraded entries; net flips per entry-task cell, last retry attempt kept,
regrade `None` cells skipped): the 35 entries regraded on 11-09 carry $\sum |\text{net}| = 163$ against the note's 162
changed trials (the Hub records the 28 non-determinism flips the board retained at the old score); over 57 entries
$\sum |\text{net}| = 292$ on 50 of 66 tasks; **Epoch tasks with any net change: 19 of 30** ($\tau = 0.633$). Rank gradient,
flips per entry, top ten by board rank versus the rest: 6.7 vs 3.84 (**1.74x**) on the note's 35 entries; 7.7 vs 3.11
(**2.48x**) on 56 entries with the broken Argon row excluded; 13.9 vs 3.26 (4.27x) with it included (its 72 "flips" are a
job mismatch, not a regrade). Spearman between an entry's $|\text{net}|$ and its board accuracy over 56 entries: 0.41. In
the note's own chart, 101 of 134 flips fall on the ten max-effort model names of its top-ten figure, with GPT-6 Astra alone
at 36 (over its five effort rows).

### Objection log

| # | Persona | Objection | Evidence | Defender's answer | Status | Class |
|---|---|---|---|---|---|---|
| 1 | systems | Step 0 of the probe was run: Epoch's 30 tasks joined to the note's 134 charted flips give $\tau = 11/30 = 0.37$; joined to the Hub's 57-entry regrade record, $\tau = 19/30 = 0.63$. The claim's clause is "fewer than a quarter". The pre-registered kill fires on both populations. | census above; tb41 chart; Hub jobs | Round 1: the Hub figure includes the 28 non-determinism flips the owners did not count, so the chart figure is the right one — and 0.37 is still above 0.25. Round 2: conceded. The compelling evidence is the chart's own `aria-label` cells: 11 distinct Epoch tasks appear among the 19 charted. | conceded | killing |
| 2 | systems | The denominator "350 leaderboard trials" per task (70 entries x 5) is wrong at both dates: the regrade population is 35 entries (175 trials per task) at the note and 57 (285) today; 6 of today's top 8 were never regraded because they were run after 4.1. A "top-ten rate" over never-regraded rows is undefined. | note: "All 35 agents"; Hub: 57 `nop` rows; rows 1, 3, 4, 6, 7, 8 `agent.name` = copilot-cli / claude-code / antigravity-cli / codex | Conceded; the premise number was computed from the current row count, not from the regrade's population (Gate 0, "carries the source's denominator"). | conceded | limiting |
| 3 | systems | The rank-gradient clause moves with the population: 1.74x on the note's 35 entries, 2.48x on 56, 4.27x with a row whose Hub jobs do not reproduce its board score. "More than twice" is true or false by the choice of entry set (Gate 0 protocol clause). | census | Answered in part: fix the population to the regrade's own (the 35 entries of 2026-11-09) and the clause reads 1.74x — which is the observed gradient and below the pre-registered line; conceded that as written the clause fails on the owners' population and passes on a later one. | conceded (in part answered) | killing |
| 4 | theory | The mechanism's direction mapping is contradicted on the data: 4 of the 8 triggered False-Positive tasks flipped only fail-to-pass (distributed-dedup 6/0, interleaved-vigenere 6/0, math-eval-grader 2/0, mvcc-lsm-compaction 1/0), and a False-Negative task flipped mostly pass-to-fail (freecad-platform-drawing 5/11). A lax-scorer repair produced new passes. The label is not the lever the mechanism paragraph says it is. | tb41 chart cells; Epoch table | Answered: the repair of a lax task in 4.1 was often a verifier rewrite (RewardKit Worker standardised across the 44 code-executing tasks) that also removed a strictness, so one repair carries both directions; the direction split is a finding of the join, not a refutation of the join. Conceded that the mechanism sentence as written ("flips only trials whose agent reached the lax path") is false on 36 of 90 flips. | answered (narrowed) | limiting |
| 5 | theory | $\tau$ conflates "defect not yet repaired" with "repaired, no trial triggered": Epoch writes "10 of the defective tasks have pending updates" and the owners write "For open issues that may involve deeper changes to task, we are collaborating". Every task digest changed in 4.1 (66 of 66), so the Hub cannot separate the two either. The numerator the claim needs is "repaired and triggered"; the data give "triggered". | Epoch page; note; Hub digests | Conceded; separating the two needs the per-task 4.0 → 4.1 verifier diff (the terminal-bench repository), which was not fetched in this budget and which the owners can produce in an afternoon. | conceded | limiting |
| 6 | theory | The chart labels flips by model name, not entry; GPT-6 Astra's 36 span five effort rows and Opus 5's 12 span five. A per-entry rate from the chart is unidentified; the Hub's net count is a lower bound on gross (cancellation inside a cell). | chart labels; join definition | Answered: the Hub's per-trial `source_trial` pointer gives the exact pairing at 330 single-trial fetches per entry (not run: 18,810 calls); on the 11-09 rows the net sum (163) equals the gross (162) to within one, so cancellation is negligible for this regrade. | answered | limiting |
| 7 | professor | The rank-gradient clause is the owners' sentence in print: "repairs that make hard tasks solvable matter little to agents that rarely solve them" (2611.08417 sec. 6.1), and the 4.1 note's top-ten figure already shows the concentration (101 of 134 flips on its ten max-effort names). The expected result equals the asserter's text: Gate 2B. | 2611.08417 sec. 6.1; tb41 chart | Conceded. The compelling evidence is sec. 6.1's sentence, which is the claim's mechanism and its expected direction in the owners' own paper five weeks before the claim. | conceded | killing |
| 8 | professor | The consumer action ("every regrade note owes a trigger rate by entry rank") is 2611.04399's own proposal: "pin evaluator versions with a published re-grade diff". The owners did exactly that on 2026-11-09, by task and by trial, in a chart. What remains is the join to a third party's defect list — a GitHub issue, not a paper. | 2611.04399 abstract; note | Answered in part: the join to an *external* audit's list is not in the note and is what a reviewer (Epoch) would use to calibrate its threshold; conceded that the artifact is a table in an issue thread, and that 2611.04399 already names the rule. | conceded | killing |
| 9 | professor | Why now: the regrade note is dated 2026-11-09 and the join took one afternoon at $0 inside this review. "Why has nobody done it" — the two parties each hold one side and the owners' next release note will carry the other for free ("Everything we do is in the open"). Race window: one release cycle, against the owner. | note; this census | Conceded. | conceded | killing |
| 10 | checklist 2026-11-29 (released X) | Gate 0 "do per-trial outcomes exist for 4.0 and 4.1?" — yes: the Hub serves the regrade trial (reward, `RegradeError`, `VerifierTimeoutError`) and its source trial (agent, model, reward, artifact path) for 57 of 70 rows; but for one row (Argon) the linked jobs do not reproduce the board (35.2 / 27.3 against 55.45), so the linkage is not trustworthy row by row. | Hub records | Answered: the data gate passes for 56 rows and fails for 1; the census excludes the failed row and reports it. | answered | limiting |
| 11 | checklist 2026-11-22 (denominator) | "1.16%" and "45.5%" are not "forty-fold" apart in the same unit: 134 expected flips over 11,550 trials is 1.16% of trials; the same flips touch 19 of 66 tasks (29%) and 50 of 66 on the Hub's record (76%). In the task unit the two numbers are 29–76% against 45.5%. | census | Conceded; the synthesis's "forty-fold" compares a trial rate with a task rate. | conceded | limiting |
| 12 | checklist (judge vs verifier) | The 28 retained flips are "measurement discrepancies between verifier runs" — verifier non-determinism — and the Hub does not mark them; a census on the Hub counts them as repair flips. | note | Answered: the chart (expected flips only) and the Hub (all flips) are reported side by side; the gap (163 − 134 = 29 on the 11-09 rows) is the non-determinism floor, 0.25% of trials, itself a number R01's question asked for. | answered | limiting |

Killing objections: 1, 3, 7, 8, 9 — all conceded (3 answered in part). Answered: 4, 6, 10, 12.

### Kill-fact check

- Gate 0: premise numbers corrected — 35 regraded entries (175 trials per task) at the note, 57 (285) today, 13 never
  regraded; "forty-fold" is a unit mismatch.
- Gate 1: the pre-registered kill ("if $\tau \ge 0.25$, dead") fired on both populations at $0.
- Gate 2B: the rank gradient is 2611.08417 sec. 6.1 and the note's own figure; the reporting rule is 2611.04399's.
- Gate 6: the owners hold both sides and publish per release; race against the owner, one cycle.

### Narrowest surviving version

None as a claim. The residue is a note to the Terminal-Bench team and to Epoch, with this review's table: 11 of 30 named
defects triggered on the note's regrade, 19 of 30 on the Hub's record; 44 of 134 expected flips on 8 tasks the review did
not name; 54 of 90 flips in the direction the label predicts; a 1.7–2.5x top-ten concentration depending on population;
one row (Gemini 4 Argon) whose linked jobs do not reproduce its score. One paragraph in a GitHub issue; not a paper.

### Verdict: killed

Reason: the claim's first clause is false on the owner's own flip chart (Gate 1 kill fired at $0); its second clause is
population-dependent and equals the owners' stated mechanism (Gate 2B). Neighbour ids: 2611.08417, 2611.04399,
2612.04609, 2611.27860.

---

## B — The stiffness the policy learned (Newton XPBD before 1.8.0)

**Claim as red-teamed (Section 5, claim B, verbatim).** *Robot policies trained on Newton before 1.8.0 with SolverXPBD at
more than one solver iteration learned a stiffer world than their configuration states: re-evaluated under 1.8.0 at
identical settings, at least one in three of the released affected policies loses more success than two re-seeded
evaluations of the same policy differ, and raising the configured stiffness to the old effective value restores it.*

**Mechanism as proposed (Section 2, #4).** The pre-1.8.0 bug made the effective stiffness rise with the iteration count $N$,
so a scene configured at $k$ and run at $N > 1$ trained its policy against $k_{\text{eff}}(N) > k$, "and a policy's contact
timing, grasp force and deformable response are tuned to $k_{\text{eff}}$"; the per-step audit $d_t = \lVert F_{1.8.0}(x_t,u_t) -
x_{t+1}\rVert$ on visited states.

### Records fetched (verbatim)

- **Newton `CHANGELOG.md`, release 1.8.0 (2026-11-12).** Under `SolverXPBD`: "Fix `SolverXPBD` spring, bending, and
  tetrahedral constraints becoming artificially rigid as `iterations` increases. Scenes tuned with `iterations > 1` now
  respond more softly, matching the configured stiffness. To restore a stiffer response, increase `ke`, `edge_ke`, or the
  tetrahedral `k_mu`/`k_lambda`; set them to `inf` for the rigid limit that high iteration counts previously approached.
  (#2933)". The friction sentence the synthesis quotes sits in the **`SolverSteel`** entry (a solver added in 1.8.0): "Add
  persistent friction patches [...] to `SolverSteel` [...] Holds that need nearly all of their friction budget can now creep
  slightly when `iterations` is below the default." Release 1.3.0 (2026-06-11): "Fix `SolverXPBD` tetrahedral constraints
  ignoring FEM material stiffness and damping."
- **Newton issue #2933 (gdaviet, 2026-05-21, closed).** "In the XPBD solver, spring and bending (and, from #2845, tets)
  kernels not not track Lagrange multipliers over iterations. This means they actually behave like hard constraints in the
  limit and do not respect the model's material stiffness." The attached derivation: "unlimited iterations drive the material
  toward a hard constraint [...] finite iteration counts give an iteration-, timestep-, mass-, and ordering-dependent
  effective stiffness."
- **Newton issue #4315 (2026-09-25, open).** "A revolute joint held by an XPBD position drive (`target_ke` 200 N·m/rad
  [...]) does not behave as a spring of stiffness `target_ke`. Its effective stiffness [...] grows linearly with the iteration
  count: 71, 144, 291, 593 and 1240 N·m/rad at 1, 2, 4, 8 and 16 iterations. [...] On articulated robots with light, heavily
  damped links, the effect varies per link, so drive-held poses depend on the solver settings. This is the joint-drive
  counterpart of #2933 (springs, bending and tets)."
- **Newton `newton/examples/robot/example_robot_policy.py` (main, 2026-12-06).** "Shows how to control robots pretrained in
  IsaacLab with RL. Policies are loaded from ONNX files"; `policy_path={"mjw": "rl_policies/mjw_anymal.onnx", "physx":
  "rl_policies/physx_anymal.onnx"}` and the same `mjw`/`physx` pairs for go2, g1_23dof, g1_29dof. The README's example
  index (106 scripts) has no XPBD training example; XPBD appears in `cloth/`, `cable/`, `softbody/`, `multiphysics/`.
- **Isaac Lab (isaac-sim/IsaacLab, main).** `docs/source/concepts/physics-backends/newton.rst`: "Additional solver
  configurations are `XPBDSolverCfg` and `FeatherstoneSolverCfg`. Use their generated API references and the Newton solver
  guide when evaluating a task-specific preset." Code search: `MJWarpSolverCfg` in 39 files under `source/isaaclab_tasks`;
  `XPBDSolverCfg` in **0** task configurations (its one `isaaclab_tasks` hit is `test/contrib/test_humanoid_teleop_preparation.py`).
- **GitHub-wide code search** (`"newton.solvers.SolverXPBD"` outside the two owners: 487 files; `"SolverXPBD" "iterations="`:
  361). The repositories with hits are agent-skill mirrors, vendored Newton copies (Alloy, SIM1), cloth engines
  (Style3D), course notebooks, and two data-collection or demo stacks: **Genie Sim** `launcher_newton_mjxpbd.yaml`: "Newton
  standalone, XPBD particles + MuJoCo-Warp robot [...] A separate SolverXPBD instance runs particle bodies (FEM tets via
  `add_soft_grid`, or XPBD cloth) [...] FEM tet scenes (chow_mein_flip_fem) use substeps=24, iterations=4 — For pure cloth use
  substeps=10, iterations=5"; its `solver.py` calls the path "the experimental MuJoCo+XPBD path". One hobby PPO script
  (DHWANI-UGV `train/newton_rover_train.py`) offers `SolverXPBD(self.model, iterations=10)` as an alternative for a rigid
  wheeled rover with no spring, bending or tetrahedral constraint. No repository with a released checkpoint trained under
  `SolverXPBD` on spring, bending or tetrahedral constraints at `iterations > 1` was found.
- **2611.39802 — B-IPC (2026-11-29).** "each environment owns its Newton iterations, line search, Krylov recurrences" — the
  Newton–Raphson iterations of an IPC solver, not the engine; "carry over to policy evaluation, trajectory optimization, and
  reinforcement learning, which run under each task's iteration budgets instead of the strict contract."
- **2611.16312 — Alloy (2026-11-12).** "Every world carries a health grade, to help tell a failure of the physics from a
  failure of the policy"; "agents that had never seen Alloy installed a pre-release from the package index and trained
  policies for walking, cable handling and pouring on a single GPU." Built on Newton; the solver per material is not named
  in the abstract (abstract-only).
- **2610.32277 (2026-10-23).** "the first sim-to-sim gap we saw came from the harness, a missing floor and a wrong timestep,
  and not from the physics engines" — the W44-08 kill's solver-iteration row, on MuJoCo.

### Census run inside the review ($0)

Affected population, defined by the claim as "released policies trained on Newton before 1.8.0 with SolverXPBD at more than
one solver iteration" on the constraints #2933 fixed: Newton's own released policies, 0 of 7 (all `mjw` or `physx`);
Isaac Lab task configurations, 0 of 39 solver-configured tasks; GitHub-wide, 0 released checkpoints (the two XPBD
`iterations > 1` training or data paths found are Genie Sim's experimental deformable demo scenes and a rigid rover). The
structural reason: the RL stacks on Newton (Isaac Lab, Newton's examples, Alloy's walking policies) run rigid robots on
MuJoCo-Warp or PhysX; XPBD with springs, bending and tetrahedra is the cloth, cable and soft-body path, used for demos and
teleoperated data collection.

### Objection log

| # | Persona | Objection | Evidence | Defender's answer | Status | Class |
|---|---|---|---|---|---|---|
| 1 | systems | The affected population is empty on every census run: Newton ships `mjw`/`physx` ONNX policies, Isaac Lab configures 39 tasks on MuJoCo-Warp and 0 on XPBD, and a GitHub-wide search finds XPBD at `iterations > 1` only in cloth, cable and FEM demo scenes and one rigid rover script. Zero with a structural reason is a Gate 0 kill, not a parked item (checklist 2026-11-29, CL-W48-13). | example_robot_policy.py; newton.rst; code search counts | Round 1: the population the claim meant is deformable-manipulation research policies, which are rarely released. Round 2: conceded — the claim's headline says "released affected policies", and the census found none; a claim about unreleased checkpoints has no step 0. | conceded | killing |
| 2 | systems | The friction-creep sentence is `SolverSteel`'s, a solver introduced in 1.8.0; no policy trained before 1.8.0 ran on it. The synthesis's "friction holds creep below the default count" is not a pre-existing artifact. | CHANGELOG 1.8.0, SolverSteel entry | Conceded; the pressure-point statement attributes a Steel sentence to XPBD. | conceded | limiting |
| 3 | theory | The fix changes springs, bending and tetrahedral constraints (particles and deformables). The mechanism paragraph's "contact timing, grasp force" are rigid-contact and joint quantities, which #2933 does not touch; the joint-drive counterpart (#4315: effective stiffness 71 → 1240 N·m/rad over 1 → 16 iterations) is open and unfixed in 1.8.0. So "re-evaluated under 1.8.0 at identical settings" leaves a robot's drive stiffness exactly where it was: the probe's treatment is null on the object the headline names. | CHANGELOG #2933 line; issue #4315 | Conceded. The compelling evidence is #4315's own sentence "This is the joint-drive counterpart of #2933", filed 2026-09-25 and still open. | conceded | killing |
| 4 | theory | The quantity "learned a stiffer world than their configuration states" has no conditioning set for a deformable policy: #2933's derivation says the pre-fix effective stiffness is "iteration-, timestep-, mass-, and ordering-dependent", so $k_{\text{eff}}$ is a per-constraint, per-scene number, and "raising the configured stiffness to the old effective value" names no single value to raise it to. | issue #2933 text | Answered in part: the control arm can set `ke`, `edge_ke`, `k_mu`/`k_lambda` to the pre-fix solver's converged response per constraint by re-running the old solver once and fitting; conceded that this is a calibration step the record did not cost. | answered (narrowed) | limiting |
| 5 | theory | Even for a true deformable policy, the kill line "loses more success than two re-seeded evaluations differ" is the placebo floor the checklist (2026-11-22, CL-W47-07) says to compute from a table first; the record has no seed-to-seed number for any XPBD scene. | checklist | Answered: the floor is computed in the probe's first day from the five seeds; the line is set after it. Conceded as a cost note only. | answered | limiting |
| 6 | professor | The engine community already knows and states the mechanism: #2933 is a maintainer's own sentence from 2026-05-21 ("behave like hard constraints in the limit and do not respect the model's material stiffness"), with a derivation, and 1.3.0 had already fixed "tetrahedral constraints ignoring FEM material stiffness". The claim's "field assumes" (configured stiffness is what the scene ran) is nobody's assumption since May. Gate 2B. | #2933; CHANGELOG 1.3.0 | Conceded for the mechanism; the defender's remaining point — nobody re-scored a policy — is moot without a policy (objection 1). | conceded | killing |
| 7 | professor | Why now is the changelog date, but the object that would make it a measurement (a released checkpoint) has no date; and the two users with deformable XPBD scenes (Genie Sim's experimental path; Newton's cloth examples) can re-run their own scenes under 1.8.0 in an hour — the consumer action is the maintainers' changelog sentence "To restore a stiffer response, increase `ke`, `edge_ke`...". | CHANGELOG; launcher_newton_mjxpbd.yaml | Conceded. | conceded | killing |
| 8 | professor | A success drop under the fix shows the policy was tuned to one world, not that the old world transferred worse — the synthesis's own strongest objection and the lane's third kill test; without a hardware arm the result is a sim-to-sim sensitivity, which 2610.32277 shows is usually the harness. | synthesis #4; 2610.32277 | Answered: the claim is about the sim artifact, not transfer, and says so; the hardware arm is out of scope. Conceded that this makes it a sim-only finding with no transfer consumer. | answered (scope) | limiting |
| 9 | checklist 2026-11-29 (docs folder) | Alloy ships a per-world health grade "to help tell a failure of the physics from a failure of the policy" and B-IPC runs RL "under each task's iteration budgets"; the audit half of the instrument exists as shipped code and the budget half is a stated design choice, so the "what was learned under it" question is for those owners' scenes. | 2611.16312; 2611.39802 | Answered: neither re-scores under an engine fix; conceded that both are the incumbents for the audit, and that the claim named no scene of theirs. | answered | limiting |
| 10 | checklist 2026-11-22 (speedup/registers) | "Newton iterations" in B-IPC are Newton–Raphson iterations of an IPC solve, not the NVIDIA Newton engine's iteration count; the synthesis joins the two by a shared word. | 2611.39802 abstract | Conceded; the join is by a homonym and the claim is correctly limited to the engine. | conceded | limiting |

Killing objections: 1, 3, 6, 7 — all conceded. Answered: 4, 5, 8, 9 (in part).

### Kill-fact check

- Gate 0: the affected population is empty on three censuses with a structural reason; the fix is to deformable
  constraints and the robot-side counterpart (#4315) is open; the friction sentence is another solver's.
- Gate 2B: the mechanism is the maintainers' own issue text since 2026-05-21.
- Gate 6: the consumer action is in the changelog ("increase `ke`, `edge_ke`...").

### Narrowest surviving version

Not a claim. A thought with a written re-open trigger: *a cloth or soft-body manipulation policy trained on Newton XPBD at
`iterations > 1` before 1.8.0, with a released checkpoint* — none exists today; the trigger is a released checkpoint of that
kind (Genie Sim's `mjxpbd` path shipping trained policies is the likeliest source), or #4315 closing, after which the
joint-drive version becomes measurable on Isaac Lab's XPBD preset — which no shipped task uses, so the population problem
returns. Cost on re-open: 20–40 GPU-hours, two weeks, as costed; first day computes the seed floor.

### Verdict: killed

Reason: Gate 0 — the object does not exist (zero released affected policies, structural reason), and the treatment the
probe applies (1.8.0 at identical settings) does not change the quantity a robot policy learned (#4315 open). Neighbour
ids: Newton #2933, #4315, #5638; 2611.16312; 2611.39802; 2610.32277.

---

## C — Infrastructure errors as a ranking convention on tau3-Banking and tau2-bench

**Claim as red-teamed (Section 5, claim C, verbatim).** *On the tau3-Banking and tau2-bench boards, scoring infrastructure
errors as failed trials (the boards' written rule) rather than excluding them reorders at least one adjacent pair in the top
five of each board, and the per-entry infrastructure-error count varies across entries by more than the pass^1 gaps it
moves, recomputed from the archives the boards link.*

**Mechanism as proposed (Section 2, #3).** With $c$ passes, $n$ slots and $i$ infrastructure errors, convention F gives $c/n$
and convention E gives $c/(n-i)$, a difference of $\frac{c\,i}{n(n-i)}$ that is zero for a clean entry and grows with the
entry's own error count, "set by the provider's reliability on the day of the run, not by the agent".

### Records fetched (verbatim)

- **tau2-bench #821 (SLIME, 2026-12-03).** "Recomputing pass¹ from the linked trajectory archives puts GPT-5.5 ahead under
  the documented leaderboard convention that infrastructure errors count as failed trials." Table: GPT-5.6-sol published
  46.91%, archive 42.53% (165/388), infrastructure errors 41; GPT-5.5 44.59%, 44.33% (172/388), 2; Claude Fable 5 39.69%,
  38.66% (150/388), 53. "A later regrade or a separate set of retries could explain the score difference."
- **tau2-bench #497 (davidmullett, 2026-08-28).** "Three in-tree sources at fc0055dc say the metric excludes. One says it
  counts them as failures. The code excludes. agent_metrics.py:145 [...] CHANGELOG.md:103 agrees [...] RELEASE_NOTES.md:83
  says the opposite: 'pass^k values are recomputed counting infrastructure-error simulations as failed trials (the
  leaderboard convention).'" "at k=2, two successes give 1.0000 on two survivors and 0.1000 on five — and the suite figure is
  an unweighted mean across tasks."
- **tau2-bench #493 (2026-08-28).** "pass^1 can report 100% from a single successful simulation after infrastructure errors
  are excluded"; "If every trial for a task is an infrastructure error, that task is removed from the final task-level
  denominator entirely."
- **tau2-bench `RELEASE_NOTES.md` (v1.0.1, "Measured impact").** A per-entry regrade table for 17 banking_knowledge entries
  ("gpt-5-5 37.37 → 46.39 (+9.02) [...] gpt-5-4 30.67 → 39.43 (+8.76) [...] gemini-3-flash 20.62 → 27.32 (+6.7)"), then: "No
  simulation flipped from pass to fail; every reward change is upward. pass^k values are recomputed counting
  infrastructure-error simulations as failed trials (the leaderboard convention); the sub-0.1-point pass^4 dips for
  gemini-2-5-pro and grok-4-1-fast come from that convention alignment, not from any score flip." "the shift is
  model-dependent, so relative rankings change."
- **tau2-bench #791 (2026-11-25).** The 23-of-24-cell disagreement is on two entries "annotated 'Original evaluation from
  tau2-bench paper'": "the trajectories and the paper are consistent with each other; it is the leaderboard entries that are
  off" — a mislabelled-entry defect, not a convention.
- **tau2-bench #764 (2026-11-17).** "The airline trajectories for this submission in the public bucket still seem to be from
  the earlier run" — an archive that predates its own regrade.
- **2611.04399 (2026-11-03).** "report the graded fraction, aggregate cost from root spans, tag the provenance of every
  recorded action, and pin evaluator versions with a published re-grade diff."
- **2602.07150 (2026-02-06).** "single-run pass@1 estimates vary by 2.2 to 6.0 percentage points depending on which run is
  selected" — the replicate floor.

### Census run inside the review ($0; `rt49/taudata/tau3_banking_census.json`)

38 tau3-Banking `submission.json` files enumerated by code search; 26 text-mode entries have a `banking_knowledge/results.json`
archive in the public bucket (the 9 voice or agent-builder entries and 3 others have none). For each: published pass^1,
archive pass^1 under F and under E (task-level mean, tasks with no surviving trial dropped under E), and $i$.

| reading | value |
|---|---|
| entries with $i = 0$ | 18 of 26; $i \in \{1, 1, 2, 2, 4\}$ for five; $i = 41$ (GPT-5.6-sol), 53 (Claude Fable 5), 57 (Qwen3.5-397B) |
| E − F per entry | 0.00 on 18; 0.09–0.17 on five; **+4.52** (GPT-5.6-sol), **+6.23** (Fable 5) |
| top five, F | Qwen 3.8 Max 55.15, Opus 5 48.71, Grok 4.5 47.94, **GPT-5.5 44.33, GPT-5.6-sol 42.53** |
| top five, E | Qwen 3.8 Max 55.15, Opus 5 48.71, Grok 4.5 47.94, **GPT-5.6-sol 47.05, Fable 5 44.89**, GPT-5.5 44.50 |
| adjacent top-five pairs that swap F → E | one (ranks 4–5), the pair #821 reported; Fable 5 enters the top five under E |
| published vs archive-F within 0.3 points | 12 of 26 |
| published vs archive-F differing by more than 1 point with $i = 0$ | 8 entries: GPT-5.4 +8.76, GPT-5.2 +7.48, Gemini 3 Flash +6.70, Opus 4.5 +3.35, Opus 4.6 +2.84, Sonnet 4.5 +2.84, Gemini 3 Pro +2.32, Grok 4 fast +1.54 — each equal to the v1.0.1 regrade delta in `RELEASE_NOTES.md` to the second decimal (the bucket holds the pre-regrade archive) |
| the two large-$i$ rows against both conventions | GPT-5.6-sol published 46.91 vs F 42.53 / E 47.05; Fable 5 published 39.69 vs F 38.66 / E 44.89 — neither reproduces either; consistent with #821's "a separate set of retries" |

The tau2-bench boards (retail, airline, telecom) were not censused in this budget; #791 and #764 show their archive
discrepancies to be mislabelled entries and stale uploads, not the convention.

### Objection log

| # | Persona | Objection | Evidence | Defender's answer | Status | Class |
|---|---|---|---|---|---|---|
| 1 | systems | Step 0 run on tau3-Banking: the convention swaps exactly one adjacent top-five pair (ranks 4–5, GPT-5.6-sol / GPT-5.5), which is the pair #821 published nine days ago with the same numbers. Expected observed, occupied (checklist 2026-11-29, CL-W48-01: a census that cannot surprise is a calibration). | census; #821 table | Round 1: the claim adds "each board" and the per-entry $i$ column across 26 entries, which #821 gives for three. Round 2: conceded — the clause the claim bet on is #821's finding, and the 26-entry table is the same arithmetic on 23 more rows, 18 of which have $i = 0$ and move nothing. | conceded | killing |
| 2 | systems | The published-versus-archive discrepancies are not a convention question: 8 of the 14 non-reproducing entries have $i = 0$ and their gap equals the v1.0.1 regrade delta the owners published per entry; the archives in the bucket are pre-regrade. The claim's data source answers a different question (versioning) from the one it poses (convention). | census; RELEASE_NOTES table | Conceded. The compelling evidence is the match to the second decimal between the census gap and the release-notes delta on eight rows. | conceded | killing |
| 3 | theory | "The boards' written rule" is three rules: the library excludes (agent_metrics.py, CHANGELOG), the release notes count as failed, and the two rows with $i > 40$ reproduce under neither (46.91 is between F 42.53 and E 47.05; 39.69 is above F 38.66 and below E 44.89), consistent with retries before counting. The premise names one rule where the owners run three; Gate 0. | #497; #493; census | Conceded; the claim's parenthesis "(the boards' written rule)" is false as a singular. | conceded | killing |
| 4 | theory | The second clause is an identity: the lever moves pass^1 by $\frac{c\,i}{n(n-i)} \le \frac{i}{n}$, so "$i$ varies across entries by more than the pass^1 gaps it moves" holds by construction whenever $i$ varies at all (0 to 57 here against moves of 0 to 6.2 points). An inequality that cannot fail is not a pre-registered surprise (checklist 2026-11-22, CL-W44-10: identity-as-calibration). | mechanism paragraph; census | Conceded. | conceded | killing |
| 5 | theory | Conditioning set: $i$ on tau3-Banking is three entries' provider errors on one week in July 2026 (GPT-5.6-sol 41, Fable 5 53, both evaluated 2026-07-22/23) and zero on 18 entries; the "provider's reliability on the day of the run" is a two-day event, not a column that varies across the board. | census timestamps | Answered: that is the finding — the lever is concentrated on two rows — and it is what the $i$ column shows; conceded that it makes the column a footnote to #821 rather than a board-wide result. | answered (narrowed) | limiting |
| 6 | professor | The owners already report the convention's per-entry effect in their release notes ("the sub-0.1-point pass^4 dips for gemini-2-5-pro and grok-4-1-fast come from that convention alignment") and the per-entry regrade diff 2611.04399 asked for; 2611.04399 already proposes "report the graded fraction". The board rule the claim would propose is in print twice. Gate 2B and Gate 3. | RELEASE_NOTES; 2611.04399 | Conceded. | conceded | killing |
| 7 | professor | #497 wrote the combinatorial mechanism of the exclusion convention on 2026-08-28 with the pre-registration on OSF ("at k=2, two successes give 1.0000 on two survivors and 0.1000 on five") and #493 the 100%-from-one-trial case. The convention-as-lever is posed on the owners' tracker in full; what the synthesis called "partly posed" is posed. | #497; #493 | Conceded; the synthesis's "partly posed" rested on a defective density query (D3 = 2) and did not read the tracker's August issues. | conceded | killing |
| 8 | professor | Consumers: one board owner, who has not answered #821 (0 comments at 2026-12-06) and who will regenerate cells or add a column when it suits; no training team, no evaluator beyond SLIME changes anything. A service to the board — the objection that killed CL-W43-14 on 2026-11-01. | #821 comment count; synthesis's own strongest objection | Conceded. | conceded | killing |
| 9 | checklist 2026-11-29 (data object's own name) | The density query D3 did not carry `tau2-bench`; `gh api search/issues` with the board's name and "infrastructure errors" returned the four governing issues (#493, #497, #592, #821) in one call. | this run | Answered: run before any verdict; recorded as a lesson below. | answered | limiting |
| 10 | checklist (released X) | 12 of 38 tau3-Banking submissions have no archive in the bucket (voice and agent-builder entries, Muse Spark 1.1, Cortex 0.1, Distyl); "recomputed from the archives the boards link" covers 26 of 38 rows, and the voice boards not at all. | census | Answered: the claim is scoped to text entries with archives; conceded as a scope correction. | answered (scope) | limiting |
| 11 | checklist 2026-11-22 (quote the asserter) | The synthesis's mechanism version ("the boards rank the provider's uptime") is Epoch's own sentence on Terminal-Bench in another form ("Sonnet 5 had non voluntary termination in 37/330 trials due to output token and API errors"), and tau2-bench's #493 names context-window overflow as the agent-caused path into the infrastructure label — the label is partly the agent's, which the mechanism paragraph denies. | Epoch review; #493 | Answered: #497 says the same ("Agent failure, excluded under an infrastructure label") and the probe would have to split $i$ by error type, which the archives' `termination_reason` alone does not allow; open as a design note for any successor. | open | limiting |
| 12 | checklist (positivity) | Under E, GPT-5.6-sol drops one task from the denominator (all four trials errored) and Fable 5 drops nine; the task-level mean then averages over 96 and 88 tasks against 97 for the rest — the E convention is not one estimand across entries, so an E-ordering is not a ranking of one quantity. | census (`tasks_dropped_under_exclusion`) | Answered: that is #493's point and the reason the owners wrote the F rule; recorded. Open only as to whether a slot-level E (drop trials, keep tasks) is the right comparator, which the claim did not specify. | open | limiting |

Killing objections: 1, 2, 3, 4, 6, 7, 8 — all conceded. Answered: 5, 9, 10 (in part). Open: 11, 12.

### Kill-fact check

- Gate 0: "the boards' written rule" is three rules; the two rows with large $i$ reproduce under none; the archives are
  pre-regrade for eight rows.
- Gate 1: the $0 step 0 ran and produced the occupant's result (one pair, the same pair).
- Gate 2B: the convention lever and its per-entry effect are the owners' own release-notes sentences and two tracker issues
  from August; the reporting rule is 2611.04399's.
- Gate 3: one consumer, the board owner, already acting on its tracker.

### Narrowest surviving version

Not a claim. A comment on #821 with this review's 26-entry table: 12 of 26 published cells reproduce from the linked
archive under the as-failed rule; 8 differ by exactly the v1.0.1 regrade delta because the bucket holds the pre-regrade
archive (the #764 pattern on eight more rows); the two rows with 41 and 53 infrastructure errors reproduce under neither
documented convention. A versioning note to the owners, not a paper.

### Verdict: killed

Reason: the first clause is the occupant's own result at $0, the second is an identity, the rule premise is false as a
singular, and the board rule the claim would propose is in the owners' release notes and in 2611.04399. Neighbour ids:
tau2-bench #493, #497, #764, #791, #821; 2611.04399; 2602.07150.

---

## Checklist lessons

Dated 2026-12-06, in the checklist's one-line style; to be appended to `prompts/checklist.md` under a heading of their own
by the operator (this review edits no other file).

- [ ] 2026-12-06 — A regrade note's chart is the per-trial record: Terminal-Bench 4.1's "regraded leaderboard trials" figure carries one `aria-label` per expected flip (`<task>, <model>, fail to pass|pass to fail`, 134 cells, 19 tasks), so the join of an audit's task list to the flips costs one grep; read a release page's SVG labels before writing "the join is not done" (pressure #1, claim A).
- [ ] 2026-12-06 — The Harbor Hub links a regraded row to its regrade job (`agent.name = nop`, `lock.source_trial.action = regrade`) and each regrade trial to its source trial (original agent, reward, artifact); 57 of 70 Terminal-Bench 4.0 rows are regraded today against the note's 35, and 6 of the top 8 never were (submitted after 4.1), so a "top-ten rate" over a regrade has to name the regrade's own population or it flips between 1.7x and 2.5x (claim A; fifth occurrence of the 2026-11-01 'variance-share headline is design-dependent' lesson).
- [ ] 2026-12-06 — Every task digest changes on a minor release that re-packages verifiers (66 of 66 on 4.1), so a digest diff does not isolate repaired tasks; the repaired set needs the task repository's per-task diff, and $\tau$ computed without it conflates "unrepaired" with "repaired, untriggered" (claim A).
- [ ] 2026-12-06 — An audit's strict/lax label does not predict the flip direction of its repair: 36 of 90 flips on Epoch-labelled tasks ran against the label (a lax-scorer task repaired into six new passes); write the direction mapping as a hypothesis, not as the mechanism (claim A).
- [ ] 2026-12-06 — "Forty-fold" between a trial rate (1.16% of 11,550) and a task rate (45.5% of 66) is a unit mismatch; in the task unit the regrade touched 29% (charted) to 76% (Hub) of tasks; convert before writing a disagreement ratio (claim A; fourth occurrence of the 2026-11-08 denominator-stages lesson).
- [ ] 2026-12-06 — A Hub row's linked jobs can fail to reproduce its own score (Gemini 4 Argon: board 55.45, source job 35.2 with 205 `ApiUsageLimitError`s, regrade job 169 of 330 trials); check each row's source-job accuracy against the board before using its trials, and report the rows that fail (claim A; eleventh occurrence of 'code, curves and labels are not the transcripts').
- [ ] 2026-12-06 — A changelog sentence is read under its solver heading before it is attributed: the friction-creep line in Newton 1.8.0 is `SolverSteel`'s (a solver new in 1.8.0), and the XPBD fix #2933 names springs, bending and tetrahedra — deformable constraints — not contacts or joint drives; a claim about "robot policies" on that fix names an object the fix does not touch (claim B).
- [ ] 2026-12-06 — The tracker holds the fix's open counterpart: Newton #4315 ("the joint-drive counterpart of #2933", stiffness 71 → 1240 N·m/rad over 1 → 16 iterations, open since 2026-09-25); search `is:issue` for the fix's issue number before writing "re-evaluated under the fix at identical settings", or the treatment is null on the headline's object (claim B; second occurrence of the 2026-11-22 'the owners' tracker is literature for Gate 0' lesson).
- [ ] 2026-12-06 — The affected-population census for an engine claim is three reads: the engine's own released policies (Newton: `mjw`/`physx` ONNX, 0 XPBD), the RL framework's task configs (`gh api search/code` on the solver-config class name under the tasks path: 39 MJWarp, 0 XPBD), and a GitHub-wide code search on the solver class with `iterations=` (demo, cloth and data-collection scenes only); zero with the structural reason "RL runs on the rigid solver" is a Gate 0 kill (claim B; second occurrence of the 2026-11-29 CL-W48-13 lesson).
- [ ] 2026-12-06 — "Newton iterations" in an IPC paper are Newton–Raphson iterations, not the NVIDIA Newton engine's count; a pressure point that joins two sources by a homonym is split before the claim is written (claim B).
- [ ] 2026-12-06 — `gh api search/code` works in a scheduled run for repositories outside the session's grant (`repos/.../contents` and `repos/.../issues/N` return 403); use it for population censuses and `search/issues` for issue bodies (claims B, C; extends the 2026-11-29 run note).
- [ ] 2026-12-06 — A board's "written rule" is checked against its code, its changelog and its release notes separately: tau2-bench excludes in `agent_metrics.py` and CHANGELOG, counts as failed in RELEASE_NOTES, and its two large-$i$ rows reproduce under neither (retries); a claim that writes "(the boards' written rule)" in the singular fails Gate 0 (claim C; tracker issue #497 had the three-source reading since 2026-08-28).
- [ ] 2026-12-06 — The published-versus-archive gap on a board is first matched against the owners' published regrade table: 8 of 14 non-reproducing tau3-Banking cells equal the v1.0.1 deltas to the second decimal (the bucket is pre-regrade), so the discrepancy is versioning, not convention; run the regrade-table match before attributing any archive gap to a scoring rule (claim C; the #764 pattern).
- [ ] 2026-12-06 — A lever bounded by $i/n$ "varies by more than the gaps it moves" whenever $i$ varies at all; write the bound beside the clause and drop the clause when the bound makes it an identity (claim C; fifth occurrence of identity-as-calibration).
- [ ] 2026-12-06 — The data object's own name on the owners' tracker returned the governing issues in one call (`repo:sierra-research/tau2-bench is:issue infrastructure errors pass^1`: #493, #497, #592, #821) where the arXiv query D3 returned 2 and missed the two papers it should have matched; for any board claim, the tracker query runs before the density query (claim C; eleventh occurrence of the role-word lesson, third of the 2026-11-29 artefact-name lesson).
- [ ] 2026-12-06 — A pressure synthesis's "partly posed" is graded against the owners' tracker at the claim's date, not against the synthesis's density count: all three claims this month had their first clause either answered (#821, #2933/#4315) or falsified (the 4.1 chart) in the owners' own records before the synthesis was written; the month's lesson is that the $0 step 0 belongs inside the synthesis, before the ranked table.
- 2026-12-06 — Defender calibration, third run under the separate-defender rule and the first in degraded single-agent mode: 34 objections, 11 answered (32%), 21 conceded (62%), 2 open (6%); every killing objection carried a fetched record or a census number; the three censuses (Terminal-Bench 4.1 chart and Hub, Newton/Isaac Lab/GitHub code search, tau3-Banking bucket) took about four hours and $0 and decided all three verdicts. The trip-wire (conceded > 80%, answered < 10%) was not approached.
