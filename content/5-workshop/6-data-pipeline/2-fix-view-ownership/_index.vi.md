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

{{< screenshot src="5-workshop/dbt-error.png" caption="Đọc run_results.json của dbt trong container pipeline: tám model lỗi must be owner of view, gồm bảy view staging và int_tracked_games" >}}

## Nguyên nhân

- Database được khôi phục từ dump, và 11 view thuộc về user `postgres`.
- dbt chạy bằng user `pipeline` và thay các view của nó ở mỗi lần chạy.
- Với PostgreSQL, chỉ chủ sở hữu mới được làm việc đó. Có quyền đọc ghi vẫn chưa đủ.

Con số 11 khớp với dự án: 7 view staging, 3 view intermediate và `source_status`. Script phân quyền của dự án chỉ đổi chủ sở hữu của bảng, không đổi view, nên chưa sửa được chỗ này.

## Việc em đã làm

Em tìm ra nguyên nhân từ log của pipeline, liệt kê 11 view và chuẩn bị lệnh chuyển chúng sang `pipeline`. Anh Kiên chạy lệnh trên RDS, sau đó em kiểm tra lại log.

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

{{< screenshot src="5-workshop/view-owner.png" caption="Truy vấn trong container pipeline: PostgreSQL 18.4; 10 view (v) trong staging và 1 view trong marts thuộc postgres, các bảng (r) thuộc pipeline; pipeline được tạo đối tượng trong raw, staging, core, marts và ops; catalog_ro, analytics_ro và admin_svc đọc được marts.game_summary" >}}

**Kết quả mong đợi.** Mỗi view sai chủ sở hữu là một dòng. GamePulse có 11 dòng.

Ảnh dùng truy vấn trên `pg_class`, nhóm theo schema, chủ sở hữu và loại đối tượng, thay cho truy vấn `pg_views` ở trên. Kết quả giống nhau: 11 view thuộc `postgres`, 10 view trong `staging` và 1 view trong `marts`.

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

{{< screenshot src="5-workshop/pipeline-history.png" caption="Log pipeline, giờ UTC (giờ Việt Nam là UTC+7). Dòng đầu, ingest_players_hourly lúc 17:08 UTC ngày 23/12, tức 00:08 ngày 24/12 giờ Việt Nam. transform_hourly, flow chạy dbt, lỗi errors=8 lúc 17:20 và 18:20 ngày 23/12, rồi thành công từ 19:20 UTC, tức 02:20 ngày 24/12 giờ Việt Nam. Các bước hằng ngày từ 01:25 đến 01:48 UTC ngày 24/12 đều thành công, trừ dump_core_marts" >}}

**Kết quả mong đợi.** dbt chạy xong và không còn lỗi. Trong GamePulse, dbt chạy trong flow `transform_hourly`. Lần thành công đầu tiên là 19:20 UTC ngày 23/12, tức 02:20 ngày 24/12 giờ Việt Nam.

## Cách phòng tránh

Khôi phục bằng `pg_restore --no-owner --role=pipeline`, để mọi đối tượng thuộc về `pipeline` ngay từ đầu. Sau mỗi lần khôi phục, kiểm tra chủ sở hữu của cả view, không chỉ của bảng.

*Em đã thử hai đoạn SQL trên một database PostgreSQL 16 riêng, nơi dựng lại đúng lỗi này. Chúng minh hoạ cách làm, không phải bản chép lại lệnh đã chạy trên production.*
