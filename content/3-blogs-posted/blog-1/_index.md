---
title: "[DRAFT] S3 Gateway Endpoint: a private route to S3"
weight: 1
pre: "<b>3.1.</b> "
---

{{% notice warning %}}
**DRAFT.** This post has not been published.
{{% /notice %}}

GamePulse collects data for 1,000 Steam games. The pipeline is configured to keep every raw response in Amazon S3, so that later tables can be rebuilt. That raised a simple question: which way does this data travel from our server to S3?

## The default path

Amazon S3 has public addresses. Without an endpoint, a server in a public subnet reaches S3 through the internet gateway. A server in a private subnet cannot reach it at all, unless the network has a NAT gateway or an endpoint.

GamePulse has no NAT gateway. It is charged by the hour, and only our EC2 instance needs to call the internet.

## What the endpoint changes

A gateway endpoint adds one line to a route table. The line says that traffic for S3 in this region goes to the endpoint, not to the internet gateway. Nothing in the application changes, because it still calls the same S3 address.

There is no charge for a gateway endpoint. For our server in a public subnet, the benefit is not a lower bill. It is a clearer path and one more place to control access.

## Two kinds of S3 endpoint

| | Gateway endpoint | Interface endpoint |
|---|---|---|
| How it works | A line in the route table | A network interface with a private address |
| Cost | No charge | Charged by the hour and by data |
| Reached from outside the VPC | No | Yes |

A single server in one VPC only needs the first kind.

## Three easy mistakes

1. **Choosing the wrong route table.** The endpoint works only for subnets whose table contains it.
2. **Expecting it to grant access.** The instance role still needs permission for the bucket.
3. **Adding it during an upload.** Open connections to S3 can be cut when the route changes.

## Status in GamePulse

The endpoint is in place, with type Gateway and status Available. I associated it with the public route table on the afternoon of 24 December 2026. The steps are in [Workshop 5.3.3]({{< relref "/5-workshop/3-vpc/3-s3-gateway-endpoint" >}}).

## What I take from this

Before adding a paid service to a network, check which machines really need the internet. In our case the answer was one, and that made the whole design simpler.
