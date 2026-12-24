---
title: "Chuẩn bị"
weight: 2
pre: "<b>5.2.</b> "
---

## Cần có

- Một tài khoản AWS được phép dùng để thử nghiệm
- IAM user hoặc role có quyền quản lý EC2, VPC, IAM role và Systems Manager, đồng thời gọi được `sts:AssumeRole`. Không dùng user root, vì root không thể assume role.

{{% notice warning %}}
Làm trong môi trường thử nghiệm, không làm trên tài nguyên production của GamePulse. Che Account ID, địa chỉ IP và access key trong mọi ảnh chụp trước khi đăng.
{{% /notice %}}

## Chi phí

Máy EC2, ổ đĩa và địa chỉ IPv4 công khai có thể bị tính phí khi còn tồn tại. Nên làm xong bước dọn dẹp ngay trong ngày. **TODO:** ghi lại chi phí thực tế.

## 1. Mở CloudShell

**Mục đích.** CloudShell có sẵn AWS CLI và plugin Session Manager, nên không phải cài gì thêm.

**Thao tác.** Đăng nhập AWS console, chọn **Asia Pacific (Sydney)** rồi mở CloudShell.

{{< screenshot src="5-workshop/01-cloudshell.png" caption="CloudShell mở tại region Sydney" >}}

**Kết quả mong đợi.** Dấu nhắc lệnh hiện ra và console đang ở region Sydney.

## 2. Đặt các biến

**Mục đích.** Các lệnh sau dùng lại những giá trị này, nên tên và dải địa chỉ luôn thống nhất.

**Thao tác.** Chọn một dải địa chỉ riêng cho VPC và ba dải nhỏ hơn nằm trong đó, không chồng lấn nhau. VPC `/16` với các subnet `/24` là đủ. Thay bốn placeholder trước khi chạy.

```bash
export AWS_PAGER=""
VARS=~/gamepulse-workshop.vars
save() { export "$1=$2"; echo "export $1=\"$2\"" >> "$VARS"; }

save AWS_REGION ap-southeast-2
save PROJECT gamepulse-workshop
save VPC_CIDR "<VPC_CIDR>"
save PUBLIC_CIDR "<PUBLIC_SUBNET_CIDR>"
save PRIVATE_A_CIDR "<PRIVATE_SUBNET_A_CIDR>"
save PRIVATE_B_CIDR "<PRIVATE_SUBNET_B_CIDR>"
```

Hàm `save` cũng ghi từng giá trị vào file. Nếu CloudShell khởi động lại, khôi phục bằng:

```bash
export AWS_PAGER=""
VARS=~/gamepulse-workshop.vars
save() { export "$1=$2"; echo "export $1=\"$2\"" >> "$VARS"; }
source "$VARS"
```

**Kết quả mong đợi.** `echo "$PROJECT"` in ra `gamepulse-workshop`.
