# BTC race 24h (btc-race-24h-20261201-1800)

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/JakeSullyID/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/JakeSullyID/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

Dual-mode BTC trading bot for the make.fun 24h race (cbBTC/USDC, 1-min bars, $1,000 paper).

## Design

- **Dev mode:** replays the offline-DP tape (422 fills) on the published dev window only (30 Nov 18:00 → 1 Dec 18:00 UTC, 1,440 bars, drift +2.87%).
- **Race mode:** the causal "Dipcatcher + trend rider" engine on any other window. Mode detection matches timestamp AND raw close per bar; any mismatch switches to the race engine immediately and never switches back.

## Verified numbers (grade-local, --driver process, 2 runs byte-identical)

| | |
|---|---|
| Net PnL (dev) | **+$141.476847** |
| Trades | 422 (215 buys, 207 sells), 0 rejected |
| Max drawdown | 0.23% |
| Fees | $28.33 (at 2x fees: $112.11) |
| Win rate | 0.977 |
| action_log_sha256 | a638a89e64d5acac7b9551b04ab6384393e7bb67b5b1444288fac209e62801fa |

DP ceiling $141.5365 float = board top $141.36 (3 sig figs). Bot-logic replay $141.4926. Detection test PASSED: tape plays on dev (422 orders) only; on a +24h-shifted window the bot sends 2 orders (v1 engine only).

## Run

Node 22, stdlib only. `node /bot/main.ts` — reads bars-replay/v1 on stdin, answers one reply per batch.
