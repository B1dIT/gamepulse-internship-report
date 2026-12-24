---
title: "Introduction"
weight: 1
pre: "<b>5.1.</b> "
---

GamePulse runs a web application and a PostgreSQL database. The public should reach only the web application. Administrators and the deployment process need access too, without permanent keys or an open SSH port.

## Architecture

{{< mermaid >}}
graph TB
  U[Web users] --> IGW[Internet gateway]
  ADMIN[Administrator] --> SSM[Systems Manager]
  GH[GitHub Actions] --> STS[AWS STS]
  STS --> SSM
  subgraph VPC
    subgraph Public subnet
      EC2[EC2: application]
    end
    subgraph Private subnets
      RDS[(PostgreSQL)]
    end
  end
  IGW --> EC2
  SSM -.- EC2
  EC2 --> RDS
{{< /mermaid >}}

## What each service does

| Service | Role in this workshop |
|---|---|
| Amazon VPC | Separates the public application from the private database network |
| AWS Systems Manager | Opens shells, runs commands and stores configuration without inbound SSH |
| AWS STS | Issues credentials that expire |

## How this relates to the real GamePulse system

| Real system | This workshop |
|---|---|
| Sydney region, EC2 `t3.small` with Docker Compose | Sydney region, EC2 `t3.micro` without the application |
| RDS PostgreSQL 18, `db.t4g.micro`, Single-AZ | Private subnets and a security group ready for a database |
| Session Manager used to start the pipeline | Session Manager used to open a shell |
| Pipeline uses the instance role | Instance role checked with STS |

Notes marked **In GamePulse** describe what happened on the real system. All other steps belong to the practice environment.

## What you will build

- One VPC with two public and two private subnets
- Security groups for the application and the database
- One EC2 instance managed through Systems Manager
- One instance role, whose temporary credentials are checked with STS

The steps use the AWS Console and a Session Manager shell. CloudShell and SSH are not needed.

The workshop prepares the private database network but does not create an RDS database. This keeps cost and clean-up small.
