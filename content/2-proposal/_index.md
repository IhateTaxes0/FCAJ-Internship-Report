---
title: "Project Proposal"
weight: 2
chapter: false
pre: " <b>2. </b> "
---

# Project-GamePulse — Observability, Alerting & Storage Lifecycle on AWS

Project-GamePulse — Observability, Alerting & Storage Lifecycle on AWS

Cloud Monitoring, Incident Notification, and Automated Data Tiering

## 1. Executive Summary

This proposal defines the observability, alerting, and storage cost-optimization layer built for Project-GamePulse in AWS Region ap-southeast-2 (Sydney), AWS Account [AWS Account ID]. While the core platform runs containerized microservices (gateway, catalog, analytics, admin, and optional pipeline) on Amazon EC2 with a private Amazon RDS PostgreSQL 18.4 database for 1,000 tracked games, this proposal focuses specifically on three complementary AWS capabilities: Amazon CloudWatch (metrics, alarms, and centralized container logging), Amazon SNS (automated operational alert delivery), and Amazon S3 Lifecycle (automated storage tiering and expiration). Together, these three features provide operational visibility, timely fault notification, and predictable long-term storage costs without adding extra compute instances or unnecessary managed-service overhead.

## 2. Problem Statement

## Current Challenges

Operating a multi-container web application and data archive continuously on AWS introduces several operational and cost-management challenges:

Fragmented container logs: Inspecting logs across 5 separate Docker Compose services (gateway, catalog, analytics, admin, pipeline) directly on the EC2 host is error-prone and makes troubleshooting harder after container restarts.

Lack of proactive fault alerting: On a single-instance EC2 and Single-AZ RDS deployment, CPU spikes, disk exhaustion, or service interruptions can go unnoticed until users report downtime.

Unbounded S3 storage growth: Retaining immutable raw API payloads (raw/), database backups (dumps/), and Athena query outputs (athena-results/) indefinitely in S3 Standard drives up storage costs over time.

## Proposed Solution

This proposal addresses those gaps using three targeted AWS features:

Amazon CloudWatch: Monitors EC2 and RDS infrastructure metrics and alarms, and aggregates stdout/stderr logs from all 5 Docker Compose services via the native awslogs driver into /gamepulse/prod with distinct stream prefixes and 14-day retention.

Amazon SNS: Receives triggered CloudWatch alarm events and delivers operational notifications promptly to the team's designated endpoints.

Amazon S3 Lifecycle: Applies automated tiering and expiration policies (infra/aws/s3-lifecycle.json) on s3://gamepulse-data-prod to move infrequently accessed data to lower-cost tiers and automatically purge temporary query results.

## Benefits

Centralizes log inspection and health monitoring in a single AWS console, reduces incident detection time through automated SNS alerting, and keeps S3 storage lean without manual cleanup scripts.

## 3. Solution Architecture

Within the team's five-layer GamePulse architecture, this scope anchors the Observability, Alerting, and Storage Governance functions across the EC2, RDS, and S3 layers:

| AWS Service | Purpose | Implementation Details |
| --- | --- | --- |
| Amazon CloudWatch | Infrastructure monitoring, alarms, and centralized container logging | Tracks EC2 and RDS health metrics/alarms; Docker x-awslogs anchor in docker-compose.prod.yml streams all 5 services into /gamepulse/prod (ap-southeast-2, 14-day retention) |
| Amazon SNS | Alarm notification delivery | Subscribes operational notification targets (email) to CloudWatch alarms for rapid incident awareness |
| Amazon S3 Lifecycle | Automated storage tiering & retention on s3://gamepulse-data-prod | infra/aws/s3-lifecycle.json: transitions raw/ → STANDARD_IA (30 days; abort multipart at 7 days), dumps/ → GLACIER_IR (30 days; expire at 90 days), and expires athena-results/ after 7 days |

## Supporting Least-Privilege IAM Integration

