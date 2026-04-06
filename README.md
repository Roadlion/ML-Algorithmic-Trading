# ML Trading Strategy with Regime Classification & Asset Selection

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A complete algorithmic trading framework that uses machine learning to predict market regimes and individual asset returns. Despite weak predictive signals (direction accuracy ~51–52%), the strategy outperforms the S&P 500 by a large margin through disciplined rebalancing, regime‑based filtering, and risk management.

## Overview

This project implements a two‑model trading system:

- **Model 1 (Regime Classifier)**: XGBoost classifier predicting next day's market regime – **Crash (0)**, **Neutral (1)**, or **Moon (2)** – using macro features (SPY moving averages, VIX, WAR index, etc.).
- **Model 2 (Per‑Asset Regressors)**: Separate XGBoost regressors for 12 assets (tech stocks, gold, bonds, oil, grains, defense) predicting next day's return.

The strategy rebalances weekly, selects the top‑k assets with positive predicted returns (k varies by regime), applies regime‑specific position caps, and filters weak signals (<0.15%) to avoid transaction cost erosion.

## Key Results

| Period | Benchmark (SPY) | ML Strategy | Sharpe (ML) | Max DD (ML) |
|--------|----------------|-------------|-------------|--------------|
| COVID (2020‑2022) | +42.2% | **+154.2%** | 1.01 | -20.1% |
| Post‑COVID (2023‑2025) | +68.4% | **+102.6%** | 1.33 | -23.2% |

- **Time in market**: only 41–50% of days invested
- **Annual returns positive every single year** (vs SPY negative in 2022)
- **Sortino ratio > 2.0** in both periods

## How Weak Models Achieve Strong Results

The ML models themselves are barely better than random:
- Regime accuracy: ~40‑41% (baseline 33%)
- Return directional accuracy: ~51‑52% (coin flip)
- R² near zero or negative

Success comes from the **trading framework**:
- Regime‑based asset filtering (safe havens during predicted crashes)
- Weekly rebalancing → low transaction costs
- Position caps (25‑40% per asset) → prevents overconcentration
- Diversified asset universe (average pairwise correlation 0.217)
- Prediction threshold (>0.15%) → ignores fee‑eating signals

## Repository Structure
