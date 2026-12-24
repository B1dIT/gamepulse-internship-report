---
title: "Security Groups"
weight: 2
pre: "<b>5.3.2.</b> "
---

A security group is a firewall around a resource. It blocks all inbound traffic except what its rules allow.

## Intended rules

| Group | Port | Source | Reason |
|---|---|---|---|
| EC2 | 80, 443 | Anywhere | Website, handled by Caddy |
| EC2 | 22 | None needed | Session Manager replaces SSH |
| RDS | 5432 | EC2 security group | Only the application needs the database |

## 1. Check the EC2 group

**Purpose.** Makes sure that only the website is open to the internet.

**Steps.**

1. Open **EC2**, select the instance and open the **Security** tab.
2. Read the **Inbound rules**.

{{< screenshot src="5-workshop/03-security-groups.png" caption="Inbound rules of the security groups" need="Needed: the inbound rules of the EC2 and RDS groups, showing ports and sources. Hide IDs and IP addresses." >}}

**Expected result.** Ports 80 and 443 are open. If port 22 is listed, its source should be as narrow as possible.

## 2. Check the RDS group

**Purpose.** Makes sure that the database accepts connections only from the application.

**Steps.**

1. Open **RDS**, select the database and open **Connectivity & security**.
2. Check **Publicly accessible**.
3. Open the security group and read its inbound rules.

**Expected result.** **Publicly accessible** is **No**. Port 5432 has the EC2 security group as its source, not an address range.

{{% notice tip %}}
Using a security group as the source is safer than an IP address. The rule stays correct even when the server gets a new address.
{{% /notice %}}
