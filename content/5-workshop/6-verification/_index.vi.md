---
title: "Kiểm tra"
weight: 6
pre: "<b>5.6.</b> "
---

## Các lệnh

**Đường ra internet.** Đếm số tuyến mặc định trong từng bảng định tuyến.

```bash
aws ec2 describe-route-tables --route-table-ids "$PUBLIC_RT" "$PRIVATE_RT" \
  --query "RouteTables[].[Tags[?Key=='Name']|[0].Value, length(Routes[?DestinationCidrBlock=='0.0.0.0/0'])]" \
  --output table
```

**Cổng đang mở.** Liệt kê cổng inbound và security group nguồn.

```bash
aws ec2 describe-security-groups --group-ids "$APP_SG" "$DB_SG" \
  --query 'SecurityGroups[].[GroupName, IpPermissions[].FromPort, IpPermissions[].UserIdGroupPairs[].GroupId]' \
  --output json
```

**Cấu hình máy chủ.** Hiển thị tên SSH key và thiết lập metadata.

```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[].Instances[].[KeyName, MetadataOptions.HttpTokens]' --output text
```

## Danh sách kiểm tra

| Kiểm tra | Kết quả mong đợi | Thực tế |
|---|---|---|
| Bảng định tuyến công khai | 1 tuyến mặc định | TODO |
| Bảng định tuyến riêng tư | 0 tuyến mặc định | TODO |
| Security group ứng dụng | Chỉ có cổng 80 và 443 | TODO |
| Security group database | Cổng 5432, chỉ từ group của ứng dụng | TODO |
| SSH key pair | `None` | TODO |
| Metadata của máy chủ | `required` | TODO |
| Trạng thái Systems Manager (5.4) | `Online` | TODO |
| Định danh máy chủ (5.5) | `assumed-role/gamepulse-workshop-ec2-role` | TODO |
| Role tạm thời, đọc (5.5) | `available` | TODO |
| Role tạm thời, thay đổi (5.5) | `UnauthorizedOperation` | TODO |

{{< screenshot src="5-workshop/07-verification.png" caption="Kết quả các lệnh kiểm tra" >}}
