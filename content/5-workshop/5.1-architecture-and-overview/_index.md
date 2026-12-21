---
title: "5.1. Architecture and Overview"
date: 2026-12-21
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

## Overview

This workshop implements the observability, alerting, and storage cost-governance layer on top of the deployed **Project-GamePulse** production environment in AWS Region `ap-southeast-2` (Sydney), Account `740637886000`.

![architechture](/images/architech.jpg)

### Core Baseline

- **Compute:** Amazon EC2 (`gamepulse-production`, `i-06cc4f512934ed308`, Ubuntu 24.04 LTS, `1.9 GiB` RAM + `2.0 GiB` swap) running Docker Compose (`gateway`, `catalog`, `analytics`, `admin`, and optional `pipeline`).
- **Database:** Private Amazon RDS PostgreSQL `18.4` (`gamepulse-db`, `db.t4g.micro`, Single-AZ).
- **Object Storage:** Amazon S3 bucket `s3://gamepulse-data-prod` (Block Public Access ON, SSE-S3 enabled).

### Workshop Scope (3 AWS Features)

1. **Amazon CloudWatch:** Aggregates stdout/stderr logs from all 5 Docker Compose services via the `awslogs` driver into `/gamepulse/prod` with 14-day retention, and monitors EC2/RDS metrics and alarms.
2. **Amazon SNS:** Receives alarm state transitions from CloudWatch and delivers operational notifications via email (`gamepulse-prod-alerts`).
3. **Amazon S3 Lifecycle:** Automatically tiers `raw/` to `STANDARD_IA` (30 days; abort multipart after 7 days), moves `dumps/` to `GLACIER_IR` (30 days; expire after 90 days), and expires `athena-results/` after 7 days.
