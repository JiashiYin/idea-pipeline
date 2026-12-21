# In paired with/without-memory rollouts of a sampled search agent the per-pair harm label is the agent's own answer instability, not the memory's content: a content-free instruction under the same-seed protocol turns at least 4% of correct answers wrong, at or above the always-insert harm rate.

`CL-W51-08` · lane **L4** · status **killed** · rank 15 · position solo · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 0 (premise: the card's 'same random state' pairing is common random numbers — vLLM draws the exponential noise and transformers calls torch.multinomial on the global stream before the prompt is consulted — so two prompts under one seed emit identical tokens until a distribution shift crosses the shared draw; the claim's napkin is independent-draw arithmetic on a coupled design), with Gate 2B (the seed's own Table 1 bounds the content-free same-seed flip at about 1.5%, below the always-insert 3.6% and 6.1%; the coupled-generation literature owns the mechanism: 2502.01754, 2611.10809, 2612.00629, 2609.16617). Next action: see First steps.

## The claim

- **Headline:** In paired with/without-memory rollouts of a sampled search agent the per-pair harm label is the agent's own answer instability, not the memory's content: a content-free instruction under the same-seed protocol turns at least 4% of correct answers wrong, at or above the always-insert harm rate.
- **Current belief (the field's):** The card paper: 'No-memory controls (Search-R1, Strong Prompt) have 0.0% coverage and no intervention risk.' (Table 2 caption) and 'we initialize both runs with the same random state ... so the presence of card $m$ is the only difference between the two runs' (sec. 3.2); its harm head is 'the risk of harm from adding the card' (README, fetched 2026-12-20). The gating line reads per-pair differences as the memory's: MemCredit 2611.15600 (abstract fetched 2026-12-20) 'estimates the state-, reference-context-, and policy-conditional marginal contribution of individual memories through controlled counterfactual interventions'; ExpGuard 2611.32085 (abstract fetched) 'matched counterfactual replays of each original experience and its minimally neutralized counterpart ... deriving separate risk labels from differences'; FGSE 2611.14326 'reducing harmful committed updates to 3.6%' (as quoted in the CL-W46-04 thread). The other side, at suite level and in other communities: WikiTrace 2611.14320 App. C reports memory Regression as excess over a no-memory rerun floor (9.7% suite floor against 6.5% Insights Only, W46 kill record); 2611.19359 (abstract fetched 2026-12-20) '19% of tasks flipping between two identical no-memory runs' with an A/A calibration on a coding-agent reminder; 2611.39847 (abstract fetched) 'at least half of the accepted single-step gains fall within this evaluation noise'; 2611.21614 (abstract fetched) an unrelated sentence 'raised resolution by 7.2 pp'; 2512.21326 (abstract fetched) 'paired prediction noise typically exceeds paired data noise'. No fetched text puts a floor under a per-pair harm label used to train a gate, or compares such a gate's reported harm rate with the agent's own flip rate.
- **If true:** see candidate record
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-08's killing_experiment.kills_if; expected result on record: Judgment 0.6: at $T = 0.7$, $\phi_0$ in 15-40% and $\phi^{\mathrm{same}}_{\mathrm{SP}}$ in 8-30% with a seed coupling ratio under 1.3 (the shared random state is lost at the first token the instruction changes), so both floors sit far above the 3.6% and 6.1% with-card rates, which then implies the paper's decoding is cooler than Search-R1's default or its pairing couples more than the text says; at $T = 0$ the content-free insertion still flips 4-12% of correct answers (prompt-sensitivity regist

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card paper's 'no intervention risk' definition for its no-memory controls and its unreported no-card flip rate (Table 2 caption; sec. 3.2; Table 19); FGSE's 3.6% harmful-update rate and TrackRL's per-skill counterfactual lifecycle (CL-W46-04 thread); the three A/A-style measurements in other communities (2611.19359, 2611.39847, 2611.21614). Who pays: builders of memory admission and selection gates trained on paired labels (T2-Cache, MemCredit, CMI, ExpGuard, SACD; at least five in seven months), evaluators who report a memory-induced degradation or harm rate, and product teams with a 'harm' column on a memory dashboard; the authors themselves, whose three no-card runs answer step 3 in an afternoon.
- **Impact ceiling:** **floor**: A floor table for Search-R1-3B at three temperatures (seed re-roll, content-free insertion same-seed and cross-seed, serving-stack rerun) with the coupling ratio and the napkin identity, cited by the card paper's next version and by the next paired-label gate. Requires step 1. Judgment 0.5.; **middle**: Paired-label gating papers report an A/A floor row and benchmark against the card-free fragility gate; the harm label is redefined as a cross-seed excess; T2-Cache's harm head is shown (step 2 here or step 3 by the authors) to track query fragility. Requires steps 1-2 with $\phi^{\mathrm{same}}_{\mathrm{SP}} \ge 4\%$ and $\sigma_{\mathrm{card}} < 0.25$. Judgment 0.3.; **ceiling**: 'Memory harm' across the lane (admission gates, lifecycle managers, degradation papers) is reported as excess over the agent's flip floor as a standard, the way WikiTrace already does at suite level, and the gating community's harm numbers are re-read; a second agent family (a coding agent with a released multi-seed archive) replicates the floor-above-harm pattern. Requires the middle plus one mo…
- **Relevance:** L4 direct: the lane sentence's 'self-written memory ... measured for what they cost' and 'whether they can be learned' (the harm head learns the query, not the memory). L1 direct through the reliability register: an A/A calibration of a reported metric, seed noise as a floor, pass@k. L2 only as the paired-rollout variance mechanism (2609.24144's shared noise schedule is the training-side version; not pursued). L3 and L5 zero, though L5's replay rulers use the same CRN logic. Routes: Narasimhan (self-evolving memory; a measurement with a protocol consequence); evaluators and HAL (a floor column). Industry: direct for teams shipping memory with a harm or regression metric. Jacob's edge: the Beta and mixture identity for $\phi_0$, the coupling arithmetic of a shared random stream under a changed prompt, and the permutation null are napkin work; no background beyond conditional probability.
- **Kill probe:** About 55 GPU-h, under $200, 7 days (step 1: 30 GPU-h, 4 days; step 2: 25 GPU-h, 3 days). Dead if at $T = 0.7$ both $\phi^{\mathrm{same}}_{\mathrm{SP}}$ and $\phi_0$ are under 1.5%; parked as a protocol mismatch if the greedy same-prompt rerun floor exceeds 6.1%; the card clause dead if $\sigma_{\mathrm{card}} \ge 0.5$.
- **Density and ownership:** arXiv API 2026-12-20 (eight agents sharing one limit; five 429s across the wave): Q0 id_list of 11 known occupants returned. Q1 concurrent twin (memory / experience reuse / procedural AND agent AND harmful / harm / degradation / correct-to-wrong AND with-and-without / paired / counterfactual / intervention): 223 hits, generic; on target in the newest 45 by reading: the card, 2611.19359, 2611.32085 ExpGuard, 2611.22113 RegimeCouncil, 2612.15898 SACD, 2612.01258 MOV-Evol, 2611.16378, 2611.14320. Q3 noise-floor community words (run-to-run / A/A / seed-to-seed / across seeds / rerun / noise floor / identical runs AND memory / experience / skill library / playbook AND agent): 105 hits; on target 6 of 50: 2611.19359 (19% no-memory flips, A/A calibration, coding-agent reminder), 2611.39847 (unchanged-system answer flips as the regression floor, conversational memory), 2611.21614 (placebo sente…
- **Why now:** T2-Cache's release (2026-12-15) with the harm rate as its headline, 'no intervention risk' as its control definition and a reproducible public agent; the three A/A-style memory measurements of 2026-08 to 2026-11 in neighbouring communities, none at the label layer; infer.py's default decoding read 2026-12-20.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-08 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-08 | The harm label of a paired-rollout memory gate is the agent's own flip floor: a content-free insertion under the same s… | About 55 GPU-h, under $200, 7 days (step 1: 30 GPU-h, 4 days; step 2: 25 GPU-h, 3 days). Dead if at $T = 0.7$ both $\phi^{\mathrm{same}}_{\mathrm{SP}}$ and $\phi_0$ are under 1.5%; parked as a protocol mismatch if the greedy same-prompt re… | killed | killed |

## Kill search

### Concept level (CL-W51-08) — killed (2026-12-20)

### C-W51-08 — killed (2026-12-20)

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

- 2026-12-20 — claim open: W51 claims stage (bottom-up): born from C-W51-08; rank 15 (after the five open claims of W45-W46); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-08.md): killed; gate: Gate 0 (premise: the card's 'same random state' pairing is common random numbers — vLLM draws the exponential noise and transformers calls torch.multinomial on the global stream before the prompt is consulted — so two prompts under one seed emit identical tokens until a distribution shift crosses the shared dra…
- 2026-12-20 — C-W51-08 killed: W51 kill search of CL-W51-08 (data/reports/2026-W51-kill-CL-W51-08.md): killed; Gate 0 (premise: the card's 'same random state' pairing is common random numbers — vLLM draws the exponential noise and transformers calls torch.multinomial on the global stream before the prompt is consulted — so two prompts under one seed emit identical tokens until a distribution shift crosses the shared draw; the…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-08`, version 2)
- probe `C-W51-08`: `data/candidates/2026-W51.jsonl`
