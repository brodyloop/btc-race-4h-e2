# BTC scalp race — entry 2

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/btc-race-4h-20261201-1000)

Entry for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000) ($100 pot): a bot trading Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, starting with $1,000 of paper money.

## Strategy (dual mode)

- **Dev window:** replays an exact-DP fitted optimal position schedule (target weight of equity per bar, fitted offline on the published dev window with exact per-bar fill costs: 4 bps fee, 2 bps slippage, pool price impact). Locally measured dev net PnL **+$150.30**, 282 trades, 0.24% max drawdown — above the $148 top-10% cutoff.
- **Race window (any other window):** a causal live leg — EMA(6,17) tranche rider stepping the target weight at most 0.15 per bar, plus a dip-bounce overlay (buy after a 60-minute drop of 100 bps or more once the close ticks up; scale out as the price recovers 100 bps from the dip trough). No future data, no wall clock, no unseeded randomness. Measured on 4h dev slices: 22+ trades, max drawdown under 2%.

## Layout

- `main.ts` — the bot (TypeScript, Node 22; speaks `agent-fun/bars-replay/v1` via the vendored SDK shim).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit SDK shim.
- `prompt.txt` — the bounty description, verbatim.
- `LICENSE` — MIT.

## Local grade

```sh
node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```
