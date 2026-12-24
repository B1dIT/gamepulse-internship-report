---
title: "STS"
weight: 5
pre: "<b>5.5.</b> "
---

AWS STS cấp thông tin xác thực có thời hạn. Nếu bị lộ, thông tin tạm thời sẽ tự hết hiệu lực, khác với access key cố định.

## 1. Xem mình đang dùng danh tính nào

**Mục đích.** Biết chắc danh tính nào đang chạy lệnh.

**Thao tác.** Hỏi STS về danh tính hiện tại. Phần `sed` dùng để che Account ID.

```bash
aws sts get-caller-identity --query Arn --output text | sed -E 's/[0-9]{12}/************/'
```

**Kết quả mong đợi.** Một ARN với Account ID đã được thay bằng dấu sao.

## 2. Xem danh tính của máy chủ

**Mục đích.** Cho thấy máy chủ có danh tính riêng.

**Thao tác.** Chạy cùng lệnh đó trên máy chủ.

```bash
COMMAND_ID="$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["aws sts get-caller-identity --query Arn --output text"]' \
  --query Command.CommandId --output text)"

aws ssm wait command-executed --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
  --query StandardOutputContent --output text | sed -E 's/[0-9]{12}/************/'
```

**Kết quả mong đợi.** Kết quả có chứa `assumed-role/gamepulse-workshop-ec2-role`. Máy chủ nhận quyền tạm thời từ role của nó, không có khoá nào được chép vào máy.

{{% notice note %}}
**Trong GamePulse:** pipeline gọi AWS theo đúng cách này, bằng quyền tạm thời của instance role. Pipeline không có AWS access key. API key của các nguồn dữ liệu game là chuyện khác và vẫn phải được lưu lại.
{{% /notice %}}

## 3. Tạo role chỉ đọc

**Mục đích.** Chuẩn bị một role xem được cấu hình mạng nhưng không sửa được.

**Thao tác.** Tạo role và policy.

```bash
ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"

cat > viewer-trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

cat > viewer-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:DescribeVpcs", "ec2:DescribeSubnets", "ec2:DescribeSecurityGroups"],
    "Resource": "*"
  }]
}
EOF

aws iam create-role --role-name "$PROJECT-viewer" \
  --assume-role-policy-document file://viewer-trust.json
aws iam put-role-policy --role-name "$PROJECT-viewer" \
  --policy-name network-read-only --policy-document file://viewer-policy.json
rm viewer-trust.json
sleep 15
```

`root` trong trust policy ở đây nghĩa là toàn bộ tài khoản, không phải user root. Người gọi vẫn cần được cấp quyền `sts:AssumeRole`.

**Kết quả mong đợi.** Có role `gamepulse-workshop-viewer`.

## 4. Dùng role trong 15 phút

**Mục đích.** Thử cả việc role được phép làm và việc role bị từ chối.

**Thao tác.** Cặp ngoặc đơn chạy mọi thứ trong subshell, nên quyền tạm thời biến mất khi chạy xong.

```bash
(
  CREDS="$(aws sts assume-role \
    --role-arn "arn:aws:iam::${ACCOUNT_ID}:role/$PROJECT-viewer" \
    --role-session-name workshop --duration-seconds 900 \
    --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)"
  read -r AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN <<< "$CREDS"
  export AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

  echo "Allowed:"
  aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --query 'Vpcs[].State' --output text

  echo "Denied:"
  aws ec2 create-vpc --cidr-block "$VPC_CIDR" --dry-run 2>&1 | grep -o UnauthorizedOperation
)
```

{{< screenshot src="5-workshop/06-sts-assume-role.png" caption="Lệnh được phép và bị từ chối khi dùng role tạm thời" >}}

**Kết quả mong đợi.** Lệnh đầu in ra `available`. Lệnh sau in ra `UnauthorizedOperation`, vì role không được thay đổi cấu hình mạng.

## Thiết kế triển khai của GamePulse dùng STS thế nào

GitHub Actions có thể đổi token định danh của nó lấy thông tin xác thực AWS qua STS. Trust policy dưới đây chỉ cho phép nhánh `main` của một repo. Policy này chỉ để giải thích, workshop không tạo nó.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:<OWNER>/<REPOSITORY>:ref:refs/heads/main"
      }
    }
  }]
}
```
