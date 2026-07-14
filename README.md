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

## Research pipeline

- **EventAlpha** — prospective Polymarket probability forecasting with event-time/ingest-time provenance, market-midpoint baselines, calibration, and cost-aware paper execution. No historical execution claim until a forward dataset is frozen.
- **TxAgent** — transactional tool-agent reliability under timeouts, duplicate responses, partial success, schema drift, and delayed completion; evaluated on end-state success and duplicate side effects.

These are research directions, not finished result claims. They become selected work only after their evaluation gates pass.

## Current private build

**Evolith Town** is an AI learning-system prototype spanning assessment, generated courses, mentor and peer agents, growth memory, project workflows, and a React/Fastify/FastAPI service stack. I keep it separate from selected public work until an independently reproducible evaluation slice is ready.

## Working standard

- Commit the protocol, held-out population, and policy/data hashes before evaluation.
- Compare against strong non-agent and oracle baselines, not only a hand-written demo.
- Report every pre-specified cell, negative result, runtime, limitation, and confidence interval.
- Separate sampled learning data from exact or held-out evaluation.
- Publish code, raw rows or traces, CI, checksums, and a versioned release.
