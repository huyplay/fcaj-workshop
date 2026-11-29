---
title: "Blogs Posted"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During the **First Cloud AI Journey (FCAJ)** internship and while building **BrandTracker**, our team researched official AWS documentation, experimented hands-on in the AWS Console, and published **04 technical blog posts** to the **[AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj)** community.

These articles focus on two core themes directly aligned with our engineering roadmap: **Generative AI / RAG / AI Agents on AWS** and **AWS Cost Optimization, Storage Security, and Data Automation**.

---

### [Blog 1 – 5 Notable AWS Updates (Oct–Nov 2026) for AI Agent, RAG, and Voice Builders](3.1-Blog1/)
- **Community Post:** [AWS Study Group Post #2346916722739953](https://www.facebook.com/groups/awsstudygroupfcj/posts/2346916722739953)
- **Summary:** Reviews 5 recent AWS releases—**Textract Insights**, **Amazon S3 Vectors Hybrid Search**, **Next-Gen AgentCore Runtime**, **AgentCore Web Search API** (`InvokeWebSearch`), and **Nova 2.5 Sonic**—and shows how to compose them into an end-to-end architecture covering document ingestion, permission-aware RAG, citation-backed search, and optional voice streaming.

### [Blog 2 – Still Running a Dedicated Vector Database for RAG? Exploring Amazon S3 Vectors Hybrid Search](3.2-Blog2/)
- **Community Post:** [AWS Study Group Post #2347637312667894](https://www.facebook.com/groups/awsstudygroupfcj/posts/2347637312667894)
- **Summary:** Examines the November 16, 2026 **Hybrid Search** release for **Amazon S3 Vectors** combining **Vector Search + BM25 Full-text Search** with **Reciprocal Rank Fusion (RRF)** via `QueryVectors`, illustrates an asynchronous `SQS → Lambda → Bedrock → S3 Vectors` pipeline for **BrandTracker**, and compares trade-offs against `pgvector` and `OpenSearch`.

### [Blog 3 – AWS EC2-Other: Understanding Hidden Costs and How to Optimize AWS Spend](3.3-Blog3/)
- **Community Post:** [AWS Study Group Post #2351052395659719](https://www.facebook.com/groups/awsstudygroupfcj/posts/2351052395659719/)
- **Summary:** Walks through a real **AWS Billing and Cost Management** case where `$4.80` appeared under **EC2-Other** even after stopping EC2 instances, explains common drivers (EBS Volumes, Snapshots, NAT Gateway, Data Transfer, Elastic IPs), tracks **AWS Free Tier Credit** consumption, and provides a practical FinOps cleanup checklist.

### [Blog 4 – Amazon S3: Cost Optimization, Data Security, and Management Automation on AWS](3.4-Blog4/)
- **Community Post:** [AWS Study Group Post #2350947399003552](https://www.facebook.com/groups/awsstudygroupfcj/posts/2350947399003552/)
- **Summary:** Comprehensive guide on combining **S3 Storage Classes**, **S3 Lifecycle**, **S3 Versioning**, **Presigned URLs**, **S3 Security Best Practices** (Block Public Access, IAM, SSE-S3/SSE-KMS, CloudTrail, Object Lock), and **S3 Event Notifications with AWS Lambda**, complete with an 8-step hands-on S3 Lifecycle lab.
