---
title: "[DRAFT] S3 Gateway Endpoint: đường riêng tới S3"
weight: 1
pre: "<b>3.1.</b> "
---

{{% notice warning %}}
**DRAFT.** Bài này chưa được đăng.
{{% /notice %}}

GamePulse thu thập dữ liệu của 1.000 game Steam. Pipeline được cấu hình để giữ mọi phản hồi gốc trong Amazon S3, nhờ đó có thể dựng lại các bảng phía sau. Từ đây có một câu hỏi đơn giản: dữ liệu đi từ máy chủ tới S3 bằng đường nào?

## Đường đi mặc định

Amazon S3 dùng địa chỉ công khai. Khi không có endpoint, máy chủ ở subnet công khai tới S3 qua internet gateway. Máy ở subnet riêng tư thì không tới được, trừ khi mạng có NAT gateway hoặc endpoint.

GamePulse không có NAT gateway. Dịch vụ này tính phí theo giờ, mà chỉ máy EC2 của nhóm cần gọi ra internet.

## Endpoint thay đổi điều gì

Gateway endpoint thêm một dòng vào bảng định tuyến. Dòng này nói rằng lưu lượng tới S3 trong region sẽ đi qua endpoint, không đi qua internet gateway. Ứng dụng không phải sửa gì, vì nó vẫn gọi địa chỉ S3 như cũ.

Gateway endpoint không tính phí. Với máy chủ ở subnet công khai của nhóm, lợi ích không nằm ở hoá đơn. Lợi ích là đường đi rõ ràng hơn và có thêm một chỗ để kiểm soát truy cập.

## Hai loại endpoint cho S3

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| Cách hoạt động | Một dòng trong bảng định tuyến | Một card mạng có địa chỉ riêng |
| Chi phí | Không tính phí | Tính theo giờ và theo dữ liệu |
| Dùng được từ ngoài VPC | Không | Có |

Một máy chủ trong một VPC chỉ cần loại đầu tiên.

## Ba lỗi dễ gặp

1. **Chọn nhầm bảng định tuyến.** Endpoint chỉ có tác dụng với subnet mà bảng định tuyến có chứa nó.
2. **Tưởng endpoint cấp quyền.** Instance role vẫn cần quyền với bucket.
3. **Thêm endpoint lúc đang tải file.** Kết nối S3 đang mở có thể bị ngắt khi tuyến thay đổi.

## Tình trạng trong GamePulse

Endpoint đã có, kiểu Gateway, trạng thái Available. Em gắn nó vào bảng định tuyến công khai chiều ngày 24/12/2026. Các bước nằm ở [Workshop 5.3.3]({{< relref "/5-workshop/3-vpc/3-s3-gateway-endpoint" >}}).

## Điều em rút ra

Trước khi thêm một dịch vụ mất phí vào mạng, hãy xem máy nào thật sự cần internet. Với nhóm em, câu trả lời là một máy, và điều đó làm cả thiết kế đơn giản hơn.
