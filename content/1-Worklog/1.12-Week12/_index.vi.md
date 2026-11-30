---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

* Tiếp tục ổn định bản triển khai **AWS Staging (`brandtracker-staging`)**, xử lý các lỗi phát sinh sau khi lên cloud (SES email runtime, luồng thu thập tự động Topic Follow, quản lý đơn/gói Admin, lọc & thu thập URL trực tiếp) và chạy thông suốt **CI/CD Auto-Deploy (GitHub Actions → ECR → ECS Fargate)**.
* Hoàn thiện bộ **minh chứng ảnh chụp AWS Console, Cloudflare & GitHub Actions** cho phần **Workshop (Mục 5)**, nghiệm thu toàn bộ báo cáo OJT chuẩn bị nộp trên **FCAJ Portal**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành (Deploy, Test & Fix hậu triển khai AWS – 30/11):** <br>&emsp; + **Fix Email SES & Topic Follow (`c987853`):** Sửa lỗi gửi email transactional trên runtime AWS (`AwsServiceHubEndpoints.cs`) và tách biệt quy trình thu thập tự động Topic Follow để tránh xung đột Worker (`TopicFollowService.cs`), bổ sung test `AwsServiceHubTests.cs` & `business-notifications-ui.cjs` <br>&emsp; + **Cải tiến Admin Billing & Quản trị khách hàng (`35f4302`):** Bổ sung theo dõi mức sử dụng khách hàng, cấp gói thủ công (`plan grants`) và kiểm soát đơn hàng chờ duyệt trên Admin Portal (`AdminBillingService.cs`, `BusinessTests.cs`, `admin-workspace-ui.cjs`) <br>&emsp; + **Fix luồng Thu thập & CRM/Team Responsive (`bc7b63b`, `bba2af7`):** Hiển thị tiến độ thu thập, ngày đăng & lọc theo tương tác, xử lý Readiness của Topic Follow trên Hangfire worker, đồng bộ bộ lọc thủ công/định kỳ, hỗ trợ thu thập URL trực tiếp không qua bước tìm kiếm và bảo vệ giao diện sau kiểm tra session guest <br>&emsp; + **Test & Auto-Deploy GitHub Actions lên AWS Staging (`cc361b2`, Run `#46326676302`):** Sửa ổn định browser smoke test `workspace-motion-ui.cjs`, chạy toàn bộ cổng kiểm định CI (**1.033/1.033 .NET/SQL tests pass · 0 skip**, **11/11 `ecs_rollout` tests**, **62 Python Eval**, **15 Agent Reach Bridge**, **0 lỗi `cfn-lint`**, UI Playwright & Astryx QC) và tự động đẩy 4 SHA-256 image lên ECR → rollout thành công lên **`brandtracker-staging`** qua **IAM OIDC** | 30/11/2026 | 30/11/2026 | `docs/operations/aws-deployment-guide.vi.md` <br> `docs/operations/business-operations-and-email.vi.md` <br> `.github/workflows/aws-deploy.yml` |

### Kết quả đạt được tuần 12 (tính đến 30/11/2026):

* Pipeline CI/CD **GitHub Actions (`Build, verify and deploy to ECS` – Run `#46326676302`)** chạy thành công hoàn toàn cả 5 job, nâng tổng kiểm thử tích hợp `.NET 10 + SQL Server 2022` lên **1.033/1.033 tests pass (0 failed, 0 skipped)** cùng **11/11 ECS rollout/rollback tests** và tự động cập nhật revision mới lên **`brandtracker-staging`**.
* Khắc phục trọn vẹn các lỗi thực tế sau ngày đầu deploy AWS: gửi email **Amazon SES v2**, đồng bộ **Hangfire Worker** cho Topic Follow, thu thập URL trực tiếp, phân trang/lọc và responsive giao diện CRM/Team/Admin Portal.
* Chuẩn hóa đầy đủ danh mục ảnh chụp màn hình **AWS Console, Cloudflare DNS, GitHub OIDC & CloudWatch** cần bổ sung vào tài liệu **Workshop (Mục 5.4 & 5.5)** theo đúng template FCAJ.
