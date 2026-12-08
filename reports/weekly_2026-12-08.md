# Weekly run, 2026-12-08 21:43 UTC

## Steps

| step                           | status   | detail                                                                                                                                                                                                   |   seconds |
|:-------------------------------|:---------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------:|
| pull                           | ok       | [('2026-12-08T21:43:04', 'schedules', 'all', 'https://github.com/nflverse/nflverse-data/releases/download/schedules/games.csv', 'ok', 2194361, '23cf9ba038f1'), ('2026-12-08T21:43:04', 'players', 'all' |       9.7 |
| pull player history            | ok       | [('2026-12-08T21:43:14', 'pfr_advstats', 2018, 'https://github.com/nflverse/nflverse-data/releases/download/pfr_advstats/advstats_week_def_2018.parquet', 'cached', 149299, ''), ('2026-12-08T21:43:14', |       0   |
| build                          | ok       | team_games (8202, 142)                                                                                                                                                                                   |     126   |
| features                       | ok       | [40 rows x 8 columns]                                                                                                                                                                                    |       9.5 |
| snap exposure                  | ok       | snap exposure (342593, 10) seasons 2013 to 2026                                                                                                                                                          |       1.3 |
| verify                         | ok       | Result: PASS                                                                                                                                                                                             |       0.4 |
| data checks                    | ok       | True                                                                                                                                                                                                     |       0.4 |
| weather                        | ok       | game_id          kickoff_et  ...  precip        fetched_at                                                                                                                                               |       2.2 |
|                                |          | 0    2026_14_MIN_NE 2026-12-10 20:15:00  ...     0.2  2026-12-08 16:45                                                                                                                                   |           |
|                                |          | 1    2026_14_TB_BAL 2026-12-13 13:00:00  ...     0.0  2026                                                                                                                                               |           |
| wind forecast                  | ok       | 1                                                                                                                                                                                                        |       0.8 |
| lines                          | ok       | {'ts': '2026-12-08T21-45-35Z', 'season': 2026, 'week': 13, 'rows': 15, 'errors': 'oddsapi: 401 Client Error: Unauthorized for url: https://api.the-odds-api.com/v4/sports/americanfootball_nfl/odds?regi |       5.8 |
| live results                   | ok       | live results: week 13, 14 final of 14, 0 in progress; spread 7-7, total 10-4, winner 10-4; play-by-play for 14 games                                                                                     |       6.3 |
| ratings                        | ok       | (7668, 51) QB-out check: ok; swaps: none                                                                                                                                                                 |      20.3 |
| trends                         | ok       | head-to-head cover margin      96                 0.355         7.079            2.793                                                                                                                   |      46.6 |
| players                        | ok       | max           0.104589         1.360481    14.000000                                                                                                                                                     |      96.9 |
| positions                      | ok       | Skill    517.0  0.008043  0.00290  0.0869                                                                                                                                                                |      20.8 |
| scheme                         | ok       | scheme_plays (372503, 83) profiles for 32 teams as of 2026 14                                                                                                                                            |       5.1 |
| player splits                  | ok       | player_splits.js 1.88 MB                                                                                                                                                                                 |      69.2 |
| week moved mid-run             | ok       | (2026, 13) -> (2026, 14): input steps run again                                                                                                                                                          |       0   |
| ratings (again, week 14)       | ok       | (7668, 51) QB-out check: ok; swaps: ATL Michael Penix Jr. -> Andy Dalton (depth chart)                                                                                                                   |      20.7 |
| trends (again, week 14)        | ok       | head-to-head cover margin      96                 0.355         7.079            2.793                                                                                                                   |      46   |
| players (again, week 14)       | ok       | max           0.104589         1.360481    14.000000                                                                                                                                                     |      95.2 |
| positions (again, week 14)     | ok       | Skill    520.0  0.008160  0.00285  0.0869                                                                                                                                                                |      20.1 |
| scheme (again, week 14)        | ok       | scheme_plays (372503, 83) profiles for 32 teams as of 2026 14                                                                                                                                            |       5.2 |
| player splits (again, week 14) | ok       | player_splits.js 1.88 MB                                                                                                                                                                                 |      69   |
| model                          | ok       | opp_skill_out_value           12.498       0.012          0.156                                                                                                                                          |      40.8 |
| qt shadow                      | ok       | qt shadow: 3300 games, 16886 Questionable listings priced, 51s                                                                                                                                           |      51.9 |
| opener study                   | ok       | opener study written                                                                                                                                                                                     |      40.3 |
| props by season                | ok       | DONE                                                                                                                                                                                                     |      22.4 |
| props                          | error    | RuntimeError: on_upcast=True)                                                                                                                                                                            |       0.5 |
|                                |          |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^                                                                                                                                        |           |
|                                |          |   File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/site-packages/pandas/core/internals/blocks.py", line 48                                                                                   |           |
| sizing backtest                | ok       | 2025   14-6    0.700        6.73                                                                                                                                                                         |       3.9 |
| threshold sweep                | ok       | DONE                                                                                                                                                                                                     |       1.3 |
| calibration start              | ok       | last 5 seasons     0.5288     0.5359     0.5429              0.69326            0.25006                0.68250              0.5639             0.5851             94              0.69274                |       1.3 |
| season backtest                | ok       | {'shrink0.1_sig1': 'not adopted', 'shrink0.1_sig1.15': 'not adopted', 'shrink0.2_sig1': 'not adopted', 'shrink0.2_sig1.15': 'not adopted', 'shrink0.3_sig1': 'not adopted', 'shrink0.3_sig1.15': 'not ad |      79.8 |
| legitimacy tests               | ok       | Reading: the line beats the model on the miss every season (it should; it is the market). The question the flag rests on is whether the model's disagreements with the line carry information, which the |      12   |
| audit reports                  | ok       | Closing line value is not measurable in this backtest: nflverse stores closing lines only. It starts being logged from the first live week (open, midweek, close).                                       |       2.2 |
| picks                          | ok       | game_id  season  week  ...     bet_p  bet_odds  stake_pct                                                                                                                                                |       0.9 |
|                                |          | 3221   2026_14_MIN_NE    2026    14  ...       NaN       NaN        NaN                                                                                                                                  |           |
|                                |          | 3222   2026_14_TB_BAL    2026    14  ...       NaN                                                                                                                                                       |           |
| log run                        | ok       | run_at  season  ...  total_line        bet                                                                                                                                                               |       0   |
|                                |          | 3221  2026-12-08 21:43 UTC    2026  ...        39.5                                                                                                                                                      |           |
|                                |          | 3222  2026-12-08 21:43 UTC    2026  ...        43.5                                                                                                                                                      |           |
|                                |          | 3223  2026-                                                                                                                                                                                              |           |
| record picks                   | ok       | run_at  season  week  ...  spread_edge  total_edge  p_cover                                                                                                                                              |       0.5 |
|                                |          | 0   2026-10-04 12:37 UTC    2026     4  ...         5.08        2.49    0.673                                                                                                                            |           |
|                                |          | 1   2026-10-04 16:01 UTC    2026     4  ...                                                                                                                                                              |           |
| inputs fingerprint             | ok       | {'season': 2026, 'week': 14, 'starters': {'2026_14_MIN_NE': ['00-0038476', '00-0029604', '2026-12-10 20:15'], '2026_14_TB_BAL': ['00-0033119', '00-0034855', '2026-12-13 13:00'], '2026_14_NO_CAR': ['00 |       0.6 |
| grade                          | ok       |                                                                                                                                                                                                          |       7.3 |
| closing line value             | ok       | CLV 2026: 85 closed, 4 pending, avg +0.22 pts, 29% beat the close                                                                                                                                        |       1.1 |
| forecast history               | ok       | 8 games fetched in 1s, 2262 stored, 0 left                                                                                                                                                               |       1.3 |
| drift monitor                  | ok       | **0 alerts, 0 to watch.** Long run = 2015 to 2024; recent = 2025 and 2026 so far. ALERT at |z| >= 2.5 or a CUSUM trip (h 5); WATCH at |z| >= 2.0.                                                        |       0.4 |
| shadow watch                   | ok       | **0 rules ready for a look.** READY = 30+ settled live bets, a win rate past break-even beyond luck (p <= 0.1) and 5+ points more return per unit risked than the rule it would replace over the same se |       0.9 |
| ready checks                   | ok       | **1 ready.** Each READY row opens a GitHub issue labelled ready-check (once per title).                                                                                                                  |       0.4 |
| tie check (sources)            | error    | RuntimeError: numbers disagree: see reports/tie_check.md                                                                                                                                                 |       2.7 |
| export data room               | ok       |                                                                                                                                                                                                          |      95.4 |
| tie check (page)               | error    | RuntimeError: page files disagree with the sources: see reports/tie_check.md                                                                                                                             |       8.1 |
| standing checks                | ok       | True                                                                                                                                                                                                     |      33.8 |

**Failed steps above were skipped, not filled with stale data.**

## Week 14, 2026: 2 flagged of 15 games

| away_team   | home_team   |   away_exp |   home_exp |   spread_line |   total_line |   spread_edge |   total_edge | bet       |   stake_pct |
|:------------|:------------|-----------:|-----------:|--------------:|-------------:|--------------:|-------------:|:----------|------------:|
| TEN         | DET         |      19.44 |      32.42 |           7.5 |         54.5 |          5.48 |        -2.63 | DET -7.5  |        1.41 |
| CHI         | MIA         |      26.8  |      15.62 |         -16.5 |         43.5 |          5.32 |        -1.08 | MIA +16.5 |        2.62 |

Full table: reports/picks_2026_wk14.md

## Track record

## Rules compared

The flag is bet; the shadows are logged and graded on the same games but never bet, so the rule can be chosen on live results.

Backtest columns: the same rule on the three backtest windows, regular season weeks 1 to 17 (`picks.rule_records`).

| Rule | Bets | Settled | Record | Units | Avg CLV | Backtest 2015-18 | Backtest 2019-22 | Backtest 2023-25 |
|---|---|---|---|---|---|---|---|---|
| 4+ edge (the flag, bet) | 15 | 13 | 6-7 (46%) | -1.52 | +0.37 | 67-54 | 80-52 | 38-17 |
| shadow: 4.5+ edge | 10 | 8 | 4-4 (50%) | -0.34 | +0.25 | 46-36 | 55-39 | 23-15 |
| shadow: 4+ edge, model's side the underdog or pick'em | 14 | 13 | 6-7 (46%) | -1.52 | +0.39 | 52-37 | 72-43 | 30-14 |
| shadow: 4+ edge, weeks 1 to 13 only | 13 | 13 | 6-7 (46%) | -1.52 | +0.42 | 50-41 | 69-38 | 30-14 |

Full record: reports/track_record.md
