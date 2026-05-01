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

## Key Insights & Trading Strategy Recommendations

### Finding 1: Extreme Greed = Highest Quality Setups

Extreme Greed periods produced the highest avg PnL ($130), the best
win rate (89.2%), and the only risk-reward ratio above 1.0 (1.34x).
This suggests the trader cohort studied has strong momentum-following
instincts — they perform best when the market is in a confirmed
uptrend.

**Strategy:** Increase position sizing and favour long trades when
the Fear & Greed Index crosses above 75.

### Finding 2: Fear is a Contrarian Opportunity

Fear sentiment (index 25–45) showed a surprisingly high 87.3% win
rate with $112 avg PnL. This is consistent with the "buy the dip"
behaviour of experienced crypto traders who accumulate during
short-term pessimism.

**Strategy:** Use Fear-level readings as a buy signal for
fundamentally strong assets. Enter in tranches rather than all at once.

### Finding 3: Extreme Fear is a Trap

Despite some large wins, Extreme Fear had the worst risk-reward ratio
(0.68). The average loss during Extreme Fear is proportionally larger
than the average win, making it statistically unfavorable to trade
aggressively.

**Strategy:** Reduce or eliminate new positions during Extreme Fear.
If already in a position, tighten stop-losses.

### Finding 4: SELL-Side Works Best in Greed

BUY trades dominate in Fear. SELL (short) trades outperform in Greed
and Extreme Greed as overextended assets revert. This is a classic
mean-reversion signal.

**Strategy:** Use Greed readings as a trigger to reduce long exposure
or enter short positions on assets with weakening momentum.

### Finding 5: Position Sizing Separates Top Traders

Top traders don't just win more often — they size their positions
correctly. Several traders with sub-60% win rates still showed
positive total PnL due to favorable risk-reward management.

**Strategy:** Implement a fixed-fractional position sizing model
(e.g., 1-2% of capital per trade) regardless of sentiment regime.

---

### Proposed Sentiment-Based Trading Framework

| Sentiment     | Action                      | Position Size | Side Preference    |
| ------------- | --------------------------- | ------------- | ------------------ |
| Extreme Fear  | Stand aside / small entries | 0.5x normal   | BUY only           |
| Fear          | Accumulate                  | 1x normal     | BUY                |
| Neutral       | Trade as normal             | 1x normal     | Both               |
| Greed         | Take partial profits        | 0.75x normal  | SELL bias          |
| Extreme Greed | Ride momentum               | 1.25x normal  | BUY + take profits |
