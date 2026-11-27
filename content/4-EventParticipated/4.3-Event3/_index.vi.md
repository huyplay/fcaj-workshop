---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam”

### Thông Tin Sự Kiện

- **Thời gian:** Thứ 6 ngày 02/10/2026
- **Địa điểm:** Văn phòng AWS Việt Nam, tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh
- **Đơn vị tổ chức:** AWS First Cloud Journey AI × Amazon
- **Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Tạo cơ hội hiếm có để cộng đồng sinh viên và kỹ sư công nghệ Việt Nam trực tiếp lắng nghe **Dr. Werner Vogels (VP & CTO at Amazon)** chia sẻ về hành trình xây dựng Amazon/AWS, tương lai của Cloud và Trí tuệ nhân tạo.
- Truyền cảm hứng về tư duy kỹ sư phần mềm hiện đại: cách thiết kế hệ thống phân tán bền bỉ, hướng về khách hàng và thích ứng với kỷ nguyên AI.

### Danh Sách Diễn Giả & Điều Phối

- **Dr. Werner Vogels** – Vice President & Chief Technology Officer (VP & CTO), Amazon
- **Anh Nguyễn Gia Hưng** – Solutions Architect Manager, AWS Vietnam
- **Chị Mỹ Nguyễn** – Senior Prototyping Architect, AWS Vietnam

### Nội Dung Nổi Bật

#### 1. Quá trình hình thành và tiến hóa kiến trúc của Amazon & AWS
- Chia sẻ câu chuyện phát triển từ một hệ thống thương mại điện tử đơn khối (monolith) sang kiến trúc hướng dịch vụ phân tán quy mô toàn cầu và sự ra đời của AWS.
- Những bài học cốt lõi về văn hóa **"It's Still Day 1"**, tư duy làm ngược từ nhu cầu khách hàng (*Working Backwards*) và không ngừng đơn giản hóa hạ tầng cho lập trình viên.

#### 2. Tư duy xây dựng hệ thống & cấu trúc kiến trúc bền vững
- Cách thiết kế hệ thống có khả năng chịu lỗi (resilience), kiểm soát bán kính ảnh hưởng khi có sự cố (blast radius), triển khai theo từng giai đoạn và quan sát được hành vi hệ thống (observability).
- Nhấn mạnh tầm quan trọng của việc chọn kiến trúc phù hợp đúng bài toán thay vì chạy theo độ phức tạp không cần thiết, đi kèm tinh thần **"You build it, you run it"**.

#### 3. Các vấn đề thực tiễn và tương lai của AI tại Việt Nam
- Thảo luận thẳng thắn về các thách thức khi đưa AI vào sản phẩm thực: chất lượng dữ liệu, độ tin cậy, kiểm soát chi phí, bảo mật và trách nhiệm kỹ sư khi AI hỗ trợ lập trình và ra quyết định.
- Góc nhìn lạc quan về cơ hội của thế hệ kỹ sư trẻ Việt Nam trong việc tận dụng hạ tầng Cloud & AI toàn cầu để giải quyết các bài toán địa phương và vươn ra quốc tế.

### Những Gì Học Được

- **Kiến trúc tốt phải bắt nguồn từ vấn đề thực của người dùng:** Không nên chia nhỏ microservice hay thêm dịch vụ phức tạp chỉ để "đẹp sơ đồ" khi chưa có nhu cầu thực tế.
- **Độ tin cậy được xây dựng từ kỷ luật vận hành:** Mọi thành phần đều có thể lỗi (*Everything fails, all the time*), vì vậy cần thiết kế checkpoint, retry có giới hạn, kiểm thử phục hồi và cơ chế rollback rõ ràng.
- **Vai trò của kỹ sư trong kỷ nguyên AI:** AI là công cụ khuếch đại năng lực, nhưng kỹ sư vẫn phải nắm chắc nền tảng hệ thống, hiểu rõ ranh giới dữ liệu và chịu trách nhiệm kiểm chứng đầu ra.

### Ứng Dụng Vào Công Việc

- Ngay sau sự kiện (ngày 03–04/10/2026), mình cùng nhóm **StartUp** chốt kiến trúc **Modular Monolith** cho **BrandTracker** (`ADR-01`), chỉ tách biệt ranh giới module rõ ràng thay vì phức tạp hóa sớm bằng nhiều microservice rời rạc.
- Áp dụng tư duy *"Everything fails"* vào toàn bộ pipeline crawl & phân tích của **BrandTracker**: xây dựng checkpoint từng trang, `SourceGovernor` cooldown, `Fenced Crawl Recovery`, kiểm thử backup/restore SQL và cơ chế tự động rollback ECS (`scripts/ecs_rollout.py`).
- Luôn kiểm chứng độc lập đầu ra của AI bằng `EvidenceSpan` trích dẫn gốc và bộ kiểm thử tự động thay vì tin tuyệt đối vào kết quả mô hình.

### Trải Nghiệm Trong Sự Kiện

Được tham dự buổi Fireside Chat cùng **Dr. Werner Vogels** — một trong những kiến trúc sư trưởng của điện toán đám mây hiện đại — cùng phần dẫn dắt gần gũi của anh Nguyễn Gia Hưng và chị Mỹ Nguyễn (AWS Vietnam) là một trong những kỷ niệm đáng nhớ nhất kỳ OJT của mình. Sự kiện diễn ra ngay trước thời điểm mình khởi tạo commit đầu tiên cho dự án **BrandTracker**, giúp mình có được nền tảng tư duy kiến trúc cực kỳ vững chắc.

#### Một số hình ảnh khi tham gia sự kiện

![Check-in tại sự kiện Fireside Chat with Dr. Werner Vogels ngày 02/10/2026 tại Văn phòng AWS Việt Nam](/images/4-EventParticipated/4.3-Event3/event3-checkin.jpg)

> Buổi trò chuyện cùng **Dr. Werner Vogels** đã thay đổi sâu sắc cách mình nhìn nhận về thiết kế hệ thống: luôn ưu tiên sự đơn giản có chủ đích, khả năng chịu lỗi thực tế và lấy giá trị mang lại cho người dùng làm trung tâm.
