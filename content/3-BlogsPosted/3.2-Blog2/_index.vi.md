---
title: "Amazon S3 Vectors Hybrid Search cho RAG"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

> **Bài đăng gốc trên AWS Study Group:** [https://www.facebook.com/groups/awsstudygroupfcj/posts/2347637312667894](https://www.facebook.com/groups/awsstudygroupfcj/posts/2347637312667894)  
> **Chủ đề:** `#AWS` `#AmazonS3` `#RAG` `#VectorSearch` `#GenerativeAI` `#CloudComputing` `#SoftwareEngineering` `#FCAJ`

---

## Bạn đang làm RAG mà vẫn phải dựng riêng một Vector Database?

Trước giờ khi làm các dự án AI có sử dụng **RAG (Retrieval-Augmented Generation)**, mọi người thường dựng riêng Pinecone, Qdrant, pgvector hoặc OpenSearch để lưu embeddings và thực hiện semantic search. Tuy nhiên với **Amazon S3 Vectors** cùng bản cập nhật ngày **16/11/2026** bổ sung **Hybrid Search**, chúng ta có thêm một lựa chọn đáng cân nhắc ngay trên S3 mà không phải vận hành cụm vector database độc lập.

---

### 1. Vì sao cần Hybrid Search?

Giả sử người dùng tìm kiếm: *"iPhone 16 Pro bị hao pin sau khi cập nhật"*.

- Nếu **chỉ tìm theo từ khóa**, hệ thống dễ bỏ sót các bình luận diễn đạt khác đi như *"Máy tụt pin nhanh bất thường sau bản update"*.
- Ngược lại, nếu **chỉ dùng Vector Search**, hệ thống bắt được ý nghĩa nhưng đôi khi không ưu tiên chính xác tên sản phẩm hoặc mã lỗi cụ thể mà người dùng đang tìm.

**Hybrid Search trên Amazon S3 Vectors** giải quyết bằng cách kết hợp cả hai trong một truy vấn `QueryVectors`:

| Thành phần | Vai trò trong truy vấn | Cơ chế kết hợp |
| :--- | :--- | :--- |
| **Vector Search** | Hiểu ngữ nghĩa, bắt các bình luận cùng vấn đề dù diễn đạt khác nhau | Xếp hạng theo độ tương đồng vector |
| **Full-text Search (BM25)** | Ưu tiên từ khóa chính xác như tên sản phẩm, mã lỗi, thuật ngữ kỹ thuật | Tính điểm khớp từ khóa BM25 |
| **Reciprocal Rank Fusion (RRF)** | Trộn hai bảng xếp hạng lại trên cùng một S3 Vectors index | Trả về danh sách kết quả phù hợp nhất |

---

### 2. Hướng ứng dụng vào hệ thống BrandTracker

![Kiến trúc thử nghiệm luồng nạp dữ liệu và tìm kiếm kết hợp S3 Vectors Hybrid Search cho BrandTracker](/images/3-BlogsPosted/3.2-Blog2/s3-vectors-hybrid-search-architecture.jpg)

Trong bài toán tổng hợp và phân tích phản hồi mạng xã hội như **BrandTracker**:

1. **Luồng nạp dữ liệu (Ingestion):** Bài viết và bình luận thu thập từ **Reddit / YouTube** được đẩy qua **Amazon SQS** để xử lý bất đồng bộ. **AWS Lambda** làm sạch dữ liệu, chia nội dung và gọi model embeddings trên **Amazon Bedrock**, sau đó lưu vector cùng văn bản/metadata vào **Amazon S3 Vectors**.
2. **Luồng tìm kiếm (Search):** Khi người dùng muốn tra cứu các phản hồi tiêu cực về một sản phẩm cụ thể, backend gọi **Amazon Bedrock** tạo query vector và truy vấn trực tiếp **`QueryVectors` (Hybrid Search: Vector + BM25 · RRF)** trên S3 Vectors để trả về các phản hồi liên quan kèm liên kết đối chiếu tới bài viết gốc.

---

### 3. Lưu ý kỹ thuật & đánh đổi khi chọn giải pháp

- **Chi phí:** AWS công bố S3 Vectors có thể giảm chi phí lưu trữ và truy vấn vector tới **90%** so với một số giải pháp vector chuyên dụng (đây là mức tối đa theo công bố của AWS, còn chi phí thực tế phụ thuộc vào dung lượng dữ liệu, tần suất truy vấn và yêu cầu latency).
- **Yêu cầu cấu hình Index:** Tính năng Hybrid Search yêu cầu vector index được tạo ở chế độ **`ENHANCED`**.
- **Giới hạn tích hợp hiện tại:** Nếu dùng S3 Vectors thông qua **Bedrock Knowledge Bases**, tích hợp đó hiện vẫn giới hạn ở chế độ *semantic-only*, nên để khai thác Hybrid Search cần gọi trực tiếp API `QueryVectors`.
- **So sánh lựa chọn kiến trúc:** S3 Vectors chưa thay thế hoàn toàn `pgvector`, `Qdrant` hay `OpenSearch` đối với các workload cần truy vấn độ trễ cực thấp, QPS rất cao hoặc bộ lọc/aggregation phức tạp, nhưng rất hợp cho các hệ thống RAG, AI Agent và phân tích dữ liệu khối lượng lớn muốn tối ưu chi phí vận hành.

---

### Tài liệu tham khảo

- [AWS What's New – Amazon S3 Vectors Hybrid Search (16/11/2026)](https://aws.amazon.com/about-aws/whats-new/2026/11/s3-vectors-hybrid-search/)
- [InfoWorld – AWS looks to cut storage costs for LLM embeddings with Amazon S3 Vectors](https://www.infoworld.com/article/4023401/aws-looks-to-cut-storage-costs-for-llm-embeddings-with-amazon-s3-vectors.html)
- [DevelopersIO – Thử nghiệm S3 Vectors Hybrid Search thực tế (17/11/2026)](https://dev.classmethod.jp/en/articles/s3-vectors-hybrid-search-try/)
