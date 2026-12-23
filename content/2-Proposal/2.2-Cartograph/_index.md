---
title: "Cartograph"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

### 1. Problem statement

Modern engineering teams increasingly ship code generated across multiple AI-assisted sessions that no single developer has read end-to-end. Over time, repositories accumulate unchosen structural complexity: multi-layer barrel re-exports, high fan-in utility modules, and hidden cross-module dependencies.

Key limitations include:
- **Structural blindness at scale:** Answering basic dependency questions (*what does this file import, what depends on it, what breaks if it changes*) manually breaks down once a codebase grows beyond a few dozen files.
- **Unreliable AI-only code maps:** Asking an LLM to infer repository architecture directly without static verification introduces hallucinated edges and missed imports, making the resulting diagram untrustworthy for refactoring decisions.
- **Lack of shared organization context:** Individual local diagrams are ephemeral and hard to share across teams; engineers joining a project need a persistent, organization-scoped dependency map rather than re-analyzing the codebase individually.

---

### 2. Solution

**Cartograph** is a developer intelligence platform built around a **deterministic-first principle**: every node, dependency edge, blast radius, and shortest dependency path is computed from static Abstract Syntax Tree (AST) parsing (`ts-morph`), while AI operates strictly as a grounded explanation and reasoning layer over verified graph data.

Core features include:
- **Deterministic AST parsing & coverage reporting:** A standalone `ts-morph` parser scans public TypeScript/JavaScript repositories, resolves relative imports, `tsconfig` aliases, monorepo workspaces, `.js`-to-`.ts` ESM mappings, re-exports, dynamic `import()`, `require()`, and `type-only` edges, while explicitly reporting unresolved imports and coverage reasons.
- **Interactive dependency canvas:** A three-column workspace built with React Flow (`@xyflow/react`) and `@dagrejs/dagre` supporting deterministic directory folding, row-level edge routing, focus highlighting, `⌘K` client-side command palette search, and direct `commitHash#L{line}` GitHub source links.
- **Pure graph math & blast-radius tracing:** Instant client-side computation of fan-in/fan-out metrics, dependency cycles, N-hop blast radius, and BFS shortest dependency paths (`A → … → B`).
- **Framework adapters:** Pluggable adapters for Next.js, NestJS, React, and Express that classify file roles and extract concrete routes without coupling framework logic into the core parser.
- **Grounded AI explanations & LangGraph agent Q&A:** Cached file/folder explanations and role classifications traced via LangSmith, paired with a LangGraph deep agent (`cartograph-agent`) constrained to 7 read-only graph tools and evaluated against hallucinated file paths.
- **Multi-tenant workspaces:** Organization-scoped analyses powered by Clerk Organizations and enforced at the database layer via Supabase PostgreSQL Row-Level Security (RLS).

---

### 3. Technologies used

- **Frontend & Web Runtime:** Next.js 16 (App Router, Server Actions), TypeScript 5, Tailwind CSS v4, React Flow (`@xyflow/react`), and `@dagrejs/dagre`.
- **Static Analysis:** Standalone `ts-morph` AST parser package with automated dependency boundary checks (`parser/check-deps.ts`) and framework adapters.
- **AI & Agent Orchestration:** LangGraph (`cartograph-agent` containerized on `linux/arm64`), LangSmith (execution tracing and evaluation suites), and pinned Gemini / OpenAI / Anthropic model clients.
- **Authentication & Database:** Clerk (Organizations, session JWT claims, webhooks) and Supabase PostgreSQL with Row-Level Security (RLS) and Realtime progress streaming.
- **AWS Cloud Infrastructure:** Amazon ECS Fargate (ARM64), Amazon ECR, Application Load Balancer (ALB), AWS WAF, Amazon SQS, AWS Lambda, Amazon S3, Amazon DynamoDB, VPC Gateway Endpoints, IAM, SSM Parameter Store, AWS KMS, Amazon CloudWatch, and AWS Budget.
- **CI/CD & DevOps:** Multi-stage `linux/arm64` Docker builds, GitHub Actions (QEMU/Buildx → Amazon ECR → ECS Fargate rolling deployment), Vercel, and CodeRabbit.

---

### 4. Infrastructure architecture

Cartograph uses a decoupled hybrid architecture separating the interactive web frontend on Vercel from containerized AI agent execution and asynchronous repository ingestion in a Multi-AZ AWS VPC:

- **Frontend (Vercel) & External Services:** The Next.js 16 web application on Vercel integrates directly with **Clerk** (authentication and organization JWTs), **Supabase** (PostgreSQL + RLS + Realtime), and **LangSmith** (tracing), while proxying AI agent requests with `X-Internal-Secret` and `X-User-Id` headers.
- **Edge Protection & Load Balancing:** **AWS WAF** inspects incoming proxy traffic and filters direct access before forwarding requests through the **Internet Gateway** to an **Application Load Balancer (ALB)** spanning two Availability Zones.
- **Containerized Agent Tier (Multi-AZ Public Subnets):** **Amazon ECS Fargate** (`linux/arm64`) runs `cartograph-agent` tasks across AZ 1 and AZ 2 to serve SSE-streaming Q&A sessions.
- **Asynchronous Ingestion & Storage:** **Amazon SQS** offloads heavy repository cloning and AST parsing to an **AWS Lambda** worker (`lambda/parse-worker.ts`). A **VPC Gateway Endpoint** routes internal traffic privately to **Amazon S3** (repository tarballs and large AST graph JSON) and **Amazon DynamoDB** (LangGraph conversation checkpoints and session state).
- **Security & Observability:** **IAM**, **SSM Parameter Store**, and **AWS KMS** manage permissions and secrets, while **Amazon CloudWatch** and **AWS Budget** provide runtime monitoring and cost alerts.

Overall architecture diagram:

![Cartograph AWS system architecture](/images/Cartograph/Cartograph_architecture.png)

---

### 5. Estimated costs

System architecture decisions are structured to minimize ongoing operational costs within AWS Free Tier and AWS Credits limits:
![Estimated cost](/images/Cartograph/Cartograph_cost.png)
- **ARM64 compute efficiency:** Targeting `linux/arm64` images on Amazon ECS Fargate and AWS Lambda leverages AWS Graviton pricing efficiency for containerized Node.js workloads.
- **Zero-NAT private AWS storage access:** Using **VPC Gateway Endpoints** for Amazon S3 and DynamoDB keeps storage traffic inside the AWS backbone without incurring NAT Gateway hourly and data-processing charges.
- **Event-driven parsing:** Offloading AST parsing from always-on servers to **Amazon SQS + AWS Lambda** ensures compute for repository ingestion is billed only per execution.
- **Multi-layer caching:** Repository tarball caching on S3, server-side in-memory LRU context caching, and cached AI explanations in Supabase eliminate redundant GitHub downloads, repeated database pagination, and duplicate LLM calls.
- **Cost governance:** Configured **AWS Budget** alerts alongside **Amazon CloudWatch** metrics to track resource consumption proactively.

---

### 6. Demo

The production application is fully deployed and accessible online:

- Production App URL: [https://cartograph-web.vercel.app/](https://cartograph-web.vercel.app/)

Feature screenshots:
![Dashboard analysis](/images/Cartograph/cartograph_demo.png)

