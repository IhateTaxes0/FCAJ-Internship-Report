---
title: "7. Sharing and Feedback"
date: 2026-12-21
weight: 7
chapter: true
pre: "<b>7. </b>"
---

# 7. Sharing and Feedback

## Knowledge Shared

During **Project-GamePulse**, I shared the following operational resources and practices with the team:

- Centralized Docker `awslogs` logging configuration (`docker-compose.prod.yml`) streaming all 5 services into `/gamepulse/prod` with 14-day retention.
- Step-by-step AWS CloudShell commands (`infra/aws/README.md`) for creating CloudWatch Log Groups, SNS topics/subscriptions, Alarms, and applying `s3-lifecycle.json`.
- Documentation on S3 prefix separation (`raw/`, `dumps/`, `athena-results/`) to keep backup archival and temporary query cleanup safe and automated.

## Reflections & Program Feedback

- **What Worked Well:** Splitting AWS services cleanly across team members allowed everyone to go deep on their assigned features without overlapping or breaking shared infrastructure.
- **Practical Value:** Attending **AWS Community Day Vietnam 2026** (November 21, 2026 at HANU) connected classroom concepts with real-world engineering practices and career advice from senior practitioners.
- **Suggestions for Future Cohorts:** Providing an early checklist for CloudWatch log retention, SNS subscription confirmation, and AWS Budgets thresholds at the start of the project helps teams avoid unexpected cost surprises during testing.
