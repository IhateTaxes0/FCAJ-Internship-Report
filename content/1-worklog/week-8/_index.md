---
title: "Week 8"
weight: 8
chapter: false
---

# Week 8 Worklog

## Week 8 Objectives:

Implement centralized container logging with Amazon CloudWatch Logs (awslogs).

Configure least-privilege EC2 instance profile permissions for logs, S3, and SSM.

Design automated ETL/dbt pipeline scheduling using Amazon EventBridge Scheduler + SSM.

Avoid running heavy always-on scheduler daemons on the 1.9 GiB RAM EC2 host.

Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Add x-awslogs anchor to docker-compose.prod.yml targeting /gamepulse/prod (14-day retention) | 03/12/2026 | 04/12/2026 | Docker awslogs Driver |
| 2 | Update iam-ec2-s3-policy.json for least-privilege S3 prefixes, SSM read, and CloudWatch Logs write | 05/12/2026 | 05/12/2026 | AWS IAM Policies |
| 3 | Create iam-eventbridge-scheduler-trust.json for scheduler.amazonaws.com in account [AWS Account ID] | 06/12/2026 | 07/12/2026 | EventBridge Scheduler |
| 4 | Write infra/scripts/run-pipeline-job.sh for players, hourly dbt, and daily UTC cron schedules | 08/12/2026 | 08/12/2026 | AWS SSM Automation |

## Week 8 Achievements:

Configured centralized log aggregation across all 5 services into CloudWatch Logs.

Built portless, memory-efficient pipeline orchestration using EventBridge Scheduler and SSM.

Finalized least-privilege IAM policies covering the EC2 runtime role.
