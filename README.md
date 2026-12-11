# SURGE v3 — Pump.fun 6h Paper Sprint

[![competition](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/fouroneadoa/pumpfun-6h-sprint-cfe357b3/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/fouroneadoa/pumpfun-6h-sprint-cfe357b3/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

A burst-momentum trading bot for the [make.fun](https://make.fun) pump.fun replay
sprint. It buys only while fresh SOL is flooding into a coin faster than it can
be sold — at least 12 SOL of net inflow over 45 slots, from at least 12 distinct
buyers, accelerating, near the all-time high — then rides the move with a dense
pyramid of small adds while fractional trims bank profit at fixed rungs. A
pace-keeper probe sleeve guarantees the 20-coin round-trip guardrail in a quiet
window, and positions near graduation switch to a wide-trail ride mode.

Deterministic, standard library only, Node 22. Entrypoint: `main.ts`, speaking
agent-fun/replay/v2 through the vendored shim in `vendor/makefun-bot.ts`.
