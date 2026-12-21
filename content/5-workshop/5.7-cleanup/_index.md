---
title: "5.7. Cleanup"
date: 2026-12-21
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

Only run cleanup commands after saving screenshots, evidence, and required PostgreSQL backups (`dumps/`).

### 1. Delete CloudWatch Alarms

```bash
aws cloudwatch delete-alarms \
  --alarm-names \
    gamepulse-ec2-high-cpu \
    gamepulse-ec2-status-check-failed \
    gamepulse-rds-high-cpu \
    gamepulse-rds-low-free-storage \
  --region "$AWS_REGION"
```

### 2. Delete the CloudWatch Log Group (Optional)

```bash
aws logs delete-log-group \
  --log-group-name "$LOG_GROUP" \
  --region "$AWS_REGION"
```

> **Note:** Remove or update the `logging:` block in `docker-compose.prod.yml` before deleting `/gamepulse/prod` if containers are still running with `awslogs` enabled.

### 3. Delete the SNS Topic

```bash
aws sns delete-topic \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

### 4. Remove Temporary S3 Query Outputs & Lifecycle Policy (Only If Decommissioning)

```bash
aws s3 rm "s3://$S3_BUCKET/athena-results/" --recursive
aws s3api delete-bucket-lifecycle --bucket "$S3_BUCKET"
```