---
title: "Open EV Data: Germany"
description: "How to query public EV charging data for Germany in BigQuery: stations, chargers, status history, monthly prices at the charger and through apps, daily prices at the charger, and estimated sessions, kWh and utilisation per station and hour, day, week and month, with ranges, tested SQL examples and rules for reliable results."
lead: "Estimated sessions, kWh and utilisation with a range and status history for about 44,000 public charging stations in Germany, and what charging costs at the charger and through apps, ready to query in BigQuery."
date: 2026-11-09T00:00:00Z
lastmod: 2026-12-29T00:00:00Z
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
| Monthly prices | Per station, charger power, payment method and app provider, one set of prices per month. December 2026 is the first month: ad-hoc prices at about 39,000 stations, and prices in 16 apps at about 6,600 of them, all DC. App prices cover 87% of sales at DC stations outside Tesla |
| Daily prices | Ad-hoc prices per station and charger power for every day since 29 December 2026, at about 38,000 stations |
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

Prices are in two tables:

| Table | Holds | Use it to |
|---|---|---|
| `tariff_prices` | Ad-hoc and app prices, one set per month | Compare the ways to pay for a month: ad hoc, the operator's own app, other apps |
| `tariff_prices_daily` | Ad-hoc prices, one set per day | Follow ad-hoc prices day by day and see a price change the day after it happens |

`tariff_prices` holds what charging costs at a station, paying at the charger or through each app. It has one set of prices per month, starting with December 2026, and one row per month, station, charger power, payment method and app provider. `kind` is the payment method:

| `kind` | Meaning |
|---|---|
| `ad_hoc` | Paying at the charger, without a contract |
| `own_app` | The operator's own app |
| `roaming` | Another provider's app |

`tariff_prices_daily` has the same price columns for each day, starting with 29 December 2026. It holds only ad-hoc prices; app prices are only in `tariff_prices`.

