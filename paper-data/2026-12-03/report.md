# PAPER day report 2026-12-03

No broker. No orders. No real money. Prices are Yahoo chart bars only.

Day P&L: $-3.64 (-0.380%)  |  equity $959.23 -> $955.59
Trades: 3  wins: 1  win rate: 33%
Rules version (day): 6  mode: LIVE-PAPER  job: B  jobs: ['A', 'B']  halted: False
Open positions at report time: 0

## Startup

- STARTUP: Job B started at 2026-12-03 11:30:35 CST, after its entry window opened at 11:25 CT. No backfill of missed entry windows.

## Stall / missed window (no backfill)

- STALL: 8.8 min gap (08:36–08:44 CT) missed_windows=['R8']
- STALL: 18.6 min gap (08:58–09:17 CT) missed_windows=[]
- STALL: 6.8 min gap (09:32–09:39 CT) missed_windows=[]
- STALL: 16.1 min gap (09:53–10:09 CT) missed_windows=[]
- STALL: 9.9 min gap (10:24–10:34 CT) missed_windows=[]
- STALL: 6.1 min gap (10:48–10:54 CT) missed_windows=[]
- STALL: 15.7 min gap (11:08–11:24 CT) missed_windows=[]
- STALL: 16.0 min gap (11:48–12:04 CT) missed_windows=[]
- STALL: 16.2 min gap (12:18–12:34 CT) missed_windows=[]
- STALL: 9.6 min gap (12:49–12:59 CT) missed_windows=[]
- STALL: 16.0 min gap (13:13–13:29 CT) missed_windows=[]
- STALL: 10.3 min gap (13:43–13:53 CT) missed_windows=[]
- STALL: 10.9 min gap (14:08–14:19 CT) missed_windows=[]
- STALL: 8.0 min gap (14:33–14:41 CT) missed_windows=[]
- STALL: 4.1 min gap (14:55–14:59 CT) missed_windows=[]
- missed_entry_window: True

## Trades

- 08:35:16->08:49:06  long TSLA  rule=R8  pnl=$1.99  R=0.52  exit=TARGET  hold=13.0m
- 08:35:16->09:42:32  long OXY  rule=R8  pnl=$-2.78  R=-1.05  exit=STOP  hold=67.0m
- 08:35:16->14:55:39  long XOM  rule=R8  pnl=$-2.85  R=-0.74  exit=EOD_FLATTEN_1455  hold=380.0m

## Per-rule this session

| rule | experimental | trades | wins | P&L |
|---|---|---|---|---|
| R8 | False | 3 | 1 | -3.64 |

## Cumulative paper account

