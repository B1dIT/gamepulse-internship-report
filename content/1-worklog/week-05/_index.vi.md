---
title: "Nhật ký công việc tuần 5"
weight: 5
pre: "<b>1.5.</b> "
---

**Thời gian:** 14/11/2026 – 20/11/2026

### Mục tiêu tuần 5:

- Chốt phạm vi và người dùng của dự án GamePulse
- Chọn nguồn dữ liệu và kiểm tra giới hạn của từng nguồn
- Thiết kế kiến trúc, database và luồng dữ liệu trước khi viết code
- Dựng cấu trúc chung cho repo

### Các công việc trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 1 | Xác định bài toán, người dùng, các use case và phạm vi bản đầu tiên: 1.000 game Steam | 18/11/2026 | 18/11/2026 | Tài liệu kế hoạch dự án |
| 2 | So sánh các nguồn dữ liệu Steam, IsThereAnyDeal, IGDB, SteamSpy và RAWG; ghi lại giới hạn gọi và điều khoản sử dụng | 18/11/2026 | 18/11/2026 | Tài liệu của từng API |
| 3 | Tìm hiểu credit và chi phí EC2, RDS trên AWS; đặt nguyên tắc không phát sinh chi phí ngoài credit | 18/11/2026 | 19/11/2026 | [AWS Free Tier](https://aws.amazon.com/free/) |
| 4 | Thiết kế kiến trúc và schema database, gồm lịch sử giá dạng SCD Type 2 và user riêng cho từng service | 18/11/2026 | 18/11/2026 | Tài liệu kế hoạch dự án |
| 5 | Thiết kế pipeline, danh mục chỉ số, 11 bảng marts và lộ trình phát triển | 19/11/2026 | 19/11/2026 | Tài liệu kế hoạch dự án |
| 6 | Tạo bộ khung repo: script tạo schema, phân quyền, danh mục chỉ số và thư mục cho pipeline, dbt, các service | 19/11/2026 | 19/11/2026 | `25465ff` |

*Mục 6 lấy ngày theo commit Git; các mục còn lại theo nhật ký quyết định của dự án.*

### Kết quả đạt được trong tuần 5:

- Chốt được phạm vi, nguồn dữ liệu và phân công trong nhóm trước khi viết code.
- Mỗi chỉ số được phân loại rõ: lấy từ nguồn, tự tính hay ước tính.
- Repo có cấu trúc thống nhất, tài liệu kiến trúc và script database để cả nhóm cùng dùng.
