---
title: "Worklog Tuần 6"
date: 2026-10-24
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nghiên cứu bài toán **Social Listening & Public Feedback** cho doanh nghiệp B2C Việt Nam và mô hình kết nối phản hồi mạng xã hội sang quy trình xử lý vấn đề (**CRM**).
* Đánh giá các mẫu thiết kế giao diện B2B/CRM (như **Twenty CRM**) và định hình kiến trúc kiểm soát bằng chứng nhiều tầng trước khi gửi sang AI.
* Tham dự sự kiện **Meetup First Cloud AI Journey (24/10/2026)** tại lầu 26 Bitexco Financial Tower để cập nhật chuyên sâu về Voice AI, AWS RAM, Security Agent, Bedrock AgentCore và Kiro Crew.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Nghiên cứu đối chiếu các nền tảng Social Listening thị trường Việt Nam (benchmark với VnSocial và quy trình doanh nghiệp B2C bán lẻ, F&B, dịch vụ) <br> - Xác định điểm khác biệt cốt lõi của **BrandTracker**: giữ bằng chứng gốc, phản chứng và biến phản hồi thành hành động cải thiện có thể đo kết quả | 19/10/2026 | 19/10/2026 | `docs/research/vnsocial-benchmark-and-optimization.vi.md` |
| 3 | - Phân tích thiết kế hệ thống CRM hiện đại (tham khảo **Twenty CRM** & hệ chuẩn giao diện Apple/B2B) cùng **Vương Quốc Khánh (Frontend)** <br> - Cân nhắc phương án tích hợp ngoài vs xây dựng **BrandTracker Native CRM** lưu trực tiếp trên SQL Server để kiểm soát chặt quyền sở hữu và source lineage | 20/10/2026 | 20/10/2026 | `docs/design/brandtracker-crm-design-research-2026-11-07.vi.md` <br> Twenty CRM Docs |
| 4 | - Thiết kế bộ chuẩn chất lượng bình luận (`Comment Intelligence Standard`) và kiến trúc nhiều lớp lọc – gán nhãn trước khi chạy AI cùng **Nguyễn Hữu Huy Hoàng (AI)**: <br>&emsp; + Phân loại bình luận spam, quảng cáo, reply ngắn cần ngữ cảnh cha <br>&emsp; + Thiết kế bước người duyệt sàng lọc & ghim bằng chứng gốc trước khi tổng hợp | 21/10/2026 | 21/10/2026 | `docs/architecture/comment-intelligence-standard.vi.md` <br> `docs/architecture/ui-and-classification-layers.vi.md` |
| 5 | - Rà soát yêu cầu bảo mật đa người dùng (multi-tenant / workspace isolation), chống tấn công CSRF/XSS, kiểm soát hạn mức quota và quản lý khóa bí mật khi đưa lên AWS <br> - Chuẩn bị khung kiến trúc hạ tầng Cloud mục tiêu trên AWS (CloudFront, WAF, ALB, ECS Fargate, RDS, EFS, Secrets Manager) | 22/10/2026 | 22/10/2026 | AWS Well-Architected Framework <br> `docs/operations/deployment-design.vi.md` |
| 6 | - Họp nhóm **StartUp** thống nhất định hướng tái định vị sản phẩm tập trung hoàn toàn vào **BrandTracker** (ngừng hướng tìm ý tưởng startup chung) <br> - Rà soát kế hoạch tích hợp backend, giao diện và pipeline AI cho giai đoạn sprint tiếp theo | 23/10/2026 | 23/10/2026 | Biên bản họp nhóm StartUp |
| 7 | - **Tham dự sự kiện:** **Meetup First Cloud AI Journey** (9:00 – 12:00 tại lầu 26, Bitexco Financial Tower) với 5 session chuyên sâu: <br>&emsp; + *Session 1:* **Vietnamese Voice-AI Contact Center on AWS** (Kiệt Trần – Revve AI): tối ưu độ trễ ~1.8s, live demo AI gọi điện phỏng vấn tiếng Việt <br>&emsp; + *Session 2:* **AWS Resource Access Manager (RAM)** (Long Huỳnh – Styl Solution): chia sẻ tài nguyên đa tài khoản trong AWS Organizations kết hợp IAM & SCP <br>&emsp; + *Session 3:* **AWS Pentest with AWS Continuum / Security Agent** (Thịnh Nguyễn – Styl Solution): review Terraform trên GitLab/GitHub PR và pentest tự động trên SIT/UAT <br>&emsp; + *Session 4:* **Amazon Bedrock AgentCore** (Xuân An – HCMUTE): Agent Runtime trên MicroVM EC2 Spot & phân tầng Short-term / Long-term Memory <br>&emsp; + *Session 5:* **Kiro Crew** (Khoa Kiều – ACB & Nghi Danh – AWS Community Builder): AI Agent chạy 24/7 review code, tạo Artifacts, Auto Compact Context Window (70–90%), dọn Memory & thiết lập Guardrails chống xóa hạ tầng/lộ secret | 24/10/2026 | 24/10/2026 | Meetup First Cloud AI Journey – Lầu 26, Bitexco Financial Tower |

### Kết quả đạt được tuần 6:

* Hoàn thành phân tích thị trường & thiết kế kiến trúc mục tiêu cho mô hình **Social Listening gắn liền CRM xử lý vấn đề** dành cho doanh nghiệp B2C Việt Nam.
* Chốt nguyên tắc kỹ thuật quan trọng: kết hợp nhiều lớp lọc – chấm điểm bình luận cùng cơ chế kiểm duyệt bằng chứng gốc trước khi gọi AI để vừa giảm chi phí token vừa chống suy diễn sai.
* Tiếp thu nhiều kinh nghiệm thực chiến quý giá từ **Meetup First Cloud AI Journey tại Bitexco (24/10)** về bảo mật đa tài khoản (AWS RAM + SCP), kiểm thử bảo mật hạ tầng tự động (Security Agent trên PR Terraform), kiến trúc production của **Bedrock AgentCore** và quản trị Context Window / Guardrails cho AI Agent.
* Nhóm **StartUp** đạt đồng thuận tập trung toàn bộ phạm vi sản phẩm vào **BrandTracker**.
