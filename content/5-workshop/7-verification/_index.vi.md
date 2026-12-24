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

**Kết quả mong đợi.** `200 0`: trang tải được và chứng chỉ HTTPS hợp lệ.

## 2. Kiểm tra dữ liệu có mới không

**Mục đích.** Web vẫn có thể tải bình thường mà dữ liệu đã cũ, như trong các ngày 18 đến 24/12.

**Thao tác.**

1. Mở trang **Data Sources** của GamePulse.
2. So thời điểm cập nhật cuối của từng nguồn với lịch chạy.

{{< screenshot src="5-workshop/07-verification.png" caption="Hệ thống được kiểm tra sau khi bật pipeline" need="Ảnh cần có: trang Data Sources của GamePulse, thấy thời điểm cập nhật cuối của từng nguồn." >}}

**Kết quả mong đợi.** Dữ liệu người chơi cũ khoảng một giờ trở lại. Giá và đánh giá là của lần chạy 08:00 gần nhất. IGDB và SteamSpy chưa có dữ liệu.

## Danh sách kiểm tra

| Kiểm tra | Mong đợi | Thực tế |
|---|---|---|
| Số người chơi | Mỗi giờ | Chạy từ 00:05 ngày 24/12 |
| Lần chạy 08:00 ngày 24/12 | Mọi bước thành công | Cửa hàng, đánh giá, IsThereAnyDeal và dbt thành công; dump lỗi |
| dbt | Không còn lỗi quyền sở hữu | 151/151 |
| Vào máy chủ | Session Manager, không cần SSH | Đã dùng ngày 24/12 |
| Quyền của pipeline | Tạm thời, từ instance role | Không lưu access key |
| Subnet riêng tư của database (5.3.1) | Không có tuyến tới internet gateway | TODO |
| Security group (5.3.2) | Chỉ mở 80 và 443 cho mọi người | TODO |
| S3 gateway endpoint (5.3.3) | Available | TODO |
| Dữ liệu gốc trong S3 | Có file mới sau mỗi lần chạy | TODO |

## Hạn chế hiện tại

- Thiếu dữ liệu người chơi từ 17:08 ngày 18/12 đến 00:05 ngày 24/12, không lấy bù được.
- IGDB và SteamSpy chưa được thu thập.
- Chỉ số tăng trưởng 7 ngày cần 14 ngày dữ liệu.
- Pipeline vẫn đọc key từ `.env.prod`.
- `dump_core_marts` bị lỗi ngày 24/12.
