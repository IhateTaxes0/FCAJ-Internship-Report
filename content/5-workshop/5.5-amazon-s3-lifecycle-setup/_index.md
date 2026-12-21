---
title: "5.5. Amazon S3 Lifecycle Setup"
date: 2026-12-21
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## 5.5.1. Review S3 Bucket Prefixes

Confirm `s3://gamepulse-data-prod` separates objects into three prefixes:

- `raw/` — immutable `NDJSON.gz` raw API payloads and exported snapshots
- `dumps/` — PostgreSQL backup dumps
- `athena-results/` — temporary Athena SQL query results

## 5.5.2. Apply `s3-lifecycle.json` Policy

Apply the lifecycle configuration stored in the repository:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket gamepulse-data-prod \
  --lifecycle-configuration file://Project-GamePulse/infra/aws/s3-lifecycle.json
```

Active rule behavior:

| Prefix | Transition Rule | Expiration Rule | Abort Incomplete Multipart |
|---|---|---|---|
| `raw/` | `STANDARD_IA` after 30 days | None (retained) | 7 days |
| `dumps/` | `GLACIER_IR` after 30 days | 90 days | — |
| `athena-results/` | — | 7 days | — |

## 5.5.3. Verify Lifecycle Rules

Confirm the rules are active:

```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket gamepulse-data-prod
```
