---
title: "Parameter Store"
weight: 2
pre: "<b>5.4.2.</b> "
---

Parameter Store keeps configuration values in AWS. A value of the type `SecureString` is encrypted.

{{% notice note %}}
**TODO:** confirm with a screenshot which parameters have been created for GamePulse. Until then, this page is only a guide.
{{% /notice %}}

## 1. Create a parameter

**Purpose.** Gives a secret one protected place, instead of copies in chats and files.

**Steps.**

1. In **Systems Manager**, open **Parameter Store** and choose **Create parameter**.
2. Enter a name under one common path for the project.
3. Choose the type **SecureString**.
4. Paste the value and create the parameter.

{{< screenshot src="5-workshop/parameter-store.png" caption="Parameter list with names and types" need="Needed: the parameter list, showing names and the type SecureString, with no values." >}}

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

The pipeline still reads its keys from the `.env.prod` file on the server. Parameter Store is where the values are kept encrypted. This means a readable copy also exists on the server, so access to the server must stay restricted.

A better next step is to load the values from Parameter Store when the containers start, and to limit the instance role to the project's own path.
