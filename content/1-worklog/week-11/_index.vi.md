---
title: "Nhật ký công việc tuần 11"
weight: 11
pre: "<b>1.11.</b> "
---

**Thời gian:** 26/12/2026 – 01/01/2027

*Trang này là kế hoạch, viết ngày 24/12/2026. Các kết quả bên dưới là mục tiêu, chưa phải việc đã làm.*

### Mục tiêu tuần 11:

- Theo dõi pipeline chạy ổn định trên AWS
- Xử lý các vấn đề còn lại của phần dữ liệu
- Hoàn thiện và nộp báo cáo thực tập

### Các công việc dự kiến:

| STT | Công việc | Thời gian dự kiến | Trạng thái |
|---|---|---|---|
| 1 | Kiểm tra log pipeline và trang Data Sources mỗi ngày | 26/12/2026 – 01/01/2027 | Dự kiến |
| 2 | Sửa bước `dump_core_marts`: dùng `pg_dump` cùng phiên bản với PostgreSQL trên RDS | 26/12/2026 – 28/12/2026 | Dự kiến |
| 3 | Lưu API key vào Parameter Store dạng SecureString và kiểm tra quyền đọc từ EC2 | 26/12/2026 – 28/12/2026 | Dự kiến |
| 4 | Kiểm tra chỉ số review 7 ngày khi đã đủ dữ liệu | 31/12/2026 | Dự kiến |
| 5 | Hoàn thiện báo cáo, tự đánh giá và góp ý | 26/12/2026 – 31/12/2026 | Dự kiến |
| 6 | Bàn giao phần dữ liệu cho nhóm | 31/12/2026 – 01/01/2027 | Dự kiến |

### Kết quả dự kiến:

- Số người chơi về đều mỗi giờ, không có khoảng trống mới; lần chạy hằng ngày lúc 08:00 thành công.
- Bước `dump_core_marts` chạy thành công, và bản dump khôi phục được trên một database khác.
- API key nằm trong Parameter Store dạng SecureString, và instance role của EC2 đọc được.
- Chỉ số review 7 ngày có số liệu, hoặc ghi rõ lý do chưa có.
- Báo cáo hoàn chỉnh ở cả tiếng Anh và tiếng Việt, nộp đúng hạn.
- Nhóm nhận phần dữ liệu kèm hướng dẫn chạy, các hạn chế và việc còn lại.
