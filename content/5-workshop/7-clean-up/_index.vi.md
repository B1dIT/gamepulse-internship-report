---
title: "Dọn dẹp"
weight: 7
pre: "<b>5.7.</b> "
---

Xoá tài nguyên theo đúng thứ tự này. Mỗi bước gỡ đi thứ mà bước sau phụ thuộc vào.

{{% notice warning %}}
Chỉ xoá những gì workshop này đã tạo. Không chạy các bước này trên hệ thống GamePulse thật, vì lịch sử người chơi mất đi thì không thu thập lại được.
{{% /notice %}}

## 1. Kiểm tra đúng đối tượng

**Mục đích.** Tránh xoá nhầm tài nguyên.

**Thao tác.** Đóng các phiên đang mở, rồi in ra tên ứng với các ID đã lưu.

```bash
echo "Project: $PROJECT"
aws ec2 describe-vpcs --vpc-ids "$VPC_ID" \
  --query "Vpcs[].Tags[?Key=='Name'].Value" --output text
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[].Instances[].Tags[?Key=='Name'].Value" --output text
```

**Kết quả mong đợi.** `gamepulse-workshop`, `gamepulse-workshop-vpc` và `gamepulse-workshop-app`. Nếu có tên nào khác, dừng lại ở đây.

## 2. Xoá máy chủ và parameter

**Mục đích.** Máy chủ đang dùng mạng và role, nên phải xoá trước. Việc này cũng dừng chi phí của máy.

**Thao tác.** Xoá máy chủ và chờ xoá xong.

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws ssm delete-parameter --name /gamepulse/workshop/demo
```

**Kết quả mong đợi.** Lệnh chờ kết thúc mà không báo lỗi.

## 3. Xoá mạng

**Mục đích.** Không còn gì dùng đến mạng này.

**Thao tác.** Xoá group database trước group ứng dụng mà nó tham chiếu. Sau đó xoá subnet, bảng định tuyến, internet gateway và VPC.

```bash
aws ec2 delete-security-group --group-id "$DB_SG"
aws ec2 delete-security-group --group-id "$APP_SG"

for SUBNET in "$PUBLIC_SUBNET" "$PRIVATE_SUBNET_A" "$PRIVATE_SUBNET_B"; do
  aws ec2 delete-subnet --subnet-id "$SUBNET"
done
aws ec2 delete-route-table --route-table-id "$PUBLIC_RT"
aws ec2 delete-route-table --route-table-id "$PRIVATE_RT"

aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"
aws ec2 delete-vpc --vpc-id "$VPC_ID"
```

**Kết quả mong đợi.** Không có lỗi. Nếu gặp `DependencyViolation`, chờ một phút rồi chạy lại lệnh bị lỗi.

## 4. Xoá IAM role

**Mục đích.** Bỏ những quyền không còn cần.

**Thao tác.** Gỡ policy, rồi xoá profile và cả hai role.

```bash
aws iam remove-role-from-instance-profile \
  --instance-profile-name "$PROJECT-ec2-profile" --role-name "$PROJECT-ec2-role"
aws iam delete-instance-profile --instance-profile-name "$PROJECT-ec2-profile"
aws iam detach-role-policy --role-name "$PROJECT-ec2-role" \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name "$PROJECT-ec2-role"

aws iam delete-role-policy --role-name "$PROJECT-viewer" --policy-name network-read-only
aws iam delete-role --role-name "$PROJECT-viewer"
```

**Kết quả mong đợi.** Không có lỗi.

## 5. Xác nhận

**Mục đích.** Bảo đảm không còn gì có thể bị tính phí.

**Thao tác.** Đếm tài nguyên còn lại. Chỉ chạy dòng cuối khi mọi số đếm là `0`, vì dòng này xoá luôn các ID đã lưu.

```bash
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=$PROJECT-vpc" --query 'length(Vpcs)'
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=$PROJECT-app" \
            "Name=instance-state-name,Values=pending,running,stopping,stopped" \
  --query 'length(Reservations)'
aws iam list-roles --query "length(Roles[?starts_with(RoleName, '$PROJECT')])"

rm -f ec2-trust.json viewer-policy.json ~/gamepulse-workshop.vars
```

{{< screenshot src="5-workshop/08-clean-up.png" caption="Không còn tài nguyên nào của workshop" >}}

**Kết quả mong đợi.** Cả ba số đếm là `0`.

## Nếu sau này ngừng hệ thống thật

Đây là kế hoạch, em chưa thực hiện:

1. Dừng pipeline để không còn gì ghi vào database.
2. Tạo snapshot RDS cuối cùng và một bản dump, rồi thử khôi phục bản dump.
3. Xoá máy EC2 và ổ đĩa, trả lại địa chỉ IP cố định nếu có.
4. Xoá database RDS, sau đó là subnet group và các security group.
5. Xoá parameter và IAM role, thu hồi API key.
6. Kiểm tra lại chi phí vào hôm sau.
