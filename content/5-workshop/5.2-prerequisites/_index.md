---
title: "Prerequisites"
date: 2026-12-21
weight: 2
chapter: false
pre: "<b>5.2. </b>"
---

## Required Accounts, Permissions & Resources

Before starting the hands-on steps, confirm you have access to the following:

### 1. AWS Access & IAM Permissions
* Access to **AWS CloudShell** in Region **`ap-southeast-2`** (Sydney), Account **`740637886000`**.
* IAM permissions to perform the actions required by this workshop:
  * **CloudWatch Logs:** `logs:CreateLogGroup`, `logs:PutRetentionPolicy`, `logs:DescribeLogGroups`
  * **CloudWatch Alarms:** `cloudwatch:PutMetricAlarm`, `cloudwatch:DescribeAlarms`, `cloudwatch:SetAlarmState`, `cloudwatch:DeleteAlarms`
  * **Amazon SNS:** `sns:CreateTopic`, `sns:Subscribe`, `sns:ListSubscriptionsByTopic`, `sns:DeleteTopic`
  * **Amazon S3:** `s3:PutLifecycleConfiguration`, `s3:GetLifecycleConfiguration`, `s3:DeleteBucketLifecycle`
  * **AWS IAM:** `iam:PutRolePolicy`, `iam:ListAttachedRolePolicies` (to update `gamepulse-ec2-role`)

### 2. Running Project-GamePulse Baseline
* EC2 instance **`gamepulse-production`** (`i-06cc4f512934ed308`, `16.178.133.87`) running Ubuntu 24.04 LTS.
* RDS PostgreSQL instance **`gamepulse-db`** (`db.t4g.micro`, Single-AZ).
* S3 bucket **`s3://gamepulse-data-prod`** with **Block Public Access ON** and **SSE-S3** encryption.
* Note on **EC2 remote access**: Inbound TCP `22` (SSH) may time out depending on security group IP rules; prefer **AWS Systems Manager Session Manager** once `AmazonSSMManagedInstanceCore` is verified on `gamepulse-ec2-role`.

### 3. Repository Artifacts (`KayMeo/Project-GamePulse`)
Ensure you have cloned or checked out branch **`chore/devops-cloud-native`** (`4a2ddad`, or `main` after merge) containing these files:

| File Path | Purpose |
|---|---|
| `Project-GamePulse/docker-compose.prod.yml` | Defines the `x-awslogs` anchor across all 5 services |
| `Project-GamePulse/infra/aws/iam-ec2-s3-policy.json` | Least-privilege inline IAM policy for S3, SSM read, and CloudWatch Logs |
| `Project-GamePulse/infra/aws/s3-lifecycle.json` | Prefix-based lifecycle tiering and expiration policy for `gamepulse-data-prod` |
| `Project-GamePulse/infra/aws/README.md` | Copy-paste AWS CloudShell activation runbook |

*Important EC2 note:* `~/Project-GamePulse` on `i-06cc4f512934ed308` was originally deployed from a `git archive` snapshot of `b02625d` rather than a full Git clone. Before pulling updated Compose files on EC2, convert it to a Git clone on `main` (or transfer the updated `docker-compose.prod.yml` securely).

### 4. Notification Endpoint
* A valid, monitored **email address** to receive and confirm the Amazon SNS subscription link.

---

## Set Environment Variables in AWS CloudShell

Open **AWS CloudShell** in `ap-southeast-2` and export the following variables so all commands in sections **5.3–5.7** can be copy-pasted cleanly:

```bash
export AWS_REGION="ap-southeast-2"
export AWS_ACCOUNT_ID="740637886000"
export EC2_INSTANCE_ID="i-06cc4f512934ed308"
export EC2_ROLE_NAME="gamepulse-ec2-role"
export RDS_IDENTIFIER="gamepulse-db"
export S3_BUCKET="gamepulse-data-prod"
export LOG_GROUP="/gamepulse/prod"
export SNS_TOPIC_NAME="gamepulse-prod-alerts"
export SNS_EMAIL="you@example.com"   # Replace with your real email address
```

Verify your active AWS account and region before making changes:

```bash
aws sts get-caller-identity
echo "Region: $AWS_REGION"
```
