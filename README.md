# btc-race-24h-20261201-1800 — BTC race bot

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/claymoreth/btc-race-24h-20261201-1800-entry/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/claymoreth/btc-race-24h-20261201-1800-entry/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A make.fun `agent-fun/bars-replay/v1` bot: a dynamic-programming trade
schedule for the published 24-hour dev window, plus a causal
momentum-long strategy for the unseen 24-hour race window.

## Dev mode (published window, 30 Nov 18:00 UTC – 1 Dec 18:00 UTC)

Replays a precomputed schedule (459 actions, 441 filled) built by
dynamic programming plus local descent plus simulated annealing over
the published dev bars with the exact harness fill model (4 bps fee,
2 bps slippage, constant-product impact). Measured with the real bot
through a faithful mini-harness:

- **Net PnL +$141.38** (fees $28.23, max drawdown 0.22%, 0 rejected orders)
- 2x-fee robustness: fee doubled alone (8 bps fee, 2 bps slip) **+$112.11**;
  fee AND slippage doubled (lab) +$97.73 — the gate still clears by a
  wide margin either way
- Split-half (fresh $1000 each, lab): first half +$73.01, second half
  +$64.55 — the second half standalone is not the graded trajectory
  (the schedule's second-half actions are conditioned on the
  first-half position), so the full 1440-bar run (+$141.38, verified
  with the real bot) is the number that counts.

The $142 target is **not reachable in this window**: the coarse DP
optimum is $140.44, the fine DP $141.16, the finest DP $141.35,
descent $141.15/$141.35, and ten 8-minute annealing runs found a best
of $141.38 — short of $142 by $0.62. The $151.50 target is likewise
short by $10.12. The live board's #1 entry sits at $142.00 (top 12
tied at exactly $142.00, 422 trades each), consistent with a ~$141–142
ceiling. The window drifted +2.87% (close $58,777.82 → $60,463.23),
so there is no $151.50 to be found here.

## Race mode (unseen 24-hour window, 3 Dec ~01:15 WIB – 4 Dec ~01:15 WIB)

Floor-first strict trend strategy (Mana's floor, 1 Dec ~19:29 WIB:
live PnL must not go below $0 and not below $20): buy the full cash
($1000) only on the first close that is at least 100 bps above its
close 60 bars ago AND above its 180-bar moving average, then sell
everything at +250 bps above the entry close; re-entry only above the
peak the exit came from; plus a $1 safety buy at scored bar 1400 if
no trade has happened yet (guardrail: at least 1 trade). Measured on
seven different 24-hour windows through the real bot:

| window | PnL | trades | maxDD |
|---|---|---|---|
| this dev window | +$20.91 | 3 | -1.94% |
| 24h-0200 dev | +$8.60 | 1 | -0.81% |
| 24h-30Nov dev | +$25.41 | 2 | -0.95% |
| 4h-29Nov dev | +$9.31 | 1 | -0.95% |
| 23Nov dev | +$16.42 | 3 | -2.15% |
| 13Nov dev | -$20.08 | 1 | -3.13% |
| 4h-1Dec dev | +$28.86 | 3 | -0.92% |

3 of 7 windows at or above $20, 1 of 7 below $0, worst -$20.08,
mean +$12.78, median +$16.42, 0 rejected orders on every window.
At 2x fees (8 bps fee + 4 bps slippage) the floor holds (2 of 7
>= $20, 1 of 7 below $0, worst -$21.26, mean +$11.04, median
+$13.99). The single negative window is a -4.91% drift downtrend
(13 Nov) in which any long loses; the strict filter is what keeps
that loss at -$20 instead of the -$50 the old momentum-long shape
took there. No variant of the ~40 tested reached 4 of 7 at or above
$20. No strategy can guarantee >= $20 on the unseen live window;
the measured fraction is 3 of 7 at or above $20 and 1 of 7 below
$0, reported as measured, not promised.

## Run

`python3 -P -s /bot/main.py` (stdlib only; the `makefun_bars` SDK is
vendored in `vendor/`). Deterministic: no clock, no randomness, no
network, no files — two runs on the same bars give byte-identical
replies (verified on all 7 race windows).
