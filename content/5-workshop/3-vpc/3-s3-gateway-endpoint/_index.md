---
title: "S3 Gateway Endpoint"
weight: 3
pre: "<b>5.3.3.</b> "
---

An S3 gateway endpoint gives a VPC its own route to Amazon S3, so this traffic does not need the internet gateway. The endpoint has no charge.

{{% notice note %}}
**TODO:** confirm with a screenshot whether the endpoint has been created in the GamePulse VPC. Until then, this page is only a guide.
{{% /notice %}}

## 1. Create the endpoint

**Purpose.** Adds the private route to S3.

**Steps.**

1. Open **VPC**, then **Endpoints**, and choose **Create endpoint**.
2. Choose **AWS services**, then the service that ends in `.s3` with the type **Gateway**.
3. Choose the GamePulse VPC and the route table used by the EC2 subnet.
4. Keep the full access policy for the first test, then create the endpoint.

{{< screenshot src="5-workshop/s3-gateway-endpoint.png" caption="S3 gateway endpoint in the VPC console" need="Needed: the endpoint in the VPC console, showing type Gateway and status Available. Hide IDs." >}}

**Expected result.** The endpoint has the status **Available**.

## 2. Check the route

**Purpose.** The endpoint only works for subnets whose route table contains it.

**Steps.**

1. Open the route table of the EC2 subnet.
2. In the **Routes** tab, find a destination that starts with `pl-`.

**Expected result.** The `pl-` entry, which stands for the S3 addresses, has a target that starts with `vpce-`.

## Good to know

- The endpoint reaches S3 only in the same region.
- Existing connections to S3 can be interrupted while the route changes. Do this when no upload is running.
- The endpoint does not grant access. The instance role still needs permission for the bucket.
- A stricter endpoint policy can limit access to the project's bucket.
