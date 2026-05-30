<!--
Sanitized excerpt of the live Paper Run Scoreboard from the source system.
Source (read-only): <repo>/PAPER_RUN_SCOREBOARD.md  (full file: 3,511 lines, last updated 2026-05-21)
This file reproduces the load-bearing sections verbatim and drops ~40 dated change-log
entries that only matter to the source repo's day-to-day operation.
Sanitized: original absolute paths rewritten to <repo>/...; no keys / tokens / emails.
Everything below is framework-QA evidence, NOT alpha. See ../README.md.
-->

# Paper Run Scoreboard (sanitized excerpt)

Last updated: 2026-05-21
Stage: `P0 Framework QA` — `live_use_allowed = false` — promotion gate `passed = false`.

## Current Score

| Metric | Value |
| --- | ---: |
| Current stage | P0 Framework QA |
| Reviewed paper decisions | 9 |
| Required reviewed decisions for next gate | 30 |
| Latest current-run pending reviews | 4 |
| Latest current-run entered decisions | 13 |
| Latest current-run rejected/non-entered decisions | 3 |
| Latest current-run missing-data/non-entered decisions | 4 |
| Latest current-run blocked/no-candidate decisions | 6 |
| Latest same-candidate entered decisions | 3 |
| Latest low-drawdown paper-probe entered decisions | 3 |
| Latest low-drawdown open paper positions | 2 |
| Latest early-continuation paper-probe entered decisions | 1 |
| Latest early-continuation open paper positions | 1 |
| Latest same-candidate reviewed backfill | 3 |
| Machine process QA progress | 86.67% |
| Machine live readiness | blocked |
| Monthly live-boundary field completeness | 30.77% |
| Entered rows missing live-boundary fields | 9 |
| Retrospective audit entered rows | 9 |
| Retrospective audit canonical-at-review known | 0 |
| Retrospective audit unknown rows | 9 |
| Promotion gate passed | false |

> Note on the two "reviewed" thresholds: the **next process gate** needs `30` reviewed
> paper decisions under one ledger rule-set (currently `9`). The **official forward-evidence
> gate** is far stricter at `9 / 90` reviewed entered samples. Neither is met. The monthly
> cumulative book (see the source `PROJECT_STATUS.md`) records `30` total ideas, `13` entered,
> `9` reviewed, `7` rejected/non-entered, `4` missing-data/non-entered.

## Three Paper Sleeves

Each sleeve starts from a `1000 USD` paper account.

| Sleeve | Style | Current behavior |
| --- | --- | --- |
| leverage_momentum | aggressive momentum, no real leverage | tries short-TTL probes, capped by max loss |
| spot_stability | patient spot swing | accepts larger spot probe, slower TTL |
| retail_cashflow | salary-funded retail cashflow | only deploys on cashflow window; otherwise waits |

## Latest Today-Loop Decision Cards

Run date: `2026-05-20`. These are the two cards copied into this folder
(`decision-card_sample_ZEC.md`, `decision-card_sample_DOGE.md`) plus TRX.

| Asset | Inbox rank | Primary mechanism | Paper decision | Real capital decision | Max position | Ledger status |
| --- | ---: | --- | --- | --- | ---: | --- |
| ZEC | 1 | continuation | `go_probe` | `wait` | `4.6295%` | `evaluated_and_entered` |
| TRX | 2 | price_trend | `go_probe` | `wait` | `4.6296%` | `evaluated_and_entered` |
| DOGE | 3 | price_trend | `go_probe` | `wait` | `4.6296%` | `evaluated_and_entered` |

Earlier in the same daily loop, before a stale-data (carry panel) repair, these three
assets were registered as `skipped_due_to_missing_data` with missing live checks
`p0_event_calendar_ready`, `p0_data_layer_go`, `local_score_entry_ready`. After refreshing
the carry sources and rebuilding the carry daily panel, `p0_data_layer_go` cleared and the
cards became **paper-only probes**. Real capital stayed `wait`.

Boundary: this was the intended daily closed loop plus a P0 repair loop —
`inbox -> top 3 cards -> gate -> ledger -> repair stale P0 carry -> rerun cards`.
It produced three paper-only entries and **no live promotion**. Next review due
`2026-05-23T00:00:00+00:00`.

## Why This Still Is Not Enough

The current evidence says the plumbing works. It does not yet say the personas
are good traders.

Reasons:

- only a handful of reviewed decisions under a single shared ledger rule-set
- the same-candidate run has not reached due review yet
- the same-candidate reviewed backfill has only one shared setup
- one early-selector backfill improved versus raw-score ZEC, but sample size is
  still too small and rejected overbought alternatives outperformed
- older reviewed decisions are not all from the same idea set
- P0 catalyst/reaction coverage is still partial
- daily-bar review is a proxy for short-TTL decisions unless intraday bars are used

## Next Evidence Target

Accumulate at least `30` reviewed paper decisions under the same ledger rules,
then compare personas in same-candidate mode:

```text
same daily candidate set -> all personas decide independently -> shared review
```

This is meant to answer the core question: can the system catch an early
opportunity before the obvious move, and can different realistic trading
personalities handle that signal better — without the operator fooling themselves
about how much has actually been proven.
