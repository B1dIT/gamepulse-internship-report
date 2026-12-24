---
title: "Parameter Store"
weight: 2
pre: "<b>5.4.2.</b> "
---

Parameter Store keeps configuration values in AWS. A value of the type `SecureString` is encrypted.

{{% notice note %}}
**In GamePulse.** There are two parameters so far: `/gamepulse/prod/AWS_REGION` (String) and `/gamepulse/prod/SECRET_TEST` (SecureString), last modified on 19 December 2026. The API keys are not stored in Parameter Store yet.
{{% /notice %}}

## 1. Create a parameter

**Purpose.** Gives a secret one protected place, instead of copies in chats and files.

**Steps.**

1. In **Systems Manager**, open **Parameter Store** and choose **Create parameter**.
2. Enter a name under one common path for the project.
3. Choose the type **SecureString**.
4. Paste the value and create the parameter.

{{< screenshot src="5-workshop/parameter-store.png" caption="Parameter Store: /gamepulse/prod/AWS_REGION (String) and /gamepulse/prod/SECRET_TEST (SecureString), modified on 19 Dec 2026" need="Needed: the parameter list, showing names and the type SecureString, with no values." >}}

**Expected result.** The parameter is listed with the type `SecureString`. Its value stays hidden.

## 2. List without showing values

**Purpose.** Confirms what exists without exposing a secret.

**Steps.** Run this in a Session Manager shell. It does not ask for decryption.

```bash
aws ssm get-parameters-by-path --region ap-southeast-2 \
  --path <PARAMETER_PATH> --recursive \
  --query 'Parameters[].[Name,Type,Version]' --output table
```

**Expected result.** A table of names, types and versions, with no values.

## Current limit in GamePulse

The pipeline reads its API keys from the `.env.prod` file on the server. The keys are not in Parameter Store yet. The only readable copy is on the server, so access to the server must stay restricted.

A possible improvement is to store the keys in Parameter Store as `SecureString`, load them when the containers start, and limit the instance role to the project's own path.
