---
title: "5.4. Amazon SNS & CloudWatch Alarms Setup"
date: 2026-12-21
weight: 4
chapter: false
pre: "<b>5.4. </b>"
---

## 5.4.1. Create an SNS Topic and Email Subscription

1. Create the SNS topic for operational alerts:

```bash
aws sns create-topic \
  --name gamepulse-prod-alerts \
  --region ap-southeast-2
```

2. Subscribe your email address and click **Confirm subscription** in the email sent by AWS:

```bash
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-southeast-2:740637886000:gamepulse-prod-alerts \
  --protocol email \
  --notification-endpoint you@example.com \
  --region ap-southeast-2
```

## 5.4.2. Create EC2 and RDS CloudWatch Alarms

Create an **EC2 High CPU Alarm** wired to the SNS topic:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-ec2-high-cpu \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-06cc4f512934ed308 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --alarm-actions arn:aws:sns:ap-southeast-2:740637886000:gamepulse-prod-alerts \
  --region ap-southeast-2
```

Create an **EC2 Status Check Failed Alarm**:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name gamepulse-ec2-status-check-failed \
  --namespace AWS/EC2 \
  --metric-name StatusCheckFailed \
  --dimensions Name=InstanceId,Value=i-06cc4f512934ed308 \
  --statistic Maximum \
  --period 60 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:ap-southeast-2:740637886000:gamepulse-prod-alerts \
  --region ap-southeast-2
```

Optionally configure equivalent alarms for **RDS (`gamepulse-db`)** monitoring `CPUUtilization` and `FreeStorageSpace`.

## 5.4.3. Test Alarm-to-SNS Notification Delivery

Trigger a controlled test notification:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name gamepulse-ec2-high-cpu \
  --state-value ALARM \
  --state-reason "Workshop test notification" \
  --region ap-southeast-2
```

Verify the email arrives in your inbox, then reset the alarm to `OK`:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name gamepulse-ec2-high-cpu \
  --state-value OK \
  --state-reason "Test complete" \
  --region ap-southeast-2
```
