# Live-tracked 0DTE SPX Iron Condor Tally (30pt vs 40pt OTM, $20-wide, 2 contracts)

Rebuilt 2026-11-12 after discovering the running tally had only ever lived in
chat replies (never persisted), which made it unrecoverable across a context
reset. Rebuilt deterministically from real OHLC (`providers.get_price_history`)
and VIX-at-open (`providers.get_vix_history`), using the exact rule documented
in the project: strikes = nearest $5 to Open +/- 30 or 40 points, $20-wide
wings; model entry credit from `backtest.simulate_chain` priced at the
**9:30am market open** (not current wall-clock time -- `time_to_expiration_years(0)`
defaults to `now=datetime.now()`, which silently went near-zero when this
script was first run near the close; always pass
`now=_market_open_datetime(trade_date)` explicitly). Settlement:
`call_loss = min(max(close - short_call, 0), 20)`,
`put_loss = min(max(short_put - close, 0), 20)`,
`pnl_per_contract = credit - call_loss - put_loss`.

This reconstruction uses the Open-based fallback for every day (not each
morning's actual live 9:32am broker-ish quote), so it may differ slightly
from what was reported live in chat on days the live quote was usable --
but it is internally consistent and reproducible, and is the authoritative
record going forward. Append one row per day at each 4:05pm EOD check
instead of rebuilding from memory.

| Date | Open | Close | 30pt strikes (call/put) | 30pt win | 30pt P&L (2 ctr) | 40pt strikes (call/put) | 40pt win | 40pt P&L (2 ctr) |
|---|---|---|---|---|---|---|---|---|
| 2026-10-15 | 7687.31 | 7744.06 | 7715/7660 | loss | -$2,866.92 | 7725/7650 | loss | -$3,092.51 |
| 2026-10-16 | 7745.32 | 7659.44 | 7775/7715 | loss | -$3,026.18 | 7785/7705 | loss | -$3,420.63 |
| 2026-10-19 | 7702.77 | 7690.73 | 7735/7670 | WIN | +$1,222.08 | 7745/7660 | WIN | +$800.85 |
| 2026-10-20 | 7679.01 | 7712.57 | 7710/7650 | loss | +$704.95 | 7720/7640 | WIN | +$797.99 |
| 2026-10-21 | 7736.43 | 7757.17 | 7765/7705 | WIN | +$1,110.36 | 7775/7695 | WIN | +$698.97 |
| 2026-10-22 | 7694.62 | 7663.43 | 7725/7665 | loss | +$894.90 | 7735/7655 | WIN | +$788.70 |
| 2026-10-23 | 7637.18 | 7623.68 | 7665/7605 | WIN | +$1,287.45 | 7675/7595 | WIN | +$862.56 |
| 2026-10-26 | 7639.70 | 7676.77 | 7670/7610 | loss | -$21.90 | 7680/7600 | WIN | +$905.03 |
| 2026-10-27 | 7699.47 | 7722.60 | 7730/7670 | WIN | +$1,224.55 | 7740/7660 | WIN | +$803.27 |
| 2026-10-28 | 7735.56 | 7743.98 | 7765/7705 | WIN | +$1,132.59 | 7775/7695 | WIN | +$718.94 |
| 2026-10-29 | 7699.61 | 7720.39 | 7730/7670 | WIN | +$1,089.00 | 7740/7660 | WIN | +$679.75 |
| 2026-10-30 | 7631.07 | 7580.07 | 7660/7600 | loss | -$2,777.71 | 7670/7590 | loss | -$1,197.73 |
| 2026-11-02 | 7610.83 | 7541.40 | 7640/7580 | loss | -$2,734.43 | 7650/7570 | loss | -$3,158.21 |
| 2026-11-03 | 7552.92 | 7568.92 | 7585/7525 | WIN | +$1,495.71 | 7595/7515 | WIN | +$1,065.43 |
| 2026-11-04 | 7635.81 | 7688.62 | 7665/7605 | loss | -$2,713.39 | 7675/7595 | loss | -$1,862.34 |
| 2026-11-05 | 7678.72 | 7353.73 | 7710/7650 | loss | -$2,916.19 | 7720/7640 | loss | -$3,324.93 |
| 2026-11-06 | 7377.65 | 7376.86 | 7410/7345 | WIN | +$1,899.78 | 7420/7335 | WIN | +$1,487.20 |
| 2026-11-09 | 7422.24 | 7549.94 | 7450/7390 | loss | -$2,265.88 | 7460/7380 | loss | -$2,689.49 |
| 2026-11-10 | 7513.09 | 7520.93 | 7545/7480 | WIN | +$1,312.09 | 7555/7470 | WIN | +$885.75 |
| 2026-11-11 | 7586.65 | 7619.38 | 7615/7555 | loss | +$360.89 | 7625/7545 | WIN | +$814.90 |
| 2026-11-12 | 7550.84 | 7592.40 | 7580/7520 | loss | -$1,299.08 | 7590/7510 | loss | +$283.00 |
| 2026-11-13 | 7616.85 | 7561.67 | 7645/7585 | loss | -$2,758.20 | 7655/7575 | loss | -$1,846.49 |
| 2026-11-16 | 7513.98 | 7416.59 | 7545/7485 | loss | -$2,666.31 | 7555/7475 | loss | -$3,093.49 |
| 2026-11-17 | 7411.02 | 7340.53 | 7440/7380 | loss | -$2,420.35 | 7450/7370 | loss | -$2,849.59 |
| 2026-11-18 | 7355.69 | 7323.63 | 7385/7325 | loss | +$1,378.41 | 7395/7315 | WIN | +$1,225.19 |
| 2026-11-19 | 7389.26 | 7175.83 | 7420/7360 | loss | -$2,512.94 | 7430/7350 | loss | -$2,943.14 |
| 2026-11-20 | 7150.39 | 6910.39 | 7180/7120 | loss | -$2,097.91 | 7190/7110 | loss | -$2,510.20 |
| 2026-11-23 | 7227.41 | 7237.17 | 7255/7195 | WIN | +$2,077.30 | 7265/7185 | WIN | +$1,682.25 |
| 2026-11-24 | 7172.33 | 7201.09 | 7200/7140 | loss | +$1,555.17 | 7210/7130 | WIN | +$1,351.71 |
| 2026-11-25 | 7060.33 | 7182.78 | 7090/7030 | loss | -$2,149.29 | 7100/7020 | loss | -$2,565.63 |
| 2026-11-27 | 7262.61 | 7297.49 | 7295/7235 | loss | +$1,712.00 | 7305/7225 | WIN | +$1,630.00 |
| 2026-11-30 | 7328.27 | 7344.73 | 7360/7300 | WIN | +$1,571.90 | 7370/7290 | WIN | +$1,142.37 |

**Totals over 32 trading days:**
- **30pt/$20:** 11 wins / 21 losses, net P&L (2 contracts) = **-$13,197.54**
- **40pt/$20:** 18 wins / 14 losses, net P&L (2 contracts) = **-$15,930.54**

Note: "win"/"loss" marks whether a short strike was breached by the close, not
the sign of that day's P&L -- a small breach can still net positive if the
day's credit comfortably covers it (e.g. 2026-10-20, 2026-11-11, 2026-11-24
and 2026-11-27 for 30pt, 2026-11-12 for 40pt). 2026-11-26 was Thanksgiving
(market holiday, no row); 2026-11-27 was a half-day (NYSE closed 1:00pm ET),
settled against that session's actual close. 2026-11-30's morning/midday
checks were missed this session (worker process restarted mid-cycle), so
that day is settled using strikes reconstructed from the actual Open per the
standard fallback, same as any other missed-morning-check day.

**Takeaway so far:** both structures are net losers across this 32-day
window. The final week of October/November was a near-uninterrupted stretch
of max-loss days (11/12 through 11/20), with 11/19 and 11/20 rivaling or
exceeding 11/5 as the worst of the whole tracking period. Since then, four
of the last five sessions (11/23, 11/24, 11/27, 11/30) have been calm,
net-positive days for both structures, with only 11/25's violent round trip
(max loss on the call side) breaking the recovery. The 40pt structure still
has more wins (18 vs 11) but a larger net loss than the 30pt structure,
reinforcing the standing finding that extra OTM distance helps only on
borderline days and provides no protection once SPX moves several percent in
a session -- which has now happened on both sides of the market in this
window (10/30, 11/5, 11/19, 11/20 on the downside; 11/25 on the upside).
