---
title: "[DRAFT] Quản lý máy chủ mà không cần SSH"
weight: 2
pre: "<b>3.2.</b> "
---

{{% notice warning %}}
**DRAFT.** Bài này chưa được đăng.
{{% /notice %}}

Quá nửa đêm ngày 24/12/2026, web GamePulse vẫn hiện dữ liệu của ngày 18/12. Máy chủ chưa có image pipeline và thiếu API key. Em phải vào máy chủ để bật pipeline, và em làm việc đó mà không dùng SSH.

## Vì sao không dùng SSH

SSH dùng tốt, nhưng kéo theo ba việc. Phải có người giữ private key an toàn. Phải mở cổng 22 cho ai đó. Khi một thành viên rời nhóm, phải gỡ key của họ khỏi máy chủ.

## Session Manager hoạt động thế nào

Một agent trên máy chủ tự kết nối ra AWS qua HTTPS rồi chờ. Khi em chọn **Connect** trên console, AWS kiểm tra quyền IAM của em, rồi nối trình duyệt với kết nối đó.

| | SSH | Session Manager |
|---|---|---|
| Cổng inbound | 22 | Không có |
| Ai được vào | Người giữ key | Người có quyền IAM |
| Thu hồi quyền | Sửa trên máy chủ | Đổi quyền IAM |

Máy chủ cần ba thứ: agent, một instance role có đúng policy, và đường ra tới AWS.

## Em đã dùng nó để làm gì

1. Mở phiên lúc 00:03.
2. Build image pipeline ngay trên máy chủ.
3. Bật pipeline.

Lượt lấy số người chơi đầu tiên bắt đầu lúc 00:05 và hoàn tất lúc 00:08. CloudShell khi đó không dùng được vì tài khoản đang chờ xác minh, nên có shell ngay trên trình duyệt càng quan trọng.

## Giữ bí mật

Systems Manager còn có Parameter Store, nơi lưu giá trị ở dạng mã hoá. GamePulse mới bắt đầu. Parameter Store hiện có hai giá trị, không giá trị nào là API key. Pipeline đọc key từ một file trên máy chủ. Chuyển key sang Parameter Store là bước cải thiện tiếp theo.

## Điều em rút ra

Session Manager giải quyết việc vào máy chủ, nhưng không báo cho ai biết dữ liệu đã ngừng. Khoảng trống từ 18 đến 24/12 không lấp lại được, vì Steam chỉ cho biết số người chơi hiện tại. Có cánh cửa tốt thì vẫn cần chuông báo động.
