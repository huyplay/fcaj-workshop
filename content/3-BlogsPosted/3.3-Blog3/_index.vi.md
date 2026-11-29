---
title: "AWS EC2-Other & Tối ưu chi phí"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

> **Bài đăng gốc trên AWS Study Group:** [https://www.facebook.com/groups/awsstudygroupfcj/posts/2351052395659719/](https://www.facebook.com/groups/awsstudygroupfcj/posts/2351052395659719/)  
> **Chủ đề:** `#AWS` `#AmazonEC2` `#EC2Other` `#AWSFreeTier` `#CostOptimization` `#FinOps` `#CloudComputing` `#DevOps` `#AWSCommunity` `#AWSStudyGroup` `#FirstCloudAIJourney`

---

## AWS EC2-Other: Tìm hiểu các chi phí tiềm ẩn và cách tối ưu chi phí trên AWS

### 1. Giới thiệu

Khi sử dụng **Amazon EC2**, nhiều người thường chỉ quan tâm đến chi phí vận hành EC2 Instance. Tuy nhiên, ngay cả khi đã dừng máy chủ, các tài nguyên và dịch vụ liên quan vẫn có thể tiếp tục phát sinh chi phí.

Trong quá trình kiểm tra **AWS Billing and Cost Management**, mình nhận thấy chi phí tháng 11 đang ở mức **$4.13** và dự kiến đạt **$4.77** vào cuối tháng (**Figure 1**).

![Hình 1 – Tổng quan AWS Billing and Cost Management hiển thị chi phí tháng hiện tại $4.13, dự kiến $4.77 và tháng trước $4.80](/images/3-BlogsPosted/3.3-Blog3/billing-cost-summary.jpg)

Khi phân tích chi phí theo từng dịch vụ, toàn bộ chi phí **$4.80** trong tháng 10 đến từ **`EC2 - Other`** (**Figure 2**). Đây là một nhóm chi phí dễ bị bỏ qua, đặc biệt đối với những người mới tiếp cận AWS hoặc thường xuyên thực hành các bài lab trên môi trường Cloud.

![Hình 2 – Cost breakdown nhóm theo Service hiển thị chi phí tháng 10/2026 từ EC2 - Other ($4.80)](/images/3-BlogsPosted/3.3-Blog3/cost-breakdown-ec2-other.jpg)

---

### 2. EC2-Other là gì?

**`EC2-Other`** là nhóm chi phí liên quan đến Amazon EC2 nhưng **không bao gồm chi phí chạy EC2 Instance trực tiếp**.

Một số nguyên nhân phổ biến gây phát sinh chi phí `EC2-Other`:
- **EBS Volume:** Chi phí lưu trữ ổ đĩa, kể cả khi EC2 Instance đã ở trạng thái `Stopped`.
- **EBS Snapshot:** Chi phí lưu trữ các bản sao lưu ổ đĩa.
- **NAT Gateway:** Chi phí duy trì dịch vụ theo giờ và xử lý lưu lượng dữ liệu mạng.
- **Data Transfer:** Chi phí truyền dữ liệu ra ngoài hoặc liên vùng trong một số trường hợp.
- **EBS IOPS và Throughput:** Chi phí hiệu năng lưu trữ được cấp phát bổ sung.

Ngoài ra, **Public IPv4** và **Elastic IP** cũng là những tài nguyên cần được kiểm tra khi tối ưu chi phí AWS, mặc dù chúng có thể được phân loại riêng trong Amazon VPC.

---

### 3. Cách kiểm tra chi phí EC2-Other

**AWS Cost Explorer** cho phép người dùng phân tích chi tiết chi phí theo từng hạng mục sử dụng qua các bước:

1. Truy cập **AWS Billing and Cost Management → Cost Explorer**.
2. Chọn khoảng thời gian cần phân tích.
3. Trong **Filters → Service**, chọn **`EC2-Other`**.
4. Trong **Group by → Dimension**, chọn **`Usage type`**.
5. Kiểm tra từng loại chi phí để xác định đúng tài nguyên đang phát sinh phí.

Trong trường hợp thực tế của mình, dù đã xác định `EC2-Other` là nhóm chi phí chính trong tháng 10 (`$4.80`), nguyên nhân chi tiết từng Usage type cụ thể lúc chụp biểu đồ tổng hợp vẫn cần đi sâu thêm ở bước phân rã `Usage type`.

---

### 4. AWS Free Tier và AWS Credits

Một điểm quan trọng cần lưu ý là **AWS Free Tier** không đồng nghĩa với việc mọi tài nguyên đều miễn phí 100%. Các tài nguyên vẫn có thể phát sinh chi phí và trừ vào **AWS Credits**.

Trong trường hợp của mình (**Figure 3**):
- **AWS Credits ban đầu:** `$100.00`
- **Available credit hiện tại:** `$93.61`
- **AWS Credits còn lại theo ước tính:** `$89.48`
- **Tổng Credits đã và dự kiến sử dụng:** `$10.52` (`10.52%`)
- **AmazonEC2** chiếm phần lớn lượng Credits đã tiêu hao qua các tháng `2026-09` đến `2026-11`.

![Hình 3 – Mục Credit: AWS Free Tier hiển thị $100.00 ban đầu, $89.48 ước tính còn lại và lịch sử trừ Credit](/images/3-BlogsPosted/3.3-Blog3/aws-free-tier-credits.jpg)

Điều này cho thấy việc theo dõi và quản lý chi phí là rất cần thiết ngay cả khi tài khoản đang sử dụng Credits và chưa bị trừ thẻ thanh toán trực tiếp.

---

### 5. Các phương pháp tối ưu chi phí AWS

Để hạn chế những khoản chi phí ngầm không mong muốn, bạn nên áp dụng đều đặn các bước sau:

- Kiểm tra và xóa **EBS Volume** không còn sử dụng sau khi đã xác nhận dữ liệu không còn cần thiết.
- Xóa các **EBS Snapshot** cũ không còn nhu cầu lưu giữ.
- Giải phóng **Elastic IP** đang không gắn với instance hoạt động.
- Kiểm tra và xóa **NAT Gateway** khi không còn phục vụ workload lab/test.
- Rà soát tài nguyên trên **tất cả AWS Regions** (tránh sót tài nguyên tạo nhầm Region).
- Thiết lập **AWS Budgets** để nhận email/SNS cảnh báo sớm khi chi phí chạm ngưỡng.
- Thường xuyên kiểm tra **AWS Cost Explorer** và số dư **AWS Credits**.

Đặc biệt với người mới học AWS hoặc triển khai các dự án cá nhân, việc kiểm tra và dọn dẹp tài nguyên sau mỗi bài lab nên trở thành một thói quen bắt buộc.

---

### 6. Kết luận

Việc dừng (`Stop`) EC2 Instance không đồng nghĩa với việc toàn bộ chi phí AWS sẽ ngừng phát sinh. Hiểu rõ cơ chế tính phí của **`EC2-Other`** giúp chúng ta chủ động kiểm soát ngân sách, hạn chế lãng phí tài nguyên và tận dụng hiệu quả AWS Credits — đồng thời áp dụng thực tế trụ cột **Cost Optimization** trong **AWS Well-Architected Framework**.

---

### 7. Tài liệu tham khảo

- [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
- [AWS Cost Explorer – Tips and Tricks (Part 2)](https://aws.amazon.com/blogs/aws-cloud-financial-management/tips-and-tricks-for-exploring-your-data-in-aws-cost-explorer-part-2/)
- [Amazon EBS Pricing](https://aws.amazon.com/ebs/pricing/)
- [Amazon VPC Pricing](https://aws.amazon.com/vpc/pricing/)
- [AWS Free Tier](https://aws.amazon.com/free/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
- [AWS Well-Architected Framework – Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
