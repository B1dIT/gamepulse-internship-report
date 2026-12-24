---
title: "Subnet và bảng định tuyến"
weight: 1
pre: "<b>5.3.1.</b> "
---

Subnet là công khai khi bảng định tuyến của nó gửi lưu lượng internet tới internet gateway. Không có tuyến đó thì subnet là riêng tư.

GamePulse dùng VPC mặc định có sẵn trong tài khoản AWS, dải `172.31.0.0/16`. Nhóm không tạo VPC mới.

## 1. Đọc sơ đồ tài nguyên

**Mục đích.** Nhìn nhanh là thấy subnet, bảng định tuyến và gateway nối với nhau ra sao.

**Thao tác.**

1. Mở **VPC**, vào **Your VPCs**, chọn VPC mặc định mà GamePulse đang dùng.
2. Mở tab **Resource map**.
3. Lần theo đường nối từ từng subnet tới bảng định tuyến và gateway.

{{< screenshot src="5-workshop/02-vpc-resource-map.png" caption="Resource map của VPC: sáu subnet ở ba zone, hai bảng định tuyến (một bảng là RDS-Pvt-rt) và một internet gateway, nối với bảng định tuyến còn lại" need="Ảnh cần có: tab Resource map của VPC GamePulse, thấy subnet, bảng định tuyến và gateway. Che các ID." >}}

**Kết quả mong đợi.** Theo thiết kế, subnet của máy EC2 nối tới internet gateway, còn subnet của database thì không.

## 2. Kiểm tra các tuyến

**Mục đích.** Bảng định tuyến mới quyết định subnet có công khai hay không, tên gọi thì không.

**Thao tác.**

1. Mở **Route tables**, chọn lần lượt từng bảng.
2. Ở tab **Routes**, tìm đích `0.0.0.0/0`.
3. Ở tab **Subnet associations**, xem subnet nào dùng bảng này.

{{< screenshot src="5-workshop/route-table-public.png" caption="Các route của bảng định tuyến công khai: 0.0.0.0/0 tới internet gateway và 172.31.0.0/16 tới local, đều Active. Ảnh chụp trước khi gắn S3 gateway endpoint vào bảng này, nên chưa có tuyến pl-… tới vpce-…" >}}

**Kết quả mong đợi.** Chỉ bảng định tuyến công khai có tuyến này, và đích của nó là internet gateway.

## Vì sao không có NAT gateway

NAT gateway giúp máy trong subnet riêng tư gọi ra internet, và tính phí theo giờ. Trong GamePulse, chỉ máy EC2 cần gọi ra internet, và máy này nằm ở subnet công khai. Database không cần việc đó. Vì vậy bỏ NAT gateway giúp tiết kiệm mà không mất chức năng nào.
