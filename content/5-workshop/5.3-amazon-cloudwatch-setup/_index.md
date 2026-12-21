---
title: "5.3. Amazon CloudWatch Setup"
date: 2026-12-21
weight: 3
chapter: false
pre: "<b>5.3. </b>"
---

## 5.3.1. Create Log Group and Set Retention

In **AWS CloudShell** (`ap-southeast-2`), create the centralized log group and enforce **14-day retention**:

```bash
aws logs create-log-group \
  --log-group-name /gamepulse/prod \
  --region ap-southeast-2

aws logs put-retention-policy \
  --log-group-name /gamepulse/prod \
  --retention-in-days 14 \
  --region ap-southeast-2
```

Verify the retention setting:

```bash
aws logs describe-log-groups \
  --log-group-name-prefix /gamepulse/prod \
  --region ap-southeast-2
```

## 5.3.2. Configure Docker `awslogs` Driver

Ensure `Project-GamePulse/docker-compose.prod.yml` defines the `x-awslogs` YAML anchor targeting `/gamepulse/prod` in `ap-southeast-2` and attaches it to all five services (`gateway`, `catalog`, `admin`, `analytics`, `pipeline`) with distinct `awslogs-stream-prefix` values.

Validate and recreate the containers on EC2:

```bash
docker compose -f docker-compose.prod.yml config -q
docker compose -f docker-compose.prod.yml up -d
```

## 5.3.3. Configure EC2 IAM Permissions for CloudWatch Logs

Verify the EC2 instance profile (`gamepulse-ec2-role`) includes the least-privilege CloudWatch Logs permissions from `infra/aws/iam-ec2-s3-policy.json` scoped strictly to `/gamepulse/prod`:

- `logs:CreateLogGroup`
- `logs:CreateLogStream`
- `logs:PutLogEvents`
- `logs:DescribeLogStreams`
