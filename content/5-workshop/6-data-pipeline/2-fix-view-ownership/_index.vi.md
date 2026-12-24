---
title: "Sửa quyền sở hữu view cho dbt"
weight: 2
pre: "<b>5.6.2.</b> "
---

## Vấn đề

Sau khi bật pipeline, việc lấy số người chơi chạy tốt nhưng dbt báo lỗi:

```text
must be owner of view <view_name>
```

## Nguyên nhân

- Database được khôi phục từ dump, và 11 view thuộc về user `postgres`.
- dbt chạy bằng user `pipeline` và thay các view của nó ở mỗi lần chạy.
- Với PostgreSQL, chỉ chủ sở hữu mới được làm việc đó. Có quyền đọc ghi vẫn chưa đủ.

Con số 11 khớp với dự án: 7 view staging, 3 view intermediate và `source_status`. Script phân quyền của dự án chỉ đổi chủ sở hữu của bảng, không đổi view, nên chưa sửa được chỗ này.

## Việc em đã làm

Em tìm ra nguyên nhân từ log của pipeline, liệt kê 11 view, chuyển chúng sang `pipeline`, rồi kiểm tra lại log.

## 1. Tìm các view bị lỗi

**Mục đích.** Biết chính xác cần đổi gì mà chưa thay đổi gì cả.

**Thao tác.** Chạy câu truy vấn này trên database.

```sql
SELECT schemaname, viewname, viewowner
FROM pg_views
WHERE schemaname IN ('staging', 'marts')
  AND viewowner <> 'pipeline'
ORDER BY 1, 2;
```

**Kết quả mong đợi.** Mỗi view sai chủ sở hữu là một dòng. GamePulse có 11 dòng.

## 2. Chuyển chủ sở hữu

**Mục đích.** Để dbt thay được các view.

**Thao tác.** Chạy bằng user quản trị database. Lệnh nằm trong một transaction, nên hoặc đổi hết, hoặc không đổi view nào.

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

**Kết quả mong đợi.** Câu truy vấn ở bước 1 không còn trả về dòng nào.

## 3. Kiểm tra lần chạy dbt tiếp theo

**Mục đích.** Chỉ khi chạy thành công mới chắc là đã sửa xong.

**Thao tác.** Chờ lần chạy theo lịch tiếp theo rồi đọc log của pipeline.

{{< screenshot src="5-workshop/dbt-success.png" caption="Kết quả dbt trong log của pipeline" need="Ảnh cần có: log pipeline có lần chạy dbt thành công và giờ chạy. Che endpoint RDS." >}}

**Kết quả mong đợi.** dbt chạy xong và không còn lỗi. Trên GamePulse, dbt thành công từ 02:20 ngày 24/12.

## Cách phòng tránh

Khôi phục bằng `pg_restore --no-owner --role=pipeline`, để mọi đối tượng thuộc về `pipeline` ngay từ đầu. Sau mỗi lần khôi phục, kiểm tra chủ sở hữu của cả view, không chỉ của bảng.

*Em đã thử hai đoạn SQL trên một database PostgreSQL 16 riêng, nơi dựng lại đúng lỗi này. Chúng minh hoạ cách làm, không phải bản chép lại lệnh đã chạy trên production.*
