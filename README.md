# crypto-decision-stack

![stage](https://img.shields.io/badge/stage-P0_framework_QA-orange)
![live use](https://img.shields.io/badge/live__use-false-critical)
![claim](https://img.shields.io/badge/claim-framework_QA,_not_alpha-lightgrey)
![license](https://img.shields.io/badge/license-MIT-blue)
![python](https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white)

> An auditable, falsifiable loop for crypto trade ideas:
> **Research → Decision → Execution → Review** — engineered to catch its own mistakes.

Most "AI crypto" tools stop at a confident chat message and never tell you whether they were right. This stack is the opposite. It is built around one principle: **a trade idea must be reproducible, gated, executed in small size, and then scored against a baseline — including writing down every time it was wrong.**

It is assembled from three real systems I built and ran — each validated *independently*, and not yet wired into a single end-to-end trace (see [Honest status](#honest-status-this-section-is-the-point) before reading the diagram as a live pipeline).

## TL;DR (30-second read)

| Layer | What it proves | Honest status |
|---|---|---|
| **01 · Research**<br/>`crypto-research-agent` | Reproducible multi-role LLM research with a review loop that **scores its own calls** against a baseline — BTC McNemar **PASS**, 7d **+4.49 pts**, hit rate **10/13**, one call self-labeled `incorrect`. | Many runs fall back to deterministic; no proven alpha. |
| **02 · Decision**<br/>`crypto-multi-debater` | Decision cards that hard-bound *action / size / invalidation / review*, behind a promotion gate where **gate rules outrank the LLM score**. | `9 / 30` paper reviewed; `live_use_allowed = false`. |
| **03 · Execution**<br/>`defi_dd_copilot` | A tiny **real-money** Solana probe with an audit ledger a reviewer can reconcile against the wallet. | Net **−4.88%**, labeled `no_alpha_yet`, audit-only. |

```mermaid
flowchart LR
    Q(["trade idea"]) --> R["01 · Research<br/>multi-role LLM + self-scoring review"]
    R --> D["02 · Decision<br/>decision card + promotion gate"]
    D --> X["03 · Execution<br/>tiny real-money probe + audit ledger"]
    X --> V["Review<br/>McNemar vs naive baseline"]
    V -.->|"records its own wrong calls"| R
```

> The diagram is the **target architecture** the three systems converge toward — not a single executed trace yet. See [Honest status](#honest-status-this-section-is-the-point).

## The three layers

- **[01-research/](01-research/)** — reproducible multi-role research runs with a self-scoring review loop. *(source system: crypto-research-agent)*
- **[02-decision/](02-decision/)** — decision cards that hard-constrain action / size / invalidation / review, behind a promotion gate. *(source system: crypto-multi-debater)*
- **[03-execution/](03-execution/)** — tiny real-capital probes on Solana with a full audit ledger. *(source system: defi_dd_copilot)*

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for the layer hand-offs and **[case-study.md](case-study.md)** for the end-to-end story.

## Honest status (this section is the point)

- **Not live, not productized.** Stage P0 framework QA. `live_use_allowed = false`.
- **No proven alpha.** Paper sample is small; the real-money probe is net **−4.88%**, and the audit ledger states verbatim that it does not imply validated alpha.
- **Three independent systems, not one executed trace yet.** Research ran on BTC, Decision on ZEC/DOGE, Execution on Solana memecoins — they share one design discipline, but no single idea has flowed Research → Execution end to end. The diagram above is the architecture they converge toward; building the first true cross-layer trace is the explicit next step.
- The deliverable here is **engineering discipline against self-deception** — explicit baselines, significance tests, written failure records, and gates that block promotion until evidence is real. Not a P&L claim.

## Who this is for

Crypto quant / research / DeFi-risk teams evaluating whether someone can take an idea from hypothesis → audited, real-capital execution → honest review, without fooling themselves.

**A note on verification.** The source systems are private (they hold live keys and wallet context), so this repo shows **sanitized artifacts from real runs**, not the running code — I'm happy to walk through the live systems, or a reproduction, privately.

*Portfolio showcase, assembled 2026-05. Each layer links to real, sanitized artifacts.*
