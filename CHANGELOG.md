# Changelog

Versions follow semantic versioning (major.minor.patch).

## 1.1.5 - 2026-12-22

- **Panel on a phone.** The page was about 1130 px wide on a 390 px screen, because the table of the selected water body
  pushed the layout apart. It now fits the screen; on a phone only the table scrolls sideways. On a computer the whole
  table is visible without scrolling. Layout only; data, calculations and texts unchanged.

## 1.1.4 - 2026-12-22

- **Wrong sentence about 2026 corrected.** README and panel said that in 2026 the level moved less than the error of
  the method. The published numbers say the opposite: the error of method v2 is smaller than the level range on every
  water body (e.g. Lokka 18 cm of 58 cm). It is only too large for the rule: more than 25% of the range. The panel now computes
  this share from the data. Verdicts and calculations unchanged.
- **Control lakes described as a weak check.** The confirmed reservoirs would also pass the 5% limit (area variation
  1.6% and 2.2%), so a stable control lake does not prove that the method sees every real change.
- Map points: the unit of the reading is "cm above the gauge zero" instead of "cm, gauge scale", and the description
  says that each gauge has its own zero.
- README: the quality filter for gauge levels also removed 7 days of (probably real) high water at a control lake.

## 1.1.3 - 2026-11-30

- Panel and map points: the gauge level is labelled "cm on the gauge scale", with a note that each gauge has its own
  zero (some networks use height above sea level, e.g. Lokka 24,435 cm), so levels are compared as changes, not
  between lakes. Version badge in the README brought up to date.

## 1.1.2 - 2026-11-30

- **Panel charts readable:** the area axis used the full min–max, so one bad scene (e.g. 2026-05-30 at Ringsjön,
  Hjälmaren and Vombsjön, wind on the water) squeezed all other points into a thin band. The axis now uses a robust
  range (median ± 6·MAD); scenes outside it are drawn as open circles at the edge with their value on hover and are
  counted in the legend. Display only: the scenes stay in the data and in the metrics (method unchanged).
- Gaps of more than 3 weeks in the gauge series break the line instead of being bridged by a straight line.
- A short note explains parallel bands of dots (different satellite tracks); the live row says when there are no
  gauge readings on the scene dates yet; the period table scrolls sideways instead of overflowing the panel.

## 1.1.1 - 2026-11-30

- **Panel map fix:** the station markers on the panel map were invisible. The page-wide rule `svg{width:100%}` for
  charts also applied to the Leaflet marker layer and gave it zero size. The rule now applies to charts only
  (`svg[role="img"]`). Data and file formats unchanged; the next automatic run publishes the fixed panel.

## 1.1.0 - 2026-11-17

- **Registry:** only water bodies with current gauge data (decision D-107). Lago d'Idro removed: its open gauge
  data end on 2025-01-01. Now 9 water bodies in 4 countries, 5,335 scenes. The unused ARPA Lombardia source is removed.
- **Method v2 (protocol W2, decision D-108):** common scale for satellite tracks, 15-day causal median of the area,
  quadratic area-to-level curve, yearly refit on all earlier years (`watercheck/series.py`). The window and the
  curve were chosen on 2022-2023 only (`notebooks/experiments/W2_wybor_metody.py`).
- **Result, reported as measured:** v2 lowers the level error on 5 of 6 water bodies in 2024-2025 (a second look,
  not an independent test). The confirmation year 2026 is negative: 0 confirmed, 2 partly, 3 not confirmed.
  Details in `docs/evidence/W2_wyniki.md`. The W1 verdicts stay the main result.
- **Panel:** two extra rows per water body (method v2) and a short explanation.
- **Self-test:** unit tests for method v2 (no look-ahead in smoothing and in the yearly refit), SHA-256 of protocol W2.

## 1.0.0 - 2026-11-15

First version, built in the GeoWorldLook project standard (decision D-096).

- **Package `watercheck`:** `python -m watercheck run | backfill | render | publish | selftest | settings`.
- **Sources:** Sentinel-1 RTC scenes from a STAC catalogue (Microsoft Planetary Computer), read as a small window
  per water body; daily gauge levels from IMGW-PIB (Poland), SYKE (Finland), SMHI (Sweden), Hub'Eau (France) and
  ARPA Lombardia (Italy).
- **Method:** fixed water zone from the calibration years, Otsu threshold inside the zone, scene flags
  (partial coverage, low contrast), area-to-level line per satellite track.
- **Reconstruction:** 5,691 scenes since 2022 for 10 water bodies; calibration 2022-2023, test 2024-2025, live from 2026.
- **Protocol W1** registered before the test years were computed; results in `docs/evidence/W1_wyniki.md`
  (2 confirmed, 1 partly, 4 not confirmed; 3 control lakes stable).
- **Registry:** 10 active water bodies; Jezioro Lebsko excluded after the run (its rectangle also covered the Baltic Sea).
- **Published result:** panel (one HTML file), data JSON, map points (GeoJSON) with the latest gauge reading and
  radar area, run status in `docs/showcase/`.
- **Automation:** daily incremental run in GitHub Actions; CI with linter, offline end-to-end test and container build.
