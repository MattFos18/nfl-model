# Drift monitor, 2026

**0 alerts, 0 to watch.** Long run = 2015 to 2024; recent = 2025 and 2026 so far. ALERT at |z| >= 2.5 or a CUSUM trip (h 5); WATCH at |z| >= 2.0.


| group   | measure                                                   |   long_run |   long_run_n |   recent |   recent_n |   this_season |   this_season_n |     z |   cusum | level   |
|:--------|:----------------------------------------------------------|-----------:|-------------:|---------:|-----------:|--------------:|----------------:|------:|--------:|:--------|
| home    | Home margin (points)                                      |     1.7203 |         2581 |   1.5367 |        436 |        0.5322 |             171 | -0.25 |    2.91 | ok      |
| home    | Home cover margin vs the line                             |    -0.1019 |         2581 |  -0.1193 |        436 |       -1.2456 |             171 | -0.03 |    3.1  | ok      |
| side    | Home favorite cover margin (road dog: the same, reversed) |    -0.1792 |         1624 |   0.3202 |        267 |       -0.5688 |             109 |  0.6  |    3.17 | ok      |
| side    | Road favorite cover margin (home dog: the same, reversed) |    -0.0362 |          995 |   0.8865 |        185 |        2.4225 |              71 |  0.88 |    2.44 | ok      |
| total   | Final total minus the closing total                       |     0.3223 |         2623 |   1.1239 |        452 |        1.0833 |             180 |  1.19 |    2.68 | ok      |
| total   | Over rate                                                 |     0.4852 |         2597 |   0.5243 |        452 |        0.5278 |             180 |  1.54 |    2.99 | ok      |
| key     | Margin exactly 3                                          |     0.146  |         2623 |   0.1593 |        452 |        0.1722 |             180 |  0.74 |    2.48 | ok      |
| key     | Margin exactly 7                                          |     0.0858 |         2623 |   0.0885 |        452 |        0.0778 |             180 |  0.19 |    2.76 | ok      |
| model   | Model miss minus the line's miss                          |     0.13   |         2623 |   0.2113 |        452 |        0.2591 |             180 |  0.66 |    1.4  | ok      |
| model   | Model home lean (model margin minus real)                 |     0.3946 |         2581 |   0.5373 |        436 |        1.552  |             171 |  0.21 |    3.01 | ok      |
| model   | 4+ flag win rate                                          |     0.5938 |          288 |   0.6333 |         30 |        0.5    |              10 |  0.42 |    2.33 | ok      |
