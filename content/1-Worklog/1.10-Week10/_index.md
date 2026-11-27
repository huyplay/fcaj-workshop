---
title: "Week 10 Worklog"
date: 2026-11-20
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Complete **Agent Reach v1.6.1** and cookie-free **Public Crawl** integrations, and execute a full **project-wide QC** on Windows + SQL Server 2019.
* Finalize **2-AZ AWS Deployment Architecture Diagrams** (`draw.io`/PNG/SVG), **SQL Server & Amazon S3 Storage Split Architecture**, and **AWS + Amazon Bedrock Pilot Cost Modeling**.
* Deliver the **Reviewed Feedback → CRM Intake** pipeline connecting approved social comments directly into CRM Cases/Actions with strict source lineage and idempotency.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Practice:** Integrate **Agent Reach v1.6.1** (pinned commit `c70ae6da`) via HTTP/process bridge alongside research crawler adapters (Facebook GraphQL, TikTok-Api, AsyncPRAW, Evil0ctal v5) in isolated venvs <br> - Fix baseline migrations for SQL Server 2019 compatibility (`BrandTrackerLocal`) and verify Docker-free Windows execution (76 SQL regression tests passing) | 11/16/2026 | 11/17/2026 | `docs/architecture/brandtracker-agent-reach-audit-2026-11-17.vi.md` <br> `docs/architecture/crawl-research-integration-2026-11-17.vi.md` |
| Tue | - Author **AWS & Amazon Bedrock Pilot Cost Estimation** for Singapore (`ap-southeast-1`, modeled at 100 searches + 100 AI workflows/day): <br>&emsp; + Compare official AWS Price List tariffs for ECS Fargate, ALB, NAT Gateway, Interface Endpoints, RDS SQL Server Express/Standard (Single-AZ vs Multi-AZ), and long-term RDS PostgreSQL Multi-AZ migration <br>&emsp; + Model tiered Bedrock token costs (90% Haiku + 10% Sonnet) and document data-residency boundaries (Global Cross-Region Inference vs PrivateLink) | 11/17/2026 | 11/17/2026 | `docs/operations/aws-pilot-bedrock-cost-2026-11-17.vi.md` <br> AWS Price List & Bedrock Docs |
| Wed | - **Practice:** Run **BrandTracker Full Project QC (11/18)** reaching **934 → 948 passing .NET/SQL tests (0 skipped)**, 41 JS contract tests, 62 Python eval tests, 15 Agent Reach bridge tests, and 22 crawl-tool tests <br> - Execute anonymous/no-cookie crawl matrix across all 5 social platforms (`Amazon Web Services AWS` keyword), integrate 3 **Public Crawl** repositories with bounded fallbacks, and establish a prioritized backlog | 11/18/2026 | 11/18/2026 | `docs/architecture/brandtracker-project-qc-2026-11-18.vi.md` <br> `docs/research/public-crawl-integration-2026-11-18.vi.md` |
| Thu | - **Practice:** Implement **Reviewed Feedback → CRM Intake (11/19)**: <br>&emsp; + Select 1–20 approved comments (`Include` + `Relevant`) → preview quotes & up to 6 parent levels → create or merge CRM Case + Todo Action atomically <br>&emsp; + Enforce UUID + request-hash idempotency, preserve source lineage, and hide quotes automatically when source content is edited, purged, or revoked → **961/961 .NET/SQL tests passing** | 11/19/2026 | 11/19/2026 | `docs/architecture/brandtracker-reviewed-crm-qc-2026-11-19.vi.md` <br> `docs/operations/reviewed-feedback-crm.vi.md` |
| Thu–Fri | - Design and export **2-AZ AWS Deployment Architecture Diagrams** (`brandtracker-aws-architecture.drawio/.png/.svg` + 4-page detailed Network/Security, Runtime/Data Flow, CI/CD & Backup views): <br>&emsp; + CloudFront + WAF → ALB → ECS Fargate (2 AZs) + AWS Cloud Map (`brandtracker.internal`) → RDS SQL Server Multi-AZ + Regional EFS (keyring) + Private S3 (Gateway Endpoint) + Bedrock Runtime (Interface Endpoint) + CloudWatch/SNS/Budgets <br> - Author **SQL Server & Amazon S3 Storage Architecture** (keeping canonical records/grants in SQL while offloading media/raw payloads/exports to private S3 with Block Public Access, least-privilege IAM, and synchronized purge/lifecycle) | 11/19/2026 | 11/20/2026 | `docs/architecture/diagrams/README.md` <br> `docs/architecture/brandtracker-storage-sql-s3.vi.md` |

### Week 10 Achievements:

* Completed resilient multi-tier fallback collection (**Agent Reach v1.6.1** + cookie-free **Public Crawl**) with honest empirical coverage benchmarks across YouTube, TikTok, Reddit, Facebook, and Threads.
* Closed **BrandTracker**'s core business loop — **Collect → Filter & Label → Screen Evidence → Promote directly to CRM Case/Action** with strict lineage and duplicate protection — expanding automated verification to **961/961 passing .NET/SQL tests (0 skipped)**.
* Delivered complete Cloud architecture artifacts ready for the Proposal and Workshop: validated **2-AZ AWS Architecture Diagrams**, **SQL + Amazon S3 storage blueprint**, and **AWS + Amazon Bedrock pilot cost breakdown** for `ap-southeast-1`.
