---
title: "Amazon S3 Lifecycle Setup"
date: 2026-12-21
weight: 5
chapter: false
pre: "<b>5.5. </b>"
---

## Overview

In **Project-GamePulse**, Amazon S3 (`s3://gamepulse-data-prod`) has **Block Public Access ON** and **SSE-S3 encryption enabled**, and stores three categories of objects with completely different access and retention needs. **Amazon S3 Lifecycle** rules automate storage-class transitions and object expiration so costs stay low without manual cleanup scripts.

---

## 5.5.1. Review the S3 Bucket Prefix Layout

| Prefix | Data Stored | Format / Example Key | Retention Need |
|---|---|---|---|
| **`raw/`** | Immutable raw API payloads & exported CSV snapshots | `raw/source=<source>/endpoint=<endpoint>/dt=YYYY-MM-DD/run_id=<uuid>/part-0001.ndjson.gz` | Retain long-term for historical auditing and Athena queries; rarely modified after write |
| **`dumps/`** | PostgreSQL custom-format database backup dumps | `dumps/gamepulse_data_2026-12-18.dump` (~55.5 MB) | Needed fast for recent disaster recovery, pruned after 90 days |
| **`athena-results/`** | Temporary SQL query output files written by Amazon Athena | `athena-results/<query-id>.csv` | Ephemeral; safe to delete automatically after 7 days |

> **Why separate by prefix?** Prefix-based lifecycle rules let you safely expire temporary query outputs (`athena-results/`) and old backups (`dumps/`) without ever risking accidental deletion of immutable historical data (`raw/`).

---

## 5.5.2. Inspect and Apply `s3-lifecycle.json`

The repository policy `Project-GamePulse/infra/aws/s3-lifecycle.json` enforces the following rules:

| Rule Target | Storage Transition | Expiration | Abort Incomplete Multipart | Cost Rationale |
|---|---|---|---|---|
| **`raw/`** | Move to **`STANDARD_IA`** after **30 days** | **Never expire** | Abort after **7 days** | Cuts storage cost on infrequent historical data while preventing orphaned upload charges |
| **`dumps/`** | Move to **`GLACIER_IR`** after **30 days** | Expire after **90 days** | — | Keeps backups instantly retrievable at archival rates and automatically removes stale dumps |
| **`athena-results/`** | — | Expire after **7 days** | — | Eliminates manual cleanup of temporary SQL query outputs |

Apply the policy to `gamepulse-data-prod` in **AWS CloudShell**:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket "$S3_BUCKET" \
  --lifecycle-configuration file://Project-GamePulse/infra/aws/s3-lifecycle.json
```

---

## 5.5.3. Verify Active Lifecycle Rules

Read back the live configuration directly from S3 to confirm every rule is enabled:

```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket "$S3_BUCKET" \
  --output json
```

Also double-check that **Block Public Access** remains enabled on the bucket:

```bash
aws s3api get-public-access-block --bucket "$S3_BUCKET"
```

> **Note on transition timing:** AWS evaluates S3 Lifecycle rules asynchronously once per day. Newly uploaded objects will appear in `S3 Standard` first and transition automatically once they cross the **30-day** age threshold (and expire automatically at **7 days** or **90 days** depending on prefix).

> **Screenshot Evidence (add to `static/img/`):**  
> Capture **S3 → `gamepulse-data-prod` → Management → Lifecycle rules** showing all three rules enabled, save as `static/img/s3-lifecycle.png`, and embed it as `![S3 Lifecycle Rules](/img/s3-lifecycle.png)`.
