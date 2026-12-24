---
title: "Week 11 Worklog"
weight: 11
pre: "<b>1.11.</b> "
---

**Period:** 26 December 2026 – 1 January 2027

*This page is a plan written on 24 December 2026. The results below are targets, not work already done.*

### Week 11 objectives:

- Monitor the pipeline and keep it stable on AWS
- Resolve the open issues in the data part
- Finish and submit the internship report

### Planned tasks:

| No. | Task | Planned period | Status |
|---|---|---|---|
| 1 | Check the pipeline logs and the Data Sources page every day | 26/12/2026 – 01/01/2027 | Planned |
| 2 | Fix the `dump_core_marts` step by using a `pg_dump` version that matches PostgreSQL on RDS | 26/12/2026 – 28/12/2026 | Planned |
| 3 | Store the API keys in Parameter Store as SecureString and check that EC2 can read them | 26/12/2026 – 28/12/2026 | Planned |
| 4 | Check the 7-day review metric once enough data is available | 31/12/2026 | Planned |
| 5 | Finish the report, self-assessment and feedback | 26/12/2026 – 31/12/2026 | Planned |
| 6 | Hand the data part over to the team | 31/12/2026 – 01/01/2027 | Planned |

### Expected results:

- Player counts arrive every hour with no new gap, and the daily run at 08:00 succeeds.
- `dump_core_marts` succeeds, and the dump can be restored on another database.
- The API keys are stored in Parameter Store as SecureString, and the EC2 instance role can read them.
- The 7-day review metric shows a value, or the reason it is not available yet is recorded.
- The report is complete in English and Vietnamese and is submitted on time.
- The team receives the data part with its run guide, known limitations and open issues.
