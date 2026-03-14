# 📈 Trader Behavior Insights — Bitcoin Sentiment × Hyperliquid Performance

---

## 📌 Overview

This project explores the relationship between **Bitcoin market sentiment** (Fear & Greed Index) and **trader performance** on Hyperliquid — a decentralised perpetuals exchange. The analysis covers 104,408 closing trades across 32 accounts from December 2023 to May 2025, merged with daily sentiment classifications to uncover behavioral patterns and actionable trading insights.

---

## 🗂️ Repository Structure

```
├── data/
│   ├── raw/
│   │   ├── fear_greed_index.csv        # Bitcoin Fear & Greed Index (2018–2025)
│   │   └── historical_data.csv         # Hyperliquid trader data (211,224 rows)
│
├── notebooks/
│   └── eda.ipynb                    # Full EDA — both datasets, merged analysis
│
├── graphs/                             # All generated visualisations
│   ├── fig_performance_vs_sentiment.png
│   ├── fig_pnl_boxplot_sentiment.png
│   ├── fig_long_short_winrate_sentiment.png
│   ├── fig_winrate_illusion.png
│   ├── fig_account_sentiment_heatmap.png
│   ├── fig_expected_value_sentiment.png
│   ├── fig_daily_pnl_vs_sentiment_timeline.png
│   ├── fig_trader_archetypes.png
│   ├── fig_memecoin_vs_majors.png
│   ├── fig_sentiment_cointype_interaction.png
│   └── fig_rolling_winrate_vs_fg.png
│
├── logs/                               # Execution logs
└── README.md
```

---

## 📦 Datasets

| Dataset | Source | Rows | Date Range | Key Columns |
|---------|--------|------|------------|-------------|
| Fear & Greed Index | Alternative.me | 2,644 | Feb 2018 – May 2025 | `date`, `value`, `classification` |
| Hyperliquid Trader Data | Hyperliquid DEX | 211,224 | May 2023 – May 2025 | `Account`, `Coin`, `Closed PnL`, `Direction`, `Size USD`, `Fee` |

**Effective analysis window:** December 2023 – May 2025 (overlap of both datasets after filtering to closing trades)

---

## 🔬 Methodology

### Data Preparation
- Parsed `Timestamp IST` (`DD-MM-YYYY HH:MM`) → `datetime` and `date` columns
- Forward-filled 4 missing Fear & Greed days to ensure complete daily coverage
- Filtered 211,224 rows → **104,408 closing trades** (non-zero `Closed PnL`)
- Identified and tagged trade types: `close`, `flip`, `liquidation`
- Merged datasets on `date` — zero trades lost in the join
- Ordinal-encoded sentiment: Extreme Fear=1 → Extreme Greed=5
- Labelled coin types: **Major** (BTC/ETH/SOL…), **Meme** (TRUMP/FARTCOIN…), **Other** (HYPE/@107…)

### Analysis Dimensions
1. Win rate and expected value by sentiment class
2. Long vs short performance split by sentiment
3. Trade frequency and position sizing behavior by sentiment
4. Win/loss magnitude ratio — the real profitability measure
5. Coin-level performance and meme vs major breakdown
6. Sentiment × coin type interaction matrix
7. Per-account archetype clustering
8. Rolling win rate vs Fear & Greed timeline
9. Statistical correlation (Pearson, point-biserial)

---

## 🔑 Key Findings

### Finding 1 — The Win Rate Illusion
An overall **83.2% win rate** masks deeply poor risk management. The average loss exceeds the average win in **4 of 5 sentiment classes**. Traders systematically cut winners early and let losers run.

### Finding 2 — Sentiment Drives Expected Value
| Sentiment | Win Rate | Avg Win | Avg Loss | EV/Trade |
|-----------|----------|---------|----------|----------|
| Extreme Greed | 89.2% | $160 | -$120 | **$130** ✅ |
| Fear | 87.3% | $152 | -$157 | **$112** |
| Greed | 76.9% | $168 | -$182 | **$87** |
| Neutral | 82.4% | $112 | -$122 | **$71** |
| Extreme Fear | 76.2% | $173 | -$257 | **$71** ⚠️ |

Extreme Greed is the only class where avg win > avg loss (win/loss ratio: **1.34x**).

### Finding 3 — Traders Are Most Active at the Worst Time
- **Extreme Fear:** 743 trades/day → EV $71 (worst risk-adjusted)
- **Greed:** 149 trades/day → EV $87 (under-exploited)

Overtrading during panic is the single biggest behavioral mistake in this dataset.

