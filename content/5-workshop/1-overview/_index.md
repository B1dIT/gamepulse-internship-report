---
title: "Architecture and Overview"
weight: 1
pre: "<b>5.1.</b> "
---

GamePulse is a data platform for 1,000 Steam games, built by a team of four. The public should reach only the website. Administrators need to manage the server without permanent keys.

## Architecture

{{< screenshot src="2-proposal/architecture.png" caption="GamePulse architecture in AWS Cloud, Asia Pacific (Sydney). Users reach an EC2 t3.small in a public subnet through an internet gateway (HTTPS 443, HTTP 80 redirect), with DuckDNS for DNS. The instance runs Docker Compose, the Caddy gateway, the Catalog, Analytics and Admin APIs and an optional Python pipeline. RDS PostgreSQL db.t4g.micro, Single-AZ, sits in a private subnet and is reached on TCP 5432. GitHub Actions pushes images to GitHub Container Registry and deploys over SSH on port 22; the instance pulls the images. Outside the VPC: IAM roles (instance role), STS, Systems Manager over HTTPS 443, S3 for raw data, CSV snapshots and query results, Athena with the Glue Data Catalog, CloudWatch alarms sent through SNS, and AWS Budgets" >}}

| Part | In GamePulse |
|---|---|
| Region | Sydney, `ap-southeast-2` |
| Network | The default VPC already in the account, `172.31.0.0/16`; the team did not create a new VPC |
| Server | One EC2 `t3.small` running Docker Compose |
| Database | RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ |
| Entry point | DuckDNS domain name, HTTPS through Caddy |
| NAT gateway | None |

The diagram follows the team's architecture. Section 5.3 shows the subnets, route tables, security groups and S3 gateway endpoint in the AWS Console.

## Services in this workshop

| Service | Role |
|---|---|
| Amazon VPC | Separates the public application from the database |
| AWS Systems Manager | Opens a shell without SSH and stores configuration values |
| AWS STS | Issues credentials that expire |

## How to read the steps

I worked in the AWS Console and in Session Manager. CloudShell was not available because the AWS account was still being verified. Values such as IDs and addresses are hidden or shown as placeholders in angle brackets.
