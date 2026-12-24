---
title: "Cleanup"
weight: 8
pre: "<b>5.8.</b> "
---

{{% notice warning %}}
**This has not been carried out.** GamePulse is still running, and this page is only a guide for when the team retires it. Player history cannot be collected again, so the whole team must agree first.
{{% /notice %}}

## 1. Stop the pipeline

**Purpose.** Nothing may write to the database while it is being backed up.

**Steps.** Stop the pipeline service with Docker Compose.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod stop pipeline
```

**Expected result.** The pipeline container is stopped.

## 2. Back up the data

**Purpose.** This is the last chance to keep the player history.

**Steps.**

1. Create a final snapshot of the RDS database.
2. Export a dump with a client of the same PostgreSQL version.
3. Restore the dump on another database to prove that it works.

**Expected result.** The restored copy has the same number of rows as the original.

## 3. Delete the server

**Purpose.** It depends on the network and the role, so it goes before them.

**Steps.**

1. Terminate the EC2 instance.
2. Delete any disk that is left.
3. Release the Elastic IP address, if there is one.
4. Remove the DuckDNS record.

**Expected result.** No instance, disk or address is left.

## 4. Delete the database

**Purpose.** It uses the private subnets and its security group.

**Steps.**

1. Delete the RDS database and keep the final snapshot.
2. Delete the subnet group.

**Expected result.** Only the snapshot is left. It is charged until it is deleted.

## 5. Delete the added network resources

**Purpose.** Nothing uses them any more. The VPC is the account's default VPC, so it stays.

**Steps.**

1. Delete the S3 gateway endpoint.
2. Delete the RDS security group, then the EC2 one it refers to.
3. Do not delete the default VPC or anything that came with it. Delete only what the team added.

**Expected result.** The resources the team added are gone, and the default VPC is still there.

## 6. Remove access

**Purpose.** Old permissions and keys are a risk.

**Steps.**

1. Delete the project parameters.
2. Delete the instance role and the other project roles.
3. Revoke the Steam and IsThereAnyDeal keys.

**Expected result.** The old keys no longer work.

## 7. Check storage and cost

**Purpose.** S3, logs and snapshots stay until they are deleted.

**Steps.**

1. Decide whether to keep or delete the S3 bucket and the log groups.
2. Check the bill the next day and again at the end of the month.

**Expected result.** No unexpected charge appears.
