---
title: "Prerequisites"
weight: 2
pre: "<b>5.2.</b> "
---

## What you need

- An AWS account you are allowed to test in
- An IAM user or role that can manage EC2, VPC, IAM roles and Systems Manager, and can call `sts:AssumeRole`. Do not use the root user: it cannot assume roles.

{{% notice warning %}}
Use a test environment, not the production GamePulse resources. Hide account IDs, IP addresses and access keys in every screenshot before publishing it.
{{% /notice %}}

## Cost

The EC2 instance, its disk and its public IPv4 address can be charged while they exist. Finish the clean-up step on the same day. **TODO:** record the actual cost.

## 1. Open CloudShell

**Purpose.** CloudShell already includes the AWS CLI and the Session Manager plugin, so nothing has to be installed.

**Steps.** Sign in to the AWS console, choose **Asia Pacific (Sydney)** and open CloudShell.

{{< screenshot src="5-workshop/01-cloudshell.png" caption="CloudShell open in the Sydney region" >}}

**Expected result.** A command prompt opens and the console shows the Sydney region.

## 2. Set the variables

**Purpose.** Later commands reuse these values, so names and address ranges stay consistent.

**Steps.** Choose one private address range for the VPC and three smaller ranges inside it that do not overlap. A `/16` VPC with `/24` subnets is enough. Replace the four placeholders before running this block.

```bash
export AWS_PAGER=""
VARS=~/gamepulse-workshop.vars
save() { export "$1=$2"; echo "export $1=\"$2\"" >> "$VARS"; }

save AWS_REGION ap-southeast-2
save PROJECT gamepulse-workshop
save VPC_CIDR "<VPC_CIDR>"
save PUBLIC_CIDR "<PUBLIC_SUBNET_CIDR>"
save PRIVATE_A_CIDR "<PRIVATE_SUBNET_A_CIDR>"
save PRIVATE_B_CIDR "<PRIVATE_SUBNET_B_CIDR>"
```

The `save` function also writes each value to a file. If CloudShell restarts, restore everything with:

```bash
export AWS_PAGER=""
VARS=~/gamepulse-workshop.vars
save() { export "$1=$2"; echo "export $1=\"$2\"" >> "$VARS"; }
source "$VARS"
```

**Expected result.** `echo "$PROJECT"` prints `gamepulse-workshop`.
