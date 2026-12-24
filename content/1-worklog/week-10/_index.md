---
title: "Week 10 Worklog"
weight: 10
pre: "<b>1.10.</b> "
---

**Period:** 19 December 2026 – 25 December 2026

### Week 10 objectives:

- Start the pipeline on AWS so the website receives new data again
- Get the scheduled dbt runs to succeed on Amazon RDS
- Finish the VPC, Systems Manager and STS work
- Build the internship report website

### Tasks for the week:

| No. | Task | Start date | End date | Reference |
|---|---|---|---|---|
| 1 | Found out why the website data had been frozen since 18 December: the server had no pipeline image and the API keys were missing | 23/12/2026 | 23/12/2026 | [Workshop 5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) |
| 2 | Opened a shell on the EC2 instance with Session Manager, built the image and started the pipeline (00:03, Vietnam time) | 23/12/2026 | 24/12/2026 | [Workshop 5.4.1]({{< relref "/5-workshop/4-systems-manager/1-session-manager" >}}) |
| 3 | Checked that the pipeline uses temporary credentials from the instance role through AWS STS | 24/12/2026 | 24/12/2026 | [Workshop 5.5.2]({{< relref "/5-workshop/5-sts/2-verify-role" >}}) |
| 4 | Found the cause of the dbt error `must be owner of view` and prepared the fix for 11 views; Kien ran the command on RDS and I checked the logs afterwards | 24/12/2026 | 24/12/2026 | [Workshop 5.6.2]({{< relref "/5-workshop/6-data-pipeline/2-fix-view-ownership" >}}) |
| 5 | Checked the first daily run on AWS (08:00) | 24/12/2026 | 24/12/2026 | [Workshop 5.7]({{< relref "/5-workshop/7-verification" >}}) |
| 6 | Reviewed the subnets, route tables and security groups; attached an S3 gateway endpoint to the public route table | 24/12/2026 | 24/12/2026 | [Workshop 5.3]({{< relref "/5-workshop/3-vpc" >}}) |
| 7 | Built the report website with Hugo; selected screenshots and masked sensitive details | 24/12/2026 | 24/12/2026 | [Hugo](https://gohugo.io/documentation/) |

### Week 10 results:

- Player collection resumed on 24 December: the first run started at 00:05 and finished at 00:08.
- dbt has run successfully since 02:20 on 24 December.
- The first daily run at 08:00 on 24 December collected everything: store 1,000, reviews 1,010, IsThereAnyDeal 1,005, dbt 151/151.
- The pipeline calls AWS with temporary credentials from the instance role. No access key is stored for it.

### Open issues:

- The last step of the daily run, `dump_core_marts`, failed. The likely cause is that the image ships `pg_dump` 16 while RDS runs PostgreSQL 18. The website is not affected.
- Player data is missing from 17:08 on 18 December to the first collection on 24 December (started at 00:05, finished at 00:08) and cannot be recovered.
