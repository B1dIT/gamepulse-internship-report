---
title: "Week 9 Worklog"
weight: 9
pre: "<b>1.9.</b> "
---

**Period:** 12 December 2026 – 18 December 2026

### Week 9 objectives:

- Test the source APIs and start hourly player collection
- Complete daily collection and the core dbt models
- Build the marts tables and analytics-service
- Hand the data over for deployment

### Tasks for the week:

| No. | Task | Start date | End date | Reference |
|---|---|---|---|---|
| 1 | Wrote the data plan and the local setup guide | 17/12/2026 | 17/12/2026 | `656042b`, `f5aa2da` |
| 2 | Built the pipeline base: configuration, HTTP client with rate limiting and retries, raw storage, loader and run tracker | 17/12/2026 | 17/12/2026 | `b1e954d` |
| 3 | Tested every source API with 5 games and saved the responses as test fixtures | 17/12/2026 | 17/12/2026 | `52a2b85` |
| 4 | Fixed the list of 1,000 tracked games; added the hourly player collector and the scheduler | 17/12/2026 | 17/12/2026 | `3ea64bc`, `05f6a23` |
| 5 | Added the daily store, review and price collectors | 17/12/2026 | 17/12/2026 | `06eb450` |
| 6 | Built the dbt staging, intermediate and core models, then 11 marts tables with data tests | 17/12/2026 | 17/12/2026 | `44b9020`, `53b5de4` |
| 7 | Built analytics-service with 7 read-only endpoints | 17/12/2026 | 17/12/2026 | `7a17213` |
| 8 | Ran an end-to-end check, then fixed two price rules it exposed | 17/12/2026 | 17/12/2026 | `1bea249`, `dde82d3`, `517dacb` |
| 9 | Added a progress dashboard and the script that feeds it | 17/12/2026 | 17/12/2026 | `fafa08b` |
| 10 | Recorded the first scheduled daily run and fixed the missing dump setting | 18/12/2026 | 18/12/2026 | `2795314`, `f71d9d1` |
| 11 | Prepared the data handoff: a verified database dump, restore steps and API quota figures | 18/12/2026 | 18/12/2026 | `2591054` |

*Dates and references come from my Git commits.*

### Week 9 results:

- 1,000 games tracked, with 24 consecutive hours of player data collected locally.
- 11 marts tables built. The check on 17 December ran 110 data tests: 109 passed and 1 gave a known warning.
- analytics-service answers on 7 read-only endpoints.
- The database dump was restored successfully in a test before handoff.
