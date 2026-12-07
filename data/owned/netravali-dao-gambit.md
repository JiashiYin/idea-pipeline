# Owned-artifact portfolio — Ravi Netravali / Tri Dao (Gambit and the Princeton rollout / serving stack)

Entry-ticket questions for the advisor conversation. Each question is owner-only because of a named data field or
configuration; "not published" is the strongest statement made about the owner. Stage 8, monthly.

## 2026-W44

**Artifact state (fetched 2026-11-02).** Gambit, "Thought-Level Beam Search for Reasoning" (2608.08020 v2, 2026-08-11;
COLM 2026; Yang, Luo, Zhao, Dao, Netravali). Code: `Dao-AILab/Gambit`, a vLLM v0.11.1 fork ("Compiling vLLM can take a long
time (sometimes several hours)"). Mechanism: capacity $C = 256$ active traces; after a warm-up $w = 12{,}000$ tokens,
every $\Delta = 200$ tokens a tournament prunes the bottom-$K$ and branches the top-$K$ ($K = 16$) by a 2-layer MLP
hidden-state scorer firing at `"\n\n"` boundaries; hard floor $\delta = 0.1$; score-weighted majority vote
$a^\ast = \arg\max_a \sum_{i: a_i = a} \bar s_i$. Logged structures: `TraceTree` (parent/child, score histories,
completion status), `SchedulingPolicy.GAMBIT` (prunes when the KV cache nears saturation), ghost traces (evicted but
logically active — "Scheduler View" versus "Tree View"). Hardware: "a single 275 GB NVIDIA B300 GPU". Results: up to
+6.7 points on HMMT-24 over pruning baselines, > 2xtrace-completion throughput, up to 68.5% fewer tokens than parallel
sampling; latency decomposition 99.03% GPU compute, 0.97% overhead; Phi-4 median unique tokens 5.2K (Gambit) versus
14.5K (SC) and 7.7K (STEP). Ablation (Fig. 10): "performance varies smoothly" over $K \in \{4,8,16,32\}$,
$\Delta \in \{100,200,400\}$, $w \in \{8K,12K,16K\}$; "infrequent updates ($\Delta = 400$) delay corrective selection".
No limitations section; the paper's own open sentences: "naively over-committing to a single prefix easily leads to
confident but incorrect trajectories"; A.2 "STEP is fundamentally bottlenecked by its inability to actively replenish the
trace pool." Related Princeton stack from the owners' arXiv listing: Slipstream (2605.08580, compaction validation),
Aragog (2511.20975, routing for agentic workflows), SAW-INT4 (2604.19157, KV-cache quantization).

**Q1 (strongest; candidate C-W44-OWN-3; orphan, L3).** *Is the tournament decided at warm-up? Rank persistence and the
one-shot control.* Owner-only: the `TraceTree` score histories of the published runs, the eviction log, the per-model
scorers, the B300. First measurement: Spearman $\rho_1$ between first-check and last-check scores per problem and the share
$\sigma$ of final traces whose lineage was top-half at the first check — zero GPU-hours, one day; then the control the
paper lacks: one swap of size $C/2$ at $w$, no further tournaments, same capacity, scorer, vote; three models xAIME-25 and
HMMT-24, three seeds about 65 B300-hours. Surprise — ours: $\rho_1 \ge 0.7$ and one-shot within 1 point on at least 4 of 6 cells;
theirs: "dynamically concentrates compute"; belief-changing: a one-shot fork at $w$ (an existing prefix-fork API) replaces
the tournament scheduler, or the persistence curve's decay sets $\Delta$ and the history-aware scorer (A.1) is the live
direction. Adoption: Gambit defaults, STEP/DeepConf successors, vLLM and SGLang parallel-thinking paths. Density: 0
strict; nearest MARS 2606.12935 (switch probabilities for stopping), 2609.38829 (vote correlation caps effective sample
size), Adapter Thickets 2610.00991 (Narasimhan: "A vote can only overturn mistakes that its voters do not share"). Not
published by the owner.

**Q2 (CL-W43-12).** *Ghost traces on 80 GB:* ghost share of the logical pool over the run on an H100 at $C = 256$, and
accuracy against STEP; about 10 H100-hours per model. Surprise: > 30% ghost after 20k tokens on the 8B model and accuracy at
STEP's level — the gain is conditional on KV bytes per trace.

**Q3 (orphan; campus bridge).** *Effective number of independent votes:* $n_{\mathrm{eff}} = N/(1 + (N-1)\bar r)$ from
sibling answer agreement in the logged trees, and a matched-lineage SC control; zero GPU-hours for the statistic, about 20
GPU-hours for the control. Surprise: $n_{\mathrm{eff}} \le 40$ of 256 and matched lineages close half the margin.

**Q4 (orphan).** *Prefix recomputation after eviction:* computed prefill tokens versus reported "unique tokens" when a
branched-from parent was a ghost; two counters, about 10 GPU-hours. Surprise: computed exceeds unique by at least 20% on the 8B model
under memory pressure.

**Entry ticket (Q1).** Your trace trees can answer whether the tournament is decided at warm-up: if the traces that win
the final vote were already top-ranked at the first check, one swap at $w$ does the whole job. The obvious design, ablate
$\Delta$, fails because a longer interval changes utilization and selection together, which is why Fig. 10 reads as
smooth. The identifiable design is the rank-persistence curve from your logs (zero GPU-hours) and a one-shot control — a
single swap of size $C/2$ at warm-up with the same capacity, scorer and vote — three seeds on three models xtwo benchmarks
(about 65 B300-hours). Pre-registered: we expect persistence above 0.7 and the one-shot arm within a point; your paper
reads the gain as dynamic reallocation. Do you want it, and is anyone doing it?

Solo entry point before asking: Gambit at $C = 32$ on Qwen3-4B on one 80 GB GPU with logging on, the persistence curve at
small scale (about 20 GPU-hours plus the fork build). Records: `C-W44-OWN-3`.

## 2026-W49

**Artifact state (fetched 2026-12-06).** *Gambit* (`Dao-AILab/Gambit`, README and source read from `raw.githubusercontent.com`; the
commit log, issues and stars were not reachable — `api.github.com` and `github.com` return 403 in this session and the page fetch was
blocked). Defaults unchanged ($C=256$, $K=16$, $\Delta=200$, $w=12{,}000$, $\delta=0.1$; scorer checkpoints for DeepSeek-R1-0528-Qwen3-8B,
Qwen3-4B and Phi-4-reasoning-plus shipped). Four facts from the code that the W44 page did not have: (1) `vllm/config/gambit.py`:
"`tournament_check_interval`: Scoring/decision rounds between tournaments" — $\Delta$ counts decision rounds, not tokens; and Gambit "is not
supported on the AsyncLLM / `vllm serve` path" — one problem at a time, `reset_gambit_state()` between prompts. (2) `trace_tree.py`
`add_branch`: "`score_history=parent.score_history.copy()`" — a child inherits its parent's history and the tournament ranks by `avg_score`,
so a fresh child of a top-$K$ parent is top-$K$ at birth; children start at `trace_token_counts = 0` and are branch-eligible only after
$w$ fresh tokens. (3) `scheduler.py` `_stop_lowest_running`: under memory pressure the lowest-scoring running request is finished
(`FINISHED_ABORTED`, `stop_reason = "pruned"`), the tree keeps it `is_active=True` ("ghost"), `active_n` counts it against $C$, and
`_gambit_create_branch` cannot branch from it (`scheduler.requests.get` fails) — a ghost is a capacity slot lost for the rest of the
problem. The export has no ghost field; `stop_reason` separates scheduler eviction ("pruned") from tournament pruning ("gambit_pruned").
(4) `scripts/run_benchmarks.sh` passes `--no-score-history` ("suppresses per-step score trajectories in the saved output to keep memory
bounded; drop it if you want to inspect them"); the code has a `tournament_branch_random` ablation (random branch choice, bottom-$K$
prune by score), which is not a one-shot control. Per-question seed is `seed + question_idx`.

*New since 2026-11-02:* **SealKV** (2612.02036, 2026-12-01; Yang, Dao, Netravali, Saha, Balın — Amazon Annapurna internship):
trellis-coded KV quantization in "sealed blocks, each coded only once all its tokens have arrived"; "Integrated end to end into vLLM" as
"a vLLM 0.16 plugin"; "Code for full reproduction will be released upon publication" (no repository found: `Dao-AILab/SealKV` 404).
Results: K4V4 3.6x less KV at 22.6% SWE-bench Verified vs BF16 23.2% (Qwen3-Coder-30B-A3B), "no compressed arm differs significantly
from BF16 on either $\tau^2$ domain"; decode throughput at 64K 2.81x (K4V4) and 3.44x (K2V2) of BF16; prefill "1.24 to 1.27x as long
... about 15 μs of sealing per prompt token"; "Short answers to long prompts gain the least, because sealing is paid during prefill";
output tokens on SWE-bench 1.13x BF16 mean, 1.31x at p90 (Table 19). Serving protocol: "$B$ identical prompts", single turn, "Each
(method, context, batch) point starts a fresh engine"; sec. 6 Limitations names only "lookup-table-based reconstruction in software".
Zero occurrences of prefix cache, cache hit, eviction or preemption; "H.2 Serving scope: The backend supports device-indexed slot mapping,
CUDA graph replay, and continuous batching as requests join, finish, and reorder." Layout: "128 protected prefix tokens, and a 256-row
BF16 ring" (the last 225–256 tokens of every context stay dense). Also **FantasticML** (2612.03329, 2026-12-02; Zhifei Li among the
first authors, Netravali, Dao, Danqi Chen senior) — a campus benchmark artifact, not L3.

