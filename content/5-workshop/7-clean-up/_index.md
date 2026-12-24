---
title: "Clean up"
weight: 7
pre: "<b>5.7.</b> "
---

Delete the resources in this order. Each step removes something the next one depends on. I have not carried out this clean-up yet; the page gives the steps only.

{{% notice warning %}}
Delete only resources with `gamepulse-workshop` in the name. Do not run these steps against the real GamePulse system: its player history cannot be collected again.
{{% /notice %}}

## 1. Terminate the instance

**Purpose.** The instance uses the network and the role, so it goes first. This also ends its charges.

**Steps.**

1. Close any open session.
2. In **EC2**, select `gamepulse-workshop-app` and check the name again.
3. Choose **Instance state**, then **Terminate instance**.

**Expected result.** The state becomes **Terminated**. Wait for it before the next step.

## 2. Delete the parameter

**Purpose.** Removes the demo value.

**Steps.** In **Parameter Store**, delete `/gamepulse/workshop/demo`.

**Expected result.** The parameter is no longer listed.

## 3. Delete the security groups

**Purpose.** The database group refers to the application group, so it goes first.

**Steps.**

1. Delete `gamepulse-workshop-db`.
2. Delete `gamepulse-workshop-app`.

**Expected result.** Neither group is listed. If a deletion is refused, check that the instance is fully terminated.

## 4. Delete the VPC

**Purpose.** Nothing uses the network any more.

**Steps.**

1. In **VPC**, select `gamepulse-workshop-vpc` and choose **Delete VPC**.
2. Read the list of items that will be deleted with it, then confirm.

**Expected result.** The VPC, its subnets, route tables and internet gateway are gone.

## 5. Delete the role

**Purpose.** Removes permissions that are no longer needed.

**Steps.** In **IAM**, delete the role `gamepulse-workshop-ec2-role`.

**Expected result.** The role is no longer listed.

## 6. Confirm

**Purpose.** Makes sure nothing is left that could be charged.

**Steps.**

1. In **EC2**, check instances, volumes and Elastic IP addresses in the Sydney region.
2. The next day, check the cost in **Billing and Cost Management**.

**Expected result.** No workshop resource is left and no new charge appears.

## If the real system is ever retired

This is a plan and has not been carried out:

1. Stop the pipeline so nothing writes to the database.
2. Take a final RDS snapshot and a dump, and test that the dump can be restored.
3. Delete the EC2 instance and its disk, and release its fixed IP address if it has one.
4. Delete the RDS database, then its subnet group and the security groups.
5. Delete the parameters and IAM roles, and revoke the API keys.
6. Check the bill the next day.
