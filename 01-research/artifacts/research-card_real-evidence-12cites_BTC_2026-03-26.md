<!--
ARTIFACT PROVENANCE
  Source system : crypto-research-agent (research layer)
  Source path   : <repo>/tmp_provider_quality/research_cards/2026-03-26/BTC_r_20260326T021414Z_BTC.md
  Run id        : r_20260326T021414Z_BTC | horizon: 3d
  Sanitized     : 2026-05-30 — no local absolute paths, API keys, tokens, or emails are present.
  Why included  : REAL FETCHED EVIDENCE. Evidence Status = `fetched` via open_deep_research_local
                  with 12 captured citations (not a stub). derivatives_analyst and news_analyst also
                  ran `prompt_driven via openai`; the remaining roles fell back to deterministic on
                  this run — stated honestly, not hidden.
-->

# BTC Research Report

## Executive Summary
- As of: 2026-03-26
- Horizon: 3 days
- Thesis: Assess real provider memo quality uplift
- Final Decision: avoid
- Quant Score: 39 (low)
- Conclusion: The integrated crypto read stays avoid: score=39, regime=range_bound, MC/TVL=2.6338, funding=None. The system sees enough fragility to stay conservative rather than press for directional size.

## Crypto Market Structure
- Latest Close: 71114.992188
- 1d Return (%): 0.846782
- 30d Return (%): 10.978378
- Regime: bear
- Price vs SMA200 (%): -22.682893
- Realized Vol 30d: 52.2893
- Volume Ratio: 0.8618

## Evidence And Coverage
- Evidence Status: fetched
- Evidence Source: open_deep_research_local
- Evidence Citations: 12
- Coverage Gaps:
- coinglass:missing_api_key

## Analyst Stack
- Technical: BTC still looks range_bound: momentum has improved, but spot remains -22.682893% away from the 200-day trend and needs follow-through above nearby resistance. Key levels: support 68981.54, resistance 73248.44.
- DeFi: DeFi internals are mixed: MC/TVL sits at 2.6338, while stablecoin yield changes remain mild. That is enough to avoid a hard bearish read, but not enough to call broad-based capital expansion. Stablecoin median APY is 3.42; 7d APY change is -0.0526; MC/TVL ratio is 2.6338.
- Derivatives: Derivatives conviction remains constrained because funding, open interest, and liquidation metrics are unavailable. That keeps this role in risk-control mode rather than directional confirmation. Near-term anchor price. Use for all price references.
- News And Catalysts: Catalyst coverage is fetched with 12 captured citations. Top flagged risk is Macro shock (Fed/CPI surprise or USD/DXY swing) not present in evidence pack. The event map is useful for context, but it should only raise conviction when it clearly changes near-term flow or positioning. Top flagged risk: Macro shock (Fed/CPI surprise or USD/DXY swing) not present in evidence pack.
- Bull Case: Momentum remains constructive, but needs confirmation. Lead point: Short-term momentum remains constructive.
- Bear Case: Coverage gaps and event uncertainty limit conviction. Lead point: Coverage gaps make the upside thesis unverifiable.

## Decision Framework
- Key Factors: cautious (technical_analyst), coverage_gap (defi_fundamentals_analyst), insufficient_data (derivatives_analyst)
- Risk Bias: elevated
- Risk Summary: Position sizing should stay conservative until derivatives and DeFi coverage gaps are closed. Current quantitative score is 39 with low confidence, regime=range_bound, mc_tvl_ratio=2.6338, funding=None. Suggested sizing: quarter.
- Score Decision: avoid
- Decision Rationale: cautious, coverage_gap, insufficient_data, elevated, score=39

## Validation Loop
- Latest Review: pending
- Review Due: 2026-03-29T02:14:14.907665+00:00
- BTC Benchmark Snapshot: unavailable

## Execution Diagnostics
- Workflow Status:
- data_collection: completed
- feature_engineering: completed
- evidence_collection: completed
- multi_role_analysis: completed
- decisioning: completed
- review_loop: scheduled
- Role Execution:
- technical_analyst: deterministic_fallback via deterministic (60315 ms)
- defi_fundamentals_analyst: deterministic_fallback via deterministic (25858 ms)
- derivatives_analyst: prompt_driven via openai (56071 ms)
- news_analyst: prompt_driven via openai (17473 ms)
- bull_researcher: deterministic_fallback via deterministic (0 ms)
- bear_researcher: deterministic_fallback via deterministic (0 ms)
- risk_manager: deterministic_fallback via deterministic (0 ms)
- final_arbiter: deterministic_fallback via deterministic (0 ms)
