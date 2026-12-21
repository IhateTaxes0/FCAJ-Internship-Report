---
title: "Week 4"
weight: 4
chapter: false
---

# Week 4 Worklog

## Week 4 Objectives:

Prepare the production EC2 host (gamepulse-production) with Docker and Compose.

Build hardened multi-stage Alpine images and verify container resource constraints.

Configure Caddy security headers to protect the gateway layer.

Prepare application-level security middleware and unit tests.

Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Prepare Ubuntu 24.04 LTS EC2 (i-06cc4f512934ed308, 16.178.133.87) with Docker 29.10.2 / Compose v5.8.1 | 07/11/2026 | 08/11/2026 | Docker Engine Install |
| 2 | Configure docker-compose.prod.yml with read_only: true, cap_drop: [ALL], and no-new-privileges:true | 09/11/2026 | 10/11/2026 | Docker Compose Prod |
| 3 | Harden gateway/Caddyfile with HSTS, X-Content-Type-Options, X-Frame-Options, and -Server | 11/11/2026 | 12/11/2026 | Caddy Headers |
| 4 | Review Express security middleware (CORS_ORIGIN, 120 req/min rate limiter, 64 KB limit) & unit tests | 13/11/2026 | 13/11/2026 | security.test.ts |

## Week 4 Achievements:

Prepared the production EC2 runtime host with Docker and swap configured.

Applied defense-in-depth hardening across Caddy, Express middleware, and Docker containers.

Verified security middleware behavior via automated unit tests.
