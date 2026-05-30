# Architecture

This repo is designed as **one loop, assembled from three independently-built
systems**. A crypto trade idea is meant to flow
**Research → Decision → Execution → Review**, with the Review stage feeding a
correction signal back into Research — including a written record of every call
that turned out to be wrong. The goal is an auditable, falsifiable pipeline, not
a P&L claim. Status is stage **P0** (`live_use_allowed = false`).

> **Honest scope (read before the diagram).** Today the three layers are
> validated *separately* — Research on BTC, Decision on ZEC/DOGE, Execution on
> Solana memecoins — and share one design discipline, **not yet one execution
> trace**. The diagram below is the target architecture these systems converge
> toward; it is not a claim that a single idea has already flowed Research →
> Execution end to end. Every artifact in this repo is real and from its own
> layer's runs. (Building the first true cross-layer trace is the explicit next
> step.)

## The loop

```mermaid
flowchart LR
    Q([market question]) --> R

    subgraph R["01 · RESEARCH — crypto-research-agent"]
        direction TB
        R1[multi-role LLM analysis<br/>technical · DeFi · derivatives · catalyst]
        R2[adversarial debate<br/>bull / bear / risk → arbiter]
        R3[research card<br/>data snapshot · evidence · coverage gaps]
        R1 --> R2 --> R3
    end

    subgraph D["02 · DECISION — crypto-multi-debater"]
        direction TB
        D1[decision card<br/>action · size · invalidation · review date]
        D2{{promotion gate<br/>scorecard + McNemar}}
        D3[paper book<br/>blocks live until evidence is real]
        D1 --> D2 --> D3
    end

    subgraph X["03 · EXECUTION — defi_dd_copilot"]
        direction TB
        X1[tiny real-money probe<br/>Solana · capped size]
        X2[audit ledger<br/>tx hashes · fills · net result]
        X1 --> X2
    end

    subgraph V["REVIEW"]
        direction TB
        V1[fetch realized forward return<br/>at the scheduled horizon]
        V2[self-label call<br/>correct / incorrect]
        V3[McNemar vs naive baseline<br/>hit rate · significance gate]
        V1 --> V2 --> V3
    end

    R3 -->|research card| D1
    D3 -->|promoted idea| X1
    X2 -->|outcomes| V1

    V3 -.->|"records its own wrong calls →<br/>calibration back into Research"| R1

    classDef stage fill:#0d1117,stroke:#30363d,color:#c9d1d9;
    class R,D,X,V stage;
```

## How the layers hand off

**Research card → Decision card + gate.** Layer 01 (`crypto-research-agent`)
turns a single market question into a reproducible run: a data snapshot,
multi-role LLM analysis (technical, DeFi, derivatives, news/catalyst) that
adversarially debates bull-vs-bear-vs-risk before an arbiter, and a **research
card** that prints its own coverage gaps instead of hiding them. That card is the
only thing that crosses into Layer 02 (`crypto-multi-debater`), which refuses to
treat it as a free-text suggestion. The research card is compiled into a
**decision card** that hard-constrains four fields — *action*, *size*,
*invalidation*, *review date* — and then must clear a **promotion gate**: a
scorecard plus a McNemar significance check against a baseline. Low-confidence or
thin-evidence runs are downgraded defensively, and nothing reaches real capital
while the gate is blocked (`live_use_allowed = false`). The gate's working memory
is a **paper book** that accumulates the track record the gate is later judged on.

**Decision card + gate → Execution + ledger.** Only a *promoted* decision card is
allowed to touch money, and even then only as a deliberately small probe. Layer 03
(`defi_dd_copilot`) executes capped real-capital positions on Solana purely to
exercise the execution plumbing end-to-end — wallet, routing, settlement — and
writes every step to an **audit ledger**: transaction hashes, fills, and the net
result. The ledger is intentionally blunt about what it is. The probe ran net
**−4.88%** across 6 positions, and the ledger states verbatim that this *does not
imply any strategy has validated alpha*. The execution layer's job is to prove the
pipe is real and auditable, not to make money.

**Execution → Review → McNemar → calibration back to Research.** Each call carries
a scheduled review horizon. At horizon, the Review stage fetches the realized
forward return, **labels the original call `correct` or `incorrect`**, and
benchmarks accuracy against a naive baseline using a **McNemar** significance gate.
This is where the loop closes and where the design earns its keep: on the decision
layer's convergence gate, BTC 7d scored **53.94%** vs **49.45%** baseline
(**+4.49 pts**) and BTC 3d **52.49%** vs **48.77%** (**+3.72 pts**), with the
McNemar gate reading **PASS** and a review hit rate of **10/13** — explicitly
logged as *framework-QA evidence, not an alpha claim*. Critically, the misses are
recorded in writing too: on **2026-03-31** the system issued **AVOID** on BTC over
a 7-day horizon, the realized return came in at **+6.74%**, and the review verdict
was self-labeled **`incorrect`**. That written record of being wrong — fed back as
a calibration signal into the research roles and scorecard — is the feedback arrow
in the diagram and the whole reason the stack exists.