**C-W44-OWN-3 re-check: stands, with three corrections.** Density since 2026-11-02: tournament / one-shot / persistence query = 1
(2606.05518, code translation; off-target); nothing from the owner touches it. Corrections: (a) step 0 is zero GPU-hours only if the
published runs kept score histories — the shipped sweep drops them, so the persistence curve needs a rerun with histories on (Table 3's
about 38,000 s per model-benchmark, about 10.6 B300-hours per cell; six cells about 64 B300-hours), total about 130 B300-hours, not 65;
(b) $\rho_1$ must be computed on since-branch scores, because the inherited `avg_score` makes lineage persistence true by construction —
the surprise sharpens: the inherited average is a prior that re-selects the same lineages, which is the one-shot mechanism inside the
tournament; (c) the shipped random-branch ablation is not the control; the one-shot arm is unrun and unpublished.

**S1 (strongest; C-W49-OWN-S1).** *Does SealKV pay in the agent loop? The per-turn sealing tax against the sealed-prefix credit.* Owner-only:
the plugin (unreleased) and the 337 SWE-bench per-call traces "for every arm". First measurement: replay the traces as closed-loop sessions
with prefix caching on; count sealed tokens encoded per turn $e_t$ against prompt tokens $n_t$, $f=\sum_t e_t/\sum_t n_t$; end-to-end
throughput at matched working set for BF16 / K4V4; about 20 H100-hours, two counters. Surprise: $f\approx 1$ today (the 256-row dense tail
and the absent prefix-cache path mean every turn re-seals) and the agent gain is under 1.3x at the SWE-bench shape, where the paper's
decode number is 2.81x. Adoption: the plugin's cache path; UltraQuant-style agent-serving tables (2606.20474 reports 2.71x on Claude Code
replays with no sealing term).

