---
title: "5 cập nhật AWS cho AI Agent, RAG & Voice"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

> **Bài đăng gốc trên AWS Study Group:** [https://www.facebook.com/groups/awsstudygroupfcj/posts/2346916722739953](https://www.facebook.com/groups/awsstudygroupfcj/posts/2346916722739953)  
> **Chủ đề:** `#AWS` `#AWSStudyGroup` `#FirstCloudJourney` `#GenerativeAI` `#AmazonBedrock` `#AgentCore` `#RAG` `#CloudArchitecture` `#AIEngineering`

---

## 5 cập nhật AWS tháng 10–11/2026 đáng chú ý cho anh em làm AI Agent, RAG và Voice

Làm AI thực tế mới thấy cái khó không nằm ở việc gọi LLM, mà ở việc **đọc đúng dữ liệu, tìm đúng thông tin và trả lời có căn cứ**. Dưới đây là 5 mảnh ghép mới của AWS trong giai đoạn tháng 10–11/2026 khá sát bài toán này:

### 1. Amazon Textract Insights (GA 20/11)
- Cho phép dùng **blueprint JSON** để tự tách, phân loại và trích xuất hồ sơ scan trong một lần gọi.
- Kết quả trả về kèm **điểm tin cậy (confidence score)** và **vị trí trên trang**, rất tiện để tự động hóa xử lý hóa đơn/hợp đồng và chỉ đẩy những phần chưa chắc chắn sang người duyệt (human-in-the-loop).

### 2. Amazon S3 Vectors Hybrid Search (16/11)
- Kết hợp tìm kiếm ngữ nghĩa (**vector search**) với tìm kiếm từ khóa (**BM25**) và trộn thứ hạng bằng **Reciprocal Rank Fusion (RRF)**.
- Chatbot kỹ thuật giờ vừa hiểu câu hỏi tự nhiên như *"vì sao lỗi thanh toán?"*, vừa bắt chính xác mã lỗi kiểu `ERR-1042` (cần bật vector index ở chế độ `ENHANCED`).

### 3. AgentCore Runtime thế hệ mới (12/11)
- Cô lập từng session bằng **Firecracker microVM**, mở rộng tới **8 vCPU** và **32 GB RAM**.
- Đủ khỏe cho các agent chạy workflow dài và gọi nhiều tool, giúp kỹ sư rảnh tay lo nghiệp vụ và phân quyền thay vì phải tự canh hạ tầng runtime.

### 4. AgentCore Web Search API (GA 10/11)
- API `InvokeWebSearch` cho phép agent tìm web trực tiếp không cần đi qua Gateway riêng, hỗ trợ lọc theo **domain**, **ngày đăng**, và trả về **URL kèm trích đoạn**.
- Rất gọn để xây dựng các trợ lý nghiên cứu có gắn nguồn đối chiếu rõ ràng.

### 5. Amazon Nova 2.5 Sonic (05/10)
- Model **speech-to-speech** trên **Amazon Bedrock** được nâng cấp mạnh về khả năng suy luận và **tool calling**, phù hợp làm tổng đài hoặc trợ lý giao tiếp bằng giọng nói.
- **Lưu ý thực tế:** hiện model chưa hỗ trợ tiếng Việt chính thức nên cần cân nhắc kỹ nếu triển khai cho sản phẩm nội địa.

---

## Kiến trúc tổng hợp các dịch vụ

![Kiến trúc tham chiếu kết hợp Textract Insights, Amazon S3 Vectors, AgentCore Runtime, Web Search API và Nova 2.5 Sonic](/images/3-BlogsPosted/3.1-Blog1/aws-ai-agent-rag-voice-architecture.jpg)

**Luồng xử lý end-to-end trong kiến trúc minh họa:**

1. **Nạp & bóc tách tài liệu (Ingestion):** Tài liệu đầu vào được đưa qua workflow (S3 / SQS / Step Functions) và **Textract Insights** để bóc tách theo blueprint JSON, sau đó chia nhỏ (*chunking*), tạo embeddings qua **Amazon Bedrock** và lưu vào **Amazon S3 Vectors**.
2. **Truy vấn RAG & mở rộng web:** Ứng dụng API chạy trên **Amazon ECS on Fargate** (trong Private Subnet sau ALB và NAT Gateway) gọi vào **AgentCore Runtime** (cô lập Firecracker microVM). Agent tra cứu **S3 Vectors** theo bộ lọc phân quyền tenant (`Hybrid query + tenant filter`), gọi thêm **Web Search API (`InvokeWebSearch`)** khi cần dữ liệu mới từ web và tổng hợp câu trả lời có gắn nguồn qua **Amazon Bedrock**.
3. **Nhánh Voice (tùy chọn):** Khi cần giao tiếp giọng nói, thành phần voice relay trên ECS kết nối streaming tới **Nova 2.5 Sonic** và dùng chung bộ công cụ RAG/Agent sẵn có.

---

## Góc nhìn triển khai MVP

Nếu làm MVP cho bài toán doanh nghiệp hoặc trợ lý phân tích dữ liệu, ưu tiên quan trọng nhất là **làm thật chuẩn luồng tài liệu → tìm kiếm → trả lời có nguồn đối chiếu**, đo lường kỹ chi phí và chất lượng trả lời trước rồi mới mở rộng thêm nhánh voice streaming.
