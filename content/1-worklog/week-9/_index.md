---
title: "Week 9"
weight: 9
chapter: false
---

# Week 9 Worklog

## Week 9 Objectives:

Design the serverless raw-data analytics layer using Amazon S3, AWS Glue, and Amazon Athena.

Implement S3 Lifecycle storage tiering to optimize long-term storage costs.

Configure Athena Partition Projection to eliminate recurring Glue Crawler charges.

Verify alignment between S3 object keys and Glue table partitions.

Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Author infra/aws/s3-lifecycle.json (raw/ → STANDARD_IA, dumps/ → GLACIER_IR, expire athena-results/) | 09/12/2026 | 10/12/2026 | S3 Lifecycle Rules |
| 2 | Create infra/aws/athena-glue-setup.sql defining Glue DB gamepulse_raw and table api_response | 11/12/2026 | 12/12/2026 | Amazon Athena |
| 3 | Configure Partition Projection matching source/endpoint/dt/run_id keys from storage/__init__.py | 13/12/2026 | 13/12/2026 | Partition Projection |

## Week 9 Achievements:

Established a low-cost S3 data lake lifecycle policy with automated archival and expiration.

Built a Glue/Athena serverless SQL layer with zero Glue Crawler cost.

Enabled historical inspection of immutable NDJSON.gz API payloads without loading RDS.
