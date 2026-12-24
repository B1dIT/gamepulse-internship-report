---
title: "VPC"
weight: 3
pre: "<b>5.3.</b> "
---

VPC là mạng riêng bên trong AWS. Ở đây VPC tách ứng dụng, nơi người dùng bên ngoài truy cập được, khỏi database, nơi họ không truy cập được.

## 1. Tạo VPC, subnet và định tuyến

**Mục đích.** Workshop có mạng riêng. Các subnet riêng tư nằm ở hai Availability Zone, vì RDS subnet group cần ít nhất hai zone.

**Thao tác.**

1. Mở **VPC**, chọn **Create VPC**.
2. Chọn **VPC and more**. Nhập `gamepulse-workshop` làm name tag.
3. Đặt 2 Availability Zone, 2 public subnet và 2 private subnet.
4. Đặt **NAT gateways** là **None**, vì NAT gateway tính phí theo giờ. Đặt **VPC endpoints** là **None**.
5. Giữ bật cả hai tuỳ chọn DNS, rồi chọn **Create VPC**.

**Kết quả mong đợi.** Console báo mọi thành phần đã được tạo, gồm cả internet gateway và các bảng định tuyến.

## 2. Xem sơ đồ tài nguyên

**Mục đích.** Nhìn nhanh là biết subnet nào ra được internet.

**Thao tác.**

1. Mở VPC vừa tạo, chọn tab **Resource map**.
2. Lần theo các đường nối từ subnet tới bảng định tuyến và internet gateway.

{{< screenshot src="5-workshop/02-vpc-resource-map.png" caption="Sơ đồ tài nguyên VPC với các subnet và bảng định tuyến" >}}

**Kết quả mong đợi.** Subnet công khai nối tới internet gateway. Subnet riêng tư thì không.

## 3. Tạo security group

**Mục đích.** Ứng dụng nhận lưu lượng web. Database chỉ nhận kết nối PostgreSQL từ ứng dụng.

**Thao tác.**

1. Mở **Security groups**, chọn **Create security group**.
2. Tạo `gamepulse-workshop-app` trong VPC mới. Thêm quy tắc inbound **HTTP** và **HTTPS** từ **Anywhere-IPv4**.
3. Tạo `gamepulse-workshop-db` trong cùng VPC. Thêm một quy tắc inbound **PostgreSQL**, nguồn là security group của ứng dụng.
4. Không thêm quy tắc SSH vào group nào.

{{< screenshot src="5-workshop/03-security-groups.png" caption="Quy tắc inbound của security group ứng dụng và database" >}}

**Kết quả mong đợi.** Group ứng dụng mở cổng 80 và 443. Group database mở cổng 5432, chỉ cho group ứng dụng.
