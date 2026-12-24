---
title: "Nhật ký công việc"
weight: 1
pre: "<b>1.</b> "
---

Nhật ký này chỉ mô tả những việc đối chiếu được với commit của chính tôi trong repo GamePulse. Phần còn lại ghi TODO.

## Công việc đã ghi nhận

Các commit của tôi nằm trong hai tuần theo lịch. **TODO:** khi xác nhận ngày bắt đầu thực tập, đối chiếu ra số thứ tự tuần rồi chuyển từng phần sang trang tuần tương ứng.

### 16–22/11/2026

| Ngày | Công việc | Commit |
|---|---|---|
| 19/11 | Tạo bộ khung dự án: tài liệu kiến trúc, script tạo schema database, phân quyền, danh mục chỉ số và cấu trúc thư mục cho pipeline, dbt và các service | `25465ff` |

### 14–20/12/2026

| Ngày | Công việc | Commit |
|---|---|---|
| 17/12 | Viết kế hoạch phần dữ liệu và hướng dẫn cài đặt trên máy cá nhân | `656042b`, `f5aa2da` |
| 17/12 | Dựng phần nền của pipeline: cấu hình, HTTP client có giới hạn tốc độ và thử lại, lưu dữ liệu gốc, nạp dữ liệu và ghi lịch sử chạy | `b1e954d` |
| 17/12 | Gọi thử toàn bộ API nguồn với 5 game và lưu phản hồi làm dữ liệu kiểm thử | `52a2b85` |
| 17/12 | Chốt danh sách 1.000 game theo dõi; thêm collector người chơi mỗi giờ và bộ lập lịch | `3ea64bc`, `05f6a23` |
| 17/12 | Thêm các collector hằng ngày cho cửa hàng, đánh giá và giá | `06eb450` |
| 17/12 | Xây các model dbt staging, intermediate và core, sau đó là 11 bảng marts kèm kiểm thử dữ liệu | `44b9020`, `53b5de4` |
| 17/12 | Xây analytics-service với 7 endpoint chỉ đọc | `7a17213` |
| 17/12 | Kiểm tra end-to-end, rồi sửa hai quy tắc tính giá mà lần kiểm tra phát hiện | `1bea249`, `dde82d3`, `517dacb` |
| 17/12 | Thêm dashboard tiến độ và script cấp dữ liệu cho dashboard | `fafa08b` |
| 18/12 | Ghi nhận lần chạy hằng ngày đầu tiên theo lịch và sửa cấu hình dump bị thiếu | `2795314`, `f71d9d1` |
| 18/12 | Chuẩn bị bàn giao dữ liệu: bản dump đã kiểm tra, các bước khôi phục và số liệu quota API | `2591054` |

## Các tuần

{{% children %}}
