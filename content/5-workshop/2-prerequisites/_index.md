---
title: "Prerequisites"
weight: 2
pre: "<b>5.2.</b> "
---

## What you need

- An AWS account you are allowed to test in
- An IAM user or role that can manage EC2, VPC, IAM roles and Systems Manager
- A web browser. All steps use the AWS Console and Session Manager.

{{% notice warning %}}
Use a test environment, not the production GamePulse resources. Hide account IDs, IP addresses and access keys in every screenshot before publishing it.
{{% /notice %}}

## Cost

The EC2 instance, its disk and its public IPv4 address can be charged while they exist. Finish the clean-up step on the same day. **TODO:** record the actual cost.

## 1. Choose the region

**Purpose.** Resources in different regions cannot see each other, so everything must be created in one place.

**Steps.**

1. Sign in to the AWS Console.
2. In the region menu at the top right, choose **Asia Pacific (Sydney)**, `ap-southeast-2`.

**Expected result.** The region menu shows **Sydney**. Check it again before each step.

## 2. Agree on the names

**Purpose.** Clear names make the resources easy to find and safe to delete.

**Steps.** Use these names in the next steps.

| Resource | Name |
|---|---|
| VPC | `gamepulse-workshop-vpc` |
| Application security group | `gamepulse-workshop-app` |
| Database security group | `gamepulse-workshop-db` |
| Instance role | `gamepulse-workshop-ec2-role` |
| EC2 instance | `gamepulse-workshop-app` |
| Parameter | `/gamepulse/workshop/demo` |

**Expected result.** Every resource in this workshop has `gamepulse-workshop` or `/gamepulse/workshop` in its name.
