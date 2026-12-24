---
title: "Kiến trúc và tổng quan"
weight: 1
pre: "<b>5.1.</b> "
---

GamePulse là nền tảng dữ liệu cho 1.000 game Steam, do nhóm 4 người xây dựng. Người dùng bên ngoài chỉ nên truy cập được trang web. Quản trị viên cần quản lý máy chủ mà không dùng khoá cố định.

## Kiến trúc

{{< mermaid >}}
graph TB
  U[Người dùng web] -->|DuckDNS, HTTPS| CADDY
  ADMIN[Quản trị viên] --> SSM[Session Manager]
  SSM --> PIPE
  STS[AWS STS] -->|quyền tạm thời| PIPE
  subgraph PUB["Subnet công khai: EC2 t3.small, Docker Compose"]
    CADDY[Caddy] --> SVC["catalog, analytics, admin"]
    PIPE["pipeline, dbt"]
  end
  subgraph PRI["Subnet riêng tư"]
    RDS[(RDS PostgreSQL 18)]
  end
  SVC --> RDS
  PIPE --> RDS
{{< /mermaid >}}

| Thành phần | Trong GamePulse |
|---|---|
| Region | Sydney, `ap-southeast-2` |
| Máy chủ | Một máy EC2 `t3.small` chạy Docker Compose |
| Database | RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ |
| Cổng vào | Tên miền DuckDNS, HTTPS qua Caddy |
| NAT gateway | Không có |

Sơ đồ thể hiện mạng theo thiết kế. **TODO:** xác nhận các subnet bằng ảnh ở phần 5.3.

## Các dịch vụ trong workshop

| Dịch vụ | Vai trò |
|---|---|
| Amazon VPC | Tách ứng dụng công khai khỏi database |
| AWS Systems Manager | Mở shell không cần SSH và lưu giá trị cấu hình |
| AWS STS | Cấp thông tin xác thực có thời hạn |

## Cách đọc các bước

Em làm trên AWS Console và Session Manager. CloudShell không dùng được vì tài khoản AWS đang chờ xác minh. Các giá trị như ID và địa chỉ đều được che hoặc thay bằng placeholder trong ngoặc nhọn.
