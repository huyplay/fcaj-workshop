---
title: "Event 4"
date: 2026-10-24
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch “Meetup First Cloud AI Journey – 24/10/2026”

### Thông Tin Sự Kiện

- **Thời gian:** 09:00 – 12:00, Thứ 7 ngày 24/10/2026
- **Địa điểm:** Văn phòng AWS Việt Nam, tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh
- **Đơn vị tổ chức:** AWS Study Group (First Cloud AI Journey)
- **Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Mang đến góc nhìn thực chiến từ các Tech Lead, kỹ sư doanh nghiệp và AWS Community Builder về những bài toán sản phẩm thật trên AWS Cloud & AI Agent.
- Chia sẻ kiến trúc chuyên sâu qua **5 session kỹ thuật liên tiếp**: Voice AI thời gian thực, quản trị đa tài khoản AWS, tự động hóa bảo mật/pentest, nền tảng Amazon Bedrock AgentCore và vận hành AI Agent 24/7 với Kiro Crew.
- Tạo không gian hỏi đáp kỹ thuật trực tiếp và kết nối giữa sinh viên với các chuyên gia trong ngành.

### Danh Sách Diễn Giả

- **Anh Kiệt Trần** – Revve AI (*Session 1: Vietnamese Voice-AI Contact Center on AWS*)
- **Anh Long Huỳnh** – Styl Solution (*Session 2: AWS Resource Access Manager*)
- **Anh Thịnh Nguyễn** – Styl Solution (*Session 3: AWS Pentest with AWS Continuum / Security Agent*)
- **Anh Xuân An** – Leader AWS Student Builder Group HCMUTE (*Session 4: Amazon Bedrock AgentCore*)
- **Anh Khoa Kiều** – Tech Lead ACB & **Anh Nghi Danh** – AWS Community Builder (*Session 5: Kiro Crew*)

### Nội Dung Nổi Bật

#### Session 1: Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS (Anh Kiệt Trần – Revve AI)
- Phân tích kiến trúc tổng đài Voice AI trên AWS với trọng tâm là bài toán **giảm độ trễ đầu-cuối xuống ~1,8 giây** để hội thoại tự nhiên, mượt mà.
- Phần **live demo** AI gọi điện trực tiếp phỏng vấn sơ tuyển vị trí Cloud Engineer bằng tiếng Việt cho thấy độ tự nhiên và khả năng xử lý ngắt lời rất ấn tượng.

#### Session 2: AWS Resource Access Manager (Anh Long Huỳnh – Styl Solution)
- Cách chia sẻ tài nguyên an toàn giữa nhiều tài khoản trong **AWS Organizations** thông qua **AWS RAM**.
- Lợi ích thực tiễn: tiết kiệm chi phí hạ tầng dùng chung, gom cụm quản trị mạng (VPC/Subnet/Transit Gateway) và kết hợp chặt chẽ giữa **IAM Policy** với **Service Control Policy (SCP)** để kiểm soát trần quyền hạn tuyệt đối.

#### Session 3: AWS Pentest with AWS Continuum / Security Agent (Anh Thịnh Nguyễn – Styl Solution)
- Đưa kiểm thử bảo mật vào sớm ngay từ quy trình phát triển (Shift-Left Security): tự động review mã **Terraform** gắn trực tiếp vào GitLab/GitHub Pull Request để bắt lỗi cấu hình hạ tầng trước khi merge.
- Ứng dụng **Security Agent** đóng vai người dùng thật thực hiện pentest tự động trên môi trường SIT/UAT trước khi đưa lên production.

#### Session 4: Amazon Bedrock AgentCore (Anh Xuân An – Leader AWS Student Builder Group HCMUTE)
- Tổng quan hai trụ cột quan trọng khi đưa AI Agent lên production với **Amazon Bedrock AgentCore**:
  - **Agent Runtime:** chạy cô lập trên **MicroVM / EC2 Spot** giúp tối ưu mạnh chi phí vận hành mà vẫn bảo đảm tính cô lập phiên chạy.
  - **Memory System:** phân tầng rõ ràng giữa **Short-term Memory** (đồng bộ cho phiên hiện tại) và **Long-term Memory** (bất đồng bộ để trích xuất ngữ cảnh sâu dài hạn về người dùng).

