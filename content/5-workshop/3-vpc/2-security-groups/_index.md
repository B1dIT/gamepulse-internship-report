---
title: "Security Groups"
weight: 2
pre: "<b>5.3.2.</b> "
---

A security group is a firewall around a resource. It blocks all inbound traffic except what its rules allow.

## Rules in GamePulse

| Group | Port | Source | Note |
|---|---|---|---|
| EC2, `launch-wizard-1` | 80, 443 | Anywhere | Website, handled by Caddy |
| EC2, `launch-wizard-1` | 22 | A few specific IP addresses | SSH stays open to these addresses. Session Manager itself needs no inbound port |
| RDS | 5432, PostgreSQL | Not shown in the screenshot | The source has not been confirmed |

## 1. Check the EC2 group

**Purpose.** Makes sure that only the website is open to the internet.

**Steps.**

1. Open **EC2**, select the instance and open the **Security** tab.
2. Read the **Inbound rules**.

{{< screenshot src="5-workshop/03-security-groups.png" caption="Inbound rules. Top: group launch-wizard-1, port 22 from two single addresses (hidden), ports 80 and 443 from 0.0.0.0/0. Bottom: one rule, PostgreSQL, TCP 5432" need="Needed: the inbound rules of the EC2 and RDS groups, showing ports and sources. Hide IDs and IP addresses." >}}

**Expected result.** Ports 80 and 443 are open. If port 22 is listed, its source should be as narrow as possible. In GamePulse, port 22 is open to two single addresses.

## 2. Check the RDS group

**Purpose.** Makes sure that the database accepts connections only from the application.

**Steps.**

1. Open **RDS**, select the database and open **Connectivity & security**.
2. Check **Publicly accessible**.
3. Open the security group and read its inbound rules.

{{< screenshot src="5-workshop/rds-connectivity.png" caption="RDS Connectivity & security: port 5432, zone ap-southeast-2b, security group rds-ec2-1, Publicly accessible: No" >}}

**Expected result.** **Publicly accessible** is **No**. The source of port 5432 should be the EC2 security group, not an address range.

**In GamePulse.** The screenshots show **Publicly accessible: No** and one inbound rule, PostgreSQL on TCP 5432. The source column is not in the screenshot, so the source is not confirmed here.

{{% notice tip %}}
Using a security group as the source is safer than an IP address. The rule stays correct even when the server gets a new address.
{{% /notice %}}
