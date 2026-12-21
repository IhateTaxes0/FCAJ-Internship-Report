---
title: "Self-Assessment"
date: 2026-12-21
weight: 6
chapter: true
pre: "<b>6. </b>"
---

# 6. Self-Assessment

During my **11-week** DevOps internship on **Project-GamePulse** in the **First Cloud AI Journey** program, I progressed from learning foundational AWS concepts—IAM, VPC networking, EC2, and cost management—to designing, hardening, validating, and documenting production observability, operational alerting, and storage cost governance in AWS Region `ap-southeast-2` (Sydney), Account `740637886000`.

This section reflects on what I delivered, how I collaborated with my team without duplicating core infrastructure ownership, the challenges I encountered, and the areas where I plan to grow next.

---

## Self-Evaluation Summary

| Criterion | Self-Rating | Evidence from Project-GamePulse |
|---|---|---|
| **Technical Knowledge (AWS)** | Good (4/5) | Applied **Amazon CloudWatch** (`awslogs`, metrics, alarms), **Amazon SNS** (`gamepulse-prod-alerts`), and **Amazon S3 Lifecycle** (`s3-lifecycle.json`), along with supporting IAM, SSM, and RDS TLS concepts. |
| **Security & Least-Privilege Mindset** | Strong (4.5/5) | Scoped `infra/aws/iam-ec2-s3-policy.json` strictly to `/gamepulse/prod` and the three S3 prefixes (`raw/`, `dumps/`, `athena-results/`); verified `sslmode=verify-full` TLS using the 114-certificate AWS RDS Global CA bundle and container hardening controls. |
| **Validation & Quality Discipline** | Strong (4.5/5) | Passed local static checks across all 5 `infra/aws/*.json` files (`json.load`), YAML files (`PyYAML`), shell scripts (`bash -n`), CloudFront removal audit (`0` hits), `npm audit --omit=dev` (`0` vulnerabilities), and live checks across **23/23** endpoints (`HTTP 200 OK`). |
| **Teamwork & Scope Alignment** | Good (4/5) | Separated my operational DevOps scope (observability, alerting, storage lifecycle) cleanly from the EC2, RDS, and IAM baseline owned by teammates on `KayMeo/Project-GamePulse`, working through pull requests (`chore/devops-cloud-native` → `main`). |
| **Documentation & Handoff** | Strong (4.5/5) | Authored a copy-paste AWS CloudShell activation runbook (`infra/aws/README.md`), structured technical blogs, and a complete step-by-step Workshop guide (`5.1`–`5.7`) so the team can reproduce and verify every configuration. |
| **Proactive Learning** | Good (4/5) | Participated in **AWS Community Day Vietnam 2026** (November 21, 2026 at Hanoi University) to connect academic fundamentals with real-world cloud operations and career advice from industry practitioners. |

---

## Strengths & Key Achievements

* **Clear, Non-Overlapping Operational Ownership:** Rather than duplicating core EC2, RDS, or IAM tasks handled by my teammates, I took ownership of three complementary AWS capabilities essential for day-two operations:
  * **Amazon CloudWatch:** Centralized container logging via Docker's `awslogs` driver into `/gamepulse/prod` with per-service stream prefixes (`gateway`, `catalog`, `analytics`, `admin`, `pipeline`) and **14-day retention**, paired with EC2 and RDS health metrics and alarms.
  * **Amazon SNS:** Designed the operational alerting topic (`gamepulse-prod-alerts`) with confirmed email subscriptions to deliver timely notifications when EC2 or RDS alarms transition to `ALARM`.
  * **Amazon S3 Lifecycle:** Authored prefix-level retention rules (`infra/aws/s3-lifecycle.json`) on `s3://gamepulse-data-prod` to transition `raw/` to `STANDARD_IA` (30 days; abort incomplete multipart uploads after 7 days), archive `dumps/` to `GLACIER_IR` (30 days; expire after 90 days), and expire ephemeral `athena-results/` after 7 days.
