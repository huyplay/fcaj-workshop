---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài thu hoạch “AWS First Cloud AI Journey Workshop: Strands Agents SDK & Amazon Bedrock AgentCore”

### Thông Tin Sự Kiện

- **Thời gian:** Thứ 7 ngày 14/11/2026
- **Địa điểm:** Văn phòng AWS Việt Nam, tầng 26, tòa nhà Bitexco Financial Tower, TP. Hồ Chí Minh
- **Đơn vị tổ chức:** AWS First Cloud AI Journey (FCAJ)
- **Vai trò:** Người tham dự

### Mục Đích Của Sự Kiện

- Đi sâu vào hệ sinh thái xây dựng và vận hành **Production AI Agents trên AWS** với **Strands Agents SDK** và bộ dịch vụ **Amazon Bedrock AgentCore**.
- Làm rõ cơ chế xác thực/phân quyền bảo mật đầu-cuối cho Agent & MCP Client (**AgentCore Gateway & AgentCore Identity**) và kiến trúc quản lý bộ nhớ dài hạn/ngắn hạn (**AgentCore Memory**).
- Hướng dẫn thiết kế kiến trúc triển khai hoàn chỉnh cho AI Agent trên hạ tầng AWS Multi-AZ (VPC, ALB, ECS Fargate, Amazon Bedrock, DynamoDB, CloudWatch, IAM, Secrets Manager, Cost Optimization).

### Danh Sách Diễn Giả

- **Anh Khương Huỳnh (Khuong Huynh)** – Diễn giả AWS First Cloud AI Journey
- **Anh Bảo Nguyễn (Bao Nguyen)** – Diễn giả AWS First Cloud AI Journey

### Nội Dung Nổi Bật

#### 1. Xây dựng AI Agent với Strands Agents SDK
- Minh họa cách xây dựng AI Agent nhanh gọn bằng **Strands Agents SDK** nhúng trực tiếp bên trong ứng dụng (*"SDK inside your application"*).
- Ví dụ thực tế *"Where is my order?"*: kết nối trực tiếp giữa **Customer → Model + Order lookup tool**, giúp Agent tự suy luận khi nào cần gọi tool tra cứu đơn hàng và trả kết quả chính xác.

#### 2. Xác thực & Phân quyền trong Bedrock AgentCore Gateway và AgentCore Identity
- Giải quyết bài toán bảo mật khi **Agent / MCP Client** thực hiện các thao tác `List tools`, `Invoke tool`, `Search` tới nhiều dịch vụ đích khác nhau qua **4 bước chuẩn hóa**:
  1. **Retrieve workload Identity:** Lấy định danh workload của Agent.
  2. **Authorize ingress OAuth2 token:** Xác thực Inbound OAuth token (tích hợp **Amazon Cognito** / Identity Provider).
  3. **Get Workload access token:** Kết hợp workload identity + OAuth2 JWT để nhận Workload Access Token từ **AgentCore Identity**.
  4. **Exchange outbound token:** Đổi Workload Access Token sang Outbound OAuth Token để gọi tài nguyên đích an toàn.
- Vai trò của **AgentCore Identity:** cung cấp *Secure token vault*, *Token caching*, *Workload identity*, *OAuth2 authorizer* và *Resource credentials provider* — loại bỏ hoàn toàn việc hardcode credential trong mã nguồn Agent.

#### 3. Kiến trúc AgentCore Memory (Ngắn hạn & Dài hạn)
- Tách bạch rõ luồng xử lý đồng bộ (sync) và bất đồng bộ (async) để vừa đảm bảo tốc độ phản hồi vừa tích lũy hiểu biết sâu về người dùng:
  - **Short-term Memory (sync):** lưu trực tiếp `Chat Messages` và `Session State` từ `Events` của Agent Implementation, hỗ trợ `List Events` tức thì.
  - **Automatic Memory Extraction Module (async):** chạy bất đồng bộ trích xuất tri thức từ hội thoại ngắn hạn sang bộ nhớ dài hạn mà không làm chậm thời gian phản hồi của người dùng.
  - **Long-term Memory:** tổ chức theo nhiều chiến lược: **Semantic**, **User Preferences**, **Summarization**, **Episodic** và **Custom Strategy** (hỗ trợ cả **Batch API** để nạp dữ liệu trực tiếp), sau đó Agent truy xuất đồng bộ qua `Retrieve Memory Records`.

