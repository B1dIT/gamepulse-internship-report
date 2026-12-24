---
title: "Nhật ký công việc tuần 9"
weight: 9
pre: "<b>1.9.</b> "
---

**Thời gian:** 12/12/2026 – 18/12/2026

### Mục tiêu tuần 9:

- Thử các API nguồn và bắt đầu thu thập số người chơi mỗi giờ
- Hoàn thiện việc thu thập hằng ngày và các model dbt lớp core
- Xây các bảng marts và analytics-service
- Bàn giao dữ liệu cho việc triển khai

### Các công việc trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 1 | Viết kế hoạch phần dữ liệu và hướng dẫn cài đặt trên máy cá nhân | 17/12/2026 | 17/12/2026 | `656042b`, `f5aa2da` |
| 2 | Dựng phần nền của pipeline: cấu hình, HTTP client có giới hạn tốc độ và thử lại, lưu dữ liệu gốc, nạp dữ liệu và ghi lịch sử chạy | 17/12/2026 | 17/12/2026 | `b1e954d` |
| 3 | Gọi thử toàn bộ API nguồn với 5 game và lưu phản hồi làm dữ liệu kiểm thử | 17/12/2026 | 17/12/2026 | `52a2b85` |
| 4 | Chốt danh sách 1.000 game theo dõi; thêm collector người chơi mỗi giờ và bộ lập lịch | 17/12/2026 | 17/12/2026 | `3ea64bc`, `05f6a23` |
| 5 | Thêm các collector hằng ngày cho cửa hàng, đánh giá và giá | 17/12/2026 | 17/12/2026 | `06eb450` |
| 6 | Xây các model dbt staging, intermediate và core, sau đó là 11 bảng marts kèm kiểm thử dữ liệu | 17/12/2026 | 17/12/2026 | `44b9020`, `53b5de4` |
| 7 | Xây analytics-service với 7 endpoint chỉ đọc | 17/12/2026 | 17/12/2026 | `7a17213` |
| 8 | Kiểm tra end-to-end, rồi sửa hai quy tắc tính giá mà lần kiểm tra phát hiện | 17/12/2026 | 17/12/2026 | `1bea249`, `dde82d3`, `517dacb` |
| 9 | Thêm dashboard tiến độ và script cấp dữ liệu cho dashboard | 17/12/2026 | 17/12/2026 | `fafa08b` |
| 10 | Ghi nhận lần chạy hằng ngày đầu tiên theo lịch và sửa cấu hình dump bị thiếu | 18/12/2026 | 18/12/2026 | `2795314`, `f71d9d1` |
| 11 | Chuẩn bị bàn giao dữ liệu: bản dump đã kiểm tra, các bước khôi phục và số liệu quota API | 18/12/2026 | 18/12/2026 | `2591054` |

*Ngày và tham chiếu lấy theo commit Git của em.*

### Kết quả đạt được trong tuần 9:

- Theo dõi 1.000 game, thu thập được 24 giờ dữ liệu người chơi liên tục trên máy cá nhân.
- Đã xây 11 bảng marts. Lần kiểm tra ngày 17/12 chạy 110 kiểm thử dữ liệu: 109 đạt, 1 cảnh báo đã biết.
- analytics-service chạy với 7 endpoint chỉ đọc.
- Bản dump database đã được khôi phục thử thành công trước khi bàn giao.
