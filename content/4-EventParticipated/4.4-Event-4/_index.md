---
title: "Event 4"
date: 2026-08-24
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# AWS FCAJ Community Day - August 2026

## Event overview

- **Event:** AWS Community Day August 2026 (AWS FCAJ Community Day)
- **Date:** August 22, 2026
- **Organizer:** AWS First Cloud AI Journey (FCAJ) Community
- **Recording:** [AWS FCAJ Community Day (YouTube)](https://www.youtube.com/watch?v=25BbjYNwewk)
- **Main topics:** Serverless application patterns, database cost and performance optimization via data archiving, Vision AI and OCR on AWS, Agentic AI Ops (`AWS DevOps Agent`), migrating a local GenAI product to AWS, Agentic Decision Intelligence in finance with Amazon QuickSight and applying AWS engineering principles outside AWS.

I attended this session to learn from production engineering experiences shared by engineers and interns across software outsourcing, banking, SRE and cloud-native teams.

---

## Speakers and session breakdown

### 1. Developing applications with AWS Serverless
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.1.png)
**Speaker:** Lam Tuan Kiet — Senior Engineer, FPT Software
- **Core Serverless concepts & architecture:** Developers focus on application code without managing servers or operating systems, relying on automatic scaling (including scale to zero) and pay-per-use billing. The core event-driven stack centers on four AWS services: **AWS Lambda**, **Amazon API Gateway**, **Amazon DynamoDB**, and **Amazon S3**.
- **Traditional vs. Serverless comparison:** Evaluated across five dimensions: infrastructure management, deployment unit (monolith/container vs. function), scaling mechanism, cost model, and availability.
- **Trade-offs and mitigations:**
  - *Cold start:* Keep pre-warmed concurrency for latency-sensitive endpoints at a modest cost increase.
  - *Debugging & tracing:* Since cloud behavior is hard to replicate completely locally, maintain a dedicated AWS dev environment provisioned via CI/CD.
  - *Vendor lock-in:* Tight coupling with the AWS ecosystem when migrating to other clouds or on-premises environments.
  - *24/7 steady traffic costs:* For constant, predictable workloads, Serverless can cost more than containers; measure traffic first before deciding whether to move to container-based compute.
  - *Deployment package limits:* Address Lambda's 250 MB package size limit (common with large AI dependencies) using **Lambda Layers**.
  - *Database connections:* Prevent connection exhaustion from concurrent Lambda invocations by placing **Amazon RDS Proxy** in front of relational databases.
- **Four common Serverless patterns:** (1) Synchronous API (API Gateway + Lambda + DB), (2) Authentication (Amazon Cognito + API Gateway Authorizer), (3) Scheduled Job (EventBridge Scheduler + Lambda), and (4) Event-driven Queue (Amazon SQS + Lambda for asynchronous tasks such as sending emails).
- **Project structure & Q&A:** Demonstrated organizing Lambda handlers, shared libraries, and infrastructure code separately, and discussed using Serverless for internal banking applications active only during business hours to eliminate idle resource waste.

---

### 2. Optimize database cost and performance with data archiving
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.2.png)
**Speakers:** Ly Hoang Viet (AWS Community Builder, DevOps) & Nguyen Tuan Kiet (Software / Data Engineer) — VPBank
- **Problem & data classification:** Long-running RDS databases grow continuously, driving up storage costs and slowing queries even with indexes. The proposed approach separates **Hot data** (under 1 year, frequently queried, kept in RDS) from **Cold data** (rarely accessed historical rows, archived to cheaper storage).
- **Archiving architecture:**
  - Move historical records to **Amazon S3** and query them on demand using **Amazon Athena**.
  - *Initial load:* Use **AWS DMS** to extract historical data into a raw S3 prefix, then partition it using **AWS Glue**.
  - *Daily incremental job:* Schedule **Amazon EventBridge** + **AWS Lambda** + **AWS Glue** overnight to archive aging records periodically.
  - *Benefits & trade-offs:* Shrinks RDS storage footprint and speeds up operational queries, with optional S3 Lifecycle/Glacier transitions for deeper savings; the trade-off is higher pipeline complexity requiring duplicate-prevention and error monitoring.
