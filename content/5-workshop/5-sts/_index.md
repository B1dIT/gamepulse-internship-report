---
title: "STS"
weight: 5
pre: "<b>5.5.</b> "
---

AWS STS issues credentials that expire. A leaked temporary credential stops working by itself, unlike a permanent access key.

Run the commands in the Session Manager shell from step 5.4.

## 1. See who the instance is

**Purpose.** Shows that the server has its own identity, although nobody signed in on it.

**Steps.** Ask STS for the current identity. The `sed` part hides the account ID.

```bash
aws sts get-caller-identity --query Arn --output text | sed -E 's/[0-9]{12}/************/'
```

{{< screenshot src="5-workshop/06-sts-assume-role.png" caption="STS shows that the instance is using its role" >}}

**Expected result.** The result contains `assumed-role/gamepulse-workshop-ec2-role`. The instance received temporary credentials from its role, and no key was copied to it.

## 2. See when the credentials expire

**Purpose.** Proves that the credentials are temporary.

**Steps.** Read only the two time fields. The keys themselves are not printed.

```bash
TOKEN="$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')"
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/gamepulse-workshop-ec2-role \
  | grep -E '"(LastUpdated|Expiration)"'
```

**Expected result.** Two times in UTC. `Expiration` is a few hours after `LastUpdated`, and AWS replaces the credentials before then.

## 3. See what the role cannot do

**Purpose.** Having an identity does not mean having every permission.

**Steps.** Try to list the networks, which this role is not allowed to do.

```bash
aws ec2 describe-vpcs --region ap-southeast-2 2>&1 | grep -o UnauthorizedOperation
```

**Expected result.** `UnauthorizedOperation`. The role allows Systems Manager and nothing about the network.

## In GamePulse: the pipeline uses the instance role

The pipeline calls AWS in this way, with temporary credentials from the instance role. It has no AWS access key. The API keys of the game data sources are separate and still have to be stored.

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

A sign-in test from GitHub to AWS was added on 19 December 2026. **TODO:** record its result.
