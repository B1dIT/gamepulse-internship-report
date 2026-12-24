---
title: "AWS STS"
weight: 5
pre: "<b>5.5.</b> "
---

AWS STS issues temporary credentials. If one leaks, it stops working by itself, unlike a permanent access key. The GamePulse pipeline relies on this through the instance role.

{{% children %}}
