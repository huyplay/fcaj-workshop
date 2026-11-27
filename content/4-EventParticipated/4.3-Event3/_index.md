---
title: "Event 3"
date: 2026-10-02
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “Fireside Chat with Dr. Werner Vogels – Navigating the Future of Cloud & AI in Vietnam”

### Event Information

- **Date:** Friday, October 2, 2026
- **Location:** AWS Vietnam Office, 26th Floor, Bitexco Financial Tower, Ho Chi Minh City
- **Organizers:** AWS First Cloud Journey AI × Amazon
- **Role:** Attendee

### Event Objectives

- Offer Vietnamese students and builders a rare opportunity to hear directly from **Dr. Werner Vogels (VP & CTO at Amazon)** on the evolution of Amazon/AWS and the future of Cloud and AI.
- Inspire practical systems-engineering principles: designing resilient, scalable, customer-obsessed architectures in the era of AI.

### Speakers & Moderators

- **Dr. Werner Vogels** – Vice President & Chief Technology Officer (VP & CTO), Amazon
- **Nguyen Gia Hung** – Solutions Architect Manager, AWS Vietnam
- **My Nguyen** – Senior Prototyping Architect, AWS Vietnam

### Key Highlights

#### 1. Evolution of Amazon & AWS
- Stories behind Amazon's transition from an early monolithic e-commerce platform to global distributed services and the creation of AWS.
- Reflections on Amazon's **"It's Still Day 1"** mindset, *Working Backwards* from customer needs, and continually removing undifferentiated heavy lifting for builders.

#### 2. System Design & Resilient Architecture Principles
- Designing for failure resilience, blast-radius containment, incremental rollouts, and strong operational observability.
- Choosing architecture that fits actual scale and complexity rather than over-engineering, anchored by ownership (*"You build it, you run it"*).

#### 3. Practical AI Challenges & Opportunities in Vietnam
- Candid discussion of real-world AI hurdles: data reliability, verification, cost governance, security, and the engineer's responsibility when integrating AI into software delivery.
- Encouraging outlook on how young Vietnamese engineers can leverage global Cloud and AI platforms to solve local problems and scale internationally.

### Key Takeaways

- **Purposeful simplicity wins:** Avoid premature microservice sprawl when a well-structured modular architecture delivers faster iteration and cleaner operational boundaries.
- **Design for failure from day one:** Accepting *"Everything fails, all the time"* leads to durable checkpoints, bounded retries, backup/restore drills, and automated rollbacks.
- **Engineers remain accountable for AI:** AI accelerates development and insight generation, but rigorous validation, data boundaries, and engineering judgment remain human responsibilities.

### Applying to Work

- Immediately after the event (October 3–4, 2026), team **StartUp** intentionally chose a **Modular Monolith** architecture for **BrandTracker** (`ADR-01`) with clean internal module boundaries rather than premature microservices.
- Built failure resilience directly into **BrandTracker**: page-level crawl checkpoints, `SourceGovernor` cooldowns, `Fenced Crawl Recovery`, SQL backup/restore drills, and automated ECS rollout/rollback tooling (`scripts/ecs_rollout.py`).
- Enforced independent code-level verification (`EvidenceSpan` quote validation and automated tests) over AI outputs instead of blindly trusting LLM responses.

### Event Experience

Listening to **Dr. Werner Vogels** alongside thoughtful moderation by **Nguyen Gia Hung** and **My Nguyen** from AWS Vietnam was a true highlight of my internship. Attending right before making the very first Git commit for **BrandTracker** gave me lasting clarity on how to structure and operate real-world systems.

#### Some Event Photos

![Check-in at Fireside Chat with Dr. Werner Vogels on October 2, 2026 at the AWS Vietnam Office](/images/4-EventParticipated/4.3-Event3/event3-checkin.jpg)

> The **Fireside Chat with Dr. Werner Vogels** reshaped how I approach software architecture — prioritizing intentional simplicity, operational resilience, and real customer impact.