#### Session 5: Kiro Crew (Anh Khoa Kiều – Tech Lead ACB & Anh Nghi Danh – AWS Community Builder)
- Session tâm đắc nhất của buổi meetup xoay quanh bài toán vận hành **AI Agent chạy 24/7** hỗ trợ review code và giám sát hệ thống, cùng phần hỏi đáp kỹ thuật cực kỳ sâu:
  - **Tạo Artifacts tự động:** cào dữ liệu việc làm thực tế và dựng biểu đồ thống kê trực quan ngay trong khung chat.
  - **Quản trị Context Window:** cơ chế **Auto Compact** khi ngữ cảnh chạm ngưỡng **70–90%** và tính năng **Break down context** để kiểm tra chi tiết lượng token tiêu thụ của từng thành phần.
  - **Quản lý Memory & Guardrails:** định kỳ dọn dẹp memory cũ tránh phình chi phí, đồng thời thiết lập lớp chặn bảo mật ngăn AI tự ý xóa hạ tầng hoặc làm lộ secret/credential máy chủ.

### Những Gì Học Được

- **Kiến trúc AI production xoay quanh độ trễ, bộ nhớ và chi phí:** Dù là Voice AI (~1,8s), AgentCore hay Kiro Crew, điểm quyết định khả năng vận hành thực tế luôn là kiểm soát context/memory, cô lập runtime và đo chi phí token cụ thể.
- **Bảo mật hạ tầng phải được tự động hóa từ sớm (Shift-Left):** Kết hợp IAM + SCP, review IaC tự động trên PR và thiết lập Guardrails chống lộ secret/xóa tài nguyên là yêu cầu bắt buộc.
- **Kỹ năng giao lưu chủ động:** Việc đặt câu hỏi sâu sau buổi chia sẻ giúp mình học được rất nhiều kinh nghiệm xử lý sự cố ngoài thực tế mà tài liệu không viết hết.

### Ứng Dụng Vào Công Việc

- Áp dụng tư duy **Shift-Left Security & IaC Validation** vào dự án **BrandTracker**: kiểm tra `cfn-lint` đạt 0 lỗi cho `infra/aws/cloudformation-commercial.yaml`, tách bạch quyền IAM execution/task role và dùng AWS Container Credentials tạm thời thay cho static keys (`IAM-01`).
- Áp dụng tư duy kiểm soát **Context & Guardrails** vào pipeline AI của **BrandTracker**: giới hạn chặt số hội thoại/bình luận đưa vào prompt, giữ trích dẫn nguồn gốc chống prompt injection và lưu `Provider Call Journal` theo dõi mức tiêu thụ token.
- Tìm hiểu sâu hơn về **Amazon Bedrock AgentCore**, tạo tiền đề vững chắc để tiếp thu trọn vẹn buổi Workshop chuyên sâu ngày 14/11.

### Trải Nghiệm Trong Sự Kiện

Sáng thứ Bảy tại lầu 26 Bitexco thực sự là một trải nghiệm đầy năng lượng và đọng lại rất nhiều "chất xám". Chỉ trong 3 tiếng (09:00 – 12:00), mình được tiếp cận liên tiếp 5 chủ đề kỹ thuật cập nhật từ các diễn giả doanh nghiệp và có cơ hội trò chuyện, chụp ảnh lưu niệm trực tiếp cùng anh **Khoa Kiều** (Tech Lead ACB) và các anh em builder trong cộng đồng FCAJ.

#### Một số hình ảnh khi tham gia sự kiện

![Chụp ảnh giao lưu cùng diễn giả Khoa Kiều (Tech Lead ACB) và các anh em builders tại Meetup FCAJ ngày 24/10/2026](/images/4-EventParticipated/4.4-Event4/event4-checkin.jpg)

> Buổi Meetup ngày 24/10 không chỉ mở rộng kiến thức thực chiến về AWS Security và Production AI Agents mà còn tiếp thêm cho mình sự tự tin trong việc chủ động kết nối, đặt câu hỏi kỹ thuật và hoàn thiện kiến trúc bảo mật cho **BrandTracker**.
