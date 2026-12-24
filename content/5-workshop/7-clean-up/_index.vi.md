---
title: "Dọn dẹp"
weight: 7
pre: "<b>5.7.</b> "
---

Xoá tài nguyên theo đúng thứ tự này. Mỗi bước gỡ đi thứ mà bước sau phụ thuộc vào. Em chưa thực hiện việc dọn dẹp; trang này chỉ ghi các bước.

{{% notice warning %}}
Chỉ xoá tài nguyên có `gamepulse-workshop` trong tên. Không làm các bước này trên hệ thống GamePulse thật, vì lịch sử người chơi mất đi thì không thu thập lại được.
{{% /notice %}}

## 1. Xoá máy chủ

**Mục đích.** Máy chủ đang dùng mạng và role, nên phải xoá trước. Việc này cũng dừng chi phí của máy.

**Thao tác.**

1. Đóng các phiên đang mở.
2. Trong **EC2**, chọn `gamepulse-workshop-app` và xem lại tên một lần nữa.
3. Chọn **Instance state**, rồi **Terminate instance**.

**Kết quả mong đợi.** Trạng thái chuyển thành **Terminated**. Chờ đến lúc đó rồi mới làm bước sau.

## 2. Xoá parameter

**Mục đích.** Bỏ giá trị dùng thử.

**Thao tác.** Trong **Parameter Store**, xoá `/gamepulse/workshop/demo`.

**Kết quả mong đợi.** Parameter không còn trong danh sách.

## 3. Xoá security group

**Mục đích.** Group database tham chiếu tới group ứng dụng, nên phải xoá trước.

**Thao tác.**

1. Xoá `gamepulse-workshop-db`.
2. Xoá `gamepulse-workshop-app`.

**Kết quả mong đợi.** Không còn group nào trong danh sách. Nếu không xoá được, kiểm tra máy chủ đã xoá xong chưa.

## 4. Xoá VPC

**Mục đích.** Không còn gì dùng đến mạng này.

**Thao tác.**

1. Trong **VPC**, chọn `gamepulse-workshop-vpc` rồi chọn **Delete VPC**.
2. Đọc danh sách những thứ sẽ bị xoá cùng, rồi xác nhận.

**Kết quả mong đợi.** VPC, các subnet, bảng định tuyến và internet gateway đều đã xoá.

## 5. Xoá role

**Mục đích.** Bỏ những quyền không còn cần.

**Thao tác.** Trong **IAM**, xoá role `gamepulse-workshop-ec2-role`.

**Kết quả mong đợi.** Role không còn trong danh sách.

## 6. Xác nhận

**Mục đích.** Bảo đảm không còn gì có thể bị tính phí.

**Thao tác.**

1. Trong **EC2**, xem lại instance, volume và Elastic IP ở region Sydney.
2. Hôm sau, xem chi phí trong **Billing and Cost Management**.

**Kết quả mong đợi.** Không còn tài nguyên nào của workshop và không có chi phí mới.

## Nếu sau này ngừng hệ thống thật

Đây là kế hoạch, em chưa thực hiện:

1. Dừng pipeline để không còn gì ghi vào database.
2. Tạo snapshot RDS cuối cùng và một bản dump, rồi thử khôi phục bản dump.
3. Xoá máy EC2 và ổ đĩa, trả lại địa chỉ IP cố định nếu có.
4. Xoá database RDS, sau đó là subnet group và các security group.
5. Xoá parameter và IAM role, thu hồi API key.
6. Kiểm tra lại chi phí vào hôm sau.
