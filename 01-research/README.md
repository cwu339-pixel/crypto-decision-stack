# 01 · Research Layer

> Turn a market question into a **reproducible, auditable run** — and let the system grade its own past calls against a baseline, including the ones it got wrong.

*(Source system: `crypto-research-agent`. This folder is a sanitized, portfolio-grade slice of that repo; it links to real run artifacts, not mockups.)*

This is the first stage of the [crypto-decision-stack](../README.md) loop (**Research → Decision → Execution → Review**). Its job is to convert a thesis into a structured **research card** with explicit coverage gaps and a scored decision — and then to schedule a post-horizon review that checks whether that decision was actually right.

Most "AI crypto research" tools stop at a confident paragraph. This layer is built around the opposite discipline: **every call is dated, scored, and later marked correct or incorrect against a random-walk baseline, with a significance test gating any claim of edge.**

---

## What this layer does

A single run flows through a fixed, inspectable pipeline:

```
thesis
  └─▶ data snapshot      OpenBB price history + DefiLlama TVL/yield (raw payloads stored)
        └─▶ features      normalized: regime, price-vs-SMA200, realized vol, MC/TVL, volume ratio
              └─▶ evidence  open_deep_research pack → citations  (graceful fallback to local/stub)
                    └─▶ multi-role LLM analysis   8 roles (see below)
                          └─▶ scored decision     scorecard → buy/hold/avoid + failure guard
                                └─▶ research card  rendered .md with coverage gaps + rationale
                                      └─▶ review    scheduled post-horizon; scores itself vs baseline
```

Every stage writes an artifact (raw snapshot, provenance log, feature summary, evidence pack, role memos, research card, completed review). A run is reproducible from its stored inputs; nothing is a black-box chat reply.

The mainline is deliberately scope-locked to **BTC**, horizons **3d / 7d**, loop **run → review → benchmark** — a `LIMITED_GO` posture chosen to harden stability and evidence quality before any multi-asset expansion.

---

## The multi-role analyst stack

Eight roles run per analysis, in two tiers. The design is closer to a crypto analyst desk than a generic "ask the model" prompt — each first-order role is anchored to crypto-native structure, not equities heuristics.

**First-order analysts** (read the data, write a memo):
- `technical_analyst` — crypto regime rules: halving-cycle age, volatility regime, price-vs-SMA200 boundaries, support/resistance.
- `defi_fundamentals_analyst` — TVL, stablecoin yields, MC/TVL ratio (capital quality, not price-driven valuation).
- `derivatives_analyst` — funding / open interest / liquidation / basis structure (CoinGlass adapter; degrades gracefully when the feed is absent).
- `news_analyst` — catalyst quality, token-unlock logic, regulatory and macro spillover.

**Second-order decision roles** (argue, then decide):
- `bull_researcher` / `bear_researcher` — adversarial debate over the same evidence.
- `risk_manager` — aggressive / conservative / neutral risk lenses → sizing posture.
- `final_arbiter` — reconciles the debate into one call.

Each role's execution mode is recorded **per run** in the card's *Role Execution* block — `prompt_driven via openai` (real LLM call, with latency) or `deterministic_fallback` (rule-based). See the **Limitations** section on why this distinction is load-bearing.

---

## The self-scoring review loop (the McNemar part)

When a card is written, a review task is scheduled for the end of its horizon. At review time the system:

1. fetches the realized forward return for the asset/horizon,
2. labels its own prior decision **`correct`** or **`incorrect`**,
3. updates an aggregate benchmark that compares the system's hit rate against a **naive baseline** (random-walk / always-default), and
4. runs a **McNemar test** on the paired correct/incorrect outcomes to ask whether the difference vs baseline is statistically real, not noise.

Promotion of any "we have an edge" claim is **gated** on convergence (all must pass):

| Gate | Current status |
|---|---|
| Edge ≥ +3 pts from the 2023-start window | PASS |
| 7d beats baseline on monthly **and** quarterly windows | PASS |
| McNemar `p < 0.1` | PASS (3d p = 0.0796, 7d p = 0.0338) |
| Regime guard: no > 4-week negative-edge streak | PASS |

Current aggregate snapshot (`artifacts/btc-benchmark-summary.md`):

- **BTC 3d:** 52.49% vs baseline 48.77% (**+3.72 pts**), n = 1183
- **BTC 7d:** 53.94% vs baseline 49.45% (**+4.49 pts**), n = 1179
- Review loop: **10/13** completed reviews correct (76.92%)

There is also a live **failure guard** on the decision path: fragile `hold` calls are downgraded to `avoid` while convergence is unproven, and low-confidence / incomplete-evidence / off-preferred-horizon runs are treated defensively. The card shows both the baseline comparison and whether the guard fired.

---

## It records its own wrong calls (read this one)

The headline property of this layer is that **it writes down its losses in the same artifact as the call.**

