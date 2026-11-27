---
title: "Week 11 Worklog"
date: 2026-11-27
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Implement the commercial upgrade (`feat/commercial-v1`): **Free-trial Crawl Vault**, encrypted cookie/session vault, clean URLs, SePay/VNPay payment plumbing, and **AWS CloudFormation + CI/CD Deploy Pipeline**.
* Perform a comprehensive **BrandTracker Production Release Audit (11/27/2026)** across 1,149 tracked files and 154 API routes to remediate critical **P0/P1** findings in IaC, ECS rollout, AWS IAM Task Roles, crawler quotas, and Docker packaging.
* Execute full Release verification (**.NET/SQL, Node UI, Python evaluation, ECS rollout, `cfn-lint`, and live end-to-end canary**) and compile the 11-week FCAJ OJT Worklog.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Practice:** Develop **Commercial Platform Upgrade (`feat/commercial-v1`)**: <br>&emsp; + Build Free-trial Crawl Vault (daily/monthly quota reservation), encrypted cookie/session vault (`EncryptedSessionVault`), and clean URL routing <br>&emsp; + Integrate SePay/VNPay payment plumbing (kept disabled by default pending staging sign-off) | 11/23/2026 | 11/24/2026 | Repository `brand-tracker` (`feat/commercial-v1` branch) |
| Tue | - **Practice (Cloud & DevOps):** Finalize **Infrastructure as Code (IaC)** and AWS release automation: <br>&emsp; + Author **AWS CloudFormation** template (`infra/aws/cloudformation-commercial.yaml`) for VPC, ALB, ECS Fargate (web & worker), RDS, EFS, Secrets Manager, and IAM roles <br>&emsp; + Build **`.github/workflows/aws-deploy.yml`** gated on quality checks, SQL regression, and controlled ECS rollout | 11/24/2026 | 11/25/2026 | `infra/aws/cloudformation-commercial.yaml` <br> `.github/workflows/aws-deploy.yml` |
| Wed | - **Practice (Release Audit & P0 Remediation):** Audit all 1,149 tracked files & 154 API routes and fix 3 critical **P0** issues: <br>&emsp; + **INF-01:** Fix CloudFormation secret references, ALB resource type, HTTPS listener with ACM, Secrets Manager RDS password generation, and EFS Access Point UID/GID 1654 → **0 `cfn-lint` errors (`ap-southeast-1`)** <br>&emsp; + **DEP-01:** Author `scripts/ecs_rollout.py` + 7 automated rollback tests: pin immutable web/worker digests, run `--migrate` Fargate task checking exit code 0 before service rollout, and auto-rollback on failure <br>&emsp; + **IAM-01:** Upgrade `AwsSigV4.cs`, `AiProvider.cs`, and `ArtifactStorage.cs` to support **AWS SDK Container Credentials (ECS Task Role)** instead of static keys; verify with `AwsContainerCredentialsTests` | 11/25/2026 | 11/26/2026 | `docs/architecture/brandtracker-production-audit-2026-11-27.vi.md` <br> `scripts/ecs_rollout.py` <br> AWS Container Credentials Docs |
| Thu | - **Practice (P1/P2 Crawler, Docker & UI Fixes):** <br>&emsp; + Fix daily/monthly quota double-counting, December UTC rollover, YouTube Data API & Reddit OAuth pagination/checkpoints, and HTTP 429/503 `Retry-After` handling (**CR-01 → CR-04**, **API-01**) <br>&emsp; + Fix Admin asset packaging path across `Dockerfile.web` & `frontend/admin/build.mjs` (**PKG-01**) <br>&emsp; + Collaborate with **Vuong Quoc Khanh (Frontend)** on workspace UI polish and experience standards (Metronic/Twenty patterns, contrast & responsive mobile/desktop checks) | 11/26/2026 | 11/27/2026 | `infra/docker/Dockerfile.web` <br> `docs/design/brandtracker-quy-chuan-trai-nghiem.vi.md` |
| Fri | - **Release Verification & Documentation (11/27):** <br>&emsp; + Run full Release verification suite: **974/974 .NET/SQL tests passed (0 failed, 0 skipped)**, **42/42 Node UI tests**, **62 Python evaluation tests**, **7 ECS rollout/rollback tests**, **0 `cfn-lint` errors**, and 0 NuGet/npm advisories <br>&emsp; + Execute live loopback end-to-end canary (API → Hangfire → SQL Express → Analytics → Chromium mobile) and publish **BrandTracker Production Release Audit (11/27/2026)** with operational deploy/rollback runbooks <br>&emsp; + Compile and structure the 11-week bilingual FCAJ OJT Worklog | 11/27/2026 | 11/27/2026 | `docs/architecture/brandtracker-production-audit-2026-11-27.vi.md` |

### Week 11 Achievements:

* Delivered the **BrandTracker Commercial Platform Upgrade (`feat/commercial-v1`)** alongside a clean **AWS CloudFormation** stack (**0 `cfn-lint` errors** for `ap-southeast-1`), automated **ECS Fargate** rollout/rollback tooling (`scripts/ecs_rollout.py`), and temporary **ECS Task Role Container Credentials** support for S3 and Bedrock.
* Completed the **BrandTracker Production Release Audit (11/27/2026)**, closing all P0/P1 issues across IaC, CI/CD, IAM, crawler quota/pagination, and Docker packaging while establishing explicit staging/DR/AI acceptance gates before production launch.
* Reached peak automated verification coverage: **974/974 passing .NET/SQL Release tests (0 skipped)**, **42/42 Node UI tests**, **62 Python evaluation tests**, **7 ECS rollout tests**, **0 NuGet/npm advisories**, and a verified live end-to-end canary on SQL Express and Chromium mobile.
* Consolidated all AWS learning progress, 5 community events, and team **StartUp**'s **BrandTracker** engineering milestones into an 11-week bilingual FCAJ Worklog.
