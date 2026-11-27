---
title: "Worklog Tuần 1"
date: 2026-09-18
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Làm quen môi trường thực tập, nội quy và định hướng lộ trình **Cloud / AI / DevOps / Data** tại **First Cloud AI Journey (FCAJ)**.
* Thành lập nhóm **StartUp** (3 thành viên), thống nhất vai trò và quy trình làm việc nhóm trên GitHub.
* Nắm vững kiến thức nền tảng về điện toán đám mây AWS, quản trị danh tính IAM, quản lý chi phí (AWS Budgets) và dịch vụ máy chủ ảo EC2 qua cả AWS Console lẫn AWS CLI.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tham gia buổi định hướng đầu kỳ OJT tại FCAJ, tìm hiểu nội quy, yêu cầu báo cáo Worklog/Proposal/Blog/Workshop <br> - Thành lập nhóm **StartUp** gồm 3 thành viên và phân công vai trò: <br>&emsp; + **Trương Đan Huy:** Leader / Full-stack (Cloud, Backend, DevOps, Data) <br>&emsp; + **Vương Quốc Khánh:** Frontend <br>&emsp; + **Nguyễn Hữu Huy Hoàng:** AI | 14/09/2026 | 14/09/2026 | Tài liệu định hướng FCAJ |
| 3 | - Tìm hiểu tổng quan hạ tầng toàn cầu AWS (Regions, Availability Zones, Edge Locations) và các nhóm dịch vụ cốt lõi: <br>&emsp; + Compute, Storage, Networking, Database <br>&emsp; + AI/ML (Amazon Bedrock), Security & DevOps <br> - Tìm hiểu mô hình trách nhiệm chung (Shared Responsibility Model) | 15/09/2026 | 15/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu AWS IAM (Root user, IAM User, Group, Role, Policy theo nguyên tắc Least Privilege) và quản lý chi phí <br> - **Thực hành:** <br>&emsp; + Tạo tài khoản AWS, bật MFA cho tài khoản Root và tạo IAM User quản trị <br>&emsp; + Thiết lập cảnh báo ngân sách với AWS Budgets & Billing Alarm <br>&emsp; + Cài đặt và cấu hình AWS CLI trên máy phát triển | 16/09/2026 | 16/09/2026 | <https://cloudjourney.awsstudygroup.com/> <br> AWS IAM & CLI Docs |
| 5 | - Tìm hiểu Amazon EC2 cơ bản: <br>&emsp; + Instance types, AMI, Key Pair, Security Group <br>&emsp; + EBS Volume, Elastic IP, User Data và các phương thức kết nối (SSH, AWS Systems Manager Session Manager) | 17/09/2026 | 17/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - **Thực hành:** <br>&emsp; + Khởi tạo EC2 instance, cấu hình Security Group và kết nối SSH / Session Manager <br>&emsp; + Tạo và gắn thêm EBS Volume, kiểm tra tài nguyên bằng AWS CLI <br> - Họp nhóm **StartUp** cuối tuần để trao đổi ý tưởng bài toán thực tế cho kỳ OJT | 18/09/2026 | 18/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 1:

* Hoàn tất thủ tục onboarding tại FCAJ và chính thức thành lập nhóm **StartUp** với phân công rõ ràng giữa 3 thành viên (Leader Full-stack, Frontend, AI).
* Tạo và bảo mật thành công tài khoản AWS (bật MFA, tách IAM User khỏi Root, cài AWS Budgets để kiểm soát chi phí).
* Cài đặt và sử dụng thành thạo AWS CLI song song với AWS Management Console cho các thao tác kiểm tra tài khoản, region và tài nguyên EC2.
* Triển khai và kết nối thành công máy chủ EC2 kèm EBS volume, nắm được nguyên tắc bảo mật Security Group và vòng đời tài nguyên để tránh phát sinh chi phí ngoài ý muốn.
* Thống nhất hướng nghiên cứu ban đầu của nhóm xoay quanh bài toán khai thác dữ liệu hội thoại mạng xã hội kết hợp AI và hạ tầng Cloud.
