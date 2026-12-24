---
title: "Kiểm tra role đang dùng"
weight: 2
pre: "<b>5.5.2.</b> "
---

## 1. Hỏi xem máy chủ là ai

**Mục đích.** Xác nhận máy chủ dùng role, không dùng danh tính cá nhân.

**Thao tác.** Trong shell Session Manager, gọi STS bằng boto3 bên trong container pipeline. Container dùng instance role, giống như pipeline.

```bash
sudo docker exec project-gamepulse-pipeline-1 python -c "import boto3; print(boto3.client('sts', region_name='ap-southeast-2').get_caller_identity()['Arn'])"
```

Kết quả có Account ID và ID máy chủ. Phải che cả hai trước khi chia sẻ.

{{< screenshot src="5-workshop/06-sts-assume-role.png" caption="get_caller_identity qua boto3 trong container pipeline in ra ARN có assumed-role/gamepulse-ec2-role" need="Ảnh cần có: kết quả get-caller-identity trên máy chủ, thấy assumed-role. Che Account ID và ARN đầy đủ." >}}

**Kết quả mong đợi.** Kết quả có `assumed-role/`, theo sau là tên instance role.

## 2. Thử một việc ngoài quyền của role

**Mục đích.** Role tốt chỉ cho phép những gì ứng dụng cần.

**Thao tác.** Cũng từ container đó, liệt kê các mạng, việc mà pipeline không bao giờ cần làm.

```bash
sudo docker exec project-gamepulse-pipeline-1 python -c "import boto3; boto3.client('ec2', region_name='ap-southeast-2').describe_vpcs()" 2>&1 | grep -o UnauthorizedOperation
```

**Kết quả mong đợi.** `UnauthorizedOperation`. Nếu lệnh không in ra gì, role đang có nhiều quyền hơn mức cần.

## STS và GitHub

STS cũng cấp được quyền tạm thời cho GitHub Actions, nhờ đó không phải lưu AWS key trong GitHub. Trust policy cho việc này chỉ cho phép một nhánh của một repo:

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

Ngày 19/12/2026, nhóm thêm một bước thử đăng nhập. Theo [báo cáo của trưởng nhóm](https://kaymeo.github.io/GamePulse-FCAJ-Report/vi/3-blogs/3.2-blog-2/), bước thử đã đạt: workflow nhận được quyền tạm thời và chạy được lệnh trên EC2 qua Systems Manager. Luồng triển khai chính vẫn dùng SSH.
