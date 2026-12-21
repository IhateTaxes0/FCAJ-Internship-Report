---
title: "5.7. Cleanup"
date: 2026-12-21
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

## Important Note

Preserve required database backups and report screenshots before deleting any workshop resources.

## Cleanup Steps

1. **Delete CloudWatch Alarms:**

```bash
aws cloudwatch delete-alarms \
  --alarm-names gamepulse-ec2-high-cpu gamepulse-ec2-status-check-failed \
  --region ap-southeast-2
```

2. **Delete the CloudWatch Log Group (optional):**

```bash
aws logs delete-log-group \
  --log-group-name /gamepulse/prod \
  --region ap-southeast-2
```

3. **Delete the SNS Topic:**

```bash
aws sns delete-topic \
  --topic-arn arn:aws:sns:ap-southeast-2:740637886000:gamepulse-prod-alerts \
  --region ap-southeast-2
```

4. **Remove S3 Lifecycle Policy or Temporary Objects (only if decommissioning):**

```bash
aws s3 rm s3://gamepulse-data-prod/athena-results/ --recursive
aws s3api delete-bucket-lifecycle --bucket gamepulse-data-prod
```
