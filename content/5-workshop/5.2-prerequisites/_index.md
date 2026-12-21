---
title: "5.2. Prerequisites"
date: 2026-12-21
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

## Required Accounts, Tools & Resources

Before beginning this workshop, confirm the following are ready:

- **AWS Account Access:** IAM permissions (or AWS CloudShell access in `ap-southeast-2`) to manage CloudWatch, SNS, S3, and IAM policies.
- **Running Infrastructure:**
  - EC2 instance `gamepulse-production` (`i-06cc4f512934ed308`)
  - RDS PostgreSQL instance `gamepulse-db`
  - S3 bucket `s3://gamepulse-data-prod`
- **Repository Artifacts (`KayMeo/Project-GamePulse`):**
  - `Project-GamePulse/docker-compose.prod.yml`
  - `Project-GamePulse/infra/aws/iam-ec2-s3-policy.json`
  - `Project-GamePulse/infra/aws/s3-lifecycle.json`
  - `Project-GamePulse/infra/aws/README.md`
- **Notification Endpoint:** A valid email address accessible to confirm the Amazon SNS subscription.

## Environment Variable Setup (CloudShell)

```bash
export AWS_REGION="ap-southeast-2"
export AWS_ACCOUNT_ID="740637886000"
export EC2_INSTANCE_ID="i-06cc4f512934ed308"
export S3_BUCKET="gamepulse-data-prod"
export LOG_GROUP="/gamepulse/prod"
export SNS_TOPIC_NAME="gamepulse-prod-alerts"
```
