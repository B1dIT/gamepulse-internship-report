---
title: "Architecture and Overview"
weight: 1
pre: "<b>5.1.</b> "
---

GamePulse is a data platform for 1,000 Steam games, built by a team of four. The public should reach only the website. Administrators need to manage the server without permanent keys.

## Architecture

{{< mermaid >}}
graph TB
  U[Web users] -->|DuckDNS, HTTPS| CADDY
  ADMIN[Administrator] --> SSM[Session Manager]
  SSM --> PIPE
  STS[AWS STS] -->|temporary credentials| PIPE
  subgraph PUB["Public subnet: EC2 t3.small, Docker Compose"]
    CADDY[Caddy] --> SVC["catalog, analytics, admin"]
    PIPE["pipeline, dbt"]
  end
  subgraph PRI["Private subnets"]
    RDS[(RDS PostgreSQL 18)]
  end
  SVC --> RDS
  PIPE --> RDS
{{< /mermaid >}}

| Part | In GamePulse |
|---|---|
| Region | Sydney, `ap-southeast-2` |
| Server | One EC2 `t3.small` running Docker Compose |
| Database | RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ |
| Entry point | DuckDNS domain name, HTTPS through Caddy |
| NAT gateway | None |

The diagram shows the network as designed. **TODO:** confirm the subnets with the screenshots in section 5.3.

## Services in this workshop

| Service | Role |
|---|---|
| Amazon VPC | Separates the public application from the database |
| AWS Systems Manager | Opens a shell without SSH and stores configuration values |
| AWS STS | Issues credentials that expire |

## How to read the steps

I worked in the AWS Console and in Session Manager. CloudShell was not available because the AWS account was still being verified. Values such as IDs and addresses are hidden or shown as placeholders in angle brackets.
