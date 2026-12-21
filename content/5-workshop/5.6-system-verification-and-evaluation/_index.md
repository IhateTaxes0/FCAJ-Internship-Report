---
title: "System Verification and Evaluation"
date: 2026-12-21
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

## Overview

Before handing off or finalizing documentation, validate all three layers—**local static checks**, **live AWS operational checks**, and **cost governance**—to ensure every configuration behaves as designed.

---

## 5.6.1. Local Static & Security Checks (Passed on `4a2ddad`)

| Check | Tool / Command | Result |
|---|---|---|
| IAM & Lifecycle JSON syntax | Python `json.load` on all 5 `infra/aws/*.json` files | **PASSED** |
| Workflow & Compose YAML syntax | `yaml.safe_load` + `awslogs` driver assertions | **PASSED** |
| Shell script syntax | `bash -n` on both `infra/scripts/*.sh` scripts | **PASSED** |
| CloudFront exclusion audit | `git grep -in cloudfront` across repo | **PASSED** (`0` hits) |
| Production dependency audit | `npm.cmd audit --omit=dev` | **PASSED** (`0` vulnerabilities) |

---

## 5.6.2. Live Operational Verification Checklist

| Component | How to Verify | Expected Result |
|---|---|---|
| **CloudWatch Logs** | **CloudWatch → Log groups → `/gamepulse/prod`** | Log streams exist for `gateway`, `catalog`, `admin`, `analytics`, and `pipeline`; retention = **14 days** |
| **CloudWatch Alarms** | `aws cloudwatch describe-alarms --alarm-name-prefix gamepulse-` | All 4 alarms exist and return `OK` after test reset |
| **Amazon SNS** | `aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN"` | Email subscription shows **Confirmed**; both `ALARM` and `OK` test emails received |
| **S3 Lifecycle** | **S3 → `gamepulse-data-prod` → Management → Lifecycle rules** | All 3 rules (`raw/`, `dumps/`, `athena-results/`) show **Enabled** |
| **S3 Public Access** | `aws s3api get-public-access-block --bucket gamepulse-data-prod` | All 4 Block Public Access settings = `true` |
| **IAM Least Privilege** | Inspect `gamepulse-ec2-role` inline policy | Scoped strictly to `/gamepulse/prod` logs, `/gamepulse/prod/*` SSM read, and the 3 S3 prefixes |
| **Application Health** | Live endpoint smoke test (**23/23** endpoints) | `gateway`, `catalog`, `analytics`, and `admin` return `HTTP 200 OK` *(Note: browser `/admin/` login cookie `gp_admin` requires HTTPS domain rather than plain `http://16.178.133.87/admin/`)* |

---

## 5.6.3. Common Troubleshooting Guide

| Symptom | Likely Cause | Fix |
|---|---|---|
| Docker fails to start with `awslogs` permission error | `gamepulse-ec2-role` missing CloudWatch Logs inline policy | Re-run `aws iam put-role-policy` from Section **5.3.2** |
| No log streams appear under `/gamepulse/prod` | Containers were not recreated after editing `docker-compose.prod.yml` | Run `docker compose -f docker-compose.prod.yml up -d` on EC2 |
| Test alarm fires but no email arrives | Subscription still in `PendingConfirmation` or filtered to spam | Confirm the AWS email link and re-check `list-subscriptions-by-topic` |
| `AccessDenied` on `s3://gamepulse-data-prod/` root | EC2 role only allowed `raw/*` prefix | Apply updated `infra/aws/iam-ec2-s3-policy.json` |
| `put-bucket-lifecycle-configuration` fails | Running command outside repo root / wrong file path | Verify `ls Project-GamePulse/infra/aws/s3-lifecycle.json` before applying |

---

## 5.6.4. Cost & Operational Evaluation

| Service | Cost Driver | Optimization Applied in This Workshop |
|---|---|---|
| **CloudWatch Logs** | Data ingested & stored (GB/month) | Enforced **14-day retention** on `/gamepulse/prod` to eliminate indefinite log storage |
| **CloudWatch Alarms** | Number of standard-resolution alarms | Limited to **4 high-signal alarms** (EC2 CPU/status, RDS CPU/storage) |
| **Amazon SNS** | Notifications published | Low email volume; zero recurring charge when idle |
| **Amazon S3 Lifecycle** | Storage tier volume & transition requests | Moves `raw/` to `STANDARD_IA` (30d), `dumps/` to `GLACIER_IR` (30d, expire 90d), expires `athena-results/` (7d), and aborts incomplete multipart uploads (7d) |

Within the team's **USD 200** AWS credit budget (and **USD 48.09/month** baseline estimate), this operational layer adds minimal incremental cost while protecting the team from silent outages and unbounded storage growth.
