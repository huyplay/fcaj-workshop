---
title: "Week 2 Worklog"
date: 2026-09-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Master core AWS Networking, Storage, and Database services: **Amazon VPC**, **Amazon S3**, **Amazon RDS**, and Multi-AZ architecture design.
* Learn containerization with **Docker**, Amazon ECR/ECS Fargate, and foundational CI/CD workflows with GitHub Actions.
* Attend **Kickoff FCAJ Buildrathon 2026 (Season 01)** at the AWS Vietnam Office to gain practical insights into enterprise AI Agent architecture.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Study **Amazon VPC** networking concepts: <br>&emsp; + CIDR blocks, Public/Private Subnets, Route Tables <br>&emsp; + Internet Gateway, NAT Gateway, Network ACL vs Security Groups <br>&emsp; + VPC Endpoints (Gateway Endpoint & Interface Endpoint / PrivateLink) | 09/21/2026 | 09/21/2026 | <https://cloudjourney.awsstudygroup.com/> <br> AWS VPC Documentation |
| Tue | - **Practice:** <br>&emsp; + Design and provision a 2-AZ VPC with Public and Private Subnets <br>&emsp; + Configure Route Tables, IGW, NAT Gateway, and verify private outbound connectivity | 09/22/2026 | 09/22/2026 | <https://cloudjourney.awsstudygroup.com/> |
| Wed | - Study **Amazon S3** (Bucket Policies, Block Public Access, Versioning, Lifecycle, KMS/SSE-S3 encryption) and **Amazon RDS** (Single-AZ vs Multi-AZ, Automated Backups) <br> - **Practice:** Create a private S3 bucket, test CLI upload/download, and launch a sandbox RDS instance | 09/23/2026 | 09/23/2026 | <https://cloudjourney.awsstudygroup.com/> <br> AWS S3 & RDS Docs |
| Thu | - Study **Docker**, **Amazon ECR**, **Amazon ECS Fargate**, and **GitHub Actions** for automated packaging and delivery <br> - **Practice:** Author a Dockerfile and run local multi-container stacks with Docker Compose | 09/24/2026 | 09/24/2026 | AWS ECS Documentation <br> Docker Docs |
| Fri | - Research Customer Pain Point Discovery workflows on social media data <br> - Analyze **GummySearch** as a reference platform (Audience Builder, Intent-Based AI Search, Noise Filtering) with team **StartUp** | 09/25/2026 | 09/25/2026 | Team StartUp Research Notes |
| Sat | - **Event Participated:** **Kickoff FCAJ Buildrathon 2026 (Season 01)** at AWS Vietnam Office (300+ builders) <br> - Attend Talkshow **"The Thinking Behind Building The Bot"** with CMC Global: <br>&emsp; + Practical AI Agent architecture design and optimization in enterprise environments <br>&emsp; + Technical challenge breakdown with industry experts <br>&emsp; + Community networking with AWS Study Group and CMC Global HR team | 09/26/2026 | 09/26/2026 | FCAJ Buildrathon 2026 Kickoff – AWS Vietnam Office |

### Week 2 Achievements:

* Built a complete 2-AZ VPC architecture (Public/Private subnets, IGW, NAT Gateway, Security Groups) and understood how VPC Endpoints secure private traffic to S3 and Bedrock.
* Gained hands-on familiarity with private S3 security, RDS Multi-AZ concepts, and local containerization via Docker Compose.
* Completed a teardown of **GummySearch**, clarifying the core value proposition of noise filtering and evidence-backed customer pain point discovery.
* Absorbed enterprise AI Agent design patterns from **Kickoff FCAJ Buildrathon 2026**, strengthening team **StartUp**'s technical direction.
