---
title: "Worklog Tuần 5"
date: 2026-10-16
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Hoàn thiện hệ thống tìm kiếm đa mạng xã hội, nhập hàng loạt URL (TXT/Excel), theo dõi chủ đề định kỳ (**Topic Follow & Watch Draft**) và cơ chế tái sử dụng kết quả AI tiết kiệm chi phí.
* Xây dựng bộ công cụ **đánh giá chất lượng tiếng Việt** (paired synthesis review, gán nhãn nguồn offline, phát hiện split leakage) và lưu vết truy xuất (**Retrieval Trace**).
* Tích hợp phân tích hệ thống (ECharts), theo dõi chi phí gọi AI provider, kiểm thử CI chất lượng và rà soát độ sẵn sàng sản phẩm cùng nhóm **StartUp**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - **Thực hành:** Hoàn thiện đợt nâng cấp lớn (kết nối kết quả từ cuối tuần 10–11/10 sang 12/10): <br>&emsp; + Lưu vết truy xuất theo chủ sở hữu (`owner-scoped retrieval traces`) và xuất bộ nguồn đã xác minh trace để đánh giá độc lập <br>&emsp; + Bổ sung trạng thái sức khỏe semantic worker trong Studio, xử lý lỗi vòng đời logging của Hangfire khi host dừng <br>&emsp; + Rà soát độ sẵn sàng sản phẩm (`audit product readiness`) | 12/10/2026 | 12/10/2026 | Repository `brand-tracker` (commits 11–12/10/2026) <br> `docs/research/research-retrieval-trace.vi.md` |
| 3 | - **Thực hành:** Rà soát và kiểm thử toàn bộ phân hệ **Topic Follow & Research Reuse**: <br>&emsp; + Tính năng tự động nhận diện URL hỗn hợp, nhập danh sách từ file TXT/Excel <br>&emsp; + Bản nháp theo dõi từ khóa (`Topic Watch Draft`) kèm dự toán budget, lịch chạy định kỳ và tái sử dụng kết quả AI khi dữ liệu không đổi | 13/10/2026 | 13/10/2026 | `docs/research/topic-follow.vi.md` <br> `docs/research/research-history-cache.vi.md` |
| 4 | - Phối hợp với **Nguyễn Hữu Huy Hoàng (AI)** vận hành bộ công cụ **Evaluation tiếng Việt**: <br>&emsp; + Chấm điểm chất lượng bằng chứng tiếng Việt, kiểm tra split leakage và so sánh cặp bản tổng hợp (`paired synthesis review`) <br>&emsp; + Sử dụng giao diện gán nhãn nguồn offline và xuất báo cáo độ phủ/mức độ bất đồng (`coverage & disagreement reports`) | 14/10/2026 | 14/10/2026 | `docs/research/research-quality-evaluation.vi.md` <br> `docs/research/paired-synthesis-evaluation.vi.md` |
| 5 | - Phối hợp với **Vương Quốc Khánh (Frontend)** hoàn thiện **System Analytics Dashboard** dùng ECharts (truy cập accessible), nhật ký gọi AI provider (`Provider Call Journal`) giữ rõ các chi phí chưa có đơn giá và thông báo email đã xác minh <br> - Cấu hình kiểm thử CI các hợp đồng chất lượng offline và đóng gói bản Release trên GitHub | 15/10/2026 | 15/10/2026 | `docs/operations/ci-quality-build.vi.md` <br> `docs/operations/provider-call-journal.vi.md` |
| 6 | - Đánh giá mô hình chi phí đơn vị (unit economics), kiểm tra cơ chế khôi phục dữ liệu lịch sử & chạy lại crawl giới hạn (`bounded recrawls`) <br> - Họp nhóm **StartUp** tổng kết giai đoạn MVP 1 và thảo luận hướng phát triển sang bài toán theo dõi thương hiệu doanh nghiệp | 16/10/2026 | 16/10/2026 | `docs/operations/business-model-and-pricing.vi.md` <br> `docs/operations/data-recovery.vi.md` |

### Kết quả đạt được tuần 5:

* Hoàn thiện bộ tính năng nghiên cứu & theo dõi chủ đề hoàn chỉnh: nhập hàng loạt URL (TXT/Excel), theo dõi từ khóa theo lịch (`Topic Follow`), dự toán ngân sách trước khi chạy, so sánh & tổng hợp bằng chứng nhiều hội thoại và tái sử dụng kết quả AI để giảm chi phí token.
* Xây dựng hoàn chỉnh bộ công cụ đánh giá chất lượng tiếng Việt (62 Python evaluation tests), hỗ trợ gán nhãn nguồn offline, chấm cặp kết quả tổng hợp, xuất dữ liệu trace-verified và phát hiện rò rỉ tập kiểm thử.
* Đưa vào vận hành bảng điều khiển thống kê ECharts, nhật ký ghi nhận chi phí gọi AI provider (`Provider Call Journal`) và xác minh ổn định vòng đời Hangfire + semantic worker.
* Hoàn tất báo cáo rà soát độ sẵn sàng sản phẩm (Product Readiness Audit), xác định rõ các điểm cần nâng cấp cho giai đoạn doanh nghiệp (Enterprise).
