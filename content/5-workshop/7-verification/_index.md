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

**Expected result.** `200 0`: the page loads and the HTTPS certificate is valid.

## 2. Check that data is fresh

**Purpose.** A website can load normally and still show old data, as it did from 18 to 24 December.

**Steps.**

1. Open the **Data Sources** page of GamePulse.
2. Compare the last update time of each source with the schedule.

{{< screenshot src="5-workshop/07-verification.png" caption="System checked after the pipeline was started" need="Needed: the Data Sources page of GamePulse, showing the last update time of each source." >}}

**Expected result.** Player data is about an hour old or newer. Prices and reviews are from the last 08:00 run. IGDB and SteamSpy have no data yet.

## Checklist

| Check | Expected | Actual |
|---|---|---|
| Player counts | Every hour | Running since 00:05 on 24 December |
| Daily run, 08:00 on 24 December | All steps succeed | Store, reviews, IsThereAnyDeal and dbt succeeded; dump failed |
| dbt | No ownership error | 151/151 |
| Server access | Session Manager, without SSH | Used on 24 December |
| Pipeline credentials | Temporary, from the instance role | No access key stored |
| Private database subnets (5.3.1) | No route to the internet gateway | TODO |
| Security groups (5.3.2) | Only 80 and 443 open to everyone | TODO |
| S3 gateway endpoint (5.3.3) | Available | TODO |
| Raw data in S3 | New files after each run | TODO |

## Known limitations

- Player data is missing from 17:08 on 18 December to 00:05 on 24 December and cannot be recovered.
- IGDB and SteamSpy are not collected yet.
- Seven-day growth needs 14 days of data.
- The pipeline still reads keys from `.env.prod`.
- `dump_core_marts` failed on 24 December.
