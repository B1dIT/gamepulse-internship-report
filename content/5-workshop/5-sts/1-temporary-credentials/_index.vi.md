---
title: "Thông tin xác thực tạm thời"
weight: 1
pre: "<b>5.5.1.</b> "
---

Instance role thay cho access key trên máy chủ:

1. Role tin tưởng dịch vụ EC2.
2. AWS STS cấp thông tin xác thực tạm thời cho role.
3. Máy chủ đưa thông tin này cho các chương trình qua dịch vụ metadata.
4. AWS SDK trong pipeline tự lấy và tự gia hạn.

## 1. Xem khi nào quyền hết hạn

**Mục đích.** Cho thấy đây là quyền tạm thời.

**Thao tác.** Chạy lệnh này trong shell Session Manager. Lệnh chỉ in hai mốc thời gian, không in khoá.

```bash
META=http://169.254.169.254/latest
TOKEN="$(curl -s -X PUT "$META/api/token" \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')"
ROLE="$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  "$META/meta-data/iam/security-credentials/")"
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  "$META/meta-data/iam/security-credentials/$ROLE" \
  | grep -E '"(LastUpdated|Expiration)"'
```

**Kết quả mong đợi.** Hai mốc thời gian theo giờ UTC. `Expiration` cách `LastUpdated` vài giờ.

## 2. Kiểm tra không lưu access key

**Mục đích.** Nếu có khoá được lưu, nó sẽ được dùng thay cho role và không tự hết hạn.

**Thao tác.** Tìm tên khoá AWS trong file cấu hình. Lệnh chỉ in ra số đếm.

```bash
grep -cE '^AWS_(ACCESS_KEY_ID|SECRET_ACCESS_KEY)=' .env.prod
```

**Kết quả mong đợi.** `0`.

{{% notice note %}}
Key của Steam và IsThereAnyDeal thì khác. Chúng thuộc dịch vụ bên ngoài, nên STS không thay thế được.
{{% /notice %}}
