---
title: "VPC"
weight: 3
pre: "<b>5.3.</b> "
---

A VPC is a private network inside AWS. Here it separates the application, which the public can reach, from the database, which it cannot.

## 1. Create the VPC

**Purpose.** Gives the workshop its own network, apart from other resources.

**Steps.** Create the VPC and turn on DNS hostnames.

```bash
save VPC_ID "$(aws ec2 create-vpc --cidr-block "$VPC_CIDR" \
  --tag-specifications "ResourceType=vpc,Tags=[{Key=Name,Value=$PROJECT-vpc}]" \
  --query Vpc.VpcId --output text)"

aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames Value=true
```

**Expected result.** `echo "$VPC_ID"` prints an ID that starts with `vpc-`.

## 2. Create the subnets

**Purpose.** The application goes in the public subnet. The two private subnets are in different Availability Zones because an RDS subnet group needs at least two.

**Steps.** Create one public and two private subnets.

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

**Expected result.** Three subnets exist: `public-a`, `private-a` and `private-b`.

## 3. Add routing

**Purpose.** Only the public subnet should have a path to the internet.

**Steps.** Create an internet gateway and two route tables. Only the public one gets a default route.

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

{{< screenshot src="5-workshop/02-vpc-resource-map.png" caption="VPC resource map with subnets and route tables" >}}

**Expected result.** The public route table has a default route. The private one keeps only the local VPC route.

## 4. Create the security groups

**Purpose.** The application accepts web traffic. The database accepts PostgreSQL traffic only from the application.

**Steps.** Create both groups and their inbound rules.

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

{{< screenshot src="5-workshop/03-security-groups.png" caption="Inbound rules of the application and database security groups" >}}

**Expected result.** The application group opens ports 80 and 443. The database group opens port 5432 to the application group only. Port 22 is closed in both.
