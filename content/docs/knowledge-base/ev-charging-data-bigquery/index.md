---
title: "German EV charging data in BigQuery"
description: "How to query public EV charging stations, charge points, occupancy history and prices for Germany in BigQuery, and join them with Overture Maps places, roads and boundaries: tables, definitions, data rules, tested SQL examples and maps."
lead: "Station locations, plug status history every 4 minutes, daily utilisation and prices for about 36,000 public charging stations in Germany, ready to query in BigQuery."
date: 2026-11-09T00:00:00Z
lastmod: 2026-11-25T00:00:00Z
draft: false
weight: 27
toc: true
images: ["hpc-size-utilisation.png"]
contributors: ["Vladi"]
menu:
  docs:
    parent: "knowledge-base"
    name: "EV charging data in BigQuery"
---

This page explains how to query the dataset correctly. It is written for analysts and for AI agents that write SQL against it. Every query on this page was run against the data. Result tables and map images show November 2026 and will differ today.

{{< img src="hpc-size-utilisation.png" caption="High-power (150 kW+) charging stations in Germany, 5–8 November 2026. Size is the number of DC charge points, color is utilisation (dark purple low, yellow high). The SQL is under Maps below." >}}

## At a glance

| Item | Value |
|---|---|
| Location | BigQuery project `dekart-ev-public-data`, dataset `ev_charging_v1`, region `EU` |
| Country | Germany |
| Stations | About 36,000, nearly all with live status |
| Charge points | More than 130,000 |
| Status history | Since 4 November 2026, 16:00 UTC |
| Status polling | Every 4 minutes (every 2 minutes until 7 November 2026, 06:16 UTC) |
| Update | Daily, in the early morning UTC, complete through the previous day |
| Main sources | MobiData BW (status, locations, prices), Mobilithek (Tesla prices), Bundesnetzagentur register |

## How to query

Run queries from your own Google Cloud project. Your project pays for the bytes each query reads; the charging dataset is small, and the charging examples below read a few hundred MB at most. The two status history tables grow every day, so give them a period. Examples that join Overture Maps read more and list their bytes.

Always use full table names, for example `` `dekart-ev-public-data.ev_charging_v1.stations` ``. In the BigQuery console, set the processing location to `EU` if it is not detected.

Access is granted per Google account or group. To request it, write to support@dekart.xyz.

## Tables

| Table | One row is | Use it for |
|---|---|---|
| `stations` | a charging site | where, who operates, how many plugs, maximum power |
| `charge_points` | one charge point (EVSE, a plug that charges one car at a time) | plug details, linking prices to stations |
| `station_hourly_occupancy` | a station in one UTC hour | time-of-day patterns |
| `station_daily_metrics` | a station on one local day (Europe/Berlin) | utilisation and sessions per day |
| `charge_point_status_intervals` | one charge point in one stretch of one status | exact status history, time per status in any period |
| `charging_sessions` | one charge point in one stretch of status CHARGING | counting sessions, session length |
| `prices` | the price of one charge point over a time range | current prices and price history |
| `sources` | a data source | licence and the credit line to show |

Two more tables are used internally and may change: `data_coverage` (polling coverage per source and hour) and `register_charge_points` (the official Bundesnetzagentur register, not linked to stations row by row).

### How tables join

`charge_points.station_id` → `stations.station_id`

`station_hourly_occupancy.station_id` and `station_daily_metrics.station_id` → `stations.station_id`

`prices.charge_point_id` → `charge_points.charge_point_id`

`charge_point_status_intervals.charge_point_id` and `charging_sessions.charge_point_id` → `charge_points.charge_point_id`. Both tables also carry `station_id`.

### stations

| Column | Type | Meaning |
|---|---|---|
| `station_id` | STRING | Stable ID, `<country>:<source>:<location id>`, for example `DE:mobidata:310110` |
| `country_code` | STRING | `DE` |
| `operator` | STRING | Operator name as the source gives it; can be null |
| `operator_group` | STRING | Operator group, when known |
| `name`, `address`, `postal_code`, `city` | STRING | As published by the source |
| `latitude`, `longitude` | FLOAT64 | WGS84 |
| `geog` | GEOGRAPHY | Point, for spatial filters such as `ST_DWITHIN` |
| `charge_point_count` | INT64 | Charge points currently listed |
| `dc_charge_point_count` | INT64 | DC (fast) charge points currently listed |
| `max_power_kw` | FLOAT64 | Highest power of any charge point at the station |
| `has_live_status` | BOOL | The station reports plug status |
| `first_seen_at`, `last_seen_at` | TIMESTAMP | First and last time a source listed it |
| `source` | STRING | Source of the station record, see `sources` |

A station is one site: locations from the same source and operator at exactly the same coordinates are one station. A station ID never changes. If a location later moves to new coordinates while others stay, the moved group gets a new ID: the original ID plus `:` and a 64-character code.

### charge_points

| Column | Type | Meaning |
|---|---|---|
| `charge_point_id` | STRING | Normalised EVSE ID (for example `DEEBWE9053721`), else `<country>:<source>:<id>` |
| `evse_id` | STRING | EVSE ID as published |
| `station_id` | STRING | Station it belongs to |
| `is_dc` | BOOL | DC (fast) charging |
| `max_power_kw` | FLOAT64 | Maximum power |
| `connector_types` | STRING | Comma-separated OCPI names, for example `IEC_62196_T2_COMBO` (CCS) |
| `has_live_status` | BOOL | Reports status |
| `first_seen_at`, `last_seen_at` | TIMESTAMP | First and last time listed |
| `source` | STRING | Source |

Charge points are never deleted. One that is no longer listed keeps its row, and `last_seen_at` shows when it was last listed.

### station_hourly_occupancy and station_daily_metrics

