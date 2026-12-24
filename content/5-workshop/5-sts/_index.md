---
title: "STS"
weight: 5
pre: "<b>5.5.</b> "
---

AWS STS issues credentials that expire. A leaked temporary credential stops working by itself, unlike a permanent access key.

## 1. See who you are

**Purpose.** Confirms which identity runs the commands.

**Steps.** Ask STS for your identity. The `sed` part hides the account ID.

```bash
aws sts get-caller-identity --query Arn --output text | sed -E 's/[0-9]{12}/************/'
```

**Expected result.** An ARN with the account ID replaced by asterisks.

## 2. See who the instance is

**Purpose.** Shows that the server has its own identity.

**Steps.** Run the same command on the instance.

```bash
COMMAND_ID="$(aws ssm send-command --instance-ids "$INSTANCE_ID" \
  --document-name AWS-RunShellScript \
  --parameters 'commands=["aws sts get-caller-identity --query Arn --output text"]' \
  --query Command.CommandId --output text)"

aws ssm wait command-executed --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID"
aws ssm get-command-invocation --command-id "$COMMAND_ID" --instance-id "$INSTANCE_ID" \
  --query StandardOutputContent --output text | sed -E 's/[0-9]{12}/************/'
```

**Expected result.** The result contains `assumed-role/gamepulse-workshop-ec2-role`. The instance received temporary credentials from its role, and no key was copied to it.

{{% notice note %}}
**In GamePulse:** the pipeline calls AWS in this way, with temporary credentials from the instance role. It has no AWS access key. The API keys of the game data sources are separate and still have to be stored.
{{% /notice %}}

## 3. Create a read-only role

**Purpose.** Prepares a role that can view the network but not change it.

**Steps.** Create the role and its policy.

```bash
ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"

cat > viewer-trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::${ACCOUNT_ID}:root" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

cat > viewer-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["ec2:DescribeVpcs", "ec2:DescribeSubnets", "ec2:DescribeSecurityGroups"],
    "Resource": "*"
  }]
}
EOF

aws iam create-role --role-name "$PROJECT-viewer" \
  --assume-role-policy-document file://viewer-trust.json
aws iam put-role-policy --role-name "$PROJECT-viewer" \
  --policy-name network-read-only --policy-document file://viewer-policy.json
rm viewer-trust.json
sleep 15
```

Here `root` in the trust policy means the whole account, not the root user. Callers still need their own permission to use `sts:AssumeRole`.

**Expected result.** The role `gamepulse-workshop-viewer` exists.

## 4. Use the role for 15 minutes

**Purpose.** Tests both what the role allows and what it denies.

**Steps.** The parentheses run everything in a subshell, so the temporary credentials disappear when it ends.

```bash
(
  CREDS="$(aws sts assume-role \
    --role-arn "arn:aws:iam::${ACCOUNT_ID}:role/$PROJECT-viewer" \
    --role-session-name workshop --duration-seconds 900 \
    --query 'Credentials.[AccessKeyId,SecretAccessKey,SessionToken]' --output text)"
  read -r AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN <<< "$CREDS"
  export AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

  echo "Allowed:"
  aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --query 'Vpcs[].State' --output text

  echo "Denied:"
  aws ec2 create-vpc --cidr-block "$VPC_CIDR" --dry-run 2>&1 | grep -o UnauthorizedOperation
)
```

{{< screenshot src="5-workshop/06-sts-assume-role.png" caption="Allowed and denied calls with the temporary role" >}}

**Expected result.** The first call prints `available`. The second prints `UnauthorizedOperation`, because the role cannot change the network.

## How the GamePulse deployment design uses STS

GitHub Actions can exchange its own identity token for AWS credentials through STS. This trust policy allows only the `main` branch of one repository. It is shown for explanation and is not created in this workshop.

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:<OWNER>/<REPOSITORY>:ref:refs/heads/main"
      }
    }
  }]
}
```
