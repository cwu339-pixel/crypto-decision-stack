<!--
Real Decision Card artifact, copied verbatim from the source system.
Source (read-only): <repo>/outputs/today_decision_loop_20260520_after_repairs_entered/pretrade_cards/2026-05-20/ZEC_r_20260520T013717Z_ZEC.md
Run date: 2026-05-20. Stage: P0 Framework QA. live_use_allowed = false.
Sanitized: no absolute paths / keys / emails present in this artifact.
This is framework-QA evidence, not alpha. See ../README.md.
-->

# Pretrade Decision Card: ZEC

- Paper decision: `go_probe`
- Real-capital decision: `wait`
- Confidence: `low`
- Confidence cap: `low`
- Max position: `account_equity 4.6295% ($46.3)`
- Max loss: `account_equity 0.25% ($2.5)`
- Entry: `573.98`
- Invalidation: `545.28`
- TTL: `72.0` hours, `force_exit`

## Scorecard
- Final score: `63`
- Score decision: `hold`
- Momentum input: `100.0`
- Derivatives input: `56.0`
- DeFi input: `64.0`
- Onchain input: `71.0`
- Sentiment input: `50.0`
- Data quality penalty: `-5.0`

## Real-Capital Gate
- Status: `blocked`
- Decision: `wait`
- Live upgrade gate: `blocked`
- Ready for real capital: `false`
- Why blocked:
  - P0 event calendar coverage is only partial for this asset.
- To upgrade:
  - Get full asset-level P0 event calendar coverage.
- Upgrade checks:
  - selector_allows_live_capital: satisfied
    evidence: max_decision_effect=not_specified; live_use_allowed=true
  - price_data_fresh: satisfied
    evidence: latest_close=573.31; price_stale_days=0
  - p0_event_calendar_ready: missing
    evidence: event_calendar_coverage=partial; catalyst_verdict=partial_coverage
  - p0_data_layer_go: satisfied
    evidence: p0_data_layer_status=CONDITIONAL
  - catalyst_not_material_negative: satisfied
    evidence: catalyst_verdict=partial_coverage
  - reaction_edge_allows_entry: satisfied
    evidence: reaction_verdict=watchlist_insufficient_sample
  - local_score_entry_ready: missing
    evidence: final_score=63.0; score_decision=hold
  - pretrade_contract_complete: satisfied
    evidence: enabled=true; missing=none
  - risk_budget_available: satisfied
    evidence: remaining_loss_budget_pct=0.25
  - exposure_budget_available: satisfied
    evidence: max_position_pct=4.6295; exposure_budget_remaining_pct=5.0
- Missing required checks: p0_event_calendar_ready, local_score_entry_ready

## Evidence Gate
- Status: `blocked`
- Live use allowed: `false`
- Reaction evidence verdict: `insufficient_sample`
- Legacy reaction verdict: `watchlist_insufficient_sample`
- Positive family context promotes live: `false`
- Blockers: reaction_evidence_insufficient_sample

## Santiment Context
- Status: `insufficient`
- Allowed effect: `none`
- Price/activity divergence: `insufficient_activity_history`
- Active addresses 7d change: `None`
- Dev activity 7d change: `None`
- Live use allowed: `false`
- Evidence:
  - no_point_in_time_rows

## Flow Liquidity Context
- Status: `partial`
- Flow posture: `weak_supportive`
- Allowed effect: `none`
- Live use allowed: `false`
- Stablecoin flow 7d sum USD: `525661087.0`
- Evidence:
  - Flow/liquidity posture is weak_supportive.
  - Global stablecoin flow 7d: 5.25661e+08 USD.

## Evidence
- Supporting evidence:
  - Local scorecard is supportive with final score 63.
  - Price is 51.17% above SMA200.
  - 30d relative strength vs BTC is +82.67%.
  - 30d relative strength vs ETH is +92.61%.
  - RSI 14 is balanced at 52.9.
- Opposing evidence:
  - P0 event calendar coverage is only partial for this asset.
  - Catalyst reaction edge is not validated.
  - Asset-level proxy studies do not show a validated edge.
  - Only partial event-calendar coverage is available for this asset.
  - partial_event_coverage_limits_to_probe

## Persona History
- Status: not_configured
- Captured personas: none
- Missed personas: none
- Evidence gaps: none
- Decision authority: context_only_not_gate_authority

## Thesis
- Claim: ZEC continuation candidate because 30d momentum and relative strength remain strong after recent visible catalyst events.
- Assumption: Momentum persists without a fast breakdown and evidence quality is good enough for at least a paper probe.
- Falsification: ZEC loses the 5 percent invalidation zone or continuation momentum decays before TTL.

## Gate
- Hard blocks: p0_event_calendar_partial
- Reasons: Only partial event-calendar coverage is available for this asset., partial_event_coverage_limits_to_probe
- Coverage gaps: coinglass:missing_api_key, santiment_daily:insufficient_history, p0_event_calendar:partial
