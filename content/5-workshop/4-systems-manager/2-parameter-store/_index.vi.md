---
title: "Parameter Store"
weight: 2
pre: "<b>5.4.2.</b> "
---

Parameter Store giữ các giá trị cấu hình trong AWS. Giá trị kiểu `SecureString` được mã hoá.

{{% notice note %}}
**TODO:** xác nhận bằng ảnh những parameter nào đã được tạo cho GamePulse. Trước khi có ảnh, trang này chỉ là hướng dẫn.
{{% /notice %}}

## 1. Tạo parameter

**Mục đích.** Bí mật có một chỗ lưu được bảo vệ, thay vì nằm rải rác trong tin nhắn và file.

**Thao tác.**

1. Trong **Systems Manager**, mở **Parameter Store**, chọn **Create parameter**.
2. Nhập tên nằm dưới một đường dẫn chung của dự án.
3. Chọn kiểu **SecureString**.
4. Dán giá trị rồi tạo parameter.

{{< screenshot src="5-workshop/parameter-store.png" caption="Danh sách parameter với tên và kiểu" need="Ảnh cần có: danh sách parameter, thấy tên và kiểu SecureString, không có giá trị." >}}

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

Pipeline vẫn đọc key từ file `.env.prod` trên máy chủ. Parameter Store là nơi lưu các giá trị ở dạng mã hoá. Như vậy trên máy chủ vẫn có một bản đọc được, nên phải giới hạn người vào được máy.

Bước cải thiện tiếp theo là nạp giá trị từ Parameter Store khi container khởi động, và chỉ cho instance role đọc đường dẫn riêng của dự án.
