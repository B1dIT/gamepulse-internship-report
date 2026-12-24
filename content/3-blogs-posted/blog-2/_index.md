---
title: "[DRAFT] Managing a server without SSH"
weight: 2
pre: "<b>3.2.</b> "
---

{{% notice warning %}}
**DRAFT.** This post has not been published.
{{% /notice %}}

Shortly after midnight on 24 December 2026, the GamePulse website was still showing data from 18 December. The server had no pipeline image and the API keys were missing. I had to get into the server and start the pipeline. I did it without SSH.

## Why not SSH

SSH works well, but it brings three duties. Someone must keep the private key safe. Port 22 must be open to someone. When a member leaves, their key must be removed from the server.

## How Session Manager works

An agent on the server connects out to AWS over HTTPS and waits. When I choose **Connect** in the console, AWS checks my IAM permission and joins my browser to that connection.

| | SSH | Session Manager |
|---|---|---|
| Inbound port | 22 | None |
| Who may enter | Whoever holds a key | Whoever has the IAM permission |
| Removing access | Edit the server | Change the IAM permission |

The server needs three things: the agent, an instance role with the right policy, and a way out to AWS.

## What I did with it

1. Opened a session at 00:03.
2. Built the pipeline image on the server.
3. Started the pipeline.

The first player collection started at 00:05 and finished at 00:08. CloudShell was not available because our account was still being verified, so having a shell in the browser mattered even more.

## Keeping secrets

Systems Manager also has Parameter Store, which keeps values encrypted. GamePulse has only started. Parameter Store holds two values so far, and none of them is an API key. The pipeline reads its keys from a file on the server. Moving the keys to Parameter Store is the next improvement.

## What I take from this

Session Manager solved access, but it did not tell anyone that the data had stopped. The gap from 18 to 24 December cannot be filled, because Steam gives only the current player count. A good door is not a replacement for an alarm.