**S2 (C-W49-OWN-S2).** *Does 3.6x less KV move the prefix-cache trap by 3.6x, and does the 1.26x prefill tax deepen it?* 2611.08902's
protocol on one H100 with the plugin: onset population $N^\ast$ at BF16 / K4V4 / K2V2, then session-cap rescue time inside an established
trap; about 30 H100-hours. Surprise: onset moves by at least 3x, rescue time rises by about 1.3x — compression buys sessions and steepens
the cliff. Density: KV compression x trap words = 1 (LoomKV, off-target); the trap papers run BF16 only.

**S3 (C-W49-OWN-S3; supersedes W44 Q2).** *Is the B300 a KV-bytes requirement? Ghosts on 80 GB and Gambit over SealKV.* Ghost share
$g_t$ and scored pool $n_t$ per check at $C=256$ on one H100 (one counter in `_stop_lowest_running`), accuracy against the B300 rows;
then K4V4 under the same fork (the port between vLLM v0.11.1 and 0.16 is the owner's, both codebases are the first author's) with step 0
the scorer's Spearman $\rho$ between BF16 and quantized hidden states on the same 256 prefixes; about 25 H100-hours plus the port.
Surprise: $g_t>0.3$ after 20k tokens on the 8B model at BF16 with accuracy at STEP's level; under K4V4 $g_t<0.05$, within 1 point of the
B300, $\rho>0.9$. Density: KV quantization x parallel thinking x scorer = 0; eviction x search = 4, none on search under eviction.

**S4 (C-W49-OWN-S4; ruler).** *Is a trace's score a property of the trace or of its batch?* Re-score the 256 first-check prefixes in
batches of 1, 64, 256 and in a batch of other traces; $\rho$ and the share of top-$K$ / bottom-$K$ membership flips; about 2 B300-hours,
no new sampling. Surprise: 2–4 of 16 swap decisions flip under batch change on the 8B model (the vLLM 2026-11-06 post: standard-kernel
deviation peaks at 442x its median, aligned kernels 1.5x at 6.8% step cost). Density: batch invariance x scorer = 0 on target. Solo
entry point at $C\le 32$ on 80 GB; owner-only at the paper's batch and against the paper's runs.

**Entry ticket (S1).** Your SealKV traces can answer whether sealing pays in an agent loop: the paper's gain is a decode number on
identical single-turn prompts, and your own sentence says short answers to long prompts gain least because sealing is paid at prefill —
which is every agent turn. The obvious design, run the serving benchmark at agent prompt lengths, fails because the difference method
cancels prefill and a fresh engine per point never exercises the prefix cache, so the tax and the credit both vanish. The identifiable
design is a closed-loop replay of your 337 SWE-bench per-call traces through the plugin with prefix caching on, two counters (sealed
tokens encoded per turn against prompt tokens) and throughput at matched working set against BF16 — about 20 H100-hours. Pre-registered:
sealed blocks are not reused across turns today, the seal fraction is near one, and the agent gain is under 1.3x against 2.81x in print;
the 1.13x longer trajectories are a second tax. Do you want it, and is anyone doing it? Records: `C-W49-OWN-S1..S4` (scratchpad this run).
