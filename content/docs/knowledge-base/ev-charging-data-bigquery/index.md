---
title: "Open EV Data: Germany"
description: "How to query public EV charging data for Germany in BigQuery: stations, chargers, status history, prices, and estimated sessions, kWh and utilisation per station and hour, day, week and month, with ranges, tested SQL examples and rules for reliable results."
lead: "Estimated sessions, kWh and utilisation with a range, status history and prices for about 44,000 public charging stations in Germany, ready to query in BigQuery."
date: 2026-11-09T00:00:00Z
lastmod: 2026-12-19T00:00:00Z
draft: false
weight: 27
toc: true
images: ["ev-charging-stations-germany-map.png"]
contributors: ["Vladi"]
menu:
  docs:
    parent: "knowledge-base"
    name: "EV charging data in BigQuery"
---

{{< img src="ev-charging-stations-germany-map.png" caption="Every public charging station in Germany, sized by estimated kWh per day in November 2026. Each station has its estimates with a range." >}}

This page explains how to query the dataset correctly. It is written for analysts and for AI agents that write SQL against it.

## At a glance

| Item | Value |
|---|---|
| Location | BigQuery project `dekart-ev-public-data`, dataset `ev_charging_v1_de`, region `EU` |
| Country | Germany |
| Stations | About 44,000 with chargers, at about 41,000 sites |
| Chargers | About 146,000, of them about 47,000 DC |
| Status history | Since 4 November 2026, status read every 4 minutes |
| Sessions, kWh, utilisation | Per station and hour, day, week and month, from 1 November 2026. November 2026 is the only published month so far; December follows on 4 January 2027 |
| Ad-hoc prices | Per charger, with every price change; about 112,000 chargers have a current price per kWh |
| Sources | 18 feeds, listed in `sources` with licence and credit line |

{{< note >}}Access is granted per Google account or group. To request it, write to [support@dekart.xyz](mailto:support@dekart.xyz).{{< /note >}}

## Main features of the dataset

