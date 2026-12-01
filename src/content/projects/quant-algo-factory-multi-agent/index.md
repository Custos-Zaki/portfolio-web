---
title: "Autonomous Quantitative Research Factory: Multi-Agent Pipeline & 35-Strategy Portfolio"
description: "An end-to-end quantitative research and red-team validation architecture that screened 200+ peer-reviewed hypotheses using Purged K-Fold CV, a Machine Learning Gatekeeper, and Non-IID Monte Carlo stress testing to assemble a 35-strategy uncorrelated portfolio."
date: 2026-12-02
tags: ["Machine Learning Engineering", "Quantitative Systems", "Time-Series Validation", "Multi-Agent Systems", "Non-IID Monte Carlo"]
coverImage: "quant-algo-factory/01_portfolio_equity_curve.png"
category: "Machine Learning Engineering"
visualizations:
  - filename: "quant-algo-factory/01_portfolio_equity_curve.png"
    title: "35-Strategy Master Portfolio — Blind Out-of-Sample Equity Curve"
    description: "6-month blind out-of-sample tick-level historical simulation (Jun–Dec 2026) across 1,016 trades: +42.95% cumulative return, 1.38 Profit Factor, 3.62% max equity drawdown, and 11.16 Recovery Factor."
  - filename: "quant-algo-factory/02_research_funnel.png"
    title: "Quantitative Research & Red-Team Audit Funnel"
    description: "Strict statistical filtering pipeline: 200+ hypotheses screened down to 40 validated strategies and 35 uncorrelated portfolio constituents (|r| <= 0.15)."
  - filename: "quant-algo-factory/03_non_iid_monte_carlo.png"
    title: "Non-IID Monte Carlo Stress Test (10,000 Stationary Block Bootstrap Runs)"
    description: "Drawdown distribution preserving serial dependence and volatility clustering under a 50% expectancy haircut (P50: 4.32%, P95: 7.79% — below the 8.0% institutional limit)."
  - filename: "quant-algo-factory/04_ml_gatekeeper_oos_lift.png"
    title: "Machine Learning Gatekeeper — Blind Out-of-Sample Generalization"
    description: "Comparison of Purged CV Profit Factor vs. Blind Out-of-Sample Profit Factor across four anonymized ML-gated strategies, confirming zero out-of-sample decay."
---

In a previous post-mortem ([ML Production Failure Analysis](/projects/hft-dif-m5-xgboost)), I documented how naive time-series validation and target leakage can turn a stellar backtest into immediate live losses. This project is the production-grade engineering response to that failure: an **autonomous, multi-agent quantitative research factory** built to eliminate data leakage, p-hacking, and regime overfitting before any capital is risked.

Instead of relying on single-model predictions or manual chart tuning, the system enforces an institutional **Red-Team Pipeline** across **200+ peer-reviewed market microstructure hypotheses**, distilling them into a diversified **35-strategy uncorrelated portfolio**.

---

## 1. Multi-Agent "Algo Factory" Architecture

To scale research without sacrificing statistical discipline, the workflow is structured as a three-team autonomous swarm supervised by a central blackboard and strict promotion gates:

1. **Researcher Team (`01_RESEARCH_WIP`):**
   - Formulates testable hypotheses strictly from peer-reviewed market microstructure and behavioral anomaly literature (banning generic technical-indicator heuristics).
   - Consults a persistent **Failure Blackboard** before every cycle so dead-end hypotheses are never re-tested.
   - Runs fast initial screening and delivers passing candidates to the audit queue.

2. **Red-Team Auditor (`02_AUDIT_QUEUE`):**
   - Evaluates every candidate independently using **tick-level historical simulation** across strict in-sample, validation, and **blind out-of-sample** splits.
   - Enforces hard statistical survival gates: **Deflated Sharpe Ratio (DSR)**, **Bootstrap 95% CI**, **Cost Stress** (simulated spread/slippage drag), **Top-5% Trimmed Profit Factor** (outlier dependency check), **Placebo Permutation Tests**, and **Cross-Strategy Correlation** ($|r| \le 0.15$).
   - Outputs one of three verdicts: **Approved**, **Conditional / Revision**, or **Rejected** (archived with full post-mortem diagnostics).

3. **Monitor & Portfolio Manager (`03_PROFITABLE_POOL`):**
   - Tracks swarm convergence and halts exploration as soon as a new orthogonal strategy clears audit.
   - Assembles approved strategies into a unified multi-asset execution engine with **dynamic volatility-normalized sizing**, **tiered CPPI risk scaling**, and a **Global Daily Circuit Breaker (-3.0%)**.

---

## 2. Solving Time-Series Leakage: Machine Learning Gatekeeper

Rather than using machine learning to predict raw price direction from scratch—which easily overfits financial noise—this architecture deploys ML strictly as a **selective trade filter (Machine Learning Gatekeeper)** on top of structurally sound base signals.

To prevent the leakage and non-stationarity traps of standard ML pipelines:
- **Feature & Label Locking:** Stationary, volatility-normalized microstructure features (strictly from closed bars, zero nominal price values) are locked prior to training.
- **Purged K-Fold Cross-Validation + Embargo:** Standard K-Fold violates the independence assumption on overlapping trades. Training samples overlapping with test windows are purged, and an embargo window matching maximum holding duration is enforced.
- **Percentile Thresholding:** Probability thresholds are calibrated via out-of-sample percentile trimming rather than peak-hunting, preventing threshold overfitting.

As shown in the anonymized out-of-sample ablation chart, strategies gated by the **Machine Learning Gatekeeper** maintained or improved their Profit Factor in blind live testing (`1.50 → 1.99`, `1.44 → 2.28`, `1.37 → 1.69`, `1.59 → 2.23`).

---

## 3. Non-IID Monte Carlo Risk Engineering

Most retail backtests rely on **IID (Independent and Identically Distributed)** trade shuffling for Monte Carlo analysis. In real financial markets, returns are **non-IID**: they exhibit serial dependence, volatility clustering, and regime-driven drawdown streaks. Shuffling trades independently severely underestimates tail risk.

To model realistic worst-case drawdown exposure:
- The audit engine uses **Non-IID Monte Carlo (Stationary Block Bootstrap, 10,000 simulations)** on daily portfolio returns, preserving autocorrelation and volatility clusters.
- A conservative **50% expectancy haircut** is applied to account for live execution friction and alpha decay.
- Under this severe stress test, the 35-strategy portfolio achieved a **Median (P50) Max Drawdown of 4.32%** and a **95th-Percentile (P95) Stress Drawdown of 7.79%**—staying safely beneath the **8.0% institutional hard limit**.

---

## 4. Blind Out-of-Sample Portfolio Results (6 Months)

Across a 6-month **blind out-of-sample** tick-level historical simulation (**Jun 2026 – Dec 2026**, **1,016 trades** across multiple uncorrelated FX and index regimes):

| Metric | 6-Month Blind Out-of-Sample |
| :--- | :---: |
| **Net Cumulative Return** | **`+42.95%`** |
| **Profit Factor** | **`1.38`** |
| **Max Equity Drawdown** | **`3.62%`** |
| **Max Balance Drawdown** | **`3.39%`** |
| **Recovery Factor** | **`11.16`** |
| **Non-IID Monte Carlo P95 DD (50% Haircut)** | **`7.79%`** *(Limit: 8.0%)* |

> [!NOTE]
> **IP & Strategy Protection:** Specific entry/exit rules, lookback windows, trading session hours, ML feature weights, and raw trade logs are intentionally omitted to protect proprietary alpha. All results shown reflect aggregated portfolio telemetry and anonymized validation diagnostics.
