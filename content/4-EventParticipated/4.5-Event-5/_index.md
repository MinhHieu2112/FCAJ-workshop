---
title: "Event 5"
date: 2026-10-24
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# First Cloud AI Journey: Weekly Meet Up 24/10

## Event overview

- **Event:** First Cloud AI Journey: Weekly Meet Up 24/10
- **Date:** October 24, 2026
- **Organizer:** AWS First Cloud AI Journey (FCAJ) Community
- **Recording:** [First Cloud AI Journey: Weekly Meet Up 24/10 (YouTube)](https://www.youtube.com/watch?v=dJiP5890kTg)
- **Main topics:** Building Voice AI Agents for candidate screening and contact centers, multi-account resource sharing with AWS Resource Access Manager (RAM), automated design/code/pentest security reviews with AWS Security Agent, Amazon Bedrock AgentCore Runtime & Memory, and autonomous workflows with Kiro Crew.

I attended this meetup to learn how engineering teams deploy production Voice AI pipelines, enforce multi-account AWS governance, and run stateful or autonomous AI agents with proper security boundaries.

---

## Speakers and session breakdown

### 1. Building Voice AI Agents for candidate interviews & Contact Centers
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.1.png)
**Speaker:** Kiet Tran — Engineer, Reai (AWS Partner)

- **Three common Voice AI architectures:**
  - *Cascaded (STT → LLM → TTS):* The most mature and widely used pipeline. Although latency is higher, it is easier to fine-tune for Vietnamese and domain-specific vocabulary (mapped on AWS to **Amazon Transcribe**, **Amazon Bedrock**, and **Amazon Polly**).
  - *Speech-to-Speech:* Processes and outputs audio directly with very low latency, though complex reasoning and Vietnamese support remain limited (e.g., Nova 2 Sonic / speech-to-speech models on AWS).
  - *Full-duplex with background reasoning:* Pairs a direct conversational speech model with a background reasoning model to combine fast responses with multi-step task handling.
- **Production call flow & infrastructure:** Calls route through `Caller → SIP Server → Media Server (WebRTC/UDP) → Noise Cancellation → VAD (Voice Activity Detection) → LLM/TTS`, achieving ~1.8s response latency in production. Deployed across **Multi-AZ** with GPUs for STT/TTS models and private connectivity via **AWS PrivateLink**.
- **Banking case study, live demo & lessons learned:**
  - Handled inbound support (24/7 card locking and inquiries) and outbound workflows (recruitment screening and card offers), achieving 90% intent recognition in demos and interviewing ~282 candidates with a 62% answer rate in a real recruitment campaign.
  - *Live demo & Q&A:* Demonstrated live outbound phone interviews for an AWS Cloud Engineer role (asking about experience, VPC/subnet knowledge, job details, and salary expectations). Highlighted key lessons: English benchmarks do not transfer directly to Vietnamese (requiring custom VAD/endpointing tuning), TTS input text must be normalized (e.g., spelling out how `"500k"` should be read), and LLM responses must pass guardrails before synthesis. Reported real operating costs around 3,000 VND per call (infrastructure, tokens, and hosting).

---

### 2. AWS Resource Access Manager (RAM) — Multi-account resource sharing
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.2.png)
**Speaker:** Long — Cloud / DevOps Engineer

- **Overview & sharing workflow:** **AWS RAM** shares AWS resources with specific Account IDs, account groups, an entire **AWS Organization**, or external accounts. The workflow follows four steps: enable sharing → attach resources → assign permissions → share with target principals (with extra caution when sharing outside an Organization).
- **Supported scope & permission model:** Supports 40+ services across networking (VPC, subnets), security, Reserved EC2 Instances (not On-Demand), and data services. Effective access is the intersection of RAM permissions, IAM policies, and Organization guardrails (SCPs).
- **Technical caveats, cost & use cases:**
  - When sharing subnets via Terraform or CloudFormation, match **AZ IDs** (not just AZ names like `us-east-1a`) across accounts to avoid cross-AZ data transfer fees.
  - Sharing via AWS RAM itself is free; charges apply only to the underlying consumed resources.
  - Common use cases include sharing centralized VPCs/subnets from a parent account to child accounts, routing cloud-to-on-premises traffic through a Hub account, and separating Landing Zone OUs (`Infrastructure OU`, `Security OU`, `Workload OU`).
- **Monitoring & automation:** Combine **Amazon EventBridge** for sharing notifications with **AWS CloudTrail** for audit logging, and manage shares via Infrastructure as Code (Terraform / CloudFormation) rather than manual console actions.

---

### 3. AWS Security Agent — Automating Design Review, Code Review & Pentest
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.3.png)
**Speaker:** Thinh — Steel Solution

- **Three core capabilities & trial quotas:**
  - *Design Review:* Scans infrastructure architectures (such as Terraform code) to flag misconfigurations like internet-facing EC2 instances placed in public subnets (trial includes 200 reviews/month for 2 months).
  - *Security Review (Code/CI-CD):* Integrates with GitHub/GitLab Pull Requests to analyze vulnerabilities along application flows and suggest code fixes directly (trial includes 1,000 reviews).
  - *Automated Pentest:* Automatically maps attack graphs and tests running applications like a real user through sign-in and UI flows (2-month trial with 400 task-hours/month).
