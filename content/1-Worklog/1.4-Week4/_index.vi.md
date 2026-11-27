---
title: "Worklog Tuần 4"
date: 2026-10-09
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Xây dựng hoàn chỉnh nền tảng **MVP 0 & MVP 1** cho hệ thống thu thập – lưu trữ – phân tích hội thoại bằng **ASP.NET Core 10, EF Core, SQL Server và Hangfire**.
* Mở rộng bộ thu thập dữ liệu (crawler) ra đủ 5 mạng xã hội mục tiêu: **Reddit, YouTube, TikTok, Threads và Facebook**, tối ưu xử lý tiếng Việt & teencode.
* Thiết lập cơ chế tìm kiếm ngữ nghĩa toàn kho kèm bộ đo **Recall / nDCG**, cơ chế **checkpoint/resume & retry**, phân tách backlog cho nhóm 3 người và dựng CI/CD + bản nháp triển khai **AWS ECS / RDS**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành:** Xây dựng luồng lõi MVP 0: <br>&emsp; + Dựng domain contracts (`Core`), `ContentStore`, `SourceCollector`, `ThreadCollector` và EF Core migrations trên SQL Server <br>&emsp; + Tích hợp hàng đợi job nền Hangfire cho tác vụ thu thập Reddit/YouTube và phân tích thread theo ngữ cảnh (`EvidenceFirstExtraction`) | 05/10/2026 | 05/10/2026 | Repository `brand-tracker` <br> `docs/archive/REPORT-MVP0.md` |
| 3 | - Tối ưu hóa lưu trữ vector exact-scan trong SQL Server (`SqlExactVectorStore`) kết hợp Full-Text Search (lexical + dense retrieval) <br> - Phối hợp với **Nguyễn Hữu Huy Hoàng (AI)** chuẩn hóa prompt 2 lượt (phân loại hành vi hội thoại → trích xuất vấn đề/nhu cầu/phản chứng gắn trích dẫn gốc) | 06/10/2026 | 06/10/2026 | `docs/architecture/brandtracker-architecture.vi.md` |
| 4 | - **Thực hành:** <br>&emsp; + Nâng cấp giao diện chuẩn Studio kèm đồ thị trực quan cây hội thoại & bằng chứng (phối hợp với **Vương Quốc Khánh – Frontend**) <br>&emsp; + Nâng cấp chế độ phân hóa và đặt câu hỏi chuyên sâu đúng trọng tâm <br>&emsp; + Mở rộng crawler sang hai nền tảng **TikTok** và **Threads** | 07/10/2026 | 07/10/2026 | Repository `brand-tracker` (commits 07/10/2026) |
| 5 | - **Thực hành:** <br>&emsp; + Nâng cấp crawler **Facebook** lấy chi tiết cấu trúc bài viết và cây bình luận/trả lời <br>&emsp; + Tối ưu hóa tiền xử lý tiếng Việt và **teencode** cho luồng lọc & phân tích <br>&emsp; + Nghiên cứu các paper mới để tối ưu tìm kiếm/phân tích và hoàn thiện khung mô hình kinh doanh (business model) | 08/10/2026 | 08/10/2026 | Repository `brand-tracker` (commits 08/10/2026) <br> `docs/research/vietnamese-comment-intelligence.vi.md` |
| 6 | - **Thực hành (Leader / Full-stack & DevOps):** <br>&emsp; + Tách phân tích giữ nguyên khi chỉ thay đổi like/react; chỉ làm hết hiệu lực khi nội dung/ngữ cảnh thay đổi <br>&emsp; + Bỏ giới hạn 256 mục, lập chỉ mục ngữ nghĩa toàn kho (**307/307 nội dung công khai hợp lệ**), thêm bộ đo **Recall / nDCG** <br>&emsp; + Triển khai **checkpoint/resume**, retry tối đa 3 lần có giới hạn budget, lease/heartbeat cho worker & thử sao lưu/khôi phục DB thành công <br>&emsp; + Khởi tạo backlog phân chia nhiệm vụ nhóm 3 người, cấu hình CI/CD và chuẩn bị tài liệu triển khai **AWS ECS / RDS** (`#26`, `#31`, `#37`, `#44`, `#46`) | 09/10/2026 | 09/10/2026 | Repository `brand-tracker` (21 commits ngày 09/10/2026) <br> AWS ECS & RDS Docs |

### Kết quả đạt được tuần 4:

* Hoàn thành vòng chạy đầu-cuối (end-to-end) của MVP: **Thu thập 5 mạng xã hội (Reddit, YouTube, TikTok, Threads, Facebook) → Lưu SQL Server → Phân tích AI giữ bằng chứng gốc → Tìm kiếm lai (lexical + ngữ nghĩa) → Đồ thị trực quan**.
* Lập chỉ mục ngữ nghĩa thành công **307/307 nội dung công khai hợp lệ**, bổ sung bộ đo chất lượng truy xuất **Recall / nDCG** và xác minh sao lưu/khôi phục sang database độc lập.
* Triển khai hoàn chỉnh các cơ chế vận hành bền vững cho crawler: checkpoint từng trang, resume lượt dở dang, retry lỗi mạng tối đa 3 lần, giới hạn ngân sách request và fenced worker heartbeat.
* Chuẩn hóa quy trình phối hợp nhóm 3 người (tách task/issue trên GitHub), thiết lập pipeline CI kiểm chứng và bản thiết kế nền cho triển khai container trên **AWS ECS + RDS**.
