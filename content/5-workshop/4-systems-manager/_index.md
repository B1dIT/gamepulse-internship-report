---
title: "Systems Manager"
weight: 4
pre: "<b>5.4.</b> "
---

The Systems Manager agent on the instance makes an outbound HTTPS connection to AWS. No inbound port is needed.

## 1. Create the instance role

**Purpose.** The agent needs permission to talk to Systems Manager. A role provides it without any stored key.

**Steps.** Create the role and its instance profile.

```bash
cat > ec2-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name "$PROJECT-ec2-role" \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name "$PROJECT-ec2-role" \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name "$PROJECT-ec2-profile"
aws iam add-role-to-instance-profile \
  --instance-profile-name "$PROJECT-ec2-profile" --role-name "$PROJECT-ec2-role"
aws iam wait instance-profile-exists --instance-profile-name "$PROJECT-ec2-profile"
sleep 15
```

The short pause gives IAM time to make the new profile available to EC2.

**Expected result.** The role `gamepulse-workshop-ec2-role` exists and is attached to the instance profile.

## 2. Launch the instance

**Purpose.** Provides a server to manage. Amazon Linux 2023 already includes the agent.

**Steps.** Launch the instance without an SSH key pair and with IMDSv2 required.

```bash
save INSTANCE_ID "$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --subnet-id "$PUBLIC_SUBNET" --associate-public-ip-address \
  --security-group-ids "$APP_SG" \
  --iam-instance-profile Name="$PROJECT-ec2-profile" \
  --metadata-options HttpTokens=required \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$PROJECT-app}]" \
  --query 'Instances[0].InstanceId' --output text)"

aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
```

**Expected result.** The wait command returns without an error.

## 3. Check that it is managed

**Purpose.** Confirms that the agent, the role and the network work together.

**Steps.** Ask Systems Manager for the instance status.

```bash
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --query 'InstanceInformationList[].[PingStatus,PlatformName]' --output table
```

{{< screenshot src="5-workshop/04-managed-node.png" caption="The instance shown as Online in Systems Manager" >}}

**Expected result.** The status is `Online`. It can take a few minutes.

## 4. Open a session

**Purpose.** Gives a shell without SSH.

**Steps.** Start a session, run `whoami`, then `exit`.

```bash
aws ssm start-session --target "$INSTANCE_ID"
```

{{< screenshot src="5-workshop/05-session-manager.png" caption="A Session Manager shell on the instance" >}}

**Expected result.** `whoami` prints `ssm-user`.

## 5. Run a command remotely

**Purpose.** Useful for short tasks and automation, without opening a shell.

**Steps.** Send two commands and read the output.

```bash
COMMAND_ID="$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["uptime","df -h /"]' \
  --query Command.CommandId --output text)"

aws ssm wait command-executed --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
  --query '[Status,StandardOutputContent]' --output text
```

**Expected result.** The output starts with `Success`, followed by the uptime and the disk usage.

## 6. Store a configuration value

**Purpose.** Parameter Store keeps a `SecureString` value encrypted.

**Steps.** Store a random value, then read only its details.

```bash
aws ssm put-parameter --name /gamepulse/workshop/demo --type SecureString \
  --value "$(openssl rand -hex 16)"

aws ssm get-parameter --name /gamepulse/workshop/demo \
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

The first player counts arrived at 00:05. Collection then ran every hour, and prices and reviews are scheduled daily at 08:00.

The pipeline reads its API keys from the `.env.prod` file on the server. Parameter Store is the encrypted place where they are kept; the pipeline does not read from it directly.

## Optional: reach a private database

If your VPC already has an RDS database that accepts the application's security group, this forwards a local port to it through the instance:

```bash
aws ssm start-session --target "$INSTANCE_ID" \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<RDS_ENDPOINT>"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```
