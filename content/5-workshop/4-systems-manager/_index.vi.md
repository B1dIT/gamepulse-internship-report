---
title: "Systems Manager"
weight: 4
pre: "<b>5.4.</b> "
---

Agent của Systems Manager trên máy chủ tự tạo kết nối HTTPS đi ra tới AWS, nên không cần mở cổng inbound nào.

## 1. Tạo role cho máy chủ

```bash
cat > ec2-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name "$PROJECT-ec2-role" \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name "$PROJECT-ec2-role" \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name "$PROJECT-ec2-profile"
aws iam add-role-to-instance-profile \
  --instance-profile-name "$PROJECT-ec2-profile" --role-name "$PROJECT-ec2-role"
aws iam wait instance-profile-exists --instance-profile-name "$PROJECT-ec2-profile"
sleep 15
```

Khoảng chờ ngắn để IAM kịp đưa profile mới tới EC2.

## 2. Khởi chạy máy chủ

Amazon Linux 2023 đã có sẵn agent. Máy không dùng SSH key pair và bắt buộc IMDSv2.

```bash
save INSTANCE_ID "$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --subnet-id "$PUBLIC_SUBNET" --associate-public-ip-address \
  --security-group-ids "$APP_SG" \
  --iam-instance-profile Name="$PROJECT-ec2-profile" \
  --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$PROJECT-app}]" \
  --query 'Instances[0].InstanceId' --output text)"

aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
```

## 3. Kiểm tra máy đã được quản lý

```bash
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --query 'InstanceInformationList[].[PingStatus,PlatformName]' --output table
```

Chờ đến khi trạng thái là `Online`, có thể mất vài phút.

{{< screenshot src="5-workshop/04-managed-node.png" caption="Máy chủ ở trạng thái Online trong Systems Manager" >}}

## 4. Mở phiên làm việc

```bash
aws ssm start-session --target "$INSTANCE_ID"
```

Chạy `whoami`, rồi `exit`.

{{< screenshot src="5-workshop/05-session-manager.png" caption="Shell Session Manager trên máy chủ" >}}

## 5. Chạy lệnh từ xa

```bash
COMMAND_ID="$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["uptime","df -h /"]' \
  --query Command.CommandId --output text)"

aws ssm wait command-executed --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
  --query '[Status,StandardOutputContent]' --output text
```

## 6. Lưu một giá trị cấu hình

```bash
aws ssm put-parameter --name /gamepulse/workshop/demo --type SecureString \
  --value "$(openssl rand -hex 16)"

aws ssm get-parameter --name /gamepulse/workshop/demo \
  --query 'Parameter.[Name,Type,Version]' --output table
```

Lệnh thứ hai không giải mã giá trị, nên không in ra thông tin nhạy cảm.

{{% notice note %}}
`AmazonSSMManagedInstanceCore` cho phép máy chủ đọc parameter trong toàn tài khoản. Khi chạy production, nên dùng policy riêng chỉ giới hạn ở đường dẫn của ứng dụng, ví dụ `/gamepulse/prod/*`.
{{% /notice %}}

## Tuỳ chọn: kết nối tới database riêng tư

Nếu VPC của bạn đã có database RDS chấp nhận security group của ứng dụng, lệnh sau chuyển tiếp một cổng trên máy bạn tới database thông qua máy chủ:

```bash
aws ssm start-session --target "$INSTANCE_ID" \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<RDS_ENDPOINT>"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```
