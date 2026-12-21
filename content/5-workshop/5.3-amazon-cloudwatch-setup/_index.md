---
title: "Amazon CloudWatch Setup"
date: 2026-12-21
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

## Overview

In this section, you will configure **Amazon CloudWatch Logs** to collect stdout/stderr logs from all five Docker Compose services (`gateway`, `catalog`, `analytics`, `admin`, and `pipeline`) in a single centralized log group (`/gamepulse/prod`) with **14-day retention**—eliminating manual SSH log hunting and preventing local disk exhaustion on the `t3.small` EC2 host.

---

## 5.3.1. Create the Log Group and Enforce 14-Day Retention

By default, newly created CloudWatch Log Groups retain logs **indefinitely**, which gradually increases storage charges. Create `/gamepulse/prod` and immediately apply a 14-day retention policy in **AWS CloudShell**:

```bash
aws logs create-log-group \
  --log-group-name "$LOG_GROUP" \
  --region "$AWS_REGION"

aws logs put-retention-policy \
  --log-group-name "$LOG_GROUP" \
  --retention-in-days 14 \
  --region "$AWS_REGION"
```

Verify the log group and confirm `RetentionDays` equals `14`:

```bash
aws logs describe-log-groups \
  --log-group-name-prefix "$LOG_GROUP" \
  --region "$AWS_REGION" \
  --query "logGroups[].{Name:logGroupName,RetentionDays:retentionInDays,StoredBytes:storedBytes}" \
  --output table
```

> **Tip:** If `/gamepulse/prod` already exists, `create-log-group` returns `ResourceAlreadyExistsException`. You can safely ignore that error and still run `put-retention-policy` to guarantee the 14-day cap is active.

---

## 5.3.2. Update EC2 IAM Inline Policy (`iam-ec2-s3-policy.json`)

Previously, `gamepulse-ec2-role` could list objects under `raw/` (where `raw/gamepulse-test.txt` existed) but returned `AccessDenied` on the bucket root `s3://gamepulse-data-prod/`. Updating the role's inline policy with `Project-GamePulse/infra/aws/iam-ec2-s3-policy.json` resolves that issue and grants least-privilege access for:

* **CloudWatch Logs:** Write permissions (`CreateLogGroup`, `CreateLogStream`, `PutLogEvents`, `DescribeLogStreams`) scoped strictly to `/gamepulse/prod`.
* **Amazon S3:** Prefix-scoped object access strictly to `raw/*`, `dumps/*`, and `athena-results/*` inside `gamepulse-data-prod`.
* **SSM Parameter Store:** Read-only access under `/gamepulse/prod/*`.

Apply the policy from **AWS CloudShell** (inside your cloned `Project-GamePulse` repository root):

```bash
aws iam put-role-policy \
  --role-name "$EC2_ROLE_NAME" \
  --policy-name gamepulse-ec2-s3-ssm-logs \
  --policy-document file://Project-GamePulse/infra/aws/iam-ec2-s3-policy.json
```

Confirm `AmazonSSMManagedInstanceCore` is also attached to `gamepulse-ec2-role` so Session Manager and Run Command function without SSH keys:

```bash
aws iam list-attached-role-policies --role-name "$EC2_ROLE_NAME"
```

---

## 5.3.3. Configure the Docker `awslogs` Driver

`Project-GamePulse/docker-compose.prod.yml` (on branch `chore/devops-cloud-native` @ `4a2ddad`) defines a reusable YAML anchor (`x-awslogs`) so every service inherits consistent CloudWatch settings without repetition:

```yaml
x-awslogs: &awslogs
  driver: awslogs
  options:
    awslogs-region: ap-southeast-2
    awslogs-group: /gamepulse/prod
    awslogs-create-group: "true"
```

Each service attaches `logging: *awslogs` and sets a unique `awslogs-stream-prefix` (`gateway`, `catalog`, `analytics`, `admin`, `pipeline`), making it easy to filter logs by microservice during incident triage.

### Roll Out on EC2

Connect to `i-06cc4f512934ed308` via **SSM Session Manager** (or SSH), change to `~/Project-GamePulse`, validate the Compose configuration, and recreate containers:

```bash
cd ~/Project-GamePulse
docker compose -f docker-compose.prod.yml config -q
docker compose -f docker-compose.prod.yml up -d
```

Confirm all runtime containers are healthy (with `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges:true`, and RDS CA `verify-full` active):

```bash
docker compose -f docker-compose.prod.yml ps
```

---

## 5.3.4. Verify Log Streams in CloudWatch

After containers run for 1–2 minutes, verify log streams are being created under `/gamepulse/prod`:

```bash
aws logs describe-log-streams \
  --log-group-name "$LOG_GROUP" \
  --region "$AWS_REGION" \
  --order-by LastEventTime \
  --descending \
  --max-items 10 \
  --query "logStreams[].{Stream:logStreamName,LastEvent:lastEventTimestamp}" \
  --output table
```

You can also inspect recent events from the CLI:

```bash
aws logs tail "$LOG_GROUP" --since 10m --region "$AWS_REGION"
```

> **Screenshot Evidence (add to `static/img/`):**  
> Capture **CloudWatch → Log groups → `/gamepulse/prod`** showing **14 days** retention and the active service streams, save as `static/img/cloudwatch-logs.png`, and include it here as `![CloudWatch Logs](/img/cloudwatch-logs.png)`.
