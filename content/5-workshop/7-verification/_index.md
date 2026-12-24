---
title: "System Verification"
weight: 7
pre: "<b>5.7.</b> "
---

## 1. Check the website

**Purpose.** This is what users see.

**Steps.** Open the website, or run this from any computer.

```bash
curl -sS -o /dev/null -w '%{http_code} %{ssl_verify_result}\n' https://<DOMAIN>/
```

{{< screenshot src="5-workshop/website-home.png" caption="GamePulse home page: Market overview with 1,000 tracked games and the most played games. Page interface built by Kiên; it shows data from analytics-service and the marts tables I built" >}}

**Expected result.** `200 0`: the page loads and the HTTPS certificate is valid.

## 2. Check that data is fresh

**Purpose.** A website can load normally and still show old data, as it did from 18 to 24 December.

**Steps.**

1. Open the **Data Sources** page of GamePulse.
2. Compare the last update time of each source with the schedule.

{{< screenshot src="5-workshop/07-verification.png" caption="Data Sources page: 4 sources healthy, IGDB and SteamSpy stale; Steam Players last collected at 9:08 AM UTC on 24 Dec 2026. Page interface built by Kiên; it shows data from analytics-service and the marts tables I built" need="Needed: the Data Sources page of GamePulse, showing the last update time of each source." >}}

**Expected result.** Player data is about an hour old or newer. Prices and reviews are from the last 08:00 run. IGDB and SteamSpy have no data yet.

{{< screenshot src="5-workshop/market-analytics.png" caption="Analytics page, Genre player trends: player volume of six genres on an axis from 16 to 25 Dec 2026. Each line has two points before the middle of the chart and two after it, with none in between, where player data from 18 to 24 December is missing. Price and discount distributions are below. Page interface built by Kiên; it shows data from analytics-service and the marts tables I built" >}}

## Checklist

| Check | Expected | Actual |
|---|---|---|
| Player counts | Every hour | Running since 24 December; the first run started at 00:05 and finished at 00:08 |
| Daily run, 08:00 on 24 December | All steps succeed | Store, reviews, IsThereAnyDeal and dbt succeeded; dump failed |
| dbt | No ownership error | 151/151 |
| Server access | Session Manager, without SSH | Used on 24 December |
| Pipeline credentials | Temporary, from the instance role | No access key stored |
| Private database subnets (5.3.1) | No route to the internet gateway | In the resource map, RDS-Pvt-rt has no link to a gateway |
| Security groups (5.3.2) | Only 80 and 443 open to everyone | 80 and 443 open to everyone; 22 open to two single addresses; RDS source not shown |
| S3 gateway endpoint (5.3.3) | Available | Available; associated with the public route table on the afternoon of 24 December, no screenshot of the route |
| Raw data in S3 | New files after each run | The bucket has folders `source=…`; new files after each run not checked |

## Known limitations

- Player data is missing from 17:08 on 18 December to the first collection on 24 December (started 00:05, finished 00:08) and cannot be recovered.
- IGDB and SteamSpy are not collected yet.
- Seven-day growth needs 14 days of data.
- The pipeline still reads its API keys from `.env.prod`. They are not in Parameter Store yet.
- The website header shows the label Development, although it runs on the production server.
- `dump_core_marts` failed on 24 December, most likely because the image uses `pg_dump` 16 while RDS runs PostgreSQL 18.
