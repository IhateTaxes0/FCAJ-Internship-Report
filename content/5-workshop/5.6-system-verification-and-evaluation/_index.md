---
title: "5.6. System Verification and Evaluation"
date: 2026-12-21
weight: 6
chapter: false
pre: "<b>5.6. </b>"
---

## Verification Checklist

| Component | Verification Step | Expected Result |
|---|---|---|
| **CloudWatch Logs** | Open **CloudWatch → Log groups → `/gamepulse/prod`** | Log streams exist for `gateway`, `catalog`, `admin`, `analytics`, and `pipeline`; retention = **14 days** |
| **CloudWatch Alarms** | Open **CloudWatch → Alarms** | Alarms show state `OK` after test reset |
| **Amazon SNS** | Check **SNS → Topics → `gamepulse-prod-alerts`** | Email subscription status = **Confirmed**; test email received |
| **S3 Lifecycle** | Open **S3 → `gamepulse-data-prod` → Management → Lifecycle rules** | All 3 prefix rules (`raw/`, `dumps/`, `athena-results/`) show **Enabled** |
| **IAM Scope** | Review `gamepulse-ec2-role` inline policy | Scoped to `/gamepulse/prod` logs and `gamepulse-data-prod` prefixes only |

## Cost & Operational Evaluation

- **Log Costs:** Capped by enforcing 14-day retention on `/gamepulse/prod`.
- **Alerting Costs:** Minimal SNS email volume at demonstration scale.
- **Storage Costs:** Automated transition of `raw/` to `STANDARD_IA`, `dumps/` to `GLACIER_IR`, and 7-day expiry of `athena-results/` eliminates manual cleanup and prevents unbounded growth.
