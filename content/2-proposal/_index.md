---
title: "Proposal"
weight: 2
pre: "<b>2.</b> "
---

**GamePulse: a data platform for the PC game market**

*Based on the project's documents, its Git history and the AWS deployment as of 24 December 2026.*

## 1. Executive Summary

GamePulse brings PC game prices, player counts and reviews together in one place. It tracks a fixed list of 1,000 Steam games and serves indie developers and market analysts first, and PC players second.

A Python pipeline collects the data, dbt turns it into tested tables in PostgreSQL, and small read-only APIs serve it to a web interface. The team has four members. It runs on AWS in the Sydney region (`ap-southeast-2`).

The data pipeline has run on AWS since 24 December 2026. Player counts arrive every hour, and prices and reviews arrive daily at 08:00 Vietnam time. Some limits remain, including a gap in the player data; they are listed in section 7.

## 2. Problem Statement

**The problem.** The data needed to understand a PC game's market position is spread across services with different formats, limits and identifiers. Steam reports only the current player count, so any history that is not recorded is lost. Price history sits in a different service from reviews and players.

**What GamePulse does.**

- Records player counts every hour and builds the history itself.
- Matches games across sources using the Steam application ID.
- Keeps price history as periods, so a past price or a lowest price can be looked up.
- Labels each metric as provided, derived or estimated, and returns "insufficient data" instead of guessing.

**Scope.** 1,000 Steam games, US prices in USD. IGDB metadata and SteamSpy estimates are planned extensions and are not collected yet.

## 3. Solution Architecture

{{< mermaid >}}
graph TB
  SRC[Steam and IsThereAnyDeal APIs] --> PIPE[Python pipeline]
  PIPE --> RAW[Raw storage]
  RAW --> DB[(PostgreSQL)]
  DBT[dbt models and tests] --> DB
  DB --> CAT[catalog-service]
  DB --> ANA[analytics-service]
  DB --> ADM[admin-service]
  CAT --> GW[Caddy gateway]
  ANA --> GW
  ADM --> GW
  GW --> WEB[Web interface]
{{< /mermaid >}}

| Layer | Technology | Role |
|---|---|---|
| Collection | Python, httpx, APScheduler | Calls the source APIs on a schedule |
| Storage | Amazon RDS for PostgreSQL 18; Amazon S3 in the design | Relational data; raw responses and dumps |
| Transformation | dbt | Staging, core and marts tables with tests |
| APIs | Node.js, TypeScript, Express, Kysely | Read-only catalogue and analytics endpoints, plus administration |
| Interface | Vue 3, ECharts | Public pages and charts |
| Entry point | Caddy | HTTPS and routing |

**On AWS.** Everything runs in the Sydney region:

{{< screenshot src="2-proposal/architecture.png" caption="GamePulse architecture in AWS Cloud, Asia Pacific (Sydney). Users reach an EC2 t3.small in a public subnet through an internet gateway (HTTPS 443, HTTP 80 redirect), with DuckDNS for DNS. The instance runs Docker Compose, the Caddy gateway, the Catalog, Analytics and Admin APIs and an optional Python pipeline. RDS PostgreSQL db.t4g.micro, Single-AZ, sits in a private subnet and is reached on TCP 5432. GitHub Actions pushes images to GitHub Container Registry and deploys over SSH on port 22; the instance pulls the images. Outside the VPC: IAM roles (instance role), STS, Systems Manager over HTTPS 443, S3 for raw data, CSV snapshots and query results, Athena with the Glue Data Catalog, CloudWatch alarms sent through SNS, and AWS Budgets" >}}

- **EC2 `t3.small`** runs the application containers with Docker Compose. It sits in the default VPC (`172.31.0.0/16`), which the team used instead of creating a new one. I built the pipeline image on this instance.
- **RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ** holds the data. It is set to **Publicly accessible: No**. Its security group has one inbound rule, PostgreSQL on port 5432; the screenshot does not show the source.
- **Caddy** serves the website over HTTPS under a DuckDNS domain name.
- **No NAT gateway** is used, because only the EC2 instance needs to call the internet.
- **Session Manager** gives administrators a shell without an SSH key.
- **AWS STS** supplies the temporary credentials of the instance role, so the pipeline has no AWS access key.
- **Also in the team's architecture:** an S3 gateway endpoint, Amazon Athena with the AWS Glue Data Catalog over the files in S3, Amazon CloudWatch alarms sent through Amazon SNS, and AWS Budgets.

Production is configured to store raw responses in Amazon S3 (`RAW_STORAGE=s3`). The screenshot shows `source=…` folders in the bucket.

