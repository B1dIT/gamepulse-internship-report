---
title: "Fix dbt View Ownership"
weight: 2
pre: "<b>5.6.2.</b> "
---

## The problem

After the pipeline started, player collection worked but dbt failed:

```text
must be owner of view <view_name>
```

{{< screenshot src="5-workshop/dbt-error.png" caption="dbt run_results.json read inside the pipeline container: eight models failed with must be owner of view, seven staging views and int_tracked_games" >}}

## The cause

- The database had been restored from a dump, and 11 views belonged to the user `postgres`.
- dbt runs as the user `pipeline` and replaces its views on each run.
- In PostgreSQL only the owner may do that. Read and write permission is not enough.

The number matches the project: 7 staging views, 3 intermediate views and `source_status`. The project's permission script changes the owner of tables but not of views, so it had not corrected them.

## What I did

I found the cause in the pipeline log, listed the 11 views and prepared the command that moves them to `pipeline`. Kiên ran the command on RDS, and I checked the log again afterwards.

## 1. Find the affected views

**Purpose.** Shows exactly what has to change, without changing it.

**Steps.** Run this query on the database.

```sql
SELECT schemaname, viewname, viewowner
FROM pg_views
WHERE schemaname IN ('staging', 'marts')
  AND viewowner <> 'pipeline'
ORDER BY 1, 2;
```

{{< screenshot src="5-workshop/view-owner.png" caption="Query in the pipeline container: PostgreSQL 18.4; 10 views (v) in staging and 1 in marts belong to postgres, the tables (r) belong to pipeline; pipeline may create objects in raw, staging, core, marts and ops; catalog_ro, analytics_ro and admin_svc can read marts.game_summary" >}}

**Expected result.** One row for each view with the wrong owner. GamePulse had 11.

The screenshot uses a query on `pg_class`, grouped by schema, owner and kind, instead of the `pg_views` query above. It gives the same result: 11 views belong to `postgres`, 10 in `staging` and 1 in `marts`.

## 2. Change the owner

**Purpose.** Lets dbt replace the views again.

**Steps.** Run this as the database administrator. It works in one transaction, so either all views change or none do.

```sql
BEGIN;
DO $$
DECLARE v record;
BEGIN
  FOR v IN
    SELECT schemaname, viewname
    FROM pg_views
    WHERE schemaname IN ('staging', 'marts')
      AND viewowner <> 'pipeline'
  LOOP
    EXECUTE format('ALTER VIEW %I.%I OWNER TO pipeline', v.schemaname, v.viewname);
  END LOOP;
END $$;
COMMIT;
```

On Amazon RDS the administrator is not a full superuser. If this reports a permission error, run `GRANT pipeline TO CURRENT_USER;` first.

**Expected result.** The query in step 1 returns no rows.

## 3. Check the next dbt run

**Purpose.** Only a successful run proves that the problem is solved.

**Steps.** Wait for the next scheduled run and read the pipeline log.

{{< screenshot src="5-workshop/pipeline-history.png" caption="Pipeline log, times in UTC (Vietnam time is UTC+7). The first line, ingest_players_hourly at 17:08 UTC on 23 Dec, is 00:08 on 24 Dec in Vietnam. transform_hourly, the flow that runs dbt, failed with errors=8 at 17:20 and 18:20 on 23 Dec and succeeded from 19:20 UTC, which is 02:20 on 24 Dec in Vietnam. The daily steps on 24 Dec from 01:25 to 01:48 UTC succeeded, except dump_core_marts" >}}

**Expected result.** dbt finishes without the error. In GamePulse, dbt runs in the `transform_hourly` flow. It first succeeded at 19:20 UTC on 23 December, which is 02:20 on 24 December in Vietnam.

## How to avoid it

Restore with `pg_restore --no-owner --role=pipeline`, so that every object belongs to `pipeline` from the start. After each restore, check the owner of views as well as tables.

*I tested both SQL blocks on a separate PostgreSQL 16 database that reproduced the same error. They show the method and are not a copy of the command run on production.*
