---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Summary Report: “AWS First Cloud AI Journey Workshop: Strands Agents SDK & Amazon Bedrock AgentCore”

### Event Information

- **Date:** Saturday, November 14, 2026
- **Location:** AWS Vietnam Office, 26th Floor, Bitexco Financial Tower, Ho Chi Minh City
- **Organizers:** AWS First Cloud AI Journey (FCAJ)
- **Role:** Attendee

### Event Objectives

- Deep-dive into building and operating **Production AI Agents on AWS** with **Strands Agents SDK** and the **Amazon Bedrock AgentCore** service suite.
- Demystify end-to-end authentication and authorization for Agents & MCP Clients (**AgentCore Gateway & AgentCore Identity**) alongside tiered memory management (**AgentCore Memory**).
- Present a complete 2-AZ AWS production deployment architecture for AI Agents (VPC, ALB, ECS Fargate, Amazon Bedrock, DynamoDB, CloudWatch, IAM, Secrets Manager, and Cost Optimization).

### Speakers

- **Khuong Huynh** – Speaker, AWS First Cloud AI Journey
- **Bao Nguyen** – Speaker, AWS First Cloud AI Journey

### Key Highlights

#### 1. Building an Agent with Strands Agents SDK
- Demonstrated how **Strands Agents SDK** embeds directly inside an application (*"SDK inside your application"*) to wire models and tools cleanly.
- Walked through a practical *"Where is my order?"* use case connecting **Customer → Model + Order lookup tool**, illustrating structured tool invocation.

#### 2. Authorization in Bedrock AgentCore Gateway & AgentCore Identity
- Detailed the 4-step end-to-end authorization flow when an **Agent / MCP Client** executes `List tools`, `Invoke tool`, or `Search` against downstream resources:
  1. **Retrieve workload Identity** for the calling Agent.
  2. **Authorize ingress OAuth2 token** (inbound authentication via **Amazon Cognito** / Identity Provider).
  3. **Obtain Workload access token** by combining workload identity and the OAuth2 JWT through **AgentCore Identity**.
  4. **Exchange workload token for Outbound OAuth token** to securely invoke downstream endpoints.
- Highlighted **AgentCore Identity** capabilities: *Secure token vault*, *Token caching*, *Workload identity*, *OAuth2 authorizer*, and *Resource credentials provider* — removing hardcoded secrets from agent code.

#### 3. AgentCore Memory Architecture (Short-Term & Long-Term)
- Separated synchronous and asynchronous paths to deliver low-latency chat while accumulating rich long-term knowledge:
  - **Short-term Memory (sync):** persists `Chat Messages` and `Session State` directly from Agent `Events`, supporting fast `List Events`.
  - **Automatic Memory Extraction Module (async):** extracts durable insights in the background without blocking user interactions.
  - **Long-term Memory:** organizes extracted knowledge across **Semantic**, **User Preferences**, **Summarization**, **Episodic**, and **Custom Strategy** layers (with direct **Batch API** hydration) and serves synchronous `Retrieve Memory Records` calls.

#### 4. Production AWS Architecture for AI Agents
- Presented a full 2-AZ production blueprint for **Strands Agent**:
  - **CI/CD & Compute:** Developers push images to **Amazon ECR** → **Amazon ECS on AWS Fargate** running **Strands Agent** tasks in **Private Subnets across 2 Availability Zones**.
  - **Networking & External Tools:** **Internet Gateway** + **ALB** at the edge, with per-AZ **NAT Gateways** handling outbound calls to external services (**Tavily** search, **LangFuse** observability/tracing).
  - **Core AWS Services:** integrates with **Amazon Bedrock**, **Amazon DynamoDB**, and **Amazon CloudWatch**.
  - **Security & Cost Governance:** dedicated **Security** (**AWS IAM**, **AWS Secrets Manager**) and **Cost Optimization** (**AWS Cost Explorer**, **AWS Budgets**) control blocks.

### Key Takeaways

- **Decouple ingress and egress authorization for AI Agents:** **AgentCore Gateway + AgentCore Identity** enforces least-privilege token exchange for MCP tools without leaking long-lived credentials.
- **Asynchronous memory extraction scales UX and intelligence together:** Keeping short-term state synchronous while extracting long-term memories asynchronously preserves responsiveness.
- **Clear Well-Architected diagramming:** Grouping 2-AZ Public/Private compute, Security controls, and Cost Optimization cleanly makes production architectures immediately reviewable.

### Applying to Work

- Directly applied the **2-AZ VPC + dedicated Security & Monitoring/Cost** layout to **BrandTracker**'s AWS deployment architecture diagrams (`docs/architecture/diagrams/brandtracker-aws-architecture.drawio` completed in Week 10: CloudFront + WAF → ALB → ECS Fargate across 2 AZs + Cloud Map → RDS Multi-AZ + EFS + Private S3 + Bedrock PrivateLink + CloudWatch/Budgets).
- Kept our Bedrock adoption pragmatic for **BrandTracker**: targeting **Bedrock Converse API** integrated with our existing SQL/retrieval layer and **ECS Task Role** credentials (`IAM-01`), while positioning **Strands Agents SDK & Bedrock AgentCore** (Gateway/Memory) as the next-phase architecture for autonomous brand-investigation workflows.

### Event Experience

The November 14 workshop was the most technically focused deep dive on **Amazon Bedrock AgentCore** during my entire internship. Attending with my **StartUp** teammate **Vuong Quoc Khanh**, I appreciated the crystal-clear architecture walkthroughs from **Khuong Huynh** and **Bao Nguyen**, the lively interactive quiz session, and how directly the slides helped us refine **BrandTracker**'s own AWS architecture the following week.

#### Some Event Photos

![Check-in at the AWS Vietnam Office with StartUp teammate Vuong Quoc Khanh](/images/4-EventParticipated/4.5-Event5/event5-checkin.jpg)

![Slide: Building an agent with Strands Agents SDK](/images/4-EventParticipated/4.5-Event5/event5-strands-sdk.jpg)

![Slide: Authorization in Bedrock AgentCore Gateway & AgentCore Identity](/images/4-EventParticipated/4.5-Event5/event5-agentcore-gateway.jpg)

![Slide: AgentCore Memory architecture (Short-term, Automatic Extraction & Long-term Memory)](/images/4-EventParticipated/4.5-Event5/event5-agentcore-memory.jpg)

![Slide: 2-AZ Production AWS Architecture for Strands Agent (ECS Fargate, Bedrock, DynamoDB, CloudWatch, IAM, Budgets)](/images/4-EventParticipated/4.5-Event5/event5-aws-architecture.jpg)

![Speakers Khuong Huynh & Bao Nguyen wrapping up the AWS First Cloud AI Journey Workshop](/images/4-EventParticipated/4.5-Event5/event5-speakers.jpg)

> The November 14 workshop on **Strands Agents SDK & Amazon Bedrock AgentCore** connected the final pieces of operating production AI Agents on AWS, directly shaping **BrandTracker**'s 2-AZ AWS architecture and future agentic roadmap.
