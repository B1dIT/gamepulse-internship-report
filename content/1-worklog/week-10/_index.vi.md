---
title: "Nhật ký công việc tuần 10"
weight: 10
pre: "<b>1.10.</b> "
---

**Thời gian:** 19/12/2026 – 25/12/2026

### Mục tiêu tuần 10:

- Bật pipeline trên AWS để web có dữ liệu mới trở lại
- Làm cho các lần chạy dbt theo lịch thành công trên Amazon RDS

### Các công việc trong tuần:

| STT | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
|---|---|---|---|---|
| 1 | Vào máy EC2 bằng Session Manager, build image pipeline và bật pipeline (00:03, giờ Việt Nam) | 24/12/2026 | 24/12/2026 | [Workshop 5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) |
| 2 | Sửa lỗi dbt `must be owner of view` bằng cách chuyển 11 view khôi phục từ dump từ `postgres` sang `pipeline` | 24/12/2026 | 24/12/2026 | [Workshop 5.6.2]({{< relref "/5-workshop/6-data-pipeline/2-fix-view-ownership" >}}) |
| 3 | Kiểm tra lần chạy hằng ngày đầu tiên trên AWS (08:00) | 24/12/2026 | 24/12/2026 | [Workshop 5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) |
| 4 | TODO: việc khác trong tuần | TODO | TODO | TODO |

### Kết quả đạt được trong tuần 10:

- Việc thu thập số người chơi chạy lại ngày 24/12: lượt đầu tiên bắt đầu lúc 00:05 và hoàn tất lúc 00:08. Trước đó dữ liệu đứng yên từ 18/12 vì thiếu image pipeline và API key.
- dbt chạy thành công từ 02:20 ngày 24/12.
- Lần chạy hằng ngày đầu tiên lúc 08:00 ngày 24/12 đều thành công: cửa hàng 1.000, đánh giá 1.010, IsThereAnyDeal 1.005, dbt 151/151.
- Bước cuối của lần chạy này, `dump_core_marts`, bị lỗi. Chưa rõ nguyên nhân, và web không bị ảnh hưởng.
- Pipeline gọi AWS bằng quyền tạm thời của instance role, không lưu access key nào.
- Dữ liệu người chơi từ 17:08 ngày 18/12 đến lượt lấy đầu tiên ngày 24/12 (bắt đầu 00:05, hoàn tất 00:08) bị thiếu và không lấy bù được.
