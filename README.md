# BTC 5-Minute Up/Down Scanner (v2)

Live page: https://l98454285-create.github.io/btc-5min/

- The target is Polymarket's exact "price to beat", pulled from the Gamma API (Chainlink BTC/USD 60 s TWAP).
- The resolution price is estimated as exchange price + basis, with the basis pinned to Polymarket's price to beat.
- The model uses a normal distribution on the expected 60 s-TWAP close. It was tuned on 418 rounds and validated on a holdout of 279 real Polymarket rounds.
- Polymarket odds are filled into the Edge calculator automatically, with the taker fee included.

Holdout results (old model → v2):

| Time left | Accuracy | Brier score |
|---|---|---|
| 4:00 | 66.3% → 69.9% | .211 → .201 |
| 2:00 | 81.4% → 83.9% | .127 → .115 |
| 1:00 | 88.5% → 93.5% | .078 → .056 |
| 0:30 | 91.4% → 97.8% | .058 → .018 |

This is not financial advice.
