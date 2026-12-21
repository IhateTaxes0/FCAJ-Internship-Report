---
title: "Week 3"
weight: 3
chapter: false
---

# Week 3 Worklog

## Week 3 Objectives:

Design the production hosting topology on Amazon EC2 in ap-southeast-2 (Sydney).

Evaluate Amazon CloudFront versus direct Caddy reverse proxy hosting for the Vue 3 SPAs.

Simplify the architecture to reduce unnecessary complexity and billing surface.

Plan Security Group rules for strict network isolation between EC2 and RDS.

Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Compare CloudFront + EC2 vs. Caddy-only reverse proxy for frontend and admin-ui | 31/10/2026 | 01/11/2026 | Caddy Reverse Proxy |
| 2 | Document exclusion of CloudFront to avoid /api/admin/* cookie/header forwarding issues | 02/11/2026 | 03/11/2026 | docs/kien-truc-he-thong.md |
| 3 | Draft Security Group design (sg-ec2 for 80/443; sg-rds accepting 5432 solely from sg-ec2) | 04/11/2026 | 05/11/2026 | AWS VPC Security Groups |
| 4 | Review EC2 sizing (1.9 GiB RAM + 2.0 GiB swap) and Ubuntu 24.04 LTS requirements | 06/11/2026 | 06/11/2026 | Amazon EC2 Docs |

## Week 3 Achievements:

Completed the simplified, cost-effective production architecture without CloudFront.

Defined strict Security Group boundaries isolating the RDS database from public access.

Documented the architectural rationale for serving both SPAs directly via Caddy on EC2.