### Finding 4 — Long vs Short Asymmetry
Close Long wins **84–90% across all sentiment regimes**. Close Short collapses to **68.9% during Greed** — traders fight the trend and lose. Shorts only become viable during Fear (86.2%) and Extreme Greed (86.0%).

### Finding 5 — Meme Coins Destroy Value
| Coin Type | Win Rate | EV/Trade | Total PnL |
|-----------|----------|----------|-----------|
| Major | 82% | $167.74 ✅ | $4.07M |
| Other (perps) | 86% | $89.06 ✅ | $6.15M |
| Meme | 70% | $6.72 ❌ | $81K |

TRUMP (-$364K) and FARTCOIN (-$100K) are net negative across the full period.

### Finding 6 — Three Trader Archetypes
| Archetype | Win Rate | Total PnL | Win/Loss Ratio |
|-----------|----------|-----------|----------------|
| Precision (market maker) | 99% | +$940K | 243x |
| Swing (trend follower) | 79% | +$2.1M | 9.5x |
| Gambler (no risk mgmt) | 75% | -$167K | 0.22x |

### Finding 7 — Correlation Is Real but Non-Linear
| Signal | r | p-value |
|--------|---|---------|
| Sentiment vs PnL | 0.0067 | 0.031 |
| Sentiment vs Win/Loss | 0.0223 | <0.001 |
| Sentiment vs Trade Size | -0.0358 | <0.001 |

Statistically significant but weak linear signal — the relationship is regime-dependent and requires class-level analysis rather than continuous modelling.

---

## 💡 Actionable Recommendations

### 1 — Sentiment-Gated Position Sizing
| Sentiment | Size Multiplier |
|-----------|----------------|
| Extreme Greed | 100% |
| Fear | 85% |
| Greed | 65% |
| Neutral | 55% |
| Extreme Fear | 40% |

### 2 — Directional Filter by Sentiment
- **Greed:** long-only strategy (Short WR collapses to 68.9%)
- **Fear:** both directions viable; highest long WR (89.9%)
- **Extremes:** follow momentum in either direction

### 3 — Coin Selection by Regime
- **Extreme Greed:** perps/Other only (92.1% WR)
- **Fear:** majors only — BTC/ETH/SOL dip-buying (89% WR)
- **Neutral:** avoid meme coins entirely (62.4% WR)
- **Always:** blacklist TRUMP and FARTCOIN

### 4 — Trade Frequency Discipline
Cut trade count by **≥50% during Extreme Fear**. Volume-based trading during panic destroys value — the data is unambiguous.

### 5 — Hard Stop-Loss Rules
The largest single loss (-$117,990) and worst account drawdown (-$83K) were avoidable. A **2% per-trade account risk limit** would have preserved capital in every documented blowup.

---

## ⚙️ Setup & Reproduction

### Requirements
```bash
python >= 3.9
pandas
numpy
matplotlib
seaborn
scipy
jupyter
```

### Install
```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```

or if using uv:

```bash
uv sync
```

### Reproducibility
- Global random seed: `SEED = 42` (`np.random.seed(42)`)
- All intermediate assertions documented inline

---

## 📊 Visualisations

| Figure | Description |
|--------|-------------|
| `fig_performance_vs_sentiment` | Win rate, median PnL, trade volume by sentiment class |
| `fig_pnl_boxplot_sentiment` | PnL distribution per class (1st–99th percentile) |
| `fig_long_short_winrate_sentiment` | Close Long vs Close Short win rate by sentiment |
| `fig_winrate_illusion` | Win rate vs win/loss ratio side-by-side |
| `fig_account_sentiment_heatmap` | Trade count per account × sentiment class |
| `fig_expected_value_sentiment` | Expected value per trade by sentiment class |
| `fig_daily_pnl_vs_sentiment_timeline` | Daily PnL overlaid with Fear & Greed index |
| `fig_trader_archetypes` | Win rate vs total PnL scatter — archetype clustering |
| `fig_memecoin_vs_majors` | Win rate, avg PnL, EV comparison across coin types |
| `fig_sentiment_cointype_interaction` | Win rate heatmap: sentiment × coin type |
| `fig_rolling_winrate_vs_fg` | 30-day rolling win rate vs Fear & Greed value |

---

## 🧠 Bottom Line

> Sentiment class is a meaningful signal for **how** to trade — instrument selection, directional bias, and position sizing — not merely **whether** to trade.  
> The dominant behavioral mistake across all 32 accounts is trading *more* during fear and *less* during greed, the precise inverse of the optimal strategy the data suggests.

---