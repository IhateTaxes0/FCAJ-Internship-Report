---
title: "5. Workshop"
date: 2026-12-21
weight: 5
chapter: true
pre: "<b>5. </b>"
---

# GamePulse – AWS Observability, Alerting & Storage Lifecycle Workshop

This workshop provides a step-by-step guide to configuring centralized container logging, automated operational alerting, and cost-efficient storage lifecycle management for the **GamePulse** platform on AWS (`ap-southeast-2`, AWS Account `740637886000`), focusing on **Amazon CloudWatch**, **Amazon SNS**, and **Amazon S3 Lifecycle**.

### Workshop Objectives

- Configure centralized container logging with **Amazon CloudWatch Logs** (`awslogs` driver) and 14-day retention.
- Set up **CloudWatch Alarms** to monitor critical EC2 and RDS health metrics.
- Create and subscribe **Amazon SNS** topics for automated incident notification delivery.
- Apply **Amazon S3 Lifecycle** rules on `s3://gamepulse-data-prod` to automate tiering and expiration.
- Verify log ingestion, alarm-to-SNS notifications, and S3 lifecycle policy behavior.
- Perform resource cleanup to prevent unnecessary AWS charges.

### Workshop Contents

1. [5.1. Architecture and Overview](5.1-architecture-and-overview/)
2. [5.2. Prerequisites](5.2-prerequisites/)
3. [5.3. Amazon CloudWatch Setup](5.3-amazon-cloudwatch-setup/)
4. [5.4. Amazon SNS & CloudWatch Alarms Setup](5.4-amazon-sns-and-alarms-setup/)
5. [5.5. Amazon S3 Lifecycle Setup](5.5-amazon-s3-lifecycle-setup/)
6. [5.6. System Verification and Evaluation](5.6-system-verification-and-evaluation/)
7. [5.7. Cleanup](5.7-cleanup/)
