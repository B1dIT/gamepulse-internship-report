---
title: "Clean up"
weight: 7
pre: "<b>5.7.</b> "
---

Delete the resources in this order, because later items depend on earlier ones.

## 1. Instance and parameter

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws ssm delete-parameter --name /gamepulse/workshop/demo
```

## 2. Network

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

## 3. IAM roles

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

## 4. Confirm

```bash
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=$PROJECT-vpc" --query 'length(Vpcs)'
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=$PROJECT-app" \
            "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'length(Reservations)'
aws iam list-roles --query "length(Roles[?starts_with(RoleName, '$PROJECT')])"

rm -f ec2-trust.json viewer-policy.json ~/gamepulse-workshop.vars
```

All three counts should be `0`. If a deletion fails with `DependencyViolation`, wait a minute and run it again. Run the last line only when everything is gone, because it deletes the saved resource IDs.

{{< screenshot src="5-workshop/08-clean-up.png" caption="No workshop resources left" >}}
