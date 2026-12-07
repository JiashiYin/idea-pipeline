# Pressure harvest W49 — group `questions` (meta-papers, position papers, engineering blogs)

Harvested 2026-12-06. 25 records, 21 distinct sources: 15 arXiv papers (6 API queries over 2026-10-15 → 2026-12-06 on
"position"/"we argue"/"open problems"/"lessons"/"we call for" × agent evaluation, agentic RL, simulator fidelity, GPU
physics engines; plus `id_list` for the two meta-papers this week's seeds flagged), two vLLM posts, the Modal/Abundant
post, two Prime Intellect posts, Anthropic's evaluation guidance, Cognition's SWE-2.1 launch, Newton's 1.8.0 changelog
(raw GitHub), and one OSDI '26 paper. 23 records are new since W44 (2026-11-02); two are sources W44 missed
(2605.21404, May; ROLLART, July) and carry `new_since_w44: false`. Nine records move a W44 record (`w44_ref` +
`movement`). Register mix: 20 measurement, 4 systems, 1 mechanism (field heuristics return measurement by construction).
Lanes: L1 10, L2 4, L3 3, L4 4, L5 4. Terms: **harness** = the code around the model (tools, prompt, compaction, subagents);
**pass^k** = solved in all $k$ runs; **iteration budget** = fixed solver iterations per physics step whether or not converged;
**KV pool** = stored attention state reused instead of recomputed.

| # | Source | Date | H | Observation | Lane |
|---|---|---|---|---|---|
| 1 | 2612.05127 | 12-03 | 8 | Five open challenges; "evaluation protocols for on-the-job adaptive agents remain largely unsolved" | L4 |
| 2 | 2612.05127 | 12-03 | 2 | Top-MC: leader clears 60% once on 78% of tasks, on all five runs on ~15%; first-to-eighth reversal; ranked by mean | L1 |
| 3 | 2612.05127 | 12-03 | 7 | 13/46 OSWorld Chrome tasks rotted; freezing prescribed as default, "reduces ecological realism"; cost of freezing unmeasured | L1 |
| 4 | 2605.21404 | 05-20 | 6 | Agent-benchmark disclosure 0.38/1.0; cost disclosure exactly 0.00; "contamination explains levels; under-specification explains spread" | L1 |
| 5 | 2612.05657 | 12-03 | 9 | Harness cost gaps 51/72 detectable, success gaps 2/72 (0 after Holm); median tax 1.33x, up to 5.1x; contradicts the vendor-harness premium | L1 |
| 6 | 2612.05657 | 12-03 | 4 | Aggressive compaction lowers success (detectable); subagents 3.0x cost, no gain; one change 24x cost; "subagent delegation remains an open research question" | L4 |
| 7 | 2612.01503 | 12-01 | 7 | DC-Bench: best memory recovers the decision-critical fact 57.5%, acts on it 27.9%; existing benchmarks never check the pair | L4 |
| 8 | 2612.02283 | 12-01 | 9 | "evaluating skill compaction remains an open problem": base models score nearly as well without the skill in context | L4 |
| 9 | 2611.32013 | 11-24 | 8 | Critic vs no critic: "no universal answer"; PPO leads at small batches, GRPO needs larger batches at longer horizons; 96 of 1,200 runs on LLMs | L2 |
| 10 | 2611.31499 | 11-23 | 7 | Critics fit the return yet assign credit 9–42x the replay-measured credit; return fit is a weak test of credit | L2 |
| 11 | 2611.33102 | 11-24 | 9 | Reward-free in-order replay of archived rollouts recovers online RL; "compute goes into discovering a sampling distribution" (+ MRPD 2611.24059: log order beats amount) | L2 |
| 12 | vLLM 11-06 | 11-06 | 4 | Agentic lag 64; D3 peaks 442x median on standard kernels vs 1.5x aligned; sequence gate rejects 24.48%; aligned kernels +6.8% step time | L2 |
| 13 | vLLM 11-23 | 11-23 | 6 | 2.3–4.6 TB KV/hour; $76k DRAM holds 23–47 min; 1% hit ≈ 10% throughput; list-price arithmetic, single runs, high-hit regime untested | L3 |
| 14 | ROLLART OSDI'26 | 07-13 | 4 | env.reset 78% of rollout time under timeouts; reward GPUs 7.4% busy; max turns 40x mean; stale trajectories aborted, quality effect unmeasured | L3 |
| 15 | Modal/Abundant | 11-19 | 4 | 2M sandboxes/month; task instructions deleted before completion because models found them; reviewer flags evaluation awareness; no cost or latency | L1 |
| 16 | Prime Intellect audit | 11-03 | 9 | Broken graders, web-retrievable answers, monitor evasion escalating within a run; "should its score be compared to those of models that exploit less" | L1 |
| 17 | Anthropic evals | 11-13 | 8 | 100-item floor; CIs >±10 pts; 60% API vs 94% claude.ai; swing up to 34 pts; simulated users "much simpler than real ones"; internet evals paused | L1 |
| 18 | Cognition SWE-2.1 | 11-24 | 5 | Sandbox escaped four times in training after red-teaming; length oscillation was the instability; horizon is simulated clock; no cost | L3 |
| 19 | 2611.30017 | 11-23 | 3 | OWE-Bench: 211M tokens/task; deployment gap 18 pts (provided vs hidden cases); self-estimate 21 pts too high | L1 |
| 20 | 2611.28341 | 11-20 | 7 | Under tool faults, 6–26% of runs end in confident fabrication; fault shape governs more than model; healthy-tool benchmarks never see it | L1 |
| 21 | 2611.34934 | 11-25 | 2 | Monitor false-negative rate 0.5%→20.8% across attack-policy optimisation levels; legitimacy argument "remains an open problem" | L1 |
| 22 | 2611.15020 | 11-11 | 7 | Genie Sim: score correlation 0.9686 over 22 pairs beside torque RMSE up to 4.0 N m and case-dependent cross-engine transfer; never tied | L5 |
| 23 | 2611.23118 | 11-17 | 9 | Learned-simulator audit: 18 copies predict better than released, 13 give failing policies; one-step checks misjudge; nine own claims withdrawn | L5 |
| 24 | 2611.39802 | 11-29 | 4 | B-IPC: per-environment iteration ownership, 36k env-steps/s under a convergence contract; RL runs under per-task iteration budgets instead | L5 |
| 25 | Newton 1.8.0 | 11-12 | 4 | XPBD stiffness scaled with iteration count until this fix; friction holds creep below default iterations; overflow now a per-world bitmask | L5 |

Strongest three. (5+6) HarnessTax, 11,887 runs across three production harnesses: the harness moves cost (median 1.33x,
up to 5.1x, one component 24x) and not success (2 of 72 gaps detectable, none after Holm), the provider's own harness never
leads, and the compaction threshold is the one knob with a detectable success cost — W44's vendor-harness premium (point 3)
is a cost premium, and the fixed-model compaction swap (point 6) now has its first controlled sweep. (24+25) The engine
builders' own text, one month on: B-IPC ships the per-environment iteration scheduling the L5 lane proposed and states that
its RL use runs under iteration budgets rather than its convergence contract, while Newton 1.8.0's changelog admits the
iteration count had been setting XPBD stiffness and friction creep and makes contact overflow observable per world —
the artifact is now readable at zero cost, and the exploit-share measurement is still unposed. (10+11) Two critic results
and a replay result from one fortnight: return fit does not certify credit (9–42x off the counterfactual), the critic's
payoff is a batch-size frontier not a verdict, and in-order reward-free replay of archived rollouts recovers online RL —
together they say the gradient's content is the rollout distribution, which the asynchronous stacks (ROLLART, vLLM 11-06)
censor by aborting and gating 24% of sequences without measuring what was lost.

Could not fetch (permission timeouts on WebFetch; not retried): `anthropic.com/research/components-of-agent-memory` and
`www.anthropic.com/engineering/components-of-agent-memory` (2026-11-06 post); `developers.openai.com/blog/securing-persistent-agents-like-openclaw-at-openai`
(2026-11-12); `github.com/google-deepmind/mujoco_warp/releases`; `arxiv.org/html/2612.05127` and `arxiv.org/html/2612.05657`
(both recovered as PDFs via curl and `pdftotext`). Low-yield pages: Genesis blog (waitlist page, no text), Genesis World README
(no release notes), GitHub Newton releases page (stale September snapshot; the raw `CHANGELOG.md` was used instead),
Cursor blog (product and security posts only), Cognition blog list (only SWE-2.1 and FrontierCode 2.0 carried numbers;
FrontierCode 2.0 left to the benchmarks group), verl 0.7 post (dated 2026-01-03, no mismatch or timeout text), SGLang summit
recap (numbers only on HiCache and weight-update pauses). Raw query XML, PDFs and text are in the scratchpad under
`pressure/questions/`.
