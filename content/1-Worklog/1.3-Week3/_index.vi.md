---
title: "Worklog Tuần 3"
date: 2026-10-03
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tham dự hai sự kiện lớn của AWS trong tuần: **AWS Cloud & AI Day 2026: HCMC Watch Party** (29/09) và **Fireside Chat with Dr. Werner Vogels – VP & CTO at Amazon** (02/10).
* Rà soát cơ sở nghiên cứu học thuật về khai thác hội thoại, lọc tín hiệu và đánh giá LLM (CHI 2026, ACL Findings 2026, ACM TOIS 2026...).
* Chốt kiến trúc MVP cho dự án nhóm **StartUp** (lộ trình **Thread Intelligence → Problem Discovery → Temporal Intelligence**) và khởi tạo mã nguồn đầu tiên.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu dịch vụ AI & giám sát trên AWS: **Amazon Bedrock** (Converse API, Foundation Models), **CloudWatch**, **Secrets Manager** và nguyên tắc tối ưu chi phí Cloud <br> - Phác thảo yêu cầu bài toán thu thập & phân tích phản hồi mạng xã hội cho nhóm **StartUp** | 28/09/2026 | 28/09/2026 | AWS Bedrock Documentation <br> <https://cloudjourney.awsstudygroup.com/> |
| 3 | - **Tham dự sự kiện:** **AWS Cloud & AI Day 2026: HCMC Watch Party** tại Văn phòng AWS TP.HCM (300+ builders) <br> - Theo dõi Keynote trực tiếp từ điểm cầu Hà Nội về làn sóng **Agentic AI**, **Data Foundation** và chiến lược hiện đại hóa Cloud <br> - Thảo luận nhóm cùng các Solution Architect & Dev về cách đưa AI Agent vào vận hành thực tế và bài toán tối ưu chi phí trên Cloud | 29/09/2026 | 29/09/2026 | AWS Cloud & AI Day 2026 – HCMC Watch Party (AWS Office HCM) |
| 4 | - Rà soát 5 bài báo nghiên cứu phục vụ thiết kế pipeline AI (CHI 2026 về user-reported risks trên Reddit, ACL Findings 2026 về kết hợp LLM với người duyệt, ACM TOIS 2026 về LLM relevance labelling, Web-agent filtering...) <br> - Xác định các giới hạn kỹ thuật cần tránh: giữ lại ngắn gọn ngữ cảnh reply cha/con thay vì cắt bỏ cứng, tách riêng chỉ số confidence/relevance/coverage | 30/09/2026 | 30/09/2026 | ACM CHI 2026, ACL Findings 2026, ACM TOIS 2026 <br> `docs/archive/brandtracker-research-review.vi.md` |
| 5 | - Thiết kế **10 quyết định kiến trúc (ADR-01 → ADR-10)** cho hệ thống: <br>&emsp; + Chọn kiến trúc **Modular Monolith** (.NET Core + EF Core + SQL Server + Hangfire SQL outbox) <br>&emsp; + SQL làm nguồn chuẩn của bằng chứng (evidence) và trạng thái; tách riêng luồng Ingestion và Analysis <br>&emsp; + Thiết kế `Signal Cascade`, `ConversationUnit`, `EvidenceSpan` (UTF-16 offset) và 2 mức kiểm tra bằng chứng (`StructuralValid` & `SemanticReview`) | 01/10/2026 | 01/10/2026 | `docs/architecture/brandtracker-architecture.vi.md` |
| 6 | - **Tham dự sự kiện:** **Fireside Chat with Dr. Werner Vogels (VP & CTO at Amazon)** – *"Navigating the Future of Cloud & AI in Vietnam"* <br> - Lắng nghe chia sẻ về lịch sử hình thành Amazon & AWS, các thách thức lớn của AI và tư duy kiến trúc xây dựng hệ thống phân tán bền bỉ, dễ mở rộng | 02/10/2026 | 02/10/2026 | AWS First Cloud Journey AI × Amazon – Fireside Chat |
| 7 | - **Thực hành:** Khởi tạo repository Git đầu tiên của dự án (`first commit` ngày 03/10/2026) gồm cấu trúc solution 3 tầng (`Core`, `Infrastructure`, `Api`) <br> - Hoàn thiện tài liệu kiến trúc MVP và lộ trình triển khai 3 giai đoạn (MVP 0 – Thread Intelligence, MVP 1 – Problem Discovery, MVP 2 – Temporal Intelligence) | 03/10/2026 | 03/10/2026 | Repository `brand-tracker` <br> `docs/architecture/brandtracker-architecture.vi.md` |

### Kết quả đạt được tuần 3:

* Tích lũy góc nhìn chiến lược về **Agentic AI**, **Data Foundation** và kiến trúc hệ thống quy mô lớn qua hai sự kiện trọng điểm: **AWS Cloud & AI Day 2026 Watch Party** và **Fireside Chat với CTO Amazon Dr. Werner Vogels**.
* Hoàn thành bản rà soát 5 nghiên cứu khoa học nền tảng để thiết kế pipeline trích xuất vấn đề dựa trên bằng chứng gốc, hạn chế suy diễn ảo (hallucination) và giữ nguyên ngữ cảnh cây bình luận.
* Chốt bộ tài liệu kiến trúc MVP với **10 quyết định kiến trúc (ADR-01 → ADR-10)** và schema database cho 4 giai đoạn migration (Context/Outbox, Intelligence/Evidence, Discovery/Vector, Temporal).
* Khởi tạo thành công repository mã nguồn dự án của nhóm **StartUp** (`first commit` 03/10/2026), sẵn sàng bước vào giai đoạn phát triển MVP ở Tuần 4.
