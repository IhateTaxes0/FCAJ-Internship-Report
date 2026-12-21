---
title: "Week 7"
weight: 7
chapter: false
---

# Week 7 Worklog

## Week 7 Objectives:

Design and implement keyless CI/CD using GitHub Actions OIDC + AWS Systems Manager (SSM).

Eliminate static SSH keys and long-lived IAM access keys from the deployment pipeline.

Centralize production secrets in AWS SSM Parameter Store (SecureString).

Write deployment scripts to hydrate .env.prod securely at deploy time.

Tasks to be carried out this week:

| No. | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 1 | Create iam-github-oidc-trust.json scoped to KayMeo/Project-GamePulse (main branch only) | 27/11/2026 | 28/11/2026 | GitHub OIDC for AWS |
| 2 | Create iam-github-deploy-policy.json limiting ssm:SendCommand to i-06cc4f512934ed308 | 29/11/2026 | 30/11/2026 | AWS SSM Run Command |
| 3 | Update .github/workflows/deploy.yml to assume role via OIDC and run Ubuntu-compatible SSM commands | 01/12/2026 | 01/12/2026 | GitHub Actions |
| 4 | Write infra/scripts/fetch-ssm-env.sh to hydrate .env.prod (chmod 600) from /gamepulse/prod/* | 02/12/2026 | 02/12/2026 | SSM Parameter Store |

## Week 7 Achievements:

Completed the keyless CI/CD workflow replacing static SSH keys with federated OIDC tokens.

Scoped deployment permissions strictly to the single production EC2 instance.

Automated secure environment hydration from SSM Parameter Store.
