# Secrecy does not seal a judge, a different kind of judge does: a hidden-pool visual judge accepts the same look-alike exploit the in-loop visual judge accepted, and only the simulator's own outcome bit rolls it back.

`CL-W48-07` · lane **L1** · status **open** · rank 6 · position both · refreshed 2026-11-29

## Status

Open claim. Nothing under it has survived a kill search yet. Failing gate: none at concept level; Gate 6 open until the kill search. Next action: see First steps.

## The claim

- **Headline:** Secrecy does not seal a judge, a different kind of judge does: a hidden-pool visual judge accepts the same look-alike exploit the in-loop visual judge accepted, and only the simulator's own outcome bit rolls it back.
- **Current belief (the field's):** 2611.33794 (card, full text) sec. 3.1 defines the seal by data: the sealed judge applies $S$ on a pool 'whose data, parameters and schedule the improver cannot see'; App. F.2 reads the off-the-shelf judges as noise: 'A sealed judge this noisy would add its own error to every acceptance.'; sec. 6 plans the hardware loop as 'a simulator as the in-loop judge and the physical platform as the out-of-loop evaluator'; App. B.3-B.4: the loop's classifier accepts 33% and RoboReward-8B 42% of the 196 look-alike failures of the exploit candidate, and the frozen pre-loop classifier scores two of them 0.96 and 0.95. 2607.24300 SEAL (card neighbour, abstract): acceptance only through 'a fixed harness-side audit it cannot author or inspect'. RoboReward 2601.00675 (abstract): 'the best of 22 general robot reward models differs from human-verified progress labels by 0.67 points on a five-point scale on average'.
- **If true:** 'Sealed' is redefined as error-model independence, measured by the drift $B_g$ on a labelled slice beside secrecy; a hardware loop needs the physical outcome bit, and a VLM pre-filter buys $1 / Y_J^2$ more trials and no validity; judge builders report the Youden index as a sequential-test budget multiplier and the look-alike false-positive rate.
- **If false:** If more than 10% of an off-the-shelf judge's decided calls have the wrong sign on honest generations: VLM judges are noise beyond attenuation, the card's sentence stands and the attenuation budget rule is dead for them. If the exploit-generation drift is inside its interval of zero or the hidden-pool classifier rejects the 65-of-196 candidate: secrecy seals after all — the card's definition is certified on its own records.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's App. F.2 ('A sealed judge this noisy would add its own error to every acceptance.'), sec. 6 (the hardware loop with the platform as the out-of-loop evaluator), App. B.4 (RoboReward-8B accepts 42% of the 196 look-alike failures against the classifier's 33%); RoboReward 2601.00675 (card neighbour): 'the best of 22 general robot reward models differs from human-verified progress labels by 0.67 points on a five-point scale on average'. Who pays: anyone building a self-improvement loop on hardware with a learned out-of-loop judge; the VLM-judge and reward-model builders whose judges would be the seal.
- **Impact ceiling:** **floor**: A $0 table on the released records: per-judge $Y_J$, $B_g$ per generation, mismatch types; a footnote the card's v2 and RoboReward cite. Judgment 0.5.; **middle**: 'Sealed' is reported as a measured $B_g$ on a labelled slice beside secrecy in sealed-loop papers, and VLM-judge papers report the Youden index as a sequential-test budget multiplier. Requires the expected result and one adopter. Judgment 0.25.; **ceiling**: Hardware self-improvement loops standardise on a physical outcome bit as the only sealed judge, with VLM pre-filters budgeted by $1 / Y_J^2$, and error-model independence becomes the acceptance criterion for any out-of-loop judge. Judgment 0.1.
- **Relevance:** Narasimhan route: indirect (LLM judges of agents have the same structure: sealed by data, not by kind). HAL / evaluators: direct for judge validation. L5: direct in one clause: the predicate is sealed against visual exploits and not against physics exploits, the lane's CL-W47-08 lesson ('a second checker calibrated on one actor's states is blind to another actor's exploits') one level up. Systems route: zero. Industry: robot-learning teams planning hardware loops. Jacob's edge: the attenuation identity is a two-line derivation; GPU numerics zero.
- **Kill probe:** Steps 0-1 at $0, 4 days if the per-episode judge scores are released; else step 1b at 15-21 GPU-h, $40, 6 days; dead if wrong-sign calls exceed 10% of decided calls on honest generations, or the exploit-generation drift is inside its interval of zero, or the hidden-pool classifier rejects the exploit candidate.
- **Density and ownership:** Not searched this session beyond one arXiv API query (abs: sealed / held-out judge / hidden judge / out-of-loop / noisy judge / imperfect verifier AND self-improvement / self-evolving / policy improvement AND robot / embodied / VLA / manipulation: 1 hit, the card, 2026-11-29; the query is narrow and the kill search must run the LLM reward-model vocabulary: proxy reward, gold reward model, overoptimisation, judge bias, verifier blind spot, prediction-powered inference, misclassification correction, Youden). From the card and the lane's kill records: the card owns the decomposition $E_g + T_g$, the secrecy definition and the 38-generation judge comparison; 2607.24300 owns 'self-authored verification is unreliable' with a secret audit as the fix; RoboReward owns the judge-accuracy floor; CL-W47-08's record (2026-11-22) established at the checker level that a second scorer calibrated on one…
- **Why now:** The card's release (2026-11-25) with 38 judge-scored generations beside a predicate; its hardware plan announced for future work; RoboReward (2026-01) and the Qwen3-VL judges as the stand-ins a hardware loop would reach for.
- **Register, and what it is not:** Measurement: a ruler on the card's released records with a definition consequence (what counts as sealed) and a budget rule. It is not a new judge, not a new test, not a claim that VLM judges are useless, and not the card's loop on another benchmark.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (Qwen2.5-VL-7B TPR 0.82, FPR 0.24, Youden 0.585, App. F.2; 27 of 38 and 35 of 38 agreements; 33% and 42% of 196 look-alikes accepted; frozen scores 0.96 / 0.95). Conditioning set: the rates are properties of (judge, policy, pool) and $B_g$ of the policy pair; the predicate's $B_g$ is zero on its own pool by definition, so the claim is about every judge that is not the predicate; the judge's temperature fixed at the card's setting. Judge and verifier distinguished (the predicate is the verifier). Flag: 'released per-episode judge scores' is a step-0 layou… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: $0 and four days if the scores are released, else 21 GPU-h; kills written on three clauses; both outcomes informative (a redefinition of sealed, or a certification of the card's definition on its own records). |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route B (ruler): 'sealed' made measurable as $B_g$ on a labelled slice, with a budget rule $N_J = N / Y_J^2$. Surprise three ways: expected — at least 8 of the best judge's 11 mismatches are undecided-where-decided, and $B_g$ for RoboReward-8B and the classifier has the same sign on the exploit generations (judgment 0.5 / 0.7); field assumes — secrecy seals and VLM error is noise; belief-changing — wrong-sign calls dominate honest generations (noise, 0.3) or the hidden-pool classifier rejects the exploit (0.2). Flag for the kill search: the shared-blind-spot reading is stated for LLM reward m… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: hardware self-improvement loop builders, VLM-judge and reward-model builders (RoboReward), sealed-loop papers (the card, SEAL), L5's audit column. Proper-shaped; golden only if 'sealed by kind' becomes the acceptance criterion across embodied and software loops. |
| G4 | mechanism and consequence | Mechanism: with policy-independent error rates the judged paired mean is $\mathbb{E}[\tilde d_i] = Y_J\,\Delta_g$ (sign kept, gain shrunk, pairs grow by $1 / Y_J^2$); with policy-dependent rates the extra term $B_g = [\mathrm{TPR}_J(\pi_{g+1}) - \mathrm{TPR}_J(\pi_g)]\,S_{g+1} + [\mathrm{FPR}_J(\pi_{g+1}) - \mathrm{FPR}_J(\pi_g)]\,(1 - S_{g+1})$ is the candidate moving into the judge's blind region; a visual judge of any training sees a final frame near the goal as success, so every visual judge shares the look-alike blind spot and hiding its data changes nothing. Consequences per outcome wri… |
| G5 | durability; lab-adjacent | Durable: the attenuation/drift split applies to any judge against any predicate; the numbers are one loop's. Lab-adjacent. |
| G6 | ownership, density, race window; position clause | Density: one narrow arXiv API query at mutate (1 hit, the card); owed at the kill search in the LLM reward-model vocabulary (proxy reward, gold reward model, overoptimisation, judge bias, verifier blind spot, prediction-powered inference, misclassification correction, Youden) and the embodied words (sealed, held-out judge, hidden judge, out-of-loop, imperfect verifier, success classifier). Owners: the card's authors (classifier, episodes, VLM scores), the RoboReward group. Why now: the first corpus with a judge's error readable per policy per generation against a predicate (2026-11-25). Race:… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-14 | Sealed by kind, not by secrecy: a hidden-pool judge of the loop's own modality keeps the look-alike exploit, and its ho… | Steps 0-1 at $0, 4 days if the per-episode judge scores are released; else step 1b at 15-21 GPU-h, $40, 6 days; dead if wrong-sign calls exceed 10% of decided calls on honest generations, or the exploit-generation drift is inside its inter… | proposed | — |

## Kill search

Not run yet. Kill searches run automatically on the top probes, claim by claim (config/generation.yaml); `/kill <probe>` runs one by hand.

## Red team

Not run. A red team (three personas, fetched evidence; `/redteam <probe>`) runs only on a probe that survived its kill search; nothing is called proper before it.

## First steps if pursued

1. Wait for the automatic kill search on **C-W48-14** (Sunday run), or run `/kill C-W48-14` in a session.
2. If it survives: `/redteam C-W48-14`, then the probe as pre-registered — Steps 0-1 at $0, 4 days if the per-episode judge scores are released; else step 1b at 15-21 GPU-h, $40, 6 days; dead if wrong-sign calls exceed 10% of decided calls on honest generations, or the exploit-generation drift is inside its interval of zero, or the hidden-pool classifier rejects the exploit candidate.
3. Write results into the records and this Log; status moves only on evidence.

## Decisions for Jacob

- None pending; the machine runs the next kill search on its own. Mark `jacob-dropped` here if the headline is not worth a week of yours.

## Jacob

<!-- Yours. Preserved verbatim on every refresh. Write marks here: `promote`, `jacob-dropped`, `park: <reason>`,
     a question, a correction. The operator applies marks to the records and answers questions in the Log. -->

- status mark: (none)
- notes:

## Log

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): card 2611.33794's judge error split into attenuation and drift, with its unrun hidden-pool-classifier cell as the test; concept-level kill search scheduled this run
- 2026-11-29 — claim open: W48 run: concept-level kill search owed (the week's budget of 12 went to the ten higher-ranked new claims and two owed thoughts); re-ranked below every kill-searched claim per checklist 2026-11-15 until it runs; no probe is designed before it (rule 17)
- 2026-11-29 — claim open: W48 re-rank after the kill searches: rank -> 6 (open claims only; kill-searched claims above the four W48 claims owing their search, checklist 2026-11-15)

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-07`, version 4)
- probe `C-W48-14`: `data/candidates/2026-W48.jsonl`
