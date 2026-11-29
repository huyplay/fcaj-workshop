---
title: "Week 3 Worklog"
date: 2026-10-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Attend two flagship AWS community events: **AWS Cloud & AI Day 2026: HCMC Watch Party** (09/29) and **Fireside Chat with Dr. Werner Vogels – VP & CTO at Amazon** (10/02).
* Review academic literature on social conversation mining, signal filtering, and LLM relevance evaluation (CHI 2026, ACL Findings 2026, ACM TOIS 2026).
* Finalize the MVP architecture for team **StartUp**'s project (**Thread Intelligence → Problem Discovery → Temporal Intelligence**) and initialize the repository.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Study AWS AI and observability services: **Amazon Bedrock** (Converse API, Foundation Models), **CloudWatch**, **Secrets Manager**, and Cloud cost optimization principles <br> - Draft functional requirements for social conversation collection and analysis with team **StartUp** | 09/28/2026 | 09/28/2026 | AWS Bedrock Documentation <br> <https://cloudjourney.awsstudygroup.com/> |
| Tue | - **Event Participated:** **AWS Cloud & AI Day 2026: HCMC Watch Party** at AWS HCMC Office (300+ builders) <br> - Follow live Keynote sessions from Hanoi covering **Agentic AI**, **Data Foundation**, and enterprise Cloud modernization <br> - Join roundtable discussions with Solution Architects and developers on productionizing AI Agents and optimizing Cloud spend | 09/29/2026 | 09/29/2026 | AWS Cloud & AI Day 2026 – HCMC Watch Party (AWS Office HCM) |
| Wed | - Review 5 academic papers to inform the AI extraction pipeline (CHI 2026 on user-reported risks, ACL Findings 2026 on human-in-the-loop LLM labeling, ACM TOIS 2026 on LLM relevance labeling, Web-agent filtering) <br> - Define core engineering guardrails: preserve parent/child reply context instead of hard-dropping short replies, while keeping confidence, relevance, and coverage metrics separate | 09/30/2026 | 09/30/2026 | ACM CHI 2026, ACL Findings 2026, ACM TOIS 2026 <br> `docs/archive/brandtracker-research-review.vi.md` |
| Thu | - Author **10 Architecture Decision Records (ADR-01 → ADR-10)**: <br>&emsp; + Adopt a **Modular Monolith** (.NET + EF Core + SQL Server + Hangfire SQL outbox) <br>&emsp; + Use SQL Server as the system of record for canonical evidence and job state, and decouple Ingestion from AI Analysis <br>&emsp; + Design `Signal Cascade`, `ConversationUnit`, UTF-16 `EvidenceSpan`, and two-tier evidence validation (`StructuralValid` & `SemanticReview`) | 10/01/2026 | 10/01/2026 | `docs/architecture/brandtracker-architecture.vi.md` |
| Fri | - **Event Participated:** **Fireside Chat with Dr. Werner Vogels (VP & CTO at Amazon)** – *"Navigating the Future of Cloud & AI in Vietnam"* <br> - Gain insights into the evolution of Amazon and AWS, practical AI challenges, and architectural principles for building resilient, scalable distributed systems | 10/02/2026 | 10/02/2026 | AWS First Cloud Journey AI × Amazon – Fireside Chat |
| Sat | - **Practice:** Initialize the project Git repository (`first commit` on 10/03/2026) with a 3-layer solution layout (`Core`, `Infrastructure`, `Api`) <br> - Finalize MVP architecture specs and 3-phase delivery roadmap (MVP 0 – Thread Intelligence, MVP 1 – Problem Discovery, MVP 2 – Temporal Intelligence) | 10/03/2026 | 10/03/2026 | Repository `brand-tracker` <br> `docs/architecture/brandtracker-architecture.vi.md` |

### Week 3 Achievements:

* Gained strategic perspectives on **Agentic AI**, **Data Foundation**, and large-scale system design from **AWS Cloud & AI Day 2026 Watch Party** and **Fireside Chat with Amazon CTO Dr. Werner Vogels**.
* Completed a structured literature review of 5 research papers to ground the evidence-first extraction pipeline and prevent hallucinations or loss of reply context.
* Finalized the MVP architectural blueprint with **10 ADRs (ADR-01 → ADR-10)** and 4-increment database schema design (Context/Outbox, Intelligence/Evidence, Discovery/Vector, Temporal).
* Bootstrapped team **StartUp**'s codebase (`first commit` on 10/03/2026), setting a solid foundation for MVP implementation in Week 4.
