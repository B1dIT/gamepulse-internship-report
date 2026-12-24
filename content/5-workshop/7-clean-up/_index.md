---
title: "Clean up"
weight: 7
pre: "<b>5.7.</b> "
---

Delete the resources in this order. Each step removes something the next one depends on.

{{% notice warning %}}
Delete only what this workshop created. Do not run these steps against the real GamePulse system: its player history cannot be collected again.
{{% /notice %}}

## 1. Check the target

**Purpose.** Avoids deleting the wrong resources.

**Steps.** Close any open session, then print the names behind the saved IDs.

```bash
echo "Project: $PROJECT"
aws ec2 describe-vpcs --vpc-ids "$VPC_ID" \
  --query "Vpcs[].Tags[?Key=='Name'].Value" --output text
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[].Instances[].Tags[?Key=='Name'].Value" --output text
```

**Expected result.** `gamepulse-workshop`, `gamepulse-workshop-vpc` and `gamepulse-workshop-app`. Stop here if any name is different.

## 2. Delete the instance and the parameter

**Purpose.** The instance uses the network and the role, so it goes first. This also ends its charges.

**Steps.** Terminate the instance and wait for it to finish.

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws ssm delete-parameter --name /gamepulse/workshop/demo
```

**Expected result.** The wait command returns without an error.

## 3. Delete the network

**Purpose.** Nothing uses it any more.

**Steps.** Delete the database group before the application group it refers to. Then delete the subnets, route tables, internet gateway and VPC.

```bash
aws ec2 delete-security-group --group-id "$DB_SG"
aws ec2 delete-security-group --group-id "$APP_SG"

for SUBNET in "$PUBLIC_SUBNET" "$PRIVATE_SUBNET_A" "$PRIVATE_SUBNET_B"; do
  aws ec2 delete-subnet --subnet-id "$SUBNET"
done
aws ec2 delete-route-table --route-table-id "$PUBLIC_RT"
aws ec2 delete-route-table --route-table-id "$PRIVATE_RT"

aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"
aws ec2 delete-vpc --vpc-id "$VPC_ID"
```

**Expected result.** No error. If you see `DependencyViolation`, wait a minute and run the failed command again.

## 4. Delete the IAM roles

**Purpose.** Removes permissions that are no longer needed.

**Steps.** Detach the policies, then delete the profile and both roles.

```bash
aws iam remove-role-from-instance-profile \
  --instance-profile-name "$PROJECT-ec2-profile" --role-name "$PROJECT-ec2-role"
aws iam delete-instance-profile --instance-profile-name "$PROJECT-ec2-profile"
aws iam detach-role-policy --role-name "$PROJECT-ec2-role" \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name "$PROJECT-ec2-role"

aws iam delete-role-policy --role-name "$PROJECT-viewer" --policy-name network-read-only
aws iam delete-role --role-name "$PROJECT-viewer"
```

**Expected result.** No error.

## 5. Confirm

**Purpose.** Makes sure nothing is left that could be charged.

**Steps.** Count the remaining resources. Run the last line only when all counts are `0`, because it deletes the saved IDs.

```bash
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=$PROJECT-vpc" --query 'length(Vpcs)'
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=$PROJECT-app" \
            "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'length(Reservations)'
aws iam list-roles --query "length(Roles[?starts_with(RoleName, '$PROJECT')])"

rm -f ec2-trust.json viewer-policy.json ~/gamepulse-workshop.vars
```

{{< screenshot src="5-workshop/08-clean-up.png" caption="No workshop resources left" >}}

**Expected result.** All three counts are `0`.

## If the real system is ever retired

This is a plan and has not been carried out:

1. Stop the pipeline so nothing writes to the database.
2. Take a final RDS snapshot and a dump, and test that the dump can be restored.
3. Delete the EC2 instance and its disk, and release its fixed IP address if it has one.
4. Delete the RDS database, then its subnet group and the security groups.
5. Delete the parameters and IAM roles, and revoke the API keys.
6. Check the bill the next day.
