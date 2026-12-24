---
title: "Chuẩn bị"
weight: 2
pre: "<b>5.2.</b> "
---

## Cần có

- Quyền vào tài khoản AWS bằng danh tính IAM riêng, không dùng user root
- Quyền xem VPC và EC2, dùng Session Manager và Parameter Store
- Một máy EC2 có instance role và một database RDS. Trong nhóm em, anh Kiên phụ trách EC2, RDS và IAM.
- Mã nguồn GamePulse và Docker trên máy chủ
- API key của Steam và IsThereAnyDeal

{{% notice warning %}}
Các bước này chạm vào hệ thống đang hoạt động. Đọc hết từng bước rồi mới chạy. Không để lộ key, mật khẩu, Account ID hay địa chỉ IP trong ảnh chụp.
{{% /notice %}}

## 1. Chọn region

**Mục đích.** Tài nguyên ở region khác không hiện ra, nên chọn nhầm region sẽ tưởng là thiếu tài nguyên.

**Thao tác.**

1. Đăng nhập AWS Console.
2. Ở menu region, chọn **Asia Pacific (Sydney)**.

**Kết quả mong đợi.** Menu region hiện **Sydney**.

## Chi phí

Workshop không thêm máy chủ nào. S3 gateway endpoint và parameter loại standard không tính phí. Phần [Bản đề xuất]({{< relref "/2-proposal" >}}) có ước tính cho toàn hệ thống; hiện chưa có hoá đơn thật.
