---
title: "Verify the Assumed Role"
weight: 2
pre: "<b>5.5.2.</b> "
---

## 1. Ask who the server is

**Purpose.** Confirms that the server uses the role and not a personal identity.

**Steps.** In a Session Manager shell, call STS with boto3 inside the pipeline container. The container uses the instance role, like the pipeline itself.

```bash
sudo docker exec project-gamepulse-pipeline-1 python -c "import boto3; print(boto3.client('sts', region_name='ap-southeast-2').get_caller_identity()['Arn'])"
```

The answer contains the account ID and the instance ID. Hide both before sharing it.

{{< screenshot src="5-workshop/06-sts-assume-role.png" caption="get_caller_identity through boto3 in the pipeline container prints an ARN with assumed-role/gamepulse-ec2-role" need="Needed: the output of get-caller-identity on the server, showing assumed-role. Hide the account ID and full ARN." >}}

**Expected result.** The result contains `assumed-role/` followed by the name of the instance role.

## 2. Try something outside the role

**Purpose.** A good role allows only what the application needs.

**Steps.** From the same container, list the networks, which the pipeline never has to do.

```bash
sudo docker exec project-gamepulse-pipeline-1 python -c "import boto3; boto3.client('ec2', region_name='ap-southeast-2').describe_vpcs()" 2>&1 | grep -o UnauthorizedOperation
```

**Expected result.** `UnauthorizedOperation`. If the command prints nothing, the role has more permission than it needs.

## STS and GitHub

STS can also give temporary credentials to GitHub Actions, so that no AWS key has to be stored in GitHub. A trust policy for this allows one branch of one repository:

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

The team added a sign-in test on 19 December 2026. The test passed, according to [the team lead's report](https://kaymeo.github.io/GamePulse-FCAJ-Report/3-blogs/3.2-blog-2/): the workflow received temporary credentials and ran a command on EC2 through Systems Manager. The main deployment still uses SSH.
