---
title: "Proposal"
weight: 2
pre: "<b>2.</b> "
---

**GamePulse: a data platform for the PC game market**

*Draft based on the project's documents and Git history as of 22 December 2026.*

## 1. Executive Summary

GamePulse brings PC game prices, player counts and reviews together in one place. It tracks a fixed list of 1,000 Steam games and serves indie developers and market analysts first, and PC players second.

A Python pipeline collects the data, dbt turns it into tested tables in PostgreSQL, and small read-only APIs serve it to a web interface. The team has four members. The target environment is AWS in the Sydney region (`ap-southeast-2`).

The data side works locally from collection to API. The project documents dated 18 December 2026 state that the AWS production deployment had not yet been validated. **TODO:** update the deployment status.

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
| Storage | PostgreSQL, Amazon S3 | Relational data; raw responses and dumps |
| Transformation | dbt | Staging, core and marts tables with tests |
| APIs | Node.js, TypeScript, Express, Kysely | Read-only catalogue and analytics endpoints, plus administration |
| Interface | Vue 3, ECharts | Public pages and charts |
| Entry point | Caddy | HTTPS and routing |

**Planned AWS design.** The application runs in containers on one EC2 instance. PostgreSQL runs on Amazon RDS without public access and accepts connections only from the application's security group. Administrators use Systems Manager instead of opening SSH to the internet. GitHub Actions obtains short-lived credentials from AWS STS instead of storing access keys.

**Key trade-off.** The services share one database in read-only mode. A single pipeline produces all the data, so separate databases would add work without a clear benefit at this size.

## 4. Technical Implementation

### My part: data

- **Pipeline.** Hourly player collection and daily store, review and price collection. Each source has its own rate limit. Requests retry on network errors, HTTP 429 and server errors. Raw responses are only ever added, so later tables can be rebuilt.
- **dbt.** Staging, intermediate, core and marts layers. Price history is rebuilt daily as non-overlapping periods. The marts tables act as a contract with the APIs.
- **analytics-service.** Seven read-only endpoints: health, overview, genre trends, price distribution, top discounts, platforms and source status.
- **Dashboard.** A progress dashboard fed from the project's progress file. **TODO:** confirm whether this section should also cover the web dashboard pages.

### My part: AWS

- **VPC:** public and private subnets, route tables and security groups.
- **Systems Manager:** administration without inbound SSH, and storage for configuration values.
- **STS:** temporary credentials for people and for automated deployment.

The [workshop]({{< relref "/5-workshop" >}}) explains these three topics step by step. **TODO:** add evidence of the work done in the project's AWS account.

### Other members' parts

The catalogue API, the public web interface, the administration tool, containers and CI/CD. **TODO:** confirm the role of each member.

## 5. Timeline

These dates come from the Git history. **TODO:** add the official internship start and end dates.

| Date | Milestone | Status |
|---|---|---|
| 19 Nov 2026 | Architecture document and project skeleton | Done |
| 14 Dec 2026 | Catalogue API, web interface, administration API | Done |
| 15 Dec 2026 | Container setup, CI/CD, first IAM policy | Done |
| 17 Dec 2026 | Pipeline, dbt models, analytics-service | Done |
| 18 Dec 2026 | Data handoff; data work merged into the integration branch | Done |
| 19 Dec 2026 | Workflow added to test GitHub sign-in to AWS | Added; result TODO |
| 21 Dec 2026 | Deployment, logging and scheduling configuration on a feature branch | In progress |
| TODO | AWS production deployment and acceptance checks | TODO |
| TODO | Extensions: IGDB, SteamSpy, Prefect | Not started |

## 6. Budget

The team's rule is to stay within AWS credits. AWS Budgets alerts are planned at 50% and 80%.

| Item | Planned configuration | Monthly cost in Sydney |
|---|---|---|
| Amazon EC2 | 1 instance with 2 GB RAM | TODO |
| Amazon RDS for PostgreSQL | `db.t4g.micro`, single AZ, 20 GB | TODO |
| Amazon S3 | 1 bucket for raw data and dumps | TODO |
| Public IPv4 address | 1 address | TODO |
| CloudWatch | Logs and alarms | TODO |
| **Total** | | **TODO** |

An early project document estimated about USD 32–36 per month for `us-east-1`. That figure was never checked with the AWS Pricing Calculator and does not apply to Sydney. **TODO:** calculate the Sydney cost.

## 7. Risk Assessment

| Risk | Effect | Response |
|---|---|---|
| Player collection stops | The missing hours cannot be recovered | Monitor runs; keep the local scheduler until the AWS one is proven |
| A source API limits or blocks requests | Late or incomplete data | Per-source rate limits, retries, and only one active scheduler |
| A source changes its response format | Failed loads or wrong values | Raw responses are kept; dbt tests check the results |
| Too little history for trend metrics | Growth figures are unavailable at first | Return "insufficient data" until enough days exist |
| Credentials are exposed | Unauthorised access | Temporary credentials, Parameter Store, no secrets in Git |
| The database is reachable from the internet | Data loss or theft | Private subnets and a security group limited to the application |
| Costs exceed the credits | Services must stop | Budget alerts and removal of unused resources |
| PostgreSQL client and server versions differ | The daily dump fails | Match the client version to RDS |

## 8. Expected Outcomes

| Expected outcome | Evidence so far |
|---|---|
| 1,000 games tracked | List fixed; 24 consecutive hours of player data collected locally on 17–18 Dec |
| Reliable, tested data | Local check on 17 Dec: 110 data tests, 109 passed, 1 known warning |
| Price history | 995 of 1,000 games had a current price in the 18 Dec dump |
| Analytics API | 7 endpoints built and checked locally |
| Secure AWS deployment | TODO |
| Trend metrics | Need 7–14 days of continuous data; TODO |

**Longer-term value.** The recorded player history grows more useful over time, and the same structure can take new sources and regions.
