# Weekly run, 2026-12-06 21:03 UTC

## Steps

| step                | status   | detail                                                                                                                                                                                                   |   seconds |
|:--------------------|:---------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------:|
| pull                | ok       | [('2026-12-06T21:03:57', 'schedules', 'all', 'https://github.com/nflverse/nflverse-data/releases/download/schedules/games.csv', 'ok', 2193383, '7446ff998452'), ('2026-12-06T21:03:57', 'players', 'all' |       5.7 |
| pull player history | ok       | [('2026-12-06T21:04:02', 'pfr_advstats', 2018, 'https://github.com/nflverse/nflverse-data/releases/download/pfr_advstats/advstats_week_def_2018.parquet', 'cached', 149299, ''), ('2026-12-06T21:04:02', |       0   |
| build               | ok       | team_games (8202, 142)                                                                                                                                                                                   |     126.8 |
| features            | ok       | [40 rows x 8 columns]                                                                                                                                                                                    |       9.6 |
| snap exposure       | ok       | snap exposure (341376, 10) seasons 2013 to 2026                                                                                                                                                          |       1.3 |
| verify              | ok       | Result: PASS                                                                                                                                                                                             |       0.4 |
| data checks         | ok       | True                                                                                                                                                                                                     |       0.3 |
| weather             | ok       | game_id          kickoff_et  ...  precip        fetched_at                                                                                                                                               |       1.6 |
|                     |          | 0   2026_13_JAX_CHI 2026-12-06 13:00:00  ...     2.2  2026-12-06 16:06                                                                                                                                   |           |
|                     |          | 1   2026_13_CIN_CLE 2026-12-06 13:00:00  ...     0.0  2026                                                                                                                                               |           |
| wind forecast       | error    | RuntimeError: GFS MOS gave nothing for any of the 3 games within 59 hours of kickoff                                                                                                                     |     341.9 |
| lines               | ok       | {'ts': '2026-12-06T21-12-05Z', 'season': 2026, 'week': 13, 'rows': 4, 'errors': 'oddsapi: 401 Client Error: Unauthorized for url: https://api.the-odds-api.com/v4/sports/americanfootball_nfl/odds?regio |     362.5 |
| live results        | ok       | live results: week 13, 7 final of 14, 3 in progress; spread 3-4, total 4-3, winner 6-1; play-by-play for 10 games                                                                                        |       5.8 |
| ratings             | ok       | (7668, 51) QB-out check: ok; swaps: ATL Michael Penix Jr. -> Andy Dalton (depth chart)                                                                                                                   |      21.5 |
| trends              | ok       | head-to-head cover margin      96                 0.355         7.079            2.793                                                                                                                   |      48.1 |
| players             | ok       | max           0.104589         1.360481    14.000000                                                                                                                                                     |      96   |
| positions           | ok       | Skill    517.0  0.008043  0.00290  0.0869                                                                                                                                                                |      19.6 |
| scheme              | ok       | scheme_plays (370926, 83) profiles for 32 teams as of 2026 13                                                                                                                                            |       5.1 |
| player splits       | ok       | player_splits.js 1.86 MB                                                                                                                                                                                 |      67.5 |
| model               | ok       | opp_skill_out_value           12.498       0.012          0.156                                                                                                                                          |      40.8 |
| qt shadow           | ok       | qt shadow: 3300 games, 16771 Questionable listings priced, 50s                                                                                                                                           |      51.2 |
| opener study        | ok       | opener study written                                                                                                                                                                                     |      40.7 |
| props by season     | ok       | DONE                                                                                                                                                                                                     |      23.1 |
| props               | error    | RuntimeError: on_upcast=True)                                                                                                                                                                            |       0.6 |
|                     |          |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                                                                                                                                        |           |
|                     |          |   File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/pandas/core/internals/blocks.py", line 48                                                                                   |           |
| sizing backtest     | ok       | 2025   14-6    0.700        6.73                                                                                                                                                                         |       3.9 |
| threshold sweep     | ok       | DONE                                                                                                                                                                                                     |       1.4 |
| calibration start   | ok       | last 5 seasons     0.5288     0.5359     0.5429              0.69326            0.25006                0.68250              0.5639             0.5851             94              0.69274                |       1.3 |
| season backtest     | ok       | {'shrink0.1_sig1': 'not adopted', 'shrink0.1_sig1.15': 'not adopted', 'shrink0.2_sig1': 'not adopted', 'shrink0.2_sig1.15': 'not adopted', 'shrink0.3_sig1': 'not adopted', 'shrink0.3_sig1.15': 'not ad |      79.8 |
| legitimacy tests    | ok       | Reading: the line beats the model on the miss every season (it should; it is the market). The question the flag rests on is whether the model's disagreements with the line carry information, which the |      13.1 |
| audit reports       | ok       | Closing line value is not measurable in this backtest: nflverse stores closing lines only. It starts being logged from the first live week (open, midweek, close).                                       |       2.3 |
| picks               | ok       | game_id  season  week  ...  bet_p  bet_odds  stake_pct                                                                                                                                                   |       0.9 |
|                     |          | 3207    2026_13_KC_LA    2026    13  ...    NaN       NaN        NaN                                                                                                                                     |           |
|                     |          | 3208  2026_13_DET_ATL    2026    13  ...    NaN       NaN                                                                                                                                                |           |
| log run             | ok       | run_at  season  week  ...  spread_line  total_line bet                                                                                                                                                   |       0   |
|                     |          | 3207  2026-12-06 21:03 UTC    2026    13  ...          1.5        43.5                                                                                                                                   |           |
|                     |          | 3208  2026-12-06 21:03 UTC    2026    13  ...                                                                                                                                                            |           |
| record picks        | ok       | run_at season week  ... spread_edge total_edge p_cover                                                                                                                                                   |       0.4 |
|                     |          | 0   2026-10-04 12:37 UTC   2026    4  ...        5.08       2.49   0.673                                                                                                                                 |           |
|                     |          | 1   2026-10-04 16:01 UTC   2026    4  ...       -4.87                                                                                                                                                    |           |
| inputs fingerprint  | ok       | {'season': 2026, 'week': 13, 'starters': {'2026_13_KC_LA': ['00-0026498', '00-0033873', '2026-12-03 20:15'], '2026_13_DET_ATL': ['00-0039917', '00-0033106', '2026-12-06 13:00'], '2026_13_JAX_CHI': ['0 |       0.6 |
| grade               | ok       |                                                                                                                                                                                                          |       7.4 |
| closing line value  | ok       | CLV 2026: 82 closed, 3 pending, avg +0.21 pts, 29% beat the close                                                                                                                                        |       1.1 |
| forecast history    | ok       | 2 games fetched in 205s, 2254 stored, 0 left                                                                                                                                                             |     204.6 |
| drift monitor       | ok       | **0 alerts, 0 to watch.** Long run = 2015 to 2024; recent = 2025 and 2026 so far. ALERT at |z| >= 2.5 or a CUSUM trip (h 5); WATCH at |z| >= 2.0.                                                        |       0.5 |
| shadow watch        | ok       | **0 rules ready for a look.** READY = 30+ settled live bets, a win rate past break-even beyond luck (p <= 0.1) and 5+ points more return per unit risked than the rule it would replace over the same se |       1.1 |
| ready checks        | ok       | **1 ready.** Each READY row opens a GitHub issue labelled ready-check (once per title).                                                                                                                  |       0.4 |
| tie check (sources) | error    | RuntimeError: numbers disagree: see reports/tie_check.md                                                                                                                                                 |       3.4 |
| export data room    | ok       |                                                                                                                                                                                                          |      89.9 |
| tie check (page)    | error    | RuntimeError: page files disagree with the sources: see reports/tie_check.md                                                                                                                             |       8.5 |
| standing checks     | ok       | True                                                                                                                                                                                                     |      35.1 |

**Failed steps above were skipped, not filled with stale data.**

## Week 13, 2026: 0 flagged of 14 games

No game clears the flag thresholds.

Full table: reports/picks_2026_wk13.md

## Track record

## Rules compared

The flag is bet; the shadows are logged and graded on the same games but never bet, so the rule can be chosen on live results.

Backtest columns: the same rule on the three backtest windows, regular season weeks 1 to 17 (`picks.rule_records`).

| Rule | Bets | Settled | Record | Units | Avg CLV | Backtest 2015-18 | Backtest 2019-22 | Backtest 2023-25 |
|---|---|---|---|---|---|---|---|---|
| 4+ edge (the flag, bet) | 13 | 13 | 6-7 (46%) | -1.52 | +0.42 | 67-54 | 80-52 | 38-17 |
| shadow: 4.5+ edge | 8 | 8 | 4-4 (50%) | -0.34 | +0.31 | 46-36 | 55-39 | 23-15 |
| shadow: 4+ edge, model's side the underdog or pick'em | 13 | 13 | 6-7 (46%) | -1.52 | +0.42 | 52-37 | 72-43 | 30-14 |
| shadow: 4+ edge, weeks 1 to 13 only | 13 | 13 | 6-7 (46%) | -1.52 | +0.42 | 50-41 | 69-38 | 30-14 |

Full record: reports/track_record.md
