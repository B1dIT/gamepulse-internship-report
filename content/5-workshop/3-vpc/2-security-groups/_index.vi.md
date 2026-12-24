---
title: "Security group"
weight: 2
pre: "<b>5.3.2.</b> "
---

Security group là tường lửa bao quanh một tài nguyên. Nó chặn mọi lưu lượng đi vào, trừ những gì quy tắc cho phép.

## Quy tắc trong GamePulse

| Group | Cổng | Nguồn | Ghi chú |
|---|---|---|---|
| EC2, `launch-wizard-1` | 80, 443 | Mọi nơi | Trang web, do Caddy xử lý |
| EC2, `launch-wizard-1` | 22 | Một số địa chỉ IP cụ thể | SSH vẫn mở cho các địa chỉ này. Bản thân Session Manager không cần cổng inbound |
| RDS | 5432, PostgreSQL | Ảnh không có cột nguồn | Chưa xác nhận nguồn |

## 1. Kiểm tra group của EC2

**Mục đích.** Bảo đảm chỉ có trang web mở ra internet.

**Thao tác.**

1. Mở **EC2**, chọn máy chủ, vào tab **Security**.
2. Đọc phần **Inbound rules**.

{{< screenshot src="5-workshop/03-security-groups.png" caption="Quy tắc inbound. Trên: group launch-wizard-1, cổng 22 từ hai địa chỉ đơn (đã che), cổng 80 và 443 từ 0.0.0.0/0. Dưới: một quy tắc, PostgreSQL, TCP 5432" need="Ảnh cần có: quy tắc inbound của group EC2 và RDS, thấy cổng và nguồn. Che ID và địa chỉ IP." >}}

**Kết quả mong đợi.** Cổng 80 và 443 đang mở. Nếu có cổng 22, nguồn của nó nên hẹp nhất có thể. Trong GamePulse, cổng 22 mở cho hai địa chỉ đơn.

## 2. Kiểm tra group của RDS

**Mục đích.** Bảo đảm database chỉ nhận kết nối từ ứng dụng.

**Thao tác.**

1. Mở **RDS**, chọn database, vào **Connectivity & security**.
2. Xem mục **Publicly accessible**.
3. Mở security group và đọc quy tắc inbound.

{{< screenshot src="5-workshop/rds-connectivity.png" caption="Connectivity & security của RDS: cổng 5432, zone ap-southeast-2b, security group rds-ec2-1, Publicly accessible: No" >}}

**Kết quả mong đợi.** **Publicly accessible** là **No**. Nguồn của cổng 5432 nên là security group của EC2, không phải một dải địa chỉ.

**Trong GamePulse.** Ảnh cho thấy **Publicly accessible: No** và một quy tắc inbound, PostgreSQL trên TCP 5432. Ảnh không có cột nguồn, nên ở đây chưa xác nhận được nguồn.

{{% notice tip %}}
Dùng security group làm nguồn an toàn hơn dùng địa chỉ IP. Quy tắc vẫn đúng kể cả khi máy chủ đổi địa chỉ.
{{% /notice %}}
