---
title: "5.5. Amazon S3 Lifecycle Setup"
date: 2026-12-21
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

### 5.5.1. Review S3 Bucket Prefix Layout

`s3://gamepulse-data-prod` stores three distinct categories of files:

- **`raw/`** — Immutable `NDJSON.gz` API payloads written by `pipeline/src/gamepulse_pipeline/storage/__init__.py` using the key structure:
  `raw/source=<source>/endpoint=<endpoint>/dt=YYYY-MM-DD/run_id=<uuid>/part-0001.ndjson.gz`
- **`dumps/`** — PostgreSQL backup dumps (such as `gamepulse_data_2026-12-18.dump`, `55.5 MB`).
- **`athena-results/`** — Ephemeral SQL query output files produced by Amazon Athena.

### 5.5.2. Apply `s3-lifecycle.json`

Apply the lifecycle policy from `Project-GamePulse/infra/aws/s3-lifecycle.json`:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket "$S3_BUCKET" \
  --lifecycle-configuration file://Project-GamePulse/infra/aws/s3-lifecycle.json
```

| Prefix | Transition | Expiration | Abort Incomplete Multipart | Rationale |
|---|---|---|---|---|
| `raw/` | `STANDARD_IA` after **30 days** | Never expire | After **7 days** | Cuts storage cost on immutable historical API data without losing it |
| `dumps/` | `GLACIER_IR` after **30 days** | Expire after **90 days** | — | Keeps recent backups fast to restore while pruning stale dumps |
| `athena-results/` | — | Expire after **7 days** | — | Automatically purges temporary SQL query outputs |

### 5.5.3. Verify Active Lifecycle Rules

```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket "$S3_BUCKET"
```