- **Demo results, environment rules & Q&A:** Emphasized running automated pentests strictly in **SIT/UAT** environments rather than production. Sample scan output reported severity counts (e.g., 3 High, 3 Medium), risk scores, detailed descriptions, reproduction steps, and evidence for developer verification. Q&A covered the AWS Shared Responsibility Model and integrating internal GitLab instances or private Amazon S3 buckets to sync source code securely.

---

### 4. Amazon Bedrock AgentCore — Runtime & Memory
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.4.png)
**Speaker:** Nguyen Xuan An — Leader, AWS Student Builder Group (HCMUTE)

- **Context & ecosystem:** Distinguished AI Agents, Agentic AI, and Agentic Systems, introducing **Amazon Bedrock AgentCore** as a managed platform bridging prototypes to production across Runtime, Memory, Gateway, Browser Tool, Code Interpreter, Identity, and Observability with multi-protocol support (`HTTP`, `MCP`, `A2A`, `A2U`).
- **AgentCore Runtime:** Runs serverless sessions inside isolated **MicroVMs** (hosted on EC2 Spot Instances) packaging the agent's Docker image, supporting both streaming and non-streaming responses. Developers push Docker/Zip bundles to ECR/S3 while AgentCore + CodeBuild provision infrastructure and endpoints (noting that new accounts may need a CodeBuild quota increase). Billing covers active CPU execution (idle wait time is not billed) and memory consumption.
- **AgentCore Memory:**
  - *Short-term Memory:* Synchronously persists raw conversation history by `sessionId` / `actorId` and supports Git-like **branching** to isolate context across sub-agents.
  - *Long-term Memory:* Asynchronously extracts structured memories from short-term logs using strategies such as **Summary** (reducing token usage), **User Preference**, **Semantic** (facts/terminology), and **Episodic** (task execution patterns).
- **Console demo & community sharing:** Demonstrated creating Runtime and Memory resources via the AWS Console and CLI (`agentcore configure` / `deploy`), and shared learning advice alongside the AWS Student Builder Group network across universities in Ho Chi Minh City.

---

### 5. Kiro Crew — Autonomous AI Agent, Security & Code Review Applications
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.5.png)
**Speakers:** Hieu Nghi & Khoa (Tech Lead, ACB)

- **Introduction & security guardrails (Hieu Nghi):** **Kiro Crew** is a 24/7 autonomous agent client in the AWS Kiro ecosystem (comparable to OpenClaw) deployed on personal machines or VPS/EC2 instances to run scheduled jobs and respond remotely via phone, Slack, Telegram, or Discord. It persists developer lessons and workflows as semantic memory/knowledge graphs and reusable skills, while enforcing security guardrails: blocking access to local credential/secret files, redacting sensitive values in chat history, and requiring explicit user approval before destructive or deployment actions.
- **Live demos in engineering workflows (Khoa):**
  - *Telegram integration & cron jobs:* Demonstrated querying AWS resource health (CPU, DB storage) and creating APIs/GitHub Pull Requests via Telegram, backed by two cron jobs (5-minute AWS health checks and an 8:00 AM daily tech news digest).
  - *Automated Code Review app:* Built on Kiro Crew to ease Tech Lead review bottlenecks from high PR volume—loading engineering standards (security, logging, REST API conventions) and system prompts to post grounded review comments and fix suggestions directly on GitHub PRs.
  - *Artifact generation:* Showed the agent gathering weekly IT recruitment data and generating an interactive salary/role summary dashboard.
- **Q&A & minigame:** Discussed context-window and token-cost optimization (auto-compact, monitoring token breakdown, pruning unused memory/steering files, and delegating subtasks to lighter models such as Haiku), followed by a review minigame covering Spec-driven development, Kiro's 5 clients (`IDE`, `CLI`, `Crew`, `Web`, `Mobile`), and supported model families.

---

## Knowledge gained & application

- **Voice AI & guardrail engineering:** Confirmed that cascaded STT → LLM → TTS pipelines remain more practical when Vietnamese accuracy and domain vocabulary matter, and reinforced why deterministic text normalization and pre-output guardrails are essential before user-facing delivery.
- **Multi-account governance & security testing:** Learned to verify **AZ IDs** in AWS RAM to prevent hidden cross-AZ transfer costs, enforce SCP + IAM + RAM intersections, and restrict automated pentesting strictly to non-production SIT/UAT environments.
- **Stateful agent runtime & token discipline:** Compared managed **Bedrock AgentCore** MicroVM isolation and branching memory against self-hosted ECS Fargate + DynamoDB checkpointing, and picked up practical token-management habits (auto-compact, steering-file hygiene, and routing lighter tasks to smaller models).

## Event photos

![First Cloud AI Journey: Weekly Meet Up 24/10](https://img.youtube.com/vi/dJiP5890kTg/maxresdefault.jpg)

***Figure 1. Recording thumbnail of the First Cloud AI Journey: Weekly Meet Up 24/10 event.***

## Conclusion

The **First Cloud AI Journey: Weekly Meet Up 24/10** offered hands-on perspectives across Voice AI, AWS multi-account networking, automated application security, managed agent runtimes, and autonomous developer workflows. The real-world benchmarks, cost figures, and safety guardrails shared by practitioners provide directly applicable references for building production cloud and AI systems.
