---
title: "Systems Manager"
weight: 4
pre: "<b>5.4.</b> "
---

The Systems Manager agent on the instance makes an outbound HTTPS connection to AWS. No inbound port is needed.

## 1. Create the instance role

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

## 2. Launch the instance

Amazon Linux 2023 includes the agent. The instance has no SSH key pair and requires IMDSv2.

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

## 3. Check that it is managed

```bash
aws ssm describe-instance-information \
  --filters "Key=InstanceIds,Values=$INSTANCE_ID" \
  --query 'InstanceInformationList[].[PingStatus,PlatformName]' --output table
```

Wait until the status is `Online`. It can take a few minutes.

{{< screenshot src="5-workshop/04-managed-node.png" caption="The instance shown as Online in Systems Manager" >}}

## 4. Open a session

```bash
aws ssm start-session --target "$INSTANCE_ID"
```

Run `whoami`, then `exit`.

{{< screenshot src="5-workshop/05-session-manager.png" caption="A Session Manager shell on the instance" >}}

## 5. Run a command remotely

```bash
COMMAND_ID="$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["uptime","df -h /"]' \
  --query Command.CommandId --output text)"

aws ssm wait command-executed --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
  --query '[Status,StandardOutputContent]' --output text
```

## 6. Store a configuration value

```bash
aws ssm put-parameter --name /gamepulse/workshop/demo --type SecureString \
  --value "$(openssl rand -hex 16)"

aws ssm get-parameter --name /gamepulse/workshop/demo \
  --query 'Parameter.[Name,Type,Version]' --output table
```

The second command does not decrypt the value, so nothing sensitive is printed.

{{% notice note %}}
`AmazonSSMManagedInstanceCore` lets the instance read parameters across the account. For production, use a custom policy limited to the application's own path, such as `/gamepulse/prod/*`.
{{% /notice %}}

## Optional: reach a private database

If your VPC already has an RDS database that accepts the application's security group, this forwards a local port to it through the instance:

```bash
aws ssm start-session --target "$INSTANCE_ID" \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<RDS_ENDPOINT>"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```
