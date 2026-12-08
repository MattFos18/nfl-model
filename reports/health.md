# Health check, 2026-12-08 02:54 UTC

**BROKEN**: 4 failing, 5 warnings, 53 ok.

| Level | Check | Detail |
|---|---|---|
| OK | weekly run is fresh | last run 2026-12-06 21:03 UTC, 30 hours ago (limit 72) |
| FAIL | every step of the latest run ok | wind forecast: error, props: error, tie check (sources): error, tie check (page): error |
| OK | latest run has the step: verify | present |
| OK | latest run has the step: tie check (sources) | present |
| OK | latest run has the step: tie check (page) | present |
| OK | latest run has the step: export data room | present |
| OK | latest run has the step: record picks | present |
| OK | latest run has the step: standing checks | present |
| WARN | picks week waiting on a late source | week 13 kicked off fully 2 hours ago; missing: nflverse score: 2026_13_DET_ATL, 2026_13_JAX_CHI, 2026_13_CIN_CLE, 2026_13_GB_NO, 2026_13_SF_NYG, 2026_13_PHI_ARI, 2026_13_MIA_DEN, 2026_13_CAR_MIN, 2026_13_BUF_NE, 2026_13_HOU_PIT, 2026_13_DAL_SEA; play-by-play: 2026_13_DET_ATL, 2026_13_JAX_CHI, 2026_13_CIN_CLE, 2026_13_GB_NO, 2026_13_SF_NYG, 2026_13_LAC_TB, 2026_13_WAS_TEN, 2026_13_PHI_ARI, 2026_13_MIA_DEN, 2026_13_CAR_MIN, 2026_13_BUF_NE, 2026_13_HOU_PIT, 2026_13_DAL_SEA; player stats: 2026_13_DET_ATL, 2026_13_JAX_CHI, 2026_13_CIN_CLE, 2026_13_GB_NO, 2026_13_SF_NYG, 2026_13_LAC_TB, 2026_13_WAS_TEN, 2026_13_PHI_ARI, 2026_13_MIA_DEN, 2026_13_CAR_MIN, 2026_13_BUF_NE, 2026_13_HOU_PIT, 2026_13_DAL_SEA; snap counts: 2026_13_DET_ATL, 2026_13_JAX_CHI, 2026_13_CIN_CLE, 2026_13_GB_NO, 2026_13_SF_NYG, 2026_13_LAC_TB, 2026_13_WAS_TEN, 2026_13_PHI_ARI, 2026_13_MIA_DEN, 2026_13_CAR_MIN, 2026_13_BUF_NE, 2026_13_HOU_PIT, 2026_13_DAL_SEA; charting (participation, FTN): 2026_13_DET_ATL, 2026_13_JAX_CHI, 2026_13_CIN_CLE, 2026_13_GB_NO, 2026_13_SF_NYG, 2026_13_LAC_TB, 2026_13_WAS_TEN, 2026_13_PHI_ARI, 2026_13_MIA_DEN, 2026_13_CAR_MIN, 2026_13_BUF_NE, 2026_13_HOU_PIT, 2026_13_DAL_SEA (the run retries Tue 11am, 4pm and Wed 6am ET) |
| OK | runs in the last seven days | 3 (four scheduled: Tue, Thu, Sat, Sun) |
| OK | verification suite passed | Result: PASS |
| FAIL | tie-out passed | Result: FAIL (254 of 260 tie) |
| FAIL | line watch is logging | last snapshot 29.7 hours ago, 3 in the last seven days (every 30 minutes when GitHub's cron fires) |
| OK | line watch returns rows | 0 of 1 snapshots in the last two days logged no lines |
| OK | live forecast pull (wind_live) ok in the line watch | no failure in the 0 snapshots of the last day |
| OK | kickoff forecasts are fresh | fetched 35 hours ago (limit 96) |
| OK | kickoff forecast for every outdoor game inside the window | 8 of 8 games have a reading |
| OK | GFS MOS reading for every US outdoor game within 59 hours of kickoff | 0 of 0 games have one |
| OK | live weather priced on GFS MOS (the backtest's source) | 7 of 8 games on GFS MOS; 0 on the expected Open-Meteo fallback (more than 59 hours out, or abroad) |
| OK | picks file for Week 13, 2026 | picks_2026_wk13.csv |
| OK | tracker holds the week's flags | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadow45 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowdog | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowearly | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowtrees | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowunder | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowunderearly | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowhook | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowroad6 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowroad | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowunder60 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowunderprime | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: windunder | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowteasedog | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowrain | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowcold | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowunder3 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowunderwind | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowtreestotal | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowwestcoast | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowroaddog | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowsmalldog | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowdog35 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowwk4 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowwk15 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadow6 | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowoverlow | picks: []; tracker: [] |
| OK | shadow rule recorded for the week: shadowqtotals | picks: []; tracker: [] |
| OK | page flag threshold = code | page 4.0, code 4.0 |
| OK | page inputs = code | 17 on the page, 17 in code |
| OK | page data is fresh | built 29 hours ago (limit 96) |
| OK | cards carry the newest line snapshot | cards 2026-12-06T21-12-05Z, log 2026-12-06T21-12-05Z |
| FAIL | props panel carries the newest prop-line pull | page 2026-10-22T06-30-05Z, log 2026-10-27T15-44-47Z |
| OK | injury reports cover the week being priced | raw injuries not on this machine (the weekly run checks them) |
| OK | page rankings use the code's QB replacement level | page -0.12, code -0.12 |
| OK | QB-out check loaded the injury reports (week 13) | ok |
| OK | QB swaps priced this week (week 13) | ATL Michael Penix Jr. -> Andy Dalton (depth chart) |
| WARN | ESPN Out/Doubtful players all matched to a roster player | 25 unmatched: BAL Jaylinn Hawkins, BAL Lamar Jackson, BAL Nnamdi Madubuike, BAL Olaivavega Ioane, BAL Tyler Loop, BUF Joshua Palmer, BUF Mike Danna, HOU Jake Hummel |
| WARN | warnings from data checks (last 36 hours) | 1: games inside the forecast window without every live reading: 2026_13_BUF_NE (no wind, temperature, rain), 2026_13_DAL_SEA (no wind, temperature, rain), 2026_13_HOU_PIT (no wind, temperature, rain) |
| WARN | warnings from live weather (last 36 hours) | 3: 2026_13_BUF_NE: no GFS MOS reading for temp, rain; priced on Open-Meteo; 2026_13_DAL_SEA: no GFS MOS reading for temp, rain; priced on Open-Meteo; 2026_13_HOU_PIT: no GFS MOS reading for temp, rain; priced on Open-Meteo |
| WARN | warnings from wind_live (last 36 hours) | 15: 2026_13_BUF_NE: newest pull (2026-12-06T21-06-22Z) has no rain chance; using the 2026-12-05T21-43-59Z reading; 2026_13_BUF_NE: newest pull (2026-12-06T21-06-22Z) has no temperature; using the 2026-12-05T21-43-59Z reading; 2026_13_DAL_SEA: newest pull (2026-12-06T21-06-22Z) has no rain chance; using the 2026-12-05T21-43-59Z reading; 2026_13_DAL_SEA: newest pull (2026-12-06T21-06-22Z) has no temperature; using the 2026-12-05T21-43-59Z reading |
| OK | drift monitor: numbers that move the edge are at their long-run level | 11 measures within noise; 0 to watch |

Result: FAIL
