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
