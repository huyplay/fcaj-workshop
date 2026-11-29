---
title: "Các bài blogs đã đăng"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong quá trình thực tập **First Cloud AI Journey (FCAJ)** và xây dựng dự án **BrandTracker**, nhóm đã nghiên cứu, tổng hợp kiến thức thực chiến từ tài liệu AWS chính thức, thực nghiệm trên AWS Console và chia sẻ **04 bài viết kỹ thuật** lên cộng đồng **[AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)**.

Các bài blog tập trung vào hai mảng trọng tâm gắn liền với lộ trình triển khai hệ thống: **Generative AI / RAG / AI Agent trên AWS** và **tối ưu chi phí, bảo mật, tự động hóa lưu trữ AWS**.

---

### [Blog 1 – 5 cập nhật AWS tháng 10–11/2026 đáng chú ý cho AI Agent, RAG và Voice](3.1-Blog1/)
- **Liên kết bài đăng:** [AWS Study Group Post #2346916722739953](https://www.facebook.com/groups/awsstudygroupfcj/posts/2346916722739953)
- **Tóm tắt:** Tổng hợp 5 mảnh ghép AWS mới gồm **Textract Insights**, **Amazon S3 Vectors Hybrid Search**, **AgentCore Runtime thế hệ mới**, **AgentCore Web Search API** (`InvokeWebSearch`) và **Nova 2.5 Sonic**, cùng cách kết hợp thành một kiến trúc thống nhất từ ingestion tài liệu, truy vấn RAG có phân quyền đến nhánh voice streaming.

### [Blog 2 – Bạn đang làm RAG mà vẫn phải dựng riêng một Vector Database? Tìm hiểu Amazon S3 Vectors Hybrid Search](3.2-Blog2/)
- **Liên kết bài đăng:** [AWS Study Group Post #2347637312667894](https://www.facebook.com/groups/awsstudygroupfcj/posts/2347637312667894)
- **Tóm tắt:** Phân tích bản cập nhật **Hybrid Search trên Amazon S3 Vectors** (16/11/2026) kết hợp **Vector Search + Full-text Search (BM25)** và hợp nhất thứ hạng bằng **Reciprocal Rank Fusion (RRF)** qua API `QueryVectors`, bài toán ứng dụng vào luồng `SQS → Lambda → Bedrock → S3 Vectors` cho **BrandTracker**, lưu ý index `ENHANCED` và khi nào nên chọn `S3 Vectors`, `pgvector` hay `OpenSearch`.

### [Blog 3 – AWS EC2-Other: Tìm hiểu các chi phí tiềm ẩn và cách tối ưu chi phí trên AWS](3.3-Blog3/)
- **Liên kết bài đăng:** [AWS Study Group Post #2351052395659719](https://www.facebook.com/groups/awsstudygroupfcj/posts/2351052395659719/)
- **Tóm tắt:** Chia sẻ trường hợp thực tế từ **AWS Billing and Cost Management** và **AWS Cost Explorer** khi chi phí `EC2-Other` phát sinh `$4.80` dù không giữ EC2 instance chạy liên tục, giải thích nguyên nhân phổ biến (EBS Volume, Snapshot, NAT Gateway, Data Transfer, EIP), theo dõi mức tiêu hao **AWS Credits** và checklist tối ưu chi phí theo **FinOps / Well-Architected Cost Optimization**.

### [Blog 4 – Amazon S3: Tối ưu chi phí, bảo mật và tự động hóa quản lý dữ liệu trên AWS](3.4-Blog4/)
- **Liên kết bài đăng:** [AWS Study Group Post #2350947399003552](https://www.facebook.com/groups/awsstudygroupfcj/posts/2350947399003552/)
- **Tóm tắt:** Hướng dẫn toàn diện cách kết hợp **S3 Storage Classes**, **S3 Lifecycle**, **S3 Versioning**, **S3 Presigned URL**, **Security Best Practices** (Block Public Access, IAM, SSE-S3/SSE-KMS, CloudTrail, Object Lock) và **S3 Event Notifications với AWS Lambda** kèm bài lab cấu hình S3 Lifecycle từng bước.
