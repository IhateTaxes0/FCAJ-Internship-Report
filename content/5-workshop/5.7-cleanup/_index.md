---
title: "Cleanup"
date: 2026-12-21
weight: 7
chapter: false
pre: "<b>5.7. </b>"
---

## Important Note Before Deleting Resources

Before cleaning up any resources created in this workshop:

1. **Preserve report evidence:** Save all screenshots (`cloudwatch-logs.png`, `cloudwatch-alarms.png`, `sns-confirmed.png`, `s3-lifecycle.png`) into `static/img/`.
2. **Preserve database backups:** Confirm any required PostgreSQL dumps under `s3://gamepulse-data-prod/dumps/` are downloaded or safely retained if needed for final evaluation.
3. **Only remove shared S3 data if the team has approved full project teardown.**

---

## Step-by-Step Cleanup (AWS CloudShell)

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

### 2. Delete the CloudWatch Log Group (optional)

Only remove `/gamepulse/prod` if container logs are no longer needed for debugging or review:

```bash
aws logs delete-log-group \
  --log-group-name "$LOG_GROUP" \
  --region "$AWS_REGION"
```

### 3. Delete the SNS Topic

Deleting the topic automatically removes associated email subscriptions:

```bash
aws sns delete-topic \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

### 4. Remove Temporary S3 Query Outputs & Lifecycle Rules (only if decommissioning)

```bash
aws s3 rm "s3://$S3_BUCKET/athena-results/" --recursive
aws s3api delete-bucket-lifecycle --bucket "$S3_BUCKET"
```

### 5. Revert Docker Logging (only if `/gamepulse/prod` was deleted)

If you deleted the CloudWatch Log Group while EC2 containers are still running, switch the Compose logging configuration back to Docker's local `json-file` driver (or recreate containers) so Docker does not emit repeated `ResourceNotFoundException` warnings.

---

## Post-Cleanup Verification

Confirm the alarms and topic no longer exist:

```bash
aws cloudwatch describe-alarms --alarm-name-prefix gamepulse- --region "$AWS_REGION"
aws sns list-topics --region "$AWS_REGION"
aws logs describe-log-groups --log-group-name-prefix /gamepulse/prod --region "$AWS_REGION"
```
