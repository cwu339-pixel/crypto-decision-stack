<!--
ARTIFACT PROVENANCE
  Source system : crypto-research-agent (research layer)
  Source path   : <repo>/.benchmarks/btc/benchmark_summary.md
  Sanitized     : 2026-05-30 — no local absolute paths, API keys, tokens, or emails are present.
  Why included  : The AGGREGATE self-scoring scoreboard behind the honest-miss card. Contains the
                  literal McNemar significance gate (p < 0.1: PASS), the +4.49 pt 7d edge over the
                  random baseline, the 10/13 review hit rate, and the verbatim record of the call it
                  got wrong. This is the file the per-card "BTC Benchmark Snapshot" block summarizes.
-->

# BTC Research Benchmark

## Positioning
- Focus: BTC-first validation loop
- Preferred Horizon: 7d

## Benchmark Cases
- BTC 3d: accuracy 52.49% vs Baseline 48.77% (+3.72 pts), samples=1183
- BTC 7d: accuracy 53.94% vs Baseline 49.45% (+4.49 pts), samples=1179

## Convergence Status
- Overall: PASS
- Edge >= +3 pts from 2023: PASS
- 7d stable vs baseline: PASS
- McNemar p < 0.1: PASS
- Regime guard <= 4-week negative streak: PASS

## Review Loop
- Completed Reviews: 10/13
- Review Accuracy: 76.92%
- Latest Review: Initial decision was avoid. Observed forward return was 6.74% over the review horizon, so the call was incorrect.