- **Live demo & cost estimation:**
  - Demonstrated archiving RDS PostgreSQL rows older than 90 days via AWS DMS to raw S3, partitioning in Hive style (`year/month/day`) with AWS Glue, deleting 629 archived rows from RDS, and verifying queries in Amazon Athena.
  - *Initial load estimate (DMS `t3.medium` + 2 Glue workers):* ~\$1.48 USD for 100 GB (4h DMS, 1h Glue) and ~\$8.88 USD for 1 TB (24h DMS, 6h Glue); daily incremental cost is driven mainly by Glue worker runtime while EventBridge, Step Functions, and Lambda costs are negligible.
- **Key principles & Q&A:** Summarized five keywords (*Categorize data, incremental processing, optimizing data format, right-size compute, keep data accessible*) and addressed DMS Multi-AZ support, query acceleration via partitioning and open table formats (Apache Iceberg / Hudi), and Redshift integration.

---

### 3. Vision AI, Text-to-Image, Image-to-Text & OCR on AWS
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.3.png)
**Speaker:** Huynh Hoang Long — Solutions Architect Intern, eCloudValley
- **Technology foundations:** Explained **Diffusion** models (transforming noise into coherent images guided by prompts in latent space), **OCR** combined with AI semantic understanding (for documents such as ID cards and license plates), and **Vision AI** for overall scene comprehension.
- **AWS architecture & demo:** Combined **Amazon S3** and **AWS Lambda** to invoke image-generation models (using Claude for prompt enrichment and negative prompt support) and **Amazon Rekognition** for image-to-text analysis, moderation, and face detection. A backup demo analyzed an event poster with Rekognition, extracting text and detecting 9 faces with estimated age ranges and emotions.
- **Cost note:** Pay-as-you-go billing totaled roughly \$5.06 USD during experimentation; optimizing image dimensions beforehand reduces both latency and inference cost.

---

### 4. Agentic AI Ops on AWS — Inside AWS DevOps Agent
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.4.png)
**Speaker:** Tran Dai Vi — Cloud Ops Engineer, VIB
- **Role & four core capabilities:** Acts as an AI on-call engineer supporting **Detect, Investigate, Resolve, and Prevent**:
  1. Automatically investigates and produces root-cause reports when a **CloudWatch Alarm** fires.
  2. Recommends proactive infrastructure improvements based on past incidents.
  3. Provides a natural-language operations assistant (useful in regulated banking environments with restricted console access).
  4. Assists Release Management by reviewing code against policies/dependencies and suggesting tests.
- **Investigation workflow & security:** Builds service dependency **Topology** maps alongside organizational knowledge (runbooks and architecture docs) and runs a 5-step hypothesis-driven investigation: alert ingestion → hypothesis generation → deep log/metric investigation → root cause with evidence → remediation plan (enforcing **human-in-the-loop** execution). Access is isolated via **Agent Space** using read-only IAM policies, SSO login without direct AWS Console access, multi-account support, and integrations with Grafana, Datadog, GitHub/GitLab, PagerDuty, and Slack.
- **Demo & cost:** Demonstrated Agent Space configuration, MCP/Slack chat, incident reports, and topology views, with an estimated cost of ~\$0.08 USD per investigation.

---

### 5. From local to global: Migrating a product to AWS
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.5.png)
**Speaker:** Tran Vu Bao Ngoc — SRE Intern, Accenture Vietnam
- **Product context & local pain points:** Built a web app helping writers draft social and article content (similar to QuillBot), combining **Tavily** web search grounding to reduce hallucinations, grammar checks, style improvements, and a document editor. Local development suffered from manual `.env` sharing over chat, no single source of truth, *"it works on my computer"* issues, and lack of centralized logs/audit trails.
- **AWS architecture:** GitHub + IAM Identity Center → **AWS Amplify Hosting** (React SPA with Google SSO via **Amazon Cognito**) → **Amazon API Gateway** → **AWS Lambda** → **Amazon DynamoDB** & **Amazon S3** (content and document versions) → **Amazon Bedrock** (Global Inference).
- **Azure OpenAI vs. Amazon Bedrock & lessons learned:** Replaced high-latency lab keys on Azure OpenAI (30–40s on O4-mini, GPT-5, GPT-4.1) with **Amazon Bedrock**, pairing **Claude Haiku 4.5** for high-volume grammar checks and **Claude Sonnet 4.6** with guardrails for creative rewriting and prompt-injection protection. Key takeaways included planning around Free Tier budget constraints (migrating off Supabase to Cognito + DynamoDB + S3) and focusing cost optimization on AI inference.