{{< screenshot src="2-proposal/s3-raw-data.png" caption="Folders source=itad/, source=steam_reviews/, source=steam_store/ and source=steam_web_api/ in the S3 bucket" need="Needed: the raw data folder in the S3 bucket, showing files and upload times. Hide the bucket name and account ID." >}}

**Key trade-off.** The services share one database in read-only mode. A single pipeline produces all the data, so separate databases would add work without a clear benefit at this size.

## 4. Technical Implementation

### My part: data

- **Pipeline.** Hourly player collection and daily store, review and price collection. Each source has its own rate limit. Requests retry on network errors, HTTP 429 and server errors. Raw responses are only ever added, so later tables can be rebuilt.
- **dbt.** Staging, intermediate, core and marts layers, with 11 marts tables. Price history is rebuilt daily as non-overlapping periods. The marts tables act as a contract with the APIs.
- **analytics-service.** Seven read-only endpoints: health, overview, genre trends, price distribution, top discounts, platforms and source status.
- **Website pages.** Kiên built the Home, Analytics and Data Sources pages. These pages show data from analytics-service and the marts tables I built.

### My part: AWS

- **VPC:** GamePulse uses the default VPC (`172.31.0.0/16`); the team did not create a new one. I checked its subnets, route tables and security groups, and on the afternoon of 24 December 2026 I associated the S3 gateway endpoint with the public route table. [Workshop 5.3]({{< relref "/5-workshop/3-vpc" >}}) has the screenshots.
- **Systems Manager:** on 24 December 2026 I opened a Session Manager shell on the EC2 instance, built the pipeline image and started the pipeline.
- **STS:** the pipeline uses temporary credentials from the instance role. No AWS access key is stored for it.
- **Database permissions:** dbt first failed with `must be owner of view`, because 11 restored views belonged to `postgres`. I found the cause and prepared the command that moves them to `pipeline`; Kiên ran it on RDS. dbt has succeeded since 02:20 the same day, Vietnam time (19:20 UTC on 23 December).

The pipeline reads its API keys from the `.env.prod` file on the server. Parameter Store so far holds only `AWS_REGION` and `SECRET_TEST`; the API keys are not stored there yet.

The [workshop]({{< relref "/5-workshop" >}}) explains these topics step by step.

### Who does what on AWS

| Member | AWS services |
|---|---|
| Hưng (me) | VPC, STS, Systems Manager |
| Kiên (team lead) | EC2, RDS, IAM |
| Linh | CloudWatch, SNS, S3 Lifecycle |
| Gia | Glue, Athena, Budgets |

## 5. Timeline

