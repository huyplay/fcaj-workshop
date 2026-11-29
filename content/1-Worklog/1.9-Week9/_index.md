---
title: "Week 9 Worklog"
date: 2026-11-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Ship versioned **Fenced Crawl Recovery**, migrate the Admin panel to **React 19 + Twenty UI 2.56.0** (11 B2B pages), and deliver **Versioned Comment Quality Scoring**.
* Evaluate **Agent Reach** and multi-platform crawler SDKs for resilient fallback ingestion and Windows local SQL Server testing without Docker.
* Attend the **AWS First Cloud AI Journey Workshop on Strands Agents SDK & Amazon Bedrock AgentCore (11/14/2026)** at the AWS Office.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Practice (11/09 – 20 commits):** <br>&emsp; + Implement **Fenced Crawl Recovery** (up to 3 automatic recoveries within 6 hours with pinned request budgets and versioned recovery policies) <br>&emsp; + Collaborate with **Vuong Quoc Khanh (Frontend)** to replace legacy Minia Admin with **React 19 + Twenty UI 2.56.0** (11 B2B pages: overview, customers, plans, orders, reconciliation, encrypted AI provider config, logs & email) <br>&emsp; + Deliver **Versioned Comment Quality Policies** with sample scoring and side-by-side comparison tabs | 11/09/2026 | 11/09/2026 | `docs/architecture/brandtracker-twenty-admin-qc-2026-11-09.vi.md` <br> `docs/architecture/brandtracker-crawl-recovery-qc-2026-11-09.vi.md` <br> `docs/architecture/brandtracker-comment-quality-qc-2026-11-09.md` |
| Tue | - Verify Admin build reproducibility (`npm ci`, `tsc`, `esbuild`, SHA-256 manifest) and isolate configuration CSS scopes <br> - Test encrypted AI provider configuration and runtime scoping with **Nguyen Huu Huy Hoang (AI)** | 11/10/2026 | 11/10/2026 | `docs/architecture/brandtracker-analytics-configuration.v1.md` |
| Wed | - Evaluate **Agent Reach (`v1.6.1`)** as a resilient multi-platform discovery/metadata gateway at the ingestion edge <br> - Assess open-source crawler SDKs for the 5 social platforms: Facebook GraphQL, TikTok-Api, AsyncPRAW, and Evil0ctal v5 | 11/11/2026 | 11/12/2026 | Repository `agent-reach` <br> `docs/operations/no-oauth-crawler-shortlist.vi.md` |
| Thu | - Design the JSON contract for **Fallback Crawl Gateways** (`POST /v1/execute`, `X-Api-Key`, Primary → Backup circuit breaker, cursor pinning) while keeping SQL Server as the sole authority for checkpoints and ownership <br> - Plan Docker-free Windows local development workflow on SQL Server 2019 for faster test iteration | 11/12/2026 | 11/13/2026 | `docs/operations/crawl-gateways.vi.md` <br> `docs/operations/local-windows.vi.md` |
| Fri | - Prepare isolated Python virtual environments for each crawler SDK and define anonymous/no-cookie test matrices for next week's full project audit | 11/13/2026 | 11/13/2026 | `docs/operations/crawl-tools.vi.md` |
| Sat | - **Event Participated:** **AWS First Cloud AI Journey Workshop – Strands Agents & Amazon Bedrock AgentCore** at AWS Vietnam Office (Speakers: **Khuong Huynh** & **Bao Nguyen**): <br>&emsp; + **Building an Agent with Strands Agents SDK:** embedding Model & Tools (e.g., Order Lookup Tool) directly inside applications <br>&emsp; + **Authorization in Bedrock AgentCore Gateway & AgentCore Identity:** Inbound OAuth2 auth via Amazon Cognito, Workload Identity, Secure Token Vault, Token Caching, and Workload-to-Outbound OAuth token exchange for MCP Clients <br>&emsp; + **AgentCore Memory:** sync *Short-term Memory* (Chat Messages, Session State) → async *Automatic Memory Extraction Module* → *Long-term Memory* (Semantic, User Preferences, Summarization, Episodic, Custom Strategy + direct Batch API hydration) <br>&emsp; + **AWS Production Architecture for Agents:** 2-AZ VPC, ALB, ECS Fargate running Strands Agent from ECR, Amazon Bedrock, DynamoDB, CloudWatch, IAM, Secrets Manager, Cost Explorer/Budgets, plus Tavily & LangFuse, followed by an interactive quiz & networking | 11/14/2026 | 11/14/2026 | AWS First Cloud AI Journey Workshop – AWS Office HCMC (11/14/2026) |

### Week 9 Achievements:

* Completed the migration to a modern **React 19 + Twenty UI 2.56.0** Admin workspace (11 B2B pages) while shipping versioned **Fenced Crawl Recovery** and **Comment Quality Scoring**.
* Defined a clean boundary for **Fallback Crawl Gateways (Agent Reach)** so external Python workers return structured JSON to the .NET collector without bypassing SQL checkpoints or workspace permissions.
* Mastered production patterns for **Strands Agents SDK & Amazon Bedrock AgentCore** (Gateway Auth/Identity, tiered Memory, and 2-AZ ECS Fargate + Bedrock + IAM/Secrets Manager architecture) at the 11/14 workshop, directly informing **BrandTracker**'s AWS architecture diagrams in Week 10.
