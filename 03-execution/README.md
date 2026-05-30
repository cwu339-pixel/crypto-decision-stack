# 03 — Execution & Audit

*Source system: `defi_dd_copilot` (the only layer in this stack that touched real money).*

This is where a promoted idea stops being a thesis and becomes a settled trade on-chain — and, just as importantly, where every fill is written into an **audit ledger** that can be checked against the wallet later. The layer's job is not to make money. Its job is to **execute in tiny size and then tell the truth about what happened**, including when the answer is "this lost money."

## What actually ran

Tiny spot probes on Solana memecoins (CHILLGUY, POPCAT, SPX6900, PUNCH, …), sized at roughly **0.012 SOL per strategy entry** — small enough that the experiment cost is the tuition, not the bet. Execution is **quote-first**: a candidate is rejected *before* any transaction if the quote is unavailable, the route is missing, the quote is reference-only, or price impact is too high. Scheduled/wrapper strategy runs are forced paper-only (`DDC_ALLOW_LIVE_STRATEGY=0`); the live fills recorded here were placed deliberately, then reconciled against the wallet by an independent audit pass.

Two artifacts capture the result, both sanitized:

- **[`artifacts/live-trade-ledger_sanitized.md`](artifacts/live-trade-ledger_sanitized.md)** — the real-fill ledger, reconciled against the on-chain wallet. Headline: 6 records (3 closed, 3 still open), **realized −0.006012379 SOL**, and **marked net −4.88%** on total entry SOL if the open balances were sold at the snapshot quote.
- **[`artifacts/strategy-review_sanitized.md`](artifacts/strategy-review_sanitized.md)** — the per-strategy review that turns raw attempts into honest **evidence labels** (`no_alpha_yet`, `insufficient_live_sample`, `negative_expectancy_rug_dominated`, …). A label is evidence, **not** execution permission.

## The honest result: −4.88%, labeled `no_alpha_yet`

The live probe is **net −4.88%**. The ledger states verbatim:

> *"This is an audit ledger only. It does not imply any strategy has validated alpha."*

That sentence is the deliverable. Anyone can show a green equity curve; the engineering skill on display here is a system that **refuses to overclaim about itself**:

- The realized loss (−0.006012379 SOL) is dominated by a single manual `PUNCH` position (−5.61%), not by the gated strategies — and the ledger makes that decomposition visible instead of hiding it inside one P&L number.
- The live strategy sample is tiny (1–2 fills each), so the review labels every live strategy `insufficient_live_sample` rather than promoting a lucky CHILLGUY exit (+6.06%) into a "winning strategy."
- The highest-volume strategy (`migration_quality_score`, ~9.6k attempts, paper-only) is labeled `negative_expectancy_rug_dominated` — its eye-catching `MFE 1791.38%` sits next to `MAE −99.88%`, which is exactly the rug-dominated tail you would fool yourself with if you reported only the upside.

Intellectual honesty *is* the product. A reviewer can take the sanitized ledger, look up the wallet, and reconcile it. That falsifiability is the whole point of the Research → Decision → Execution → **Review** loop.

## A note on the number drifting (−4.84% vs −4.88%)

The **realized** loss is fixed. The **marked-to-market** figure moves run-to-run because 3 positions are still open and are re-quoted live each time the ledger regenerates (e.g. −4.88% on the 2026-05-29 snapshot used here, −4.84% on a later one). The sample committed here is the −4.88% snapshot to match the stack's headline number; the drift itself is logged honestly rather than frozen to a flattering value.

## Sanitization (this layer is the highest-security one)

These artifacts are derived and scrubbed. Specifically:

- **Wallet address → `<REDACTED_WALLET>`.** The real Solana wallet address is removed everywhere.
- **Token mint addresses → `first6…last4`** inside every `position_id=...` string (e.g. `Df6yfr…pump`), enough to show structure, not enough to be a clean copy-paste target.
- **No secrets are present or referenced.** No private key, seed phrase, mnemonic, keypair JSON, `.env`, or RPC URL containing an embedded key was copied into this repo. In the source system those secret files (e.g. `solana-keypair.json`, `.env`) **exist only locally and must never be committed**; this showcase repo's `.gitignore` additionally blocks `*keypair*`, `*secret*`, `*.key`, `.env*`, and `wallet*.json` as defense-in-depth.

## Limitations

- **No validated alpha.** This is an audit ledger, full stop. −4.88% over a handful of fills is not a strategy result — it is proof the pipeline can execute and reconcile, nothing more.
- **Tiny sample, tiny size.** 6 records and ~0.012 SOL entries give no statistical power. Every live strategy is correctly labeled `insufficient_live_sample`; none should be read as edge.
- **Marked, not fully realized.** 3 of 6 positions are still open, so −4.88% mixes realized losses with live marks that move with quotes and could worsen (or recover) on close.
- **Quote-impact and liquidity risk.** Memecoin exits can suffer slippage and thin liquidity that an entry quote understates; the marked figure assumes the snapshot quote is achievable, which is optimistic for size.
- **Survivorship of the venue, not the strategy.** Surviving the quote-first gate proves the trade was *executable*, not that the underlying signal was *predictive*.
- **Not live, not productized.** Consistent with the top-level stack status: framework QA stage, `live_use_allowed = false`. This layer demonstrates auditable execution discipline — not a deployable money-maker.
