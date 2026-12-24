---
title: "Dọn dẹp"
weight: 7
pre: "<b>5.7.</b> "
---

Xoá tài nguyên theo đúng thứ tự này, vì các bước sau phụ thuộc bước trước.

## 1. Máy chủ và parameter

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws ssm delete-parameter --name /gamepulse/workshop/demo
```

## 2. Mạng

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

## 3. IAM role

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

## 4. Xác nhận

```bash
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=$PROJECT-vpc" --query 'length(Vpcs)'
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=$PROJECT-app" \
            "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'length(Reservations)'
aws iam list-roles --query "length(Roles[?starts_with(RoleName, '$PROJECT')])"

rm -f ec2-trust.json viewer-policy.json ~/gamepulse-workshop.vars
```

Cả ba số đếm phải là `0`. Nếu bước xoá báo `DependencyViolation`, chờ một phút rồi chạy lại. Chỉ chạy dòng cuối khi đã xoá hết, vì dòng này xoá luôn các ID tài nguyên đã lưu.

{{< screenshot src="5-workshop/08-clean-up.png" caption="Không còn tài nguyên nào của workshop" >}}
