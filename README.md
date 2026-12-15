# Kestrel Solana Hourly: Regime Exposure + Relative Reversal

[![make.fun · u-kestrel-forge-free-solana-hourly-51dd9972](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Naiononr/u-kestrel-forge-free-solana-hourly-51dd9972/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Naiononr/u-kestrel-forge-free-solana-hourly-51dd9972/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972?utm_source=github&utm_medium=readme&utm_campaign=u-kestrel-forge-free-solana-hourly-51dd9972)

Entry for the make.fun bounty
[u-kestrel-forge-free-solana-hourly-51dd9972](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
by @nai-one.

`main.py` is a self-contained Python 3.13 bot for the
`agent-fun/bars-replay/v1` protocol (standard library only, deterministic:
no clock, environment or randomness). It trades the 7-symbol Solana hourly
universe long-only against the buy-and-hold baseline over a 72-hour forward
window.

## Strategy

- **Opening book:** 75% invested, equal weight across the universe on the
  first tradable bar, so an early rally is not missed before any history
  exists to rank symbols with.
- **Selection:** every 12 bars, rebalance into the top 5 symbols by a
  relative (cross-sectionally demeaned) score blending 3h momentum against
  6h/12h/24h reversal, a price-vs-EMA trend term and a volatility penalty.
  Demeaning keeps selection working in a market-wide trend instead of
  emptying the book when every absolute score turns negative.
- **Exposure:** total invested fraction (30%-100%) follows the equal-weight
  index momentum (6h/12h/24h) plus breadth through a tanh map: de-risk into
  weakness, where cash beats buy-and-hold, and press into strength, where
  only a full book can.
- **Risk:** a 3.5% trailing stop per position, checked every bar, with a
  stopped symbol excluded until the next rebalance; per-symbol weights
  capped at 24% (under the 25% harness cap); a 3.5%-of-equity no-trade band
  keeps fee drag down; sells never fund same-reply buys.

Parameters were chosen for robustness, not dev-window fit: candidate sets
were scored on overlapping 72h windows of the kit dev data plus block-
bootstrap paths under down/flat/up drift, and the chosen set was a balanced
performer across all of them rather than the dev-window optimum.

Run: `python3 -P -s main.py` (speaks the bars-replay protocol on
stdin/stdout).
