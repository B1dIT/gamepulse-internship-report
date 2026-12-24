---
title: "Build and Enable"
weight: 1
pre: "<b>5.6.1.</b> "
---

## The problem

The website had shown data from 18 December, because the server had no pipeline image and the API keys were missing.

The commands below follow the project's Docker files and deployment guide. They show the method and are not a copy of what I typed.

## 1. Check the keys

**Purpose.** Without them the pipeline starts but cannot collect data.

**Steps.** Open a [Session Manager]({{< relref "/5-workshop/4-systems-manager/1-session-manager" >}}) shell and go to the project folder. Count the keys without printing them.

```bash
grep -cE '^(STEAM_API_KEY|ITAD_API_KEY)=.+' .env.prod
```

**Expected result.** `2`.

## 2. Build the image

**Purpose.** The image holds the Python collectors and dbt.

**Steps.** Build it on the server.

```bash
docker build -t ghcr.io/<OWNER>/gamepulse-pipeline:latest \
  -f pipeline/Dockerfile .
```

**Expected result.** The build ends without an error.

## 3. Start the pipeline

**Purpose.** The pipeline is not started by default, so that data collection is always a deliberate choice.

**Steps.** Make sure no other copy of the scheduler is running, then start the service.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d pipeline
```

**Expected result.** The container starts.

## 4. Check the first run

**Purpose.** A running container does not prove that data arrives.

**Steps.** Read the status and the last log lines.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod ps pipeline
docker compose -f docker-compose.prod.yml --env-file .env.prod logs --tail 50 pipeline
```

{{< screenshot src="5-workshop/pipeline-running.png" caption="Pipeline container log, times in UTC (Vietnam time is UTC+7), 24 Dec 2026, 02:08 to 09:08 UTC, which is 09:08 to 16:08 in Vietnam: hourly ingest_players_hourly runs (1,000 loaded) and transform_hourly runs (110 loaded), all success" need="Needed: the pipeline container status or a log of the first player collection, with the time. Hide keys and addresses." >}}

**Expected result.** The status is **Up** and the log shows a player collection.

## What happened on 24 December 2026

| Time (Vietnam) | Event |
|---|---|
| 00:03 | I opened Session Manager, built the image and started the pipeline |
| 00:05 | The first player collection started |
| 00:08 | The first player collection finished |
| 02:20 | dbt succeeded after the [ownership fix]({{< relref "/5-workshop/6-data-pipeline/2-fix-view-ownership" >}}) |
| 08:00 | First daily run |

The daily run gave these results:

| Step | Result | Status |
|---|---|---|
| Store | 1,000 | Success |
| Reviews | 1,010 | Success |
| IsThereAnyDeal | 1,005 | Success |
| dbt | 151/151 | Success |
| `dump_core_marts` | | Failed |

The failed dump does not affect the website. The most likely cause is a version mismatch: the project's image uses `pg_dump` 16 while RDS runs PostgreSQL 18, and `pg_dump` refuses to dump a server newer than itself. This has not been confirmed in the log yet.

Player data from 17:08 on 18 December to the first collection on 24 December (started 00:05, finished 00:08) is missing. Steam gives only the current count, so it cannot be recovered.