Sessions, kWh and utilisation are in `station_hour`, `station_day`, `station_week` and `station_month`, the period tables: one row per station and period. All three are estimates. Where a charger's status was unknown (the source's feed failed or went silent, a poll was missed, the source said unknown), the method fills the time with what similar stations usually do at that hour and kind of day, scaled to how busy this station was in the time that was seen. `known_percent` says how much of the charger time was known; the rest is filled. Each estimate comes with `_low` and `_high`, the ends of an 80% range, and `_variance`, which you need to add stations up (see [Rules for reliable results](#rules-for-reliable-results)).

The filled time was tested by hiding days that were seen and filling them again. With every second day hidden, the true value lay inside the 80% range at more than 9 of 10 stations of operators whose feeds rarely go silent, for sessions, kWh and utilisation. Over a gap of three weeks it drops to about 3 of 4 at DC stations under 150 kW. When it misses, the true value is more often above the range than below. Filled hours are usual hours: a holiday or a promotion that falls in a gap is not seen.

### Sessions

`counted_sessions` is the number of charge starts that were seen: a plain count. `estimated_sessions` is that count plus the estimated starts during unknown time, with `estimated_sessions_low`, `_high` and `_variance`. A session is a stretch of status CHARGING, not a payment.

{{< img src="sessions-counted-vs-estimated.png" caption="One station with 24 fast chargers, per hour. Above: the sessions that were seen. Below: the estimate, with the unknown time (grey) filled and its 80% range. Status history starts on 4 November." >}}

### Utilisation

`estimated_utilisation` is the percentage (0 to 100) of working charger time spent charging, blocked or reserved. Time the charger reported out of order or inoperative is left out of the working time; unknown time is filled. It comes with `_low`, `_high` and `_variance`.

### kWh

`estimated_kwh` is the estimated energy for the whole period, unknown time included, with `estimated_kwh_low`, `_high` and `_variance`. It is not metered. There is no kWh per session or per charger.

{{< img src="kwh-estimated-per-hour.png" caption="The same station: estimated kWh per hour with its 80% range." >}}

**How it is computed.** From how long each charger reported CHARGING, its `max_power_kw` and whether it is DC. Energy grows with the length of a session along a curve that flattens, because a car charges fast at first and slows as the battery fills. A session never gets more than its charger's power for the whole time, and nothing is added after 24 hours. A session that follows another on the same charger within 15 minutes, with only unknown status between them, continues the earlier session's curve.

**Where the curves come from.** For chargers up to 155 kW they are fitted to measured sessions from two public sources: RWTH Aachen's sessions on about 27,800 German charge points in 2019-21, and Dundee City Council's 74,808 sessions on 50 kW chargers in 2024.

{{< img src="kwh-measured-vs-estimated.png" caption="Dots measured, lines estimated. Measured: Hecht, Figgener, Sauer (RWTH Aachen), CC BY 4.0, and Dundee City Council." >}}

Mean kWh per session, on the sources' own session lengths:

| Measured sessions | Measured | Estimated |
|---|---|---|
| Germany, 25 to 100 kW (not used in the fit) | 18.2 | 21.7 |
| Dundee, 50 kW, 20 to 30 minutes | 14.5 | 14.4 |
| Dundee, 50 kW, 45 to 60 minutes | 27.9 | 27.9 |
| Dundee, 22 kW AC (not used in the fit) | 16.0 | 12.9 |

Chargers above 155 kW use a newer curve that gives more energy per minute than these measurements; the chart and the table do not cover them.

**Why one session cannot be estimated well.** The curve gives the average. On the same charger, two sessions of the same 30 minutes can take 17 or 58 kWh, depending on the car and how full its battery is.

{{< img src="kwh-session-range-by-minutes.png" caption="Metered kWh per session on charge points of 200 kW and more, by minutes plugged in. Bands hold 8 of 10 and 4 of 10 sessions, the line is the average. Measured: Hecht, Figgener, Sauer (RWTH Aachen), CC BY 4.0." >}}

**Why a station's month can.** Over many sessions the differences between cars cancel out: the 80% range is ±60% for one session and ±19% for a hundred. It does not get narrower than that, because the curve itself may be too high or too low. We estimate that as 14%, and it is part of every kWh range.

{{< img src="kwh-range-vs-sessions.png" caption="Width of the 80% range for the summed kWh of 30-minute sessions on a 300 kW charge point." >}}

### Prices

`prices` holds the ad-hoc price of each charger (the price without a contract) over time: energy price per kWh, price per minute and fee per session, each valid from `valid_from` to `valid_to`. Some rows apply only at certain times of day (`start_time`, `end_time`) or session lengths (`min_duration_minutes`, `max_duration_minutes`), so one charger can have several current rows. A new row starts only when the price really changes.

## SQL examples

Each example is one short query on November 2026. Each returns a `geometry` column, so its result can be drawn on a map. Change the operator, the point or the month to your own.

### My stations

Every station of one operator with its kWh, the 80% range, sessions and utilisation in November.

{{< img src="example-my-stations-map.png" caption="The result on a map: 206 stations, sized by estimated kWh in November and coloured by utilisation, from yellow (low) to purple (high)." >}}

```sql
SELECT
  s.station_id, s.name, s.city, s.charge_point_count,
  ROUND(m.estimated_kwh) AS kwh,
  ROUND(m.estimated_kwh_low) AS kwh_low,
  ROUND(m.estimated_kwh_high) AS kwh_high,
  ROUND(m.estimated_sessions) AS sessions,
  ROUND(m.estimated_utilisation, 1) AS utilisation,
  s.geog AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.station_month` AS m
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE m.month = '2026-11-01'
  AND s.operator = 'IONITY'
ORDER BY kwh DESC
```

### Competitors around a site

Fast-charging stations (DC, 150 kW and more) within 10 km of a point. Use it to see who is around your station, or what a planned site could sell: kWh per charger and day of the stations nearby.

{{< img src="example-competitors-map.png" caption="The result on a map: 60 stations of 18 operators around central Munich, sized by kWh per day and coloured by kWh per charger and day, from yellow (low) to purple (high). The lines run from the site to the 5 stations that sell most per charger: the same query with LIMIT 5." >}}

```sql
SELECT
  s.station_id, s.operator, s.name, s.charge_point_count, s.max_power_kw,
  ROUND(m.estimated_kwh / m.days) AS kwh_per_day,
  ROUND(m.estimated_kwh / m.days / s.charge_point_count) AS kwh_per_charger_day,
  ROUND(m.estimated_utilisation, 1) AS utilisation,
  s.geog AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.station_month` AS m
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE m.month = '2026-11-01'
  AND s.is_dc AND s.max_power_kw >= 150 AND s.charge_point_count > 0
  AND ST_DWITHIN(s.geog, ST_GEOGPOINT(11.58, 48.14), 10000)  -- within 10 km of central Munich
ORDER BY kwh_per_charger_day DESC
```

### Operators compared

Fast-charging operators with 20 stations or more: kWh and sessions per station and day.

```sql
SELECT
  s.operator,
  COUNT(*) AS stations,
  ROUND(SUM(m.estimated_kwh) / SUM(m.days)) AS kwh_per_station_day,
  ROUND(SUM(m.estimated_sessions) / SUM(m.days), 1) AS sessions_per_station_day,
  ST_UNION_AGG(s.geog) AS geometry  -- all stations of the operator
FROM `dekart-ev-public-data.ev_charging_v1_de.station_month` AS m
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE m.month = '2026-11-01'
  AND s.is_dc AND s.max_power_kw >= 150
GROUP BY s.operator
HAVING stations >= 20
ORDER BY kwh_per_station_day DESC
```

### Prices in a city

The lowest current ad-hoc price per kWh at each DC station in one city.

```sql
SELECT
  s.station_id, s.operator, s.name,
  ROUND(MIN(p.price_eur_per_kwh_incl_vat), 2) AS eur_per_kwh,
  ANY_VALUE(s.geog) AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.prices` AS p
JOIN `dekart-ev-public-data.ev_charging_v1_de.charge_points` AS c USING (charge_point_id)
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE p.valid_to IS NULL  -- the price that applies now
  AND p.price_eur_per_kwh_incl_vat BETWEEN 0.01 AND 1.5
  AND s.is_dc
  AND s.city = 'Hamburg'
GROUP BY s.station_id, s.operator, s.name
ORDER BY eur_per_kwh
```

### Hour by hour

kWh and sessions per hour for one operator's stations over one week. On a map, filter by `local_hour` to see the day move. Reads about 0.4 GB.

```sql
SELECT
  s.station_id, s.name,
  DATETIME(h.hour, 'Europe/Berlin') AS local_hour,
  ROUND(h.estimated_kwh) AS kwh,
  ROUND(h.estimated_sessions, 1) AS sessions,
  s.geog AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.station_hour` AS h
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE h.hour >= TIMESTAMP('2026-11-16', 'Europe/Berlin')
  AND h.hour < TIMESTAMP('2026-11-23', 'Europe/Berlin')  -- one week
  AND s.operator = 'IONITY'
ORDER BY local_hour
```

### Stations out of order

DC stations whose chargers reported out of order or inoperative for 24 hours or more in total, for outages that started in November. Reads about 1.6 GB.

```sql
SELECT
  s.station_id, s.operator, s.name,
  COUNT(DISTINCT i.charge_point_id) AS chargers_out,
  SUM(TIMESTAMP_DIFF(i.end_at, i.start_at, HOUR)) AS hours_out,
  ANY_VALUE(s.geog) AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.charge_point_status_intervals` AS i
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE i.status IN ('OUTOFORDER', 'INOPERATIVE')
  AND i.start_at >= '2026-11-01' AND i.start_at < '2026-12-01'
  AND s.is_dc
GROUP BY s.station_id, s.operator, s.name
HAVING hours_out >= 24
ORDER BY hours_out DESC
```

## The schema

{{< note >}}The old dataset `ev_charging_v1` is frozen with data up to 17 December 2026. Use `ev_charging_v1_de`. See [what changed](#what-changed-against-ev_charging_v1).{{< /note >}}

**Updates.** The six tables `stations`, `charge_points`, `charge_point_status_intervals`, `charging_sessions`, `prices` and `sources` are updated every day, complete through the previous day (UTC). The period tables are updated once a month, on the 4th, with the whole previous month at once. So the newest period-table figures are between 4 days and about 5 weeks old. A week that runs into the next month comes out when that month is published. A published month is changed only by replacing the whole month.

Every table and column has a description in BigQuery.

### stations

One row per station: the chargers of one kind (AC or DC) at one site.

| Column | Type | Description |
|---|---|---|
| `station_id` | STRING | Permanent station ID ending in `:AC` or `:DC`, for example `DE:mobidata:310110:DC` |
| `site_id` | STRING | Permanent site ID shared by its AC and DC stations |
| `is_dc` | BOOL | True for a DC station, false for AC |
| `country_code` | STRING | Two-letter country code |
| `operator` | STRING | Operator name from the source |
| `owner_name` | STRING | Owner as the source names it; null when absent or the station's locations disagree |
| `name` | STRING | Station name from the source |
| `address` | STRING | Street and house number |
| `postal_code` | STRING | Postal code |
| `city` | STRING | City from the source |
| `latitude`, `longitude` | FLOAT64 | Decimal degrees |
| `geog` | GEOGRAPHY | Station coordinates as a geographic point |
| `charge_point_count` | INT64 | Chargers currently listed at the station, excluding removed and planned chargers |
| `max_power_kw` | FLOAT64 | Highest charger power in kW; the last known maximum if no chargers remain |
| `has_live_status` | BOOL | Has ever reported a status |
| `first_seen_at`, `last_seen_at` | TIMESTAMP | First and last time the source listed a charger of this kind at the site |
| `source` | STRING | Source identifier as in `sources` |

A station keeps its row when its chargers are gone, with `charge_point_count` 0. If part of a site moves to new coordinates, the moved part gets a new ID: the old one plus `:` and a 64-character code, then `:AC` or `:DC`.

### charge_points

One row per charger (EVSE: one plug that charges one car at a time).

| Column | Type | Description |
|---|---|---|
| `charge_point_id` | STRING | Permanent charger ID. It stays the same when the source renumbers the charger or changes its EVSE ID |
| `evse_id` | STRING | Official EVSE ID in uppercase letters and digits, for example `DEEBWE9057892`; null when invalid or missing |
| `source_evse_id` | STRING | EVSE ID as received from the source, including invalid forms |
| `station_id` | STRING | Current station, as in `stations` |
| `is_dc` | BOOL | True for DC, false for AC |
| `max_power_kw` | FLOAT64 | Maximum charger power in kW |
| `connector_types` | STRING | Connector types as named by the source |
| `has_live_status` | BOOL | Has ever reported a status |
| `first_seen_at`, `last_seen_at` | TIMESTAMP | First and last time the source listed the charger |
| `source` | STRING | Source identifier as in `sources` |

`evse_id` is for joins with your own data, but it is not unique: a renumbered charger can leave an old row with the same ID. Take the row with the latest `last_seen_at`. Count chargers with `stations.charge_point_count`, not rows of `charge_points`.

### charge_point_status_intervals

One row per charger per stretch of one status. Rows that end within the last three days can still change, older rows only when a source delivers a status late.

| Column | Type | Description |
|---|---|---|
| `charge_point_id` | STRING | Charger, as in `charge_points` |
| `station_id` | STRING | Station of the charger at the latest build that touched this row |
| `start_at` | TIMESTAMP | UTC start, included |
| `end_at` | TIMESTAMP | UTC end, excluded. A running row ends at the latest update and is extended by the next one |
| `status` | STRING | Status as sent by the source (`AVAILABLE`, `CHARGING`, `BLOCKED`, `RESERVED`, `OUTOFORDER`, `INOPERATIVE`, or another value a source sends, such as `REMOVED`, `PLANNED` or `STATIC`), or `UNKNOWN` when the time cannot be trusted. `REMOVED` and `PLANNED` time is not counted as charger time; any other value counts as unknown |
| `unknown_reason` | STRING | Only for `UNKNOWN`; the first that applies, in this order: `FEED_STALE` (feed stale or inactive), `FEED_QUIET` (reserved, not set yet), `POLL_MISSED` (a poll was missed and the status changed between polls), `CHARGING_TOO_LONG` (the charger kept reporting charging longer than is believable for its power), `SOURCE_UNKNOWN` (the source said unknown), `BEFORE_FIRST_STATUS` |
| `start_observed_at` | TIMESTAMP | When the status that starts this row was received; null if the row starts for another reason |

Rows of one charger never overlap and leave no hole, except where a source replaced its identifier. Two neighbouring rows never share `status` and `unknown_reason`. The table is partitioned by the date of `start_at`. An hour in which an operator's feed went silent still shows the last status here, while the period tables treat it as unknown.

### charging_sessions

One row per `CHARGING` row of `charge_point_status_intervals`. Use it for session lengths; for totals use the period tables.

| Column | Type | Description |
|---|---|---|
| `charge_point_id`, `station_id`, `start_at`, `end_at` | STRING, TIMESTAMP | As in `charge_point_status_intervals` |
| `minutes` | FLOAT64 | Length of the CHARGING stretch in minutes |
| `start_seen` | BOOL | The row just before is `AVAILABLE`, `BLOCKED`, `RESERVED`, `OUTOFORDER` or `INOPERATIVE` |
| `end_seen` | BOOL | The row just after is one of those five; false while the session is still running or when it was cut short because the charger kept reporting charging |

### prices

One row per charger and price over a time range.

| Column | Type | Description |
|---|---|---|
| `charge_point_id` | STRING | Charger, as in `charge_points` |
| `valid_from`, `valid_to` | TIMESTAMP | Validity period |
| `price_eur_per_kwh_incl_vat` | FLOAT64 | Price in euros per kWh, including VAT |
| `price_eur_per_minute` | FLOAT64 | Price in euros per minute |
| `session_fee_eur` | FLOAT64 | Fee in euros per charging session |
| `start_time`, `end_time` | TIME | Time of day when the price starts and stops applying |
| `min_duration_minutes`, `max_duration_minutes` | FLOAT64 | Minimum and maximum charging duration for this price in minutes |
| `source` | STRING | Source identifier as in `sources` |
| `elements_json` | STRING | Price components as received from the source |
| `last_confirmed_at` | TIMESTAMP | Last time the source confirmed the price |

### sources

One row per data source.

| Column | Type | Description |
|---|---|---|
| `source` | STRING | Unique source identifier |
| `country_code` | STRING | Two-letter country code |
| `licence` | STRING | Licence reported by the source |
| `attribution_text` | STRING | Credit to show when using the data |
| `redistribution_allowed` | BOOL | Whether the source indicates that redistribution is allowed |
| `url` | STRING | URL of the source |

### station_hour, station_day, station_week, station_month

One row per station and hour, day, week or month. A station has rows only for periods in which it had a charger.

Columns of all four tables:

| Column | Type | Description |
|---|---|---|
| `station_id` | STRING | Station ID as in `stations` |
| `known_percent` | FLOAT64 | Percentage of charger time with known status |
| `counted_sessions` | INT64 | Count of observed charge starts in the period |
| `estimated_sessions` | FLOAT64 | Observed charge starts plus estimated starts during unknown time |
| `estimated_kwh` | FLOAT64 | Estimated energy in kWh |
| `estimated_utilisation` | FLOAT64 | Estimated utilisation, see [Utilisation](#utilisation) |
| `estimated_sessions_low`, `estimated_kwh_low`, `estimated_utilisation_low` | FLOAT64 | Lower end of the range |
| `estimated_sessions_high`, `estimated_kwh_high`, `estimated_utilisation_high` | FLOAT64 | Upper end of the range |
| `estimated_sessions_variance`, `estimated_kwh_variance`, `estimated_utilisation_variance` | FLOAT64 | Variance of the estimate; kWh squared for kWh, percentage points squared for utilisation. Variance without the 14% or 10% that the rules add |

Columns that differ:

| Table | Column | Type | Description |
|---|---|---|---|
| `station_hour` | `hour` | TIMESTAMP | Start of the hour in UTC |
| `station_day` | `day` | DATE | Date in German local time |
| `station_week` | `week` | DATE | Monday of the week in German local time |
| `station_week`, `station_month` | `days` | INT64 | Number of days with at least one charger counted at the station |
| `station_month` | `month` | DATE | First day of the month in German local time |

`counted_sessions` counts a session in the hour it starts; kWh and utilisation are spread over the hours it lasts. 1 to 4 November 2026 are fully filled (`known_percent` 0). The first week is 2 to 8 November 2026.

### How tables join

`station_id` joins `stations` to `charge_points`, `charge_point_status_intervals`, `charging_sessions` and the period tables. `charge_point_id` joins `charge_points` to `prices`, `charge_point_status_intervals` and `charging_sessions`. `site_id` joins the AC and the DC station of one site: add up by `site_id` to compare with a site total from your own systems.

### What changed against ev_charging_v1

New: `site_id` (the old `station_id`), `stations.is_dc`, `source_evse_id`. Changed: `station_id` (per AC or DC station), `evse_id` (one form).

`station_hourly_occupancy` and `station_daily_metrics` are replaced by the period tables. `register_charge_points`, `data_coverage`, `stations.operator_group`, `stations.dc_charge_point_count` (use `charge_point_count` where `is_dc`) and `prices.day_of_week` are gone.

## Rules for reliable results

- **Run queries from your own Google Cloud project,** which pays for the bytes each query reads, with processing location `EU`.
- **Use full table names** such as `` `dekart-ev-public-data.ev_charging_v1_de.station_month` ``.
- **Look up the exact `operator` values first.** They are not uniform, for example `ENBW` and `Tesla, Inc.`.
- **Pick the table of your period, then add up stations.** For a month use `station_month`, for a week `station_week`. Never add up hours or days to get a range or a `known_percent` for a longer period: the days of one station share one error, so their ranges do not add up. Weeks do not add up to a month.
- **For a group of stations, add up the estimates and the variances, and compute the range from them,** not from `_low` and `_high`, which would make it too wide. The 80% range, plus or minus, of the sum is `1.28 * SQRT(SUM(estimated_kwh_variance) + POW(0.14 * SUM(estimated_kwh), 2))` for kWh, and the same with `estimated_sessions_variance`, `estimated_sessions` and 0.10 for sessions; the 10% for sessions is assumed and not yet checked. Do not let the low end go below 0.
- **Utilisation of a group** is the average of `estimated_utilisation` weighted by `days * charge_point_count` in `station_week` and `station_month`, and by `charge_point_count` in `station_hour` and `station_day`, which have no `days` column; never a plain average.
- **Compare periods only for stations present in both,** for example with `days` equal to the full month in both months. New stations appear every month, and a plain sum would show them as growth.
- **Check `known_percent`.** It varies a lot by operator and day. A low value means most of the number is filled from similar stations, and its range is wide. Report it next to any comparison of operators.
- **Use `station_hour` for the shape of a day,** summed over many days or stations, not for one hour at one station.
- **For status history,** filter `end_at > period start AND start_at < period end` and cut each row to the period. Trust a session length from `charging_sessions` only when `start_seen` and `end_seen` are both true.
- **For a current price,** use rows with `valid_to IS NULL`, a `price_eur_per_kwh_incl_vat` between 0.01 and 1.50 EUR (values outside are source errors) and no time-of-day or duration condition; a charger can still have more than one, so take the lowest. `charge_points` also keeps chargers the source no longer lists; for current prices keep chargers whose `last_seen_at` is within a day of the newest `last_seen_at` of the same `source`.
- **Known price faults.** Rows from `datex2_e_clearing_net` have no price per kWh, because that source sends it without VAT. `price_eur_per_minute` of a blocking fee is often 60 times too low: sources send a price per minute where the standard says per hour.
- **For maps,** filter `charge_point_count > 0`; a few stations have coordinates outside Germany because of source errors: `latitude BETWEEN 47.2 AND 55.1 AND longitude BETWEEN 5.8 AND 15.1`.
- **Call sessions, kWh and utilisation estimates,** and give the range with them.
- **Credit the sources** in `sources` (`attribution_text`) when you share results, for example as a credit line in a map README. Sources with licence `cc-by/4.0` must be credited. Internal analysis needs no credit.