The internship runs from 17 October 2026 to 1 January 2027. The dates up to 21 December come from the Git history; 24 December comes from my work on AWS. The results of the sign-in test, HTTPS, Athena and the production checks come from [the team lead's report](https://kaymeo.github.io/GamePulse-FCAJ-Report/5-workshop/5.7-verification/).

| Date | Milestone | Status |
|---|---|---|
| 19 Nov 2026 | Architecture document and project skeleton | Done |
| 14 Dec 2026 | Catalogue API, web interface, administration API | Done |
| 15 Dec 2026 | Container setup, CI/CD, first IAM policy | Done |
| 17 Dec 2026 | Pipeline, dbt models, analytics-service | Done |
| 18 Dec 2026 | Data handoff; data work merged into the integration branch | Done |
| 19 Dec 2026 | Workflow added to test GitHub sign-in to AWS | Passed: GitHub received temporary AWS credentials. The main deployment still uses SSH |
| 21 Dec 2026 | HTTPS enabled with Caddy and Let's Encrypt; Athena queried a snapshot of 1,000 games in S3 | Done; the snapshot was exported by hand |
| 21 Dec 2026 | Production checks: website, Catalog API, Analytics API, database connection | Passed |
| 21 Dec 2026 | Deployment, logging and scheduling configuration | On a feature branch, not merged as of 24 Dec |
| 24 Dec 2026 | Pipeline started on EC2; dbt succeeds on RDS; first daily run on AWS | Done, except the dump step |
| Not scheduled | Extensions: IGDB, SteamSpy, Prefect | Not started |

## 6. Budget

The team works within about USD 200 of AWS credits. AWS Budgets sends notifications, but it does not stop spending by itself.

**This is an estimate, not a bill.** The quantities come from the estimate the team made in AWS Pricing Calculator on 19 December 2026, published in [the team lead's report](https://kaymeo.github.io/GamePulse-FCAJ-Report/2-proposal/). I checked the unit prices below against the public AWS price list for Sydney on 24 December 2026. A month is counted as 730 hours, before credits and tax.

| Item | Quantity | Unit price (USD) | Per month (USD) |
|---|---|---|---|
| EC2 `t3.small`, Linux | 730 hours | 0.0264 / hour | 19.27 |
| EC2 disk (gp3) | 30 GB | 0.096 / GB | 2.88 |
| RDS PostgreSQL `db.t4g.micro`, Single-AZ | 730 hours | 0.025 / hour | 18.25 |
| RDS storage (gp3) | 20 GB | 0.138 / GB | 2.76 |
| Public IPv4 address | 1 address, 730 hours | 0.005 / hour | 3.65 |
| Data transfer | Team estimate | | 1.14 |
| Amazon S3 | 5 GB and 11,000 requests | 0.025 / GB, plus requests | 0.13 |
| **Total** | | | **48.09** |

The rows add up to 48.08 because each one is rounded; 48.09 is the calculator's own total.

- **The servers cost the most.** EC2 and RDS, with their disks, make up about 90% of the total.
- **Credits cover about four months** at this rate (200 ÷ 48.09).
- **Not included:** CloudWatch, Athena queries, the Glue Data Catalog, backups and tax.

No real invoice is available yet, so these figures have not been compared with actual spending.

## 7. Risk Assessment

| Risk | Effect | Response |
|---|---|---|
| Player collection stops | The missing hours cannot be recovered | This already happened once, see below. Monitor runs and alert when data stops |
| A source API limits or blocks requests | Late or incomplete data | Per-source rate limits, retries, and only one active scheduler |
| A source changes its response format | Failed loads or wrong values | Raw responses are kept; dbt tests check the results |
| Too little history for trend metrics | Growth figures are unavailable at first | Return "insufficient data" until enough days exist |
| Credentials are exposed | Unauthorised access | Temporary credentials, no secrets in Git; moving the API keys to Parameter Store is a planned improvement |
| The database is reachable from the internet | Data loss or theft | Private subnets, Publicly accessible set to No, and a security group that limits port 5432 |
| Costs exceed the credits | Services must stop | Budget alerts and removal of unused resources |
| The only server or database instance fails | The website stops | Backups and a written recovery procedure; more instances or Multi-AZ if the budget allows |
| PostgreSQL client and server versions differ | The daily dump fails | Match the client version to RDS |
| Restored objects belong to the wrong database user | dbt cannot replace its views | Check the owner of both tables and views after every restore |

### Known limitations

- **Missing player data.** There is no player data from 17:08 on 18 December to the first collection on 24 December 2026, which started at 00:05 and finished at 00:08 (Vietnam time). Steam reports only the current count, so this gap cannot be filled.
- **Sources not collected yet.** IGDB and SteamSpy have no data.
- **Seven-day growth needs 14 days of data.** Counting from the restart on 24 December, 14 unbroken days end on 7 January 2027, after the internship. The formula checks only the time since the first snapshot, so a figure may appear from 31 December. It would then compare against a week that is mostly missing and should not be relied on.
- **API keys sit in a file.** The pipeline reads them from `.env.prod` on the server. They are not in Parameter Store yet.
- **Wrong environment label.** The website header shows Development, although the site runs on the production server.
- **Deployment still uses SSH.** The GitHub sign-in to AWS was tested in a separate workflow and is not part of the main deployment yet.
- **Athena reads a snapshot.** The data was exported by hand, so it does not update by itself.
- **The daily dump fails.** On 24 December the last step, `dump_core_marts`, failed. The most likely cause is that the pipeline image uses `pg_dump` 16 while RDS runs PostgreSQL 18; this has not been confirmed in the log yet. The website is not affected.
- **The budget is an estimate.** It has not been checked against a real bill.

## 8. Expected Outcomes

| Expected outcome | Evidence so far |
|---|---|
| 1,000 games tracked | Hourly player counts on AWS since 24 Dec; the first run started at 00:05 and finished at 00:08 |
| Reliable, tested data | First daily run on AWS, 24 Dec: dbt 151/151 successful |
| Price history | 995 of 1,000 games had a current price in the 18 Dec dump |
| Analytics API | 7 endpoints built and checked locally; the health check on AWS passed |
| Secure AWS deployment | Session Manager access and temporary credentials are in use; RDS is not publicly accessible; the S3 gateway endpoint is Available |
| Trend metrics | Not available yet: 14 days of data are needed |

**Longer-term value.** The recorded player history grows more useful over time, and the same structure can take new sources and regions.