* **Defense-in-Depth & Production Readiness:** Supported production hardening across multiple layers—four least-privilege PostgreSQL roles (`pipeline`, `catalog_ro`, `analytics_ro`, `admin_svc`), a zero-error restore of the `55.5 MB` production backup (`1,000` games in `marts.game_summary`), non-root `USER node` containers with `read_only: true` and `cap_drop: [ALL]`, Caddy security headers, and Express middleware (`CORS`, rate limiting, `64 KB` body cap).
* **Cost-Aware Architecture Decisions:** Helped keep the deployment practical for an academic USD 200 credit budget by enforcing 14-day CloudWatch log retention, automating S3 tiering/expiration, and documenting the intentional exclusion of Amazon CloudFront in favor of serving both Vue 3 SPAs directly through Caddy 2.
* **Reproducible Engineering Practices:** Because my local machine did not have AWS Admin credentials to activate every cloud-native config directly, I validated every JSON, YAML, and Bash artifact locally and packaged the exact activation commands into `Project-GamePulse/infra/aws/README.md` for seamless execution in AWS CloudShell.

---

## Challenges Faced & How I Addressed Them

1. **Working Without Direct AWS Admin Credentials Locally:** Unable to run AWS-side changes directly from my local machine, I relied on strict local validation (`json.load`, `PyYAML`, `bash -n`) and wrote clear, copy-paste CloudShell runbooks (`infra/aws/README.md`) to prevent manual mistakes during team activation.
2. **Preventing Scope Overlap with Teammates:** Early on, it was easy for DevOps work to overlap with EC2, RDS, and IAM setup. By explicitly anchoring my report, blogs, and workshop on **CloudWatch**, **SNS**, and **S3 Lifecycle**, every team member had clear, verifiable deliverables.
3. **Database Restore & TLS Verification Hurdles:** Restoring the PostgreSQL `18.4` dump cleanly required applying `01_schemas_extensions.sql` and `06_admin.sql` beforehand for `pg_trgm` and `admin.tracked_game`, and `pg` v8 required mounting the 114-certificate AWS RDS Global CA bundle to pass strict `sslmode=verify-full` verification.
4. **Static Site & Documentation Presentation:** Configuring Hugo for GitHub Pages subpath hosting (`/FCAJ-Internship-Report/`) exposed path issues with images (`static/img/`) and dark-mode CSS conflicts, which I debugged and resolved to make the final report clean and readable.

---

## Areas for Improvement

* **Application-Level Observability:** Currently, CloudWatch alerting focuses on infrastructure metrics (EC2 CPU, EC2 status checks, RDS CPU, RDS free storage). Adding log metric filters for HTTP `5xx` error rates, slow API queries, and unexpected container restarts would make incident triage faster.
* **Multi-Channel Incident Routing:** Email alerts via Amazon SNS work reliably for a small student project, but integrating chat webhooks (such as Slack or Discord) via AWS Chatbot or Lambda would improve real-time team responsiveness.
* **Hands-On Cost & Lifecycle Tuning:** Reviewing actual S3 access patterns, CloudWatch ingestion volumes, and AWS Budgets reports over a longer production window would help fine-tune the 30-day `STANDARD_IA` / `GLACIER_IR` transitions and alarm thresholds.
* **Automated Deployment Hygiene:** Completing the remaining post-deployment items—rotating bootstrap credentials, moving from the `git archive` EC2 snapshot to a real Git clone on `main`, pinning Python versions in `pipeline/pyproject.toml`, and closing inbound TCP `22` after SSM Session Manager verification—will bring the environment closer to full production standards.

---

## Personal & Career Reflection

This internship taught me that DevOps is not just about deploying servers—it is about making a system **observable, recoverable, secure, and affordable** for the entire team. Focusing on **Amazon CloudWatch**, **Amazon SNS**, and **Amazon S3 Lifecycle** showed me how small, well-scoped operational controls eliminate manual firefighting and prevent runaway cloud bills.

Participating in **AWS Community Day Vietnam 2026** also reinforced the value of continuous learning and community knowledge sharing. Moving forward, I plan to deepen my hands-on experience with Infrastructure as Code (Terraform / AWS CDK), automated CI/CD security scanning, and full-stack observability so I can operate larger cloud-native systems with confidence.