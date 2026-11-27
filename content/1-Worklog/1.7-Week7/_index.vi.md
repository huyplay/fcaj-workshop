---
title: "Worklog Tuần 7"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Hoàn thiện tài liệu **Phạm vi sản phẩm BrandTracker**, bản đồ **13 luồng chức năng doanh nghiệp B2C** và hợp đồng API cho phân hệ **CRM Native**.
* Thiết kế chi tiết hồ sơ nhận diện thương hiệu (**Brand Identity & Alias Matcher**), bộ kiểm chứng thực tế (AWS / FPT Software / FPT University) và cơ chế **Collection Snapshot** bất biến.
* Thiết kế mô hình cô lập quyền theo **Workspace (C01, C02a, C02b)** và quy hoạch lại 5 phân hệ giao diện + **Phòng lab dữ liệu bằng chứng (Evidence Data Lab)** trước khi bước vào sprint triển khai lớn ở Tuần 8.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Soạn thảo đặc tả phạm vi sản phẩm **BrandTracker** và **Bản đồ chức năng enterprise (13 flow)**: <br>&emsp; + Luồng đích: Chọn đối tượng → Thu gom hội thoại → Lọc & gán nhãn → Phân tích vấn đề/bằng chứng/phản chứng → Tạo Case CRM & hành động → Đo kết quả xử lý <br>&emsp; + Quy định hợp đồng API chỉ nhận `mode: "feedback"`, bắt buộc `focus` thương hiệu hợp lệ và tách biệt `observation` khỏi `hypothesis` (đề xuất) | 26/10/2026 | 26/10/2026 | `docs/product/brandtracker-product-scope.vi.md` <br> `docs/product/brandtracker-enterprise-functional-blueprint.vi.md` |
| 3 | - Thiết kế schema SQL & đặc tả **API CRM v1**: <br>&emsp; + Thực thể `Brand`, `Case` (vấn đề), `Action` (hành động), `Evidence`, `Activity` gắn chặt với chủ sở hữu (`owner`) <br>&emsp; + Cơ chế `revision` chống ghi đè đồng thời (optimistic concurrency) và `idempotency key` chống tạo trùng khi mất kết nối mạng | 27/10/2026 | 27/10/2026 | `docs/architecture/brandtracker-crm-api.v1.md` |
| 4 | - Thiết kế **Hồ sơ nhận diện thương hiệu (`Brand Identity API v1`)** và **Collection Snapshot (`KW-06`)**: <br>&emsp; + Hỗ trợ tên chuẩn, alias, ngữ cảnh loại trừ tên trùng, xem trước truy vấn theo từng mạng xã hội <br>&emsp; + Xây dựng bộ mẫu kiểm chứng với 3 thương hiệu thực tế: **AWS**, **FPT Software** và **FPT University** | 28/10/2026 | 28/10/2026 | `docs/architecture/brandtracker-brand-identity-api.v1.md` <br> `docs/design/brand-keywords-aws-fpt.vi.md` |
| 5 | - Thiết kế mô hình phân quyền & cách ly dữ liệu **Workspace (C01, C02a, C02b)**: <br>&emsp; + `C01`: Workspace mặc định theo tài khoản và backfill dữ liệu CRM <br>&emsp; + `C02a/C02b`: Cấp quyền (`grant`), tiếp nhận (`admission`), thu hồi quyền (`revoke`) trên hội thoại, crawl job và phân tích AI chạy nền | 29/10/2026 | 29/10/2026 | `docs/architecture/brandtracker-workspace-api.v1.md` <br> `docs/architecture/brandtracker-content-access-api.v1.md` |
| 6 | - Quy hoạch kiến trúc 5 phân hệ giao diện thống nhất (**Thương hiệu → Theo dõi & thu thập → Phản hồi → Phân tích → Vấn đề & hành động**) cùng **Vương Quốc Khánh (Frontend)** <br> - Lập kế hoạch kỹ thuật cho **Phòng lab dữ liệu bằng chứng 2D/3D (Evidence Data Lab)**, luồng ghim/sàng lọc phản hồi sang AI cùng **Nguyễn Hữu Huy Hoàng (AI)** và chốt backlog chi tiết cho Tuần 8 | 30/10/2026 | 30/10/2026 | `docs/plans/2026-11-07-ui-consolidation-brand-keywords.vi.md` <br> `docs/plans/2026-11-07-enterprise-public-feedback-roadmap.vi.md` |

### Kết quả đạt được tuần 7:

* Hoàn thiện bộ đặc tả sản phẩm & kiến trúc đầy đủ cho **BrandTracker** (phạm vi sản phẩm, 13 luồng chức năng doanh nghiệp, roadmap theo các cổng nghiệm thu dữ liệu).
* Chốt toàn bộ hợp đồng API & schema SQL cho 4 phân hệ lớn: **Native CRM**, **Brand Identity & Collection Snapshot**, **Workspace Access Control (C01/C02)** và **Evidence Data Lab**.
* Chuẩn bị xong bộ kiểm chứng từ khóa nhận diện thương hiệu (AWS, FPT Software, FPT University) và kế hoạch phân công chi tiết cho cả 3 thành viên nhóm **StartUp**, sẵn sàng cho đợt triển khai tổng lực ở Tuần 8.
