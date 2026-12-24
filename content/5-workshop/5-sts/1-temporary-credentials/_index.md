---
title: "Temporary Credentials"
weight: 1
pre: "<b>5.5.1.</b> "
---

An instance role replaces the access key on a server:

1. The role trusts the EC2 service.
2. AWS STS issues temporary credentials for the role.
3. The instance offers them to programs through its metadata service.
4. The AWS SDK in the pipeline picks them up and renews them by itself.

## 1. See when the credentials expire

**Purpose.** Shows that the credentials are temporary.

**Steps.** Run this in a Session Manager shell. It prints only the two times, never the keys.

```bash
META=http://169.254.169.254/latest
TOKEN="$(curl -s -X PUT "$META/api/token" \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')"
ROLE="$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  "$META/meta-data/iam/security-credentials/")"
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  "$META/meta-data/iam/security-credentials/$ROLE" \
  | grep -E '"(LastUpdated|Expiration)"'
```

**Expected result.** Two times in UTC. `Expiration` is a few hours after `LastUpdated`.

## 2. Check that no access key is stored

**Purpose.** A stored key would override the role and would not expire.

**Steps.** Look for AWS key names in the configuration file. The command prints only a count.

```bash
grep -cE '^AWS_(ACCESS_KEY_ID|SECRET_ACCESS_KEY)=' .env.prod
```

**Expected result.** `0`.

{{% notice note %}}
The Steam and IsThereAnyDeal keys are different. They belong to other services, so STS cannot replace them.
{{% /notice %}}
