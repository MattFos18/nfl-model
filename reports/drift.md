# Drift monitor, 2026

**0 alerts, 0 to watch.** Long run = 2015 to 2024; recent = 2025 and 2026 so far. ALERT at |z| >= 2.5 or a CUSUM trip (h 5); WATCH at |z| >= 2.0.


| group   | measure                                                   |   long_run |   long_run_n |   recent |   recent_n |   this_season |   this_season_n |     z |   cusum | level   |
|:--------|:----------------------------------------------------------|-----------:|-------------:|---------:|-----------:|--------------:|----------------:|------:|--------:|:--------|
| home    | Home margin (points)                                      |     1.7203 |         2581 |   1.7038 |        449 |        1.0109 |             184 | -0.02 |    2.91 | ok      |
| home    | Home cover margin vs the line                             |    -0.1019 |         2581 |   0.1125 |        449 |       -0.6005 |             184 |  0.33 |    3.1  | ok      |
| side    | Home favorite cover margin (road dog: the same, reversed) |    -0.1792 |         1624 |   0.5294 |        272 |       -0.0307 |             114 |  0.86 |    3.17 | ok      |
| side    | Road favorite cover margin (home dog: the same, reversed) |    -0.0362 |          995 |   0.6218 |        193 |        1.6203 |              79 |  0.64 |    2.44 | ok      |
| total   | Final total minus the closing total                       |     0.3223 |         2623 |   1.143  |        465 |        1.1321 |             193 |  1.24 |    2.68 | ok      |
| total   | Over rate                                                 |     0.4852 |         2597 |   0.5247 |        465 |        0.5285 |             193 |  1.57 |    2.99 | ok      |
| key     | Margin exactly 3                                          |     0.146  |         2623 |   0.157  |        465 |        0.1658 |             193 |  0.62 |    2.48 | ok      |
| key     | Margin exactly 7                                          |     0.0858 |         2623 |   0.0882 |        465 |        0.0777 |             193 |  0.17 |    2.56 | ok      |
| model   | Model miss minus the line's miss                          |     0.13   |         2623 |   0.2225 |        465 |        0.2828 |             193 |  0.76 |    1.4  | ok      |
| model   | Model home lean (model margin minus real)                 |     0.3946 |         2581 |   0.2848 |        449 |        0.8643 |             184 | -0.17 |    3.01 | ok      |
| model   | 4+ flag win rate                                          |     0.5938 |          288 |   0.6333 |         30 |        0.5    |              10 |  0.42 |    2.33 | ok      |
