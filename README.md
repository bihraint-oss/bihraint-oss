# Chengze Gu

**Agents under uncertainty — measurable decision systems for partial information, distribution shift, and tool failure.**

I'm an undergraduate AI student interested in multi-agent systems, evaluation, and reliable agent infrastructure. I prefer projects with a frozen protocol, strong baselines, raw results, uncertainty estimates, and a command that reproduces the claim.

## Selected work

### [Strategic Agent Bench](https://github.com/bihraint-oss/strategic-agent-bench)

[![CI](https://github.com/bihraint-oss/strategic-agent-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/bihraint-oss/strategic-agent-bench/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/bihraint-oss/strategic-agent-bench)](https://github.com/bihraint-oss/strategic-agent-bench/releases/tag/v0.1.0)

An exact full-tree benchmark for a concrete question: how much value can an agent gain by learning a non-equilibrium opponent while keeping its incremental security gap, measured relative to the same finite-iteration CFR+ reference, inside a declared budget?

| Evidence | v0.1.0 |
| --- | --- |
| Domain | Bayesian opponent modeling × imperfect-information games × risk-bounded adaptation |
| Baselines | finite-iteration CFR+, posterior best response, unrestricted oracle best response, privileged safe-oracle path |
| Frozen evaluation | OpenSpiel Kuhn + Leduc; 8 synthetic opponent mixtures committed before evaluation; both seats; 3 seeds; 3,072 rows |
| Learning result | 0→50 observations increased safe gain by **38.0%–75.5%** across **all four** pre-specified game × risk-budget cells |
| Uncertainty | every paired opponent-clustered 95% CI for the absolute 0→50 change was above zero |
| Safety | **0/768** `safe_posterior_br` budget violations under exact best-response tree evaluation |
| Reproduction | `make reproduce-small`; exact run source tagged `frozen-v0.1-run` |

[Full report](https://github.com/bihraint-oss/strategic-agent-bench/blob/v0.1.0/artifacts/frozen-v0.1/REPORT.md) · [raw results](https://github.com/bihraint-oss/strategic-agent-bench/releases/tag/v0.1.0) · [claim gate](https://github.com/bihraint-oss/strategic-agent-bench/blob/v0.1.0/CLAIM_GATE.md) · [protocol](https://github.com/bihraint-oss/strategic-agent-bench/blob/v0.1.0/docs/experiment_protocol.md)

![Safe gain versus opponent observations](https://raw.githubusercontent.com/bihraint-oss/strategic-agent-bench/v0.1.0/artifacts/frozen-v0.1/observations.png)

The result is intentionally scoped to related-family simulated opponents and centralized simulator logs. It is not a claim about human players, no-limit hold'em, real-money profitability, or real-time assistance.

### [TxCrashBench](https://github.com/bihraint-oss/txcrash-bench)

[![CI](https://github.com/bihraint-oss/txcrash-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/bihraint-oss/txcrash-bench/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/bihraint-oss/txcrash-bench)](https://github.com/bihraint-oss/txcrash-bench/releases/tag/v0.1.0)

A transactional tool-agent runtime benchmark for unknown outcomes, partial commits, compensation, schema drift, and process death—evaluated with hidden service ledgers and real `SIGKILL`/restart cuts.

| Evidence | v0.1.0 |
| --- | --- |
| Domain | tool-agent reliability × transaction semantics × fault injection × crash recovery |
| Baselines | retry-only, idempotent retry, journal reconciliation, durable saga, feature ablations, checkpoint replay |
| Frozen evaluation | 3 fixed workflow templates; 192 parameterized task clusters; 5 predeclared paired seed repetitions; 12 profiles; 8 methods; **92,160 rows** |
| Pre-specified result | `txagent` **5,760/5,760** vs durable saga **4,800/5,760** evaluator-approved outcomes: **+16.67 pp**, paired task-cluster bootstrap 95% CI **[+16.67, +16.67] pp** |
| Decomposition | the full aggregate gap versus `durable_saga` came from item-level partial-commit recovery (**960/960 vs 0/960**); the other 5 forced families tied |
| Process-crash result | 768 real `SIGKILL`/restart episodes; at the post-commit cut, `txagent` was crash-consistent **192/192** with **0/192** duplicates, while checkpoint replay was **0/192** crash-consistent with **192/192** duplicates |
| Safety + clean path | **0/11,520** duplicate-irreversible `txagent` episodes (0/192 clusters; one-sided binomial 95% cluster upper bound 1.55%); `txagent` and `durable_saga` were both 100% clean with 4.00 mean calls |
| Reproduction | `make reproduce-frozen`; exact run source tagged `frozen-v0.1-run`; release assets have archive-level SHA-256 checksums |

[Result card](https://github.com/bihraint-oss/txcrash-bench/blob/v0.1.0/RESULTS.md) · [full report](https://github.com/bihraint-oss/txcrash-bench/blob/v0.1.0/artifacts/frozen-v0.1/REPORT.md) · [raw evidence](https://github.com/bihraint-oss/txcrash-bench/releases/tag/v0.1.0) · [protocol](https://github.com/bihraint-oss/txcrash-bench/blob/v0.1.0/docs/protocol.md)

![Crash-consistency result](https://raw.githubusercontent.com/bihraint-oss/txcrash-bench/v0.1.0/artifacts/frozen-v0.1-crash/crash-results.png)

The forced fault cells are deterministic coverage challenges, so the zero-width interval is not a production-reliability interval. `crash-consistent` is a benchmark-local predicate for this POSIX/SQLite matrix, not a general exactly-once claim.

### [EventFactorBench](https://github.com/bihraint-oss/event-factor-bench)

[![CI](https://github.com/bihraint-oss/event-factor-bench/actions/workflows/ci.yml/badge.svg)](https://github.com/bihraint-oss/event-factor-bench/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/bihraint-oss/event-factor-bench)](https://github.com/bihraint-oss/event-factor-bench/releases/tag/v0.2.0)

A shape-constrained probability-factor benchmark on Polymarket threshold ladders, with a public snapshot, chronological holdout, calibrated baselines, dependence-aware inference, and cross-platform deterministic verification.

| Evidence | v0.2.0 |
| --- | --- |
| Domain | prediction markets × statistical calibration × shape-constrained factors × reproducible data engineering |
| Public snapshot | **67,156 rows**, **1,877 events**, **33,784 markets**, 43 UTC days; exact data and collector-provenance hashes published |
| Baselines | raw CLOB reference, label-free PAV, event-balanced Platt, event-balanced beta, beta + PAV |
| Holdout result | on **597 events across 14 unseen UTC days**, PAV reduced 30-minute event-macro Brier loss **0.08587 → 0.06251: −27.20%** |
| Uncertainty | paired 10,000-resample UTC-day/event bootstrap 95% CI for the absolute Brier reduction: **[0.02137, 0.02559]** |
| Structural result | **1,596 → 0** monotonicity-violation edges; Bitcoin and Ethereum subgroup reductions were both positive |
| Reproduction | `make verify-api-release`; **371 tests**, **93%+ coverage** on macOS/Linux; cross-platform result JSON normalized for deterministic verification |

[Result card](https://github.com/bihraint-oss/event-factor-bench/blob/v0.2.0/RESULTS.md) · [public dataset](https://github.com/bihraint-oss/event-factor-bench/releases/tag/v0.2.0) · [benchmark card](https://github.com/bihraint-oss/event-factor-bench/blob/v0.2.0/BENCHMARK_CARD.md) · [reporting limits](https://github.com/bihraint-oss/event-factor-bench/blob/v0.2.0/CLAIM_GATE.md)

![Holdout event-macro Brier loss](https://raw.githubusercontent.com/bihraint-oss/event-factor-bench/v0.2.0/results/gamma_snapshot_v0.2/holdout_brier.svg)

Outcomes are retrospective terminal Gamma `outcomePrices` labels, not independently verified Polygon payouts. The benchmark measures probability quality—not realized P&L, tradable alpha, fills, fees, slippage, latency, or market impact.

## Current private build

**Evolith Town** is an AI learning-system prototype spanning assessment, generated courses, mentor and peer agents, growth memory, project workflows, and a React/Fastify/FastAPI service stack. I keep it separate from selected public work until an independently reproducible evaluation slice is ready.

## Working standard

- Commit the protocol, held-out population, and policy/data hashes before evaluation.
- Compare against strong non-agent and oracle baselines, not only a hand-written demo.
- Report every pre-specified cell, negative result, runtime, limitation, and confidence interval.
- Separate sampled learning data from exact or held-out evaluation.
- Publish code, raw rows or traces, CI, checksums, and a versioned release.
