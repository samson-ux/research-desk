# PAPER day report 2026-12-22

No broker. No orders. No real money. Prices are Yahoo chart bars only.

Day P&L: $-6.55 (-0.703%)  |  equity $931.96 -> $925.41
Trades: 3  wins: 0  win rate: 0%
Rules version (day): 6  mode: LIVE-PAPER  job: B  jobs: ['A', 'B']  halted: False
Open positions at report time: 0

## Startup

- STARTUP: Job B started at 2026-12-22 11:32:01 CST, after its entry window opened at 11:25 CT. No backfill of missed entry windows.

## Stall / missed window (no backfill)

- STALL: 8.9 min gap (08:37–08:45 CT) missed_windows=['R8']
- STALL: 32.2 min gap (08:59–09:32 CT) missed_windows=[]
- STALL: 5.7 min gap (10:01–10:06 CT) missed_windows=[]
- STALL: 6.0 min gap (10:32–10:38 CT) missed_windows=[]
- STALL: 7.8 min gap (10:52–11:00 CT) missed_windows=[]
- STALL: 8.0 min gap (11:46–11:54 CT) missed_windows=[]
- STALL: 5.8 min gap (12:21–12:26 CT) missed_windows=[]
- STALL: 9.1 min gap (12:40–12:50 CT) missed_windows=[]
- STALL: 8.9 min gap (13:04–13:12 CT) missed_windows=[]
- STALL: 8.5 min gap (13:27–13:36 CT) missed_windows=[]
- STALL: 8.9 min gap (13:50–13:59 CT) missed_windows=[]
- STALL: 8.5 min gap (14:14–14:22 CT) missed_windows=[]
- STALL: 13.2 min gap (14:37–14:50 CT) missed_windows=[]
- missed_entry_window: True

## Trades

- 08:35:09->08:46:15  long AFRM  rule=R8  pnl=$-2.92  R=-1.06  exit=STOP  hold=4.0m
- 08:35:09->08:46:15  short XOM  rule=R8  pnl=$-1.98  R=-1.09  exit=STOP  hold=6.0m
- 08:35:09->08:46:15  short OXY  rule=R8  pnl=$-1.64  R=-1.09  exit=STOP  hold=6.0m

## Per-rule this session

| rule | experimental | trades | wins | P&L |
|---|---|---|---|---|
| R8 | False | 3 | 0 | -6.55 |

## Cumulative paper account

Sessions: 50  start $1000.00 -> $925.41  total P&L $-74.59 (-7.459%)
Cumulative trades: 148  wins: 66  win rate: 45%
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
- 2026-12-04: $-5.75 (-0.601%)  trades=3 wins=1  end=$949.84  rules_v=6
- 2026-12-07: $-3.32 (-0.350%)  trades=2 wins=1  end=$946.52  rules_v=6
- 2026-12-08: $-7.98 (-0.843%)  trades=3 wins=1  end=$938.54  rules_v=6
- 2026-12-09: $-12.03 (-1.282%)  trades=3 wins=0  end=$926.50  rules_v=6
- 2026-12-10: $+7.71 (+0.832%)  trades=3 wins=3  end=$934.21  rules_v=6
- 2026-12-11: $-2.81 (-0.301%)  trades=2 wins=1  end=$931.40  rules_v=6
- 2026-12-14: $-14.23 (-1.528%)  trades=3 wins=0  end=$917.17  rules_v=6
- 2026-12-15: $+7.38 (+0.805%)  trades=3 wins=2  end=$924.55  rules_v=6
- 2026-12-16: $-0.10 (-0.011%)  trades=3 wins=2  end=$924.46  rules_v=6
- 2026-12-17: $-2.57 (-0.278%)  trades=3 wins=1  end=$921.89  rules_v=6
- 2026-12-18: $+4.68 (+0.507%)  trades=3 wins=2  end=$926.57  rules_v=6
- 2026-12-21: $+5.40 (+0.582%)  trades=3 wins=2  end=$931.96  rules_v=6
- 2026-12-22: $-6.55 (-0.703%)  trades=3 wins=0  end=$925.41  rules_v=6

## Per-rule cumulative (separate buckets)

- R6 EXPERIMENTAL: n=8 wins=2 wr=25%  pnl=$-2.56  avgR=-0.4665  sessions=['2026-10-15', '2026-10-19', '2026-10-20']
- R7 EXPERIMENTAL: n=13 wins=4 wr=31%  pnl=$-2.63  avgR=-0.3701  sessions=['2026-10-15', '2026-10-16']
- R8: n=116 wins=57 wr=49%  pnl=$-57.63  avgR=-0.1135  sessions=['2026-10-15', '2026-10-16', '2026-10-19', '2026-10-20', '2026-10-21', '2026-10-22', '2026-10-26', '2026-10-27', '2026-10-28', '2026-10-29', '2026-10-30', '2026-11-02', '2026-11-03', '2026-11-05', '2026-11-06', '2026-11-09', '2026-11-11', '2026-11-12', '2026-11-13', '2026-11-17', '2026-11-18', '2026-11-19', '2026-11-20', '2026-11-23', '2026-11-24', '2026-11-27', '2026-12-01', '2026-12-02', '2026-12-03', '2026-12-04', '2026-12-07', '2026-12-08', '2026-12-09', '2026-12-10', '2026-12-11', '2026-12-14', '2026-12-15', '2026-12-16', '2026-12-17', '2026-12-18', '2026-12-21', '2026-12-22']
- NR7 EXPERIMENTAL: n=11 wins=3 wr=27%  pnl=$-11.77  avgR=-0.3096  sessions=['2026-10-16', '2026-10-19', '2026-10-20']

Paper only.
