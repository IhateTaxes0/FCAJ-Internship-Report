---
title: "5.1. Architecture and Overview"
date: 2026-12-21
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

## Overview

This workshop implements the observability, alerting, and storage cost-governance layer on top of the deployed **Project-GamePulse** production environment in AWS Region `ap-southeast-2` (Sydney), Account `740637886000`.

![GamePulse Architecture](/img/architech.jpg)

![GamePulse Full DevOps Architecture](/img/devops-graph.png)
### Live Production Baseline (Team Infrastructure)

| Component | Exact Configuration | Notes |
|---|---|---|
| **AWS Account / Region** | `740637886000` / `ap-southeast-2` (Sydney) | All workshop resources live in this region |
| **EC2 Instance** | `gamepulse-production` (`i-06cc4f512934ed308`), IP `16.178.133.87` | Ubuntu 24.04 LTS, `1.9 GiB` RAM + `2.0 GiB` swap, `22 GiB` free disk |
| **Container Runtime** | Docker `29.10.2`, Docker Compose `v5.8.1`, AWS CLI `2.44.3` | Hosts `gateway` (Caddy 2), `catalog` (`:3001`), `analytics` (`:3002`), `admin` (`:3003`), optional `pipeline` |
| **EC2 IAM Role** | `gamepulse-ec2-role` (Instance Profile) | No static AWS access keys stored on disk |
| **RDS Database** | `gamepulse-db.cjq8koaeie0a.ap-southeast-2.rds.amazonaws.com:5432` | PostgreSQL `18.4`, DB `gamepulse`, private VPC IP `172.31.48.26`, `sg-rds` allows `5432/tcp` solely from `sg-ec2` |
| **Database TLS** | `sslmode=verify-full&sslrootcert=/etc/ssl/certs/rds-ca.pem` | 114-certificate AWS RDS Global CA bundle mounted read-only |
| **S3 Data Lake** | `s3://gamepulse-data-prod` (`RAW_STORAGE=s3`) | Block Public Access ON, SSE-S3 enabled |
| **CloudFront** | **Explicitly Excluded** | Caddy 2 serves both Vue 3 SPAs directly (`/` and `/admin/`) |

### Workshop Scope (3 AWS Features)

1. **Amazon CloudWatch:** Aggregates stdout/stderr logs from all 5 Docker Compose services via the `awslogs` driver into `/gamepulse/prod` with 14-day retention, and monitors EC2/RDS metrics and alarms.
2. **Amazon SNS:** Receives alarm state transitions from CloudWatch and delivers operational notifications via email (`gamepulse-prod-alerts`).
3. **Amazon S3 Lifecycle:** Automatically tiers `raw/` to `STANDARD_IA` (30 days; abort multipart after 7 days), moves `dumps/` to `GLACIER_IR` (30 days; expire after 90 days), and expires `athena-results/` after 7 days.

### Repository & Deployment Status

All cloud-native operational files (`docker-compose.prod.yml` `awslogs`, `iam-ec2-s3-policy.json`, `s3-lifecycle.json`, and `infra/aws/README.md`) are committed and locally validated on branch **`chore/devops-cloud-native`** at commit **`4a2ddad`** (rebased onto `origin/main` `15185f6`, PR pending merge).