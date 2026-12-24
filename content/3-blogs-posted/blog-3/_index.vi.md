---
title: "[DRAFT] AWS STS: quyền truy cập có hạn"
weight: 3
pre: "<b>3.3.</b> "
---

{{% notice warning %}}
**DRAFT.** Bài này chưa được đăng.
{{% /notice %}}

Chương trình nào dùng AWS cũng phải chứng minh nó là ai. Cách nhanh nhất là tạo một access key rồi đặt vào file cấu hình. Cách này chạy được, và chạy được nhiều năm, kể cả với người đã chép trộm key. Pipeline của GamePulse không làm vậy. Nó không có AWS access key nào.

## Quyền truy cập có thời hạn

AWS Security Token Service, gọi tắt là STS, cấp thông tin xác thực có hạn dùng. Nó gồm ba phần: key ID, secret và session token. Hết hạn thì không dùng được nữa.

| | Access key | Quyền tạm thời |
|---|---|---|
| Thời hạn | Không có | Vài phút đến vài giờ |
| Nơi lưu | Trong file, do người giữ | Không ai phải lưu |
| Gia hạn | Làm bằng tay | Tự động khi dùng instance role |

## Pipeline lấy quyền thế nào

1. Máy EC2 có một IAM role.
2. STS cấp quyền tạm thời cho role đó.
3. Máy chủ đưa quyền này cho các chương trình chạy trên máy.
4. AWS SDK tự tìm thấy và gia hạn kịp lúc.

Trong code không có gì về thông tin xác thực, nên không có gì để lộ trong Git.

## Cách kiểm tra

Một lệnh là đủ để xem danh tính đang dùng:

```bash
aws sts get-caller-identity --query Arn --output text
```

Trên máy chủ có role, câu trả lời chứa `assumed-role`. Câu trả lời cũng chứa Account ID, nên phải che trước khi chia sẻ ảnh. Trên máy chủ GamePulse, em gọi cùng hàm này bằng boto3 trong container pipeline; [Workshop 5.5]({{< relref "/5-workshop/5-sts" >}}) có hướng dẫn.

## Điều STS không giải quyết được

- **Key của dịch vụ khác.** Steam và IsThereAnyDeal có key riêng, và vẫn phải lưu chúng ở đâu đó.
- **Role có quá nhiều quyền.** Quyền tạm thời mà quá rộng thì vẫn nguy hiểm khi còn hạn.
- **Quyền trong database.** Ngày 24/12, dbt của nhóm báo lỗi vì 11 view thuộc user database khác. Việc này do PostgreSQL quyết định, role của AWS không thay đổi được.

## Điều em rút ra

Key an toàn nhất là key không tồn tại. Khi một chương trình chạy trên AWS, giờ em tìm cách dùng role trước, và nghĩ tới access key sau cùng.
