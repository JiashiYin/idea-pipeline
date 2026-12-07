# Owned-artifact portfolio — engine builders for L5: NVIDIA Newton / MuJoCo Warp (Google DeepMind + NVIDIA)

Entry-ticket questions for the engine-builder conversation. Each question is owner-only because of a named data field or
configuration; "not published" is the strongest statement made about the owner. Stage 8, monthly.

## 2026-W44

**Artifact state (fetched 2026-11-02).** MuJoCo Warp `3.17.0` on main ("maintained by Google DeepMind and NVIDIA as part
of the Newton project"); Newton `1.7.0` released 2026-10-14, monthly minor releases since `1.1.0` (2026-04-13), `1.8.0.dev0`
on main. Shipped solver defaults: Newton's `SolverMuJoCo` custom attributes `iterations` default 100, `ls_iterations`
default 50 ("MuJoCo's default"); the nightly G1 model ships `<option iterations="10" ls_iterations="20" timestep="0.005"
integrator="implicitfast">`, "derived from mjlab", and its benchmark entries set `"override": "opt.warn_overflow=
~ITERATIONS|~LS_ITERATIONS"` (the cap-hit warning off). Per-world Data fields: `solver_niter (nworld,)`, `overflow
(nworld,)` with `ITERATIONS: solver iteration limit reached`, `LS_ITERATIONS: linesearch iteration limit reached`;
`types.py` comment "`# unsupported: OVERRIDE, FWDINV, ISLAND, DIAGEXACT`" (the forward/inverse consistency certificate is
not on the GPU engine). Solver loop (`solver.py`): `wp.capture_while(nsolving, …)` — "it counts the number of worlds that
are not converged, it becomes 0 when all worlds are converged"; `_solve_done` marks a world done on
`alpha == 0 or 0 < improvement < tol or gradient < tol or model_improvement < tol`, or at the cap, where it sets the
overflow bit and (if not silenced) prints "solver iterations limit reached - please increase iterations". Nightly suite
(`google-deepmind.github.io/mujoco_warp/nightly/`, RTX 6000 Ada 48 GB): 18 scenes, per-night JSONL `{commit, timestamp,
jit_duration, run_time, steps_per_second, converged_worlds, model_memory, data_memory, total_memory, ncon_mean, ncon_p95,
nefc_mean, nefc_p95, solver_niter_mean, solver_niter_p95, step, step.forward.solve, …}`; `run.py` invokes
`mjwarp-testspeed --measure_solver=true --measure_alloc=true --event_trace=true`, which collects `d.solver_niter` for every
world and step and reports mean / p95 only. Latest entries (2026-09-03 on the fetched page): unitree_g1_flat 8192 worlds,
2.55M steps/s, niter mean 3.01 / p95 5, solve 205 of 390 ns per step; g1_hfield 1.68M, 3.24 / 6, 218 of 590; three_humanoids
1.09M, 2.67 / 5, 626 of 915; aloha_clutter 2048 worlds, 2.68 / 6; aloha_cloth 32 worlds, 34.3 / 62; franka 1.02 / 1.
Tuning page, verbatim: "Reducing MJWarp's settings `Option.iterations` and/or `Option.ls_iterations` limits may improve
performance and should be secondary considerations"; "Reducing these limits too much may prevent the constraint solver from
converging and can lead to inaccurate or unstable simulation"; "With MJWarp, in contrast, once all worlds have converged
the solver can early exit and avoid unnecessary computation. As a result, the values of these settings have comparatively
less impact on performance." Newton changelog: a `deterministic` constructor argument on `SolverMuJoCo` and others ("the
default inherits `wp.config.deterministic`"), repeated non-determinism fixes in contact ordering.

**Q1 (strongest; candidate C-W44-OWN-4; claim CL-W43-01, L5 kill test #2).** *How much of the batched Newton solve is
waiting for the slowest world.* Owner-only: the per-world `solver_niter` arrays the nightly collects but does not publish,
the silenced `overflow & ITERATIONS` bits, the replay controls, and the loop itself. First measurement: the wait share
$W = 1 - \frac{\sum_s \sum_w n_{s,w}}{\sum_s N \max_w n_{s,w}}$ ($n_{s,w}$ iterations of world $w$ at step $s$, $N$ worlds),
the per-step histogram and cap-hit share across the 18 scenes — about 1 GPU-hour, one day; then a compacted launch over the
unconverged-world list, checked bit-for-bit, timed on g1_hfield and three_humanoids — one engineer-week. Surprise — ours:
$W \ge 0.4$ on g1_hfield and aloha_clutter, cap 10 hit by 0.5–3% of worlds per step, solve time -30% (at least 10% of step time);
theirs: early exit read batch-wide, "comparatively less impact"; belief-changing: two nightly columns and a Newton change,
or the scheduler retired on this engine and attention moved to contact-rich manipulation. Adoption: the nightly page,
Newton's SolverMuJoCo, mjlab / Isaac Lab / Playground configs. Density (arXiv API, role words): 0 on every straggler /
iteration-cap / RL-transfer query; nearest GPUSimBench 2607.13059, GPUPhysBench 2609.35639, mjlab 2601.22074, ComFree-Sim
2603.12185. Not published by the owner.

**Q2 (CL-W43-01).** *Which worlds hit the cap, and what is their physics?* Export the exit certificate per world beside
`solver_niter`; relate capped steps on G1 to contacts and impact phase; re-simulate them at cap 100. about 2 GPU-hours.
Surprise: capped steps cluster at impacts and carry most of the cap-10-versus-100 one-step error, in < 5% of steps.

**Q3 (CL-W43-J03).** *Forward-inverse consistency on the GPU* (`FWDINV` unsupported): a batched residual published per
scene on the nightly; engineer-days. Surprise: the residual tracks the cap-hit share and nothing in throughput.

**Q4 (CL-W43-09; owner-cheap).** *The batch-nondeterminism floor per scene:* identical seeds twice, `deterministic` on
and off, per-world divergence after 1,000 steps and the throughput cost; about 1 GPU-hour. Surprise: determinism costs < 10%
on locomotion and the divergence without it exceeds reported policy gains.

**Q5 (CL-W43-01; solo-doable).** *The nightly history as a physics-regression log:* 250 nights x18 scenes of
`solver_niter_mean` / p95 against commit, from the public JSONL (fetched); half a day. Surprise: a commit that shifted a
contact-rich scene's iteration count by > 20% with no fidelity note.

**Entry ticket (Q1).** Your nightly already records how many Newton iterations each of the 8,192 worlds needed per step
and publishes the mean and p95; it can answer how much of `step.forward.solve` is launched work on worlds that had already
converged, because the loop runs until the last world is done. The obvious design, lower the iteration cap and time it,
fails because it changes the physics and the waiting at once, which is why the docs can say the setting has little effect.
The identifiable design is the wait share from the recorded per-world counts, the cap-hit share from the overflow bit your
G1 entries silence, and a compacted launch over the unconverged-world list checked bit-for-bit against the current loop:
about one GPU-hour for the numbers, a week for the prototype. Pre-registered: we expect a wait share above 0.4 on
g1_hfield and aloha_clutter and a 30% cut in solve time; the docs read early exit as batch-wide. Do you want it, and is
anyone doing it?

Solo entry point before asking: Q5 from the public JSONL, and a per-world histogram on any NVIDIA GPU (about 1 GPU-hour),
which bounds $W$. Records: `C-W44-OWN-4`.

## 2026-W49

**Artifact state (fetched 2026-12-06).** MuJoCo Warp `4.1.0` on main (`pyproject.toml`; `3.17.0` at W44); Newton `1.8.0` released 2026-11-12
(PyPI 2026-11-11), `1.9.0rc1` on PyPI 2026-12-03, main at `1.10.0.dev0`. The nightly machine is an RTX PRO 6000 Blackwell 96 GB since
2026-09-08; the per-night JSONL still carries `solver_niter_mean` / `solver_niter_p95` / `converged_worlds` and nothing per world; the
`cloth` entries stop at 2026-11-23 and `aloha_cloth` at 2026-09-03 (PR #2020, 2026-11-25: "Both cloth benchmarks overflow on main with
their configured buffers ... They run here ... with the ITERATIONS overflow ignored"). `testspeed.py` (main) reads `d.overflow.numpy()`
and `d.solver_niter.numpy()` for every world at every step in its callback, masks the overflow with `warn_overflow` (the G1 entries still
ship `"override": "opt.warn_overflow=~ITERATIONS|~LS_ITERATIONS"`), aborts on any unmasked bit (`--overflow_behavior=error`), and defines
`nconverged = np.sum(~np.any(np.isnan(d.qpos.numpy()), axis=1))` — `converged_worlds` is the no-NaN count, not a convergence certificate.
`OverflowType` (types.py): `ITERATIONS = 1 << 9` "solver iteration limit reached", `LS_ITERATIONS = 1 << 10`; `# unsupported: OVERRIDE,
FWDINV, ISLAND, DIAGEXACT` unchanged. Newton 1.8.0 changelog, verbatim: "Add a GPU-native per-world overflow bitmask to `SolverMuJoCo`
that surfaces contact buffer overflow without breaking CUDA graph capture. Request it with `solver.observables({solver.ObservableKind.
OVERFLOW})` ... Bits 0–15 carry `mujoco_warp.OverflowType` flags (`NEFC`, `NJMAX_NNZ`, etc.)" (#3702) — so bits 9 and 10, the cap-hit
bits, are readable per world in Newton at no sync cost; `solver_niter` is not a Newton observable, and the performance guide points
elsewhere for convergence: "When tuning iterations or tolerances, use the per-world solver residual available in Kamino and VBD to check
convergence on the device, including during graph replay." Also 1.8.0: "Fix `SolverXPBD` spring, bending, and tetrahedral constraints
becoming artificially rigid as `iterations` increases. Scenes tuned with `iterations > 1` now respond more softly, matching the configured
stiffness" (#2933); "Holds that need nearly all of their friction budget can now creep slightly when `iterations` is below the default"
(SolverSteel); "VBD runs a fixed number of iterations, so assets with large authored values now cost more per step" (#5022); "repeated runs
are bitwise identical on the same GPU model, driver and Warp build". Tracker (gh search, 2026-12-06): #4315 **open** since 2026-09-25,
"SolverXPBD: joint drive stiffness depends on the iteration count (71-1240 N m/rad for target_ke 200 over 1-16 iterations)" — "the
joint-drive counterpart of #2933"; #5596 **open** 2026-11-25, "resetting one world changes world 0's trajectory, depending
non-monotonically on `njmax`, with no overflow" (run_to_run mode, 4.2 mm at step 127, Isaac Lab on Newton 1.6.1); #5049 the determinism
epic (SolverMuJoCo native mode #5042 open). Density (arXiv API, 4 calls): batched-contact per-world iteration ownership = 1 (B-IPC
2611.39802, 2026-11-29: "each environment owns its Newton iterations ... a finished environment rejoins the batch at the next Newton
round ... policy evaluation, trajectory optimization, and reinforcement learning ... run under each task's iteration budgets instead of
the strict contract"); XPBD iteration-stiffness with a policy = 0; cap-hit share under RL = 0; batch-coupled trajectories = 0.

**C-W44-OWN-4 re-checked: it does not stand as an entry ticket; the owners answered the systems half on 2026-12-02.** MuJoCo Warp PR
#2063 "Run the Newton iterations of a world in one megakernel" (opened and merged 2026-12-02), verbatim: "The Newton solver launches
every phase of an iteration for all worlds until the slowest world has converged, although most worlds need far fewer rounds: humanoid
runs 5.6 rounds per step for a mean of 1.4 iterations per world. This PR runs a world's Newton iterations in one `launch_tiled` kernel,
the megakernel, with one block per world and a loop that ends when that world has converged." Source comment on main: "The loop then
runs the rest, and no world waits for the slowest one"; "the blocks take their worlds from a list, so worlds that are done cost no block".
That is W44's Step 1 (the compacted launch over the unconverged-world list), shipped. The PR's own number gives the wait share
$W = 1 - 1.4/5.6 = 0.75$ on humanoid, above the pre-registered $0.4$; the saving is far below the pre-registered 30% of solve: from the
public nightly, commit b2f13d6 (2026-12-01) to 46d1c80 (2026-12-02), `step.forward.solve` fell 19.6% on humanoid (46.9 to 37.7, 9.4% of
step), 12.0% on three_humanoids (302.3 to 266.0), 7.6% on unitree_g1_hfield (86.3 to 79.7, 2.1% of step), 6.6% on unitree_g1_flat, 0% on
aloha_clutter (sleep keeps the per-phase launch). PR table: humanoid +10.9% / +17.6% steps per second (L40S / Blackwell), three_humanoids
+18.7% / +9.4%, g1_flat +5.9%, g1_hfield +3.0%; "myoarm and franka_emika_panda converge in one iteration, where there is no tail to
save". The W44 cost model (launch cost proportional to launched worlds) was wrong: a launched-but-converged world returns early and costs a
fraction of an active one, so $W = 0.75$ bought 20% of solve, not 75%. Neither kill criterion fired ($W \ge 0.15$; solve moved $> 10\%$ on
two scenes); the question is retired as answered, with the measurement half still unpublished (no per-world histogram, no cap-hit share on
the nightly), carried into E1. The PR also opens E2: "Results differ from main at rounding level, about 1e-5 relative in `qacc` ... Which path
an iteration takes depends on the model, the SM count, the worlds still solving and the Warp version, so at that level a trajectory now
depends on the GPU and the batch"; and `_megakernel_supported`: "the megakernel runs the phases' unordered atomics and has no
deterministic variant". The owners' next step is theirs ("A prototype of that on-chip solver ... ran the solve about three times as fast").

**E1 (strongest; C-W49-OWN-E1).** *The cap-hit column the nightly reads and throws away, and the physics of the capped steps.* Owner-only:
the per-step `d.overflow & ITERATIONS` the testspeed callback already holds on the host and masks; the replay controls; the Newton
`OVERFLOW` observable (bits 9, 10) for the RL stacks. Measurement: two columns, the share of world-steps with bit 9 and with bit 10 set,
at zero added cost; then on the G1 scenes (cap 10, "derived from mjlab") the one-step error $e_s = \lVert x_{s+1}^{(100)} - x_{s+1}^{(10)} \rVert$
restarted from each capped state at cap 100, against the same on uncapped states; about 2 GPU-hours. Surprise — ours: 0.5–3% of G1
world-steps capped, at foot impacts, carrying most of the cap-10-versus-100 one-step error; theirs: the cap is a "secondary
consideration" and 2610.32277's iteration row is flat (0.577 rad, whole-trajectory metric); belief-changing: a nightly column and RL configs
reporting it, or a share below 0.1% that says the cap of 10 is not binding on locomotion and moves the question to cloth, where the
nightly entries currently stop. Attaches to the lane's per-step audit; claim pending.

**E2 (C-W49-OWN-E2).** *How much of a world's trajectory is its own after the megakernel: the batch-coupling floor and what determinism now
costs on SolverMuJoCo.* Owner-only: the hand-over capacity (`_megakernel_capacity`, a driver occupancy query), the replay harness,
`opt.deterministic` (ATOMICS disables the megakernel), `njmax` (#5596). Measurement: one world replayed alone, in 64 and 8192 worlds, and
in 8192 with other worlds reset at step 100, under `DeterminismType.ALL` and default; per-world position divergence at 100 and 1,000 steps;
steps per second; about 1 GPU-hour. Surprise — ours: on three_humanoids and g1_hfield the divergence through the hand-over is order-1 in
position by 1,000 steps, the same magnitude as GPU-to-GPU, and determinism on SolverMuJoCo now costs the megakernel's 5–18%; theirs:
"rounding level, about 1e-5 relative"; belief-changing: a "batch-independent worlds" column, or a deterministic megakernel variant.
CL-W43-09's kill (2026-11-15) judged the solo version a footnote ("a comment on Newton #5049"); from the owner's position it is a column
and a default.

**E3 (C-W49-OWN-E3; the owner side of pressure claim B).** *Which Newton settings are convergence knobs and which are physics knobs: the
iteration-invariance slope per solver, and the policies tuned where it is not zero.* Owner-only: the shipped examples and USD assets
(`newton:maxSolverIterations`) tuned under the old XPBD behaviour, the Isaac Lab Newton pins, and #4315's open status. Measurement: the
#4315 reproducer generalised to a CI table over {XPBD, VBD, Steel, MuJoCo} $\times$ {spring, joint drive, contact, friction hold} at
$n \in \{1, 2, 4, \dots, 64\}$, reporting $s = \partial \log k_{\mathrm{eff}} / \partial \log n$ with $k_{\mathrm{eff}}$ the static load over
the static deflection; CPU minutes; then the population of released Newton-trained policies at $s \ne 0$ settings. Surprise — ours:
XPBD joint drives keep $s \approx 1$ after 1.8.0 (#4315: 71 to 1240 N m/rad over 1 to 16 iterations), so every XPBD-trained articulated
policy at `iterations > 1` learned a drive stiffness near $n \cdot$ relaxation $\cdot k_e$; theirs: #2933 closed as the fix, #4315 open
without a milestone; belief-changing: the tuning guide prints the iteration count as a physics parameter per solver, or no such released
policy exists (Gate 0) and this is a docs note.

**E4 (C-W49-OWN-E4).** *Throughput under a verified convergence contract, scene by scene: the number B-IPC quotes for itself and the nightly
does not.* Owner-only: the harness and replay; `converged_worlds` as it is defined. Measurement: the 18 scenes rerun with the cap raised
until bit 9 never sets (tolerance $10^{-8}$ met in every world), steps per second against the budget run; about 1 GPU-hour. Surprise —
ours: locomotion scenes lose under 5% (the tail is cheap now that the megakernel runs it), cloth loses over 30% (niter mean 33, p95 40 at
cap 100); theirs: "Reducing these limits ... should be secondary considerations"; belief-changing: contract throughput published beside
budget throughput, and locomotion configs drop the cap at no cost, which also closes E1.

**Entry ticket (E1).** Your testspeed callback reads `d.overflow` for every world at every step and masks it with `warn_overflow`, which
the G1 entries set to `~ITERATIONS|~LS_ITERATIONS` and the cloth reruns ignore, so the nightly can answer what share of world-steps at
mjlab's cap of 10 end at the cap and whether those steps carry the cap-10-versus-100 error; `converged_worlds` cannot, because it counts
worlds without NaN. The obvious design, raise the cap and time it, fails because it changes the physics of every step and the timing at
once, which is why 2610.32277 can report the iteration row flat on a whole-trajectory metric. The identifiable design is two columns, the
share of world-steps with bit 9 and bit 10 set, at no added cost, then on the G1 scenes the one-step error at cap 100 restarted from the
capped states against the uncapped ones, about 2 GPU-hours. Pre-registered: 0.5–3% of G1 world-steps capped, at foot impacts, carrying
most of the one-step error; your tuning page reads the cap as a secondary performance consideration. Do you want it, and is anyone doing it?

Solo entry point before asking: the nightly's solve-time step across #2063 (above, from the public JSONL, zero cost) and the #4315
reproducer run across solvers on a CPU (E3's table, an afternoon). Records: `C-W49-OWN-E1` to `E4`; `C-W44-OWN-4` retired as answered.
