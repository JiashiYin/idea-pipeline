# On terminal benchmarks about a quarter of a Claude-served coding harness's bill is the provider's five-minute prompt cache expiring while the harness's own commands run, so the published harness tax is partly a cache-lifetime tax and a cache hit rate above 90% says nothing about the bill.

`CL-W51-02` · lane **L3** · status **killed** · rank 8 · position solo · refreshed 2026-12-21

## Status

Killed — see the kill section. Failing gate: Gate 2B (expected result equals the field's stated knowledge: the owner's docs, 2607.19214 and claude-code #99808 state and measure the mechanism), with Gate 0 defects (the quarter is the 2nd of 15 cells, median 0.121 of total spend; under the owner's start-to-start clock most Sonnet and Fable re-writes follow the model's own 300-1,000 s generations, not the harness's commands). Next action: see First steps.

## The claim

- **Headline:** On terminal benchmarks about a quarter of a Claude-served coding harness's bill is the provider's five-minute prompt cache expiring while the harness's own commands run, so the published harness tax is partly a cache-lifetime tax and a cache hit rate above 90% says nothing about the bill.
- **Current belief (the field's):** That inside an autonomous run the cache lasts and the hit rate is the cost: the card, sec. 3.1, 'as API prompt caches and the automatic prefix caches of open engines do within a turn, when calls are seconds apart' and sec. 7, 'The price model assumes a cache that lasts the session; idle gaps between user turns, where the cache is lost and a sweep is free, are outside our traces'; TurnCost 2610.15093 re-scores 600 trajectories with '98.6% of input tokens hit' and states TTL eviction as unmodelled (CL-W47-06 record); 2611.22238, 'cache reads are 94-98% of input tokens' and 'does not model expiration or eviction' (CL-W47-01 record); HarnessTax prints `cache_read_pct` 79-97 per pair and flags 3 runs with `no_prompt_caching` ('reads nothing from the prompt cache'), pricing nothing else as a cache effect; this repo's CL-W47-06 kill (2026-11-22): 'Inside autonomous tool loops the miss curve is a line at zero because sandbox tool calls return in seconds (SWE-bench Verified Mini p99 6.8 s)'. The other side, in production: Frames 2612.25352 (2026-12-15), 'Idle expiry over human wait 11%, Idle expiry over tool execution 4%' of write spend, 'The largest expense is not idle expiry (15% of write spend) but warm prefixes the agent failed to read (59%)', keep-alive pings 'costing 6.5x the rewrites they spared', and 'Unattended scheduled jobs ... use the 1-hour TTL when the prefix recurred within the past hour'; 2608.00101, the 5-minute step in the hit-rate-versus-gap curve at human turn boundaries with intra-turn idle P95 38 s.
- **If true:** see candidate record
- **If false:** If false (the kill fires): the pre-registered footnote in C-W51-02's killing_experiment.kills_if; expected result on record: Judgment 0.6: the tax is 15-35% of total spend in at least 8 of the 15 Claude TB4 cells (step 0: 4-30%, 10 cells above 10% of total), at most 5% in every GPT-5.6 cell (automatic prefix caching with a longer retention; step 0: 1-5% of input), near zero in the TB2 Claude Code subscription cells that write the 1-hour cache (step 0: 0.0-0.6% of input against 22% for the same harness on the 5-minute gateway route); at least 85% of whole-prompt re-write tokens in Claude Code and Pi runs follow gaps >=

## Scorecard (from the cheapest probe's record, or the claim's skeleton for a thought)

- **Target value:** In print: the card's own exclusion ('idle gaps ... where the cache is lost and a sweep is free, are outside our traces'); HarnessTax's cost claims ('cost gaps are statistically detectable ... in 51 of 72 comparisons', 'the harness tax has a median of 1.33x') priced without a cache row; Frames' production number (54-68% of input spend in cache writes) with no benchmark counterpart. Who pays: anyone reading a cost column or a harness-cost comparison (HarnessTax's authors, Terminal-Bench 4's board, HAL, Vals), harness builders running long commands (Pi, Claude Code, the open harnesses), and the cost-modelling line (2612.28038, 2611.22238, TurnCost) whose price models take the cache to last.
- **Impact ceiling:** **floor**: A per-cell table (tax, mechanism split, re-priced ratios) on HarnessTax's release, sent to its authors and cited by the card's next version as the measured size of the term it excluded. Requires steps 0-3. Judgment 0.6.; **middle**: HarnessTax's v2 or Terminal-Bench 4's board reports cost at a stated cache lifetime or at the ideal cache beside the realised number; two of the three harnesses change their TTL or add sweep-on-expiry for long commands. Requires the mechanism split and at least two reversed orderings with intervals. Judgment 0.25.; **ceiling**: 'Cost at a stated cache lifetime' becomes the reporting rule for agent cost columns, and cross-harness cost claims are read as cache plumbing until re-priced; the identity (a point of misses is nine points of spend) enters the cost papers' methods sections. Requires adoption by two boards. Judgment 0.08.
- **Relevance:** L3 (true cost structure of agentic workloads; prefix cache reuse; compaction as a cost lever): direct. L1 (cost accounting on leaderboards): direct, the consumer. Routes: systems (Netravali, Lloyd) - a measurement of a serving-economics term on public traces; HAL (Narayanan) - a cost-column correction. Industry: harness builders and anyone buying by a cost column. Jacob's edge: an identity and a $0 census, no background beyond arithmetic; zero for L2, L4 (the quality side is untouched) and L5.
- **Kill probe:** $0 and 0 GPU-h, CPU, 5 days; dead if exact pricing puts the tax under 10% of total spend in all but 3 of 15 Claude TB4 cells, or fewer than 60% of Claude Code and Pi re-write tokens follow a >= 300 s gap, or zero of 30 orderings reverse with intervals.
- **Density and ownership:** arXiv API 2026-12-20 (shared rate limit; 6 calls sent, 1 returned): Q1, the concurrent-twin query ('prompt caching' / 'prefix caching' / 'cached input' AND expir* / 'time-to-live' / TTL / 'cache miss' / 'cache hit rate' / 'keep-alive' / 'cache write' AND agent / agentic / 'coding agent'), 19 hits, 4 on target: Frames 2612.25352 (2026-12-15; production reset ledger, the identity, the TTL break-even, 'tool execution 4%'), KVBytePack 2612.14019 (2026-12-08; byte-level prefix-break taxonomy, 'omitted Anthropic cache_control breakpoints -- silently drop prompt-cache hit rates from 75-90% to 0%'), Portal 2612.19499 (engine-side visibility primitive), Prefix-Cache Thrashing 2612.29390 (serving admission). The id_list of the ten known occupants (2608.00101, 2610.34817, 2610.15093, 2611.22238, 2511.02230, 2612.05657, 2607.12161, 2612.14381, 2609.37012, 2606.30560) and Q2 (cost-accounting role wo…
- **Why now:** HarnessTax's per-call cache split and timestamped logs (2026-12-03), Frames' production-side identity (2026-12-15), the card's stated exclusion (2026-12-17); the $0 step 0 ran inside this stage.
- **Register, and what it is not:** —

## Gates (config/standards.md)

| Gate | Test | Verdict |
| --- | --- | --- |
| G0 | premise hygiene (conditioning set, whose temperature, fetched numbers) | untested |
| G1 | cheap to kill (cheapest probe under one GPU-week, kill result pre-registered) | carried by the cheapest probe C-W51-02 (see Probes for its cost and verdict) |
| G2 | pressure (stated strain, or ruler with pre-registered surprise) | untested |
| G3 | consumers (three classes, the action each changes; community-wide for golden) | untested |
| G4 | mechanism and consequence | untested |
| G5 | durability; lab-adjacent | untested |
| G6 | ownership, density, race window; position clause | untested |

## Probes under this claim

| Probe | What | Kill probe (cost, criterion) | Status | Kill-search verdict |
| --- | --- | --- | --- | --- |
| C-W51-02 | The cache-lifetime tax: on Terminal-Bench 4 whole-prompt re-writes after the five-minute cache expires behind long tool… | $0 and 0 GPU-h, CPU, 5 days; dead if exact pricing puts the tax under 10% of total spend in all but 3 of 15 Claude TB4 cells, or fewer than 60% of Claude Code and Pi re-write tokens follow a >= 300 s gap, or zero of 30 orderings reverse wi… | killed | killed |

## Kill search

### Concept level (CL-W51-02) — killed (2026-12-20)

### C-W51-02 — killed (2026-12-20)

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

- 2026-12-20 — claim open: W51 claims stage (bottom-up): born from C-W51-02; rank 8 (after the five open claims of W45-W46); concept-level kill search runs this week
- 2026-12-20 — claim killed: W51 concept-level kill search (data/reports/2026-W51-kill-CL-W51-02.md): killed; gate: Gate 2B (expected result equals the field's stated knowledge: the owner's docs, 2607.19214 and claude-code #99808 state and measure the mechanism), with Gate 0 defects (the quarter is the 2nd of 15 cells, median 0.121 of total spend; under the owner's start-to-start clock most Sonnet and Fable re-writes follow…
- 2026-12-20 — C-W51-02 killed: W51 kill search of CL-W51-02 (data/reports/2026-W51-kill-CL-W51-02.md): killed; Gate 2B (expected result equals the field's stated knowledge: the owner's docs, 2607.19214 and claude-code #99808 state and measure the mechanism), with Gate 0 defects (the quarter is the 2nd of 15 cells, median 0.121 of total spend; under the owner's start-to-start clock most Sonnet and Fable re-writes follow the mod…

## Records

- claim record: `data/claims/claims.jsonl` (id `CL-W51-02`, version 2)
- probe `C-W51-02`: `data/candidates/2026-W51.jsonl`
