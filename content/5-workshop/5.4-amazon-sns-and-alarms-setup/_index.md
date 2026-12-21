---
title: "5.4. Amazon SNS & CloudWatch Alarms Setup"
date: 2026-12-21
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

Because **Project-GamePulse** runs on a single EC2 host (`1.9 GiB` RAM + `2.0 GiB` swap) and a Single-AZ RDS instance, there is no automatic multi-AZ failover. CloudWatch Alarms + SNS provide fast incident notification.

### 5.4.1. Create the SNS Topic and Confirm Email Subscription

```bash
TOPIC_ARN=$(aws sns create-topic \
  --name "$SNS_TOPIC_NAME" \
  --region "$AWS_REGION" \
  --query "TopicArn" \
  --output text)

echo "SNS Topic ARN: $TOPIC_ARN"

aws sns subscribe \
  --topic-arn "$TOPIC_ARN" \
  --protocol email \
  --notification-endpoint "$SNS_EMAIL" \
  --region "$AWS_REGION"
```

Open your email inbox and click **Confirm subscription** in the message from AWS Notifications.

### 5.4.2. Create EC2 and RDS CloudWatch Alarms

**1. EC2 High CPU Alarm** (`CPUUtilization > 80%` for 2 consecutive 5-minute periods):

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
  --alarm-actions "$TOPIC_ARN" \
  --ok-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

**2. EC2 Status Check Failed Alarm** (`StatusCheckFailed >= 1` for 1 minute):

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
  --alarm-actions "$TOPIC_ARN" \
  --ok-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

**3. RDS High CPU & Low Free Storage Alarms:**

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-rds-high-cpu \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value="gamepulse-db" \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --alarm-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"

aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-rds-low-free-storage \
  --namespace AWS/RDS \
  --metric-name FreeStorageSpace \
  --dimensions Name=DBInstanceIdentifier,Value="gamepulse-db" \
  --statistic Average \
  --period 300 \
  --threshold 2147483648 \
  --comparison-operator LessThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions "$TOPIC_ARN" \
  --region "$AWS_REGION"
```

### 5.4.3. Test Alarm-to-SNS Notification Delivery

Force a temporary state change to verify email delivery end-to-end:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name gamepulse-ec2-high-cpu \
  --state-value ALARM \
  --state-reason "Workshop test: verifying SNS email delivery" \
  --region "$AWS_REGION"
```

Confirm the `ALARM` email arrives in your inbox, then reset it back to `OK`:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name gamepulse-ec2-high-cpu \
  --state-value OK \
  --state-reason "Workshop test complete" \
  --region "$AWS_REGION"
```