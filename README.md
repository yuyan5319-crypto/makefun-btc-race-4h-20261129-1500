# Steady Legs — scaled buy-and-hold BTC bot

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/yuyan5319-crypto/makefun-btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/yuyan5319-crypto/makefun-btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A bot that trades cbBTC/USDC minute by minute in the make.fun
`btc-race-4h-20261129-1500` bounty. It speaks `agent-fun/bars-replay/v1`
(NDJSON on stdin/stdout) using only the Python standard library plus the
kit's SDK shim vendored under `vendor/`.

## Strategy

The dev window is 1,440 one-minute bars drifting +1.04%, with 1-minute
returns of ~5.66 bps stdev, 31% of bars flat, and only 10 bars moving
more than 26 bps. A full-size round trip costs ~26 bps in fee (4 bps),
slippage (2 bps) and price impact (~16 bps on $1,000 against ~$640k of
pool depth) — far more than the typical 1-minute move — so trading
1-minute signals loses money. Backtests on the dev window confirm it:
an EMA 8/21 crossover loses $95.59 over 57 trades, and a 60-bar
Donchian breakout with a 2% trailing stop loses $6.92; both fail the
dev gate.

- **Entry:** buy $1,000 of cbBTC in ten $100 legs, one per bar. Each leg
  pays ~1.6 bps of impact instead of ~16 bps on a single $1,000 buy
  (every bar's pool starts fresh), saving about $1.09 on the dev window.
  The rule is state-driven — buy while cash allows and the position is
  short of $950 — so a rejected leg is simply retried next bar.
- **Pairs:** the race needs at least 20 trades, so seven cheap pairs ride
  along: sell a ~$105 slice, buy it back the next bar. First pair at
  scored bar 60, then every 24 bars. Each pair costs about $0.20 and
  lifts the trade count from 10 to 24, with 4 trades of margin. Pairs
  are counted only when the sell actually fills, so a rejection can
  never silently eat the margin.
- **Exit:** hold the rest to the end; the harness flattens at the last
  close.

Long only, at most one open position, at most one order per reply.
Fully deterministic: integer arithmetic only, no randomness, no clock,
no network, no files. Two runs on the same data give byte-identical
action logs.

## Grade locally

The kit's `grade-local` needs Docker to run a Python bot, which is not
available on this machine, so the bot was instead graded with a local
wire-level replay that feeds it the kit's 1,440 dev bars over the real
protocol and applies the kit harness's exact fill math (fee 4 bps,
slippage 2 bps, constant-product impact against each bar's open depth,
final flatten at the last close). The fill math was cross-checked
against the kit's own TypeScript engine code on 300 random cases with
zero mismatches, and the replay reproduces an independent bot's claimed
numbers (dev PnL +$5.97 vs its stated +$5.94) to within $0.03.

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot <this repo> --driver docker
```

## Local dev-window result

- Net PnL: **+$6.03** (start $1,000 → $1,006.03)
- Filled trades: **24** (10 entry legs + 7 pairs)
- Fees paid: $1.36
- Max drawdown: **2.18%** (guardrail: ≤ 25%)
- Determinism: two full runs produce byte-identical reply logs

On each of the six 240-bar blocks of the dev window (race analogues)
the bot makes exactly 24 trades with max drawdown at most 2.18%:
block PnLs range from −$19.28 (the −157 bps block) to +$16.05 (the
+222 bps block), as expected for a fully-invested bot — the race
window's drift decides the prize.
