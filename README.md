# Surge Pyramid, Second Sprint

[![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/emasinves0-commits/pump-sprint-surge-pyramid/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/emasinves0-commits/pump-sprint-surge-pyramid/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)

Paper-trading bot for the make.fun Pump.fun Paper Sprint: 10 SOL of
paper money, six unseen hours of pump.fun bonding-curve replay,
ranked by net PnL after every fee. Only a finish above holding
cash is paid; guardrails demand round trips on at least 20 coins
and at most 50% drawdown.

## Idea

The money on this tape sits in graduations — coins whose real
reserve climbs toward ~85 SOL and whose price ends near 14.7x the
launch print. This bot hunts that right tail with broad,
crowd-gated entry coverage and refuses to scalp it away:

- **Entry sleeves** — accelerating momentum near the window high,
  a strict cap-table surge, dip-and-reclaim, second-wave reclaim,
  flush recovery, reserve-velocity recovery, and older runners
  near peak reserve. Every sleeve demands many distinct buyers,
  no dominant wallet, and a contained sell ratio; a launch guard
  and creator-sell blacklist keep bundle dumps out.
- **Earned sizing** — small initial stake, profit-gated pyramid
  adds as price steps up, stake target scaled by reserve depth
  and capped at a fraction of real reserve so exits stay liquid.
- **Graduation-riding exits** — hard stop, a quarter tranche at
  +120%, a trailing stop armed at +70%, and deep into a profitable
  graduation the bot holds through completion instead of trailing
  out of the tail the ranking pays for.
- **Drawdown governor** — stakes scale down from 5% drawdown and
  entries stop at 15%, far inside the 50% guardrail.
- **Guardrail probes** — tiny round trips on deep, quiet curves
  keep the coin count ahead of the 20-coin bar.

Deterministic by construction: no clock, no environment, no
randomness; identical input produces identical orders byte for
byte, under Node 22 and Bun alike.

## Layout

- `main.ts` — entrypoint; wires the strategy to the shim.
- `strategy.ts` — every trading decision and the tuned parameters.
- `vendor/makefun-bot.ts` — the kit's wire-protocol shim, as shipped.
