# STRATEGY.md — BTC Ledger bot

## Summary

A gated trend-follower. The score is `final BTC × (1 − worst drawdown)`, so
a trade is only worth taking when the trend is clearly up and the exit is
fast. The bot holds BTC (cash: zero drawdown) most of the time and only
risks capital when three independent conditions agree. It never trades on
noise.

## Signals (per asset, per 15-minute candle)

- **EMA alignment:** EMA(12) above EMA(48) on the asset's BTC-quoted close,
  and the close above EMA(12).
- **Own momentum:** close is at least +1.0% above the close 24 steps (6 h)
  ago.
- **Regime gate:** the mean 6-hour momentum across ETH, SOL and RAY is above
  +0.8%. The three assets are 0.5–0.8 correlated, so their mean momentum is
  a cleaner read of the market regime than any single asset; in flat, choppy
  markets the mean hovers near zero and keeps the bot out entirely.
- **Warm-up:** no trades before 64 closes (16 h) of data, so the slow EMA
  and momentum are meaningful.
- **Cooldown:** after an exit, 12 steps (3 h) before the same asset may
  re-enter, to stop whipsaw re-entries.
- **Late window:** no new entries in the final 24 steps; an order decided on
  the last step never fills, and a late position has no time to develop.

## Position sizing

Each entry buys **30% of total holdings** (BTC balance + positions at latest
close). Up to all three assets can be held at once. Buying in thirds keeps a
single bad call cheap and leaves cash to average into a real trend.

## Exits

A position is sold in full (100%) when any of these fires:

- **Trailing stop:** close falls below the position's peak close by more than
  `max(1.0%, 2.0 × ATR(14))`.
- **Trend break:** EMA(12) crosses below EMA(48).

There is no momentum exit and no take-profit: in a real rally the bot holds
through noise and lets the trailing stop do the work.

## Eligibility probe

An entry with no filled trade ranks below every entry that traded and takes
no prize. So after step 200, if nothing has filled yet, the bot takes one
small 20% probe trade on the least-bad signal (trend up, momentum > 0,
mean momentum > −0.2%). The trailing stop caps its loss at ~0.3% of
holdings. In practice the normal rules already produce trades, so the probe
is only insurance for a market that never trends.

## Ledger

The harness never reports the balance, so the bot keeps its own ledger
(BTC balance, positions, pending fills) mirroring the engine's exact integer
rules: fills at the next candle's open, 0.3% fee, `floor` everywhere, sells
capped at the position held. All ledger math is `BigInt`; indicators are
floats (ratios only). The bot is fully deterministic — no randomness, no
clock, no I/O besides stdin/stdout — so two runs give identical decisions.

## Backtest (practice window, Dec 1–4 2026, 288 steps)

Local replay of the kit's frozen practice dataset, exact integer engine:

| Window | Score | Final BTC | Worst DD | Trades |
|---|---|---|---|---|
| Practice (flat 60 h, then +7–10% rally) | **1.0390** | 1.058 | 1.78% | 5 |
| Mirror image (steady downtrend) | 0.9753 | 0.988 | 1.30% | 6 |
| First half only (flat) | 0.9924 | 0.998 | 0.58% | 2 |
| Second half only (flat + rally) | 1.0408 | 1.060 | 1.78% | 3 |

For comparison on the same practice window: hold = 1.0000 (but 0 trades, so
prize-ineligible) and the kit's own momentum baseline = 0.6209
(final 0.788 BTC, 21.2% drawdown, 440 trades).

## Weaknesses (honest)

- A window that rallies in the first 16 hours is partly missed (warm-up).
- A window that falls steadily still costs ~1–2.5% through bounce entries;
  the bot cannot distinguish a bounce from a reversal until the stop fires.
- Parameters were tuned on one 3-day window plus its mirror; a different
  regime could behave differently. The rules were kept simple and the
  parameter neighbourhood is flat (nearby settings score 1.03–1.04 up,
  0.97 down), which is the best defence available against overfitting.
