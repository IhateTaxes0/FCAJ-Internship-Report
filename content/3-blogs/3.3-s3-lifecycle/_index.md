---
title: "3.3. Automated Storage Tiering with Amazon S3 Lifecycle"
date: 2026-12-21
weight: 3
chapter: false
pre: "<b>3.3. </b>"
---

## Overview

In **Project-GamePulse**, Amazon S3 (`s3://gamepulse-data-prod`) stores three distinct categories of files:
- `raw/` — immutable `NDJSON.gz` raw API payloads and analytical CSV snapshots
- `dumps/` — PostgreSQL database backup dumps (such as the `55.5 MB` production backup)
- `athena-results/` — temporary query result files produced by Amazon Athena

Without lifecycle management, temporary files and older backups remain in **S3 Standard** indefinitely, steadily increasing storage costs. **Amazon S3 Lifecycle** rules automate storage tiering and expiration with zero manual maintenance.

## Lifecycle Policy Design (`infra/aws/s3-lifecycle.json`)

| Prefix | Transition | Expiration | Multipart Cleanup | Rationale |
|---|---|---|---|---|
| `raw/` | `STANDARD_IA` after **30 days** | Never expire | Abort after **7 days** | Preserves immutable historical payloads at lower cost |
| `dumps/` | `GLACIER_IR` after **30 days** | Expire after **90 days** | — | Keeps recent backups fast to restore while pruning old dumps |
| `athena-results/` | — | Expire after **7 days** | — | Automatically removes ephemeral SQL query outputs |

## Applying and Verifying the Policy

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket gamepulse-data-prod \
  --lifecycle-configuration file://Project-GamePulse/infra/aws/s3-lifecycle.json

aws s3api get-bucket-lifecycle-configuration \
  --bucket gamepulse-data-prod
```

## Security Controls

The bucket maintains **Block Public Access ON** and **SSE-S3 encryption**, while `infra/aws/iam-ec2-s3-policy.json` limits EC2 access strictly to the `raw/*`, `dumps/*`, and `athena-results/*` prefixes inside `gamepulse-data-prod`.

## Lessons Learned

1. **Separate data by prefix before writing rules:** Organizing `raw/`, `dumps/`, and `athena-results/` makes prefix-based lifecycle rules simple and safe.
2. **Never expire immutable raw data accidentally:** Only apply expiration to reproducible/ephemeral prefixes (`dumps/` and `athena-results/`).
3. **Clean up incomplete multipart uploads:** Aborting stalled uploads after 7 days prevents hidden storage charges.
