# Published-recipe step critics for long-horizon agents put more than half of their credit mass on steps where no alternative action changes the outcome under the same downstream noise, so the locating in every critic-weighted recipe is done by the gate, not the critic.

`CL-W48-08` · lane **L2** · status **killed** · rank None · position both · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result equals the field's stated knowledge: flat-step base rate, critic firing on flat steps, and the gate as locator are all in print); Gate 0 (the certified-flat set under realistic coupling is settled tails plus identical-continuation alternatives, so mu_0 is a protocol quantity); Gate 4 (the consequence is AdaStep's w* applied to a critic increment; the anchored-critic arm holds by construction). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** Published-recipe step critics for long-horizon agents put more than half of their credit mass on steps where no alternative action changes the outcome under the same downstream noise, so the locating in every critic-weighted recipe is done by the gate, not the critic.
- **Current belief (the field's):** LVRL 2610.15840 (import S2xF4 record): 'enabling step-level credit assignment from estimated value differences' and 'Monte-Carlo analysis confirms that our frozen critic accurately identifies semantic pitfalls and recoveries'; MPO 2610.35013 (import S2xF11 record): 'critic values vary primarily across turns'; Signal Dilution 2606.22164: routine turns 'create signal dilution' and decision density is 'the fraction of turns whose actions affect the return', measured only 'In a controlled environment where $\rho$ is exactly tunable'; card 2611.31499 (full text) sec. 6.3: 19-47 of 64 cases per critic have identical returns for all 20 actions in every replay 'yet the critic still assigns them credit', stated for COMA critics on a fire simulator and never for an LLM-agent critic; 2610.17633 (abstract): 'For 66% of the labels, the agent's success probability does not drop at the labeled step' (judge labels, not critic mass).
- **If true:** A step critic's magnitude carries no information about where decisions are, so every per-step weighting built from critic increments (LVRL, PPO/GAE advantages, in-context value differences) is a uniform spread with a sign and the reward-free flatness detector (S2xF11's set boundaries, ECPO's variance gate) is the component doing the locating; the recipe consequence is critic-times-gate; 'placement' joins 'direction' as a required audit column; the whiteness read (S2xF4) and the spectrum (S2xF11) become the $0 stand-ins for an executed audit.
- **If false:** If both critic classes land at $\mu < 0.3$ with $\kappa \ge 2$: LLM-agent critics locate decisions and their magnitude carries decisiveness, LVRL's 'estimated value differences' assumption stands on this sandbox, and the card's flat-case finding is a property of factual-only COMA training — a footnote certifying the critics. If the certified-flat set is under 20% of steps: S2xF11's 15-35% boundary band is wrong in the other direction, and that is the record's output.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** Asked in print: the card, sec. 6.3 and Table 19 (flat cases credited; order unresolved); 2610.17633's abstract ('For 66% of the labels, the agent's success probability does not drop at the labeled step', for judges); 2606.22164's decision-density thesis (signal dilution by routine turns) with no measurement of where a critic's signal sits; LVRL's 'estimated value differences' as credit. Who pays: training groups using critic increments as per-step weights (LVRL, PPO/GAE agent runs, in-context value critics), the gate designers (ECPO, S2xF11's spectral boundaries) who need to know what a gate removes, and the audit register.
- **Impact ceiling:** **floor**: A table of $\mu$, $\kappa$, $\mu_0$ and $\beta$ for three critic classes on one sandbox, with the flat share by depth: a footnote the imports and LVRL's follow-ups cite. Requires step 2. Judgment 0.5.; **middle**: A measurement note: 'step critics spread their credit uniformly over flat and decisive steps; the locating is done by the gate', replicated on WebShop, with critic-times-gate as the recommended per-step weighting and $\mu$ as a reported column. Requires $\mu \ge \mu_0 - 0.1$ and $\kappa \le 1.5$ for two classes. Judgment 0.3.; **ceiling**: From the lab position, the matched-compute training comparison (critic alone versus critic-times-gate versus gate alone, about 150 GPU-h) shows the gate alone matches the critic: the lane's critic recipes are re-read as flatness detectors, and 'placement' joins 'direction' as a required audit column. Requires the middle result and the training run. Judgment 0.15.
- **Relevance:** Narasimhan route (Odysseus, EasyPPO) and any RL group: a free column that says whether their critic's magnitude is doing anything; L1 evaluators: the placement grade beside direction grades; industry: anyone paying for in-context critics per step. Jacob's edge: the false-flat bound, the mass decomposition and the uniform-mass null are elementary and checkable; the per-draw exactness of flatness in a deterministic sandbox is the identity the probe rests on. L3, L4, L5: zero.
- **Kill probe:** Steps 1-2: about 32 GPU-h (20 shared with candidate C-W48-31499-1), about $100, 6 days; dead if $\mu < 0.3$ and $\kappa \ge 2$ for both classes; dead as a measurement if the flat set is under 20% of steps or $\mu$ is unstable across batches.
- **Density and ownership:** Not searched this session. Established by the card and the kill records: the card owns flat-case accounting under common random numbers for COMA critics on a fire simulator; 2610.17633 owns the judge-label count on no-drop steps (66%) on SWE; ECPO 2606.05885 owns a variance gate on anchor-state GRPO credit (CL-W44-J01 record: 'suppresses anchor states dominated by within-action noise'); 2606.22164 owns decision density as a theory with a toy measurement; import S2xF11 proposes the reward-free decisive set and import S2xF4 the whiteness grade. No fetched or recorded paper computes a critic's credit-mass share on executed-flat steps or the decisive-over-flat magnitude ratio. Owners to expect at the kill search: LVRL's authors (their validation is sign agreement on hand-thresholded events), the ECPO group (their gate is the incumbent consequence), the Signal Dilution authors. Kill-search r…
- **Why now:** The card 2026-11-23 (flat-case accounting with the critic still assigning credit); TWICE 2026-10-22 (per-draw certification on an LLM sandbox); 2610.17633 2026-10-13 (the judge version of the number); the imports 2026-11-29 (the critics and the decisive set to read against).
- **Register, and what it is not:** Measurement / ruler (credit placement) with a recipe consequence (critic-times-gate). It is not a new critic, not a new gate (ECPO's and S2xF11's are named as the incumbents), not a training run, and not the card's benchmark or MAPPO comparison on another environment.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (card: 934x variance cut, 19-47 of 64 flat cases credited, split-half cosines 0.002-0.147; 2610.17633: 66% of labels on no-drop steps; TWICE: twin correlation 0.57 mean, 0.36 under nondeterministic retrieval). Conditioning set written in all three probes: ALFWorld is deterministic after the action (checklist 2026-10-08), so the only randomness is the policy's token sampling at $T_p = 1$ and flatness is exact per draw; at $T_p = 0$ every increment is zero and the quantity does not exist (S2xF4's identifiability note); the critic is read at $T_c = 0$ with… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: 32 GPU-h (20 shared), under one GPU-week; kill written; both outcomes informative (misplaced mass with a gate consequence, or certified critics). The imports at 25 and 20 GPU-h are the pre-screen and the decisive-set arm; S2xF4's kill is written and does not kill this claim. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): 'where a critic's credit sits' made measurable as $\mu$ against a certified-flat set and the uniform-mass null $\mu_0$. Surprise three ways: expected — flat steps 55-75% of sampled steps; the outcome-anchored critic at $\mu$ within 0.1 of $\mu_0$ with $\kappa$ in 0.9-1.3; the PPO head at $\mu$ 0.45-0.65, $\kappa$ 1.2-1.8; gating removes 50-70% of mass and under 0.05 of rank correlation (judgment 0.5); field assumes — the increment is the credit and routine turns dilute a correctly placed signal; belief-changing — $\mu < 0.3$ with $\kappa \ge 2$ (0.3) or the flat set under 20%… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: training groups using critic increments as per-step weights (LVRL, PPO/GAE agent runs, in-context value critics), gate designers (ECPO, spectral boundaries), the replay-audit register (CWGT, Probe-and-Resume, 2610.17633). Proper-shaped; golden only if 'placement' becomes an audit column across the register (lab position for the matched-compute critic / critic-times-gate / gate-alone comparison, about 150 GPU-h). |
| G4 | mechanism and consequence | Mechanism: an outcome-anchored in-context critic interpolates from the group pass rate to the observed outcome, which spreads its squared increments uniformly over steps by construction ($\rho_1 \to 1$ in S2xF4's reading); a GAE value head bootstraps along the trajectory and smooths value change over flat steps; neither sees which alternatives would have changed the outcome, which only coupled replay certifies; so credit mass lands on flat steps in proportion to their count unless the critic's magnitude carries decisiveness. Consequences per outcome written above; the recipe consequence is cr… |
| G5 | durability; lab-adjacent | Durable: $\mu$ and $\kappa$ apply to any step critic on any deterministic sandbox; the ALFWorld numbers are one environment's at one policy size. Lab-contested lane: the solo position is the measurement; the recipe comparison needs a lab (themes.yaml L2 positioning_default). |
| G6 | ownership, density, race window; position clause | Density: S2xF4's four and S2xF11's two arXiv API queries (2026-11-29) found the shared-state credit sub-lane dense (37 in window, 14 on target) and zero occupants for a whiteness test (0 of 80) or a spectral reading (0 of 100); owed at the kill search in the role words (routine turns, decision density, no-op steps, irrelevant steps, within-action noise, variance gate, value difference, credit magnitude, calibration of advantages, counterfactual branching, twin) with the TWICE / Luck Is Not Skill / OSCC martingale-decomposition papers opened (taste.md 2026-10-29). Owners: LVRL's authors (valid… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-10 | Misplaced credit: the share of a step critic's credit mass on steps certified flat by same-noise replay, against the ex… | Steps 1-2: about 32 GPU-h (20 shared with candidate C-W48-31499-1), about $100, 6 days; dead if $\mu < 0.3$ and $\kappa \ge 2$ for both classes; dead as a measurement if the flat set is under 20% of steps or $\mu$ is unstable across batche… | killed | — |

Also under this claim (no scorecard yet): import:2026-W48-S2xF4 (about 25 GPU-h, about $75, 5 d: the lag-1 autocorrelation $\rho_1$ of a critic's own value increments as a replay-free grade — a Doob ma…; import:2026-W48-S2xF11 (about 20 GPU-h, about $60, 6 d: the Markov state model of GiGPO's state-signature chain — implied-timescale plateau $\tau^\ast$, metast…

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): C-W48-10 and the two L2 imports lifted into the placement claim; split from the operator's grouping with C-W48-09 (two objects); concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-08.md): killed — gate Gate 2B (expected result equals the field's stated knowledge: flat-step base rate, critic firing on flat steps, and the gate as locator are all in print); Gate 0 (the certified-flat set under realisti; Each part of the headline is published. (i) Most steps are flat: Signal Dilution sec. 3.1 ('most turns offer actio…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-10 killed: W48 concept-level kill search of CL-W48-08: probe verdict killed. killed with the claim: its headline number is implied by LVRL's own counts for every kappa < 2.1 and its kill needs kappa > 3.2; its certified-flat set under TWICE's measured coupling is settled tails plus bit-identical continuations (coverage [1-2V(1-V)(1-rho)]^{KJ} < 1e-6 at V = 0.5, rho = 0.57); the anchored-critic arm holds by…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-08`, version 3)
- probe `C-W48-10`: `data/candidates/2026-W48.jsonl`
