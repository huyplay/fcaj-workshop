---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Stabilize the live **AWS Staging deployment (`brandtracker-staging`)**, resolve post-deployment findings across SES runtime email delivery, decoupled automatic Topic Follow collection, Admin billing/plan controls, and direct URL collection, and verify end-to-end **CI/CD Auto-Deploy (GitHub Actions → ECR → ECS Fargate)**.
* Complete **AWS Console, Cloudflare, and GitHub Actions verification screenshots** for **Section 5 – Workshop**, finalizing the OJT internship report for **FCAJ Portal** submission.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Practice (Post-Deploy Fixes, Testing & CI/CD Auto-Deploy – 11/30):** <br>&emsp; + **Fix Runtime Email & Topic Follow (`c987853`):** Fix runtime transactional email delivery (`AwsServiceHubEndpoints.cs`) and decouple automatic Topic Follow collection against shared Hangfire execution (`TopicFollowService.cs`), adding tests in `AwsServiceHubTests.cs` & `business-notifications-ui.cjs` <br>&emsp; + **Admin Usage, Plan Grants & Pending Orders (`35f4302`):** Add customer usage tracking, manual plan grants, and pending order review controls in Admin Portal (`AdminBillingService.cs`, `BusinessTests.cs`, `admin-workspace-ui.cjs`) <br>&emsp; + **Collection, Direct URL & CRM/Team Dialog Fixes (`bc7b63b`, `bba2af7`):** Surface collection progress, publication dates, engagement sorting, aligned manual/scheduled filters, direct URL collection without an extra search step, protected UI session gating, and responsive CRM/team dialogs <br>&emsp; + **CI/CD Verification & Auto-Deploy (`cc361b2`, Run `#46326676302`):** Stabilize `workspace-motion-ui.cjs`, pass all automated gates (**1,033/1,033 .NET/SQL tests passed · 0 skipped**, **11/11 `ecs_rollout` tests**, **62 Python Eval**, **15 Agent Reach Bridge**, **0 `cfn-lint` errors**, UI Playwright & Astryx QC), and auto-rollout 4 digest-pinned ECR images to **`brandtracker-staging`** via **IAM OIDC** | 11/30/2026 | 11/30/2026 | `docs/operations/aws-deployment-guide.vi.md` <br> `docs/operations/business-operations-and-email.vi.md` <br> `.github/workflows/aws-deploy.yml` |

### Week 12 Achievements (as of 11/30/2026):

* Verified end-to-end **GitHub Actions CI/CD (`Build, verify and deploy to ECS` – Run `#46326676302`)** passing all 5 jobs, expanding SQL integration coverage to **1,033/1,033 passing .NET 10 + SQL Server 2022 tests (0 skipped)** plus **11/11 ECS rollout/rollback tests**, and completing zero-downtime staging rollout to **`brandtracker-staging`**.
* Resolved post-launch runtime issues spanning **Amazon SES v2** email delivery, shared Hangfire worker readiness, direct URL collection, filtering, and responsive Admin/CRM modals.
* Audited **Section 5 – Workshop** (`5.4` & `5.5`) and compiled the complete **AWS Console / Cloudflare / GitHub Actions screenshot checklist** to pair visual AWS proof with all setup commands.
