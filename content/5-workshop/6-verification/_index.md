---
title: "Verification"
weight: 6
pre: "<b>5.6.</b> "
---

## Commands

**Internet routes.** Counts the default routes in each route table.

```bash
aws ec2 describe-route-tables --route-table-ids "$PUBLIC_RT" "$PRIVATE_RT" \
  --query "RouteTables[].[Tags[?Key=='Name']|[0].Value, length(Routes[?DestinationCidrBlock=='0.0.0.0/0'])]" \
  --output table
```

**Open ports.** Lists the inbound ports and source groups.

```bash
aws ec2 describe-security-groups --group-ids "$APP_SG" "$DB_SG" \
  --query 'SecurityGroups[].[GroupName, IpPermissions[].FromPort, IpPermissions[].UserIdGroupPairs[].GroupId]' \
  --output json
```

**Instance settings.** Shows the SSH key name and the metadata setting.

```bash
aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[].Instances[].[KeyName, MetadataOptions.HttpTokens]' --output text
```

## Checklist

| Check | Expected | Actual |
|---|---|---|
| Public route table | 1 default route | TODO |
| Private route table | 0 default routes | TODO |
| Application security group | Ports 80 and 443 only | TODO |
| Database security group | Port 5432, from the application group only | TODO |
| SSH key pair | `None` | TODO |
| Instance metadata | `required` | TODO |
| Systems Manager status (5.4) | `Online` | TODO |
| Instance identity (5.5) | `assumed-role/gamepulse-workshop-ec2-role` | TODO |
| Temporary role, read (5.5) | `available` | TODO |
| Temporary role, change (5.5) | `UnauthorizedOperation` | TODO |

{{< screenshot src="5-workshop/07-verification.png" caption="Output of the verification commands" >}}
