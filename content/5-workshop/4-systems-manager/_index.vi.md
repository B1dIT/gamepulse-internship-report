---
title: "Systems Manager"
weight: 4
pre: "<b>5.4.</b> "
---

Agent của Systems Manager trên máy chủ tự tạo kết nối HTTPS đi ra tới AWS, nên không cần mở cổng inbound nào.

## 1. Tạo role cho máy chủ

**Mục đích.** Agent cần quyền để làm việc với Systems Manager. Role cấp quyền này mà không phải lưu khoá nào.

**Thao tác.**

1. Mở **IAM**, vào **Roles**, chọn **Create role**.
2. Chọn **AWS service** và use case **EC2**.
3. Chọn policy `AmazonSSMManagedInstanceCore`.
4. Đặt tên role là `gamepulse-workshop-ec2-role` rồi tạo.

**Kết quả mong đợi.** Role xuất hiện trong danh sách. Console cũng tự tạo instance profile mà EC2 cần.

## 2. Khởi chạy máy chủ

**Mục đích.** Có một máy để quản trị. Amazon Linux 2023 đã có sẵn agent và AWS CLI.

**Thao tác.**

1. Mở **EC2**, chọn **Launch instance**. Đặt tên `gamepulse-workshop-app`.
2. Chọn **Amazon Linux 2023** và `t3.micro`.
3. Ở **Key pair**, chọn **Proceed without a key pair**.
4. Ở **Network settings**, chọn VPC của workshop, một subnet công khai, bật (**Enable**) địa chỉ IP công khai và chọn group `gamepulse-workshop-app`.
5. Ở **Advanced details**, chọn role ở bước 1 làm instance profile và đặt phiên bản metadata là **V2 only**.
6. Chọn **Launch instance**.

**Kết quả mong đợi.** Máy ở trạng thái **Running** và qua các bước status check.

## 3. Kiểm tra máy đã được quản lý

**Mục đích.** Xác nhận agent, role và mạng đều hoạt động.

**Thao tác.**

1. Mở **Systems Manager**, vào **Fleet Manager**.
2. Tìm máy chủ trong danh sách managed node.

{{< screenshot src="5-workshop/04-managed-node.png" caption="Máy chủ ở trạng thái Online trong Systems Manager" optional="true" >}}

**Kết quả mong đợi.** Ping status là **Online**. Có thể mất vài phút.

## 4. Mở phiên làm việc

**Mục đích.** Có shell ngay trên trình duyệt mà không cần SSH.

**Thao tác.**

1. Trong **EC2**, chọn máy chủ rồi chọn **Connect**.
2. Mở tab **Session Manager**, chọn **Connect**.
3. Chạy `whoami`.

{{< screenshot src="5-workshop/05-session-manager.png" caption="Shell Session Manager trên máy chủ" >}}

**Kết quả mong đợi.** Shell mở ra và `whoami` in ra `ssm-user`.

## 5. Chạy lệnh từ xa

**Mục đích.** Tiện cho việc ngắn và tự động hoá, không cần mở shell.

**Thao tác.**

1. Trong **Systems Manager**, mở **Run Command**, chọn **Run command**.
2. Chọn document `AWS-RunShellScript`.
3. Nhập lệnh `uptime` và chọn máy chủ làm đích.
4. Chọn **Run** rồi mở phần output.

**Kết quả mong đợi.** Trạng thái là **Success** và output cho biết máy đã chạy bao lâu.

## 6. Lưu một giá trị cấu hình

**Mục đích.** Parameter Store lưu giá trị kiểu `SecureString` ở dạng mã hoá.

**Thao tác.** Trong **Systems Manager**, mở **Parameter Store** và tạo `/gamepulse/workshop/demo` với kiểu **SecureString** và một giá trị tự nghĩ ra. Sau đó chạy lệnh này trong phiên ở bước 4:

```bash
aws ssm get-parameter --region ap-southeast-2 --name /gamepulse/workshop/demo \
  --query 'Parameter.[Name,Type,Version]' --output table
```

**Kết quả mong đợi.** Bảng hiện tên, kiểu `SecureString` và phiên bản. Bản thân giá trị không bị in ra.

{{% notice note %}}
`AmazonSSMManagedInstanceCore` cho phép máy chủ đọc parameter trong toàn tài khoản. Khi chạy production, nên dùng policy riêng chỉ giới hạn ở đường dẫn của ứng dụng, ví dụ `/gamepulse/prod/*`.
{{% /notice %}}

## Trong GamePulse: bật pipeline ngày 24/12/2026

Trước đó web đứng ở dữ liệu ngày 18/12, vì máy chủ thiếu image pipeline và API key. Lúc 00:03 ngày 24/12 (giờ Việt Nam), em làm các việc sau:

1. Vào máy EC2 bằng Session Manager.
2. Build image pipeline ngay trên máy chủ.
3. Bật pipeline bằng Docker Compose.

Lượt số người chơi đầu tiên về lúc 00:05. Sau đó pipeline lấy số người chơi mỗi giờ. Lúc 08:00 là lần chạy hằng ngày đầu tiên: các bước cửa hàng, đánh giá, giá và cả 151 bước dbt đều thành công. Chỉ bước cuối `dump_core_marts` bị lỗi, xem phần [Kiểm tra]({{< relref "/5-workshop/6-verification" >}}).

Pipeline đọc API key từ file `.env.prod` trên máy chủ. Parameter Store là nơi lưu các key này ở dạng mã hoá; pipeline chưa đọc trực tiếp từ đó.
