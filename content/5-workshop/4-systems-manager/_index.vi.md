---
title: "Systems Manager"
weight: 4
pre: "<b>5.4.</b> "
---

Agent của Systems Manager trên máy chủ tự tạo kết nối HTTPS đi ra tới AWS, nên không cần mở cổng inbound nào.

## 1. Tạo role cho máy chủ

**Mục đích.** Agent cần quyền để làm việc với Systems Manager. Role cấp quyền này mà không phải lưu khoá nào.

**Thao tác.** Tạo role và instance profile.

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

**Kết quả mong đợi.** Có role `gamepulse-workshop-ec2-role`, đã gắn vào instance profile.

## 2. Khởi chạy máy chủ

**Mục đích.** Có một máy để quản trị. Amazon Linux 2023 đã có sẵn agent.

**Thao tác.** Khởi chạy máy không dùng SSH key pair và bắt buộc IMDSv2.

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

**Kết quả mong đợi.** Lệnh chờ kết thúc mà không báo lỗi.

## 3. Kiểm tra máy đã được quản lý

**Mục đích.** Xác nhận agent, role và mạng đều hoạt động.

**Thao tác.** Hỏi Systems Manager về trạng thái của máy.

```bash
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --query 'InstanceInformationList[].[PingStatus,PlatformName]' --output table
```

{{< screenshot src="5-workshop/04-managed-node.png" caption="Máy chủ ở trạng thái Online trong Systems Manager" >}}

**Kết quả mong đợi.** Trạng thái là `Online`. Có thể mất vài phút.

## 4. Mở phiên làm việc

**Mục đích.** Có shell trên máy chủ mà không cần SSH.

**Thao tác.** Mở phiên, chạy `whoami`, rồi `exit`.

```bash
aws ssm start-session --target "$INSTANCE_ID"
```

{{< screenshot src="5-workshop/05-session-manager.png" caption="Shell Session Manager trên máy chủ" >}}

**Kết quả mong đợi.** `whoami` in ra `ssm-user`.

## 5. Chạy lệnh từ xa

**Mục đích.** Tiện cho việc ngắn và tự động hoá, không cần mở shell.

**Thao tác.** Gửi hai lệnh rồi đọc kết quả.

```bash
COMMAND_ID="$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["uptime","df -h /"]' \
  --query Command.CommandId --output text)"

aws ssm wait command-executed --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
  --query '[Status,StandardOutputContent]' --output text
```

**Kết quả mong đợi.** Kết quả bắt đầu bằng `Success`, sau đó là thời gian chạy của máy và dung lượng ổ đĩa.

## 6. Lưu một giá trị cấu hình

**Mục đích.** Parameter Store lưu giá trị kiểu `SecureString` ở dạng mã hoá.

**Thao tác.** Lưu một giá trị ngẫu nhiên, rồi chỉ đọc thông tin của nó.

```bash
aws ssm put-parameter --name /gamepulse/workshop/demo --type SecureString \
  --value "$(openssl rand -hex 16)"

aws ssm get-parameter --name /gamepulse/workshop/demo \
  --query 'Parameter.[Name,Type,Version]' --output table
```

**Kết quả mong đợi.** Bảng hiện tên, kiểu `SecureString` và phiên bản. Bản thân giá trị không bị in ra.

{{% notice note %}}
`AmazonSSMManagedInstanceCore` cho phép máy chủ đọc parameter trong toàn tài khoản. Khi chạy production, nên dùng policy riêng chỉ giới hạn ở đường dẫn của ứng dụng, ví dụ `/gamepulse/prod/*`.
{{% /notice %}}

## Trong GamePulse: bật pipeline ngày 24/12/2026

Trước đó web đứng ở dữ liệu ngày 18/12, vì máy chủ thiếu image pipeline và API key. Lúc 00:03 ngày 24/12 (giờ Việt Nam), em làm các việc sau:

1. Vào máy EC2 bằng Session Manager.
2. Build image pipeline ngay trên máy chủ.
3. Bật pipeline bằng Docker Compose.

Lượt số người chơi đầu tiên về lúc 00:05. Sau đó pipeline lấy số người chơi mỗi giờ, còn giá và đánh giá theo lịch mỗi ngày lúc 08:00.

Pipeline đọc API key từ file `.env.prod` trên máy chủ. Parameter Store là nơi lưu các key này ở dạng mã hoá; pipeline chưa đọc trực tiếp từ đó.

## Tuỳ chọn: kết nối tới database riêng tư

Nếu VPC đã có database RDS chấp nhận security group của ứng dụng, lệnh sau chuyển tiếp một cổng trên máy cá nhân tới database thông qua máy chủ:

```bash
aws ssm start-session --target "$INSTANCE_ID" \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<RDS_ENDPOINT>"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```
