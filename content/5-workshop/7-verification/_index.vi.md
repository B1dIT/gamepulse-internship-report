---
title: "Kiểm tra hệ thống"
weight: 7
pre: "<b>5.7.</b> "
---

## 1. Kiểm tra trang web

**Mục đích.** Đây là thứ người dùng nhìn thấy.

**Thao tác.** Mở trang web, hoặc chạy lệnh này trên máy bất kỳ.

```bash
curl -sS -o /dev/null -w '%{http_code} %{ssl_verify_result}\n' https://<DOMAIN>/
```

{{< screenshot src="5-workshop/website-home.png" caption="Trang chủ GamePulse: Market overview với 1.000 game được theo dõi và các game nhiều người chơi nhất. Giao diện trang do anh Kiên làm; trang hiển thị dữ liệu từ analytics-service và các bảng marts do em xây dựng" >}}

**Kết quả mong đợi.** `200 0`: trang tải được và chứng chỉ HTTPS hợp lệ.

## 2. Kiểm tra dữ liệu có mới không

**Mục đích.** Web vẫn có thể tải bình thường mà dữ liệu đã cũ, như trong các ngày 18 đến 24/12.

**Thao tác.**

1. Mở trang **Data Sources** của GamePulse.
2. So thời điểm cập nhật cuối của từng nguồn với lịch chạy.

{{< screenshot src="5-workshop/07-verification.png" caption="Trang Data Sources: 4 nguồn Ok, IGDB và SteamSpy Stale; Steam Players lấy lần cuối lúc 9:08 AM UTC ngày 24/12/2026. Giao diện trang do anh Kiên làm; trang hiển thị dữ liệu từ analytics-service và các bảng marts do em xây dựng" need="Ảnh cần có: trang Data Sources của GamePulse, thấy thời điểm cập nhật cuối của từng nguồn." >}}

**Kết quả mong đợi.** Dữ liệu người chơi cũ khoảng một giờ trở lại. Giá và đánh giá là của lần chạy 08:00 gần nhất. IGDB và SteamSpy chưa có dữ liệu.

{{< screenshot src="5-workshop/market-analytics.png" caption="Trang Analytics, biểu đồ Genre player trends: số người chơi của sáu thể loại trên trục từ 16 đến 25/12/2026. Mỗi đường có hai điểm trước giữa biểu đồ và hai điểm sau, ở giữa không có điểm nào, đúng khoảng thiếu dữ liệu người chơi từ 18 đến 24/12. Bên dưới là phân bố giá và mức giảm giá. Giao diện trang do anh Kiên làm; trang hiển thị dữ liệu từ analytics-service và các bảng marts do em xây dựng" >}}

## Danh sách kiểm tra

| Kiểm tra | Mong đợi | Thực tế |
|---|---|---|
| Số người chơi | Mỗi giờ | Chạy từ ngày 24/12; lượt đầu tiên bắt đầu lúc 00:05 và hoàn tất lúc 00:08 |
| Lần chạy 08:00 ngày 24/12 | Mọi bước thành công | Cửa hàng, đánh giá, IsThereAnyDeal và dbt thành công; dump lỗi |
| dbt | Không còn lỗi quyền sở hữu | 151/151 |
| Vào máy chủ | Session Manager, không cần SSH | Đã dùng ngày 24/12 |
| Quyền của pipeline | Tạm thời, từ instance role | Không lưu access key |
| Subnet riêng tư của database (5.3.1) | Không có tuyến tới internet gateway | Trong resource map, RDS-Pvt-rt không nối với gateway nào |
| Security group (5.3.2) | Chỉ mở 80 và 443 cho mọi người | 80 và 443 mở cho mọi người; 22 mở cho hai địa chỉ đơn; ảnh RDS không có cột nguồn |
| S3 gateway endpoint (5.3.3) | Available | Available; đã gắn vào bảng định tuyến công khai chiều 24/12, không có ảnh tuyến |
| Dữ liệu gốc trong S3 | Có file mới sau mỗi lần chạy | Bucket có các thư mục `source=…`; chưa kiểm tra file mới sau mỗi lần chạy |

## Hạn chế hiện tại

- Thiếu dữ liệu người chơi từ 17:08 ngày 18/12 đến lượt lấy đầu tiên ngày 24/12 (bắt đầu 00:05, hoàn tất 00:08), không lấy bù được.
- IGDB và SteamSpy chưa được thu thập.
- Chỉ số tăng trưởng 7 ngày cần 14 ngày dữ liệu.
- Pipeline vẫn đọc API key từ `.env.prod`. Key chưa có trong Parameter Store.
- Đầu trang web hiện nhãn Development, dù web chạy trên máy chủ production.
- `dump_core_marts` bị lỗi ngày 24/12, nhiều khả năng vì image dùng `pg_dump` 16 trong khi RDS chạy PostgreSQL 18.
