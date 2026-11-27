---
title: "Worklog Tuần 8"
date: 2026-11-08
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tái cấu trúc mã nguồn sang nhận diện **BrandTracker** (`backend/`, `frontend/`, `infra/`, `docs/`), vá lỗ hổng dependency bảo mật và chuẩn hóa môi trường Docker + SQL Server 2022.
* Triển khai trọn bộ **CRM Native**, **Brand Identity + Collection Snapshot**, hợp nhất 5 phân hệ UI và hệ thống cô lập quyền **Workspace C01 / C02a / C02b**.
* Xây dựng **Phòng lab dữ liệu bằng chứng (Evidence Data Lab) 2D/WebGL 3D**, luồng ghim & sàng lọc bình luận trước khi gọi AI và cơ chế điều phối nguồn **Source Governor** kèm nghiệm thu tự động.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2–3 | - **Thực hành:** Tái cấu trúc toàn bộ repository sang **BrandTracker** (`backend/`, `frontend/`, `infra/`, `docs/`), giữ tương thích assembly & migration cũ <br> - Nâng cấp `System.Security.Cryptography.Pkcs` lên `10.0.13` xử lý triệt để cảnh báo bảo mật NuGet (GHSA-846f-f764-76mx) <br> - Thiết lập stack Docker local (SQL Server 2022 + .NET API + healthcheck + volume Data Protection) | 02/11/2026 | 03/11/2026 | `docs/operations/brandtracker-rename-migration.vi.md` <br> `docs/operations/local-macos.vi.md` |
| 4 | - **Thực hành:** Triển khai **CRM Native** (`Brand`, `Case`, `Action`, `Evidence`, `Activity`) lưu SQL theo tài khoản có revision & chống ghi trùng <br> - Triển khai **Brand Identity** (hồ sơ tên chuẩn/alias, matcher giải thích từ khóa, xem trước truy vấn) và **Collection Snapshot (`KW-06`)** khóa plan bất biến cho live worker | 04/11/2026 | 04/11/2026 | `docs/architecture/brandtracker-native-crm-qc-2026-11-07.vi.md` <br> `docs/architecture/brandtracker-brand-identity-qc-2026-11-07.vi.md` |
| 5–6 | - Phối hợp với **Vương Quốc Khánh (Frontend)** hợp nhất toàn bộ 5 phân hệ giao diện (**Thương hiệu → Theo dõi & thu thập → Phản hồi → Phân tích → Vấn đề & hành động**), đồng bộ trạng thái loading/motion (UI05) và dựng lại màn hình Monitor (UI6) <br> - Viết bộ kiểm thử trình duyệt (Playwright Chromium) cho luồng CRM thật & UI surfaces | 05/11/2026 | 06/11/2026 | `docs/architecture/brandtracker-ui-consolidation-qc-2026-11-07.vi.md` <br> `docs/architecture/brandtracker-enterprise-ui5-qc-2026-11-07.vi.md` |
| 7 | - **Thực hành (07/11 – 31 commits):** Triển khai toàn bộ chuỗi phân quyền thương mại **Workspace C01 & C02a**: <br>&emsp; + Cấp phát workspace mặc định cho chủ tài khoản, tuần tự hóa chỉnh sửa đồng thời <br>&emsp; + Thực thi grant/admission/revoke cho kho hội thoại, khôi phục truy cập dữ liệu crawl cũ có kiểm duyệt và chạy native browser search trong Docker <br> - Chạy nghiệm thu đạt **725/725 .NET/SQL tests** (0 skip) | 07/11/2026 | 07/11/2026 | `docs/architecture/brandtracker-project-audit-2026-11-07.vi.md` <br> `docs/architecture/brandtracker-commercial-c01-qc-2026-11-07.vi.md` |
| CN | - **Thực hành (08/11 – 40 commits):** <br>&emsp; + Hoàn tất **Workspace C02b** cho crawl & background AI jobs (cô lập kết quả và chặn AI sau khi thu hồi quyền) <br>&emsp; + Phối hợp với **Nguyễn Hữu Huy Hoàng (AI)** xây dựng **Evidence Data Lab (2D & WebGL 3D self-hosted)**: tải nhãn người duyệt theo thương hiệu, tìm điểm & điều hướng camera 3D, ghim bình luận gốc đưa sang tab Sàng lọc → chốt snapshot trước khi gọi AI và bắt buộc trích dẫn bằng chứng đã duyệt (`approved anchor citations`) <br>&emsp; + Triển khai **Source Governor** (SQL cooldown bền vững theo nguồn, theo dõi sức khỏe nguồn) và bảo toàn provenance vị trí quan sát native search | 08/11/2026 | 08/11/2026 | `docs/architecture/brandtracker-commercial-c02b-analysis-qc-2026-11-08.vi.md` <br> `docs/architecture/brandtracker-evidence-lab-qc-2026-11-08.vi.md` <br> `docs/architecture/brandtracker-source-governor-qc-2026-11-08.vi.md` |

### Kết quả đạt được tuần 8:

* Hoàn tất tái cấu trúc sạch sẽ toàn bộ repo **BrandTracker**, xử lý 0 cảnh báo lỗ hổng NuGet và vận hành ổn định môi trường Docker local (SQL Server 2022 + .NET API).
* Bàn giao đồng loạt các phân hệ trọng tâm: **CRM Native**, **Brand Identity & Collection Snapshot**, **Workspace Isolation (C01/C02a/C02b)**, **5 phân hệ UI hợp nhất** và **Source Governor** chống vượt giới hạn nguồn.
* Xây dựng thành công **Phòng lab dữ liệu bằng chứng 2D/WebGL 3D** cho phép trực quan hóa cây bình luận, gán/lưu nhãn người duyệt, ghim bằng chứng gốc và ép AI chỉ tổng hợp trên snapshot đã được phê duyệt.
* Đạt mốc kiểm thử tích hợp **792/792 .NET/SQL tests pass (0 skip)** cùng hệ thống browser QC xác minh trực tiếp trên API & SQL thật.
