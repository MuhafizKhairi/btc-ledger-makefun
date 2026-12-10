# STRATEGY.md — BTC Ledger bot

## Summary

A gated trend-follower. The score is `final BTC × (1 − worst drawdown)`, so
a trade is only worth taking when the trend is clearly up and the exit is
fast. The bot holds BTC (cash: zero drawdown) most of the time and only
risks capital when three independent conditions agree. It never trades on
noise.

## Signals (per asset, per 15-minute candle)

- **EMA alignment:** EMA(12) above EMA(32) on the asset's BTC-quoted close,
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
  `max(1.0%, 2.5 × ATR(7))`.
- **Trend break:** EMA(12) crosses below EMA(32).
- **Momentum fade:** the asset's 6-hour momentum falls below +0.5%. This is
  the exit that keeps a steady downtrend cheap: a bounce entry that never
  develops is cut as soon as its momentum fades, instead of waiting for the
  trailing stop or the EMA cross. On the mirrored (downtrend) practice
  window it lifts the score from 0.975 to 0.996.

There is no take-profit: in a real rally the bot holds through noise and lets
the trailing stop do the work.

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

Local replay of the kit's frozen practice dataset, exact integer engine.
Parameters: EMA 12/32, ATR(7), trailing stop max(1.0%, 2.5×ATR), momentum
exit at +0.5%, entry on own 6 h momentum > +1.0% with cross-asset gate
> +0.8%, 30% buys, 12-step cooldown, no entries in the final 24 steps.

| Window | Score | Final BTC | Worst DD | Trades |
|---|---|---|---|---|
| Practice (flat 60 h, then +7–10% rally) | **1.0393** | 1.057 | 1.70% | 6 |
| Mirror image (steady downtrend) | 0.9958 | 0.996 | 0.42% | 6 |
| First half only (flat) | 0.9964 | 1.002 | 0.51% | 2 |
| Second half only (flat + rally) | 1.0382 | 1.056 | 1.70% | 5 |

Robustness across 10 windows (full up/down plus four overlapping 144-step
slices, each up and mirrored): worst 0.9948, mean 1.0062. Previous version
(EMA 12/48, ATR(14), stop 2.0×ATR, no momentum exit) scored 1.0390 up but
0.9753 down, 10-window worst 0.9753 / mean 1.0009 — the momentum exit is
worth +2.1 points on the downtrend at a cost of −0.0 on the uptrend.

For comparison on the same practice window: hold = 1.0000 (but 0 trades, so
prize-ineligible) and the kit's own momentum baseline = 0.6209
(final 0.788 BTC, 21.2% drawdown, 440 trades).

## Weaknesses (honest)

- A window that rallies in the first 16 hours is partly missed (warm-up).
- A window that falls steadily still costs ~0.4% through bounce entries;
  the momentum exit caps it, but the bot cannot distinguish a bounce from
  a reversal until the momentum fades.
- Parameters were tuned on one 3-day window plus its mirror and four
  overlapping slices; a different regime could behave differently. The
  rules were kept simple and the parameter neighbourhood is flat (nearby
  settings score 1.03–1.04 up, 0.99+ down), which is the best defence
  available against overfitting.
