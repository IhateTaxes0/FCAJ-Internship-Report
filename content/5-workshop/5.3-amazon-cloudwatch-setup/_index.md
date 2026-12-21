---
title: "5.3. Amazon CloudWatch Setup"
date: 2026-12-21
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

### 5.3.1. Create the Log Group and Enforce 14-Day Retention

By default, CloudWatch log groups keep logs forever. Creating `/gamepulse/prod` with an explicit **14-day retention policy** protects the project's budget and prevents old container output from accumulating indefinitely:

```bash
aws logs create-log-group \
  --log-group-name "$LOG_GROUP" \
  --region "$AWS_REGION"

aws logs put-retention-policy \
  --log-group-name "$LOG_GROUP" \
  --retention-in-days 14 \
  --region "$AWS_REGION"
```

Confirm the group and retention policy exist:

```bash
aws logs describe-log-groups \
  --log-group-name-prefix "$LOG_GROUP" \
  --region "$AWS_REGION" \
  --query "logGroups[].{Name:logGroupName,RetentionDays:retentionInDays}"
```

### 5.3.2. Update EC2 IAM Inline Policy (`iam-ec2-s3-policy.json`)

Initially, `gamepulse-ec2-role` could list `raw/` (where `raw/gamepulse-test.txt` existed) but received `AccessDenied` on the bucket root `s3://gamepulse-data-prod/`. Updating the inline policy with `Project-GamePulse/infra/aws/iam-ec2-s3-policy.json` fixes that and grants least-privilege access for:

- **S3:** scoped strictly to `raw/*`, `dumps/*`, and `athena-results/*` inside `gamepulse-data-prod`
- **SSM Parameter Store:** read-only under `/gamepulse/prod/*`
- **CloudWatch Logs:** write permissions scoped strictly to `/gamepulse/prod`

Apply the policy in CloudShell (from inside the cloned repository):

```bash
aws iam put-role-policy \
  --role-name "$EC2_ROLE_NAME" \
  --policy-name gamepulse-ec2-s3-ssm-logs \
  --policy-document file://Project-GamePulse/infra/aws/iam-ec2-s3-policy.json
```

Verify `AmazonSSMManagedInstanceCore` is attached:

```bash
aws iam list-attached-role-policies --role-name "$EC2_ROLE_NAME"
```

### 5.3.3. Configure and Roll Out Docker `awslogs` Driver

In `Project-GamePulse/docker-compose.prod.yml` (on `chore/devops-cloud-native` @ `4a2ddad`), all 5 services (`gateway`, `catalog`, `admin`, `analytics`, and `pipeline`) use Docker's native `awslogs` logging driver targeting `/gamepulse/prod` in `ap-southeast-2`, each with its own stream prefix.

On EC2 (`~/Project-GamePulse`), validate the Compose file and recreate containers:

```bash
docker compose -f docker-compose.prod.yml config -q
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml ps
```