---
title: "VPC"
weight: 3
pre: "<b>5.3.</b> "
---

VPC là mạng riêng bên trong AWS. Ở đây VPC tách ứng dụng, nơi người dùng bên ngoài truy cập được, khỏi database, nơi họ không truy cập được.

## 1. Tạo VPC

**Mục đích.** Workshop có mạng riêng, không lẫn với tài nguyên khác.

**Thao tác.** Tạo VPC và bật DNS hostname.

```bash
save VPC_ID "$(aws ec2 create-vpc --cidr-block "$VPC_CIDR" \
  --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=$PROJECT-vpc}]" \
  --query Vpc.VpcId --output text)"

aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames Value=true
```

**Kết quả mong đợi.** `echo "$VPC_ID"` in ra một ID bắt đầu bằng `vpc-`.

## 2. Tạo các subnet

**Mục đích.** Ứng dụng nằm ở subnet công khai. Hai subnet riêng tư nằm ở hai Availability Zone khác nhau, vì RDS subnet group cần ít nhất hai zone.

**Thao tác.** Tạo một subnet công khai và hai subnet riêng tư.

```bash
read -r AZ_A AZ_B <<< "$(aws ec2 describe-availability-zones \
  --filters Name=zone-type,Values=availability-zone \
  --query 'AvailabilityZones[0:2].ZoneName' --output text)"

make_subnet() {
  aws ec2 create-subnet --vpc-id "$VPC_ID" --cidr-block "$1" --availability-zone "$2" \
    --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$PROJECT-$3}]" \
    --query Subnet.SubnetId --output text
}

save PUBLIC_SUBNET "$(make_subnet "$PUBLIC_CIDR" "$AZ_A" public-a)"
save PRIVATE_SUBNET_A "$(make_subnet "$PRIVATE_A_CIDR" "$AZ_A" private-a)"
save PRIVATE_SUBNET_B "$(make_subnet "$PRIVATE_B_CIDR" "$AZ_B" private-b)"
```

**Kết quả mong đợi.** Có ba subnet: `public-a`, `private-a` và `private-b`.

## 3. Thêm định tuyến

**Mục đích.** Chỉ subnet công khai có đường ra internet.

**Thao tác.** Tạo internet gateway và hai bảng định tuyến. Chỉ bảng công khai có tuyến mặc định.

```bash
save IGW_ID "$(aws ec2 create-internet-gateway \
  --tag-specifications "ResourceType=internet-gateway,Tags=[{Key=Name,Value=$PROJECT-igw}]" \
  --query InternetGateway.InternetGatewayId --output text)"
aws ec2 attach-internet-gateway --vpc-id "$VPC_ID" --internet-gateway-id "$IGW_ID"

make_rt() {
  aws ec2 create-route-table --vpc-id "$VPC_ID" \
    --tag-specifications "ResourceType=route-table,Tags=[{Key=Name,Value=$PROJECT-$1}]" \
    --query RouteTable.RouteTableId --output text
}
save PUBLIC_RT "$(make_rt public)"
save PRIVATE_RT "$(make_rt private)"

aws ec2 create-route --route-table-id "$PUBLIC_RT" \
  --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID"
aws ec2 associate-route-table --route-table-id "$PUBLIC_RT" --subnet-id "$PUBLIC_SUBNET"
aws ec2 associate-route-table --route-table-id "$PRIVATE_RT" --subnet-id "$PRIVATE_SUBNET_A"
aws ec2 associate-route-table --route-table-id "$PRIVATE_RT" --subnet-id "$PRIVATE_SUBNET_B"
```

{{< screenshot src="5-workshop/02-vpc-resource-map.png" caption="Sơ đồ tài nguyên VPC với các subnet và bảng định tuyến" >}}

**Kết quả mong đợi.** Bảng công khai có một tuyến mặc định. Bảng riêng tư chỉ giữ tuyến nội bộ trong VPC.

## 4. Tạo security group

**Mục đích.** Ứng dụng nhận lưu lượng web. Database chỉ nhận kết nối PostgreSQL từ ứng dụng.

**Thao tác.** Tạo hai group cùng quy tắc inbound.

```bash
save APP_SG "$(aws ec2 create-security-group --vpc-id "$VPC_ID" \
  --group-name "$PROJECT-app" --description "GamePulse application" \
  --query GroupId --output text)"
save DB_SG "$(aws ec2 create-security-group --vpc-id "$VPC_ID" \
  --group-name "$PROJECT-db" --description "GamePulse database" \
  --query GroupId --output text)"

for PORT in 80 443; do
  aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
    --protocol tcp --port "$PORT" --cidr 0.0.0.0/0
done

aws ec2 authorize-security-group-ingress --group-id "$DB_SG" \
  --protocol tcp --port 5432 --source-group "$APP_SG"
```

{{< screenshot src="5-workshop/03-security-groups.png" caption="Quy tắc inbound của security group ứng dụng và database" >}}

**Kết quả mong đợi.** Group ứng dụng mở cổng 80 và 443. Group database mở cổng 5432, chỉ cho group ứng dụng. Cả hai đều không mở cổng 22.
