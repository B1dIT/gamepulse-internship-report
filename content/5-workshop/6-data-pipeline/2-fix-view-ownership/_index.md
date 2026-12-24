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

## The cause

- The database had been restored from a dump, and 11 views belonged to the user `postgres`.
- dbt runs as the user `pipeline` and replaces its views on each run.
- In PostgreSQL only the owner may do that. Read and write permission is not enough.

The number matches the project: 7 staging views, 3 intermediate views and `source_status`. The project's permission script changes the owner of tables but not of views, so it had not corrected them.

## What I did

I found the cause in the pipeline log, listed the 11 views, moved them to `pipeline` and checked the log again.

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

**Expected result.** One row for each view with the wrong owner. GamePulse had 11.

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

{{< screenshot src="5-workshop/dbt-success.png" caption="dbt result in the pipeline log" need="Needed: the pipeline log with a successful dbt run and its time. Hide the RDS endpoint." >}}

**Expected result.** dbt finishes without the error. On GamePulse it has succeeded since 02:20 on 24 December.

## How to avoid it

Restore with `pg_restore --no-owner --role=pipeline`, so that every object belongs to `pipeline` from the start. After each restore, check the owner of views as well as tables.

*I tested both SQL blocks on a separate PostgreSQL 16 database that reproduced the same error. They show the method and are not a copy of the command run on production.*
