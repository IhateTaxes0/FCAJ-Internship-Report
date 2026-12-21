---
title: "Week 6"
weight: 6
chapter: false
---

# Week 6 Worklog

## Week 6 Objectives:

Participate in AWS Community Day Vietnam 2026 to learn from industry professionals.

Apply security and operational insights gathered from community sessions to Project-GamePulse.

Configure authentication controls and provision the initial production admin account.

Audit runtime dependencies for known vulnerabilities.

Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Attend AWS Community Day Vietnam 2026 at Hanoi University (HANU), A1 Auditorium | 21/11/2026 | 21/11/2026 | AWS Community Day VN |
| 2 | Document key takeaways on AWS architecture, security, and career development | 22/11/2026 | 22/11/2026 | Event Notes |
| 3 | Verify Admin auth controls (scrypt, sha256 session tokens, CSRF header, gp_admin cookie) | 23/11/2026 | 24/11/2026 | services/admin |
| 4 | Provision initial admin account via CLI and run npm audit --omit=dev (0 vulnerabilities) | 25/11/2026 | 26/11/2026 | npm Audit Docs |

## Week 6 Achievements:

Gained practical cloud insights and expanded my professional network at AWS Community Day Vietnam 2026.

Verified CSRF, cookie, and password hashing protections on the Admin service.

Confirmed zero production npm vulnerabilities before CI/CD automation.
