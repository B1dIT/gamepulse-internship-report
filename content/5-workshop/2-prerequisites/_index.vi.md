---
title: "Chuẩn bị"
weight: 2
pre: "<b>5.2.</b> "
---

## Cần có

- Một tài khoản AWS được phép dùng để thử nghiệm
- IAM user hoặc role có quyền quản lý EC2, VPC, IAM role và Systems Manager
- Một trình duyệt web. Mọi bước đều dùng AWS Console và Session Manager.

{{% notice warning %}}
Làm trong môi trường thử nghiệm, không làm trên tài nguyên production của GamePulse. Che Account ID, địa chỉ IP và access key trong mọi ảnh chụp trước khi đăng.
{{% /notice %}}

## Chi phí

Máy EC2, ổ đĩa và địa chỉ IPv4 công khai có thể bị tính phí khi còn tồn tại. Nên làm xong bước dọn dẹp ngay trong ngày. **TODO:** ghi lại chi phí thực tế.

## 1. Chọn region

**Mục đích.** Tài nguyên ở các region khác nhau không thấy nhau, nên phải tạo tất cả ở cùng một nơi.

**Thao tác.**

1. Đăng nhập AWS Console.
2. Ở menu region góc trên bên phải, chọn **Asia Pacific (Sydney)**, `ap-southeast-2`.

**Kết quả mong đợi.** Menu region hiện **Sydney**. Nên nhìn lại chỗ này trước mỗi bước.

## 2. Thống nhất cách đặt tên

**Mục đích.** Tên rõ ràng giúp dễ tìm và tránh xoá nhầm.

**Thao tác.** Dùng các tên sau cho những bước tiếp theo.

| Tài nguyên | Tên |
|---|---|
| VPC | `gamepulse-workshop-vpc` |
| Security group ứng dụng | `gamepulse-workshop-app` |
| Security group database | `gamepulse-workshop-db` |
| Role của máy chủ | `gamepulse-workshop-ec2-role` |
| Máy EC2 | `gamepulse-workshop-app` |
| Parameter | `/gamepulse/workshop/demo` |

**Kết quả mong đợi.** Mọi tài nguyên của workshop đều có `gamepulse-workshop` hoặc `/gamepulse/workshop` trong tên.
