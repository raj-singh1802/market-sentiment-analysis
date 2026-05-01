# Bitcoin Sentiment × Trader Performance Analysis

Analysis of 211,224 trades from Hyperliquid against the
Bitcoin Fear & Greed Index to identify how market sentiment
drives trader profitability.

## Key Findings

- Extreme Greed has the best risk-reward ratio (1.34x)
- Fear periods yield a surprising 87.3% win rate
- Extreme Fear is a statistical trap despite positive average PnL
- Top traders outperform via position sizing, not just win rate

## Structure

- `analysis.ipynb` — full analysis notebook
- `data/` — datasets (not tracked in git)
- `requirements.txt` — Python dependencies

## Setup

pip install -r requirements.txt
jupyter notebook analysis.ipynb

## Tools

Python, pandas, matplotlib, seaborn, scipy, Jupyter
