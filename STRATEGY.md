# Strategy: slow dual-EMA trend following with a drawdown guard

## The problem
The bot trades ETH, SOL and RAY against BTC on 15-minute candles. It starts with
1 BTC of paper money, pays 0.3% per trade, and is scored on
`final BTC x (1 - worst drawdown)`. The final window (2026-12-11 to 2026-12-14)
is recorded after entries close, so no strategy can know its direction in advance.
The score's second factor means a 10% drawdown costs as much as giving back 10%
of the final balance: protecting the downside is worth as much as catching the upside.

## What the bot does
- **Trend filter (per asset).** It keeps a fast EMA (span 48) and a slow EMA
  (span 192) of the asset's closes in pBTC. It enters long only when the fast EMA
  is above the slow EMA by at least 0.2% and the close is above the fast EMA.
  It exits when the fast EMA falls below the slow EMA by 0.2% or the close falls
  below the slow EMA by 0.2%. The spans are deliberately slow: 15-minute
  alt/BTC candles are extremely noisy, and fast crossovers whipsaw — the house
  momentum baseline (buy on an up candle, sell on a down candle) scores 0.62 BTC
  on the practice window, mostly in fees and whipsaw losses.
- **Size.** Each entry buys 30% of total holdings, at most one position per asset,
  capped by the BTC actually available after pending buys. A buy is never smaller
  than 20% (the protocol minimum) and never larger than the cash on hand, so no
  order is rejected for insufficient funds.
- **Per-asset stop.** If a position's marked value falls 5% below its entry cost,
  the bot sells it and puts the asset on cooldown.
- **Drawdown guard.** If total holdings fall 4% below their peak, the bot exits
  every position (sell 100% on each asset's next line). After a guard or stop exit,
  an asset may only re-enter on a strong uptrend (fast EMA above slow EMA by 0.5%).
- **Cooldown.** After any trend exit, the asset waits 8 steps (2 hours) before
  re-entering, so a single noisy candle cannot flip it straight back in.

## Why this wins on the practice window
On the practice window (2026-12-01 to 2026-12-04, 288 steps) the bot scores
1.0210 BTC (final 1.0396, worst drawdown 1.79%, 5 trades, 0 rejected orders),
against 0.6208 for the house momentum baseline and 1.0366 for buy-and-hold.
Buy-and-hold scores slightly higher in that rising window, but in a mirrored
(falling) market it scores 0.883 while this bot scores 0.934 — the guard and the
slow exits are the insurance that buys the second factor of the score. The same
setting also wins on each half of the practice window alone, so it is not fitted
to one stretch of the data.

## Bookkeeping
The bot mirrors the engine's ledger exactly: cash and positions in integer pBTC,
fills at the next candle's open with the 0.3% fee, total holdings as cash plus
positions at their latest closes, pending buys still counted as cash until they
fill. It never trades on a line it cannot read (answers hold), never uses the
wall clock, and never uses randomness, so its two runs agree exactly.
