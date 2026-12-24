---
title: "Verification"
weight: 6
pre: "<b>5.6.</b> "
---

## 1. Check internet routes

**Purpose.** Proves that the private subnets have no path to the internet.

**Steps.**

1. Open **VPC**, then **Route tables**, and select each workshop route table.
2. Open the **Routes** tab and look for a route to the internet gateway.

**Expected result.** The public route table has one. The private route tables do not.

## 2. Check open ports

**Purpose.** Proves that SSH and the database are not open to everyone.

**Steps.**

1. Open **Security groups** and select each workshop group.
2. Read the **Inbound rules** tab.

**Expected result.** Ports 80 and 443 for the application. Port 5432 for the database, with the application group as its source.

## 3. Check the instance settings

**Purpose.** Confirms that there is no SSH key and that IMDSv2 is required.

**Steps.**

1. Open **EC2** and select the instance.
2. In the **Details** tab, read the key pair, the **IMDSv2** setting and the IAM role.

{{< screenshot src="5-workshop/07-verification.png" caption="Settings checked in the AWS Console" >}}

**Expected result.** No key pair, IMDSv2 **Required**, and the role `gamepulse-workshop-ec2-role`.

## Checklist

| Check | Expected | Actual |
|---|---|---|
| Public route table | Has a route to the internet gateway | TODO |
| Private route tables | No route to the internet gateway | TODO |
| Application security group | Ports 80 and 443 only | TODO |
| Database security group | Port 5432, from the application group only | TODO |
| SSH key pair | None | TODO |
| IMDSv2 | Required | TODO |
| Systems Manager status (5.4) | `Online` | TODO |
| Instance identity (5.5) | `assumed-role/gamepulse-workshop-ec2-role` | TODO |
| Action outside the role (5.5) | `UnauthorizedOperation` | TODO |

## Troubleshooting: dbt reports `must be owner of view`

This happened on the real GamePulse database on 24 December 2026, after the pipeline was started.

**Symptom.** Collection worked, but dbt failed with:

```text
must be owner of view <view_name>
```

**Cause.** The database had been restored from a dump, and 11 views belonged to the user `postgres`. dbt runs as `pipeline`. In PostgreSQL, only the owner can replace or rename a view, and read or write permission is not enough. The project's permission script changes the owner of tables but not of views, so it does not correct this.

The number matches the project: 7 staging views, 3 intermediate views and `source_status`.

**Find the affected views.** Connect as the database administrator and run:

```sql
SELECT schemaname, viewname, viewowner
FROM pg_views
WHERE schemaname IN ('staging', 'marts')
  AND viewowner <> 'pipeline'
ORDER BY 1, 2;
```

**Fix.** Move them to `pipeline` in one transaction:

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

**Expected result.** The first query returns no rows, and the next dbt run succeeds. On GamePulse, dbt has succeeded since 02:20 on 24 December.

**Prevention.** After each restore, check the owner of views as well as tables. Restoring with `pg_restore --no-owner --role=pipeline` gives every object to `pipeline` from the start.

*The two SQL blocks were tested on a separate PostgreSQL 16 database that reproduced the same error. They show the method and are not a copy of the commands typed in production.*

## Other problems

| Symptom | Likely cause | What to do |
|---|---|---|
| The instance never becomes `Online` | Missing role, or no outbound internet access | Check the instance profile, the default route and the public IP address |
| The **Connect** button for Session Manager is disabled | The agent is not connected yet | Wait a few minutes, then check step 5.4.3 again |
| `Unable to locate credentials` in the session | The instance has no role | Attach the role under **Actions**, **Security**, **Modify IAM role** |
| Website data stops changing | The pipeline is not running or has no API keys | Check that the pipeline container is running and read its log |
| The daily job succeeds but `dump_core_marts` fails | On GamePulse the cause is not confirmed. The pipeline image installs `pg_dump` 16, which cannot dump a PostgreSQL 18 server | Read the log first. If it reports a version mismatch, install the version 18 client |
