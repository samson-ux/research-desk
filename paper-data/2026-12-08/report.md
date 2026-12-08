# PAPER day report 2026-12-08

No broker. No orders. No real money. Prices are Yahoo chart bars only.

Day P&L: $-7.98 (-0.843%)  |  equity $946.52 -> $938.54
Trades: 3  wins: 1  win rate: 33%
Rules version (day): 6  mode: LIVE-PAPER  job: B  jobs: ['A', 'B']  halted: False
Open positions at report time: 0

## Startup

- STARTUP: Job B started at 2026-12-08 11:36:53 CST, after its entry window opened at 11:25 CT. No backfill of missed entry windows.

## Stall / missed window (no backfill)

- STALL: 10.8 min gap (08:58–09:08 CT) missed_windows=[]
- STALL: 15.0 min gap (09:22–09:37 CT) missed_windows=[]
- STALL: 28.1 min gap (10:04–10:32 CT) missed_windows=[]
- STALL: 21.2 min gap (10:54–11:16 CT) missed_windows=[]
- STALL: 7.8 min gap (11:29–11:36 CT) missed_windows=[]
- STALL: 20.2 min gap (11:50–12:11 CT) missed_windows=[]
- STALL: 24.7 min gap (12:40–13:04 CT) missed_windows=[]
- STALL: 25.7 min gap (13:34–14:00 CT) missed_windows=[]
- STALL: 5.8 min gap (14:14–14:20 CT) missed_windows=[]
- STALL: 12.2 min gap (14:34–14:46 CT) missed_windows=[]
- missed_entry_window: False

## Trades

- 08:35:09->08:39:09  short INTC  rule=R8  pnl=$0.89  R=0.23  exit=TARGET  hold=4.0m
- 08:35:09->08:40:09  short META  rule=R8  pnl=$-5.04  R=-1.03  exit=STOP  hold=5.0m
- 08:35:09->10:33:14  long UBER  rule=R8  pnl=$-3.83  R=-1.04  exit=STOP  hold=115.0m

## Per-rule this session

| rule | experimental | trades | wins | P&L |
|---|---|---|---|---|
| R8 | False | 3 | 1 | -7.98 |

## Cumulative paper account

Sessions: 40  start $1000.00 -> $938.54  total P&L $-61.46 (-6.146%)
Cumulative trades: 119  wins: 53  win rate: 45%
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

## Per-rule cumulative (separate buckets)

- R6 EXPERIMENTAL: n=8 wins=2 wr=25%  pnl=$-2.56  avgR=-0.4665  sessions=['2026-10-15', '2026-10-19', '2026-10-20']
- R7 EXPERIMENTAL: n=13 wins=4 wr=31%  pnl=$-2.63  avgR=-0.3701  sessions=['2026-10-15', '2026-10-16']
- R8: n=87 wins=44 wr=51%  pnl=$-44.50  avgR=-0.1259  sessions=['2026-10-15', '2026-10-16', '2026-10-19', '2026-10-20', '2026-10-21', '2026-10-22', '2026-10-26', '2026-10-27', '2026-10-28', '2026-10-29', '2026-10-30', '2026-11-02', '2026-11-03', '2026-11-05', '2026-11-06', '2026-11-09', '2026-11-11', '2026-11-12', '2026-11-13', '2026-11-17', '2026-11-18', '2026-11-19', '2026-11-20', '2026-11-23', '2026-11-24', '2026-11-27', '2026-12-01', '2026-12-02', '2026-12-03', '2026-12-04', '2026-12-07', '2026-12-08']
- NR7 EXPERIMENTAL: n=11 wins=3 wr=27%  pnl=$-11.77  avgR=-0.3096  sessions=['2026-10-16', '2026-10-19', '2026-10-20']

Paper only.
