---
title: "Amazon SNS & Alarms Setup"
date: 2026-12-21
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

## Overview

Because **Project-GamePulse** runs on a single EC2 instance (`1.9 GiB` RAM + `2.0 GiB` swap) and a Single-AZ RDS instance (`db.t4g.micro`), there is no automatic multi-AZ failover. In this section, you will create an **Amazon SNS** topic (`gamepulse-prod-alerts`), confirm an email subscription, and wire four targeted **CloudWatch Alarms** so the operations team receives timely email alerts for both **`ALARM`** and **`OK`** state transitions.

---

## 5.4.1. Create the SNS Topic and Email Subscription

In **AWS CloudShell**, create the standard SNS topic and save its ARN into `$TOPIC_ARN`:

```bash
TOPIC_ARN=$(aws sns create-topic \
  --name "$SNS_TOPIC_NAME" \
  --region "$AWS_REGION" \
  --query "TopicArn" \
  --output text)

echo "SNS Topic ARN: $TOPIC_ARN"
```

Subscribe your email address:

```bash
aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol email \
  --notification-endpoint "$SNS_EMAIL" \
  --region "$AWS_REGION"
```

### Confirm the Subscription (Required)

1. Open the inbox for `$SNS_EMAIL`.
2. Locate the email titled **AWS Notification - Subscription Confirmation** (check spam/junk folders if missing).
3. Click **Confirm subscription**.
4. Verify the status shows an ARN instead of `PendingConfirmation`:

```bash
aws sns list-subscriptions-by-topic \
  --topic-arn "$TOPIC_ARN" \
  --region "$AWS_REGION" \
  --query "Subscriptions[].{Protocol:Protocol,Endpoint:Endpoint,Status:SubscriptionArn}" \
  --output table
```

> **Important:** Unconfirmed SNS email subscriptions silently drop every alarm notification.

---

## 5.4.2. Create EC2 and RDS CloudWatch Alarms

Create four focused alarms covering the highest-impact failure modes for a single-instance deployment:

| Alarm Name | Resource | Metric & Condition | Why It Matters |
|---|---|---|---|
| `gamepulse-ec2-high-cpu` | EC2 `i-06cc4f512934ed308` | `CPUUtilization > 80%` (Avg, 5m × 2) | Detects runaway containers or traffic spikes without noisy false positives |
| `gamepulse-ec2-status-check-failed` | EC2 `i-06cc4f512934ed308` | `StatusCheckFailed >= 1` (Max, 1m × 1) | Immediately flags OS/kernel hangs or underlying AWS host impairment |
| `gamepulse-rds-high-cpu` | RDS `gamepulse-db` | `CPUUtilization > 80%` (Avg, 5m × 2) | Catches expensive queries or connection saturation on `db.t4g.micro` |
| `gamepulse-rds-low-free-storage` | RDS `gamepulse-db` | `FreeStorageSpace < 2 GiB` (Avg, 5m × 1) | Prevents PostgreSQL read-only lockouts from full database storage |

### 1. EC2 High CPU Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-ec2-high-cpu \
  --alarm-description "EC2 CPUUtilization above 80% for 10 minutes on gamepulse-production" \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value="$EC2_INSTANCE_ID" \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --treat-missing-data notBreaching \
  --alarm-actions "$TOPIC_ARN" \
  --ok-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

### 2. EC2 Status Check Failed Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-ec2-status-check-failed \
  --alarm-description "EC2 system or instance status check failed on gamepulse-production" \
  --namespace AWS/EC2 \
  --metric-name StatusCheckFailed \
  --dimensions Name=InstanceId,Value="$EC2_INSTANCE_ID" \
  --statistic Maximum \
  --period 60 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --evaluation-periods 1 \
  --treat-missing-data breaching \
  --alarm-actions "$TOPIC_ARN" \
  --ok-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

### 3. RDS High CPU Alarm

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-rds-high-cpu \
  --alarm-description "RDS CPUUtilization above 80% for 10 minutes on gamepulse-db" \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value="$RDS_IDENTIFIER" \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --treat-missing-data notBreaching \
  --alarm-actions "$TOPIC_ARN" \
  --ok-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

### 4. RDS Low Free Storage Alarm (`2 GiB` = `2147483648` bytes)

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-rds-low-free-storage \
  --alarm-description "RDS FreeStorageSpace below 2 GiB on gamepulse-db" \
  --namespace AWS/RDS \
  --metric-name FreeStorageSpace \
  --dimensions Name=DBInstanceIdentifier,Value="$RDS_IDENTIFIER" \
  --statistic Average \
  --period 300 \
  --threshold 2147483648 \
  --comparison-operator LessThanThreshold \
  --evaluation-periods 1 \
  --treat-missing-data notBreaching \
  --alarm-actions "$TOPIC_ARN" \
  --ok-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

---

## 5.4.3. Test End-to-End Alarm-to-SNS Delivery

Instead of waiting for a real production incident, simulate a state change using `set-alarm-state`:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name gamepulse-ec2-high-cpu \
  --state-value ALARM \
  --state-reason "Workshop test: verifying SNS email delivery" \
  --region "$AWS_REGION"
```

Check your inbox for the **`ALARM: "gamepulse-ec2-high-cpu"`** email, then reset the alarm back to `OK` (which also verifies your recovery notification):

```bash
aws cloudwatch set-alarm-state \
  --alarm-name gamepulse-ec2-high-cpu \
  --state-value OK \
  --state-reason "Workshop test complete" \
  --region "$AWS_REGION"
```

List all GamePulse alarms to verify their status:

```bash
aws cloudwatch describe-alarms \
  --alarm-name-prefix gamepulse- \
  --region "$AWS_REGION" \
  --query "MetricAlarms[].{Name:AlarmName,State:StateValue,Metric:MetricName,Threshold:Threshold}" \
  --output table
```

> **Screenshot Evidence (add to `static/img/`):**  
> - `static/img/cloudwatch-alarms.png` — **CloudWatch → Alarms** showing all 4 alarms in `OK` state.  
> - `static/img/sns-confirmed.png` — **SNS → Topics → `gamepulse-prod-alerts`** showing your subscription as **Confirmed** (plus the test email alert if desired).