The EC2 instance profile (infra/aws/iam-ec2-s3-policy.json) grants tightly scoped CloudWatch Logs write permissions strictly to /gamepulse/prod and S3 object access strictly to raw/*, dumps/*, and athena-results/* inside gamepulse-data-prod.

## 4. Technical Implementation

Aligned directly with the team leader's 5 implementation phases:

Phase 1 – System Design: Define monitoring scope (EC2, RDS, and 5 Docker services), select CloudWatch Alarms and SNS notification topics, and design S3 prefix-level lifecycle retention rules (raw/, dumps/, athena-results/).

Phase 2 – Application and Data Development: Configure the x-awslogs logging anchor in docker-compose.prod.yml with per-service stream prefixes, update iam-ec2-s3-policy.json for CloudWatch Logs write access, and author infra/aws/s3-lifecycle.json.

Phase 3 – System Integration: Validate JSON and YAML configurations locally (json.load for infra/aws/*.json and PyYAML safe_load for Compose logging assertions) to confirm zero syntax or policy errors before deployment.

Phase 4 – AWS Deployment: Confirm EC2 and RDS metrics appear in CloudWatch, wire alarms to SNS notification topics, and verify the live bucket structure in s3://gamepulse-data-prod (Block Public Access ON, SSE-S3 enabled).

Phase 5 – Security and Operations: Document the AWS CloudShell activation steps in Project-GamePulse/infra/aws/README.md for creating the /gamepulse/prod log group with 14-day retention, applying s3-lifecycle.json, and configuring CloudWatch Alarms + SNS email notifications.

## 5. Timeline and Milestones

Aligned with the exact M1–M6 milestone structure of the team leader's proposal:

| Milestone | Main Activities (CloudWatch, SNS & S3 Lifecycle) | Deliverables |
| --- | --- | --- |
| M1 – Planning | Define monitoring metrics, alarm thresholds, and S3 retention strategy | Observability & lifecycle design |
| M2 – Development | Author x-awslogs config, iam-ec2-s3-policy.json updates, and s3-lifecycle.json | Logging, IAM & lifecycle configs |
| M3 – Integration | Validate IAM/lifecycle JSON and Docker Compose logging YAML locally | Locally validated artifacts |
| M4 – Deployment | Verify EC2/RDS CloudWatch metrics, SNS alert paths, and s3://gamepulse-data-prod prefixes | Live baseline monitoring & bucket |
| M5 – Operations | Finalize 14-day log retention, alarm-to-SNS wiring, and lifecycle activation steps | CloudShell activation runbook (infra/aws/README.md) |
| M6 – Documentation | Compile risk register, verification checks, and final internship report | Final proposal & technical report |

## 6. Budget Estimation

Within the team's USD 200 AWS credit budget (and USD 48.09/month baseline planning estimate), these three features add minimal pay-per-use cost:

| Resource | Initial Configuration | Cost Consideration |
| --- | --- | --- |
| Amazon CloudWatch Logs | /gamepulse/prod, 5 container streams, 14-day retention | Low ingestion volume; 14-day expiration prevents indefinite storage accumulation |
| Amazon CloudWatch Metrics & Alarms | Selected EC2 and RDS health metrics & alarms | Stays minimal by monitoring only critical thresholds |
| Amazon SNS | Alarm notification topic (email) | Negligible cost at demonstration alert volumes |
| Amazon S3 Lifecycle | raw/ → STANDARD_IA (30d), dumps/ → GLACIER_IR (30d, expire 90d), athena-results/ (expire 7d) | Reduces long-term S3 storage costs and eliminates orphaned multipart uploads |

## 7. Risk Assessment

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Unbounded CloudWatch log growth | Medium | Enforce 14-day retention on /gamepulse/prod and track billing with AWS Budgets |
| Missed operational alerts | High | Confirm SNS email subscriptions and test CloudWatch alarm state transitions |
| Premature S3 data deletion | Medium | Keep raw/ objects in STANDARD_IA (no expiration) and expire only dumps/ (90d) and athena-results/ (7d) |
| Incomplete multipart uploads | Low | Configure 7-day AbortIncompleteMultipartUpload rule on raw/ |
| Local-to-AWS config drift | Medium | Commit the updated repo artifacts and apply them consistently via Project-GamePulse/infra/aws/README.md in CloudShell |

## 8. Expected Outcomes

Centralized log visibility across all 5 services (gateway, catalog, analytics, admin, pipeline) via Amazon CloudWatch Logs (/gamepulse/prod, 14-day retention).

Proactive infrastructure health monitoring and incident alerting through CloudWatch Alarms connected to Amazon SNS.

Automated, hands-off storage cost optimization on s3://gamepulse-data-prod via Amazon S3 Lifecycle rules for raw/, dumps/, and athena-results/.

Locally validated JSON/YAML artifacts and a clear AWS CloudShell runbook ready for repeatable activation.

## 9. Future Development

Add application-level CloudWatch metric filters for HTTP 5xx error rates and API latency thresholds.

Expand SNS routing to integrate with Slack or chat webhooks for faster team triage.

Review S3 access patterns after several months of collection to tune STANDARD_IA and GLACIER_IR transition intervals.

Pair CloudWatch alarms with automated AWS Budgets thresholds for unified cost and health governance.
