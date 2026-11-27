---
title: "Week 4 Worklog"
date: 2026-10-09
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Implement the core **MVP 0 & MVP 1** foundation for social conversation collection, storage, and evidence-first analysis using **ASP.NET Core 10, EF Core, SQL Server, and Hangfire**.
* Expand crawlers across all 5 target social platforms (**Reddit, YouTube, TikTok, Threads, Facebook**) and optimize Vietnamese / teencode processing.
* Deliver full-corpus semantic indexing with **Recall / nDCG** metrics, **checkpoint/resume & retry** controls, 3-member team backlog handoff, and initial CI/CD + **AWS ECS / RDS** deployment groundwork.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - **Practice:** Build core MVP 0 vertical slice: <br>&emsp; + Implement domain contracts (`Core`), `ContentStore`, `SourceCollector`, `ThreadCollector`, and EF Core migrations on SQL Server <br>&emsp; + Wire up Hangfire background jobs for Reddit/YouTube ingestion and context-aware thread extraction (`EvidenceFirstExtraction`) | 10/05/2026 | 10/05/2026 | Repository `brand-tracker` <br> `docs/archive/REPORT-MVP0.md` |
| Tue | - Optimize SQL Server exact-scan vector storage (`SqlExactVectorStore`) paired with Full-Text Search (hybrid lexical + dense retrieval) <br> - Collaborate with **Nguyen Huu Huy Hoang (AI)** on the two-pass prompt pipeline (speech-act classification → problem/need/counterevidence extraction with verbatim quotes) | 10/06/2026 | 10/06/2026 | `docs/architecture/brandtracker-architecture.vi.md` |
| Wed | - **Practice:** <br>&emsp; + Upgrade the Studio interface with interactive conversation/evidence graph visualization (with **Vuong Quoc Khanh – Frontend**) <br>&emsp; + Refine focused questioning and problem disambiguation <br>&emsp; + Add **TikTok** and **Threads** crawler adapters | 10/07/2026 | 10/07/2026 | Repository `brand-tracker` (10/07/2026 commits) |
| Thu | - **Practice:** <br>&emsp; + Enhance the **Facebook** crawler to capture detailed conversation trees and comments <br>&emsp; + Optimize Vietnamese language and **teencode** normalization for filtering and analysis <br>&emsp; + Review recent papers to refine search/analytics relevance and draft the business model | 10/08/2026 | 10/08/2026 | Repository `brand-tracker` (10/08/2026 commits) <br> `docs/research/vietnamese-comment-intelligence.vi.md` |
| Fri | - **Practice (Leader / Full-stack & DevOps):** <br>&emsp; + Preserve valid AI analyses when only likes/reactions change while invalidating stale evidence on text/context edits <br>&emsp; + Remove the 256-item cap, build full-corpus semantic index (**307/307 eligible public records**), and add **Recall / nDCG** evaluation <br>&emsp; + Implement **checkpoint/resume**, 3-attempt bounded retries, fenced worker heartbeats, and verified DB backup/restore drill <br>&emsp; + Structure 3-member backlog issues, set up CI/CD validation, and prepare initial **AWS ECS / RDS** deployment scaffolding (`#26`, `#31`, `#37`, `#44`, `#46`) | 10/09/2026 | 10/09/2026 | Repository `brand-tracker` (21 commits on 10/09/2026) <br> AWS ECS & RDS Docs |

### Week 4 Achievements:

* Delivered an end-to-end working MVP across **5 social platforms (Reddit, YouTube, TikTok, Threads, Facebook)**: Crawl → SQL Server → Evidence-grounded AI Extraction → Hybrid Search → Interactive Graph.
* Indexed **307/307 eligible public items** into the semantic search corpus, introduced **Recall / nDCG** metrics, and validated backup/restore to an isolated database.
* Hardened ingestion reliability with page checkpoints, bounded resume, 3-retry backoff, request budgets, and fenced worker leases/heartbeats.
* Organized a structured 3-member GitHub backlog, automated CI verification, and drafted container deployment blueprints for **AWS ECS and RDS**.
