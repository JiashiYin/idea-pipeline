# A sealed self-improvement gate that tests each update against its parent and rolls back the undecided throws away every gain below its minimum detectable effect; certifying the deployed policy against the last certified one while training forward keeps the same certificate and recovers the gain.

`CL-W48-06` · lane **L1** · status **killed** · rank None · position both · refreshed 2026-11-29

## Status

Killed — see the kill section. Failing gate: Gate 2B (both halves of the headline are the nearest community's stated position); Gate 6 (rule B is AlphaGo Zero's evaluator, 2017; the comparator policies are named in 2609.13714 and built as a moving incumbent in 2610.01751); Gate 1 at step 0 (the 'loop built to improve' records are not in the release). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** A sealed self-improvement gate that tests each update against its parent and rolls back the undecided throws away every gain below its minimum detectable effect; certifying the deployed policy against the last certified one while training forward keeps the same certificate and recovers the gain.
- **Current belief (the field's):** 2611.33794 (card, full text) App. F.2: 'The undecided candidates are those whose gain is close to zero, and a moderately larger budget would not have decided them.'; sec. 5.4: the 21 later-generation candidates of the loop built to improve, 'gaining $-0.004$ to $+0.017$ PDMS, were all left undecided and rolled back', with the sealed decider ending at 0.674 PDMS against 0.689 for the true-score in-loop decider from a 0.638 start. PACE 2606.08106 (abstract, fetched 2026-11-29): 'Each candidate is compared to the incumbent on identical instances and committed only when a testing-by-betting e-process accumulates decisive evidence'. SEA 2607.00871 (abstract): 'admits each modification only through an anytime-valid gate that emits an auditable certificate against a fixed error budget'. 2610.04756 (abstract): the system 'stops at round 4 rather than the full budget of 40' at comparable unseen-test accuracy.
- **If true:** 'Roll back undecided' is a documented stall mode of certified self-improvement; the certificate belongs to the deployed policy, not the training step; the three per-step gate designs (SEA, PACE, the card's SealedLoop) change their rule, and a sealed-loop paper reports the gate's power $p(\delta, N)$ at the loop's step size; hardware loops stop burning robot time on undecided generations.
- **If false:** If the 21 undecided steps' pooled mean is not positive, or rule B beats rule A by under 0.005 PDMS: the imitation improver saturates by generation 3 on NAVSIM, the per-step rule is free, and the card's 0.674-against-0.689 difference is the transfer gap of the in-loop decider's acceptances — a reassuring datum for the certificate line and a saturation datum for the card's 56-loop survey.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's sec. 5.4 and App. F.2 (21 of 21 later candidates undecided and rolled back; 'a moderately larger budget would not have decided them'), its sec. 6 hardware plan where every pair costs robot minutes; PACE's abstract ('the weak point is the acceptor'); SEA's fixed error budget per modification. Who pays: every self-improvement loop that adopts a sealed or anytime-valid gate (the card's survey population of 56 embodied loops; the SEA / PACE / EvoSteer line for software agents), hardware loops most, where a stalled generation burns robot time.
- **Impact ceiling:** **floor**: A $0 note on the records plus one rerun table: the stall quantified on one loop with the resolution curve at its step size; cited by the card's v2 and the PACE line. Requires steps 0-1. Judgment 0.5.; **middle**: Lineage-anchored certification (deploy the certified policy, train forward) becomes the acceptance rule in the SealedLoop package and in one software-agent gate; sealed-loop papers report $p(\delta, N)$ at their step size. Requires the expected outcome and one maintainer. Judgment 0.25.; **ceiling**: 'Certify the deployed policy, not the training step' becomes the stated rule of certified self-improvement across embodied and software agents, with step size against gate resolution as the quantity a loop paper must report. Requires adoption by two lines and a hardware loop that shows the stall in robot-hours. Judgment 0.1.
- **Relevance:** Narasimhan route (self-evolving agents): direct, the same acceptor question for software agents (PACE, SEA, EvoSteer). HAL / evaluators: indirect (anytime-valid comparison budgets). Systems route: zero. Industry: direct for any continual self-improvement with a holdout gate. Jacob's edge: the resolution identity, the error-budget arithmetic and the SPC import are napkin-checkable; GPU numerics zero. L5: zero beyond the sealed truth being a simulator score.
- **Kill probe:** Step 0 at $0, 1 day, on the released records (dead if the 21 undecided steps' pooled mean is not positive); step 1 at 40-60 GPU-h, $150, 9 days (dead if rule B beats rule A by under 0.005 PDMS in 2 of 3 seeds or drifts unreset).
- **Density and ownership:** Not searched this session beyond one arXiv API query (abs: anytime-valid / confidence sequence / sequential test AND self-improvement / self-improving / self-evolving / self-training; 7 hits, 2026-11-29). Per-step gates in print: SEA 2607.00871 (2026-07-01), PACE 2606.08106 (2026-06-06; candidate against incumbent, betting e-process, 'about 18% lower evaluation cost' on prompt-level edits whose steps are large), EvoSteer 2609.38661 (2026-09-29; a skill 'promoted only if paired evidence passes a sequential test under a shared nominal testing budget'), and the card. The free-lineage-plus-output-selection design: 2610.04756 (2026-10-03; anytime-valid restart detector and change-point output choice on LLM artifacts, no certificate on the output). None measures the gate's power at the loop's step size or compares the two designs on a sealed truth. Owners: the card's authors (the loop built t…
- **Why now:** The card's release (2026-11-25): per-generation sealed truth beside every decision, 21 of 21 later steps rolled back, 0.674 against 0.689, the power simulator public; three per-step gates in print since June 2026 and one lineage design since October, never compared.
- **Register, and what it is not:** Measurement with a recipe consequence (which acceptance rule a certified loop uses and what it reports). It is not a new test (the betting confidence sequence is the card's, unchanged), not a new improver, not a claim that sealed judges are wrong, and not the card's method on another benchmark.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched from the card (21 of 21 later candidates undecided at $-0.004$ to $+0.017$ PDMS; 0.638 start, 0.674 sealed, 0.649 critic, 0.689 true-in-loop; about 0.03 success-rate resolution at $N = 1{,}000$ pairs, Table 5; 16,685 Boston frames in 280 logs; Corollary A.1 $\Pr(W \ge 1) \le \alpha K$). Conditioning set: $\Delta_g$ random given the improver's frame draw and seed; the test's pairs random given pool order; the stall is the ratio of the improver's step size (a property of the improver) to the gate's resolution (a property of the protocol), not a property of… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: step 0 at $0 on released records kills before any training; step 1 at 40-60 GPU-h, under one GPU-week; kills written; both outcomes informative (a stall mode with a power curve, or a saturation datum). Flag: three of the nine days rebuild the loop because run scripts are not released as of 2026-11-29. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A pressure (the card's own 21-of-21 and its App. F.2 reading; PACE's 'the weak point is the acceptor'; SEA's fixed error budget per modification) — three per-step gates in print since June 2026 and one lineage design, never compared on a sealed truth. Surprise three ways: expected — $\bar\delta \ge +0.005$ and rule B ends $\ge 0.01$ PDMS above rule A in 2 of 3 seeds (judgment 0.55 / 0.45); field assumes — undecided means near zero and a larger budget would not decide them; belief-changing — the improver saturates (0.4; 2610.04756's round-4 saturation in another domain is the data point… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | Community-wide in shape: every self-improvement loop adopting a sealed or anytime-valid gate (the card's 56-loop survey population; the SEA/PACE/EvoSteer line for software agents; hardware loops most). Golden if two lines change their acceptance rule; proper on one. |
| G4 | mechanism and consequence | Mechanism: the per-step rule's expected certified progress per generation is $\delta\,p(\delta, N)$, which goes to zero below the resolution $\delta_{\min}$ while the generation still costs $N$ pairs; under the lineage rule undecided steps compose in the policy until their sum clears $\delta_{\min}$; a certificate valid over $K$ generations at $\alpha / K$ raises $\delta_{\min}$ by about $\sqrt{\log(2K/\alpha) / \log(2/\alpha)}$, so the stall worsens as loops lengthen. Consequences per outcome written above. |
| G5 | durability; lab-adjacent | Durable: a rule for any certified loop; the NAVSIM numbers are one loop's. Lab-adjacent (the card's authors are a measurement group; frontier labs do not publish their acceptance rules). |
| G6 | ownership, density, race window; position clause | Density: one arXiv API query at mutate (anytime-valid / confidence sequence / sequential test AND self-improvement words: 7 hits; SEA, PACE, EvoSteer, 2610.04756, the card). Owed at the kill search in the role words (acceptor, commit gate, incumbent, e-process, optional stopping, minimum detectable effect, alpha spending, restart detector, change point, rollback-to-peak, self-evolving, sealed evaluation, continual learning gate) and the SPC words (CUSUM, Shewhart, drift detection). Owners: the card's authors (loop, records, package); 2606.21090's rollback-to-peak replayed by the card only und… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-13 | Certify the deployed policy, not the training step: per-generation sealed acceptance stalls a loop that improves below… | Step 0 at $0, 1 day, on the released records (dead if the 21 undecided steps' pooled mean is not positive); step 1 at 40-60 GPU-h, $150, 9 days (dead if rule B beats rule A by under 0.005 PDMS in 2 of 3 seeds or drifts unreset). | killed | — |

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): card 2611.33794's undecided-rollback rule read as a Shewhart chart against a lineage CUSUM, on its released records and a rebuilt NAVSIM loop; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-06.md): killed — gate Gate 2B (both halves of the headline are the nearest community's stated position); Gate 6 (rule B is AlphaGo Zero's evaluator, 2017; the comparator policies are named in 2609.13714 and built as a movi; The stall half of the claim is the nearest community's named hypothesis and two gate papers' own limitation text:…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-13 killed: W48 concept-level kill search of CL-W48-06: probe verdict killed. step 0 undefined: the released records (generations.csv, 174 rows) hold the 60 driving generations of the self-training variants (every sealed gain negative) and not the 32-candidate loop built to improve; the 21 undecided candidates also do not share one incumbent (they 'build on an accepted policy', up to 11 of them). Step 2 was…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-06`, version 3)
- probe `C-W48-13`: `data/candidates/2026-W48.jsonl`
