---
title: "Worklog Tuần 9"
date: 2026-11-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Triển khai cơ chế **Fenced Crawl Recovery** có giới hạn phiên bản, thay thế hoàn toàn giao diện quản trị sang **Admin Dashboard React 19 + Twenty UI 2.56.0** (11 trang B2B) và xây dựng hệ thống chính sách **Comment Quality Scoring**.
* Nghiên cứu & khảo sát kiến trúc tích hợp **Agent Reach** cùng các SDK thu thập dữ liệu đa nền tảng không phụ thuộc Docker trên môi trường Windows + SQL Server.
* Tham dự sự kiện **Workshop AWS First Cloud AI Journey về Strands Agents SDK & Amazon Bedrock AgentCore (14/11/2026)** tại Văn phòng AWS.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành (09/11 – 20 commits):** <br>&emsp; + Triển khai **Fenced Crawl Recovery** tự phục hồi tối đa 3 lần trong 6 giờ với request budget cố định và bảng vận hành khôi phục theo phiên bản <br>&emsp; + Phối hợp với **Vương Quốc Khánh (Frontend)** chuyển đổi hoàn toàn Admin từ Minia sang **React 19 + Twenty UI 2.56.0** (11 trang B2B: tổng quan, khách hàng, gói dịch vụ, đơn hàng, đối soát, cấu hình AI mã hóa, nhật ký & email) <br>&emsp; + Triển khai **Versioned Comment Quality Policies** kèm giao diện chấm điểm & so sánh mẫu bình luận | 09/11/2026 | 09/11/2026 | `docs/architecture/brandtracker-twenty-admin-qc-2026-11-09.vi.md` <br> `docs/architecture/brandtracker-crawl-recovery-qc-2026-11-09.vi.md` <br> `docs/architecture/brandtracker-comment-quality-qc-2026-11-09.md` |
| 3 | - Kiểm tra tính toàn vẹn của bundle Admin (`npm ci`, `tsc`, `esbuild`, manifest SHA-256) và cô lập CSS cấu hình tránh xung đột giao diện <br> - Kiểm thử luồng quản lý nhà cung cấp AI mã hóa (encrypted AI providers) cùng **Nguyễn Hữu Huy Hoàng (AI)** | 10/11/2026 | 10/11/2026 | `docs/architecture/brandtracker-analytics-configuration.v1.md` |
| 4 | - Khảo sát **Agent Reach (`v1.6.1`)** làm cổng discovery & metadata dự phòng ở biên ingestion cho BrandTracker <br> - Đánh giá khả năng của các công cụ/SDK nguồn mở cho 5 mạng xã hội: Facebook GraphQL, TikTok-Api, AsyncPRAW và Evil0ctal v5 | 11/11/2026 | 12/11/2026 | Repository `agent-reach` <br> `docs/operations/no-oauth-crawler-shortlist.vi.md` |
| 5 | - Thiết kế hợp đồng JSON cho **Crawl Gateway dự phòng** (`POST /v1/execute`, header `X-Api-Key`, circuit breaker Primary → Backup, pin cursor) giữ nguyên quyền sở hữu & checkpoint tại SQL Server <br> - Lập kế hoạch cấu hình chạy Windows local với SQL Server 2019 không cần Docker để đẩy nhanh tốc độ kiểm thử | 12/11/2026 | 13/11/2026 | `docs/operations/crawl-gateways.vi.md` <br> `docs/operations/local-windows.vi.md` |
| 6 | - Chuẩn bị môi trường Python venv độc lập cho từng nhóm crawler SDK và rà soát kịch bản kiểm thử không cần cookie/API key cho đợt audit tuần sau | 13/11/2026 | 13/11/2026 | `docs/operations/crawl-tools.vi.md` |
| 7 | - **Tham dự sự kiện:** **Workshop AWS First Cloud AI Journey – Strands Agents & Amazon Bedrock AgentCore** tại Văn phòng AWS (diễn giả: **Khuong Huynh** & **Bao Nguyen**): <br>&emsp; + **Building an Agent with Strands Agents SDK:** tích hợp Model & Tools (ví dụ Order Lookup Tool) trực tiếp trong ứng dụng <br>&emsp; + **Authorization in Bedrock AgentCore Gateway & AgentCore Identity:** xác thực Inbound OAuth2 qua Amazon Cognito, Workload Identity, Secure Token Vault, Token Caching và đổi Workload Access Token sang Outbound OAuth Token cho MCP Client <br>&emsp; + **AgentCore Memory:** phân tầng *Short-term Memory* (Chat Messages, Session State – sync) → *Automatic Memory Extraction Module* (async) → *Long-term Memory* (Semantic, User Preferences, Summarization, Episodic, Custom Strategy + Batch API hydration) <br>&emsp; + **AWS Production Architecture cho AI Agent:** triển khai 2 AZ VPC, ALB, ECS Fargate chạy Strands Agent từ ECR, tích hợp Amazon Bedrock, DynamoDB, CloudWatch, IAM, Secrets Manager, Cost Explorer/Budgets cùng Tavily & LangFuse, tham gia quiz tương tác và networking | 14/11/2026 | 14/11/2026 | Workshop AWS First Cloud AI Journey – Văn phòng AWS TP.HCM (14/11/2026) |

### Kết quả đạt được tuần 9:

* Hoàn tất di chuyển toàn bộ phân hệ quản trị sang **React 19 + Twenty UI 2.56.0** (11 trang B2B), gỡ bỏ hoàn toàn asset cũ, đồng thời đưa vào vận hành **Fenced Crawl Recovery** và **Comment Quality Scoring** quản trị theo phiên bản.
* Chốt kiến trúc tích hợp **Crawl Gateway dự phòng (Agent Reach)** giữ vững nguyên tắc: gateway chỉ trả JSON về collector .NET, không ghi trực tiếp SQL, bảo toàn hoàn toàn checkpoint/lease/quyền dữ liệu.
* Nắm vững kiến trúc chuẩn production của hệ sinh thái **Strands Agents SDK & Amazon Bedrock AgentCore** (Gateway Authorization/Identity, Short-term & Long-term Memory, triển khai ECS Fargate 2 AZ kết hợp Bedrock/IAM/Secrets Manager/Budgets) từ sự kiện ngày 14/11 để trực tiếp đối chiếu vào sơ đồ triển khai AWS của **BrandTracker** ở Tuần 10.
