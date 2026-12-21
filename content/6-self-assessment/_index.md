---
title: "6. Self-Assessment"
date: 2026-12-21
weight: 6
chapter: true
pre: "<b>6. </b>"
---

# 6. Self-Assessment

During my **11-week** DevOps internship on **Project-GamePulse** in the **First Cloud AI Journey** program, I transitioned from foundational cloud concepts to owning production observability, operational alerting, and storage cost governance on AWS.

## Strengths & Achievements

- **Focused Operational Ownership:** Delivered three non-overlapping AWS capabilities—**Amazon CloudWatch**, **Amazon SNS**, and **Amazon S3 Lifecycle**—complementing the core EC2, RDS, and IAM work owned by my teammates.
- **Security & Least-Privilege Mindset:** Applied scoped IAM permissions (`infra/aws/iam-ec2-s3-policy.json`) restricted to `/gamepulse/prod` and the three S3 prefixes (`raw/`, `dumps/`, `athena-results/`), enforced strict `sslmode=verify-full` RDS TLS verification with the 114-cert AWS CA bundle, and verified container hardening controls.
- **Validation Discipline:** Verified all configuration artifacts locally (`json.load`, `PyYAML`, `bash -n`, `npm audit --omit=dev` with 0 vulnerabilities) and checked **23/23** live endpoints returning `HTTP 200 OK`.
- **Clear Documentation & Handoff:** Produced a reproducible AWS CloudShell activation runbook (`infra/aws/README.md`) and structured technical documentation.

## Areas for Improvement

- **Automation Coverage:** Expanding CloudWatch monitoring to include application-level metric filters (HTTP `5xx` error rates and API latency) would further speed up incident triage.
- **End-to-End Alert Routing:** Testing SNS integration with chat webhooks (such as Slack or Discord) in addition to email would improve team responsiveness.
- **Continuous Cost Review:** Reviewing S3 access metrics over a longer runtime window will help fine-tune `STANDARD_IA` and `GLACIER_IR` transition timings.
