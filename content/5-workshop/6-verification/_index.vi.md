---
title: "Kiểm tra"
weight: 6
pre: "<b>5.6.</b> "
---

## 1. Kiểm tra đường ra internet

**Mục đích.** Chứng minh subnet riêng tư không có đường ra internet.

**Thao tác.** Đếm số tuyến mặc định trong từng bảng định tuyến.

```bash
aws ec2 describe-route-tables --route-table-ids "$PUBLIC_RT" "$PRIVATE_RT" \
  --query "RouteTables[].[Tags[?Key=='Name']|[0].Value, length(Routes[?DestinationCidrBlock=='0.0.0.0/0'])]" \
  --output table
```

**Kết quả mong đợi.** Bảng công khai là `1`, bảng riêng tư là `0`.

## 2. Kiểm tra cổng đang mở

**Mục đích.** Chứng minh SSH và database không mở cho tất cả mọi người.

**Thao tác.** Liệt kê cổng inbound và security group nguồn.

```bash
aws ec2 describe-security-groups --group-ids "$APP_SG" "$DB_SG" \
  --query 'SecurityGroups[].[GroupName, IpPermissions[].FromPort, IpPermissions[].UserIdGroupPairs[].GroupId]' \
  --output json
```

**Kết quả mong đợi.** Ứng dụng mở cổng 80 và 443. Database mở cổng 5432, nguồn là group của ứng dụng.

## 3. Kiểm tra cấu hình máy chủ

**Mục đích.** Xác nhận máy không có SSH key và bắt buộc IMDSv2.

**Thao tác.** Hiển thị tên key và thiết lập metadata.

```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[].Instances[].[KeyName, MetadataOptions.HttpTokens]' --output text
```

{{< screenshot src="5-workshop/07-verification.png" caption="Kết quả các lệnh kiểm tra" >}}

**Kết quả mong đợi.** `None` và `required`.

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

## Xử lý sự cố: dbt báo `must be owner of view`

Lỗi này xảy ra trên database thật của GamePulse ngày 24/12/2026, sau khi em bật pipeline.

**Hiện tượng.** Việc thu thập vẫn chạy, nhưng dbt báo lỗi:

```text
must be owner of view <view_name>
```

**Nguyên nhân.** Database được khôi phục từ dump, và 11 view thuộc về user `postgres`. Trong khi đó dbt chạy bằng user `pipeline`. Với PostgreSQL, chỉ chủ sở hữu mới được thay hoặc đổi tên view, có quyền đọc ghi vẫn chưa đủ. Script phân quyền của dự án chỉ đổi chủ sở hữu của bảng, không đổi view, nên không sửa được lỗi này.

Con số 11 khớp với dự án: 7 view staging, 3 view intermediate và `source_status`.

**Tìm các view bị lỗi.** Kết nối bằng user quản trị database rồi chạy:

```sql
SELECT schemaname, viewname, viewowner
FROM pg_views
WHERE schemaname IN ('staging', 'marts')
  AND viewowner <> 'pipeline'
ORDER BY 1, 2;
```

**Cách sửa.** Chuyển các view sang `pipeline` trong một transaction:

```sql
BEGIN;
DO $$
DECLARE v record;
BEGIN
  FOR v IN
    SELECT schemaname, viewname
    FROM pg_views
    WHERE schemaname IN ('staging', 'marts')
      AND viewowner <> 'pipeline'
  LOOP
    EXECUTE format('ALTER VIEW %I.%I OWNER TO pipeline', v.schemaname, v.viewname);
  END LOOP;
END $$;
COMMIT;
```

Trên Amazon RDS, user quản trị không phải superuser đầy đủ. Nếu lệnh báo thiếu quyền, chạy `GRANT pipeline TO CURRENT_USER;` trước.

**Kết quả mong đợi.** Câu truy vấn đầu không còn trả về dòng nào, và lần chạy dbt tiếp theo thành công. Trên GamePulse, dbt chạy thành công từ 02:20 ngày 24/12.

**Phòng tránh.** Sau mỗi lần khôi phục, kiểm tra chủ sở hữu của cả view, không chỉ của bảng. Nếu khôi phục bằng `pg_restore --no-owner --role=pipeline`, mọi đối tượng thuộc về `pipeline` ngay từ đầu.

*Hai đoạn SQL trên đã được thử trên một database PostgreSQL 16 riêng, nơi dựng lại đúng lỗi này. Chúng minh hoạ cách làm, không phải bản chép lại lệnh đã gõ trên production.*

## Các lỗi khác

| Hiện tượng | Nguyên nhân thường gặp | Cách xử lý |
|---|---|---|
| Máy chủ mãi không chuyển sang `Online` | Thiếu role, hoặc máy không ra được internet | Kiểm tra instance profile, tuyến mặc định và địa chỉ IP công khai |
| `start-session` báo `TargetNotConnected` | Agent chưa kết nối | Chờ vài phút rồi làm lại bước 5.4.3 |
| `assume-role` báo `AccessDenied` | Danh tính thiếu quyền `sts:AssumeRole`, hoặc IAM chưa cập nhật xong | Kiểm tra quyền, chờ một phút rồi thử lại |
| Dữ liệu trên web không đổi | Pipeline không chạy hoặc thiếu API key | Kiểm tra container pipeline có đang chạy không và đọc log |
