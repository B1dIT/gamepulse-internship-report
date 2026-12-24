---
title: "Session Manager"
weight: 1
pre: "<b>5.4.1.</b> "
---

An agent on the instance connects out to AWS over HTTPS. Because the connection starts from the inside, no inbound port is needed.

## 1. Check the requirements

**Purpose.** Session Manager works only when the agent, the role and the network are all ready.

**Steps.**

1. In **EC2**, select the instance and check that it has an IAM role.
2. Check that the role includes the policy `AmazonSSMManagedInstanceCore`.
3. In **Systems Manager**, open **Fleet Manager** and find the instance.

{{< screenshot src="5-workshop/04-managed-node.png" caption="The instance in Fleet Manager" optional="true" need="Needed: Fleet Manager, showing the ping status. Hide the instance ID and IP address." >}}

**Expected result.** The instance is listed and its ping status is **Online**.

## 2. Open a session

**Purpose.** Gives a shell in the browser, without an SSH key.

**Steps.**

1. In **EC2**, select the instance and choose **Connect**.
2. Open the **Session Manager** tab and choose **Connect**.
3. Run `whoami`.

{{< screenshot src="5-workshop/05-session-manager.png" caption="A Session Manager shell on the instance" need="Needed: a Session Manager shell after running whoami. Hide the instance ID and account name." >}}

**Expected result.** A shell opens in the browser and `whoami` prints `ssm-user`.

## In GamePulse

I used this method at 00:03 on 24 December 2026 (Vietnam time) to start the pipeline. Section [5.6.1]({{< relref "/5-workshop/6-data-pipeline/1-build-and-enable" >}}) describes that work.

## If the Connect button is disabled

| Cause | What to do |
|---|---|
| The agent has not connected yet | Wait a few minutes and reload the page |
| The instance has no role, or the role lacks the policy | Ask the person in charge of IAM to attach it |
| The instance cannot reach AWS | Check the outbound rules and the default route |