Sessions: 37  start $1000.00 -> $955.59  total P&L $-44.41 (-4.441%)
Cumulative trades: 111  wins: 50  win rate: 45%
- 2026-10-08: $+0.00 (+0.000%)  trades=0 wins=0  end=$1000.00  rules_v=3
- 2026-10-09: $+0.00 (+0.000%)  trades=0 wins=0  end=$1000.00  rules_v=3
- 2026-10-12: $+0.00 (+0.000%)  trades=0 wins=0  end=$1000.00  rules_v=4
- 2026-10-15: $+0.80 (+0.080%)  trades=8 wins=3  end=$1000.80  rules_v=4
- 2026-10-16: $-4.22 (-0.421%)  trades=12 wins=4  end=$996.58  rules_v=5
- 2026-10-19: $+2.00 (+0.201%)  trades=8 wins=4  end=$998.58  rules_v=5
- 2026-10-20: $-4.13 (-0.413%)  trades=13 wins=4  end=$994.46  rules_v=5
- 2026-10-21: $-12.36 (-1.243%)  trades=3 wins=0  end=$982.10  rules_v=6
- 2026-10-22: $-5.16 (-0.526%)  trades=3 wins=1  end=$976.93  rules_v=6
- 2026-10-23: $+0.00 (+0.000%)  trades=0 wins=0  end=$976.93  rules_v=6
- 2026-10-26: $-0.78 (-0.080%)  trades=3 wins=2  end=$976.15  rules_v=6
- 2026-10-27: $+5.76 (+0.590%)  trades=3 wins=3  end=$981.91  rules_v=6
- 2026-10-28: $-2.41 (-0.245%)  trades=3 wins=1  end=$979.50  rules_v=6
- 2026-10-29: $-3.01 (-0.307%)  trades=3 wins=1  end=$976.49  rules_v=6
- 2026-10-30: $-2.20 (-0.226%)  trades=1 wins=0  end=$974.29  rules_v=6
- 2026-11-02: $+6.90 (+0.708%)  trades=3 wins=3  end=$981.19  rules_v=6
- 2026-11-03: $+1.65 (+0.168%)  trades=1 wins=1  end=$982.83  rules_v=6
- 2026-11-04: $+0.00 (+0.000%)  trades=0 wins=0  end=$982.83  rules_v=6
- 2026-11-05: $+1.88 (+0.191%)  trades=3 wins=2  end=$984.71  rules_v=6
- 2026-11-06: $-2.11 (-0.215%)  trades=3 wins=1  end=$982.59  rules_v=6
- 2026-11-09: $-0.83 (-0.084%)  trades=3 wins=2  end=$981.77  rules_v=6
- 2026-11-10: $+0.00 (+0.000%)  trades=0 wins=0  end=$981.77  rules_v=6
- 2026-11-11: $+3.94 (+0.401%)  trades=3 wins=2  end=$985.71  rules_v=6
- 2026-11-12: $-11.77 (-1.194%)  trades=3 wins=0  end=$973.94  rules_v=6
- 2026-11-13: $+2.97 (+0.305%)  trades=3 wins=3  end=$976.91  rules_v=6
- 2026-11-16: $+0.00 (+0.000%)  trades=0 wins=0  end=$976.91  rules_v=6
- 2026-11-17: $-7.32 (-0.750%)  trades=3 wins=0  end=$969.58  rules_v=6
- 2026-11-18: $+9.62 (+0.992%)  trades=3 wins=3  end=$979.21  rules_v=6
- 2026-11-19: $+4.42 (+0.452%)  trades=3 wins=2  end=$983.63  rules_v=6
- 2026-11-20: $-8.12 (-0.826%)  trades=3 wins=1  end=$975.50  rules_v=6
- 2026-11-23: $-10.81 (-1.108%)  trades=3 wins=0  end=$964.69  rules_v=6
- 2026-11-24: $-6.48 (-0.672%)  trades=3 wins=1  end=$958.21  rules_v=6
- 2026-11-25: $+0.00 (+0.000%)  trades=0 wins=0  end=$958.21  rules_v=6
- 2026-11-27: $+7.52 (+0.785%)  trades=2 wins=2  end=$965.73  rules_v=6
- 2026-12-01: $-7.46 (-0.772%)  trades=3 wins=1  end=$958.27  rules_v=6
- 2026-12-02: $+0.96 (+0.100%)  trades=3 wins=2  end=$959.23  rules_v=6
- 2026-12-03: $-3.64 (-0.380%)  trades=3 wins=1  end=$955.59  rules_v=6

## Per-rule cumulative (separate buckets)

- R6 EXPERIMENTAL: n=8 wins=2 wr=25%  pnl=$-2.56  avgR=-0.4665  sessions=['2026-10-15', '2026-10-19', '2026-10-20']
- R7 EXPERIMENTAL: n=13 wins=4 wr=31%  pnl=$-2.63  avgR=-0.3701  sessions=['2026-10-15', '2026-10-16']
- R8: n=79 wins=41 wr=52%  pnl=$-27.46  avgR=-0.0825  sessions=['2026-10-15', '2026-10-16', '2026-10-19', '2026-10-20', '2026-10-21', '2026-10-22', '2026-10-26', '2026-10-27', '2026-10-28', '2026-10-29', '2026-10-30', '2026-11-02', '2026-11-03', '2026-11-05', '2026-11-06', '2026-11-09', '2026-11-11', '2026-11-12', '2026-11-13', '2026-11-17', '2026-11-18', '2026-11-19', '2026-11-20', '2026-11-23', '2026-11-24', '2026-11-27', '2026-12-01', '2026-12-02', '2026-12-03']
- NR7 EXPERIMENTAL: n=11 wins=3 wr=27%  pnl=$-11.77  avgR=-0.3096  sessions=['2026-10-16', '2026-10-19', '2026-10-20']

Paper only.
