# Case Study: An End-to-End Crypto Decision Stack That Records Its Own Wrong Calls

> A three-layer, auditable pipeline that takes a crypto trade idea from
> hypothesis → gated decision → real-capital probe → honest review — and writes
> down, in the ledger, every time it was wrong.

**Stack:** Python · OpenBB / DefiLlama live data · multi-role LLM analysis
(Claude / OpenAI) · `open_deep_research` evidence layer · McNemar significance
testing · paper-book promotion gate · on-chain Solana execution + audit ledger

**Status:** stage P0 framework QA. `live_use_allowed = false`. Not live, no proven
alpha — and the system says so itself.

---

## The problem with every "AI crypto agent"

Almost every crypto AI tool stops at *interesting output*: a bot that sounds
confident, makes a call, and never tells you whether it was right. No provenance,
no baseline, no record of failure. Trained as a statistician, I find that exactly
backwards — a research process is only worth anything if it is **falsifiable and
auditable**. So I didn't build a trading bot. I built a three-layer decision
**stack** whose primary design goal is honesty about its own track record, and
whose layers refuse to trust each other on vibes.

## What I built: one loop, three real systems

The pipeline is **Research → Decision → Execution → Review**, assembled from three
systems I built and ran end-to-end. Each hand-off is a structured artifact, not a
chat message.

**01 · Research — `crypto-research-agent`.** A single market question becomes a
reproducible run: a data snapshot, then a multi-role analyst stack — Technical
(halving-cycle context, volatility regime, price-vs-SMA), DeFi (TVL, MC/TVL,
stablecoin yields), Derivatives (funding, OI, liquidations), and News/Catalyst —
whose roles adversarially debate bull-vs-bear-vs-risk before a final arbiter.
Coverage gaps are first-class: if a feed is missing (e.g. a derivatives API key),
the **research card** says so on its face instead of pretending. Every run
snapshots its sources, prompts, role outputs, and a call log.

**02 · Decision — `crypto-multi-debater`.** The research card crosses into a
governance layer that compiles it into a **decision card** hard-constraining four
fields — *action*, *size*, *invalidation*, *review date* — and then forces it
through a **promotion gate**: an explicit scorecard plus a McNemar significance
check against a baseline. Low-confidence or thin-evidence runs are downgraded
defensively. The gate's memory is a **paper book**, and it blocks promotion to
live by design.

**03 · Execution — `defi_dd_copilot`.** Only a promoted decision card may touch
money — and only as a tiny probe. This layer runs capped real-capital positions on
Solana to exercise the full execution path (wallet, routing, settlement) and
writes every step to an **audit ledger**: tx hashes, fills, net result. The point
is to prove the pipe is real and auditable, not to generate P&L.

## The part I actually care about: the review loop

Each call schedules a post-horizon review. At horizon the system fetches the
realized forward return, **labels its own call `correct` or `incorrect`**, and
benchmarks accuracy against a naive baseline with a significance test.

A real example, straight from the ledger:

> **2026-03-31, BTC, 7-day horizon → decision: AVOID.**
> Realized forward return: **+6.74%**. Review verdict: **`incorrect`.**

The system wrote down its own miss — an AVOID that would have been a win, recorded
as a loss for the model. That written failure record is the deliverable.
Aggregate, on the decision layer's convergence gate:

- BTC 7d: **53.94%** vs **49.45%** baseline (**+4.49 pts**)
- BTC 3d: **52.49%** vs **48.77%** baseline (**+3.72 pts**)
- McNemar significance gate: **PASS**; review hit rate **10/13**

## What I am NOT claiming (this is the point)

This is the section most "AI trading" projects don't have, and it's the most
important one:

- **It is not live.** `live_use_allowed = false`; the promotion gate is blocked by
  design.
- **It has no proven alpha.** The samples are small and *per-layer*: the research
  review loop has `10/13` completed BTC reviews; the decision layer has `9 / 30`
  reviewed paper entries on other assets. These are different systems on different
  assets, not one pipeline's track record. The numbers above are **framework-QA
  evidence, not an alpha claim** — and the system labels them that way itself.
- **The real-money probe lost money — and that's logged honestly.** The Solana
  execution probe ran net **−4.88%** across 6 positions. The audit ledger states
  verbatim: *"This does not imply any strategy has validated alpha."* That honesty
  is the deliverable, not the P&L.

## Why build it this way

Anyone can ship a confident crypto bot. Very few build a *stack* engineered, from
the ground up, to **catch its own self-deception** — structured hand-offs between
layers, explicit baselines, McNemar significance tests, written failure records,
and a promotion gate that refuses to go live until the evidence is real. That
discipline is the whole point, and it's the part of quant / research / DeFi-risk
work that is hardest to fake. A system that scores itself **53.94% vs 49.45%** and
still labels a **+6.74%** miss as `incorrect`, and still reports a **−4.88%** probe
without spin, is one I'd trust to tell me the truth in production.

---

*Source systems: `crypto-research-agent` (reproducible research engine) +
`crypto-multi-debater` (decision-governance layer) + `defi_dd_copilot` (on-chain
execution + audit ledger).*
*Status: P0 framework QA. Honest about it.*
