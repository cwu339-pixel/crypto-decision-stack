<!--
ARTIFACT PROVENANCE
  Source system : crypto-research-agent (research layer)
  Source path   : <repo>/research_cards/2026-03-31/BTC_r_20260331T065421Z_BTC_H7.md
  Run id        : r_20260331T065421Z_BTC | horizon: 7d
  Sanitized     : 2026-05-30 — no local absolute paths, API keys, tokens, or emails are present.
                  The "Evidence Fallback Detail" line below is a verbatim audit string (no secret value)
                  and is kept intentionally because it documents WHY the run fell back.
  Why included  : THE HONEST MISS. The system called AVOID; BTC then returned +6.74% over the
                  7d horizon, and the review loop scored its own past call `incorrect`.
  NOTE ON MODE  : All 8 roles ran as `deterministic_fallback` (no LLM API key in this run, 0 ms).
                  This card showcases the self-scoring REVIEW loop, not the real-LLM debate.
                  For the genuine prompt_driven multi-role stack, see research-card_real-llm-debate_BTC_2026-03-26.md.
-->

# BTC Trading Decision — AVOID

Rating: AVOID

## Executive Summary
- As of: 2026-03-31 | Horizon: 7d | Thesis: Daily BTC multi-horizon research check
- Action: Avoid BTC over 7d horizon. The integrated crypto read stays avoid: score=38, regime=bear_trend, MC/TVL=2.5697, funding=None. The system sees enough fragility to stay conservative rather than press for directional size.
- Entry: Avoid entry. Conditions do not support a long position.
- Position Sizing: Risk 0.5–1% of portfolio per trade. Size so 1 ATR stop = that dollar risk amount. Cap total tactical exposure at 0% of portfolio.
- Stops: Initial stop = 1× ATR below entry. Hard structural stop: daily close below SMA50 on expanding volume. If ATR data available: size so 1 ATR stop equals 0.5–1% of portfolio equity.
- Targets: none (avoid/hold posture)
- Quant Score: 38 (low)

## Investment Thesis
Net call: avoid over the next 7 days. The quantitative stack prints 38 with low confidence, and the combined read still looks more like risk control than a clean offensive entry.

## Debate Summary
- Bull Debate: Bull Analyst: Momentum remains constructive, but needs confirmation. Missing derivatives data does not automatically invalidate price resilience.
- Bear Debate: Bear Analyst: Coverage gaps and event uncertainty limit conviction. Without derivatives confirmation the move could be fragile.
- Aggressive Risk: Aggressive Analyst: Technical momentum and a score of 38 leave room to press for upside if the regime (bear_trend) stabilizes. Waiting for every feed to clear can mean missing the move.
- Conservative Risk: Conservative Analyst: Coverage gaps and incomplete derivatives visibility dominate the risk picture. Funding=None and gaps=['coinglass:missing_api_key'] do not justify leaning in.
- Neutral Risk: Neutral Analyst: The aggressive case is directionally understandable, but the conservative case is stronger until confirmation improves. Limited size or avoidance remains the balanced posture.

## Hard Rules
- If Daily close below SMA50 on expanding down-volume with MACD turning negative → Immediate full exit; reassess for short setup
- If 5+ consecutive daily closes above 200-SMA with rising MACD and stablecoin inflows confirmed → Upgrade to longer-term Buy at full size
- Tactical Alternative: For conservative mandates: use defined-loss call spreads (premium ≤ 0.5% of portfolio) instead of spot exposure. If spot, reduce single-trade risk to 0.25% and widen stops to 1.5× ATR.

## Analyst Stack
- Technical: BTC still looks bear_trend: momentum has improved, but spot remains -25.593585% away from the 200-day trend and needs follow-through above nearby resistance. Key levels: support 65379.11, resistance 69423.18.
- DeFi: DeFi internals are mixed: MC/TVL sits at 2.5697, while stablecoin yield changes remain mild. That is enough to avoid a hard bearish read, but not enough to call broad-based capital expansion. Stablecoin median APY is 3.2451; 7d APY change is 0.0249; MC/TVL ratio is 2.5697.
- Derivatives: CoinGlass-derived positioning is unavailable, so derivatives conviction remains constrained. Only weak proxy because derivatives data is absent.
- News And Catalysts: Headline and catalyst coverage is stub; nothing clearly breaks the setup, but the event map is still incomplete. Top flagged risk: External catalyst coverage is preliminary..
- Bull Case: Momentum remains constructive, but needs confirmation. Lead point: Short-term momentum remains constructive.
- Bear Case: Coverage gaps and event uncertainty limit conviction. Lead point: Coverage gaps make the upside thesis unverifiable.

## Crypto Market Structure
- Latest Close: 67401.148438
- 1d Return (%): 1.064159
- 30d Return (%): -1.998817
- Regime: bear
- Price vs SMA200 (%): -25.593585
- Realized Vol 30d: 50.0863
- Volume Ratio: 0.9454

## Evidence And Coverage
- Evidence Status: stub
- Evidence Source: local_stub
- Evidence Citations: 0
- Evidence Fallback Reason: evidence_collection_error
- Evidence Fallback Error Type: OpenAIError
- Evidence Fallback Detail: OpenAIError: The api_key client option must be set either by passing api_key to the client or by setting the OPENAI_API_KEY environment variable
- Run Mode: live_or_current
- Coverage Gaps:
- coinglass:missing_api_key

## Decision Framework
- Key Factors: cautious (technical_analyst), coverage_gap (defi_fundamentals_analyst), insufficient_data (derivatives_analyst)
- Risk Bias: elevated
- Risk Summary: Position sizing should stay conservative until derivatives and DeFi coverage gaps are closed. Current quantitative score is 38 with low confidence, regime=bear_trend, mc_tvl_ratio=2.5697, funding=None. Suggested sizing: quarter.
- Score Decision: avoid
- Baseline Decision: avoid
- Guard Triggered: no
- Guard Reasons: low_confidence, coverage_gaps, evidence_incomplete
- Decision Rationale: cautious, coverage_gap, insufficient_data, elevated, score=38

## Validation Loop
- Latest Review: completed
- Review Due: 2026-04-07T00:00:00+00:00
- Reviewed At: 2026-04-09T02:49:09.022891+00:00
- Decision outcome: incorrect
- Observed forward return (%): 6.73513
- Review Summary: Initial decision was avoid. Observed forward return was 6.74% over the review horizon, so the call was incorrect.
- BTC Benchmark Snapshot:
- Preferred Horizon: BTC 7d
- Convergence Status: PASS
- BTC 3d: accuracy 52.49% vs baseline 48.77% (+3.72 pts)
- BTC 7d: accuracy 53.94% vs baseline 49.45% (+4.49 pts)
- Review hit rate: 10/13

## Execution Diagnostics
- Workflow Status:
- data_collection: completed
- feature_engineering: completed
- evidence_collection: completed
- multi_role_analysis: completed
- decisioning: completed
- review_loop: scheduled
- Role Execution:
- technical_analyst: deterministic_fallback via deterministic (0 ms)
- defi_fundamentals_analyst: deterministic_fallback via deterministic (0 ms)
- derivatives_analyst: deterministic_fallback via deterministic (0 ms)
- news_analyst: deterministic_fallback via deterministic (0 ms)
- bull_researcher: deterministic_fallback via deterministic (0 ms)
- bear_researcher: deterministic_fallback via deterministic (0 ms)
- risk_manager: deterministic_fallback via deterministic (0 ms)
- final_arbiter: deterministic_fallback via deterministic (0 ms)
