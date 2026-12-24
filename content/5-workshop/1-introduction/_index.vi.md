---
title: "Giới thiệu"
weight: 1
pre: "<b>5.1.</b> "
---

GamePulse gồm một ứng dụng web và một database PostgreSQL. Người dùng bên ngoài chỉ nên truy cập được ứng dụng web. Quản trị viên và quy trình triển khai cũng cần quyền truy cập, nhưng không dùng khoá cố định và không mở cổng SSH.

## Kiến trúc

{{< mermaid >}}
graph TB
  U[Người dùng web] --> IGW[Internet gateway]
  ADMIN[Quản trị viên] --> SSM[Systems Manager]
  GH[GitHub Actions] --> STS[AWS STS]
  STS --> SSM
  subgraph VPC
    subgraph Subnet công khai
      EC2[EC2: ứng dụng]
    end
    subgraph Subnet riêng tư
      RDS[(PostgreSQL)]
    end
  end
  IGW --> EC2
  SSM -.- EC2
  EC2 --> RDS
{{< /mermaid >}}

## Vai trò của từng dịch vụ

| Dịch vụ | Vai trò trong workshop |
|---|---|
| Amazon VPC | Tách ứng dụng công khai khỏi mạng riêng của database |
| AWS Systems Manager | Mở shell, chạy lệnh và lưu cấu hình mà không cần mở SSH |
| AWS STS | Cấp thông tin xác thực có thời hạn |

## Liên hệ với hệ thống GamePulse thật

| Hệ thống thật | Workshop này |
|---|---|
| Region Sydney, EC2 `t3.small` chạy Docker Compose | Region Sydney, EC2 `t3.micro`, không cài ứng dụng |
| RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ | Subnet riêng tư và security group sẵn sàng cho database |
| Dùng Session Manager để bật pipeline | Dùng Session Manager để mở shell |
| Pipeline dùng instance role | Kiểm tra instance role bằng STS |

Phần ghi **Trong GamePulse** kể lại việc đã làm trên hệ thống thật. Các bước còn lại thuộc môi trường thực hành.

## Những gì sẽ dựng

- Một VPC có hai subnet công khai và hai subnet riêng tư
- Security group cho ứng dụng và cho database
- Một máy EC2 được quản lý qua Systems Manager
- Một instance role, quyền tạm thời của role được kiểm tra bằng STS

Các bước dùng AWS Console và shell của Session Manager. Không cần CloudShell hay SSH.

Workshop chuẩn bị sẵn mạng riêng cho database nhưng không tạo database RDS, để chi phí thấp và dễ dọn dẹp.
