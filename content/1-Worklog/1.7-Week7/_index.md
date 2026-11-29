---
title: "Week 7 Worklog"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Finalize the **BrandTracker Product Scope**, **13 B2C enterprise functional flows**, and the **Native CRM API v1** contract.
* Design **Brand Identity & Alias Matching**, benchmark test cases (AWS / FPT Software / FPT University), and immutable **Collection Snapshots**.
* Specify the **Workspace isolation model (C01, C02a, C02b)** and plan the 5-module UI consolidation + **2D/3D Evidence Data Lab** ahead of the Week 8 implementation sprint.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Author **BrandTracker Product Scope** and **Enterprise Functional Blueprint (13 flows)**: <br>&emsp; + End-to-end flow: Select brand → Collect conversations → Filter & label → Extract problems/evidence/counterevidence → Create CRM Case & Actions → Track resolution <br>&emsp; + Enforce `mode: "feedback"`, mandatory valid `focus` target, and strict separation between `observation` and AI-proposed `hypothesis` | 10/26/2026 | 10/26/2026 | `docs/product/brandtracker-product-scope.vi.md` <br> `docs/product/brandtracker-enterprise-functional-blueprint.vi.md` |
| Tue | - Design SQL schema and **CRM API v1** contract: <br>&emsp; + Owner-scoped `Brand`, `Case`, `Action`, `Evidence`, and `Activity` entities <br>&emsp; + Revision-based optimistic concurrency and idempotency keys to prevent duplicate writes on lost ACKs | 10/27/2026 | 10/27/2026 | `docs/architecture/brandtracker-crm-api.v1.md` |
| Wed | - Design **Brand Identity Profiles (`Brand Identity API v1`)** and **Collection Snapshots (`KW-06`)**: <br>&emsp; + Canonical brand name, aliases, disambiguation context, and per-platform query preview <br>&emsp; + Author keyword challenge sets for **AWS**, **FPT Software**, and **FPT University** | 10/28/2026 | 10/28/2026 | `docs/architecture/brandtracker-brand-identity-api.v1.md` <br> `docs/design/brand-keywords-aws-fpt.vi.md` |
| Thu | - Design multi-tenant **Workspace Isolation (C01, C02a, C02b)**: <br>&emsp; + `C01`: default workspace per account and CRM ownership backfill <br>&emsp; + `C02a/C02b`: conversation access grants, crawl admissions, revocation checks, and workspace-scoped background analysis jobs | 10/29/2026 | 10/29/2026 | `docs/architecture/brandtracker-workspace-api.v1.md` <br> `docs/architecture/brandtracker-content-access-api.v1.md` |
| Fri | - Plan the 5-module unified navigation (**Brands → Monitor & Collect → Feedback → Analysis → Issues & Actions**) with **Vuong Quoc Khanh (Frontend)** <br> - Finalize engineering specs for the **2D/3D Evidence Data Lab** and pinned-evidence handoff to AI with **Nguyen Huu Huy Hoang (AI)**, and lock the Week 8 sprint backlog | 10/30/2026 | 10/30/2026 | `docs/plans/2026-11-07-ui-consolidation-brand-keywords.vi.md` <br> `docs/plans/2026-11-07-enterprise-public-feedback-roadmap.vi.md` |

### Week 7 Achievements:

* Completed the formal product specification and 13-flow enterprise blueprint for **BrandTracker**.
* Finalized SQL schemas and API contracts across four core subsystems: **Native CRM**, **Brand Identity & Collection Snapshots**, **Workspace Isolation (C01/C02)**, and **Evidence Data Lab**.
* Prepared brand-identity validation datasets (AWS, FPT Software, FPT University) and a clear implementation backlog across all 3 members of team **StartUp** for Week 8.
