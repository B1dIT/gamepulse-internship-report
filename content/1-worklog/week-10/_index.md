---
title: "Week 10 Worklog"
weight: 10
pre: "<b>1.10.</b> "
---

**Period:** 19 December 2026 – 25 December 2026

### Week 10 objectives:

- Start the pipeline on AWS so the website receives new data again
- Get the scheduled dbt runs to succeed on Amazon RDS

### Tasks for the week:

| No. | Task | Start date | End date | Reference |
|---|---|---|---|---|
| 1 | Opened a shell on the EC2 instance with Session Manager, built the pipeline image and started the pipeline (00:03, Vietnam time) | 24/12/2026 | 24/12/2026 | [Workshop 5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) |
| 2 | Fixed the dbt error `must be owner of view` by moving 11 restored views from `postgres` to `pipeline` | 24/12/2026 | 24/12/2026 | [Workshop 5.6.2]({{< relref "/5-workshop/6-data-pipeline/2-fix-view-ownership" >}}) |
| 3 | Checked the first daily run on AWS (08:00) | 24/12/2026 | 24/12/2026 | [Workshop 5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) |
| 4 | TODO: other work this week | TODO | TODO | TODO |

### Week 10 results:

- Player collection resumed on 24 December: the first run started at 00:05 and finished at 00:08. The data had been frozen since 18 December because the pipeline image and the API keys were missing.
- dbt has run successfully since 02:20 on 24 December.
- First daily run at 08:00 on 24 December, all successful: store 1,000, reviews 1,010, IsThereAnyDeal 1,005, dbt 151/151.
- The last step of that run, `dump_core_marts`, failed. The cause is still unknown and the website is not affected.
- The pipeline calls AWS with temporary credentials from the instance role. No access key is stored for it.
- Player data between 17:08 on 18 December and the first collection on 24 December (started 00:05, finished 00:08) is missing and cannot be recovered.
