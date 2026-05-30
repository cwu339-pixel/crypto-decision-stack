# 02 · Decision Layer

> The hard authority of the stack. Research can argue; this layer decides — and it
> is wired so that **data quality and gate rules outrank any LLM explanation.**

*Source system: `crypto-multi-debater` (the most mature of the three layers; public, with CI). Stage `P0 Framework QA`, `live_use_allowed = false`.*

This layer takes a candidate that has survived Research (evidence pack + adversarial "Crypto Court" debate) and turns it into a **Decision Card**: a single bounded artifact that fixes *what action is allowed, how large it can be, what invalidates it, and when it must be reviewed*. A separate **promotion gate** then decides whether anything is allowed to touch real capital at all — and right now, it refuses.

## What's in this folder

| File | What it is |
| --- | --- |
| [`artifacts/decision-card_sample_ZEC.md`](artifacts/decision-card_sample_ZEC.md) | Real Decision Card, 2026-05-20. Score `63/hold`; paper `go_probe`, real-capital `wait`. |
| [`artifacts/decision-card_sample_DOGE.md`](artifacts/decision-card_sample_DOGE.md) | Contrast card, same run. Score `45/avoid`; still paper `go_probe`, still gated to `wait`. |
| [`artifacts/paper-run-scoreboard.md`](artifacts/paper-run-scoreboard.md) | Sanitized excerpt of the live scoreboard: current counts, the paper sleeves, and an explicit "why this is not enough" section. |

All three are copied from real runs and sanitized (absolute `/Users/...` paths → `<repo>/...`; no keys, tokens, or emails).

## How a Decision Card hard-constrains action

A Decision Card is not advice text. Every field below is a machine-checked constraint, and the gate reads them rather than the prose:

- **Action** — one of `go_probe`, `go_small`, `wait`, `discard`, `needs_more_data`. The card carries *two* action fields on purpose: a **paper decision** (may be `go_probe`) and a **real-capital decision** (in every current sample: `wait`). Paper permission never implies live permission.
- **Size** — `Max position` and `Max loss` are expressed as a percent of account equity *and* an absolute dollar cap (e.g. ZEC: `4.6295% ($46.3)` position, `0.25% ($2.5)` loss). Size is bounded before any trade is contemplated, not chosen afterward.
- **Invalidation** — an explicit price level (ZEC `545.28`, DOGE `0.09785`) plus a written **falsification** clause in the `Thesis` block ("loses the 5% invalidation zone or momentum decays before TTL"). The idea is required to state, in advance, what would prove it wrong.
- **Review timing** — a `TTL` (here `72h, force_exit`) and a concrete next-review timestamp. A position cannot quietly live forever; the clock is part of the card.

Because these are fields and not sentences, the same card flows unchanged into the gate, the paper ledger, and the later review — the audit trail is one object end to end.

## How the promotion gate blocks going live

The card surfaces a **Real-Capital Gate** with a list of named upgrade checks, each `satisfied` or `missing` with evidence attached. The gate's verdict is the authority; the Crypto Court debate and the local score are inputs, never overrides. Two independent things are both true in the current samples:

1. **Per-card gate is blocked.** In both ZEC and DOGE the real-capital gate returns `blocked → wait` because checks like `p0_event_calendar_ready` and `local_score_entry_ready` are `missing`, and the evidence gate reports `reaction_evidence_insufficient_sample`. Note DOGE: the *paper* decision is still `go_probe` even though its local score is `45/avoid` — the gate, not the score, is what keeps it out of live capital.
2. **System-wide promotion gate is blocked.** Independent of any single card, the program will not promote the framework to live until the forward-evidence bar is met. As of the latest snapshot:

   | Gauge | Value |
   | --- | ---: |
   | Total paper ideas | `30` |
   | Entered paper decisions | `13` |
   | Reviewed entered decisions | `9` |
   | Next process gate needs | `30` reviewed |
   | Official forward-evidence gate | `9 / 90` reviewed entered |
   | Promotion gate passed | `false` |
   | `live_use_allowed` | `false` |

The headline "**paper 9 / 30**" is the *next* process gate: 9 reviewed decisions against a required 30. The official forward-evidence bar is stricter still at 9/90. Both are unmet, so the answer to "can this trade with real money yet?" is a hard **no** — enforced in code, not left to judgment. (There is a separately-prepared manual, spot-only live-pilot wrapper for tiny user-approved tests; it is a risk-test harness, not a promotion of the strategy, and it too refuses stale or incomplete cards.)

## The paper-ledger + calibration loop

The point of staying on paper is to generate honest forward evidence instead of confident stories:

1. **Decide** — gated cards above become paper entries (`evaluated_and_entered`) in a paper book; three persona "sleeves" (`leverage_momentum`, `spot_stability`, `retail_cashflow`) each start from a `$1000` paper account and decide independently.
2. **Record** — the ledger stores the assumed fill, planned size, max loss, invalidation, and review-due time. It records facts; it has no authority to promote anything.
3. **Review on the clock** — a due-review scanner only fires *after* TTL (never early), compares the outcome to the original plan and to baselines, and writes the result back.
4. **Calibrate** — only recorded review evidence is allowed to change selection rules. Historical replay and proxy studies can inform watch items but are explicitly *not* counted as forward, out-of-sample edge.

The loop is deliberately designed to surface its own failures: missing data stays labeled "missing" (it cannot be talked up), rejected and skipped cards are counted alongside entered ones, and the scoreboard carries a standing "Why this still is not enough" section.

## Limitations (read this part)

This layer is **engineering discipline against self-deception, not evidence of alpha.**

- **Stage `P0 Framework QA`; `live_use_allowed = false`; promotion gate `passed = false`.** Nothing here has traded real capital under this system.
- **Tiny sample.** 9 reviewed paper decisions vs a 30-reviewed next gate and a 90-reviewed forward-evidence bar. The current result demonstrates that the *plumbing* (radar → evidence → court → gate → ledger → review) works end to end — it does **not** show the personas are good traders.
- **Partial inputs.** P0 event-calendar / catalyst-reaction coverage is incomplete, Santiment point-in-time history is insufficient for confirmation, and flow/liquidity is only partially available. These gaps are why cards block, and they are reported rather than hidden.
- **Proxy review.** Daily-bar reviews approximate short-TTL (72h) decisions; without intraday bars some outcomes are estimated.
- **Not alpha evidence.** Treat every number in this folder as framework-QA evidence. Do not read the Research Inbox or any card as a buy list.

The honest claim being made is narrow and deliberate: *given a trade idea, this layer can bound the action, size, invalidation, and review clock, refuse to go live until forward evidence is real, and write down its own wrong calls.* That is the deliverable — not a P&L.
