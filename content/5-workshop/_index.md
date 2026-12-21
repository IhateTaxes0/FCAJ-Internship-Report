---
title: "Workshop"
date: 2026-12-21
weight: 5
chapter: true
pre: "<b>5. </b>"
---

### Chapter 5

# Workshop

## GamePulse — AWS Observability, Alerting & Storage Lifecycle Workshop

This hands-on workshop documents the **DevOps Engineering** operational layer for **Project-GamePulse** in AWS Region `ap-southeast-2` (Sydney), AWS Account `740637886000`. While core compute (`EC2`), database (`RDS`), and IAM identity baseline are owned by other team members, this workshop focuses on my three assigned AWS features:

1. **Amazon CloudWatch** — Centralized container logging (`awslogs` driver → `/gamepulse/prod`, 14-day retention) plus EC2 and RDS health metrics and alarms.
2. **Amazon SNS** — Automated operational incident alerting via email (`gamepulse-prod-alerts`).
3. **Amazon S3 Lifecycle** — Automated storage tiering, multipart upload cleanup, and expiration on `s3://gamepulse-data-prod`.

### Workshop Contents

- **5.1.** Architecture and Overview
- **5.2.** Prerequisites
- **5.3.** Amazon CloudWatch Setup
- **5.4.** Amazon SNS & CloudWatch Alarms Setup
- **5.5.** Amazon S3 Lifecycle Setup
- **5.6.** System Verification and Evaluation
- **5.7.** Cleanup