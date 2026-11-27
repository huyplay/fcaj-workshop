---
title: "Worklog Tuần 10"
date: 2026-11-20
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Hoàn tất tích hợp **Agent Reach v1.6.1**, các adapter **Public Crawl** không cần cookie/API key và chạy **QC toàn diện hệ thống** trên Windows + SQL Server 2019.
* Hoàn thiện bộ **Sơ đồ kiến trúc triển khai AWS 2 AZ** (draw.io / PNG / SVG), tài liệu **Phân chia lưu trữ SQL Server & Amazon S3**, và **Dự toán chi phí AWS & Amazon Bedrock** cho tải pilot.
* Triển khai hoàn chỉnh luồng **Reviewed Feedback → CRM Intake** (nối trực tiếp phản hồi đã duyệt sang Case/Action CRM có bảo toàn bằng chứng gốc & chống trùng).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành:** Tích hợp **Agent Reach v1.6.1** (pin commit `c70ae6da`) qua HTTP/process gateway bridge và các adapter crawl-research (Facebook GraphQL, TikTok-Api, AsyncPRAW, Evil0ctal v5) trên venv riêng <br> - Sửa migration nền tương thích SQL Server 2019 (`BrandTrackerLocal`), chạy thành công không cần Docker với 76 SQL regression tests | 16/11/2026 | 17/11/2026 | `docs/architecture/brandtracker-agent-reach-audit-2026-11-17.vi.md` <br> `docs/architecture/crawl-research-integration-2026-11-17.vi.md` |
| 3 | - Lập báo cáo **Dự toán chi phí AWS & Amazon Bedrock pilot** tại region Singapore (`ap-southeast-1`, giả định 100 lượt tìm + 100 lượt AI/ngày): <br>&emsp; + Đối chiếu đơn giá AWS Price List cho ECS Fargate, ALB, NAT Gateway, Interface Endpoints, RDS SQL Server Express/Standard (Single-AZ vs Multi-AZ) và phương án dài hạn RDS PostgreSQL Multi-AZ <br>&emsp; + Tính toán mô hình phân tầng token Bedrock (90% Haiku + 10% Sonnet) và kiểm tra ranh giới dữ liệu (Global Cross-Region Inference vs PrivateLink) | 17/11/2026 | 17/11/2026 | `docs/operations/aws-pilot-bedrock-cost-2026-11-17.vi.md` <br> AWS Price List & Bedrock Docs |
| 4 | - **Thực hành:** Chạy **QC toàn project BrandTracker (18/11)** đạt **934 → 948 .NET/SQL tests pass (0 skip)**, 41 JS contract tests, 62 Python eval tests, 15 Agent Reach bridge tests và 22 crawl-tool tests <br> - Chạy ma trận crawl ẩn danh không cookie/API key cho 5 mạng xã hội (từ khóa `Amazon Web Services AWS`), tích hợp 3 repo **Public Crawl** song song có budget fallback và lập backlog xử lý lỗi | 18/11/2026 | 18/11/2026 | `docs/architecture/brandtracker-project-qc-2026-11-18.vi.md` <br> `docs/research/public-crawl-integration-2026-11-18.vi.md` |
| 5 | - **Thực hành:** Triển khai hoàn chỉnh luồng **Reviewed Feedback → CRM Intake (19/11)**: <br>&emsp; + Chọn 1–20 phản hồi đã duyệt (`Include` + `Relevant`) → preview trích dẫn & tối đa 6 cấp parent → tạo mới hoặc ghép vào Case CRM + Action cùng transaction <br>&emsp; + Bảo vệ chống tạo trùng bằng mã UUID + request hash, giữ source lineage & tự ẩn quote nếu nguồn bị sửa/xóa/thu hồi quyền → đạt **961/961 .NET/SQL tests pass** | 19/11/2026 | 19/11/2026 | `docs/architecture/brandtracker-reviewed-crm-qc-2026-11-19.vi.md` <br> `docs/operations/reviewed-feedback-crm.vi.md` |
| 5–6 | - Thiết kế và xuất bộ **Sơ đồ kiến trúc triển khai AWS 2 AZ** (`brandtracker-aws-architecture.drawio/.png/.svg` + bộ 4 trang chi tiết Network/Security, Runtime/Data Flow, CI/CD & Backup): <br>&emsp; + CloudFront + WAF → ALB → ECS Fargate (2 AZ) + AWS Cloud Map (`brandtracker.internal`) → RDS SQL Server Multi-AZ + Regional EFS (keyring) + Private S3 (Gateway Endpoint) + Bedrock Runtime (Interface Endpoint) + CloudWatch/SNS/Budgets <br> - Viết tài liệu **Phân chia lưu trữ SQL Server & Amazon S3** (giữ canonical/quyền trong SQL, chuyển media/raw payload/export sang private S3 kèm Block Public Access, IAM tối thiểu & đồng bộ purge/lifecycle) | 19/11/2026 | 20/11/2026 | `docs/architecture/diagrams/README.md` <br> `docs/architecture/brandtracker-storage-sql-s3.vi.md` |

### Kết quả đạt được tuần 10:

* Hoàn thiện chuỗi thu thập dự phòng đa tầng (**Agent Reach v1.6.1** + **Public Crawl** không cookie/API key) và nắm rõ ma trận độ phủ thực tế của cả 5 nền tảng mạng xã hội (YouTube, TikTok, Reddit, Facebook, Threads).
* Khép kín vòng nghiệp vụ cốt lõi của **BrandTracker**: **Thu thập → Lọc & gán nhãn → Sàng lọc bằng chứng → Chuyển thẳng sang Case/Action CRM** có bảo vệ source lineage & chống nhân đôi, nâng tổng kiểm thử tích hợp lên **961/961 .NET/SQL tests pass (0 skip)**.
* Hoàn thành trọn bộ tài liệu kiến trúc Cloud sẵn sàng làm Proposal & Workshop: **Sơ đồ kiến trúc AWS 2 AZ** (chuẩn AWS icons + validation script), **Thiết kế lưu trữ SQL + Amazon S3** và **Dự toán chi phí hạ tầng AWS + Amazon Bedrock** chi tiết theo đơn giá region `ap-southeast-1`.
