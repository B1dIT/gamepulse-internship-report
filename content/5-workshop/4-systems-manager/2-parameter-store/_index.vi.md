---
title: "Parameter Store"
weight: 2
pre: "<b>5.4.2.</b> "
---

Parameter Store giữ các giá trị cấu hình trong AWS. Giá trị kiểu `SecureString` được mã hoá.

{{% notice note %}}
**Trong GamePulse.** Hiện mới có hai parameter: `/gamepulse/prod/AWS_REGION` (String) và `/gamepulse/prod/SECRET_TEST` (SecureString), sửa lần cuối ngày 19/12/2026. API key chưa được lưu vào Parameter Store.
{{% /notice %}}

## 1. Tạo parameter

**Mục đích.** Bí mật có một chỗ lưu được bảo vệ, thay vì nằm rải rác trong tin nhắn và file.

**Thao tác.**

1. Trong **Systems Manager**, mở **Parameter Store**, chọn **Create parameter**.
2. Nhập tên nằm dưới một đường dẫn chung của dự án.
3. Chọn kiểu **SecureString**.
4. Dán giá trị rồi tạo parameter.

{{< screenshot src="5-workshop/parameter-store.png" caption="Parameter Store: /gamepulse/prod/AWS_REGION (String) và /gamepulse/prod/SECRET_TEST (SecureString), sửa ngày 19/12/2026" need="Ảnh cần có: danh sách parameter, thấy tên và kiểu SecureString, không có giá trị." >}}

**Kết quả mong đợi.** Parameter có trong danh sách với kiểu `SecureString`. Giá trị vẫn được ẩn.

## 2. Liệt kê mà không lộ giá trị

**Mục đích.** Biết đang có những gì mà không làm lộ bí mật.

**Thao tác.** Chạy lệnh này trong shell Session Manager. Lệnh không yêu cầu giải mã.

```bash
aws ssm get-parameters-by-path --region ap-southeast-2 \
  --path <PARAMETER_PATH> --recursive \
  --query 'Parameters[].[Name,Type,Version]' --output table
```

**Kết quả mong đợi.** Một bảng gồm tên, kiểu và phiên bản, không có giá trị.

## Hạn chế hiện tại trong GamePulse

Pipeline đọc API key từ file `.env.prod` trên máy chủ. Key chưa có trong Parameter Store. Bản đọc được duy nhất nằm trên máy chủ, nên phải giới hạn người vào được máy.

Hướng cải thiện là lưu key vào Parameter Store dạng `SecureString`, nạp khi container khởi động, và chỉ cho instance role đọc đường dẫn riêng của dự án.
