---
title: "Week 5"
weight: 5
chapter: false
---

# Week 5 Worklog

## Week 5 Objectives:

Restore the production PostgreSQL 18.4 backup cleanly to Amazon RDS.

Resolve schema and extension dependency errors during database restoration.

Implement least-privilege database RBAC across all microservices.

Enforce strict encrypted connectivity between containers and RDS.

Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Diagnose pg_restore errors caused by missing admin.tracked_game and pg_trgm extension | 14/11/2026 | 15/11/2026 | PostgreSQL pg_restore |
| 2 | Apply 01_schemas_extensions.sql and 06_admin.sql before re-running pg_restore (0 errors) | 16/11/2026 | 17/11/2026 | AWS RDS PostgreSQL |
| 3 | Create 4 least-privilege DB roles (pipeline, catalog_ro, analytics_ro, admin_svc) | 18/11/2026 | 19/11/2026 | 05_roles_grants.sql |
| 4 | Mount 114-cert AWS RDS CA bundle (rds-global-bundle.pem) and enforce sslmode=verify-full | 20/11/2026 | 20/11/2026 | RDS SSL/TLS Guide |

## Week 5 Achievements:

Achieved a zero-error restore of the 55.5 MB production backup (1,000 games in marts.game_summary).

Separated database permissions into 4 tightly scoped roles with connection limits.

Resolved pg v8 TLS verification failures using cryptographic verify-full certificate validation.
