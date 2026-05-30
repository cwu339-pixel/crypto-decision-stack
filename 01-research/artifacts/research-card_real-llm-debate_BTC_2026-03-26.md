<!--
ARTIFACT PROVENANCE
  Source system : crypto-research-agent (research layer)
  Source path   : <repo>/tmp_prompt_debate_live/research_cards/2026-03-26/BTC_r_20260326T093132Z_BTC.md
  Run id        : r_20260326T093132Z_BTC | horizon: 3d
  Sanitized     : 2026-05-30 — no local absolute paths, API keys, tokens, or emails are present.
  Why included  : THE REAL MULTI-ROLE LLM RUN. 7 of 8 roles executed `prompt_driven via openai`
                  with real multi-second latencies (see Role Execution at the bottom). This is the
                  card that substantiates the "real multi-role LLM analysis" claim. The final_arbiter
                  fell back to deterministic on this run — stated honestly, not hidden.
  NOTE ON DATA  : Evidence is `stub` (0 citations) on this run. For genuinely FETCHED evidence
                  (12 captured citations), see research-card_real-evidence-12cites_BTC_2026-03-26.md.
-->

# BTC Research Report

## Executive Summary
- As of: 2026-03-26
- Horizon: 3 days
- Thesis: Assess multi-debater structure
- Final Decision: avoid
- Quant Score: 38 (low)
- Conclusion: The integrated crypto read stays avoid: score=38, regime=range_bound, MC/TVL=2.6154, funding=None. The system sees enough fragility to stay conservative rather than press for directional size.

## Crypto Market Structure
- Latest Close: 69997.757812
- 1d Return (%): -1.840032
- 30d Return (%): 2.998277
- Regime: bear
- Price vs SMA200 (%): -23.727673
- Realized Vol 30d: 52.738
- Volume Ratio: 0.8437

## Evidence And Coverage
- Evidence Status: stub
- Evidence Source: local_stub
- Evidence Citations: 0
- Run Mode: live_or_current
- Coverage Gaps:
- coinglass:missing_api_key

## Analyst Stack
- Technical: BTC currently trades below the 200-day SMA by over 23%, confirming a bear regime. RSI at 48 is neutral but above the bear market oversold threshold of 20, indicating no immediate oversold bounce. Volume ratio under 1 (0.84) signals weak breakout conviction; rallies in bear markets with weak volume often fail. Price is near the SMA20, with no significant deviation, so the market is not overextended. Halving cycle age at 706 days (~23 months) is past the typical 18-24 month peak window, implying higher reversal risk. Seasonality on Thursday is neutral. Coverage gaps, including missing real volume API, reduce confidence. Base case: Bitcoin remains range-bound to slightly bearish near-term, prone to pullbacks on rallies due to weak volume and extended cycle age. What would change the view: sustained volumes >1.5x average with RSI pushing above 55-65 resistance zone or reclaim above 200-day SMA would indicate a bullish shift. Risks: volume manipulation and missing volume info could mask true conviction, and macro correlation risks (SPX, DXY) are unassessed here. Uncertainty remains on volume quality and real catalyst impacts.
- DeFi: Current DeFi market metrics show nominally high TVL (~$530B) but an unusually elevated MC/TVL ratio (~2.6), pointing to significant price-driven valuation rather than organic capital accumulation. Stablecoin lending rates near 3.4% suggest moderate borrowing activity and subdued leverage appetite consistent with neutral market conditions. However, lack of stablecoin supply growth, user engagement, lending utilization, and cross-chain flow data limits ability to confirm sustainability and quality of liquidity. The risk of mercenary capital withdrawing when incentives end remains high, and overvaluation risk is elevated given the TC/TVL ratio. Without confirmation of user growth or robust fees, the ecosystem appears speculative and vulnerable to drawdowns. A shift towards sustained fresh capital inflows, valuation normalization, and usage growth would improve conviction. Currently, evidence is data-limited and leans cautious on DeFi exposure. Stablecoin supply growth details and dominance not provided, preventing clear inference on capital inflows/outflows; APY data suggests moderate borrowing demand but no direct flow confirmation.
- Derivatives: BTC derivatives data coverage is currently absent, notably missing coinglass API key access, which prevents analysis of critical metrics such as funding rates, open interest, liquidations, and basis premium. This data gap severely constrains the derivatives analyst's ability to assess market positioning, leverage, and risk environment. Consequently, we cannot form a confident directional stance or identify near-term stress signals specific to futures or perpetual swaps. Spot momentum is unusable in this instance and, in general, serves only as a weak proxy for derivatives-driven price action. Until derivatives data access is restored, trading conviction remains low and risk management should emphasize caution. Subsequent updates should prioritize acquiring and integrating funding rates and open interest metrics to allow meaningful crowding and liquidation analysis. No direct derivatives data available; spot momentum can only be used as a weak proxy and is currently unavailable
- News And Catalysts: Current evidence coverage is insufficient and categorized as a stub with critical data gaps including lack of Coinglass API access. Without actionable news or concrete catalysts, there is no basis for identifying any market-moving or sector-moving events for BTC over the 3-day horizon. This leaves the near-term outlook uncertain and untradeable based on supplied information.
- Bull Case: Momentum remains constructive, but needs confirmation. Lead point: Price close to 20-day SMA (within 0.5%) indicates consolidation and potential base building rather than breakdown.
- Bear Case: Coverage gaps and event uncertainty limit conviction. Lead point: BTC trades 23.7% below 200-day SMA with volume below average (0.84x), confirming a weak bear trend with low rally conviction.