#### 4. Kiến trúc triển khai Production trên AWS (AWS Architecture)
- Mô hình triển khai chuẩn Multi-AZ cho ứng dụng **Strands Agent**:
  - **CI/CD & Container:** Dev đẩy image lên **Amazon ECR** → **Amazon ECS trên AWS Fargate** chạy trong **Private Subnets trải đều 2 Availability Zones**.
  - **Networking & Edge:** **Internet Gateway** + **Application Load Balancer (ALB)** ở lớp công khai; mỗi AZ có **NAT Gateway** riêng cho kết nối ra dịch vụ ngoài (**Tavily** cho tìm kiếm web, **LangFuse** cho AI observability/tracing).
  - **AI, Storage & Observability:** kết nối trực tiếp **Amazon Bedrock**, **Amazon DynamoDB** và **Amazon CloudWatch**.
  - **Security & Cost Optimization:** tách rõ cụm bảo mật (**AWS IAM**, **AWS Secrets Manager**) và quản trị chi phí (**AWS Cost Explorer**, **AWS Budgets**).

### Những Gì Học Được

- **Phân tách rõ tầng xác thực Ingress và Egress cho AI Agent:** Mô hình **AgentCore Gateway + AgentCore Identity** giúp kiểm soát quyền theo nguyên tắc ít đặc quyền nhất (least privilege) và quản lý tập trung token cho mọi MCP tool.
- **Thiết kế bộ nhớ bất đồng bộ (Async Memory Extraction):** Giúp Agent vừa phản hồi nhanh trong phiên hiện tại (Short-term) vừa cá nhân hóa dài hạn (Long-term) mà không nghẽn luồng chat.
- **Cách trình bày sơ đồ kiến trúc AWS chuyên nghiệp:** Bố cục 2 AZ, phân tầng Public/Private subnet, gom riêng khối Security (IAM, Secrets Manager) và Cost Optimization (Cost Explorer, Budgets) rất rõ ràng và chuẩn AWS Well-Architected.

### Ứng Dụng Vào Công Việc

- Trực tiếp áp dụng phong cách bố cục kiến trúc **2 AZ + khối Security & Monitoring/Cost tách riêng** vào bộ sơ đồ triển khai AWS của **BrandTracker** (`docs/architecture/diagrams/brandtracker-aws-architecture.drawio` hoàn thiện ngay Tuần 10: CloudFront + WAF → ALB → ECS Fargate 2 AZ + Cloud Map → RDS Multi-AZ + EFS + S3 + Bedrock PrivateLink + CloudWatch/Budgets).
- Đánh giá trung thực phạm vi sử dụng Bedrock cho **BrandTracker**: hiện tại ưu tiên tích hợp **Bedrock Converse API** cùng hệ thống SQL/retrieval sẵn có và xác thực bằng **ECS Task Role** (`IAM-01`), đồng thời giữ **Strands Agents SDK & Bedrock AgentCore** (Gateway/Memory) làm lộ trình mở rộng giai đoạn tiếp theo khi nâng cấp tính năng tự động điều tra thương hiệu.

### Trải Nghiệm Trong Sự Kiện

Buổi workshop ngày 14/11 là sự kiện chuyên sâu nhất về **Amazon Bedrock AgentCore** trong suốt kỳ OJT. Mình cùng bạn **Vương Quốc Khánh** (nhóm StartUp) đã theo dõi trọn vẹn các sơ đồ kỹ thuật sắc nét từ hai diễn giả **Khuong Huynh** và **Bao Nguyen**, tham gia trò chơi quiz kiểm tra kiến thức ngay tại phòng và có thêm rất nhiều cảm hứng để hoàn thiện sơ đồ kiến trúc AWS cho **BrandTracker** ngay tuần kế tiếp.

#### Một số hình ảnh khi tham gia sự kiện

![Check-in tham dự Workshop tại Văn phòng AWS cùng thành viên nhóm StartUp – Vương Quốc Khánh](/images/4-EventParticipated/4.5-Event5/event5-checkin.jpg)

![Slide: Building an agent with Strands Agents SDK](/images/4-EventParticipated/4.5-Event5/event5-strands-sdk.jpg)

![Slide: Authorization in Bedrock AgentCore Gateway & AgentCore Identity](/images/4-EventParticipated/4.5-Event5/event5-agentcore-gateway.jpg)

![Slide: Kiến trúc AgentCore Memory (Short-term, Automatic Extraction & Long-term Memory)](/images/4-EventParticipated/4.5-Event5/event5-agentcore-memory.jpg)

![Slide: Kiến trúc triển khai AWS Production 2 AZ cho Strands Agent (ECS Fargate, Bedrock, DynamoDB, CloudWatch, IAM, Budgets)](/images/4-EventParticipated/4.5-Event5/event5-aws-architecture.jpg)

![Hai diễn giả Khuong Huynh & Bao Nguyen kết thúc buổi Workshop AWS First Cloud AI Journey](/images/4-EventParticipated/4.5-Event5/event5-speakers.jpg)

> Workshop ngày 14/11 về **Strands Agents SDK & Amazon Bedrock AgentCore** đã ghép mảnh kiến thức cuối cùng về vận hành AI Agent ở quy mô production trên AWS — trở thành tài liệu tham chiếu trực tiếp cho thiết kế hạ tầng 2 AZ và định hướng phát triển tương lai của **BrandTracker**.
