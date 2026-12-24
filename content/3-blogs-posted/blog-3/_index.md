---
title: "[DRAFT] AWS STS: credentials that expire"
weight: 3
pre: "<b>3.3.</b> "
---

{{% notice warning %}}
**DRAFT.** This post has not been published.
{{% /notice %}}

A program that uses AWS must prove who it is. The quick way is to create an access key and put it in a configuration file. It works, and it keeps working for years, even for someone who copies it. The GamePulse pipeline does not do this. It has no AWS access key at all.

## Credentials with an end time

AWS Security Token Service, or STS, gives out credentials that expire. They have three parts: a key ID, a secret and a session token. After the end time they are useless.

| | Access key | Temporary credentials |
|---|---|---|
| End time | None | Minutes to hours |
| Where it is kept | In a file, by a person | Not stored by anyone |
| Renewal | By hand | Automatic with an instance role |

## How the pipeline gets them

1. The EC2 instance has an IAM role.
2. STS issues temporary credentials for that role.
3. The instance makes them available to programs that run on it.
4. The AWS SDK finds them and renews them in time.

The code contains nothing about credentials, so there is nothing to leak in Git.

## Checking it

One command shows the identity in use:

```bash
aws sts get-caller-identity --query Arn --output text
```

On a server with a role, the answer contains `assumed-role`. The answer also contains the account ID, so hide it before sharing a screenshot. On the GamePulse server I made the same call with boto3 inside the pipeline container; [Workshop 5.5]({{< relref "/5-workshop/5-sts" >}}) shows how.

## What STS does not solve

- **Keys of other services.** Steam and IsThereAnyDeal have their own keys, and those still have to be stored.
- **Roles that are too broad.** Temporary credentials with too many permissions are still dangerous while they last.
- **Database permissions.** On 24 December our dbt run failed because 11 views belonged to another database user. That is decided inside PostgreSQL, and no AWS role can change it.

## What I take from this

The safest key is one that does not exist. When a program runs on AWS, I now look for a role first and think of an access key last.
