---
title: "Chuẩn bị"
weight: 2
pre: "<b>5.2.</b> "
---

## Cần có

- Một tài khoản AWS bạn được phép dùng để thử nghiệm
- IAM user hoặc role có quyền quản lý EC2, VPC, IAM role và Systems Manager, đồng thời gọi được `sts:AssumeRole`. Không dùng user root, vì root không thể assume role.
- AWS CloudShell mở tại **Asia Pacific (Sydney)**, `ap-southeast-2`. CloudShell có sẵn AWS CLI và plugin Session Manager.

## Chi phí

Máy EC2, ổ đĩa và địa chỉ IPv4 công khai có thể bị tính phí trong lúc tồn tại. Hãy làm xong bước dọn dẹp ngay trong ngày. **TODO:** ghi lại chi phí thực tế.

## Đặt các biến

Chọn một dải địa chỉ riêng cho VPC và ba dải nhỏ hơn nằm trong đó, không chồng lấn nhau. VPC `/16` với các subnet `/24` là đủ. Thay bốn placeholder trước khi chạy.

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

{{% notice warning %}}
Che Account ID, địa chỉ IP công khai và access key trong mọi ảnh chụp trước khi đăng.
{{% /notice %}}

{{< screenshot src="5-workshop/01-cloudshell.png" caption="CloudShell mở tại region Sydney" >}}