See **[`artifacts/research-card_honest-miss_BTC_2026-03-31.md`](artifacts/research-card_honest-miss_BTC_2026-03-31.md)**:

- On 2026-03-31 the system rated BTC **AVOID** over a 7d horizon (quant score 38, `bear_trend` regime, derivatives feed missing).
- BTC then returned **+6.74%**.
- At review time the loop scored its own decision verbatim:

  > `Decision outcome: incorrect`
  > `Observed forward return (%): 6.73513`
  > `Review Summary: Initial decision was avoid. Observed forward return was 6.74% over the review horizon, so the call was incorrect.`

- That same miss is folded into the aggregate without being hidden — the card still reports the loop at 10/13 and the 7d edge at +4.49 pts, and the [benchmark summary](artifacts/btc-benchmark-summary.md) logs this exact call as its "Latest Review."

This is the point of the whole stack: a research system you can trust is one that **publishes the times it was wrong** and still holds up against its baseline.

---

## Artifacts in this folder

All are **real runs**, sanitized (see below). Each carries a provenance header mapping it back to its `<repo>/...` source path.

| File | What it proves | Mode (honest) |
|---|---|---|
| [`research-card_honest-miss_BTC_2026-03-31.md`](artifacts/research-card_honest-miss_BTC_2026-03-31.md) | The self-scoring review loop labels its own call **`incorrect`** after BTC ran +6.74%. | All 8 roles `deterministic_fallback` (no API key this run). Showcases the **review loop**, not the LLM debate. |
| [`research-card_real-llm-debate_BTC_2026-03-26.md`](artifacts/research-card_real-llm-debate_BTC_2026-03-26.md) | The genuine **multi-role LLM** stack: 7/8 roles `prompt_driven via openai` with real multi-second latencies. | `final_arbiter` fell back to deterministic; evidence was `stub` (0 citations). Stated, not hidden. |
| [`research-card_real-evidence-12cites_BTC_2026-03-26.md`](artifacts/research-card_real-evidence-12cites_BTC_2026-03-26.md) | **Real fetched evidence**: `open_deep_research_local`, 12 captured citations (not a stub); 2 roles also `prompt_driven`. | Remaining roles `deterministic_fallback`. |
| [`btc-benchmark-summary.md`](artifacts/btc-benchmark-summary.md) | The aggregate scoreboard: McNemar PASS, +4.49 pt 7d edge, 10/13 hit rate, verbatim record of the wrong call. | Aggregate over the full BTC sample. |

No single run does everything well. The honest move is to show the **best run for each claim separately** rather than imply one perfect run — which is also why the modes are spelled out in every header.

---

## Limitations (P0 — read before trusting any number)

This is a **framework-QA-stage research system**, not a productized alpha engine. Concretely:

- **No proven alpha.** The +3.72 / +4.49 pt edges are early evidence of a usable *risk filter*, not a durable trading edge. The completed-review sample (13) is tiny; the McNemar pass (7d p = 0.0338) is suggestive, not conclusive. Treat the benchmark as a baseline-relative sanity check, not a P&L promise.
- **Many runs fall back to deterministic.** When no LLM API key is configured, roles run as `deterministic_fallback` (0 ms, rule-based) — **not** real LLM analysis. The honest-miss card above is entirely deterministic. Only `prompt_driven via openai` lines (with real latencies) represent the multi-role LLM claim, and even the best showcased run has the `final_arbiter` falling back.
- **Evidence is sometimes a stub.** The evidence layer prefers `open_deep_research` but degrades to local-fallback or stub; stub runs carry **0 citations** and a recorded fallback reason. Only the 12-citation card demonstrates genuinely fetched evidence.
- **Derivatives coverage is partial.** The CoinGlass feed was unavailable in these runs (`coinglass:missing_api_key` appears as an explicit coverage gap), so derivatives conviction is constrained — by design the system flags this rather than faking it.
- **BTC-only, 3d/7d only.** Multi-asset and other horizons are out of scope at this stage. Historical replay is strict for price but limited for DeFi/evidence history.
- **Not an auto-trading system.** This layer produces research cards and reviews. Action, sizing, and invalidation are hard-constrained downstream in [`02-decision/`](../02-decision/); real-capital execution lives in [`03-execution/`](../03-execution/), behind a promotion gate that stays closed until evidence is real.

The deliverable here is **engineering discipline against self-deception** — explicit baselines, a significance test, visible coverage gaps, mode transparency, and written failure records — not a claim that the model beats the market.

---

## Sanitization note

Every copied artifact was scanned and is free of local absolute paths, API keys, tokens, and emails. Original source paths are preserved only as `<repo>/...`-prefixed references in each file's provenance header. One diagnostic string is **intentionally retained** in the honest-miss card — `Evidence Fallback Detail: OpenAIError: ... OPENAI_API_KEY environment variable` — because it documents *why* the run fell back and contains **no secret value**.
