---
title: "Worklog Tuần 2"
date: 2026-09-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Nắm vững các dịch vụ cốt lõi về mạng, lưu trữ và cơ sở dữ liệu trên AWS: **Amazon VPC**, **Amazon S3**, **Amazon RDS** và tư duy kiến trúc 2 Availability Zones (Multi-AZ).
* Làm quen với container hóa bằng **Docker**, Amazon ECR/ECS và quy trình CI/CD cơ bản trên GitHub Actions.
* Tham dự sự kiện **Kickoff FCAJ Buildrathon 2026 (Season 01)** tại Văn phòng AWS Việt Nam để cập nhật tư duy thiết kế AI Agent thực chiến.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu mạng trên AWS với **Amazon VPC**: <br>&emsp; + CIDR block, Public/Private Subnet, Route Table <br>&emsp; + Internet Gateway, NAT Gateway, Network ACL vs Security Group <br>&emsp; + VPC Endpoints (Gateway Endpoint & Interface Endpoint / PrivateLink) | 21/09/2026 | 21/09/2026 | <https://cloudjourney.awsstudygroup.com/> <br> AWS VPC Documentation |
| 3 | - **Thực hành:** <br>&emsp; + Thiết kế và dựng mô hình VPC chuẩn 2 AZ gồm Public Subnet và Private Subnet <br>&emsp; + Cấu hình Route Table, IGW, NAT Gateway và kiểm thử kết nối ra Internet từ Private Subnet | 22/09/2026 | 22/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu **Amazon S3** (Bucket Policy, Block Public Access, Versioning, Lifecycle, Encryption KMS/SSE-S3) và **Amazon RDS** (Single-AZ vs Multi-AZ, Automated Backups, Parameter Group) <br> - **Thực hành:** Tạo private S3 bucket, kiểm thử upload/download qua AWS CLI và khởi tạo RDS thử nghiệm | 23/09/2026 | 23/09/2026 | <https://cloudjourney.awsstudygroup.com/> <br> AWS S3 & RDS Docs |
| 5 | - Tìm hiểu **Docker**, **Amazon ECR**, **Amazon ECS Fargate** và **GitHub Actions** phục vụ đóng gói & triển khai ứng dụng tự động <br> - **Thực hành:** Viết Dockerfile cơ bản, build/chạy container local với Docker Compose | 24/09/2026 | 24/09/2026 | AWS ECS Documentation <br> Docker Docs |
| 6 | - Khảo sát bài toán phân tích nỗi đau khách hàng (Customer Pain Point Discovery) từ dữ liệu mạng xã hội <br> - Phân tích sản phẩm tham chiếu **GummySearch** (Audience Builder, Intent-Based AI Search, Noise Filtering) cùng nhóm **StartUp** | 25/09/2026 | 25/09/2026 | Tài liệu nghiên cứu nội bộ nhóm StartUp |
| 7 | - **Tham dự sự kiện:** **Kickoff FCAJ Buildrathon 2026 (Season 01)** tại Văn phòng AWS Việt Nam (300+ builders) <br> - Theo dõi Talkshow **"The Thinking Behind Building The Bot"** đồng hành cùng CMC Global: <br>&emsp; + Tư duy thiết kế kiến trúc AI Agent thực chiến & tối ưu AI Agent trong doanh nghiệp <br>&emsp; + Giải mã các thử thách/bài test kỹ thuật cùng chuyên gia <br>&emsp; + Giao lưu, kết nối cộng đồng AWS Study Group và đội ngũ HR CMC Global | 26/09/2026 | 26/09/2026 | Sự kiện FCAJ Buildrathon 2026 – Văn phòng AWS Việt Nam |

### Kết quả đạt được tuần 2:

* Tự dựng được kiến trúc mạng VPC 2 AZ hoàn chỉnh (Public/Private Subnets, IGW, NAT Gateway, Security Groups) và nắm rõ vai trò của VPC Endpoints trong việc bảo mật lưu lượng nội bộ tới S3/Bedrock.
* Nắm vững cơ chế bảo mật private bucket trên S3, mô hình Multi-AZ của RDS và thao tác đóng gói ứng dụng bằng Docker/Docker Compose.
* Hoàn thành bản phân tích mô hình tham chiếu **GummySearch**, rút ra bài toán cốt lõi là lọc nhiễu (noise filtering) và phát hiện vấn đề khách hàng kèm bằng chứng gốc.
* Tiếp thu tư duy xây dựng AI Agent thực chiến từ sự kiện **Kickoff FCAJ Buildrathon 2026** và định hình rõ hơn định hướng ứng dụng AI vào sản phẩm của nhóm **StartUp**.
