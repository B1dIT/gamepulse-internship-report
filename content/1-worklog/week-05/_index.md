---
title: "Week 5 Worklog"
weight: 5
pre: "<b>1.5.</b> "
---

**Period:** 14 November 2026 – 20 November 2026

### Week 5 objectives:

- Agree on the scope and target users of GamePulse
- Choose the data sources and check the limits of each one
- Design the architecture, database and data flow before writing code
- Set up a shared structure for the repository

### Tasks for the week:

| No. | Task | Start date | End date | Reference |
|---|---|---|---|---|
| 1 | Defined the problem, users, use cases and first-release scope: 1,000 Steam games | 18/11/2026 | 18/11/2026 | Project planning documents |
| 2 | Compared Steam, IsThereAnyDeal, IGDB, SteamSpy and RAWG; recorded rate limits and terms of use | 18/11/2026 | 18/11/2026 | Documentation of each API |
| 3 | Studied AWS credits and the cost of EC2 and RDS; set the rule that nothing may cost more than the credits | 18/11/2026 | 19/11/2026 | [AWS Free Tier](https://aws.amazon.com/free/) |
| 4 | Designed the architecture and database schema, including SCD Type 2 price history and a separate database user for each service | 18/11/2026 | 18/11/2026 | Project planning documents |
| 5 | Designed the pipeline, metric catalogue, 11 marts tables and development roadmap | 19/11/2026 | 19/11/2026 | Project planning documents |
| 6 | Created the repository skeleton: schema scripts, permissions, metric catalogue, and folders for the pipeline, dbt and services | 19/11/2026 | 19/11/2026 | `25465ff` |

*The date of task 6 comes from the Git commit; the others come from the project decision log.*

### Week 5 results:

- Scope, data sources and team responsibilities were agreed before coding started.
- Every metric is classified as provided by a source, calculated by us, or estimated.
- The repository has a consistent structure, architecture documents and database scripts for the whole team.