Each row of both tables has the price per kWh, the fee per session, the price per minute and the minute from which it runs. `typical_eur_per_kwh` puts them into one number: the price per kWh including fees for a [typical session](#typical-session). Use it to compare prices that have different fees.

{{< img src="prices-station-tooltip.png" caption="One EnBW station in Cologne with 16 chargers of up to 300 kW in December 2026: the ad-hoc price, the price in EnBW's own app and the prices in six other apps." >}}

Own-app and roaming prices are Dekart's own research from provider publications and provider apps, on a sample of stations, and are estimates for the month. Ad-hoc prices come from open data, with the credits in `sources`.

Coverage in December 2026, for DC chargers:

| | Ad-hoc price | App price |
|---|---|---|
| DC chargers | 89% | 63% |
| DC stations | 86% | 55% |
| Sales at DC stations, Tesla left out | 98% | 87% |

App prices come from 16 apps: 12 are operators' own apps and 7 are roaming apps, 3 of them both. A station with app prices has between 6 and 7 of them on average for each charger power. AC stations have no app price yet.

Sales are the energy charged at a station in November 2026 at its ad-hoc price of December 2026, fees included. Tesla is left out of the sales row because its stations have no separate app price in the table; with Tesla, app prices cover 72% of the energy charged at DC stations.

## SQL examples

Each example is one short query on November 2026, or on December 2026 for monthly prices. The two examples on daily prices read the last seven days. Each returns a `geometry` column, so its result can be drawn on a map. Change the operator, the point or the month to your own.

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

What charging costs at each DC station in Berlin at the charger, with the operator's own app and with the cheapest roaming app, all per kWh including fees. `app_saves` is how much the cheapest app saves against the ad-hoc price. Where a station has chargers of different power, the prices are for the fastest.

{{< img src="example-prices-city-map.png" caption="The result on a map: 232 stations in Berlin, coloured by the cheapest way to pay: the operator's own app (green), a roaming app (pink) or ad hoc (yellow). The larger the point, the more the cheapest app saves per kWh." >}}

In December 2026 an app is cheaper than paying at the charger at 189 of the 232 Berlin stations with an app price (81%), with a median saving of 0.13 EUR per kWh. The operator's own app is the cheapest at 121 stations, a roaming app at 68. An unknown fee is not counted: where `app_fee_unknown` is true (101 of the 189), the real saving can be smaller.

```sql
WITH prices AS (
  SELECT
    s.station_id, s.operator, s.name, s.geog,
    t.kind, t.provider, t.session_fee_eur IS NULL AS fee_unknown,
    t.typical_eur_per_kwh AS eur
  FROM `dekart-ev-public-data.ev_charging_v1_de.tariff_prices` AS t
  JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s
    ON s.station_id = t.station_id AND s.max_power_kw = t.max_power_kw  -- the fastest chargers
  WHERE t.month = '2026-12-01'
    AND t.price_eur_per_kwh BETWEEN 0.01 AND 1.5
    AND s.is_dc AND s.charge_point_count > 0
    AND s.city = 'Berlin'
)
SELECT
  station_id, operator, name,
  ROUND(MIN(IF(kind = 'ad_hoc', eur, NULL)), 2) AS ad_hoc,
  ROUND(MIN(IF(kind = 'own_app', eur, NULL)), 2) AS own_app,
  ROUND(MIN(IF(kind = 'roaming', eur, NULL)), 2) AS roaming,
  MIN_BY(provider, IF(kind = 'roaming', eur, NULL)) AS roaming_provider,
  -- on a tie: ad hoc first, then the operator's own app
  ARRAY_AGG(kind ORDER BY ROUND(eur, 2), kind LIMIT 1)[OFFSET(0)] AS cheapest,
  ROUND(MIN(IF(kind = 'ad_hoc', eur, NULL)) - MIN(IF(kind != 'ad_hoc', eur, NULL)), 2) AS app_saves,
  MIN_BY(fee_unknown, IF(kind != 'ad_hoc', eur, NULL)) AS app_fee_unknown,
  ANY_VALUE(geog) AS geometry
FROM prices
GROUP BY station_id, operator, name
HAVING app_saves IS NOT NULL  -- only stations with an app price
ORDER BY app_saves DESC
```

### Every way to pay at one station

What one station costs at the charger and through each app, cheapest first for each charger power. An empty fee is unknown, not zero.

```sql
SELECT
  t.max_power_kw, t.kind, t.provider,
  ROUND(t.price_eur_per_kwh, 2) AS eur_per_kwh,
  ROUND(t.session_fee_eur, 2) AS session_fee_eur,
  ROUND(t.price_eur_per_minute, 2) AS eur_per_minute,
  t.min_duration_minutes,
  ROUND(t.typical_invoice_eur, 2) AS typical_invoice_eur,
  ROUND(t.typical_eur_per_kwh, 2) AS eur_per_kwh_with_fees,
  s.geog AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.tariff_prices` AS t
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE t.month = '2026-12-01'
  AND t.station_id = 'DE:mobidata:309247:DC'
  AND s.charge_point_count > 0
ORDER BY t.max_power_kw, eur_per_kwh_with_fees
```

### What an operator's own app saves

Operators ranked by how much their own app saves against their ad-hoc price, both per kWh including fees, on the stations that have both prices. `session_fee_unknown` is true where the app's session fee is unknown at some of the stations: it is not counted there, so the real saving can be smaller.

```sql
SELECT
  o.operator, o.provider AS own_app,
  COUNT(DISTINCT o.station_id) AS stations,
  ROUND(AVG(a.typical_eur_per_kwh), 2) AS ad_hoc,
  ROUND(AVG(o.typical_eur_per_kwh), 2) AS with_own_app,
  ROUND(AVG(a.typical_eur_per_kwh - o.typical_eur_per_kwh), 2) AS app_saves,
  LOGICAL_OR(o.session_fee_eur IS NULL) AS session_fee_unknown,
  ST_UNION_AGG(s.geog) AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.tariff_prices` AS o
JOIN `dekart-ev-public-data.ev_charging_v1_de.tariff_prices` AS a USING (month, station_id, max_power_kw)
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE month = '2026-12-01'
  AND o.kind = 'own_app' AND a.kind = 'ad_hoc'
  AND a.price_eur_per_kwh BETWEEN 0.01 AND 1.5
  AND s.charge_point_count > 0
GROUP BY o.operator, o.provider
ORDER BY app_saves DESC
```

### Cheapest ad-hoc fast charging in a city

What paying at the charger costs in Hamburg on chargers of 200 kW and more, cheapest first, per kWh including fees. The query takes the latest day of each station, so a station that is missing today still shows its last price from the past week.

```sql
SELECT
  t.date, t.station_id, t.operator, s.name, t.max_power_kw,
  ROUND(t.price_eur_per_kwh, 2) AS eur_per_kwh,
  ROUND(t.typical_eur_per_kwh, 2) AS eur_per_kwh_with_fees,
  s.geog AS geometry
FROM `dekart-ev-public-data.ev_charging_v1_de.tariff_prices_daily` AS t
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE t.date >= DATE_SUB(CURRENT_DATE(), INTERVAL 6 DAY)  -- reads only the last seven days
  AND t.kind = 'ad_hoc'
  AND t.price_eur_per_kwh BETWEEN 0.01 AND 1.5
  AND t.max_power_kw >= 200
  AND s.is_dc AND s.charge_point_count > 0
  AND s.city = 'Hamburg'
QUALIFY t.date = MAX(t.date) OVER (PARTITION BY t.station_id)  -- the latest day of each station
ORDER BY eur_per_kwh_with_fees
```

### Ad-hoc price changes day by day

Every change of an ad-hoc price per kWh in the last seven days, largest first. Each day is compared with the station's day before it in the table. The query needs two days, so it can return rows only from 30 December 2026 on.

```sql
WITH days AS (
  SELECT
    station_id, operator, max_power_kw, date, price_eur_per_kwh,
    LAG(date) OVER w AS date_before,
    LAG(price_eur_per_kwh) OVER w AS price_before
  FROM `dekart-ev-public-data.ev_charging_v1_de.tariff_prices_daily`
  WHERE date >= DATE_SUB(CURRENT_DATE(), INTERVAL 6 DAY)  -- reads only the last seven days
    AND kind = 'ad_hoc'
    AND price_eur_per_kwh BETWEEN 0.01 AND 1.5
  -- BigQuery cannot partition by a FLOAT64 column, so the power is turned into text
  WINDOW w AS (PARTITION BY station_id, CAST(max_power_kw AS STRING) ORDER BY date)
)
SELECT
  d.station_id, d.operator, s.name, d.max_power_kw, d.date_before, d.date,
  ROUND(d.price_before, 2) AS eur_per_kwh_before,
  ROUND(d.price_eur_per_kwh, 2) AS eur_per_kwh,
  ROUND(d.price_eur_per_kwh - d.price_before, 2) AS price_change,
  s.geog AS geometry
FROM days AS d
JOIN `dekart-ev-public-data.ev_charging_v1_de.stations` AS s USING (station_id)
WHERE ABS(d.price_eur_per_kwh - d.price_before) >= 0.005  -- half a cent or more
  AND s.charge_point_count > 0
ORDER BY ABS(price_change) DESC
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

**Updates.** The five tables `stations`, `charge_points`, `charge_point_status_intervals`, `charging_sessions` and `sources` are updated every day, complete through the previous day (UTC). The period tables are updated once a month, on the 4th, with the whole previous month at once. So the newest period-table figures are between 4 days and about 5 weeks old. A week that runs into the next month comes out when that month is published. A published month of the period tables is changed only by replacing the whole month. `tariff_prices` has one set of prices per month. It has no fixed update day yet, and a published month may still be corrected. `tariff_prices_daily` gets a new day with every daily update, and every day is kept.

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

### tariff_prices

One row per month, station, charger power, payment method and app provider. All prices are in EUR including VAT.

| Column | Type | Description |
|---|---|---|
| `month` | DATE | First day of the month the prices apply to |
| `station_id` | STRING | Station ID as in `stations` |
| `operator` | STRING | Operator at the time the month was prepared |
| `max_power_kw` | FLOAT64 | Charger power in kW. A station whose chargers have different power has rows for each |
| `kind` | STRING | Payment method: `ad_hoc`, `own_app` or `roaming`, see [Prices](#prices) |
| `provider` | STRING | App provider; null for `ad_hoc` |
| `price_eur_per_kwh` | FLOAT64 | Energy price per kWh. If the price changes over the day, one weighted price for the day |
| `session_fee_eur` | FLOAT64 | Fee per charging session; null when unknown |
| `price_eur_per_minute` | FLOAT64 | Price per minute; null when unknown. Where `energy_prices_json` lists more than one, this column holds one of them |
| `min_duration_minutes` | FLOAT64 | Minute from which the price per minute runs; 0 means from the first minute. Filled while `price_eur_per_minute` is null: the start is known, the amount is not, and nothing is counted in the typical cost. Null while `price_eur_per_minute` is above 0: the start is not known |
| `typical_invoice_eur` | FLOAT64 | Cost of the typical session, fees included |
| `typical_eur_per_kwh` | FLOAT64 | `typical_invoice_eur` divided by the kWh of the typical session: the price per kWh including fees |
| `energy_prices_json` | STRING | The prices of the row as a JSON list, see [below](#prices-as-json) |
| `price_varies_by_time` | BOOL | True when the price per kWh changes over the day. False does not prove that the price is the same all day |

#### Typical session

The typical session is fixed by the power of the charger:

| Charger power | Energy | Duration |
|---|---|---|
| Under 50 kW | 14 kWh | 120 minutes |
| 50 to 99 kW | 23 kWh | 35 minutes |
| 100 to 199 kW | 30 kWh | 30 minutes |
| 200 kW and more | 35 kWh | 25 minutes |

It is a fixed yardstick for comparing prices with their fees, not a measured session. The cost counts the fees in the columns `session_fee_eur` and `price_eur_per_minute`, as far as they apply inside the session. An unknown fee is left out, and so is a price per minute with no start in `min_duration_minutes`, so the figure can be too low. Where the JSON lists more than one price per minute, only the one in `price_eur_per_minute` can be counted.

#### Prices as JSON

`energy_prices_json` holds the prices of the row as a list of DATEX II `energyPrice` entries. `priceType` is `pricePerKWh`, `flatRate` (fee per session) or `pricePerMinute`, and `value` is in EUR. A fee of zero is listed, an unknown fee is not. Where a charger reports further all-day energy prices, only the one used for the row is listed.

For a price per minute above 0, `fromMinute` is the minute from which it runs, and `"fromMinute": null` means that the start is not known. `toMinute` appears when the source gives an end.

For example, 0.49 EUR per kWh, 1 EUR per session and 0.10 EUR per minute from minute 30:

```json
[
  {"priceType": {"value": "pricePerKWh"}, "taxIncluded": true, "value": 0.49},
  {"priceType": {"value": "flatRate"}, "taxIncluded": true, "value": 1},
  {"priceType": {"value": "pricePerMinute"}, "taxIncluded": true, "timeBasedApplicability": {"fromMinute": 30}, "value": 0.1}
]
```

On a 40 kW charger the typical session costs 14 × 0.49 + 1 + 90 × 0.10 = 16.86 EUR, or 1.20 EUR per kWh.

Where the price per kWh changes over the day, for example at some Tesla stations, the list has one `pricePerKWh` entry per time window. The window is in `overallPeriod`, as `startTimeOfPeriod` and `endTimeOfPeriod` in German local time. A window that ends before it starts runs into the next day.

### tariff_prices_daily

One row per day, station, charger power, payment method and app provider. All prices are in EUR including VAT. The first day is 29 December 2026; there are no earlier days.

| Column | Type | Description |
|---|---|---|
| `date` | DATE | Day the table was updated. The price is the one in force at 00:00 UTC of that day |
| `station_id` | STRING | Station ID as in `stations` |
| `operator` | STRING | Operator on that day |
| `max_power_kw` | FLOAT64 | Charger power in kW, as in `tariff_prices` |
| `kind` | STRING | Payment method. Every row is `ad_hoc` today |
| `provider` | STRING | App provider; null for `ad_hoc`, so null in every row today |
| `price_eur_per_kwh`, `session_fee_eur`, `price_eur_per_minute`, `min_duration_minutes` | FLOAT64 | As in [`tariff_prices`](#tariff_prices) |
| `typical_invoice_eur`, `typical_eur_per_kwh` | FLOAT64 | As in `tariff_prices`, for the same [typical session](#typical-session) |
| `energy_prices_json` | STRING | As in `tariff_prices`, see [Prices as JSON](#prices-as-json) |
| `price_varies_by_time` | BOOL | As in `tariff_prices` |

A station has no row on a day when it lists no charger, or when its ad-hoc price cannot be stated for that day. So a station can be missing on a single day: if you need a price for every station, take the latest day of each station.

The table is partitioned by `date` and clustered by `station_id`. Always filter on `date`, so that a query reads only the days it needs.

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

`station_id` joins `stations` to `charge_points`, `charge_point_status_intervals`, `charging_sessions`, `tariff_prices`, `tariff_prices_daily` and the period tables. `charge_point_id` joins `charge_points` to `charge_point_status_intervals` and `charging_sessions`. `tariff_prices` and `tariff_prices_daily` have no charger ID: their prices are per station and charger power. `site_id` joins the AC and the DC station of one site: add up by `site_id` to compare with a site total from your own systems.

### What changed against ev_charging_v1

New: `site_id` (the old `station_id`), `stations.is_dc`, `source_evse_id`. Changed: `station_id` (per AC or DC station), `evse_id` (one form).

`station_hourly_occupancy` and `station_daily_metrics` are replaced by the period tables. `register_charge_points`, `data_coverage`, `stations.operator_group`, `stations.dc_charge_point_count` (use `charge_point_count` where `is_dc`) and `prices.day_of_week` are gone.

The old table `prices` stopped updating on 27 December 2026; `tariff_prices` (per month) and `tariff_prices_daily` (ad-hoc prices per day) are the price tables now.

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
- **For a price in a month,** use `tariff_prices` and filter `month` and `kind`. Without a filter on `kind` you mix ad-hoc and app prices. A station can have several rows for the same provider, one per charger power.
- **For ad-hoc prices day by day,** use `tariff_prices_daily` and filter `date`. Filter `kind = 'ad_hoc'` too, so that your query stays right if app prices are added. Do not read a missing day as a closed station or a removed price.
- **Compare prices with `typical_eur_per_kwh`,** between chargers in the same row of the [typical session](#typical-session) table. Check `session_fee_eur` and `price_eur_per_minute`: where one is null, the fee is unknown and the real cost can be higher. A missing app price in `tariff_prices` does not mean that the app does not work at the station.
- **Check ad-hoc prices for source errors,** in both price tables. They are as the source sent them. A few rows have a price per kWh of 0 or far too high: keep `price_eur_per_kwh BETWEEN 0.01 AND 1.5`. A very high `typical_eur_per_kwh` can be a source error or a real price per minute, so look at such rows before you use them.
- **Call own-app and roaming prices estimates** when you share them.
- **For maps,** filter `charge_point_count > 0`; a few stations have coordinates outside Germany because of source errors: `latitude BETWEEN 47.2 AND 55.1 AND longitude BETWEEN 5.8 AND 15.1`.
- **Call sessions, kWh and utilisation estimates,** and give the range with them.
- **Credit the sources** in `sources` (`attribution_text`) when you share results, for example as a credit line in a map README. Sources with licence `cc-by/4.0` must be credited. Internal analysis needs no credit.
