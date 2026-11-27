---
title: "Week 6 Worklog"
date: 2026-10-24
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Research **Social Listening & Public Feedback** workflows for Vietnamese B2C enterprises and how social feedback connects to an Issue/Action **CRM**.
* Evaluate B2B/CRM UI design patterns (such as **Twenty CRM**) and design multi-layer comment filtering and evidence review gates prior to AI synthesis.
* Attend the **First Cloud AI Journey Meetup (10/24/2026)** at Bitexco Financial Tower (26th floor) covering Voice AI, AWS RAM, Security Agent, Bedrock AgentCore, and Kiro Crew.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Benchmark Vietnamese Social Listening platforms (including VnSocial) against B2C enterprise needs (retail, F&B, services) <br> - Define **BrandTracker**'s core differentiator: verbatim evidence + counterevidence linked directly to verifiable improvement actions | 10/19/2026 | 10/19/2026 | `docs/research/vnsocial-benchmark-and-optimization.vi.md` |
| Tue | - Evaluate modern B2B CRM UI patterns (**Twenty CRM** and Apple-inspired enterprise clarity) with **Vuong Quoc Khanh (Frontend)** <br> - Compare external CRM integration vs building a **BrandTracker Native CRM** persisted in SQL Server to strictly enforce ownership and source lineage | 10/20/2026 | 10/20/2026 | `docs/design/brandtracker-crm-design-research-2026-11-07.vi.md` <br> Twenty CRM Docs |
| Wed | - Define the `Comment Intelligence Standard` and multi-layer filtering/labeling pipeline with **Nguyen Huu Huy Hoang (AI)**: <br>&emsp; + Classify spam, promotional noise, and short replies requiring parent context <br>&emsp; + Design human-in-the-loop screening and evidence pinning prior to AI synthesis | 10/21/2026 | 10/21/2026 | `docs/architecture/comment-intelligence-standard.vi.md` <br> `docs/architecture/ui-and-classification-layers.vi.md` |
| Thu | - Review multi-tenant / workspace security requirements, CSRF/XSS defenses, quota locking, and secrets handling for AWS cloud readiness <br> - Draft target AWS infrastructure architecture (CloudFront, WAF, ALB, ECS Fargate, RDS, EFS, Secrets Manager) | 10/22/2026 | 10/22/2026 | AWS Well-Architected Framework <br> `docs/operations/deployment-design.vi.md` |
| Fri | - Lead team **StartUp** sync to align on refocusing the entire product exclusively on **BrandTracker** (retiring generic startup-idea discovery) <br> - Align backend, frontend, and AI sprint deliverables for the upcoming build phase | 10/23/2026 | 10/23/2026 | Team StartUp Sync Notes |
| Sat | - **Event Participated:** **First Cloud AI Journey Meetup** (9:00 – 12:00 at 26th Floor, Bitexco Financial Tower) featuring 5 technical sessions: <br>&emsp; + *Session 1:* **Vietnamese Voice-AI Contact Center on AWS** (Kiet Tran – Revve AI): ~1.8s latency optimization & live Vietnamese AI screening call demo <br>&emsp; + *Session 2:* **AWS Resource Access Manager (RAM)** (Long Huynh – Styl Solution): secure cross-account sharing in AWS Organizations combining IAM & SCP <br>&emsp; + *Session 3:* **AWS Pentest with AWS Continuum / Security Agent** (Thinh Nguyen – Styl Solution): automated Terraform PR review and SIT/UAT pentesting <br>&emsp; + *Session 4:* **Amazon Bedrock AgentCore** (Xuan An – HCMUTE): MicroVM Agent Runtime on EC2 Spot & tiered Short-term / Long-term Memory <br>&emsp; + *Session 5:* **Kiro Crew** (Khoa Kieu – ACB & Nghi Danh – AWS Community Builder): 24/7 AI Agent code review, Artifacts generation, Context Window Auto Compact (70–90%), Memory hygiene & Security Guardrails | 10/24/2026 | 10/24/2026 | First Cloud AI Journey Meetup – 26th Floor, Bitexco Financial Tower |

### Week 6 Achievements:

* Completed enterprise market research and target workflow architecture bridging Social Listening with actionable Issue/Resolution CRM for Vietnamese B2C businesses.
* Established multi-layer comment quality filtering and human-reviewed evidence gates to keep AI outputs grounded and token-efficient.
* Absorbed actionable AWS & AI engineering insights from the **Bitexco FCAJ Meetup (10/24)** on AWS RAM/SCP governance, automated Terraform/IaC security review, **Bedrock AgentCore** runtime/memory design, and AI Agent context & guardrail controls.
* Aligned team **StartUp** around a unified **BrandTracker** product identity and roadmap.
