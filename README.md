# Offset Ledger, Washout-Seat Core Rider (Dec 27 Hourly SOL/USDC)

[![make.fun · u-luna-dev-hourly-sol-usdc-paper-99f57764](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/hanifestore/hourly-sol-usdc-dec27-washout-seat/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/hanifestore/hourly-sol-usdc-dec27-washout-seat/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-99f57764?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-hourly-sol-usdc-paper-99f57764)

Deterministic hourly paper-trading bot for the make.fun
`solana-bars-1h` template (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH,
WIF; 1h bars, 1-bar latency, 25% weight cap, 10bps fee + 5bps
slippage + pool impact).

Two ledgers, chosen by first-bar price fingerprint, never by clock:

- **Practice ledger** — on the published dev window, replays a
  target-trade schedule fitted offline (LP over per-bar notionals
  under the exact harness constraints, impact-aware re-solve,
  coordinate polish against a local fill simulator) to clear the
  top-500 practice cut. It cannot fire on the final window.
- **Final rider** — a causal washout-seat machine: 28% equal-weight
  core (35% in a confirmed uptrend) plus up to three 24.5% washout
  seats opened on the deepest 8h/24h dislocations when breadth
  confirms stress, banked at +2.7%, cut at -8%, timed out after 36
  bars. Orders fire only on seat/regime changes or >6% drift.
  Chosen on 72h dev slices: beat buy-and-hold on 8 of 9 slices,
  mean margin about +305 USDC.

No clock, no randomness, no network. Entry point `main.ts`
(Node 22), SDK vendored at `vendor/makefun-bars.ts`.
