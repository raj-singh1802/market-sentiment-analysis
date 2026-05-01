# Bitcoin Market Sentiment × Trader Performance Analysis

> I built this as part of a hiring assignment — what started as a straightforward merge-and-plot task turned into something genuinely interesting once I discovered the **Extreme Fear paradox**: traders had a positive average PnL during fear, but the worst risk-reward ratio of any sentiment class. That kind of contradiction is what makes data fun.

---

## What This Project Is About

The core question I tried to answer: **does it matter what Bitcoin's Fear & Greed Index says when you're placing a trade?**

To find out, I merged two datasets — 211,224 trades from 32 accounts on the Hyperliquid DEX, and the daily Bitcoin Fear & Greed Index — and looked at how sentiment at the time of a trade correlated with whether that trade was profitable, how big the win or loss was, and what strategies different traders were using.

The short answer: yes, sentiment matters a lot. The long answer is in the notebook.

---

## Key Findings

- **Extreme Greed is the only sentiment class with a risk-reward ratio above 1.0** (1.34x) — meaning average wins genuinely exceed average losses
- **Fear periods produce a surprising 87.3% win rate**, validating the classic "buy the dip" strategy for this trader cohort
- **Extreme Fear looks good on average PnL ($71) but is statistically a trap** — the loss magnitude is disproportionately large (0.68x risk-reward)
- **Top traders are separated by position sizing, not win rate** — several traders with sub-60% win rates finished net positive
- **SELL-side trades outperform in Greed conditions**, suggesting the best traders switch between momentum and mean-reversion strategies based on the market regime

---

## Project Structure

```
trader-sentiment-analysis/
│
├── data/
│   ├── fear_greed_index.csv       # Daily Bitcoin Fear & Greed Index (2018–2025)
│   └── historical_data.csv        # Hyperliquid trade data (211,224 rows, 32 accounts)
│
├── analysis.ipynb                 # Main analysis notebook — start here
├── README.md                      # You are here
└── requirements.txt               # Python dependencies
```

> **Note:** The `data/` folder is not tracked by Git. Download the datasets from the links below and place them in a `data/` folder locally.

### Dataset Sources

- [Historical Trader Data (Hyperliquid)](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing)
- [Fear & Greed Index](https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing)

---

## How to Run This

**1. Clone the repo**

```bash
git clone https://github.com/YOUR_USERNAME/trader-sentiment-analysis.git
cd trader-sentiment-analysis
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Add the data files**

Download both CSVs from the links above and place them inside a `data/` folder:

```
trader-sentiment-analysis/
└── data/
    ├── fear_greed_index.csv
    └── historical_data.csv
```

**4. Launch the notebook**

```bash
jupyter notebook analysis.ipynb
```

Run all cells from top to bottom. Each section has a written interpretation after the output — I'd recommend reading those, not just looking at the charts.

---

## Analysis Breakdown

| Section                         | What I Did                                                                        |
| ------------------------------- | --------------------------------------------------------------------------------- |
| **1. Data Loading**             | Loaded both CSVs, checked shapes, dtypes, and sample rows                         |
| **2. Cleaning & Merging**       | Parsed dates, handled nulls, merged on date, created ordered sentiment category   |
| **3. EDA**                      | Distribution of trades, PnL histogram, sentiment coverage over time               |
| **4. Sentiment vs Performance** | Core analysis — avg PnL, win rate, risk-reward ratio by sentiment                 |
| **5. Buy/Sell Dynamics**        | How BUY vs SELL performance varies across sentiment regimes                       |
| **6. Trader Deep Dive**         | Individual trader rankings, win rate vs total PnL scatter, concentration analysis |
| **7. Temporal Patterns**        | Monthly and quarterly PnL trends, seasonal sentiment heatmap                      |
| **8. Insights & Strategy**      | Written recommendations — a sentiment-based trading framework                     |

---

## Tools & Libraries

| Tool       | Version | Why I Used It                             |
| ---------- | ------- | ----------------------------------------- |
| Python     | 3.10+   | Core language                             |
| pandas     | 2.x     | Data loading, merging, groupby analysis   |
| numpy      | 1.x     | Numerical operations                      |
| matplotlib | 3.x     | All charts and visualizations             |
| seaborn    | 0.13.x  | Statistical plots and styling             |
| scipy      | 1.x     | Correlation tests, statistical validation |
| jupyter    | Latest  | Interactive notebook environment          |

No ML models were used — this is a deliberate choice. The assignment asks for pattern discovery and insight generation, not prediction. I kept everything interpretable and data-driven.

---

## One Thing I'd Explore With More Data

If I had leverage data per trade (the column exists but is sparse in this dataset), I'd look at whether high-leverage trades cluster in specific sentiment regimes. My hypothesis is that Extreme Greed coincides with the highest average leverage, which would partially explain both the high rewards and the high risk during that phase.

That's a follow-up worth doing.

---

## About

Built for an AI/Data Science internship assignment. Datasets provided by the hiring team. All analysis, interpretations, and strategy recommendations are my own.
