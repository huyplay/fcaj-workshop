---
title: "Event 4"
date: 2026-10-24
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Summary Report: “First Cloud AI Journey Meetup – October 24, 2026”

### Event Information

- **Date & Time:** 09:00 – 12:00, Saturday, October 24, 2026
- **Location:** AWS Vietnam Office, 26th Floor, Bitexco Financial Tower, Ho Chi Minh City
- **Organizers:** AWS Study Group (First Cloud AI Journey)
- **Role:** Attendee

### Event Objectives

- Deliver real-world engineering insights from Tech Leads, enterprise engineers, and AWS Community Builders on production Cloud and AI Agent architectures.
- Cover **5 intensive technical sessions**: real-time Voice AI, multi-account AWS governance, automated security/pentesting, Amazon Bedrock AgentCore, and 24/7 AI Agent operations with Kiro Crew.
- Foster direct technical Q&A and networking between students and industry practitioners.

### Speakers

- **Kiet Tran** – Revve AI (*Session 1: Vietnamese Voice-AI Contact Center on AWS*)
- **Long Huynh** – Styl Solution (*Session 2: AWS Resource Access Manager*)
- **Thinh Nguyen** – Styl Solution (*Session 3: AWS Pentest with AWS Continuum / Security Agent*)
- **Xuan An** – Leader, AWS Student Builder Group HCMUTE (*Session 4: Amazon Bedrock AgentCore*)
- **Khoa Kieu** – Tech Lead, ACB & **Nghi Danh** – AWS Community Builder (*Session 5: Kiro Crew*)

### Key Highlights

#### Session 1: Hear, Think, Speak – Building a Vietnamese Voice-AI Contact Center on AWS (Kiet Tran – Revve AI)
- Explored end-to-end Voice AI architecture on AWS focused on driving **total conversational latency down to ~1.8 seconds** for natural speech flow.
- Featured an impressive **live demo** of an AI agent making a live phone call in Vietnamese to conduct a preliminary Cloud Engineer screening interview.

#### Session 2: AWS Resource Access Manager (Long Huynh – Styl Solution)
- Demonstrated secure cross-account resource sharing inside **AWS Organizations** using **AWS RAM**.
- Highlighted cost savings from centralized networking and strict privilege ceilings combining **IAM Policies** with **Service Control Policies (SCPs)**.

#### Session 3: AWS Pentest with AWS Continuum / Security Agent (Thinh Nguyen – Styl Solution)
- Shifted infrastructure security left in the SDLC: automated **Terraform** code review integrated directly into GitLab/GitHub Pull Requests to catch misconfigurations early.
- Showcased **Security Agent** acting as a realistic user to execute automated pentesting on SIT/UAT environments before production deployment.

#### Session 4: Amazon Bedrock AgentCore (Xuan An – Leader, AWS Student Builder Group HCMUTE)
- Presented two foundational pillars for running production AI Agents on **Amazon Bedrock AgentCore**:
  - **Agent Runtime:** isolated execution via **MicroVMs on EC2 Spot**, maximizing cost efficiency without sacrificing session isolation.
  - **Memory Architecture:** clear separation between synchronous **Short-term Memory** and asynchronous **Long-term Memory** to build rich user context over time.

#### Session 5: Kiro Crew (Khoa Kieu – Tech Lead, ACB & Nghi Danh – AWS Community Builder)
- My favorite session of the meetup, diving deep into operating **24/7 AI Agents** for code review and system checks, followed by an in-depth technical Q&A:
  - **Automated Artifacts:** scraping live job-market data and rendering interactive statistical charts directly inside chat.
  - **Context Window Management:** **Auto Compact** triggering at **70–90%** context utilization and **Break down context** to inspect per-component token consumption.
  - **Memory Hygiene & Guardrails:** pruning stale memories to curb token inflation while enforcing security guardrails so Agents can never delete cloud infrastructure or leak secrets/credentials.

### Key Takeaways

- **Production AI is an engineering discipline of latency, memory, and cost:** Whether building 1.8s Voice AI, AgentCore workloads, or 24/7 review agents, bounded context, runtime isolation, and transparent token accounting are decisive.
- **Shift-left Cloud security is mandatory:** Automated IaC review on PRs, IAM + SCP permission ceilings, and strict Agent guardrails protect production infrastructure from human and AI mistakes alike.
- **Active community engagement multiplies learning:** Asking pointed technical questions during Q&A uncovered real operational lessons beyond standard documentation.

### Applying to Work

- Applied **Shift-Left IaC & Security Verification** to **BrandTracker**: validated `infra/aws/cloudformation-commercial.yaml` down to 0 `cfn-lint` errors, separated IAM task/execution roles, and migrated to temporary AWS Container Credentials instead of static keys (`IAM-01`).
- Applied **Context & Guardrail discipline** to **BrandTracker**'s AI pipeline: strict candidate/context budgets, prompt-injection isolation for untrusted social text, and `Provider Call Journal` token accounting.
- Built a strong conceptual foundation on **Amazon Bedrock AgentCore** ahead of the deep-dive workshop on November 14.

### Event Experience

Saturday morning on the 26th floor of Bitexco Financial Tower was packed with energy and deep engineering takeaways. Packing five high-signal technical talks into three hours (09:00 – 12:00) and getting to connect directly with speakers such as **Khoa Kieu** (Tech Lead at ACB) and fellow FCAJ builders reminded me how valuable it is to stay proactive and curious in the AWS community.

#### Some Event Photos

![Networking photo with speaker Khoa Kieu (Tech Lead, ACB) and fellow builders at the FCAJ Meetup on October 24, 2026](/images/4-EventParticipated/4.4-Event4/event4-checkin.jpg)

> The October 24 Meetup broadened my practical command of AWS security and production AI Agents, motivating me to harden **BrandTracker**'s IaC, IAM, and AI guardrails.
