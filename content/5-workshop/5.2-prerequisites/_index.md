---
title: "5.2. Prerequisites"
date: 2026-12-21
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

Before starting this workshop, verify the following:

- **AWS Console / CloudShell Access:** An IAM user or role with permissions for CloudWatch Logs, CloudWatch Alarms, SNS, S3 Lifecycle, and IAM inline policy updates in `ap-southeast-2`.
- **Active Repository Branch:** Access to `https://github.com/KayMeo/Project-GamePulse.git` with the **`chore/devops-cloud-native`** branch (`4a2ddad`) merged or checked out, containing:
  - `Project-GamePulse/docker-compose.prod.yml`
  - `Project-GamePulse/infra/aws/iam-ec2-s3-policy.json`
  - `Project-GamePulse/infra/aws/s3-lifecycle.json`
  - `Project-GamePulse/infra/aws/README.md`
- **EC2 Checkout Note:** `~/Project-GamePulse` on `i-06cc4f512934ed308` was originally deployed from a `git archive` snapshot of `b02625d` (not yet a Git clone). Convert it to a real Git clone on `main` (or copy the updated `docker-compose.prod.yml`).
- **SSH / SSM Access Note:** Port `22` may time out depending on security group IP rules; prefer **AWS Systems Manager Session Manager** once `AmazonSSMManagedInstanceCore` is confirmed on `gamepulse-ec2-role`.
- **Email Address:** A valid email address accessible to confirm the SNS subscription.

### Set Shell Variables in AWS CloudShell

```bash
export AWS_REGION="ap-southeast-2"
export AWS_ACCOUNT_ID="740637886000"
export EC2_INSTANCE_ID="i-06cc4f512934ed308"
export EC2_ROLE_NAME="gamepulse-ec2-role"
export S3_BUCKET="gamepulse-data-prod"
export LOG_GROUP="/gamepulse/prod"
export SNS_TOPIC_NAME="gamepulse-prod-alerts"
export SNS_EMAIL="you@example.com"
```