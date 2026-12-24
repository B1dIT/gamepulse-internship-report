---
title: "S3 Gateway Endpoint"
weight: 3
pre: "<b>5.3.3.</b> "
---

S3 gateway endpoint cho VPC một đường riêng tới Amazon S3, nên lưu lượng này không cần đi qua internet gateway. Endpoint không tính phí.

{{% notice note %}}
**Trong GamePulse.** Endpoint đã có, kiểu **Gateway**, trạng thái **Available**. Em đã gắn endpoint vào bảng định tuyến công khai chiều ngày 24/12/2026.
{{% /notice %}}

## 1. Tạo endpoint

**Mục đích.** Thêm đường riêng tới S3.

**Thao tác.**

1. Mở **VPC**, vào **Endpoints**, chọn **Create endpoint**.
2. Chọn **AWS services**, rồi chọn dịch vụ có tên kết thúc bằng `.s3` và kiểu **Gateway**.
3. Chọn VPC mặc định mà GamePulse đang dùng và bảng định tuyến mà subnet của EC2 đang dùng.
4. Giữ policy full access cho lần thử đầu, rồi tạo endpoint.

{{< screenshot src="5-workshop/s3-gateway-endpoint.png" caption="VPC endpoint gamepulse-s3-endpoi… kiểu Gateway, trạng thái Available, dịch vụ com.amazonaws.ap-southeast-2.s3" need="Ảnh cần có: endpoint trên VPC console, thấy kiểu Gateway và trạng thái Available. Che các ID." >}}

**Kết quả mong đợi.** Endpoint có trạng thái **Available**.

{{< screenshot src="5-workshop/endpoint-route-tables.png" caption="Manage route tables của endpoint: đã chọn bảng định tuyến công khai (Main: Yes, 3 subnet), không chọn RDS-Pvt-rt. Ảnh chụp trước khi bấm Modify route tables" >}}

## 2. Kiểm tra tuyến

**Mục đích.** Endpoint chỉ có tác dụng với subnet mà bảng định tuyến có chứa nó.

**Thao tác.**

1. Mở bảng định tuyến của subnet EC2.
2. Ở tab **Routes**, tìm đích bắt đầu bằng `pl-`.

**Kết quả mong đợi.** Dòng `pl-`, đại diện cho các địa chỉ của S3, có target bắt đầu bằng `vpce-`.

Ảnh bảng định tuyến ở [5.3.1]({{< relref "/5-workshop/3-vpc/1-subnets-route-tables" >}}) được chụp trước khi gắn endpoint, nên chưa có tuyến này. Báo cáo không có ảnh tuyến sau khi gắn.

## Cần biết

- Endpoint chỉ tới được S3 trong cùng region.
- Kết nối S3 đang mở có thể bị ngắt khi tuyến thay đổi. Nên làm lúc không có file nào đang tải lên.
- Endpoint không cấp quyền truy cập. Instance role vẫn cần quyền với bucket.
- Có thể dùng endpoint policy chặt hơn để chỉ cho phép bucket của dự án.
