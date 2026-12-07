# LLM-written solvers fail by orders of magnitude, not by subtle wrongness: a one-decade sanity band and a scaling test written from the specification catch at least nine in ten of the programs a reference-free proof refutes, and the executing adversarial reviewer catches fewer.

`CL-W48-14` · lane **L5** · status **killed** · rank None · position solo · refreshed 2026-12-06

## Status

Killed — see the kill section. Failing gate: Gate 1 (pre-registered kill fired at $0 on CodePDE Table 3: subtle share 23/27 = 0.85 against the 0.20 line); Gate 0 (premise sentence 'no fetched source states gross or subtle' false; cut written for a scalar, population a property of the task); Gate 2B (six asserters of 'silent/plausible' failure in print; belief-changing column is the field's table); Gate 4 (if_true band gate shipped as PDEAgent-Bench alpha_acc=10 and CodePDE's prompt heuristic; mechanism contradicted by FEM-Bench v2 VF-02); Gate 6 (gate ladder with per-gate catch counts 2603.25780; static-vs-executing judge on planted corruptions 2611.21964; self-check failure taxonomy 2611.21176; sound reference-free battery with detection limits 2607.16646). Grade on paper: killed at the concept-level kill search. Next action: see First steps.

## The claim

- **Headline:** LLM-written solvers fail by orders of magnitude, not by subtle wrongness: a one-decade sanity band and a scaling test written from the specification catch at least nine in ten of the programs a reference-free proof refutes, and the executing adversarial reviewer catches fewer.
- **Current belief (the field's):** Card 2611.31211 (full text) sec. 5: convergence 'did not separate correct solvers from wrong ones, whereas the certificate did' and 'an order-of-magnitude check would miss four of the five bugs above', both on one problem with hand-planted bugs; secs. 5 and 7: three programs are 'too few to estimate a rate'. AIOA 2611.13143 (CL-W43-J05 kill record): 'a numeric check on fixed systems is necessary but not sufficient, and an adversarial reviewer that had to execute its counterexample caught most kernel defects' (51 against the numeric gate's 2). PDEViBench 2611.12308 (abstract, fetched 2026-11-29): 'Scientific coding benchmarks should check how each answer was computed as well as whether it matches.' 2605.09360: 39-40% of generated cases 'run and converge while solving the wrong physics'. No fetched source states whether LLM solver failures are gross or subtle, or ranks the gates against a proof.
- **If true:** Benchmark owners of LLM-solver tasks (CodePDE, PDEViBench) and agent-built-simulator pipelines get a two-line reference-free gate ($G_1$ and $G_4$) nearly as good as a proof on agent code; AIOA's executing-reviewer recommendation is shown to be the expensive way to the same verdicts; the certificate's value on LLM-written code is the residual tenth and the hand-planted bug class; 'gate catch rate against a proof' becomes how verifiers for agent-written scientific code are reported.
- **If false:** If subtle wrong programs are a fifth or more of the wrong ones, or $G_1 + G_4$ catch under three in four: every benchmark that grades LLM solvers by convergence, self-consistency or a reviewer is blind to a fifth of failures and only a certificate or a reference sees them — which makes the card's instrument, not the reviewer, the gate of record for L6; the kill result is the one that makes the proof the gate of record.

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card (sec. 5 and 7: three programs 'too few to estimate a rate'); AIOA's Discussion in the J05 kill record (the reviewer caught 51, the numeric gate 2, with no proof-grade ground truth); PDEViBench's abstract (benchmarks should check how an answer was computed); 2605.09360's structural rate; the W47 digest's L6 draft ('which verifiers catch the drift', 'executing adversarial reviewer', 'shortcut solution' as hints). Who pays: owners of LLM-solver benchmarks (CodePDE, PDEViBench), the agent-built-simulator pipelines choosing an audit, and the lane's own L6 verifier choice.
- **Impact ceiling:** **floor**: A confusion matrix of six gates against a proof on 60 programs, with the gross/subtle split and the converge-and-wrong share per protocol cell; cited by the card's author and by the gate papers. Requires steps 0-4. Judgment 0.5.; **middle**: One LLM-solver benchmark adopts the two cheap reference-free gates or the certificate as a column; the L6 lane's verifier recommendation is set by the matrix rather than by the loudest gate paper. Requires a clear ordering and a maintainer. Judgment 0.25.; **ceiling**: 'Gate catch rate against a proof' becomes the way verifiers for agent-written scientific code are reported, replacing per-gate anecdotes (51 catches, one in ten shortcuts). Requires two communities to adopt. Judgment 0.08.
- **Relevance:** Robotics and learning faculty route: indirect (L6's verifier choice; no simulator in the probe). Systems route: zero. Engine builders: audience for the ladder (the Newton bitwise protocol sits at the reference end of it). Industry: groups running agent loops on scientific code (the J05 kill: the owners run them weekly). Jacob's edge: moderate — the metamorphic relations and the spec estimate are physics; the rest is protocol design; GPU zero.
- **Kill probe:** Steps 0-4: 0 GPU-h, about $400, 8 days; dead if subtle wrong programs are a fifth or more of the wrong ones or $G_1 + G_4$ catch under three in four; dead at step 1 without ten runnable programs.
- **Density and ownership:** Not searched this session. From the card and the kill reports: the card's author owns the certificate, the problem, the checker and the three-program case study, and his 'too few to estimate a rate' sentence makes a larger population on his problem his natural next version (Gate 6 risk, stated plainly; what he does not name is the gate comparison or the gross/subtle split); AIOA (2611.13143) owns the executing reviewer and its 51-versus-2 number on reference-matched kernels; PDEViBench (2611.12308) owns trace-and-rerun on manufactured solutions, reference-graded, and its abstract's recommendation; 2605.09360 owns the structural read and its 39-40%; Kaizen (2607.04058, J05 record) owns metamorphic testing of LLM-translated HPC code; KernelBench-Verified (2607.16241, J05 record) owns the hidden-input correction on ML kernels. Nobody in the fetched set scores the gates against a proof or s…
- **Why now:** The proof-grade ground truth (2026-11-23) and the five gates (2026-07 to 2026-11) are all released; none has been scored against the others.
- **Register, and what it is not:** Measurement: a ruler on the gates themselves, with a recipe consequence (which two-line gate to run before an expensive one). It is not the card's certificate on a new benchmark (the benchmark is the card's own; the object graded is the gates), not a rate paper (the rate is a by-product per protocol cell), and not a new verifier.

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | Pass on paper: premise numbers fetched (AIOA 51 against 2; PDEViBench one pass in ten of 1,450 runs a shortcut; 2605.09360 39-40%; the card's two LLM failures a NaN and a claim $1.5 \times 10^{6}$ times too small, its planted bugs 0.2%, 4.2x, 1.5x, 6.3x off; $Z_{\mathrm{cert}} = 93.9502742$-$93.9502758$ ohm). Conditioning set: random given the model, its sampling temperature, the tool setting and the seed; a property of the (model, protocol) pair, not of 'LLM solvers'; the certificate's verdict deterministic given the program's output; the gross/subtle cut and the kill line pre-registered at… |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | Pass: about $400 and no GPU, eight days; kill written; both outcomes informative (a two-line gate certified, or the proof made the gate of record). Dead-at-step-1 clause written. |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | Route A pressure (the card's 'too few to estimate a rate'; AIOA's and PDEViBench's recommendations with no proof-grade truth; the W47 digest's L6 draft) with a Route B ruler (catch rate per gate against a proof). Surprise three ways: expected — subtle wrong programs under one in ten and $G_1 + G_4$ catching nine in ten, the reviewer missing a quarter and flagging a certified program, tool access removing crashes but not the converge-and-wrong share (judgment 0.55 / 0.6 / 0.7); field assumes — the reviewer is the gate (AIOA), convergence is the check, an order-of-magnitude check misses the bug… |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | One community with adjacent consumers: owners of LLM-solver benchmarks (CodePDE, PDEViBench), agent-built-simulator pipelines choosing an audit, the L6 lane's verifier choice, groups running agent loops on scientific code weekly (the J05 kill). Proper-shaped; golden only if two communities report gate catch rates against a proof. |
| G4 | mechanism and consequence | Mechanism: an LLM writes a solver from a specification it half-understands, and the errors that survive its own debugging are structural (a dropped geometric weight, a wrong unit, a boundary never imposed), which move the answer by factors, not percent — so a band written from dimensional analysis and an exact scaling relation implied by linearity catch them, while a reviewer reading the code reasons about the same misunderstandings the writer had; hand-planted one-line bugs are subtle by design and are the certificate's unique catch. Consequences per outcome written above. |
| G5 | durability; lab-adjacent | Durable: the matrix shape (gates against a proof) applies to any population of agent-written solvers; the rates are one problem's at one model generation (flag: the gross/subtle balance is a property of the model generation, and the matrix is re-read at the next one). |
| G6 | ownership, density, race window; position clause | Density owed at the kill search in the role words ('verification gate', 'oracle problem', 'metamorphic testing', 'manufactured solution', 'intent fidelity', 'adversarial reviewer', 'shortcut solution', 'reward hacking', 'LLM-generated solver', 'code verification', 'a posteriori', 'certificate'). Occupants: the card's author (certificate, problem, checker, three-program case study — a larger population on his problem is his natural next version; what he does not name is the gate comparison or the magnitude split), AIOA (executing reviewer, 51 vs 2 on reference-matched kernels), PDEViBench (tra… |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W48-16 | Which gate sees a wrong solver: the agent-code community's oracle ladder graded against a reference-free certificate on… | Steps 0-4: 0 GPU-h, about $400, 8 days; dead if subtle wrong programs are a fifth or more of the wrong ones or $G_1 + G_4$ catch under three in four; dead at step 1 without ten runnable programs. | killed | — |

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

- 2026-11-29 — claim open: born W48 claims stage (bottom-up): the agent-code community's gates scored against card 2611.31211's proof on one population of LLM-written solvers; concept-level kill search scheduled this run
- 2026-11-29 — claim killed: concept-level kill search (data/reports/2026-W48-kill-CL-W48-14.md): killed — gate Gate 1 (pre-registered kill fired at $0 on CodePDE Table 3: subtle share 23/27 = 0.85 against the 0.20 line); Gate 0 (premise sentence 'no fetched source states gross or subtle' false; cut written for; The claim's premise that nobody has measured whether LLM solver failures are gross or subtle is false on the field…
- 2026-11-29 — claim killed: W48 re-rank after the kill searches: killed claims are not ranked (rank removed; the threads index lists them unranked)
- 2026-11-29 — C-W48-16 killed: W48 concept-level kill search of CL-W48-14: probe verdict killed. killed with claim CL-W48-14 at the concept level: its pre-registered kill (subtle >= 1/5 of wrong) fired at $0 on CodePDE Table 3 (23/27, Wilson [0.67, 0.94]; best-of-32 selection stated); its G1 is PDEAgent-Bench's shipped alpha_acc=10 band; its G5-vs-G6 contrast is Solver2System's; its matrix shape is the Judge Agent's per-gate a…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W48-14`, version 3)
- probe `C-W48-16`: `data/candidates/2026-W48.jsonl`
