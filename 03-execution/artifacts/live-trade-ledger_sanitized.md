# Live Trade Ledger (SANITIZED SAMPLE)

> Sanitized copy of a real audit ledger from the execution layer.
> The wallet address has been redacted to `<REDACTED_WALLET>` and token mint
> addresses inside `position_id=...` have been truncated to `first6…last4`.
> No private keys, RPC URLs, or balances tied to identity are present.
> This is one snapshot; the marked-to-market figure drifts run-to-run with live quotes.

- Generated at: `2026-05-29T17:47:26.390407+00:00`
- Wallet checked: `<REDACTED_WALLET>`
- Records: `6` closed=`3` open=`3`
- Realized net SOL: `-0.006012379`
- Marked net SOL if open balances sold now: `-0.008795758`
- Marked net pct on total entry SOL: `-4.88%`

This is an audit ledger only. It does not imply any strategy has validated alpha.

| Source | Symbol | Strategy | Status | Entry SOL | Exit/Quote SOL | Net SOL | Net % | Notes |
|---|---:|---|---|---:|---:|---:|---:|---|
| manual_report | PUNCH | manual_punch | closed_manual | 0.120200000 | 0.113451185 | -0.006748815 | -5.61% |  |
| strategy_journal | CHILLGUY | chillguy_streak_bounce | closed_live | 0.012000000 | 0.012726904 | 0.000726904 | 6.06% | position_id=chillguy_streak_bounce:Df6yfr…pump:1776250880:d50472 |
| strategy_journal | SPX6900 | spx6900_rsi_bounce | closed_live | 0.012000000 | 0.012009532 | 0.000009532 | 0.08% | position_id=spx6900_rsi_bounce:J3NKxx…3KFr:1776521022:00ba84 |
| strategy_journal | CHILLGUY | chillguy_streak_bounce | open_no_exit_live | 0.012000000 | 0.010296363 | -0.001703637 | -14.20% | position_id=chillguy_streak_bounce:Df6yfr…pump:1776585670:85e229; balance=80.290873; quote_impact=0.0050130624564139158564626293 |
| strategy_journal | SPX6900 | spx6900_rsi_bounce | open_no_exit_live | 0.012000000 | 0.012291072 | 0.000291072 | 2.43% | position_id=spx6900_rsi_bounce:J3NKxx…3KFr:1776585774:fb35ef; balance=3.08676031; quote_impact=0.0046305991771956251324269397 |
| strategy_journal | POPCAT | popcat_rsi_bounce | open_no_exit_live | 0.012000000 | 0.010629186 | -0.001370814 | -11.42% | position_id=popcat_rsi_bounce:7GCihg…W2hr:1776585811:86fee7; balance=16.797997685; quote_impact=0.0012741831765452493401409745 |
