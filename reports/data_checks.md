# Data checks

The tables the model reads, checked for shape before pricing (nflmodel/data_checks.py).

| Check | Passes | Detail |
|---|---|---|
| games: every column the model reads | yes | 16 present |
| games: one row per game | yes | 0 duplicate game ids |
| games: every team's full regular season (finished seasons) | yes | 11 seasons, 2015 to 2025 |
| games: no team twice in one week | yes | 0 repeats in 2026 |
| games: scores whole numbers from 0 to 80 | yes | 3075 played games |
| games: result and total add up from the scores | yes | 0 games off |
| games: closing spread and total for every played game | yes | 0 missing |
| games: lines in range (spread within 30, total 25 to 70) | yes | 0 out of range |
| team games: two rows per played game | yes | 0 games without two rows; 0 played games missing |
| team games: each side's points mirror the other's | yes | 0 rows off |
| predictions: every column the page and records read | yes | present |
| predictions: one row per game | yes | 0 duplicates |
| predictions: every played regular-season game priced | yes | 0 missing |
| predictions: finite and in range (total 20 to 75, spread within 35) | yes | 3167 games |
| games: every played game's starting QB dropped back in it | yes | 0 team-games |
| games: every played game has play-by-play (36 h grace after kickoff) | yes | 0 past the grace |
| games: neutral-site and overseas games at their real stadium and roof (venues.py) | yes | 0 games |
| games: kickoff wind 40 mph or under | yes | 0 games |
| forecasts: every played outdoor US game since 2015 has its wind, temperature and rain readings | yes | 2249 games: 0 partial, 1 missing (warning); missing: 2026_12_WAS_ARI |
| forecasts: every unplayed outdoor game inside the live window (66 h) has wind, temperature and rain | yes | 8 games; 8 short (warning): 2026_13_BUF_NE (no wind, temperature, rain), 2026_13_CIN_CLE (no wind, temperature, rain), 2026_13_HOU_PIT (no wind, temperature, rain), 2026_13_JAX_CHI (no wind, temperature, rain), 2026_13_LAC_TB (no wind, temperature, rain), 2026_13_MIA_DEN (no wind, temperature, rain) |

Result: PASS (20 of 20)
