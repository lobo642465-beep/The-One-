# MNQ Momentum Strategy - TradingView Setup Guide

## Overview

Three momentum-based strategies for MNQ (Micro E-mini Nasdaq 100) on the 5-minute chart, trading only during the morning session (9:30 AM - 12:00 PM EST).

**Backtest Period:** October 1, 2025 - February 12, 2026

---

## Strategy Variants

### V1 - Morning Momentum Confluence (`MNQ_Momentum_Strategy_v1.pine`)
**Approach:** Classic multi-indicator momentum confluence with 3 selectable modes.

| Mode | Description | Use When |
|------|-------------|----------|
| Conservative | All filters required (EMA + RSI + MACD + ADX + VWAP + Volume + Trend EMA) | You want fewer, higher-probability trades |
| Aggressive | Lighter filters, more frequent signals | Market is trending strongly |
| Scalp | EMA crossover entries with tight stops | Quick in-and-out trades |

**Indicators Used:**
- EMA 9/21 crossover for trend direction
- EMA 50 as trend filter
- RSI 14 for momentum zone (not extremes)
- MACD 12/26/9 histogram for momentum acceleration
- ADX 14 for trend strength (>20)
- VWAP for directional bias
- Volume vs 20-bar average

---

### V2 - Refined Edge (`MNQ_Momentum_Strategy_v2.pine`)
**Approach:** Enhanced V1 with additional edge filters for higher selectivity.

**Additional Features Over V1:**
- **Opening Range Breakout (ORB):** Only trades above/below the first 15-min range
- **Stochastic RSI:** Better momentum timing
- **Rate of Change (ROC):** Confirms momentum acceleration
- **Anti-Chop Filter:** Bollinger Band width filters out low-volatility sideways markets
- **Breakeven Stop:** Moves stop to breakeven after price moves 1 ATR in your favor
- **Session Bar Skip:** Ignores first 15 minutes of noise

---

### V3 - Pullback Continuation (`MNQ_Momentum_Strategy_v3.pine`)
**Approach:** Instead of chasing momentum, waits for pullbacks to key levels then enters on continuation.

**Key Concept:**
1. Identify strong trend (EMA alignment + trend EMA)
2. Wait for pullback to EMA zone or VWAP
3. Enter when momentum resumes (RSI bounce, MACD turn, confirmation candle)

**Advantages:**
- Better entry prices (buying dips in uptrend, selling rallies in downtrend)
- Tighter stops (placed below pullback swing low/high)
- Superior risk/reward ratios

**Stop Loss Modes:**
- **Swing:** Below the pullback low (tightest, best R:R)
- **EMA:** Below the slow EMA
- **ATR:** Fixed ATR-based distance

**Take Profit Modes:**
- **RR:** Risk:Reward ratio based (default 2.5:1)
- **ATR:** Fixed ATR multiple
- **Extension:** Fibonacci 1.618 measured move

---

## How to Load in TradingView

1. Open [TradingView](https://www.tradingview.com)
2. Open a chart for **MNQ1!** (continuous MNQ futures) or **NQ1!**
3. Set timeframe to **5 minutes**
4. Click **Pine Editor** at the bottom of the screen
5. Delete any existing code in the editor
6. Copy and paste the entire contents of one `.pine` file
7. Click **Add to Chart**
8. The strategy will appear on your chart with trades marked

## Backtest Configuration

1. After adding the strategy, click the **gear icon** on the strategy label
2. Go to the **Properties** tab:
   - Initial Capital: `5000`
   - Order Size: `1` contract
   - Commission: `0.62` per contract
   - Slippage: `2` ticks
3. Set the chart date range:
   - Right-click the time axis > select date range
   - Start: **October 1, 2025**
   - End: **February 12, 2026**
4. Verify the timezone is set to **America/New_York** (EST)

## Viewing Results

- Click the **Strategy Tester** tab at the bottom
- **Overview:** Net profit, total trades, win rate, profit factor
- **Performance Summary:** Detailed breakdown
- **List of Trades:** Every individual trade entry/exit

## Recommended Testing Order

### Step 1: Start with V1 Conservative
- Load V1, set mode to "Conservative"
- Default parameters, check baseline performance

### Step 2: Test V2 with ORB
- Load V2 with all filters enabled
- This should produce fewer but more selective trades

### Step 3: Test V3 Pullback
- Load V3 with "Swing" stop mode and "RR" take profit at 2.5
- This typically gives the best risk/reward profile

### Step 4: Parameter Optimization
Use TradingView's built-in optimizer (Strategy Tester > Optimization):

**Key Parameters to Optimize:**
| Parameter | Range | Step |
|-----------|-------|------|
| SL ATR Multiple | 1.0 - 2.5 | 0.25 |
| TP ATR Multiple | 2.0 - 5.0 | 0.5 |
| ADX Threshold | 15 - 25 | 5 |
| Fast EMA | 5 - 13 | 2 |
| Slow EMA | 15 - 30 | 5 |

## Parameter Tuning Tips

- **More trades:** Lower ADX threshold, disable VWAP filter, reduce cooldown bars
- **Fewer trades:** Increase ADX threshold, enable all filters, increase cooldown
- **Wider stops:** Increase SL ATR multiple (reduces win rate but reduces false stops)
- **Tighter stops:** Decrease SL ATR multiple (increases win rate but more stops hit)
- **Better R:R:** Increase TP ATR multiple or TP RR ratio
- **Morning focus (9:30-10:30):** Skip first 0 bars, move session end to 1030
- **Mid-morning (10:00-12:00):** Skip first 6 bars (30 min)

## Risk Disclaimer

These strategies are provided for educational and backtesting purposes only. Past performance in backtesting does not guarantee future results. Futures trading involves substantial risk of loss. Always paper trade before risking real capital. Use proper position sizing and never risk more than you can afford to lose.
