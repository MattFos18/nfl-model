# Drift monitor, 2026

**0 alerts, 0 to watch.** Long run = 2015 to 2024; recent = 2025 and 2026 so far. ALERT at |z| >= 2.5 or a CUSUM trip (h 5); WATCH at |z| >= 2.0.


| group   | measure                                                   |   long_run |   long_run_n |   recent |   recent_n |   this_season |   this_season_n |     z |   cusum | level   |
|:--------|:----------------------------------------------------------|-----------:|-------------:|---------:|-----------:|--------------:|----------------:|------:|--------:|:--------|
| home    | Home margin (points)                                      |     1.7203 |         2581 |   1.5639 |        438 |        0.6127 |             173 | -0.21 |    2.91 | ok      |
| home    | Home cover margin vs the line                             |    -0.1019 |         2581 |  -0.0902 |        438 |       -1.159  |             173 |  0.02 |    3.1  | ok      |
| side    | Home favorite cover margin (road dog: the same, reversed) |    -0.1792 |         1624 |   0.3265 |        268 |       -0.5455 |             110 |  0.61 |    3.17 | ok      |
| side    | Road favorite cover margin (home dog: the same, reversed) |    -0.0362 |          995 |   0.8253 |        186 |        2.2431 |              72 |  0.82 |    2.44 | ok      |
| total   | Final total minus the closing total                       |     0.3223 |         2623 |   1.1101 |        454 |        1.0495 |             182 |  1.18 |    2.68 | ok      |
| total   | Over rate                                                 |     0.4852 |         2597 |   0.5242 |        454 |        0.5275 |             182 |  1.54 |    2.99 | ok      |
| key     | Margin exactly 3                                          |     0.146  |         2623 |   0.1586 |        454 |        0.1703 |             182 |  0.7  |    2.48 | ok      |
| key     | Margin exactly 7                                          |     0.0858 |         2623 |   0.0903 |        454 |        0.0824 |             182 |  0.32 |    3.09 | ok      |
| model   | Model miss minus the line's miss                          |     0.13   |         2623 |   0.2168 |        454 |        0.2723 |             182 |  0.7  |    1.4  | ok      |
| model   | Model home lean (model margin minus real)                 |     0.3946 |         2581 |   0.499  |        438 |        1.4435 |             173 |  0.16 |    3.01 | ok      |
| model   | 4+ flag win rate                                          |     0.5938 |          288 |   0.6333 |         30 |        0.5    |              10 |  0.42 |    2.33 | ok      |
