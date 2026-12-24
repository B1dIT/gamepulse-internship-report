---
title: "STS"
weight: 5
pre: "<b>5.5.</b> "
---

AWS STS cấp thông tin xác thực có thời hạn. Nếu bị lộ, thông tin tạm thời sẽ tự hết hiệu lực, khác với access key cố định.

Chạy các lệnh trong shell Session Manager đã mở ở phần 5.4.

## 1. Xem danh tính của máy chủ

**Mục đích.** Cho thấy máy chủ có danh tính riêng, dù không ai đăng nhập AWS trên máy.

**Thao tác.** Hỏi STS về danh tính hiện tại. Phần `sed` dùng để che Account ID.

```bash
aws sts get-caller-identity --query Arn --output text | sed -E 's/[0-9]{12}/************/'
```

{{< screenshot src="5-workshop/06-sts-assume-role.png" caption="STS cho thấy máy chủ đang dùng role của nó" >}}

**Kết quả mong đợi.** Kết quả có chứa `assumed-role/gamepulse-workshop-ec2-role`. Máy chủ nhận quyền tạm thời từ role của nó, không có khoá nào được chép vào máy.

## 2. Xem khi nào quyền hết hạn

**Mục đích.** Chứng minh đây là quyền tạm thời.

**Thao tác.** Chỉ đọc hai trường thời gian. Bản thân các khoá không bị in ra.

```bash
TOKEN="$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')"
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/gamepulse-workshop-ec2-role \
  | grep -E '"(LastUpdated|Expiration)"'
```

**Kết quả mong đợi.** Hai mốc thời gian theo giờ UTC. `Expiration` cách `LastUpdated` vài giờ, và AWS sẽ thay quyền mới trước lúc đó.

## 3. Xem role không được làm gì

**Mục đích.** Có danh tính không có nghĩa là có mọi quyền.

**Thao tác.** Thử liệt kê các mạng, việc mà role này không được phép làm.

```bash
aws ec2 describe-vpcs --region ap-southeast-2 2>&1 | grep -o UnauthorizedOperation
```

**Kết quả mong đợi.** `UnauthorizedOperation`. Role chỉ có quyền cho Systems Manager, không có quyền về mạng.

## Trong GamePulse: pipeline dùng instance role

Pipeline gọi AWS theo đúng cách này, bằng quyền tạm thời của instance role. Pipeline không có AWS access key. API key của các nguồn dữ liệu game là chuyện khác và vẫn phải được lưu lại.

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

Ngày 19/12/2026, nhóm thêm một workflow thử đăng nhập từ GitHub vào AWS. **TODO:** ghi kết quả.
