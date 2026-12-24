---
title: "Nhật ký công việc tuần 10"
weight: 10
pre: "<b>1.10.</b> "
---

**Thời gian:** 19/12/2026 – 25/12/2026

### Mục tiêu tuần 10:

- Bật pipeline trên AWS để web có dữ liệu mới trở lại
- Làm cho các lần chạy dbt theo lịch thành công trên Amazon RDS
- Hoàn thành phần VPC, Systems Manager và STS
- Dựng website báo cáo thực tập

### Các công việc trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 1 | Tìm nguyên nhân web đứng dữ liệu từ 18/12: máy chủ chưa có image pipeline và thiếu API key | 23/12/2026 | 23/12/2026 | [Workshop 5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) |
| 2 | Vào máy EC2 bằng Session Manager, build image và bật pipeline (00:03, giờ Việt Nam) | 23/12/2026 | 24/12/2026 | [Workshop 5.4.1]({{< relref "/5-workshop/4-systems-manager/1-session-manager" >}}) |
| 3 | Kiểm tra pipeline dùng quyền tạm thời của instance role qua AWS STS | 24/12/2026 | 24/12/2026 | [Workshop 5.5.2]({{< relref "/5-workshop/5-sts/2-verify-role" >}}) |
| 4 | Tìm nguyên nhân lỗi dbt `must be owner of view` và chuẩn bị lệnh sửa cho 11 view; anh Kiên chạy lệnh trên RDS, em kiểm tra lại log | 24/12/2026 | 24/12/2026 | [Workshop 5.6.2]({{< relref "/5-workshop/6-data-pipeline/2-fix-view-ownership" >}}) |
| 5 | Kiểm tra lần chạy hằng ngày đầu tiên trên AWS (08:00) | 24/12/2026 | 24/12/2026 | [Workshop 5.7]({{< relref "/5-workshop/7-verification" >}}) |
| 6 | Rà soát subnet, route table và security group; gắn S3 gateway endpoint vào route table công khai | 24/12/2026 | 24/12/2026 | [Workshop 5.3]({{< relref "/5-workshop/3-vpc" >}}) |
| 7 | Dựng website báo cáo bằng Hugo, chọn và che thông tin nhạy cảm trong ảnh | 24/12/2026 | 24/12/2026 | [Hugo](https://gohugo.io/documentation/) |

### Kết quả đạt được trong tuần 10:

- Việc thu thập số người chơi chạy lại ngày 24/12: lượt đầu tiên bắt đầu lúc 00:05 và hoàn tất lúc 00:08.
- dbt chạy thành công từ 02:20 ngày 24/12.
- Lần chạy hằng ngày đầu tiên lúc 08:00 ngày 24/12 lấy đủ dữ liệu: cửa hàng 1.000, đánh giá 1.010, IsThereAnyDeal 1.005, dbt 151/151.
- Pipeline gọi AWS bằng quyền tạm thời của instance role, không lưu access key nào.

### Vấn đề còn lại:

- Bước cuối của lần chạy hằng ngày, `dump_core_marts`, bị lỗi. Nguyên nhân nhiều khả năng là image dùng `pg_dump` 16 trong khi RDS chạy PostgreSQL 18. Web không bị ảnh hưởng.
- Dữ liệu người chơi từ 17:08 ngày 18/12 đến lượt lấy đầu tiên ngày 24/12 (bắt đầu 00:05, hoàn tất 00:08) bị thiếu và không lấy bù được.
