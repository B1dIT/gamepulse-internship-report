---
title: "Prerequisites"
weight: 2
pre: "<b>5.2.</b> "
---

## What you need

- Access to the AWS account through your own IAM identity, not the root user
- Permission to view VPC and EC2, and to use Session Manager and Parameter Store
- An EC2 instance with an instance role and an RDS database. In our team, Kiên set up EC2, RDS and IAM.
- The GamePulse source code and Docker on the instance
- API keys for Steam and IsThereAnyDeal

{{% notice warning %}}
These steps touch a system that is in use. Read each step fully before running it. Never show keys, passwords, account IDs or IP addresses in a screenshot.
{{% /notice %}}

## 1. Choose the region

**Purpose.** Resources in other regions are not visible, so a wrong region looks like missing resources.

**Steps.**

1. Sign in to the AWS Console.
2. In the region menu, choose **Asia Pacific (Sydney)**.

**Expected result.** The region menu shows **Sydney**.

## Cost

The workshop adds no server of its own. An S3 gateway endpoint and standard parameters have no charge. The [Proposal]({{< relref "/2-proposal" >}}) gives an estimate for the whole system; there is no real bill yet.
