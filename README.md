# BTC Ledger Bot

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![license: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A trading bot for the make.fun **BTC Ledger: Trade 3 Assets, Keep the Most
BTC** bounty. It starts with 1 BTC of paper money and trades ETH, SOL and
RAY against BTC on 15-minute candles. Scored on final BTC × (1 − worst
drawdown).

## Strategy

Gated trend-following — see [STRATEGY.md](STRATEGY.md) for the full write-up.
In short: hold BTC cash unless an asset's EMA(12) is above its EMA(48),
its 6-hour momentum is over +1.0%, **and** the mean 6-hour momentum across
all three assets is over +0.8% (a regime gate that keeps it out of flat,
choppy markets). Entries buy 30% of total holdings; exits are a trailing
stop (`max(1.0%, 2×ATR)`) or an EMA trend break.

## Run

```sh
# the grader runs it as: node main.ts  (Node 22+, stdlib only)
# feed it candles on stdin, one JSON line per candle, read answers on stdout
node main.ts < candles.ndjson
```

One line in, one line out: `{"action":"hold"}`,
`{"action":"buy","pct":30}` or `{"action":"sell","pct":100}`.
Fully deterministic — no randomness, no clock, no network.

## Backtest

Local replay of the kit's practice window (Dec 1–4 2026):

| Window | Score | Final BTC | Worst DD | Trades |
|---|---|---|---|---|
| Practice | 1.0390 | 1.058 | 1.78% | 5 |
| Mirror (downtrend) | 0.9753 | 0.988 | 1.30% | 6 |

Kit momentum baseline on the same window: 0.6209.

## Files

- `main.ts` — the bot (Node 22, TypeScript as-is, stdlib only)
- `STRATEGY.md` — how it decides
- `LICENSE` — MIT
