---
title: "Verification"
weight: 6
pre: "<b>5.6.</b> "
---

## 1. Check internet routes

**Purpose.** Proves that the private subnets have no path to the internet.

**Steps.** Count the default routes in each route table.

```bash
aws ec2 describe-route-tables --route-table-ids "$PUBLIC_RT" "$PRIVATE_RT" \
  --query "RouteTables[].[Tags[?Key=='Name']|[0].Value, length(Routes[?DestinationCidrBlock=='0.0.0.0/0'])]" \
  --output table
```

**Expected result.** `1` for the public table and `0` for the private one.

## 2. Check open ports

**Purpose.** Proves that SSH and the database are not open to everyone.

**Steps.** List the inbound ports and source groups.

```bash
aws ec2 describe-security-groups --group-ids "$APP_SG" "$DB_SG" \
  --query 'SecurityGroups[].[GroupName, IpPermissions[].FromPort, IpPermissions[].UserIdGroupPairs[].GroupId]' \
  --output json
```

**Expected result.** Ports 80 and 443 for the application. Port 5432 for the database, with the application group as its source.

## 3. Check the instance settings

**Purpose.** Confirms that there is no SSH key and that IMDSv2 is required.

**Steps.** Show the key name and the metadata setting.

```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[].Instances[].[KeyName, MetadataOptions.HttpTokens]' --output text
```

{{< screenshot src="5-workshop/07-verification.png" caption="Output of the verification commands" >}}

**Expected result.** `None` and `required`.

## Checklist

| Check | Expected | Actual |
|---|---|---|
| Public route table | 1 default route | TODO |
| Private route table | 0 default routes | TODO |
| Application security group | Ports 80 and 443 only | TODO |
| Database security group | Port 5432, from the application group only | TODO |
| SSH key pair | `None` | TODO |
| Instance metadata | `required` | TODO |
| Systems Manager status (5.4) | `Online` | TODO |
| Instance identity (5.5) | `assumed-role/gamepulse-workshop-ec2-role` | TODO |
| Temporary role, read (5.5) | `available` | TODO |
| Temporary role, change (5.5) | `UnauthorizedOperation` | TODO |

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
| `start-session` reports `TargetNotConnected` | The agent is not connected yet | Wait a few minutes, then repeat step 5.4.3 |
| `AccessDenied` on `assume-role` | Your identity lacks `sts:AssumeRole`, or IAM is still updating | Check the permission, wait a minute and retry |
| Website data stops changing | The pipeline is not running or has no API keys | Check that the pipeline container is running and read its log |
