---
title: "Dọn dẹp"
weight: 8
pre: "<b>5.8.</b> "
---

{{% notice warning %}}
**Em chưa thực hiện phần này.** GamePulse vẫn đang chạy, và trang này chỉ là hướng dẫn cho lúc nhóm ngừng hệ thống. Lịch sử người chơi mất đi thì không thu thập lại được, nên cả nhóm phải đồng ý trước.
{{% /notice %}}

## 1. Dừng pipeline

**Mục đích.** Không được có gì ghi vào database trong lúc sao lưu.

**Thao tác.** Dừng service pipeline bằng Docker Compose.

```bash
docker compose -f docker-compose.prod.yml --env-file .env.prod stop pipeline
```

**Kết quả mong đợi.** Container pipeline đã dừng.

## 2. Sao lưu dữ liệu

**Mục đích.** Đây là cơ hội cuối để giữ lại lịch sử người chơi.

**Thao tác.**

1. Tạo snapshot cuối cùng của database RDS.
2. Xuất một bản dump bằng client cùng phiên bản PostgreSQL.
3. Khôi phục bản dump trên một database khác để chắc là dùng được.

**Kết quả mong đợi.** Bản khôi phục có số dòng bằng bản gốc.

## 3. Xoá máy chủ

**Mục đích.** Máy chủ phụ thuộc vào mạng và role, nên phải xoá trước.

**Thao tác.**

1. Terminate máy EC2.
2. Xoá ổ đĩa còn sót lại.
3. Trả lại địa chỉ Elastic IP, nếu có.
4. Gỡ bản ghi DuckDNS.

**Kết quả mong đợi.** Không còn máy, ổ đĩa hay địa chỉ nào.

## 4. Xoá database

**Mục đích.** Database đang dùng subnet riêng tư và security group của nó.

**Thao tác.**

1. Xoá database RDS và giữ lại snapshot cuối.
2. Xoá subnet group.

**Kết quả mong đợi.** Chỉ còn snapshot. Snapshot vẫn tính phí cho đến khi bị xoá.

## 5. Xoá tài nguyên mạng đã tạo thêm

**Mục đích.** Không còn gì dùng đến chúng. VPC là VPC mặc định của tài khoản nên giữ lại.

**Thao tác.**

1. Xoá S3 gateway endpoint.
2. Xoá security group của RDS, rồi tới group EC2 mà nó tham chiếu.
3. Không xoá VPC mặc định và những gì có sẵn trong đó. Chỉ xoá tài nguyên nhóm đã tạo thêm.

**Kết quả mong đợi.** Tài nguyên nhóm tạo thêm đã được xoá, VPC mặc định vẫn còn.

## 6. Gỡ quyền truy cập

**Mục đích.** Quyền và key cũ là một rủi ro.

**Thao tác.**

1. Xoá các parameter của dự án.
2. Xoá instance role và các role khác của dự án.
3. Thu hồi key của Steam và IsThereAnyDeal.

**Kết quả mong đợi.** Key cũ không còn dùng được.

## 7. Kiểm tra lưu trữ và chi phí

**Mục đích.** S3, log và snapshot còn nguyên cho đến khi bị xoá.

**Thao tác.**

1. Quyết định giữ hay xoá bucket S3 và các log group.
2. Xem chi phí vào hôm sau và xem lại vào cuối tháng.

**Kết quả mong đợi.** Không có khoản phí bất ngờ nào.
