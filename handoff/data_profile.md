# Data Profile: combined_city_calls.csv

Profiled 2026-12-07 with pandas on the full file (all rows, not a sample).

## The file
- Location (local): `~/Downloads/combined_city_calls.csv` (367 MB). Not in git.
- Location (Databricks): `/Volumes/workspace/gis604_bronze/raw/combined_city_calls.csv` (once uploaded)
- 3,004,527 rows + header. One row = one call for service.

| Column | Type | Notes |
|---|---|---|
| `city` | string | `new york city`, `san francisco`, `seattle`, `waterloo` |
| `dispatch_datetime` | ISO string | Ends in `Z` but is **actually local time** (see below) |
| `arrival_datetime` | ISO string | Same as above |
| `response_time` | float, seconds | Equals arrival minus dispatch on 100% of rows (verified) |
| `final_call_type` | string | 775 distinct values across cities; 1 null |
| `latitude`, `longitude` | float | WGS84; snapped to block/intersection points |

## Per city
| | NYC | San Francisco | Seattle | Waterloo |
|---|---|---|---|---|
| Rows | 2,450,345 | 272,583 | 175,583 | 106,016 |
| Service | Police (NYPD) | **Fire/EMS** (74% "Medical Incident") | Police (SPD) | Police (WRPS) |
| Median response | 11.4 min | 4.6 min | 34.7 min | 10.0 min |
| p90 | 111.5 min | 15.8 min | 282.2 min | 39.5 min |
| p99 | 367 min | 31 min | 826 min | 491 min |
| Over 1 hour | 18.7% | 0.05% | 39.3% | 6.0% |
| Over 24 hours | 0% | 0% | 0.18% | 0.16% |
| 60 seconds or less | 16.1% | 2.0% | 3.1% | 17.5% |
| Distinct locations | 85,785 | 7,465 | 21,163 | 7,046 |
| Distinct call types | 476 | 30 | 187 | 82 |
| Max response | 116,145 s | 11,471 s | 1,417,918 s (16 days) | 421,502 s |

Date range: 2025-01-01 to 2025-12-31, with steady monthly volume and no gaps.
78 rows dispatch on 2026-01-01/02 (72 NYC, 6 Waterloo), which is year-end spillover.

## Key findings and the rules they force
1. **Timestamps are local time mislabeled as UTC.** In every city, raw-clock volume is lowest at 04:00-05:00
   and peaks midday, the normal local daily curve. If the times were true UTC, SF's trough would fall near 12:00.
   Also, only 72 NYC rows fall after midnight on Jan 1 "UTC", where true UTC would put thousands there.
   **Rule: strip the `Z`, treat the clock as local, do not convert time zones.**
2. **SF is a different service** (fire/EMS) from the other three (police).
   **Rule: cross-city comparisons use city-relative metrics only.**
3. **Self-initiated activity.** The NYC responses of 60 s or less are led by "VISIBILITY PATROL: DIRECTED" (89K),
   suspicious vehicle (35K), and quality of life (21K). These are officer on-view or proactive events.
   Waterloo has the same pattern ("9840-PROACTIVE INITIATIVE/PROJECT", "9800-ADMINISTRATIVE/ROUTINE DETAIL").
   **Rule: tag `self_initiated` in the call-type map and exclude those rows from response-time stats
   (keep them in workload/density).**
4. **Long tail is real backlog** (39% of Seattle calls take over 1 h). **Rule: flag rows over 24 h as `is_outlier`
   and exclude them from medians; never delete them.**
5. **Bad coordinates.** Waterloo has 407 rows at (0.0, -85.4887), geocode failures, plus about 18 just outside
   the region. Seattle has 34 and SF has 15 slightly outside a rough city bbox. NYC has none.
   **Rule: per-city bbox filter (about 0.02% of rows dropped).**
6. **Snapped coordinates.** Heavy repeats exist (one NYC point has 2,510 calls; SF has only 7,465 distinct points).
   **Rule: analyse on H3 hexagons / aggregates, not raw points.**
7. **Duplicates:** 1 exact duplicate row. **Rule: drop it.**
8. **Waterloo hourly shape is odd** (spikes at 16:00 and 19:00, dip at 05:00-06:00), likely scheduled or shift entries.
   Open question to investigate in the space-time analysis.

## Rough bounding boxes used in profiling (lat_min, lat_max, lon_min, lon_max)
- NYC: 40.49, 40.92, -74.26, -73.69
- SF: 37.70, 37.84, -122.52, -122.35
- Seattle: 47.48, 47.74, -122.44, -122.22
- Waterloo: 43.2, 43.7, -80.9, -80.2

These are the starting values; finalize and unit-test them in `src/gis604/cleaning.py`.

## Top call types (for orientation)
- NYC: INVESTIGATE/POSSIBLE CRIME: CALLS FOR HELP/INSIDE; SEE COMPLAINANT: OTHER/INSIDE; DISPUTE: FAMILY; VISIBILITY PATROL: DIRECTED
- SF: Medical Incident; Alarms; Structure Fire / Smoke in Building; Traffic Collision
- Seattle: DISTURBANCE - OTHER; SUSPICIOUS CIRCUM. - SUSPICIOUS PERSON; ASSIST PUBLIC - OTHER; TRAFFIC - MV COLLISION INVESTIGATION
- Waterloo: 9840-PROACTIVE INITIATIVE/PROJECT; 9280-COMPASSIONATE TO LOCATE; 9730-BYLAW COMPLAINT; 9330-INTIMATE PARTNER VIOLENCE DISPUTE