| Column | Type | Meaning |
|---|---|---|
| `station_id` | STRING | Station |
| `hour_utc` (hourly) | TIMESTAMP | Start of the UTC hour |
| `local_date` (daily) | DATE | Day in Europe/Berlin time |
| `charge_points_known` (hourly) | INT64 | Charge points with a status in that hour |
| `occupied_minutes` | FLOAT64 | Minutes in status CHARGING, BLOCKED or RESERVED, summed over all charge points |
| `charging_minutes` | FLOAT64 | Minutes in status CHARGING only |
| `available_minutes` | FLOAT64 | Minutes free to use |
| `out_of_service_minutes` | FLOAT64 | Minutes out of order or inoperative |
| `unknown_minutes` | FLOAT64 | Minutes with no reliable status (see below) |
| `status_changes` (hourly) | INT64 | Status changes reported |
| `utilisation` (daily) | FLOAT64 | `occupied ÷ (occupied + available)` |
| `estimated_sessions` | INT64 | Changes into CHARGING; an estimate, not a count of real sessions |
| `eligible_sessions` | INT64 | Changes into CHARGING where the status just before was known: the rows of `charging_sessions` with `start_seen` |
| `estimated_kwh` | FLOAT64 | Estimated energy charged at the station in that hour or day, see [Estimated kWh](#estimated-kwh) |

Minutes are summed over charge points, so a station with 4 charge points has up to 240 minutes per hour. Per station and hour, occupied + available + out of service + unknown = `charge_points_known` × 60.

To sum utilisation over several days or stations, add the minutes first and divide once. Do not average the daily `utilisation` values.

### charge_point_status_intervals

The status history of every charge point since 4 November 2026: one row per charge point per stretch of one status.

| Column | Type | Meaning |
|---|---|---|
| `charge_point_id` | STRING | Charge point, as in `charge_points` |
| `station_id` | STRING | Station the charge point belonged to when the row was last built |
| `start_at`, `end_at` | TIMESTAMP | UTC; the start is included, the end is not |
| `status` | STRING | The source's status as sent: `AVAILABLE`, `CHARGING`, `BLOCKED`, `RESERVED`, `OUTOFORDER`, `INOPERATIVE`, or any other value a source sends (today `REMOVED`, `STATIC`, `PLANNED`). `UNKNOWN` when the time cannot be trusted |
| `unknown_reason` | STRING | Set only when `status` is `UNKNOWN`, see below |
| `start_observed_at` | TIMESTAMP | When the status that starts the row was received; null when the row starts for another reason |

`unknown_reason` says why a stretch is unknown. When several reasons apply, the first in this list wins:

| Value | Meaning |
|---|---|
| `FEED_STALE` | The source's feed reported itself stale or not active |
| `FEED_QUIET` | Kept for later; no row has this value yet |
| `POLL_MISSED` | A poll was missed and the status changed during the gap |
| `SOURCE_UNKNOWN` | The source reported the status UNKNOWN |
| `BEFORE_FIRST_STATUS` | Before the charge point's status was first seen |

Rows of one charge point never overlap, and they leave no hole from its first row to the latest update. The only exception is a charge point whose source replaced its identifier.

Two rows next to each other never have the same `status` and `unknown_reason`, so you never need to join rows back together.

A row that is still running has `end_at` equal to the time of the latest update; the next daily update extends it.

Rows that end within the last three days can change in a later update. Older rows change only when a source delivers a status late.

The table is partitioned by the date of `start_at`. A row can start before the period you ask for, so filter with `end_at > period start AND start_at < period end` and cut the row to the period, as in the example below.

The hourly and daily minute columns, `eligible_sessions` and `charge_points_known` can be computed from this table. A status outside the six named ones counts as unknown minutes there. `status_changes` and `estimated_sessions` are counts of the changes received and cannot be computed from it.

### charging_sessions

One row per `CHARGING` row of `charge_point_status_intervals`.

| Column | Type | Meaning |
|---|---|---|
| `charge_point_id`, `station_id`, `start_at`, `end_at` | | As in `charge_point_status_intervals` |
| `minutes` | FLOAT64 | Length of the session |
| `start_seen` | BOOL | The row just before is `AVAILABLE`, `BLOCKED`, `RESERVED`, `OUTOFORDER` or `INOPERATIVE` |
| `end_seen` | BOOL | The row just after exists and is one of those five; false while the session is still running |
| `estimated_kwh` | FLOAT64 | Estimated energy charged in the session, see [Estimated kWh](#estimated-kwh); null when the charge point's power or type is not known |

A session whose start or end was not seen can be longer than `minutes` says.

A session is a stretch of status CHARGING, not a payment.

The number of sessions with `start_seen` per station and hour equals `eligible_sessions`. Ten station-hours on 5 November 2026 are one lower in `eligible_sessions`.

### prices

| Column | Type | Meaning |
|---|---|---|
| `charge_point_id` | STRING | Charge point |
| `valid_from`, `valid_to` | TIMESTAMP | Time range the price applied; `valid_to` is null while it still applies |
| `price_eur_per_kwh_incl_vat` | FLOAT64 | Energy price, EUR per kWh, VAT included |
| `price_eur_per_minute` | FLOAT64 | Time price, EUR per minute, VAT included |
| `session_fee_eur` | FLOAT64 | Fixed fee per session |
| `start_time`, `end_time` | TIME | Local time of day the price applies; null means all day |
| `day_of_week` | STRING | Days it applies, for example `MONDAY,TUESDAY`; null means every day |
| `min_duration_minutes`, `max_duration_minutes` | FLOAT64 | Session length the price applies to; null means any length |
| `source` | STRING | Source of the price |
| `elements_json` | STRING | The original price conditions as published |
| `last_confirmed_at` | TIMESTAMP | Last time a source sent this price |

One charge point can have several rows that apply at the same time, for example an energy price plus a per-minute fee after 120 minutes. A new row starts only when the price really changes.

### sources

`source`, `country_code`, `licence`, `attribution_text`, `redistribution_allowed`, `url`. Show the `attribution_text` of every source you use. Sources under CC BY 4.0 (Eco-Movement, EnBW AG, Bundesnetzagentur) must be credited. Credit is needed only when you share the data or results built from it, for example as a credit line in a map README; internal analysis needs none.

## How status becomes minutes

Each charge point's status is read every 4 minutes. The time between two status changes counts toward that status. A status is counted as unknown, never as available, when:

- the source's feed failed or its data was more than 15 minutes old;
- a poll was missed (a gap of more than 7 minutes) and the charge point changed status during the gap;
- the source reported the status UNKNOWN.

## Estimated kWh

`estimated_kwh` is computed from how long a charge point reported CHARGING and from its `max_power_kw` and `is_dc`. It is not metered energy, and no metered kWh per station exists to check it against.

How it is computed:

- Energy grows with the length of a session along a curve that flattens, because a car charges fast at first and slows as the battery fills. DC charge points of 25 kW or more have one curve that depends on their power; all other charge points have three curves, by power.
- A session never gets more than its charge point's power for the whole time, and nothing is added after 24 hours.
- A session that follows another on the same charge point within 15 minutes, with only unknown status between them, continues the earlier session's curve. The gap itself adds no energy.
- Each UTC hour gets the part of each session's energy that falls in it. Daily values sum the hours of the local day.
- Available for sessions, hours and days since 4 November 2026.

How it was checked. The curves are fitted to measured sessions from two public sources: about 27,800 German charge points in 2019 to 2021 (Hecht, Figgener, Sauer, RWTH Aachen, iScience 2022, CC BY 4.0) and Dundee City Council's 74,808 sessions on 50 kW chargers in 2024. Mean kWh per session, on the sources' own session lengths:

| Measured sessions | Measured | Estimated |
|---|---|---|
| Germany, 200 kW and more | 31.4 | 31.5 |
| Germany, 100 to 200 kW | 27.5 | 27.8 |
| Germany, 25 to 100 kW (not used in the fit) | 18.2 | 21.7 |
| Dundee, 50 kW, 20 to 30 minutes | 14.5 | 14.4 |
| Dundee, 50 kW, 45 to 60 minutes | 27.9 | 27.9 |
| Dundee, 22 kW AC (not used in the fit) | 16.0 | 12.9 |

**Same charger, same 30 minutes: 17 or 58 kWh**

Metered energy per session on charge points of 200 kW and more, by minutes plugged in.

{{< img src="kwh-session-range-by-minutes.png" caption="Bands hold 8 of 10 and 4 of 10 sessions, the line is the average. Measured: Hecht, Figgener, Sauer (RWTH Aachen), about 27,800 German charge points, 2019-21, CC BY 4.0." >}}

**One session: ±60%. A hundred sessions: ±19%. Then it stops.**

Width of the 80% range for the summed kWh of 30-minute sessions on a 300 kW charge point.

{{< img src="kwh-range-vs-sessions.png" caption="Dekart Open EV Data, estimated kWh for German public charging. Level error taken as 14%." >}}

One session is off by up to 60% because cars differ; this cancels as sessions add up, to 19% at a hundred. The curve itself may be too high or too low; we estimate it as 14%.

## Rules for reliable results

Check unknown minutes. Unknown share varies a lot by source and day. Leave out stations whose unknown share is high, for example over 20%. No energy is estimated for unknown time, so `estimated_kwh` is too low where the unknown share is high.

Leave out stations that never change status. A charge point stuck in one status reports 100% utilisation with no sessions. Requiring a few `estimated_sessions` over the period removes them.

Utilisation ignores out-of-service and unknown minutes. A station that was occupied for one hour and out of service for the rest of the week reports 100%.

Leave out the first day of status history. It is a partial day with high unknown minutes.

Compare across a change in polling with care. Less frequent polling misses more short status changes, so `estimated_sessions` is lower afterwards; charging minutes hardly change.

Use `local_date` for days and convert `hour_utc` for hours. Daily tables use German local days. For local hours, use `DATETIME(hour_utc, 'Europe/Berlin')`.

Filter `charge_point_count > 0` for occupancy and maps. Some stations exist only to carry prices and have no charge points.

Filter coordinates to Germany for maps. A few stations have coordinates outside Germany because of source errors: `latitude BETWEEN 47.2 AND 55.1 AND longitude BETWEEN 5.8 AND 15.1`.

Pick price rows explicitly. For a single current energy price, use rows with `valid_to IS NULL`, a non-null `price_eur_per_kwh_incl_vat`, and no time-of-day or session-length condition. Some charge points still have more than one such row; take the lowest.

## Example queries

### Fast chargers near a place

DC stations of 150 kW or more within 5 km of Stuttgart main station:

```sql
SELECT
  station_id,
  operator,
  name,
  address,
  dc_charge_point_count,
  max_power_kw,
  ROUND(ST_DISTANCE(geog, ST_GEOGPOINT(9.1817, 48.7838)) / 1000, 1) AS distance_km
FROM `dekart-ev-public-data.ev_charging_v1.stations`
WHERE ST_DWITHIN(geog, ST_GEOGPOINT(9.1817, 48.7838), 5000)  -- 5 km around Stuttgart Hauptbahnhof
  AND max_power_kw >= 150
ORDER BY distance_km
LIMIT 10
```

| station_id | operator | address | dc_charge_point_count | max_power_kw | distance_km |
|---|---|---|---:|---:|---:|
| DE:mobidata:310110 | ENBW | Keplerstraße 7 | 12 | 300 | 0.5 |
| DE:mobidata:309053 | ENBW | Am Neckartor 2 | 2 | 300 | 0.7 |
| DE:mobidata:310068 | ENBW | Rotebühlstr. 30 | 12 | 300 | 1.4 |

### Busiest fast-charging stations last week

```sql
SELECT
  s.station_id,
  s.operator,
  s.city,
  s.dc_charge_point_count,
  ROUND(SAFE_DIVIDE(SUM(d.occupied_minutes), SUM(d.occupied_minutes + d.available_minutes)), 3) AS utilisation,
  SUM(d.estimated_sessions) AS estimated_sessions,
  ROUND(SAFE_DIVIDE(SUM(d.unknown_minutes),
    SUM(d.occupied_minutes + d.available_minutes + d.out_of_service_minutes + d.unknown_minutes)), 3) AS unknown_share
FROM `dekart-ev-public-data.ev_charging_v1.station_daily_metrics` AS d
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE d.local_date BETWEEN DATE_SUB(CURRENT_DATE('Europe/Berlin'), INTERVAL 7 DAY)
                       AND DATE_SUB(CURRENT_DATE('Europe/Berlin'), INTERVAL 1 DAY)
  AND s.dc_charge_point_count >= 4
GROUP BY 1, 2, 3, 4
HAVING unknown_share < 0.2   -- skip stations whose status was mostly unknown
   AND estimated_sessions >= 7  -- skip plugs stuck in one status all week
ORDER BY utilisation DESC
LIMIT 10
```

Without the two `HAVING` conditions, the top of the list is stations at 100% utilisation with zero sessions.

### Utilisation by hour of day

```sql
SELECT
  EXTRACT(HOUR FROM DATETIME(h.hour_utc, 'Europe/Berlin')) AS local_hour,
  ROUND(SAFE_DIVIDE(SUM(h.occupied_minutes), SUM(h.occupied_minutes + h.available_minutes)), 3) AS utilisation,
  SUM(h.estimated_sessions) AS estimated_sessions
FROM `dekart-ev-public-data.ev_charging_v1.station_hourly_occupancy` AS h
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE h.hour_utc >= TIMESTAMP_SUB(TIMESTAMP_TRUNC(CURRENT_TIMESTAMP(), DAY), INTERVAL 7 DAY)
  AND s.dc_charge_point_count > 0
GROUP BY local_hour
ORDER BY local_hour
```

For stations with DC charging, utilisation is lowest in the early morning and highest around midday, local time.

### Estimated energy by operator last week

```sql
SELECT
  s.operator,
  COUNT(DISTINCT s.station_id) AS stations,
  ROUND(SUM(d.estimated_kwh) / 1000) AS estimated_mwh,
  ROUND(SUM(d.estimated_kwh) / SUM(s.charge_point_count), 1) AS kwh_per_charge_point_per_day,
  ROUND(SAFE_DIVIDE(SUM(d.unknown_minutes),
    SUM(d.occupied_minutes + d.available_minutes + d.out_of_service_minutes + d.unknown_minutes)), 3) AS unknown_share
FROM `dekart-ev-public-data.ev_charging_v1.station_daily_metrics` AS d
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE d.local_date BETWEEN DATE_SUB(CURRENT_DATE('Europe/Berlin'), INTERVAL 7 DAY)
                       AND DATE_SUB(CURRENT_DATE('Europe/Berlin'), INTERVAL 1 DAY)
  AND s.charge_point_count > 0
GROUP BY s.operator
ORDER BY estimated_mwh DESC
LIMIT 5
```

Result for 18 to 24 November 2026:

| operator | stations | estimated_mwh | kwh_per_charge_point_per_day | unknown_share |
|---|---|---|---|---|
| Tesla, Inc. | 333 | 4542 | 161.0 | 0.177 |
| ENBW | 2455 | 2703 | 32.9 | 0.229 |
| Aral pulse | 594 | 2637 | 80.7 | 0.135 |
| IONITY | 205 | 2203 | 193.4 | 0.134 |
| Ladenetz | 3775 | 1628 | 19.8 | 0.09 |

Each row is one station on one day, so dividing by the sum of `charge_point_count` gives kWh per charge point per day.

### Current energy price by operator

```sql
WITH current_energy_price AS (
  -- Open price rows (valid_to IS NULL) without time-of-day or duration conditions.
  -- A few charge points have more than one such row; keep the lowest.
  SELECT charge_point_id, MIN(price_eur_per_kwh_incl_vat) AS price_eur_per_kwh
  FROM `dekart-ev-public-data.ev_charging_v1.prices`
  WHERE valid_to IS NULL
    AND price_eur_per_kwh_incl_vat IS NOT NULL
    AND start_time IS NULL
    AND min_duration_minutes IS NULL
    AND max_duration_minutes IS NULL
  GROUP BY charge_point_id
)
SELECT
  s.operator,
  COUNT(*) AS dc_charge_points_priced,
  ROUND(APPROX_QUANTILES(p.price_eur_per_kwh, 2)[OFFSET(1)], 2) AS median_eur_per_kwh
FROM current_energy_price AS p
JOIN `dekart-ev-public-data.ev_charging_v1.charge_points` AS c USING (charge_point_id)
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE c.is_dc
GROUP BY s.operator
HAVING dc_charge_points_priced >= 200
ORDER BY dc_charge_points_priced DESC
LIMIT 10
```

### Data quality per source and day

```sql
SELECT
  d.local_date,
  s.source,
  ROUND(SAFE_DIVIDE(SUM(d.unknown_minutes),
    SUM(d.occupied_minutes + d.available_minutes + d.out_of_service_minutes + d.unknown_minutes)), 3) AS unknown_share
FROM `dekart-ev-public-data.ev_charging_v1.station_daily_metrics` AS d
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE d.local_date >= DATE_SUB(CURRENT_DATE('Europe/Berlin'), INTERVAL 7 DAY)
GROUP BY 1, 2
ORDER BY 1, 2
```

Run this before comparing operators or days.

### Time per status in a period

The last 7 full UTC days. Each row is cut to the period, because a row can start before it or still be running.

```sql
WITH period AS (
  SELECT
    TIMESTAMP_SUB(TIMESTAMP_TRUNC(CURRENT_TIMESTAMP(), DAY), INTERVAL 7 DAY) AS p0,
    TIMESTAMP_TRUNC(CURRENT_TIMESTAMP(), DAY) AS p1
)
SELECT
  i.status,
  ROUND(SUM(TIMESTAMP_DIFF(LEAST(i.end_at, p.p1), GREATEST(i.start_at, p.p0), SECOND)) / 3600) AS hours
FROM `dekart-ev-public-data.ev_charging_v1.charge_point_status_intervals` AS i
CROSS JOIN period AS p
WHERE i.end_at > p.p0    -- rows that touch the period
  AND i.start_at < p.p1
GROUP BY i.status
ORDER BY hours DESC
```

### How late statuses arrive, per source

```sql
SELECT
  c.source,
  COUNT(*) AS statuses,
  APPROX_QUANTILES(TIMESTAMP_DIFF(i.start_observed_at, i.start_at, MINUTE), 100)[OFFSET(50)] AS median_minutes_late,
  APPROX_QUANTILES(TIMESTAMP_DIFF(i.start_observed_at, i.start_at, MINUTE), 100)[OFFSET(99)] AS p99_minutes_late
FROM `dekart-ev-public-data.ev_charging_v1.charge_point_status_intervals` AS i
JOIN `dekart-ev-public-data.ev_charging_v1.charge_points` AS c USING (charge_point_id)
WHERE i.start_observed_at IS NOT NULL
  AND i.start_at >= TIMESTAMP_SUB(TIMESTAMP_TRUNC(CURRENT_TIMESTAMP(), DAY), INTERVAL 7 DAY)
GROUP BY c.source
ORDER BY statuses DESC
```

Most statuses arrive within a few minutes. A small share arrives hours late, which is why rows of the last three days can still change.

### Short sessions per station

Sessions under 5 minutes at stations of 150 kW or more, over the last 7 days.

```sql
SELECT
  s.station_id,
  s.operator,
  s.city,
  COUNT(*) AS sessions,
  COUNTIF(cs.start_seen AND cs.end_seen AND cs.minutes < 5) AS short_sessions,
  ROUND(SAFE_DIVIDE(COUNTIF(cs.start_seen AND cs.end_seen AND cs.minutes < 5), COUNT(*)), 3) AS short_share
FROM `dekart-ev-public-data.ev_charging_v1.charging_sessions` AS cs
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE cs.start_at >= TIMESTAMP_SUB(TIMESTAMP_TRUNC(CURRENT_TIMESTAMP(), DAY), INTERVAL 7 DAY)
  AND ((cs.start_seen AND cs.end_seen) OR cs.minutes >= 10)  -- both ends seen, or long enough anyway
  AND s.max_power_kw >= 150
GROUP BY 1, 2, 3
HAVING sessions >= 200
ORDER BY short_share DESC
LIMIT 10
```

Count a session as short only when both its ends were seen. A session with an unseen end can look short because the data stopped, not because the car left.

### Credit lines

```sql
SELECT source, licence, attribution_text, url
FROM `dekart-ev-public-data.ev_charging_v1.sources`
ORDER BY source
```

## Maps

Each map below is one query. Its result has one row per station (a `geometry` point) or per H3 cell (an `h3` index), so any map tool that reads BigQuery GEOGRAPHY or H3 can draw it. The images were made with [Dekart](/). The dates are fixed to 5–8 November 2026 so the maps can be repeated; change them for newer data.

### High-power chargers: size and utilisation

{{< img src="hpc-size-utilisation.png" caption="Stations with at least one charge point of 150 kW or more. Size: DC charge points. Color: utilisation." >}}

Size by `dc_charge_point_count`, color by `utilisation`.

```sql
-- High-power (150 kW+) stations: size = number of DC charge points, color = utilisation, 5-8 Nov 2026
SELECT
  s.station_id,
  s.operator,
  s.name,
  s.city,
  s.dc_charge_point_count,
  s.max_power_kw,
  ROUND(SAFE_DIVIDE(SUM(d.occupied_minutes), SUM(d.occupied_minutes + d.available_minutes)), 3) AS utilisation,
  SUM(d.estimated_sessions) AS estimated_sessions,
  ANY_VALUE(s.geog) AS geometry
FROM `dekart-ev-public-data.ev_charging_v1.station_daily_metrics` AS d
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE d.local_date BETWEEN '2026-11-05' AND '2026-11-08'
  AND s.max_power_kw >= 150
GROUP BY 1, 2, 3, 4, 5, 6
HAVING SAFE_DIVIDE(SUM(d.unknown_minutes),
         SUM(d.occupied_minutes + d.available_minutes + d.out_of_service_minutes + d.unknown_minutes)) < 0.2
   AND estimated_sessions >= 4
```

### My site versus the networks nearby

{{< img src="my-site-vs-nearby.png" caption="An EnBW site in central Stuttgart (yellow) and the 11 other fast-charging sites within 3 km (blue). Size: utilisation." >}}

Color by `role`, size by `utilisation`. Change the `station_id` in the first step to your own site.

```sql
-- One site and every fast-charging station within 3 km, with utilisation (5-8 Nov 2026) and current price.
-- Replace the station_id with your own site.
WITH my_site AS (
  SELECT station_id AS my_station_id, geog
  FROM `dekart-ev-public-data.ev_charging_v1.stations`
  WHERE station_id = 'DE:mobidata:310110'  -- EnBW, Keplerstraße 7, Stuttgart
),
nearby AS (
  SELECT s.*, mine.my_station_id
  FROM `dekart-ev-public-data.ev_charging_v1.stations` AS s, my_site AS mine
  WHERE TRUE
    AND ST_DWITHIN(s.geog, mine.geog, 3000)
    AND s.dc_charge_point_count > 0
),
usage AS (
  SELECT
    station_id,
    ROUND(SAFE_DIVIDE(SUM(occupied_minutes), SUM(occupied_minutes + available_minutes)), 3) AS utilisation,
    SUM(estimated_sessions) AS estimated_sessions
  FROM `dekart-ev-public-data.ev_charging_v1.station_daily_metrics`
  WHERE local_date BETWEEN '2026-11-05' AND '2026-11-08'
    AND station_id IN (SELECT station_id FROM nearby)
  GROUP BY station_id
),
price AS (
  SELECT c.station_id, MIN(p.price_eur_per_kwh_incl_vat) AS dc_price_eur_per_kwh
  FROM `dekart-ev-public-data.ev_charging_v1.prices` AS p
  JOIN `dekart-ev-public-data.ev_charging_v1.charge_points` AS c USING (charge_point_id)
  WHERE p.valid_to IS NULL AND c.is_dc
    AND p.price_eur_per_kwh_incl_vat IS NOT NULL
    AND p.start_time IS NULL AND p.min_duration_minutes IS NULL AND p.max_duration_minutes IS NULL
    AND c.station_id IN (SELECT station_id FROM nearby)
  GROUP BY c.station_id
)
SELECT
  IF(n.station_id = n.my_station_id, 'My site', 'Nearby network') AS role,
  n.station_id,
  n.operator,
  n.name,
  n.dc_charge_point_count,
  n.max_power_kw,
  u.utilisation,
  u.estimated_sessions,
  p.dc_price_eur_per_kwh,
  n.geog AS geometry
FROM nearby AS n
LEFT JOIN usage AS u USING (station_id)
LEFT JOIN price AS p USING (station_id)
ORDER BY role, u.utilisation DESC
```

| role | operator | dc_charge_point_count | utilisation | dc_price_eur_per_kwh |
|---|---|---:|---:|---:|
| My site | ENBW | 12 | 0.399 | 0.79 |
| Nearby network | ENBW | 12 | 0.397 | 0.79 |
| Nearby network | Stadtwerke Stuttgart GmbH | 8 | 0.305 | 0.59 |
| Nearby network | Lidl | 2 | 0.210 | 0.55 |
| Nearby network | JOLT Energy | 2 | 0.173 | 0.79 |

### Busy hours by station

{{< img src="busiest-hour.png" caption="Local hour with the highest utilisation at each fast-charging station. Blue: morning, yellow: midday, red: evening." >}}

Color by `busiest_hour`.

```sql
-- Busiest local hour of each fast-charging station, 5-8 Nov 2026
WITH by_hour AS (
  SELECT
    station_id,
    EXTRACT(HOUR FROM DATETIME(hour_utc, 'Europe/Berlin')) AS local_hour,
    SAFE_DIVIDE(SUM(occupied_minutes), SUM(occupied_minutes + available_minutes)) AS utilisation,
    SUM(estimated_sessions) AS estimated_sessions
  FROM `dekart-ev-public-data.ev_charging_v1.station_hourly_occupancy`
  WHERE hour_utc >= '2026-11-04 23:00:00' AND hour_utc < '2026-11-08 23:00:00'  -- 5-8 Nov, Berlin time
  GROUP BY 1, 2
)
SELECT
  s.station_id,
  s.operator,
  s.name,
  s.city,
  s.dc_charge_point_count,
  h.local_hour AS busiest_hour,
  ROUND(h.utilisation, 3) AS busiest_hour_utilisation,
  s.geog AS geometry
FROM by_hour AS h
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE s.dc_charge_point_count > 0
QUALIFY SUM(h.estimated_sessions) OVER (PARTITION BY h.station_id) >= 8   -- at least 2 sessions a day
    AND ROW_NUMBER() OVER (PARTITION BY h.station_id ORDER BY h.utilisation DESC, h.estimated_sessions DESC) = 1
```

### Price map

{{< img src="dc-price-per-kwh.png" caption="Median current energy price of each station's DC charge points, EUR per kWh including VAT. Green is cheaper, red is more expensive." >}}

Color by `price_eur_per_kwh`. Stations with a median outside 0.10–1.50 EUR are left out to keep the color scale readable.

```sql
WITH current_energy_price AS (
  SELECT charge_point_id, MIN(price_eur_per_kwh_incl_vat) AS price_eur_per_kwh
  FROM `dekart-ev-public-data.ev_charging_v1.prices`
  WHERE valid_to IS NULL
    AND price_eur_per_kwh_incl_vat IS NOT NULL
    AND start_time IS NULL
    AND min_duration_minutes IS NULL
    AND max_duration_minutes IS NULL
  GROUP BY charge_point_id
)
SELECT
  s.station_id,
  s.operator,
  s.name,
  s.city,
  s.dc_charge_point_count,
  ROUND(APPROX_QUANTILES(p.price_eur_per_kwh, 2)[OFFSET(1)], 2) AS price_eur_per_kwh,
  ANY_VALUE(s.geog) AS geometry
FROM current_energy_price AS p
JOIN `dekart-ev-public-data.ev_charging_v1.charge_points` AS c USING (charge_point_id)
JOIN `dekart-ev-public-data.ev_charging_v1.stations` AS s USING (station_id)
WHERE c.is_dc
GROUP BY 1, 2, 3, 4, 5
HAVING price_eur_per_kwh BETWEEN 0.1 AND 1.5
```

### Demand versus supply by H3 cell

{{< img src="h3-demand-supply.png" caption="H3 cells (resolution 6, about 36 km²) with at least 10 charge points. Color: occupied hours per charge point per day, purple low, yellow high." >}}

Color by `occupied_hours_per_charge_point_per_day`; `sessions_per_charge_point_per_day` gives the same view in charging sessions. `jslibs.eu_h3.ST_H3` is a public H3 function for BigQuery's `EU` region.

```sql
-- Demand versus supply per H3 cell: occupied hours and sessions per charge point per day, 5-8 Nov 2026
WITH demand AS (
  SELECT
    station_id,
    SUM(occupied_minutes) / 60 AS occupied_hours,
    SUM(estimated_sessions) AS estimated_sessions
  FROM `dekart-ev-public-data.ev_charging_v1.station_daily_metrics`
  WHERE local_date BETWEEN '2026-11-05' AND '2026-11-08'  -- 4 days
  GROUP BY station_id
)
SELECT
  jslibs.eu_h3.ST_H3(s.geog, 6) AS h3,
  COUNT(*) AS stations,
  SUM(s.charge_point_count) AS charge_points,
  ROUND(SUM(d.occupied_hours) / 4 / SUM(s.charge_point_count), 2) AS occupied_hours_per_charge_point_per_day,
  ROUND(SUM(d.estimated_sessions) / 4 / SUM(s.charge_point_count), 2) AS sessions_per_charge_point_per_day
FROM `dekart-ev-public-data.ev_charging_v1.stations` AS s
JOIN demand AS d USING (station_id)
WHERE s.charge_point_count > 0
  AND s.latitude BETWEEN 47.2 AND 55.1 AND s.longitude BETWEEN 5.8 AND 15.1
GROUP BY h3
HAVING charge_points >= 10   -- skip cells with too few charge points to compare
```

## Join with Overture Maps

Overture Maps data for Germany is in the same project, in dataset `overture_eu` (region `EU`), so you can join it with the charging tables in one query. Access to `ev_charging_v1` includes it.

| Table | One row is | Rows |
|---|---|---:|
| `place` | a point of interest: shop, restaurant, fuel station, hotel | 6.3 million |
| `segment` | a piece of road, rail or path | 20 million |
| `land_use` | a land use area | 7.2 million |
| `division_area` | a country, state (`region`), county, city or district boundary | 40,526 |
| `building` | a building footprint | 60 million |
| `address` | an address point | 19 million |

The tables are from the latest Overture release; the `release` label on each table names it (`2026-10-21_0` on 10 November 2026). `division_area` and `address` hold rows with `country = 'DE'`. The other four hold every row inside the box lon 5.8 to 15.1, lat 47.2 to 55.1, so they also cover border areas of neighbouring countries; filter with the Germany polygon when that matters (example below). Geometry is in `geometry` (GEOGRAPHY). Columns follow Overture's GeoParquet schema, for example `names.primary` and `taxonomy.primary`; see the [Overture schema docs](https://docs.overturemaps.org/schema/).

Overture's data has its own licences: OpenStreetMap data under ODbL for roads, land use, buildings and boundaries, and per-source licences for places and addresses. Each table's description names them; see [Overture attribution](https://docs.overturemaps.org/attribution/).

Known gaps in this release: `address` has no rows for Bavaria, Berlin or Hamburg, and Berlin and Hamburg have no `county` row (use their `region` row).

These examples read more than the ones above, up to 5.6 GB, because Overture geometries are large. Each lists the bytes it read.

### What is next to high-power chargers

{{< img src="hpc-next-to-place.png" caption="High-power (150 kW+) stations colored by the closest place within 150 m. Green: supermarket, red: fuel station, orange: fast food, blue: DIY, furniture or mall, purple: hotel, grey: none of these." >}}

Color by `next_to`. Reads 0.42 GB.

```sql
-- What is within 150 m of each high-power (150 kW+) charging station
WITH hpc AS (
  SELECT station_id, operator, name, city, dc_charge_point_count, geog
  FROM `dekart-ev-public-data.ev_charging_v1.stations`
  WHERE max_power_kw >= 150
    AND latitude BETWEEN 47.2 AND 55.1 AND longitude BETWEEN 5.8 AND 15.1
),
nearby_place AS (
  SELECT
    h.station_id,
    CASE
      WHEN p.taxonomy.primary IN ('grocery_store', 'discount_store', 'organic_grocery_store') THEN 'Supermarket'
      WHEN p.taxonomy.primary = 'fast_food_restaurant' THEN 'Fast food'
      WHEN p.taxonomy.primary IN ('gas_station', 'truck_gas_station') THEN 'Fuel station'
      WHEN p.taxonomy.primary IN ('hardware_store', 'furniture_store', 'shopping_mall') THEN 'DIY, furniture or mall'
      WHEN p.taxonomy.primary = 'hotel' THEN 'Hotel'
    END AS next_to,
    ST_DISTANCE(h.geog, p.geometry) AS distance_m
  FROM hpc AS h
  JOIN `dekart-ev-public-data.overture_eu.place` AS p
    ON ST_DWITHIN(h.geog, p.geometry, 150)
  WHERE p.taxonomy.primary IN ('grocery_store', 'discount_store', 'organic_grocery_store', 'fast_food_restaurant',
                               'gas_station', 'truck_gas_station', 'hardware_store', 'furniture_store',
                               'shopping_mall', 'hotel')
    AND p.confidence >= 0.7   -- skip low-confidence places
)
SELECT
  h.station_id,
  h.operator,
  h.name,
  h.city,
  h.dc_charge_point_count,
  IFNULL(n.next_to, 'None of these') AS next_to,
  h.geog AS geometry
FROM hpc AS h
LEFT JOIN nearby_place AS n USING (station_id)
QUALIFY ROW_NUMBER() OVER (PARTITION BY h.station_id ORDER BY n.distance_m) = 1   -- closest place wins
```

| next_to | stations | share |
|---|---:|---:|
| Supermarket | 2,354 | 34% |
| Fuel station | 2,180 | 31% |
| None of these | 1,243 | 18% |
| DIY, furniture or mall | 528 | 8% |
| Fast food | 401 | 6% |
| Hotel | 272 | 4% |

### Motorway stretches far from a fast charger

{{< img src="motorway-fast-charger-gaps.png" caption="German motorways by distance to the nearest 150 kW+ station. Blue: under 5 km, yellow: 5 to 10 km, red: 10 km or more." >}}

Color by `distance_band`. Reads 5.6 GB. Distance is measured from the road segment to the station in a straight line, not along the road.

```sql
-- German motorways and the distance from each segment to the nearest high-power (150 kW+) charging station
WITH germany AS (
  SELECT geometry
  FROM `dekart-ev-public-data.overture_eu.division_area`
  WHERE subtype = 'country' AND class = 'land'
),
motorway AS (
  SELECT
    s.id,
    (SELECT STRING_AGG(DISTINCT r.element.ref) FROM UNNEST(s.routes.list) AS r WHERE r.element.network = 'BAB') AS motorway,
    s.geometry
  FROM `dekart-ev-public-data.overture_eu.segment` AS s, germany AS g
  WHERE s.subtype = 'road' AND s.class = 'motorway' AND s.subclass IS NULL   -- main carriageway, no ramps
    AND ST_INTERSECTS(s.geometry, g.geometry)   -- the table also covers border areas of neighbouring countries
),
hpc AS (
  SELECT geog
  FROM `dekart-ev-public-data.ev_charging_v1.stations`
  WHERE max_power_kw >= 150
)
SELECT
  m.id,
  m.motorway,
  ROUND(IFNULL(MIN(ST_DISTANCE(m.geometry, h.geog)), 20000) / 1000, 1) AS km_to_fast_charger,   -- 20 means none within 20 km
  CASE
    WHEN IFNULL(MIN(ST_DISTANCE(m.geometry, h.geog)), 20000) < 5000 THEN 'Under 5 km'
    WHEN MIN(ST_DISTANCE(m.geometry, h.geog)) < 10000 THEN '5 to 10 km'
    ELSE '10 km or more'
  END AS distance_band,
  ROUND(ST_LENGTH(ANY_VALUE(m.geometry)) / 1000, 2) AS length_km,
  ANY_VALUE(m.geometry) AS geometry
FROM motorway AS m
LEFT JOIN hpc AS h
  ON ST_DWITHIN(m.geometry, h.geog, 20000)
GROUP BY m.id, m.motorway
```

The result covers 27,031 km of main carriageway (both directions; the Autobahn network is about 13,200 km long). 417 km are 10 km or more from a high-power station:

| motorway | km 10 km or more from a fast charger |
|---|---:|
| A 11 | 81 |
| A 24 | 39 |
| A 71 | 37 |
| A 81 | 36 |
| A 20 | 29 |

### Fast-charging utilisation by county

{{< img src="county-dc-utilisation.png" caption="DC utilisation per county, 5–8 November 2026. Purple low, yellow high." >}}

Color by `dc_utilisation`; `dc_charge_points_per_100_km2` shows supply. Reads 0.49 GB.

```sql
-- Fast-charging utilisation and supply per county (Landkreis or kreisfreie Stadt), 5-8 Nov 2026
WITH county AS (
  SELECT
    id, names.primary AS county, region, geometry,
    -- simplified to 100 m for the map; keep only polygon parts, since simplifying can leave stray lines
    (SELECT ST_UNION_AGG(part) FROM UNNEST(ST_DUMP(ST_SIMPLIFY(geometry, 100))) AS part
     WHERE ST_DIMENSION(part) = 2) AS map_geometry
  FROM `dekart-ev-public-data.overture_eu.division_area`
  WHERE class = 'land'
    AND (subtype = 'county' OR (subtype = 'region' AND region IN ('DE-BE', 'DE-HH')))   -- Berlin and Hamburg have no county row
),
usage AS (
  SELECT
    station_id,
    SUM(occupied_minutes) AS occupied_minutes,
    SUM(available_minutes) AS available_minutes,
    SUM(unknown_minutes) AS unknown_minutes,
    SUM(occupied_minutes + available_minutes + out_of_service_minutes + unknown_minutes) AS all_minutes
  FROM `dekart-ev-public-data.ev_charging_v1.station_daily_metrics`
  WHERE local_date BETWEEN '2026-11-05' AND '2026-11-08'
  GROUP BY station_id
),
station AS (
  SELECT c.id, s.dc_charge_point_count, u.*
  FROM `dekart-ev-public-data.ev_charging_v1.stations` AS s
  JOIN county AS c ON ST_INTERSECTS(s.geog, c.geometry)
  LEFT JOIN usage AS u USING (station_id)
  WHERE s.dc_charge_point_count > 0
)
SELECT
  c.county,
  c.region,
  COUNT(s.id) AS dc_stations,
  IFNULL(SUM(s.dc_charge_point_count), 0) AS dc_charge_points,
  ROUND(IFNULL(SUM(s.dc_charge_point_count), 0) / (ST_AREA(ANY_VALUE(c.geometry)) / 1e6) * 100, 1) AS dc_charge_points_per_100_km2,
  -- utilisation only from stations whose status was mostly known
  ROUND(SAFE_DIVIDE(SUM(IF(s.unknown_minutes / s.all_minutes < 0.2, s.occupied_minutes, 0)),
                    SUM(IF(s.unknown_minutes / s.all_minutes < 0.2, s.occupied_minutes + s.available_minutes, 0))), 3) AS dc_utilisation,
  ANY_VALUE(c.map_geometry) AS geometry
FROM county AS c
LEFT JOIN station AS s USING (id)
GROUP BY c.id, c.county, c.region
```

The 401 areas cover 356,178 km² and contain 10,445 of the 10,446 stations with DC charge points (one has coordinates outside Germany). Among counties with at least 20 DC charge points:

| county | dc_charge_points | dc_utilisation |
|---|---:|---:|
| Remscheid | 53 | 0.287 |
| Landkreis Limburg-Weilburg | 152 | 0.259 |
| Leverkusen | 29 | 0.255 |
| Uckermark | 105 | 0.045 |
| Elbe-Elster | 45 | 0.035 |
| Landkreis Sonneberg | 27 | 0.034 |

## What will not change

The dataset name `ev_charging_v1` is a promise. Within v1, columns are only added, never renamed, retyped or removed, and new sources and countries only add rows. A change that would break a query goes to a new dataset, `ev_charging_v2`, and v1 stays available for 90 days after it.

If a daily update fails its checks, the previous day's data stays in place.

## Checklist for AI agents

- Use full table names `` `dekart-ev-public-data.ev_charging_v1.<table>` `` and region `EU`.
- Join hourly and daily tables to `stations` on `station_id`, and prices to `charge_points` on `charge_point_id`.
- Compute utilisation as `SUM(occupied_minutes) / SUM(occupied_minutes + available_minutes)`; never average ratios.
- Exclude stations with a high unknown share and stations with no `estimated_sessions` when ranking.
- Use `local_date` for days; convert `hour_utc` with `DATETIME(hour_utc, 'Europe/Berlin')` for local hours.
- Leave out the first day of status history, and note changes in polling (both under At a glance).
- For current prices, filter `valid_to IS NULL` and the condition columns; expect several rows per charge point.
- Call `estimated_sessions` and `estimated_kwh` estimates.
- For time per status in a period, use `charge_point_status_intervals`, filter `end_at > period start AND start_at < period end`, and cut each row to the period.
- For session counts and lengths, use `charging_sessions`; trust a length only when `start_seen` and `end_seen` are both true.
- Credit the sources listed in `sources` whenever results are shared, for example as a credit line in the map README.
- For Overture tables in `overture_eu`, filter with the Germany polygon from `division_area` when border areas matter, and credit Overture and its sources.
