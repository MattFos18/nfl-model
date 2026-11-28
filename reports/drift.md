# Drift monitor, 2026

**0 alerts, 0 to watch.** Long run = 2015 to 2024; recent = 2025 and 2026 so far. ALERT at |z| >= 2.5 or a CUSUM trip (h 5); WATCH at |z| >= 2.0.


| group   | measure                                                   |   long_run |   long_run_n |   recent |   recent_n |   this_season |   this_season_n |     z |   cusum | level   |
|:--------|:----------------------------------------------------------|-----------:|-------------:|---------:|-----------:|--------------:|----------------:|------:|--------:|:--------|
| home    | Home margin (points)                                      |     1.7203 |         2581 |   1.6533 |        424 |        0.7673 |             159 | -0.09 |    2.91 | ok      |
| home    | Home cover margin vs the line                             |    -0.1019 |         2581 |   0.0118 |        424 |       -0.9811 |             159 |  0.17 |    3.1  | ok      |
| side    | Home favorite cover margin (road dog: the same, reversed) |    -0.1792 |         1624 |   0.45   |        260 |       -0.299  |             102 |  0.75 |    3.17 | ok      |
| side    | Road favorite cover margin (home dog: the same, reversed) |    -0.0362 |          995 |   0.7694 |        180 |        2.2197 |              66 |  0.76 |    2.44 | ok      |
| total   | Final total minus the closing total                       |     0.3223 |         2623 |   1.1386 |        440 |        1.119  |             168 |  1.2  |    2.68 | ok      |
| total   | Over rate                                                 |     0.4852 |         2597 |   0.5227 |        440 |        0.5238 |             168 |  1.46 |    2.99 | ok      |
| key     | Margin exactly 3                                          |     0.146  |         2623 |   0.1568 |        440 |        0.1667 |             168 |  0.59 |    2.48 | ok      |
| key     | Margin exactly 7                                          |     0.0858 |         2623 |   0.0886 |        440 |        0.0774 |             168 |  0.2  |    2.56 | ok      |
| model   | Model miss minus the line's miss                          |     0.13   |         2623 |   0.2068 |        440 |        0.2508 |             168 |  0.62 |    1.4  | ok      |
| model   | Model home lean (model margin minus real)                 |     0.3946 |         2581 |   0.3863 |        424 |        1.226  |             159 | -0.01 |    3.01 | ok      |
| model   | 4+ flag win rate                                          |     0.5938 |          288 |   0.6333 |         30 |        0.5    |              10 |  0.42 |    2.33 | ok      |
