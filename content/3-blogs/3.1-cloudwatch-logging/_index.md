---
title: "3.1. Centralized Logging and Monitoring with Amazon CloudWatch"
date: 2026-12-21
weight: 1
chapter: false
pre: "<b>3.1. </b>"
---

## Overview

Running a multi-container platform like **Project-GamePulse** on a single Amazon EC2 instance (`gamepulse-production`, `i-06cc4f512934ed308`) means logs are scattered across five Docker Compose services: `gateway`, `catalog`, `analytics`, `admin`, and `pipeline`. Inspecting logs via SSH and `docker logs` becomes difficult when containers restart or when correlating errors across services.

This blog summarizes how **Amazon CloudWatch Logs** and **CloudWatch Metrics & Alarms** were configured to centralize observability in `ap-southeast-2` (Sydney), AWS Account `740637886000`.

## Key Architecture

- **Log Group:** `/gamepulse/prod` in `ap-southeast-2`
- **Retention Policy:** **14 days** to prevent unbounded log storage growth
- **Docker Logging Driver:** Native `awslogs` driver shared across services using a YAML anchor (`x-awslogs`) in `docker-compose.prod.yml`
- **Stream Prefixes:** Distinct stream prefixes per service (`gateway`, `catalog`, `analytics`, `admin`, `pipeline`) for rapid filtering
- **IAM Least Privilege:** The EC2 instance profile (`gamepulse-ec2-role`, policy `infra/aws/iam-ec2-s3-policy.json`) grants CloudWatch Logs write permissions scoped strictly to `/gamepulse/prod`

## Docker Compose Configuration Pattern

```yaml
x-awslogs: &awslogs
  driver: awslogs
  options:
    awslogs-region: ap-southeast-2
    awslogs-group: /gamepulse/prod
    awslogs-create-group: "true"
```

Each service attaches `logging: *awslogs` and sets its own `awslogs-stream-prefix` so stdout and stderr are streamed directly off the host without storing large local log files on the 22 GiB free disk.

## Infrastructure Metrics & Alarms

Alongside container logs, CloudWatch tracks critical baseline metrics for:
- **EC2 (`gamepulse-production`):** `CPUUtilization` and `StatusCheckFailed`
- **RDS (`gamepulse-db`):** `CPUUtilization` and `FreeStorageSpace`

Keeping alarm definitions focused on actionable thresholds prevents alert fatigue and keeps monitoring costs predictable within the project's AWS credit budget.

## Lessons Learned

1. **Always set retention immediately:** By default, CloudWatch log groups retain logs forever. Enforcing a 14-day policy keeps storage costs low for academic and SME deployments.
2. **Use IAM instance roles, never static keys:** Letting Docker's `awslogs` driver authenticate through `gamepulse-ec2-role` avoids placing AWS access keys on EC2.
3. **Validate Compose YAML locally:** Running `PyYAML` checks and `docker compose config -q` catches indentation or anchor issues before deployment.
