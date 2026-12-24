---
title: "S3 Gateway Endpoint"
weight: 3
pre: "<b>5.3.3.</b> "
---

S3 gateway endpoint cho VPC một đường riêng tới Amazon S3, nên lưu lượng này không cần đi qua internet gateway. Endpoint không tính phí.

{{% notice note %}}
**TODO:** xác nhận bằng ảnh rằng endpoint đã được tạo trong VPC của GamePulse hay chưa. Trước khi có ảnh, trang này chỉ là hướng dẫn.
{{% /notice %}}

## 1. Tạo endpoint

**Mục đích.** Thêm đường riêng tới S3.

**Thao tác.**

1. Mở **VPC**, vào **Endpoints**, chọn **Create endpoint**.
2. Chọn **AWS services**, rồi chọn dịch vụ có tên kết thúc bằng `.s3` và kiểu **Gateway**.
3. Chọn VPC của GamePulse và bảng định tuyến mà subnet của EC2 đang dùng.
4. Giữ policy full access cho lần thử đầu, rồi tạo endpoint.

{{< screenshot src="5-workshop/s3-gateway-endpoint.png" caption="S3 gateway endpoint trên VPC console" need="Ảnh cần có: endpoint trên VPC console, thấy kiểu Gateway và trạng thái Available. Che các ID." >}}

**Kết quả mong đợi.** Endpoint có trạng thái **Available**.

## 2. Kiểm tra tuyến

**Mục đích.** Endpoint chỉ có tác dụng với subnet mà bảng định tuyến có chứa nó.

**Thao tác.**

1. Mở bảng định tuyến của subnet EC2.
2. Ở tab **Routes**, tìm đích bắt đầu bằng `pl-`.

**Kết quả mong đợi.** Dòng `pl-`, đại diện cho các địa chỉ của S3, có target bắt đầu bằng `vpce-`.

## Cần biết

- Endpoint chỉ tới được S3 trong cùng region.
- Kết nối S3 đang mở có thể bị ngắt khi tuyến thay đổi. Nên làm lúc không có file nào đang tải lên.
- Endpoint không cấp quyền truy cập. Instance role vẫn cần quyền với bucket.
- Có thể dùng endpoint policy chặt hơn để chỉ cho phép bucket của dự án.
