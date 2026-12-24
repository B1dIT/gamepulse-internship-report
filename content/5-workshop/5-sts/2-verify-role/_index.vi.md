---
title: "Kiểm tra role đang dùng"
weight: 2
pre: "<b>5.5.2.</b> "
---

## 1. Hỏi xem máy chủ là ai

**Mục đích.** Xác nhận máy chủ dùng role, không dùng danh tính cá nhân.

**Thao tác.** Chạy lệnh này trong shell Session Manager. Lệnh che Account ID và ID máy chủ.

```bash
aws sts get-caller-identity --query Arn --output text \
  | sed -E 's/[0-9]{12}/************/; s#/i-[0-9a-f]+#/<INSTANCE_ID>#'
```

{{< screenshot src="5-workshop/06-sts-assume-role.png" caption="Danh tính do STS trả về trên máy chủ" need="Ảnh cần có: kết quả get-caller-identity trên máy chủ, thấy assumed-role. Che Account ID và ARN đầy đủ." >}}

**Kết quả mong đợi.** Kết quả có `assumed-role/`, theo sau là tên instance role.

## 2. Thử một việc ngoài quyền của role

**Mục đích.** Role tốt chỉ cho phép những gì ứng dụng cần.

**Thao tác.** Liệt kê các mạng, việc mà pipeline không bao giờ cần làm.

```bash
aws ec2 describe-vpcs --region ap-southeast-2 2>&1 | grep -o UnauthorizedOperation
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

Ngày 19/12/2026, nhóm thêm một bước thử đăng nhập. **TODO:** ghi kết quả.
