---
title: "Subnets and Route Tables"
weight: 1
pre: "<b>5.3.1.</b> "
---

A subnet is public when its route table sends internet traffic to an internet gateway. Without that route, it is private.

## 1. Read the resource map

**Purpose.** Shows at a glance how subnets, route tables and gateways are connected.

**Steps.**

1. Open **VPC**, then **Your VPCs**, and select the GamePulse VPC.
2. Open the **Resource map** tab.
3. Follow the line from each subnet to its route table and gateway.

{{< screenshot src="5-workshop/02-vpc-resource-map.png" caption="VPC resource map with subnets and route tables" need="Needed: the Resource map tab of the GamePulse VPC, showing subnets, route tables and gateways. Hide IDs." >}}

**Expected result.** By design, the subnet of the EC2 instance leads to an internet gateway and the database subnets do not.

## 2. Check the routes

**Purpose.** The route table is what makes a subnet public, whatever its name says.

**Steps.**

1. Open **Route tables** and select each table in turn.
2. In the **Routes** tab, look for the destination `0.0.0.0/0`.
3. In the **Subnet associations** tab, see which subnets use the table.

**Expected result.** Only the public route table has this route, and its target is an internet gateway.

## Why there is no NAT gateway

A NAT gateway lets private servers call the internet, and it is charged by the hour. In GamePulse only the EC2 instance calls the internet, and it is in the public subnet. The database does not need to. Leaving out the NAT gateway saves money without losing a function.
