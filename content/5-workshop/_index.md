---
title: "Workshop"
date: 2026-12-21
weight: 5
chapter: true
pre: "<b>5. </b>"
---

# GamePulse – AWS Observability, Alerting & Storage Lifecycle Workshop

This comprehensive hands-on workshop documents the **DevOps Engineering** operational layer for **Project-GamePulse** in AWS Region `ap-southeast-2` (Sydney), AWS Account `740637886000`. Rather than duplicating the core infrastructure baseline owned by other team members (Amazon EC2, Amazon RDS, and AWS IAM identity setup), this workshop focuses specifically on my three assigned day-two AWS capabilities:

1. **Amazon CloudWatch** — Centralized container log aggregation (`awslogs` driver streaming all 5 services into `/gamepulse/prod` with **14-day retention**) plus infrastructure health metrics and alarms for EC2 and RDS.
2. **Amazon SNS** — Automated operational incident notification via email (`gamepulse-prod-alerts`) triggered by CloudWatch Alarm state transitions.
3. **Amazon S3 Lifecycle** — Automated storage tiering, incomplete multipart upload cleanup, and object expiration on `s3://gamepulse-data-prod` to keep long-term storage costs minimal.

---

## Why This Workshop Matters

Operating a containerized web application and data pipeline on a single `t3.small`-class EC2 instance (`1.9 GiB` RAM + `2.0 GiB` swap) and a Single-AZ RDS PostgreSQL `18.4` instance comes with real operational risks:

* **Scattered logs across containers:** Checking `docker logs` over SSH makes troubleshooting slow and loses visibility when containers restart or crash.
* **No automatic multi-AZ failover:** Without proactive alerting, CPU spikes, disk pressure, or instance status check failures can go unnoticed until users report downtime.
* **Unbounded storage growth:** Storing immutable raw API payloads (`raw/`), database backup dumps (`dumps/`), and temporary Athena query outputs (`athena-results/`) indefinitely in S3 Standard steadily increases monthly charges.

By completing this workshop, you will implement a lightweight, low-cost, pay-per-use operational layer that solves all three problems without running heavy always-on monitoring agents or adding unnecessary managed services.

---

## Workshop Objectives

By the end of this workshop, you will be able to:

* Create and configure the `/gamepulse/prod` CloudWatch Log Group with an explicit **14-day retention policy**.
* Update and verify least-privilege IAM permissions on `gamepulse-ec2-role` using `infra/aws/iam-ec2-s3-policy.json` so Docker ships logs without static AWS access keys.
* Configure and roll out Docker's native `awslogs` logging driver across all five Compose services (`gateway`, `catalog`, `analytics`, `admin`, and `pipeline`) with distinct stream prefixes.
* Create the `gamepulse-prod-alerts` Amazon SNS topic, confirm email subscriptions, and wire EC2/RDS CloudWatch Alarms for both `ALARM` and `OK` transitions.
* Test end-to-end alert delivery using `aws cloudwatch set-alarm-state` without waiting for a real outage.
* Apply and verify `infra/aws/s3-lifecycle.json` on `s3://gamepulse-data-prod` covering `raw/`, `dumps/`, and `athena-results/`.
* Execute local static validation, live operational verification checks, and safe resource cleanup.

---

## Estimated Time & Cost

| Item | Estimate |
|---|---|
| **Completion Time** | ~45–60 minutes (via AWS CloudShell + EC2 Session Manager) |
| **Difficulty** | Intermediate (AWS CLI, Docker Compose, IAM JSON, S3) |
| **Incremental Cost** | Minimal / Free-Tier friendly — capped by 14-day log retention, 4 targeted alarms, low-volume SNS email, and automated S3 tiering/expiration |

---

## Workshop Contents

| Section | Topic | What You Will Build / Verify |
|---|---|---|
| **[5.1. Architecture and Overview](5.1-architecture-and-overview/)** | Baseline & DevOps Scope | Full architecture diagram, Mermaid data/alert flow, and exact AWS resource inventory |
| **[5.2. Prerequisites](5.2-prerequisites/)** | Environment Setup | Required tools, repository branch (`chore/devops-cloud-native`), IAM permissions, and CloudShell variables |
| **[5.3. Amazon CloudWatch Setup](5.3-amazon-cloudwatch-setup/)** | Centralized Logging | `/gamepulse/prod` log group (14d), `iam-ec2-s3-policy.json` update, and Docker `awslogs` rollout |
| **[5.4. Amazon SNS & Alarms Setup](5.4-amazon-sns-and-alarms-setup/)** | Incident Alerting | `gamepulse-prod-alerts` topic, email confirmation, EC2/RDS alarms, and end-to-end alert testing |
| **[5.5. Amazon S3 Lifecycle Setup](5.5-amazon-s3-lifecycle-setup/)** | Storage Governance | Prefix layout review, `s3-lifecycle.json` policy application, and active rule verification |
| **[5.6. System Verification & Evaluation](5.6-system-verification-and-evaluation/)** | Readiness & Cost | Local static checks, live verification checklist, troubleshooting table, and cost review |
| **[5.7. Cleanup](5.7-cleanup/)** | Decommissioning | Safe teardown steps after preserving backups and report screenshots |
