---
title: "Sharing and Feedback"
date: 2026-12-21
weight: 7
chapter: true
pre: "<b>7. </b>"
---

# 7. Sharing and Feedback

Working on **Project-GamePulse** within the **First Cloud AI Journey** program was as much about effective team handoff and documentation as it was about configuring AWS services. Because different team members owned distinct layers of the architecture in `ap-southeast-2` (Sydney), AWS Account `740637886000`, sharing clear, reproducible runbooks and lessons learned kept everyone aligned without duplicating work or introducing configuration drift.

---

## Knowledge & Artifacts Shared with the Team

Throughout the **11-week** internship, I contributed the following operational guides, templates, and practices to `KayMeo/Project-GamePulse` and our team documentation:

| Artifact / Practice | Location / Format | How It Helped the Team |
|---|---|---|
| **Centralized Container Logging (`awslogs`)** | `docker-compose.prod.yml` (`x-awslogs` anchor) | Enabled all 5 services (`gateway`, `catalog`, `analytics`, `admin`, `pipeline`) to stream stdout/stderr to `/gamepulse/prod` with per-service stream prefixes and **14-day retention**, replacing ad-hoc SSH log inspection. |
| **Operational Alerting & SNS Guide** | Workshop Section `5.4` & `infra/aws/README.md` | Documented exact AWS CLI commands for creating `gamepulse-prod-alerts`, confirming email subscriptions, configuring EC2/RDS CloudWatch Alarms, and running `set-alarm-state` tests before go-live. |
| **S3 Lifecycle & Prefix Strategy** | `infra/aws/s3-lifecycle.json` | Standardized prefix separation on `s3://gamepulse-data-prod` (`raw/`, `dumps/`, `athena-results/`) so immutable payloads transition to `STANDARD_IA`, backups archive to `GLACIER_IR` (expiring at 90 days), and ephemeral query outputs auto-expire after 7 days. |
| **Least-Privilege IAM Policy Template** | `infra/aws/iam-ec2-s3-policy.json` | Scoped EC2 instance permissions strictly to `/gamepulse/prod` CloudWatch Logs and the three S3 prefixes, resolving root-bucket `AccessDenied` issues without granting broad admin access. |
| **Local Static Validation Routine** | PR `chore/devops-cloud-native` (`4a2ddad`) | Shared lightweight validation commands (`json.load`, `PyYAML`, `bash -n`, `git grep -in cloudfront`, and `npm audit --omit=dev`) so teammates could catch syntax or policy bugs before running anything in AWS CloudShell. |
| **AWS CloudShell Activation Runbook** | `Project-GamePulse/infra/aws/README.md` | Provided copy-paste commands so an AWS Admin could activate CloudWatch Logs, SNS alerts, Alarms, and S3 Lifecycle rules consistently from CloudShell without relying on local credentials. |

---

## Lessons Learned & Peer Takeaways

* **Document "Why," Not Just "What":** Recording the reasoning behind decisions—such as enforcing 14-day log retention on `/gamepulse/prod`, requiring 2 consecutive evaluation periods on CPU alarms, and never expiring the `raw/` prefix—helped teammates understand how to maintain the system safely after handoff.
* **Confirm Operational Details Early:** Simple oversights like an unconfirmed SNS email subscription or forgetting a retention policy on a new CloudWatch log group can silently break alerting or inflate storage costs. Building verification commands directly into the workshop checklist saved time during testing.
* **Community Learning Pays Off:** Attending **AWS Community Day Vietnam 2026** (November 21, 2026 at Hanoi University) reinforced how experienced engineers balance reliability, security, and cost—especially on small teams without dedicated SRE headcount—and gave me practical career perspectives to share back with my peers.

---

## Program Feedback — First Cloud AI Journey

### What Worked Well
* **Hands-On, Project-Based Structure:** Pairing weekly worklogs with a real deployed team application (`Project-GamePulse`) made AWS concepts like IAM scoping, CloudWatch logging, SNS alerting, and S3 Lifecycle rules far more concrete than isolated lab exercises.
* **Clear Role & Service Separation:** Dividing AWS ownership across the team (EC2, RDS, and IAM baseline vs. my DevOps track on **CloudWatch**, **SNS**, and **S3 Lifecycle**) encouraged deep ownership of each service while keeping shared infrastructure stable.
* **Structured Report Format:** Having a consistent FCAJ template across Worklog, Proposal, Blogs, Events, Workshop, and Self-Assessment helped turn scattered engineering notes into a coherent portfolio piece.

### Challenges & Constructive Suggestions for Future Cohorts
* **Early Cost & Hygiene Checklist:** Providing a brief "Day 1 AWS Hygiene Checklist" covering CloudWatch log retention policies, SNS subscription confirmation, AWS Budgets alerts, and S3 `AbortIncompleteMultipartUpload` rules would help future teams avoid accidental billing surprises during early experiments.
* **Clearer Multi-Member AWS Access Guidance:** When only one team member holds AWS Admin permissions or local CLI credentials, showing a standard **GitHub PR + AWS CloudShell handoff workflow** early in the program makes collaboration smoother for teammates contributing IAM, logging, and lifecycle configurations.
* **Documentation & Hugo Setup Starter:** Adding a short troubleshooting note in the FCAJ report guide about GitHub Pages subpath image paths (`static/img/` and `baseURL`) and dark-mode CSS conflicts would save students significant time when finalizing their reports.

---

## Closing Note

Thank you to the **First Cloud AI Journey** mentors, **AWS Vietnam**, my university advisors at **FPT Greenwich**, and my teammates on **Project-GamePulse** for the guidance, feedback, and collaboration throughout this **11-week** internship. The operational practices and documentation habits built during this program form a strong foundation for my future work in cloud and DevOps engineering.