---

### 6. Agentic Decision Intelligence (ADI) in Finance & Amazon QuickSight Demo
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.6.png)
**Speakers:** Xuan Le & Hieu Nghi
- **Business context & 6-step ADI framework (Xuan Le):** On a 60,000 billion VND loan portfolio (1,000 billion VND monthly revenue), a 5% forecast error equals 50 billion VND. To move from end-of-month reporting to daily explainable forecasting, the ADI loop combines quantitative modeling with AI agents and human approval:
  1. Collect loan state transitions (`B0` healthy, `B1–B4` overdue, `Write-off`).
  2. Estimate next-month state transition matrices via **Markov Chains**.
  3. Select optimal interventions (such as early payment reminders) using a **Markov Decision Process (MDP) Agent**.
  4. Run 10,000 **Monte Carlo** simulations to produce expected revenue distributions and budget miss probabilities.
  5. Translate mathematical outputs into executive narratives using an **LLM Explanation** layer.
  6. Require auditable human sign-off (approve, reject, or adjust).
- **Governance & QuickSight demo (Xuan Le & Hieu Nghi):** Proposed orchestrating workflows with **AWS Step Functions** using a fail-closed pattern (halting for human intervention on data or constraint failures) across a 5-layer architecture integrating **Bedrock AgentCore** and **Amazon QuickSight**. Hieu Nghi demonstrated uploading a cleaned loan dataset to QuickSight, generating AI dashboards, tracing data lineage, building explanatory stories, and running natural-language Q&A—highlighting the need to disable QuickSight cleanly after the 30-day free trial to avoid high recurring charges.

---

### 7. AWS principles beyond AWS
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.7.png)
**Speaker:** Huynh Nguyen Quoc Bao — Cloud Native Developer, Endava Vietnam
- **Applying CloudWatch troubleshooting outside AWS:** Faced with a failing Jenkins/Docker/Kubernetes/Helm deployment pipeline in a non-AWS private cloud environment, the speaker applied the AWS CloudWatch troubleshooting mindset—treating the failed build as an alarm, inspecting logs for error behavior, checking pod/node state, and reproducing locally—to isolate a Helm template change.
- **Evaluating Amazon Inspector from production experience:** Because enterprise projects surface dozens or hundreds of CVEs daily, teams cannot patch every alert blindly. Through a 7-step manual triage process (checking whether affected packages and functions are actually called, reachable, and impactful to databases or users), the presentation emphasized that tools like **Amazon Inspector** are an initial detection layer that still require product-specific engineering context.
- **Learning takeaway:** Focus on the underlying engineering principles and problems AWS services solve rather than memorizing console clicks, making those skills transferable across any cloud or on-premises stack.

---

## Knowledge gained & application

- **Serverless & async processing trade-offs:** Confirmed why offloading heavy workloads to **Amazon SQS + AWS Lambda** fits asynchronous jobs well, while steady 24/7 services or database-heavy Lambdas require measuring container costs and connection pooling (`RDS Proxy`).
- **Database lifecycle & cost hygiene:** Learned practical criteria for separating Hot vs. Cold data (`RDS` vs. `S3 + Glue + Athena`) and reinforced the importance of strict Free Tier / trial tracking (for services such as QuickSight or Bedrock inference).
- **Agentic AI reliability & security:** Reinforced the value of read-only least-privilege IAM boundaries (`Agent Space`), guardrails, fail-closed workflows, and keeping humans in the loop for production changes and financial decisions.

## Event photos

![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.png)

***Figure 1. Recording thumbnail of the AWS FCAJ Community Day - August 2026 event.***

## Conclusion

The **AWS FCAJ Community Day - August 2026** provided a practical look at how engineering teams design, operate, and optimize cloud and AI workloads in production—from Serverless patterns and S3 data archiving to Agentic AI Ops and fail-closed decision systems. Its emphasis on engineering trade-offs, cost awareness, and transferable cloud principles offered valuable guidance for ongoing projects.
