---
title: "3.2. Operational Alerting with Amazon SNS"
date: 2026-12-21
weight: 2
chapter: false
pre: "<b>3.2. </b>"
---

## Overview

Metrics and logs only help if the team knows when something goes wrong. Because **Project-GamePulse** runs on a single EC2 instance (`t3.small` class, `1.9 GiB` RAM + `2.0 GiB` swap) and a Single-AZ RDS PostgreSQL `18.4` instance, proactive notification is essential. **Amazon Simple Notification Service (SNS)** connects CloudWatch Alarms directly to email notifications for timely incident response.

## Alerting Workflow

1. **CloudWatch** evaluates EC2 and RDS metrics on 5-minute periods.
2. When a threshold is breached (for example, `CPUUtilization > 80%` for 2 consecutive periods or `StatusCheckFailed >= 1`), the alarm transitions from `OK` to `ALARM`.
3. The alarm publishes an event to the SNS topic **`gamepulse-prod-alerts`** in `ap-southeast-2`.
4. **Amazon SNS** delivers a formatted email notification to all confirmed subscribers.

## Setup Commands (AWS CloudShell)

```bash
# 1. Create the SNS topic
aws sns create-topic \
  --name gamepulse-prod-alerts \
  --region ap-southeast-2

# 2. Subscribe an email endpoint
aws sns subscribe \
  --topic-arn arn:aws:sns:ap-southeast-2:740637886000:gamepulse-prod-alerts \
  --protocol email \
  --notification-endpoint you@example.com \
  --region ap-southeast-2
```

After subscribing, the recipient must click the **Confirm subscription** link in the AWS confirmation email before alerts will be delivered.

## Testing End-to-End Delivery

Rather than waiting for a real outage, verify the alert path using `set-alarm-state`:

```bash
aws cloudwatch set-alarm-state \
  --alarm-name gamepulse-ec2-high-cpu \
  --state-value ALARM \
  --state-reason "Verification test for SNS email delivery" \
  --region ap-southeast-2
```

## Lessons Learned

1. **Test subscriptions early:** Unconfirmed SNS email subscriptions silently drop alerts.
2. **Use clear alarm naming:** Naming alarms with the environment and resource (e.g., `gamepulse-ec2-high-cpu`) makes incoming alert emails immediately actionable.
3. **Avoid noisy thresholds:** Requiring 2 consecutive evaluation periods on CPU alarms avoids false positives during brief Docker builds or restarts.
