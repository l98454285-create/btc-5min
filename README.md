# BTC 5-Minute Up/Down Scanner (v3)

Live page: https://l98454285-create.github.io/btc-5min/

- **Target:** Polymarket's exact "price to beat", pulled from the Gamma API. It's the Chainlink BTC/USD 60 s average price.
- **How v3 estimates the final price:**
  - It models Chainlink running about 3 s behind the exchange.
  - It shrinks the exchange-to-Chainlink price gap 40% toward its level over the last 3 rounds.
  - Together these cut the error of the reconstructed final price from $4.1 to $2.4.

## Walk-forward backtest

- **Test set:** 8,064 real Polymarket rounds, Nov 3 → Dec 1 2026.
- **Training set:** parameters were fixed on the 9,148 rounds before that.
- **TRADE** means confidence of 60% or more. The share of rounds that qualify is in brackets.

| Time left | v2 win | v3 win | v3 − v2 (95% CI, pts) | v2 TRADE (share of rounds) | v3 TRADE (share of rounds) |
|---|---|---|---|---|---|
| 4:00 | 69.4% | 69.4% | +0.00 [+0.00, +0.00] | 74.7% (72%) | 75.2% (69%) |
| 3:00 | 77.1% | 76.9% | -0.15 [-0.41, +0.11] | 81.6% (82%) | 81.9% (80%) |
| 2:00 | 83.9% | 84.0% | +0.06 [-0.16, +0.29] | 87.4% (88%) | 87.5% (88%) |
| 1:00 | 92.1% | 92.1% | +0.00 [-0.20, +0.20] | 94.1% (95%) | 94.2% (95%) |
| 0:30 | 97.3% | 97.6% | +0.35 [+0.14, +0.56] | 98.1% (98%) | 98.3% (98%) |
| 0:10 | 98.4% | 99.0% | +0.67 [+0.44, +0.90] | 98.8% (99%) | 99.2% (99%) |

From 4:00 to 1:00 left, no signal gave a significant win-rate gain. The signals tried:
- momentum, VWAP and EMA trend
- volatility regime
- taker flow
- previous-round streaks
- path features
- time of day
- Polymarket odds

The real gains are in the last 30 s. This is not financial advice.

## v4: research on the call with 4:00 left

v4 is a research update. Nothing tested beat the live model when 4 minutes are left. The model is still v3.

- **Final check:** an untouched final period of 2,875 rounds (Nov 21 → Dec 1), checked once.
  - Live model: 69.0% (95% CI 67.3–70.7%).
  - Best research model: 69.1%.
  - That difference is too small to matter.
- **Data tested:** 267k rounds rebuilt from exchange prices, plus 17k real rounds.
- **Signals tested:**
  - Binance perpetual futures: perp vs spot price gap, buy/sell pressure, open interest, long/short ratios, order-book depth
  - ETH and SOL lead over BTC
  - momentum and trend
  - path in the first minute
- **What would be needed for 71%:** a signal with about 0.27 correlation to the next 4-minute move. The best combination found had about 0.05.

New in the app: each scan now shows a track record. It says how often calls at that time left and confidence won in testing.

## v5: NO TRADE cutoff + live record

The pick model is unchanged (v3). v5 adds tools so you can raise the win rate by only taking higher-confidence calls, and can watch the live record.

- **NO TRADE cutoff:** 60% (default), 65%, 70%, 75% or 80%. Saved in the browser. Below the selected confidence, the scan shows NO TRADE.
- **Backtest numbers next to the selector** (same 8,064-round walk-forward test, Nov 3 → Dec 1). At 4:00 left:

| Cutoff | Win rate | Share of rounds traded |
|---|---|---|
| 60% (default) | 75.2% | 68.8% (~69%) |
| 65% | 78.8% | 54.3% |
| 70% | 81.5% | 42.3% (~42%) |
| 75% | 84.0% | 30.6% |
| 80% | 86.4% | 21.3% (~21%) |

- **Live record:** each round, the model’s call is saved automatically at about 4:00 left (and your latest manual SCAN). Graded against Polymarket’s result when it arrives, or provisionally against the estimated close. NO TRADE rounds are skipped and left out of the cutoff win rate. Reloading mid-round does not overwrite a call already saved. Last 20 rounds are shown as W / L / S.

This is not financial advice.

## v5 payout rule

A high win rate is not a profit if you are buying at 75–80¢. The main signal is now **TRADE UP / TRADE DOWN / NO EDGE / NO TRADE**, using the live Polymarket ask and the taker fee (0.05·p·(1−p)):

- TRADE only when confidence is at your cutoff **and** the best side has at least +3¢ of edge after fees.
- Each side shows break-even win rate (ask + fee), the model’s probability, edge in cents, and expected profit per $1 staked.

### Historical P&L (CLOB prices-history, aligned to the print time)

Test window: same Nov 3–Dec 1 walk-forward set. The history is a mid (not the live ask, so a 0-spread is assumed — slightly optimistic) and is sparse (~6 prints/round, median ~43 s old at the 4:00 mark). The model is evaluated at the print’s timestamp so it is not using a later price against a stale mid.

At **4:00 left** on 7,825 test rounds with a usable price:

| Rule | Trades (coverage) | Win rate | ROI per $1 staked | Net P&L if $1/trade |
|---|---|---|---|---|
| Always take the lean | 7,825 (100%) | 63.3% | +8.7% | +$683 |
| Lean only if confidence ≥ 60% | 3,816 (48.8%) | 71.2% | +13.4% | +$513 |
| **Edge ≥ 3¢ after fees and confidence ≥ 60%** | **2,614 (33.4%)** | **67.1%** | **+19.9%** | **+$521** |

The edge rule wins less often than “only take 60%+ leans” (67.1% vs 71.2%) but makes more per dollar, because it prefers the cheaper side. The same edge rule was +19.7% ROI/trade on the training window (not used to pick the 3¢ margin — that was already the app’s BEST ENTRY threshold). This is still not a live fill, and the missing bid-ask spread would eat some of that edge.

This is not financial advice.
