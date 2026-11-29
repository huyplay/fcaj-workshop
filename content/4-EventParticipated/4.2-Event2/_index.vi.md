---
title: "Event 2"
date: 2026-09-29
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch “AWS Cloud & AI Day 2026: HCMC Watch Party”

### Thông Tin Sự Kiện

- **Thời gian:** Thứ 3 ngày 29/09/2026
- **Địa điểm:** Văn phòng AWS Việt Nam, tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh
- **Đơn vị tổ chức:** AWS Việt Nam & AWS Study Group (First Cloud AI Journey)
- **Vai trò:** Người tham dự (Attendee)

### Mục Đích Của Sự Kiện

- Kết nối cộng đồng Cloud & AI Builders tại TP.HCM (hơn 300 người tham dự) theo dõi trực tiếp chuỗi Keynote và phiên chia sẻ từ sự kiện **AWS Cloud & AI Day 2026** tổ chức tại Hà Nội.
- Cập nhật xu hướng công nghệ trọng tâm của AWS năm 2026: **Agentic AI**, **Data Foundation** và chiến lược hiện đại hóa hạ tầng Cloud cho doanh nghiệp.
- Tổ chức thảo luận trực tiếp ("bàn tròn kỹ thuật") cùng các Solution Architect và lập trình viên tại điểm cầu TP.HCM để mổ xẻ bài toán triển khai thực tế.

### Danh Sách Diễn Giả

- **Các lãnh đạo cấp cao và chuyên gia AWS** trình bày trực tiếp từ điểm cầu Keynote Hà Nội
- **Các Solution Architect, kỹ sư và cộng đồng AWS Study Group** điều phối phiên thảo luận tại Văn phòng AWS TP.HCM

### Nội Dung Nổi Bật

#### 1. Làn sóng Agentic AI trên AWS
- Chuyển dịch từ các chatbot hỏi-đáp đơn thuần sang hệ thống **Agentic AI** có khả năng lập kế hoạch, gọi công cụ (tools), truy vấn dữ liệu doanh nghiệp và phối hợp nhiều bước tự động.
- Nhấn mạnh vai trò của kiểm soát quyền hạn, khả năng kiểm chứng (auditability) và giữ con người trong vòng duyệt (human-in-the-loop) cho các nghiệp vụ quan trọng.

#### 2. Bài toán nền tảng dữ liệu (Data Foundation)
- AI chỉ mạnh khi dữ liệu đầu vào sạch, có nguồn gốc rõ ràng và được quản trị phân quyền chặt chẽ.
- Các nguyên tắc xây dựng Data Foundation kết hợp cơ sở dữ liệu quan hệ (SQL) cho dữ liệu nghiệp vụ chuẩn hóa cùng kho lưu trữ đối tượng (Amazon S3) cho tệp tin/dữ liệu phi cấu trúc quy mô lớn.

#### 3. Chiến lược hiện đại hóa Cloud & Thảo luận thực chiến tại chỗ
- Trong các giờ nghỉ và phiên thảo luận tại điểm cầu TP.HCM, cộng đồng builder cùng các Solution Architect đã mổ xẻ hai câu hỏi thực tế nhất:
  - **Làm sao đưa AI Agent từ bản thử nghiệm (PoC) vào vận hành production an toàn?**
  - **Làm sao tối ưu chi phí Cloud & chi phí token AI** khi lưu lượng người dùng tăng?

### Những Gì Học Được

- **Data Foundation là điều kiện tiên quyết của AI:** Trước khi chọn mô hình AI lớn hay phức tạp, phải xây dựng chuẩn dữ liệu sạch, lưu vết nguồn gốc (lineage) và cơ chế phân quyền rõ ràng.
- **Tối ưu chi phí ngay từ khâu kiến trúc:** Cần phân tầng mô hình AI (dùng model nhỏ cho tác vụ phân loại/lọc, model lớn cho tổng hợp phức tạp), tái sử dụng kết quả hợp lệ (caching/reuse) và kiểm soát ngân sách chặt chẽ.
- **Sức mạnh của thảo luận trực tiếp:** Tham gia Watch Party không chỉ để nghe Keynote mà còn để đặt câu hỏi, phản biện và mở rộng góc nhìn thực chiến cùng các anh chị Solution Architect.

### Ứng Dụng Vào Công Việc

- Định hướng kiến trúc dữ liệu cho **BrandTracker**: giữ SQL Server làm nguồn chuẩn (`system of record`) cho bằng chứng gốc, trạng thái kiểm duyệt và quyền workspace, đồng thời thiết kế bổ sung Amazon S3 cho ảnh/file/báo cáo lớn.
- Thiết kế cơ chế **AI Result Reuse** (tái sử dụng kết quả phân tích khi dữ liệu không đổi) và dự toán chi phí phân tầng Amazon Bedrock (90% Haiku + 10% Sonnet) để tối ưu ngân sách pilot cho nhóm **StartUp**.
- Thảo luận ngay tại sự kiện cùng đồng đội **Vương Quốc Khánh (Frontend)** về định hướng sản phẩm và giao diện phân tích cho nhóm.

### Trải Nghiệm Trong Sự Kiện

Watch Party tại Văn phòng AWS TP.HCM diễn ra rất chỉn chu, ấm cúng và đầy nhiệt huyết suốt cả ngày dài. Mình và bạn cùng nhóm **Vương Quốc Khánh** đã có dịp vừa theo dõi trọn vẹn các bài Keynote chất lượng từ Hà Nội, vừa giao lưu trực tiếp với hơn 300 anh em builder Sài Gòn về các kiến trúc AI & Cloud thực tiễn.

#### Một số hình ảnh khi tham gia sự kiện

![Check-in với thẻ tham dự AWS Cloud & AI Day 2026 tại Văn phòng AWS TP.HCM](/images/4-EventParticipated/4.2-Event2/event2-checkin.jpg)

![Tham dự HCMC Watch Party cùng thành viên nhóm StartUp – Vương Quốc Khánh](/images/4-EventParticipated/4.2-Event2/event2-watchparty.jpg)

> Sự kiện **AWS Cloud & AI Day 2026: HCMC Watch Party** đã củng cố nền tảng tư duy về **Data Foundation**, **Agentic AI** và tối ưu chi phí Cloud — những yếu tố trở thành xương sống cho dự án **BrandTracker** của nhóm mình.
