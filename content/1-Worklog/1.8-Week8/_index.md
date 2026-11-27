---
title: "Week 8 Worklog"
date: 2026-11-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Rebrand and restructure the repository cleanly into **BrandTracker** (`backend/`, `frontend/`, `infra/`, `docs/`), patch NuGet security advisories, and standardize local Docker + SQL Server 2022.
* Deliver **Native CRM**, **Brand Identity + Collection Snapshots**, unified 5-module UI, and multi-tenant **Workspace Isolation (C01 / C02a / C02b)**.
* Build the **2D/WebGL 3D Evidence Data Lab**, human-reviewed evidence handoff into AI synthesis, and **Source Governor** with full SQL/browser QC.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon–Tue | - **Practice:** Restructure and rebrand repository to **BrandTracker** (`backend/`, `frontend/`, `infra/`, `docs/`) while preserving migration and assembly compatibility <br> - Pin `System.Security.Cryptography.Pkcs` to `10.0.13` to resolve NuGet security advisories (GHSA-846f-f764-76mx) <br> - Set up local Docker stack (SQL Server 2022 + .NET API + healthchecks + isolated Data Protection volume) | 11/02/2026 | 11/03/2026 | `docs/operations/brandtracker-rename-migration.vi.md` <br> `docs/operations/local-macos.vi.md` |
| Wed | - **Practice:** Implement **Native CRM** (`Brand`, `Case`, `Action`, `Evidence`, `Activity`) persisted in SQL per owner with optimistic concurrency & idempotency <br> - Implement **Brand Identity** (canonical names/aliases, explainable keyword matcher, query previews) and immutable **Collection Snapshots (`KW-06`)** for live workers | 11/04/2026 | 11/04/2026 | `docs/architecture/brandtracker-native-crm-qc-2026-11-07.vi.md` <br> `docs/architecture/brandtracker-brand-identity-qc-2026-11-07.vi.md` |
| Thu–Fri | - Collaborate with **Vuong Quoc Khanh (Frontend)** to consolidate all 5 workspace modules (**Brands → Monitor & Collect → Feedback → Analysis → Issues & Actions**), unify loading/motion states (UI05), and rebuild the Brand Monitoring view (UI6) <br> - Author Playwright Chromium browser tests against live CRM API and SQL | 11/05/2026 | 11/06/2026 | `docs/architecture/brandtracker-ui-consolidation-qc-2026-11-07.vi.md` <br> `docs/architecture/brandtracker-enterprise-ui5-qc-2026-11-07.vi.md` |
| Sat | - **Practice (11/07 – 31 commits):** Implement commercial **Workspace Isolation C01 & C02a**: <br>&emsp; + Provision default owner workspaces and serialize concurrent workspace edits <br>&emsp; + Enforce conversation access grants/admissions/revocation, restore audited legacy crawl access, and run native platform search inside Docker <br> - Verify **725/725 .NET/SQL tests passing** (0 skipped) | 11/07/2026 | 11/07/2026 | `docs/architecture/brandtracker-project-audit-2026-11-07.vi.md` <br> `docs/architecture/brandtracker-commercial-c01-qc-2026-11-07.vi.md` |
| Sun | - **Practice (11/08 – 40 commits):** <br>&emsp; + Complete **Workspace C02b** for owned crawls and background AI jobs (isolating outputs and blocking AI upon revocation) <br>&emsp; + Collaborate with **Nguyen Huu Huy Hoang (AI)** on the **Evidence Data Lab (self-hosted WebGL 3D & 2D graph)**: persisted brand review labels, 3D search & camera navigation, pinned evidence handoff into scoped review & AI synthesis, and strict enforcement of `approved anchor citations` <br>&emsp; + Build **Source Governor** (durable SQL source cooldowns, operator health indicators) and native search observation provenance | 11/08/2026 | 11/08/2026 | `docs/architecture/brandtracker-commercial-c02b-analysis-qc-2026-11-08.vi.md` <br> `docs/architecture/brandtracker-evidence-lab-qc-2026-11-08.vi.md` <br> `docs/architecture/brandtracker-source-governor-qc-2026-11-08.vi.md` |

### Week 8 Achievements:

* Completed the clean **BrandTracker** rebrand and repo reorganization with zero NuGet security advisories and a reproducible local Docker + SQL Server 2022 stack.
* Shipped core enterprise modules: **Native CRM**, **Brand Identity & Collection Snapshots**, **Workspace Isolation (C01/C02a/C02b)**, unified 5-module UI, and durable **Source Governor**.
* Built the interactive **2D/WebGL 3D Evidence Data Lab** supporting persisted reviewer labels, evidence pinning, and hard enforcement that AI synthesis only cites approved snapshots.
* Reached **792/792 passing .NET/SQL integration tests (0 skipped)** alongside real API/SQL browser verification.
