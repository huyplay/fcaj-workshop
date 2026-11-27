---
title: "Worklog Tuần 11"
date: 2026-11-27
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Triển khai gói nâng cấp thương mại (`feat/commercial-v1`): **Free-trial Crawl Vault**, mã hóa kho cookie/session, clean URLs, tích hợp khung thanh toán SePay/VNPay và hoàn thiện **AWS CloudFormation + CI/CD Deploy Pipeline**.
* Thực hiện **Audit phát hành BrandTracker (27/11/2026)** trên toàn bộ mã nguồn (1.149 file, 154 API route) để phát hiện và khắc phục triệt để các lỗi **P0/P1** về IaC, ECS rollout, AWS IAM Task Role, quota crawler và đóng gói Docker.
* Chạy bộ nghiệm thu Release cuối cùng (**.NET/SQL, Node UI, Python evaluation, ECS rollout, `cfn-lint` & canary end-to-end**) và chuẩn bị báo cáo thực tập FCAJ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành:** Phát triển gói nâng cấp **Commercial Platform (`feat/commercial-v1`)**: <br>&emsp; + Xây dựng Free-trial Crawl Vault quản lý hạn mức theo ngày/tháng, kho mã hóa cookie/session (`EncryptedSessionVault`) và chuẩn hóa clean URLs <br>&emsp; + Tích hợp khung thanh toán SePay/VNPay (giữ đóng mặc định cho đến khi nghiệm thu staging) | 23/11/2026 | 24/11/2026 | Repository `brand-tracker` (nhánh `feat/commercial-v1`) |
| 3 | - **Thực hành (Cloud & DevOps):** Hoàn thiện hạ tầng dưới dạng mã (**IaC**) và luồng phát hành AWS: <br>&emsp; + Soạn thảo stack **AWS CloudFormation** (`infra/aws/cloudformation-commercial.yaml`) cho VPC, ALB, ECS Fargate (web & worker), RDS, EFS, Secrets Manager và IAM roles <br>&emsp; + Thiết lập workflow GitHub Actions **`.github/workflows/aws-deploy.yml`** tích hợp quality gate, SQL regression và quy trình rollout ECS | 24/11/2026 | 25/11/2026 | `infra/aws/cloudformation-commercial.yaml` <br> `.github/workflows/aws-deploy.yml` |
| 4 | - **Thực hành (Audit & Fix P0 Hạ tầng / Bảo mật):** Rà soát toàn diện 1.149 file & 154 API route, khắc phục 3 phát hiện **P0** trọng yếu: <br>&emsp; + **INF-01:** Sửa lỗi YAML secret reference, chuẩn hóa ALB HTTPS kèm ACM certificate, sinh mật khẩu RDS qua Secrets Manager, cấu hình EFS Access Point UID/GID 1654 → đạt **0 lỗi `cfn-lint` (`ap-southeast-1`)** <br>&emsp; + **DEP-01:** Viết `scripts/ecs_rollout.py` + 7 bài test rollback: pin 2 image digest bất biến, chạy task ECS `--migrate` kiểm tra exit 0 trước khi cập nhật service và tự khôi phục revision cũ khi lỗi <br>&emsp; + **IAM-01:** Nâng cấp `AwsSigV4.cs`, `AiProvider.cs`, `ArtifactStorage.cs` hỗ trợ **AWS SDK Container Credentials (ECS Task Role tạm thời)** thay vì chỉ đọc key cố định; xác minh bằng `AwsContainerCredentialsTests` | 25/11/2026 | 26/11/2026 | `docs/architecture/brandtracker-production-audit-2026-11-27.vi.md` <br> `scripts/ecs_rollout.py` <br> AWS Container Credentials Docs |
| 5 | - **Thực hành (Fix P1/P2 Crawler, Docker & UI):** <br>&emsp; + Sửa lỗi đếm trùng quota ngày/tháng, reset mốc UTC tháng 12, pagination/checkpoint cho YouTube Data API & Reddit OAuth, và truyền đúng `Retry-After` cho HTTP 429/503 (**CR-01 → CR-04**, **API-01**) <br>&emsp; + Sửa đường dẫn đóng gói bundle Admin trong `Dockerfile.web` & `frontend/admin/build.mjs` (**PKG-01**) <br>&emsp; + Phối hợp với **Vương Quốc Khánh (Frontend)** tinh chỉnh giao diện workspace & chuẩn hóa trải nghiệm (Metronic/Twenty patterns, contrast & responsive mobile/desktop) | 26/11/2026 | 27/11/2026 | `infra/docker/Dockerfile.web` <br> `docs/design/brandtracker-quy-chuan-trai-nghiem.vi.md` |
| 6 | - **Nghiệm thu Release & Báo cáo (27/11):** <br>&emsp; + Chạy toàn bộ bộ kiểm thử Release cuối: **974/974 .NET/SQL tests pass (0 lỗi, 0 skip)**, **42/42 Node UI tests**, **62 Python evaluation tests**, **7 ECS rollout/rollback tests**, `cfn-lint` 0 lỗi, 0 NuGet/npm advisory <br>&emsp; + Chạy canary end-to-end thật qua API → Hangfire → SQL Express → Analytics → Chromium mobile & xuất báo cáo **Audit phát hành BrandTracker (27/11/2026)** cùng quy trình deploy/rollback chi tiết <br>&emsp; + Khởi tạo và hoàn thiện tài liệu Worklog 11 tuần cho kỳ OJT FCAJ | 27/11/2026 | 27/11/2026 | `docs/architecture/brandtracker-production-audit-2026-11-27.vi.md` |

### Kết quả đạt được tuần 11:

* Hoàn thiện gói nâng cấp thương mại **BrandTracker (`feat/commercial-v1`)** cùng bộ mã hạ tầng **AWS CloudFormation** sạch lỗi (**0 lỗi `cfn-lint`** cho `ap-southeast-1`), script triển khai/rollback **ECS Fargate** (`scripts/ecs_rollout.py`) và cơ chế xác thực tạm thời **ECS Task Role Container Credentials** cho S3/Bedrock.
* Hoàn tất **Audit phát hành BrandTracker (27/11/2026)**: xử lý triệt để toàn bộ lỗi P0/P1 về IaC, CI/CD, IAM, quota/pagination crawler và đóng gói Docker Admin; thiết lập rõ các cổng nghiệm thu staging (STG-01, DR-01, AI-01) trước khi mở production.
* Đạt kỷ lục kiểm thử của dự án: **974/974 .NET/SQL Release tests pass (0 skip)**, **42/42 Node UI tests**, **62 Python evaluation tests**, **7 ECS rollout tests**, **0 lỗ hổng NuGet/npm**, kèm canary end-to-end chạy thành công trên SQL Express & Chromium mobile.
* Hệ thống hóa toàn bộ tiến độ học tập AWS, 5 sự kiện cộng đồng và quá trình xây dựng **BrandTracker** của nhóm **StartUp** vào 11 tuần Worklog song ngữ chuẩn template FCAJ.
