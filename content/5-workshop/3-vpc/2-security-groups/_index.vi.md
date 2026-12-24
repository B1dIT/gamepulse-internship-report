---
title: "Security group"
weight: 2
pre: "<b>5.3.2.</b> "
---

Security group là tường lửa bao quanh một tài nguyên. Nó chặn mọi lưu lượng đi vào, trừ những gì quy tắc cho phép.

## Quy tắc theo thiết kế

| Group | Cổng | Nguồn | Lý do |
|---|---|---|---|
| EC2 | 80, 443 | Mọi nơi | Trang web, do Caddy xử lý |
| EC2 | 22 | Không cần | Session Manager thay cho SSH |
| RDS | 5432 | Security group của EC2 | Chỉ ứng dụng cần tới database |

## 1. Kiểm tra group của EC2

**Mục đích.** Bảo đảm chỉ có trang web mở ra internet.

**Thao tác.**

1. Mở **EC2**, chọn máy chủ, vào tab **Security**.
2. Đọc phần **Inbound rules**.

{{< screenshot src="5-workshop/03-security-groups.png" caption="Quy tắc inbound của các security group" need="Ảnh cần có: quy tắc inbound của group EC2 và RDS, thấy cổng và nguồn. Che ID và địa chỉ IP." >}}

**Kết quả mong đợi.** Cổng 80 và 443 đang mở. Nếu có cổng 22, nguồn của nó nên hẹp nhất có thể.

## 2. Kiểm tra group của RDS

**Mục đích.** Bảo đảm database chỉ nhận kết nối từ ứng dụng.

**Thao tác.**

1. Mở **RDS**, chọn database, vào **Connectivity & security**.
2. Xem mục **Publicly accessible**.
3. Mở security group và đọc quy tắc inbound.

**Kết quả mong đợi.** **Publicly accessible** là **No**. Cổng 5432 có nguồn là security group của EC2, không phải một dải địa chỉ.

{{% notice tip %}}
Dùng security group làm nguồn an toàn hơn dùng địa chỉ IP. Quy tắc vẫn đúng kể cả khi máy chủ đổi địa chỉ.
{{% /notice %}}
