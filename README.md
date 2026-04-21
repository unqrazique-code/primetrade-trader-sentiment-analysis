# Trader Performance vs Market Sentiment — Primetrade.ai

## Overview
Analysis of how Bitcoin Fear/Greed market sentiment relates to trader 
behavior and performance on Hyperliquid, using 211,218 trade records 
across 32 traders over May 2023 – May 2025.

---

## Setup

### Requirements
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn notebook
```

### Running the Notebook
```bash
jupyter notebook trader_sentiment_analysis.ipynb
```

### Datasets
- **Sentiment**: [Fear/Greed Index](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view)
- **Trades**: [Hyperliquid Data](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view)

Place both files as `sentiment.csv` and `trades.csv` in the same folder as the notebook.

---

## Project Structure
├── trader_sentiment_analysis.ipynb
├── sentiment.csv
├── trades.csv
├── README.md
└── charts/
├── B1_performance_by_sentiment.png
├── B2_behaviour_by_sentiment.png
├── insights.png
├── C_strategies.png
└── bonus_model.png

---

## Methodology

### Part A — Data Preparation
- Loaded and inspected both datasets (211,224 trades, 2,644 sentiment records)
- Fixed timestamp parsing using `Timestamp IST` column with `dayfirst=True`
- Inner-joined on date → 211,218 matched trades across 479 unique dates
- Engineered daily per-trader features: daily PnL, win rate, trade count,
  long ratio, trade size, drawdown proxy

### Part B — Analysis

**B1 — Performance by Sentiment:**

| Sentiment | Avg Daily PnL | Win Rate | Avg Drawdown |
|-----------|-------------|----------|--------------|
| Extreme Fear | $4,619 | 33% | -$9,240 |
| Fear | $5,328 | 36% | -$8,767 |
| Neutral | $3,438 | 36% | -$9,431 |
| Greed | $3,318 | 34% | -$11,642 |
| Extreme Greed | $5,161 | 39% | -$5,504 |

**B2 — Behaviour by Sentiment:**

| Sentiment | Avg Trades/Day | Long Ratio | Avg Trade Size |
|-----------|---------------|------------|----------------|
| Extreme Fear | 133 | 7% | $6,773 |
| Fear | 98 | 9% | $8,975 |
| Neutral | 100 | 10% | $6,963 |
| Greed | 77 | 10% | $6,427 |
| Extreme Greed | 76 | 14% | $5,371 |

**B3 — Trader Segments:**

| Segment | Total PnL | Win Rate |
|---------|-----------|----------|
| Frequent traders (>100 trades/day) | $494,412 | 36% |
| Consistent Winners | $401,649 | 35% |
| Mid-size trades ($2K–$10K) | $346,140 | 37% |
| Net Losers | -$89,753 | 32% |

---

## Key Insights

1. **Fear days generate higher PnL than Greed days** — traders are more
   active (98–133 trades/day vs 76–77) and achieve better returns,
   suggesting contrarian opportunities during fear regimes

2. **Greed days carry the worst drawdown (-$11,642)** — traders
   overtrade and take oversized positions when sentiment is positive,
   leading to deeper losses

3. **Extreme Greed rewards selectivity** — fewest trades (76/day),
   smallest sizes ($5,371), yet highest win rate (39%) and lowest
   drawdown (-$5,504) — quality beats quantity

4. **Consistent Winners earn 4.5× more** than Inconsistent Winners
   ($401K vs $27K) with lower volatility

---

## Strategy Recommendations

**Strategy 1 — Fear days: Stay active, reduce size**
> During Fear/Extreme Fear, maintain trade frequency but cap individual
> trade size under $5K. Fear days show the highest PnL ($5,328/day avg)
> with more trading activity — the opportunity is real but risk must
> be managed through smaller positions.

**Strategy 2 — Extreme Greed: Go long, trade less**
> During Extreme Greed, reduce trade count by 30–40%, increase long
> bias (long ratio naturally rises to 14%), and let winners run.
> Extreme Greed delivers the best win rate (39%) and lowest drawdown
> when traders are selective.

**Bonus Rule — Avoid large trades during Greed**
> Greed days show the worst drawdown (-$11,642). Cap trade size at
> $10K during Greed sentiment to avoid the overconfidence trap.

---

## Bonus — Predictive Model
Gradient Boosting Classifier predicting next-day trader profitability
using sentiment + behaviour features. See notebook for CV AUC score,
feature importances, and confusion matrix.

---

*Submitted for Primetrade.ai Data Science Intern — Round 0*
