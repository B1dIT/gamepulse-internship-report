---
title: "Kiến trúc và tổng quan"
weight: 1
pre: "<b>5.1.</b> "
---

GamePulse là nền tảng dữ liệu cho 1.000 game Steam, do nhóm 4 người xây dựng. Người dùng bên ngoài chỉ nên truy cập được trang web. Quản trị viên cần quản lý máy chủ mà không dùng khoá cố định.

## Kiến trúc

{{< screenshot src="2-proposal/architecture.png" caption="Kiến trúc GamePulse trên AWS Cloud, Asia Pacific (Sydney). Người dùng vào máy EC2 t3.small ở subnet công khai qua internet gateway (HTTPS 443, HTTP 80 chuyển hướng), tên miền qua DuckDNS. Máy chạy Docker Compose, gateway Caddy, các API Catalog, Analytics, Admin và pipeline Python (không bắt buộc). RDS PostgreSQL db.t4g.micro, Single-AZ, nằm ở subnet riêng tư, kết nối qua TCP 5432. GitHub Actions đẩy image lên GitHub Container Registry và deploy qua SSH cổng 22; máy chủ kéo image về. Ngoài VPC: IAM role (instance role), STS, Systems Manager qua HTTPS 443, S3 chứa dữ liệu gốc, CSV snapshot và kết quả truy vấn, Athena cùng Glue Data Catalog, cảnh báo CloudWatch gửi qua SNS, và AWS Budgets" >}}

| Thành phần | Trong GamePulse |
|---|---|
| Region | Sydney, `ap-southeast-2` |
| Mạng | VPC mặc định có sẵn trong tài khoản, `172.31.0.0/16`; nhóm không tạo VPC mới |
| Máy chủ | Một máy EC2 `t3.small` chạy Docker Compose |
| Database | RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ |
| Cổng vào | Tên miền DuckDNS, HTTPS qua Caddy |
| NAT gateway | Không có |

Sơ đồ vẽ theo kiến trúc của nhóm. Phần 5.3 có ảnh subnet, bảng định tuyến, security group và S3 gateway endpoint trên AWS Console.

## Các dịch vụ trong workshop

| Dịch vụ | Vai trò |
|---|---|
| Amazon VPC | Tách ứng dụng công khai khỏi database |
| AWS Systems Manager | Mở shell không cần SSH và lưu giá trị cấu hình |
| AWS STS | Cấp thông tin xác thực có thời hạn |

## Cách đọc các bước

Em làm trên AWS Console và Session Manager. CloudShell không dùng được vì tài khoản AWS đang chờ xác minh. Các giá trị như ID và địa chỉ đều được che hoặc thay bằng placeholder trong ngoặc nhọn.
