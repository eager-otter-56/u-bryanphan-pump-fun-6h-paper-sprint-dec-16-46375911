[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/eager-otter-56/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/eager-otter-56/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)

# Minimum-Bleed Qualifiers + Lottery Tickets

A deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`agent-fun/replay/v2`), built for the Pump.fun 6H Paper Sprint.

Orders execute a couple of slots after they are decided, and prices gap: a
whale sell can halve a bonding curve between two batches, so a stop-loss
exits at the gapped price, not at the stop level. Offline replay of the dev
window with gap-realistic execution showed every flow-following family —
fresh-coin momentum, dip-buying, mid-curve breakouts, graduation-zone
following — losing after the 1.25%-per-side fees, averaging roughly
0.87–0.96 of stake per trade in both halves of the window. A sized version
of this bot confirmed it on the local grader at −2.71 SOL on the dev window.

So this version plays the tournament structure. Prizes need net PnL above
zero and round trips on at least 20 coins, so it:

- clears the bar with the cheapest possible trades — 24 qualifier scalps of
  0.012 SOL on established coins with buy-dominated flow, quick
  take-profit/stop/time exits, then stops;
- spends a bounded amount on variance — at most four 0.04 SOL early-coin
  tickets with a trailing exit and no take-profit, where one completion pays
  for everything;
- keeps the rest of the 10 SOL in cash, which every measured strategy failed
  to beat at size.

One shot per coin, ever. Total planned exposure is about 0.45 SOL.

## Layout

- `main.ts` — the strategy (entrypoint, run by the grader as `node main.ts`)
- `vendor/makefun-bot.ts` — the kit's TypeScript SDK shim, vendored unchanged

## Notes

Paper money only; no real funds are traded. The bot is deterministic: no
clock, no randomness, ties broken by event order within a batch.
