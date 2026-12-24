---
title: "Systems Manager"
weight: 4
pre: "<b>5.4.</b> "
---

The Systems Manager agent on the instance makes an outbound HTTPS connection to AWS. No inbound port is needed.

## 1. Create the instance role

**Purpose.** The agent needs permission to talk to Systems Manager. A role provides it without any stored key.

**Steps.**

1. Open **IAM**, then **Roles**, and choose **Create role**.
2. Choose **AWS service** and the **EC2** use case.
3. Select the policy `AmazonSSMManagedInstanceCore`.
4. Name the role `gamepulse-workshop-ec2-role` and create it.

**Expected result.** The role appears in the list. The console also creates the instance profile that EC2 needs.

## 2. Launch the instance

**Purpose.** Provides a server to manage. Amazon Linux 2023 already includes the agent and the AWS CLI.

**Steps.**

1. Open **EC2** and choose **Launch instance**. Name it `gamepulse-workshop-app`.
2. Choose **Amazon Linux 2023** and `t3.micro`.
3. Under **Key pair**, choose **Proceed without a key pair**.
4. Under **Network settings**, choose the workshop VPC, a public subnet, **Enable** for the public IP address, and the group `gamepulse-workshop-app`.
5. Under **Advanced details**, choose the role from step 1 as the instance profile and set the metadata version to **V2 only**.
6. Choose **Launch instance**.

**Expected result.** The instance is **Running** and passes its status checks.

## 3. Check that it is managed

**Purpose.** Confirms that the agent, the role and the network work together.

**Steps.**

1. Open **Systems Manager**, then **Fleet Manager**.
2. Find the instance in the list of managed nodes.

{{< screenshot src="5-workshop/04-managed-node.png" caption="The instance shown as Online in Systems Manager" optional="true" >}}

**Expected result.** The ping status is **Online**. It can take a few minutes.

## 4. Open a session

**Purpose.** Gives a shell in the browser, without SSH.

**Steps.**

1. In **EC2**, select the instance and choose **Connect**.
2. Open the **Session Manager** tab and choose **Connect**.
3. Run `whoami`.

{{< screenshot src="5-workshop/05-session-manager.png" caption="A Session Manager shell on the instance" >}}

**Expected result.** A shell opens and `whoami` prints `ssm-user`.

## 5. Run a command remotely

**Purpose.** Useful for short tasks and automation, without opening a shell.

**Steps.**

1. In **Systems Manager**, open **Run Command** and choose **Run command**.
2. Choose the document `AWS-RunShellScript`.
3. Enter `uptime` as the command and select the instance as the target.
4. Choose **Run** and open the output.

**Expected result.** The status is **Success** and the output shows how long the server has been running.

## 6. Store a configuration value

**Purpose.** Parameter Store keeps a `SecureString` value encrypted.

**Steps.** In **Systems Manager**, open **Parameter Store** and create `/gamepulse/workshop/demo` with the type **SecureString** and a made-up value. Then run this in the session from step 4:

```bash
aws ssm get-parameter --region ap-southeast-2 --name /gamepulse/workshop/demo \
  --query 'Parameter.[Name,Type,Version]' --output table
```

**Expected result.** A table shows the name, the type `SecureString` and the version. The value itself is not printed.

{{% notice note %}}
`AmazonSSMManagedInstanceCore` lets the instance read parameters across the account. For production, use a custom policy limited to the application's own path, such as `/gamepulse/prod/*`.
{{% /notice %}}

## In GamePulse: starting the pipeline on 24 December 2026

The website had shown data from 18 December, because the pipeline image and the API keys were missing on the server. At 00:03 Vietnam time on 24 December I:

1. Connected to the EC2 instance with Session Manager.
2. Built the pipeline image on the server.
3. Started the pipeline with Docker Compose.

The first player counts arrived at 00:05. Collection then ran every hour. The first daily run followed at 08:00: the store, review and price steps and all 151 dbt steps succeeded. Only the last step, `dump_core_marts`, failed; see [Verification]({{< relref "/5-workshop/6-verification" >}}).

The pipeline reads its API keys from the `.env.prod` file on the server. Parameter Store is the encrypted place where they are kept; the pipeline does not read from it directly.
