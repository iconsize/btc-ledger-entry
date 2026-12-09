# BTC Ledger bot — slow dual-EMA trend following

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/iconsize/btc-ledger-entry/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/iconsize/btc-ledger-entry/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

Entry for **BTC Ledger: Trade 3 Assets, Keep the Most BTC** (pot $50, 1st $30 /
2nd $14 / 3rd $6) on [make.fun](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).

## What it is

`main.py` (Python 3.13, standard library only) is a trading bot for the
`agent-fun/btc-ledger/v1` protocol. It reads one JSON candle line per asset from
stdin (ETH, SOL, RAY quoted in BTC, 15-minute candles) and answers each with one
JSON decision — `hold`, `buy` (20–100% of total holdings) or `sell` — before the
next line arrives. It starts with 1 BTC of paper money, pays a 0.3% fee per trade,
and is scored on final BTC × (1 − worst drawdown) over the 72-hour final window.

## Strategy

Slow dual-EMA trend following (fast span 48, slow span 192) with 0.2% hysteresis,
30% position sizing per asset, a 5% per-asset stop, a 4% portfolio drawdown guard
that exits everything, and a 2-hour cooldown after exits. Full reasoning in
[STRATEGY.md](STRATEGY.md).

## Practice result

On the practice window (2026-12-01 to 2026-12-04, 288 steps, kit dataset):

| entry | score (BTC) | final (BTC) | worst drawdown | trades |
|---|---|---|---|---|
| this bot | **1.0210** | 1.0396 | 1.79% | 5 |
| house momentum baseline | 0.6208 | 0.7879 | 21.21% | 440 |
| buy-and-hold (34% each) | 1.0366 | 1.0520 | 1.46% | 2 |

In a mirrored (falling) market this bot scores 0.934 against 0.883 for
buy-and-hold — the guard and slow exits are the downside insurance.

## Run it

```bash
python3 main.py < candles.ndjson
```

Deterministic: two runs on the same input give byte-identical decisions.
No network, no wall clock, no randomness.
