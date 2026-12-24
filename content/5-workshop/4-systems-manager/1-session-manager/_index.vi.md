---
title: "Session Manager"
weight: 1
pre: "<b>5.4.1.</b> "
---

Agent trên máy chủ tự kết nối ra AWS qua HTTPS. Vì kết nối bắt đầu từ bên trong, không cần mở cổng inbound nào.

## 1. Kiểm tra điều kiện

**Mục đích.** Session Manager chỉ chạy khi agent, role và mạng đều sẵn sàng.

**Thao tác.**

1. Trong **EC2**, chọn máy chủ và xem máy đã có IAM role chưa.
2. Kiểm tra role có policy `AmazonSSMManagedInstanceCore`.
3. Trong **Systems Manager**, mở **Fleet Manager** và tìm máy chủ.

{{< screenshot src="5-workshop/04-managed-node.png" caption="Máy chủ trong Fleet Manager" optional="true" need="Ảnh cần có: Fleet Manager, thấy ping status. Che ID máy và địa chỉ IP." >}}

**Kết quả mong đợi.** Máy chủ có trong danh sách và ping status là **Online**.

## 2. Mở phiên làm việc

**Mục đích.** Có shell ngay trên trình duyệt mà không cần SSH key.

**Thao tác.**

1. Trong **EC2**, chọn máy chủ rồi chọn **Connect**.
2. Mở tab **Session Manager**, chọn **Connect**.
3. Chạy `whoami`.

{{< screenshot src="5-workshop/05-session-manager.png" caption="Shell Session Manager trên máy chủ" need="Ảnh cần có: shell Session Manager sau khi chạy whoami. Che ID máy và tên tài khoản." >}}

**Kết quả mong đợi.** Shell mở ra trên trình duyệt và `whoami` in ra `ssm-user`.

## Trong GamePulse

Em dùng cách này lúc 00:03 ngày 24/12/2026 (giờ Việt Nam) để bật pipeline. Phần [5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) kể lại việc đó.

## Nếu nút Connect bị mờ

| Nguyên nhân | Cách xử lý |
|---|---|
| Agent chưa kết nối | Chờ vài phút rồi tải lại trang |
| Máy chưa có role, hoặc role thiếu policy | Nhờ người phụ trách IAM gắn thêm |
| Máy không ra được AWS | Kiểm tra quy tắc outbound và tuyến mặc định |
