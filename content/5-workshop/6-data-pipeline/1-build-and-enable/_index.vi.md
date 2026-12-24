---
title: "Build và bật pipeline"
weight: 1
pre: "<b>5.6.1.</b> "
---

## Vấn đề

Trang web đứng ở dữ liệu ngày 18/12, vì máy chủ chưa có image pipeline và thiếu API key.

Các lệnh dưới đây viết theo file Docker và hướng dẫn triển khai của dự án. Chúng minh hoạ cách làm, không phải bản chép lại lệnh em đã gõ.

## 1. Kiểm tra key

**Mục đích.** Thiếu key thì pipeline vẫn chạy nhưng không lấy được dữ liệu.

**Thao tác.** Mở shell [Session Manager]({{< relref "/5-workshop/4-systems-manager/1-session-manager" >}}) và vào thư mục dự án. Đếm số key mà không in chúng ra.

```bash
grep -cE '^(STEAM_API_KEY|ITAD_API_KEY)=.+' .env.prod
```

**Kết quả mong đợi.** `2`.

## 2. Build image

**Mục đích.** Image chứa các collector Python và dbt.

**Thao tác.** Build ngay trên máy chủ.

```bash
docker build -t ghcr.io/<OWNER>/gamepulse-pipeline:latest \
  -f pipeline/Dockerfile .
```

**Kết quả mong đợi.** Quá trình build kết thúc mà không báo lỗi.

## 3. Bật pipeline

**Mục đích.** Pipeline không tự chạy theo mặc định, để việc thu thập luôn là lựa chọn có chủ ý.

**Thao tác.** Chắc chắn không có bộ lập lịch nào khác đang chạy, rồi bật service.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d pipeline
```

**Kết quả mong đợi.** Container khởi động.

## 4. Kiểm tra lượt chạy đầu

**Mục đích.** Container đang chạy chưa chứng minh là có dữ liệu về.

**Thao tác.** Đọc trạng thái và những dòng log cuối.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod ps pipeline
docker compose -f docker-compose.prod.yml --env-file .env.prod logs --tail 50 pipeline
```

{{< screenshot src="5-workshop/pipeline-running.png" caption="Log container pipeline, giờ UTC (giờ Việt Nam là UTC+7), ngày 24/12/2026 từ 02:08 đến 09:08 UTC, tức 09:08 đến 16:08 giờ Việt Nam: các lượt ingest_players_hourly (1.000 bản ghi) và transform_hourly (110 bản ghi) mỗi giờ, đều success" need="Ảnh cần có: trạng thái container pipeline hoặc log lượt lấy số người chơi đầu tiên, có giờ. Che key và địa chỉ." >}}

**Kết quả mong đợi.** Trạng thái là **Up** và log có một lượt lấy số người chơi.

## Diễn biến ngày 24/12/2026

| Giờ Việt Nam | Sự việc |
|---|---|
| 00:03 | Em mở Session Manager, build image và bật pipeline |
| 00:05 | Lượt lấy số người chơi đầu tiên bắt đầu |
| 00:08 | Lượt lấy số người chơi đầu tiên hoàn tất |
| 02:20 | dbt thành công sau khi [sửa quyền sở hữu]({{< relref "/5-workshop/6-data-pipeline/2-fix-view-ownership" >}}) |
| 08:00 | Lần chạy hằng ngày đầu tiên |

Kết quả lần chạy hằng ngày:

| Bước | Kết quả | Trạng thái |
|---|---|---|
| Cửa hàng | 1.000 | Thành công |
| Đánh giá | 1.010 | Thành công |
| IsThereAnyDeal | 1.005 | Thành công |
| dbt | 151/151 | Thành công |
| `dump_core_marts` | | Lỗi |

Bước dump lỗi không ảnh hưởng web. Nguyên nhân nhiều khả năng là lệch phiên bản: image của dự án dùng `pg_dump` 16 trong khi RDS chạy PostgreSQL 18, và `pg_dump` không dump được server mới hơn nó. Điều này chưa được xác nhận bằng log.

Dữ liệu người chơi từ 17:08 ngày 18/12 đến lượt lấy đầu tiên ngày 24/12 (bắt đầu 00:05, hoàn tất 00:08) bị thiếu. Steam chỉ cho biết số người chơi hiện tại, nên không lấy bù được.