## Debate Summary
- Bull Debate: Bull Analyst: Momentum remains constructive, but needs confirmation. While BTC is below the 200-day SMA, price proximity to the 20-day SMA suggests range-bound consolidation rather than freefall, and volumes are not collapsing, supporting base formation prior to any major up-move.
- Bear Debate: Bear Analyst: Coverage gaps and event uncertainty limit conviction. Proximity to 20-day SMA without volume expansion (volume ratio <1) does not confirm sustainable base formation; crypto breakouts typically fail 60-70% without volume confirmation. Weak volume warns of low conviction and potential for further downside.
- Aggressive Risk: Accept moderate risk given constructive local momentum near 20-day SMA but with tight stops and active monitoring for volume and derivatives data recovery before increasing size
- Conservative Risk: Defer size increases due to critical derivatives and stablecoin data gaps; maintain small or no new exposure until coverage restored and volatility confirms regime
- Neutral Risk: Maintain cautious stance with exposure capped per sizing rules, use ATR stops and monitor volume/RSI for regime shifts; avoid concentration amid data gaps and bear trend confirmation

## Decision Framework
- Key Factors: cautious (technical_analyst), coverage_gap (defi_fundamentals_analyst), insufficient_data (derivatives_analyst)
- Risk Bias: elevated
- Risk Summary: Position sizing should stay conservative until derivatives and DeFi coverage gaps are closed. Current quantitative score is 38 with low confidence, regime=range_bound, mc_tvl_ratio=2.6154, funding=None. Suggested sizing: Max 1-2% portfolio risk per trade (position size = risk budget / (ATR * multiplier)); sizing capped at 5% portfolio for BTC.
- Score Decision: avoid
- Decision Rationale: cautious, coverage_gap, insufficient_data, elevated, score=38

## Validation Loop
- Latest Review: pending
- Review Due: 2026-03-29T09:31:32.472337+00:00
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
- technical_analyst: prompt_driven via openai (15655 ms)
- defi_fundamentals_analyst: prompt_driven via openai (17795 ms)
- derivatives_analyst: prompt_driven via openai (10075 ms)
- news_analyst: prompt_driven via openai (5003 ms)
- bull_researcher: prompt_driven via openai (15420 ms)
- bear_researcher: prompt_driven via openai (22175 ms)
- risk_manager: prompt_driven via openai (16681 ms)
- final_arbiter: deterministic_fallback via deterministic (0 ms)
