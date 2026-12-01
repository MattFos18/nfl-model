# Health check, 2026-12-01 03:45 UTC

**BROKEN**: 4 failing, 4 warnings, 53 ok.

| Level | Check | Detail |
|---|---|---|
| OK | weekly run is fresh | last run 2026-11-29 21:07 UTC, 31 hours ago (limit 72) |
| FAIL | every step of the latest run ok | props: error, tie check (sources): error, tie check (page): error |
| OK | latest run has the step: verify | present |
| OK | latest run has the step: tie check (sources) | present |
| OK | latest run has the step: tie check (page) | present |
| OK | latest run has the step: export data room | present |
| OK | latest run has the step: record picks | present |
| OK | latest run has the step: standing checks | present |
| WARN | picks week waiting on a late source | week 12 kicked off fully 3 hours ago; missing: nflverse score: 2026_12_NO_CIN, 2026_12_BAL_HOU, 2026_12_NYG_IND, 2026_12_TEN_JAX, 2026_12_NYJ_MIA, 2026_12_NE_LAC, 2026_12_WAS_ARI, 2026_12_SEA_SF, 2026_12_LV_CLE, 2026_12_CAR_TB; play-by-play: 2026_12_NO_CIN, 2026_12_BAL_HOU, 2026_12_NYG_IND, 2026_12_TEN_JAX, 2026_12_NYJ_MIA, 2026_12_ATL_MIN, 2026_12_NE_LAC, 2026_12_WAS_ARI, 2026_12_SEA_SF, 2026_12_LV_CLE, 2026_12_CAR_TB; player stats: 2026_12_NO_CIN, 2026_12_BAL_HOU, 2026_12_NYG_IND, 2026_12_TEN_JAX, 2026_12_NYJ_MIA, 2026_12_ATL_MIN, 2026_12_NE_LAC, 2026_12_WAS_ARI, 2026_12_SEA_SF, 2026_12_LV_CLE, 2026_12_CAR_TB; snap counts: 2026_12_NO_CIN, 2026_12_BAL_HOU, 2026_12_NYG_IND, 2026_12_TEN_JAX, 2026_12_NYJ_MIA, 2026_12_ATL_MIN, 2026_12_NE_LAC, 2026_12_WAS_ARI, 2026_12_SEA_SF, 2026_12_LV_CLE, 2026_12_CAR_TB; charting (participation, FTN): 2026_12_NO_CIN, 2026_12_BAL_HOU, 2026_12_NYG_IND, 2026_12_TEN_JAX, 2026_12_NYJ_MIA, 2026_12_ATL_MIN, 2026_12_NE_LAC, 2026_12_WAS_ARI, 2026_12_SEA_SF, 2026_12_LV_CLE, 2026_12_CAR_TB (the run retries Tue 11am, 4pm and Wed 6am ET) |
| OK | runs in the last seven days | 4 (four scheduled: Tue, Thu, Sat, Sun) |
| OK | verification suite passed | Result: PASS |
| FAIL | tie-out passed | Result: FAIL (253 of 260 tie) |
| FAIL | line watch is logging | last snapshot 30.6 hours ago, 4 in the last seven days (every 30 minutes when GitHub's cron fires) |
| OK | line watch returns rows | 0 of 1 snapshots in the last two days logged no lines |
| OK | live forecast pull (wind_live) ok in the line watch | no failure in the 0 snapshots of the last day |
| OK | kickoff forecasts are fresh | fetched 36 hours ago (limit 96) |
| OK | kickoff forecast for every outdoor game inside the window | 6 of 6 games have a reading |
| OK | GFS MOS reading for every US outdoor game within 59 hours of kickoff | 0 of 0 games have one |
| OK | live weather priced on GFS MOS (the backtest's source) | 6 of 6 games on GFS MOS; 0 on the expected Open-Meteo fallback (more than 59 hours out, or abroad) |
| OK | picks file for Week 12, 2026 | picks_2026_wk12.csv |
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
| OK | page data is fresh | built 30 hours ago (limit 96) |
| OK | cards carry the newest line snapshot | cards 2026-11-29T21-11-15Z, log 2026-11-29T21-11-15Z |
| FAIL | props panel carries the newest prop-line pull | page 2026-10-22T06-30-05Z, log 2026-10-27T15-44-47Z |
| OK | injury reports cover the week being priced | raw injuries not on this machine (the weekly run checks them) |
| OK | page rankings use the code's QB replacement level | page -0.12, code -0.12 |
| OK | QB-out check loaded the injury reports (week 12) | ok |
| OK | QB swaps priced this week (week 12) | NE Drake Maye -> Tommy DeVito (depth chart) |
| WARN | ESPN Out/Doubtful players all matched to a roster player | 6 unmatched: BUF Mike Danna, HOU Nate Thomas, MIA JuJu Brents, NYG Dru Phillips, PIT Gabriel Rubio, TEN Matthew Wright |
| WARN | warnings from data checks (last 36 hours) | 1: games inside the forecast window without every live reading: 2026_12_CAR_TB (no wind, temperature, rain), 2026_12_LV_CLE (no wind, temperature, rain), 2026_12_SEA_SF (no wind, temperature, rain) |
| WARN | warnings from wind_live (last 36 hours) | 4: 2026_12_LV_CLE: wind reading from GFS MOS alone (the other forecast is missing), not the two-model mean; 2026_12_CAR_TB: reading from GFS run 2026-11-28T12Z (logged 2026-11-28T21-31-09Z) is more than 6 hours behind the newest run (2026-11-29T12Z); not used; 2026_12_LV_CLE: reading from GFS run 2026-11-28T12Z (logged 2026-11-28T21-31-09Z) is more than 6 hours behind the newest run (2026-11-29T12Z); not used; 2026_12_SEA_SF: reading from GFS run 2026-11-28T12Z (logged 2026-11-28T21-31-09Z) is more than 6 hours behind the newest run (2026-11-29T12Z); not used |
| OK | drift monitor: numbers that move the edge are at their long-run level | 11 measures within noise; 0 to watch |

Result: FAIL
