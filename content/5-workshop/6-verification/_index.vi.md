---
title: "Kiểm tra"
weight: 6
pre: "<b>5.6.</b> "
---

## 1. Kiểm tra đường ra internet

**Mục đích.** Chứng minh subnet riêng tư không có đường ra internet.

**Thao tác.**

1. Mở **VPC**, vào **Route tables**, chọn từng bảng định tuyến của workshop.
2. Mở tab **Routes** và tìm tuyến tới internet gateway.

**Kết quả mong đợi.** Bảng công khai có tuyến này. Các bảng riêng tư thì không.

## 2. Kiểm tra cổng đang mở

**Mục đích.** Chứng minh SSH và database không mở cho tất cả mọi người.

**Thao tác.**

1. Mở **Security groups**, chọn từng group của workshop.
2. Đọc tab **Inbound rules**.

**Kết quả mong đợi.** Ứng dụng mở cổng 80 và 443. Database mở cổng 5432, nguồn là group của ứng dụng.

## 3. Kiểm tra cấu hình máy chủ

**Mục đích.** Xác nhận máy không có SSH key và bắt buộc IMDSv2.

**Thao tác.**

1. Mở **EC2**, chọn máy chủ.
2. Ở tab **Details**, xem key pair, thiết lập **IMDSv2** và IAM role.

{{< screenshot src="5-workshop/07-verification.png" caption="Các thiết lập đã kiểm tra trên AWS Console" >}}

**Kết quả mong đợi.** Không có key pair, IMDSv2 là **Required** và role là `gamepulse-workshop-ec2-role`.

## Danh sách kiểm tra

| Kiểm tra | Kết quả mong đợi | Thực tế |
|---|---|---|
| Bảng định tuyến công khai | Có tuyến tới internet gateway | TODO |
| Các bảng định tuyến riêng tư | Không có tuyến tới internet gateway | TODO |
| Security group ứng dụng | Chỉ có cổng 80 và 443 | TODO |
| Security group database | Cổng 5432, chỉ từ group của ứng dụng | TODO |
| SSH key pair | Không có | TODO |
| IMDSv2 | Required | TODO |
| Trạng thái Systems Manager (5.4) | `Online` | TODO |
| Định danh máy chủ (5.5) | `assumed-role/gamepulse-workshop-ec2-role` | TODO |
| Việc nằm ngoài quyền của role (5.5) | `UnauthorizedOperation` | TODO |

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
| Nút **Connect** của Session Manager bị mờ | Agent chưa kết nối | Chờ vài phút rồi xem lại bước 5.4.3 |
| Trong phiên báo `Unable to locate credentials` | Máy chủ chưa có role | Gắn role ở **Actions**, **Security**, **Modify IAM role** |
| Dữ liệu trên web không đổi | Pipeline không chạy hoặc thiếu API key | Kiểm tra container pipeline có đang chạy không và đọc log |
| Job hằng ngày thành công nhưng `dump_core_marts` lỗi | Trên GamePulse, nguyên nhân chưa được xác nhận. Image pipeline cài `pg_dump` 16, bản này không dump được server PostgreSQL 18 | Đọc log trước. Nếu log báo lệch phiên bản, cài client bản 18 |
