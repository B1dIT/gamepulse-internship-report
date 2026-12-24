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

## What you will build

- One VPC with a public subnet and two private subnets
- Security groups for the application and the database
- One EC2 instance managed through Systems Manager
- One read-only role used through temporary credentials

The workshop prepares the private database network but does not create an RDS database. This keeps cost and clean-up small.
