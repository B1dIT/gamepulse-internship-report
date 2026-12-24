---
title: "VPC"
weight: 3
pre: "<b>5.3.</b> "
---

A VPC is a private network inside AWS. Here it separates the application, which the public can reach, from the database, which it cannot.

## 1. Create the VPC, subnets and routes

**Purpose.** Gives the workshop its own network. The private subnets are in two Availability Zones because an RDS subnet group needs at least two.

**Steps.**

1. Open **VPC**, then choose **Create VPC**.
2. Choose **VPC and more**. Enter `gamepulse-workshop` as the name tag.
3. Set 2 Availability Zones, 2 public subnets and 2 private subnets.
4. Set **NAT gateways** to **None**, because a NAT gateway is charged by the hour. Set **VPC endpoints** to **None**.
5. Keep both DNS options on, then choose **Create VPC**.

**Expected result.** The console reports that every item was created, including an internet gateway and the route tables.

## 2. Check the resource map

**Purpose.** Shows at a glance which subnets can reach the internet.

**Steps.**

1. Open the new VPC and choose the **Resource map** tab.
2. Follow the lines from the subnets to the route tables and the internet gateway.

{{< screenshot src="5-workshop/02-vpc-resource-map.png" caption="VPC resource map with subnets and route tables" >}}

**Expected result.** The public subnets lead to the internet gateway. The private subnets do not.

## 3. Create the security groups

**Purpose.** The application accepts web traffic. The database accepts PostgreSQL traffic only from the application.

**Steps.**

1. Open **Security groups** and choose **Create security group**.
2. Create `gamepulse-workshop-app` in the new VPC. Add inbound rules for **HTTP** and **HTTPS** from **Anywhere-IPv4**.
3. Create `gamepulse-workshop-db` in the same VPC. Add one inbound rule for **PostgreSQL**, with the application security group as its source.
4. Do not add a rule for SSH to either group.

{{< screenshot src="5-workshop/03-security-groups.png" caption="Inbound rules of the application and database security groups" >}}

**Expected result.** The application group opens ports 80 and 443. The database group opens port 5432 to the application group only.
