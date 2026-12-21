---
title: "Architecture and Overview"
date: 2026-12-21
weight: 1
chapter: false
pre: "<b>5.1. </b>"
---

## Overview

This workshop implements the **observability, alerting, and storage cost-governance layer** on top of the live **Project-GamePulse** production environment in AWS Region `ap-southeast-2` (Sydney), Account `740637886000`.

![GamePulse Architecture](/img/architech.jpg)

---

## End-to-End DevOps Flow (CloudWatch, SNS & S3 Lifecycle)

The diagram below highlights the complete **Project-GamePulse** architecture along with the three DevOps workflows added in this workshop—container log streaming (`awslogs` → CloudWatch Logs), alarm notifications (CloudWatch Alarms → SNS → Email), and automated S3 Lifecycle tiering/expiration:

```mermaid
flowchart TB
    User["User (Browser)"] -. "DNS Resolution" .-> DNS["DuckDNS<br/>(pjgamepulse.duckdns.org)"]
    GH["GitHub Actions"] -->|Push Images| GHCR["GHCR<br/>(Container Registry)"]

    subgraph AWS["AWS Cloud — ap-southeast-2 (Sydney) | Account 740637886000"]
        subgraph VPC["Amazon VPC"]
            IGW["Internet Gateway"]
            subgraph PubSub["Public Subnet (EC2 Security Group)"]
                EC2["EC2: gamepulse-production<br/>t3.small | i-06cc4f512934ed308<br/>Docker Compose: Caddy, Catalog,<br/>Analytics, Admin, Pipeline (opt.)"]
            end
            subgraph PrivSub["Private Subnet (RDS Security Group)"]
                RDS["RDS PostgreSQL 18.4<br/>gamepulse-db | db.t4g.micro<br/>Single-AZ (verify-full TLS)"]
            end
        end

        IAM["AWS IAM<br/>gamepulse-ec2-role<br/>(Instance Profile)"] -.->|Scoped Access| EC2
        STS["AWS STS<br/>(OIDC Smoke Test)"] -.->|Temp Creds| GH
        SSM["AWS Systems Manager<br/>(Session Mgr / Run Cmd)"] -.->|Admin| EC2
        BUD["AWS Budgets<br/>(Cost Monitoring)"]

        subgraph Observability["DevOps: Monitoring & Alerting"]
            CWLogs["CloudWatch Logs<br/>/gamepulse/prod<br/>(14-day retention)"]
            CWAlarms["CloudWatch Metrics & Alarms<br/>EC2 CPU / StatusCheck<br/>RDS CPU / FreeStorage"]
            SNS["Amazon SNS<br/>gamepulse-prod-alerts"]
        end

        subgraph Storage["DevOps: S3 Data Lake & Lifecycle"]
            S3["Amazon S3<br/>s3://gamepulse-data-prod<br/>• raw/ → STANDARD_IA (30d), abort multipart (7d)<br/>• dumps/ → GLACIER_IR (30d), expire (90d)<br/>• athena-results/ → expire (7d)"]
            Glue["AWS Glue Data Catalog"]
            Athena["Amazon Athena<br/>(Serverless SQL)"]
        end
    end

    Email["Team Email<br/>(Confirmed Subscriber)"]

    User -->|"HTTPS :443 / HTTP :80 redirect"| IGW --> EC2
    EC2 -->|"TCP :5432"| RDS
    EC2 -->|Pull Images| GHCR
    GH -->|"SSH Deploy :22"| EC2

    EC2 -->|"awslogs driver<br/>(5 services)"| CWLogs
    EC2 -.->|"Metrics"| CWAlarms
    RDS -.->|"Metrics"| CWAlarms
    CWAlarms -->|"ALARM / OK"| SNS
    SNS -->|"Email Notification"| Email

    EC2 -->|"Upload Raw / Snapshots"| S3
    Athena -->|"Read CSV / Write Results"| S3
    Athena -.->|"Table Metadata"| Glue
```

---

## Live Production Baseline (Team Infrastructure)

The table below summarizes the existing infrastructure owned by teammates that this workshop builds upon:

| Component | Exact Configuration | Operational Notes |
|---|---|---|
| **AWS Account / Region** | `740637886000` / `ap-southeast-2` (Sydney) | All resources in this workshop are deployed in Sydney |
| **EC2 Instance** | `gamepulse-production` (`i-06cc4f512934ed308`), IP `16.178.133.87` | Ubuntu 24.04 LTS, `1.9 GiB` RAM + `2.0 GiB` swap, `22 GiB` free disk |
| **Container Runtime** | Docker `29.10.2`, Docker Compose `v5.8.1`, AWS CLI `2.44.3` | Hosts `gateway` (Caddy 2), `catalog` (`:3001`), `analytics` (`:3002`), `admin` (`:3003`), optional `pipeline` |
| **EC2 IAM Role** | `gamepulse-ec2-role` (Instance Profile) | No static AWS access keys stored on disk; confirm `AmazonSSMManagedInstanceCore` is attached |
| **RDS Database** | `gamepulse-db.cjq8koaeie0a.ap-southeast-2.rds.amazonaws.com:5432` | PostgreSQL `18.4`, DB `gamepulse`, private VPC IP `172.31.48.26`, `sg-rds` admits TCP `5432` solely from `sg-ec2` |
| **Database TLS** | `sslmode=verify-full&sslrootcert=/etc/ssl/certs/rds-ca.pem` | 114-certificate AWS RDS Global CA bundle mounted read-only into DB containers |
| **S3 Data Lake** | `s3://gamepulse-data-prod` (`RAW_STORAGE=s3`) | Block Public Access ON, SSE-S3 encryption enabled |
| **Amazon CloudFront** | **Explicitly Excluded** | Caddy 2 serves both Vue 3 SPAs directly (`/` and `/admin/`); avoids `/api/admin/*` cookie forwarding issues |

---

## My DevOps Workshop Scope (3 AWS Features)

| AWS Service | Role in Project-GamePulse | Key Resource / Config |
|---|---|---|
| **Amazon CloudWatch** | Centralizes stdout/stderr logs from all 5 Docker Compose services and monitors EC2/RDS metrics and alarms | Log group `/gamepulse/prod` (**14-day retention**), `awslogs` driver in `docker-compose.prod.yml` |
| **Amazon SNS** | Delivers timely incident alerts via email whenever EC2 or RDS alarms change state (`ALARM` / `OK`) | Topic `gamepulse-prod-alerts` (`arn:aws:sns:ap-southeast-2:740637886000:gamepulse-prod-alerts`) |
| **Amazon S3 Lifecycle** | Automates storage tiering, multipart cleanup, and object expiration to keep storage lean | `infra/aws/s3-lifecycle.json` on `s3://gamepulse-data-prod` (`raw/`, `dumps/`, `athena-results/`) |

---

## Repository & Activation Status

* All cloud-native operational configs (`docker-compose.prod.yml` `awslogs` anchor, `iam-ec2-s3-policy.json`, `s3-lifecycle.json`, and `infra/aws/README.md`) are committed and locally validated on branch **`chore/devops-cloud-native`** at commit **`4a2ddad`** (rebased onto `origin/main` `15185f6`, PR pending merge).
* Because the local development PC has no `aws` CLI or AWS Admin credentials, AWS-side activation is performed directly from **AWS CloudShell** following `Project-GamePulse/infra/aws/README.md`.
