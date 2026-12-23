---
title: "Overview"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### Introduction

**Cartograph** transforms public TypeScript and JavaScript GitHub repositories into interactive dependency graphs and provides a stateful Q&A assistant grounded strictly in parsed Abstract Syntax Tree (AST) edges. Rather than asking an LLM to guess how modules connect, Cartograph computes every file node, import edge, blast radius, and shortest dependency path deterministically from static analysis, leaving the AI layer to summarize and walk verified graph data.

---

### Core components

- **Frontend & web API (`cartograph-web`):** Built with **Next.js 16** (App Router), **TypeScript 5**, **Tailwind CSS v4**, **React Flow (`@xyflow/react`)**, and **`@dagrejs/dagre`** for deterministic left-to-right directory folding and graph layout.
- **Authentication & multi-tenancy:** **Clerk** manages user sessions, organizations, and JWT claims, synchronized bidirectionally with **Supabase** via webhooks.
- **Database & real-time progress:** **Supabase (PostgreSQL)** stores projects, analyses, files, edges, routes, explanations and roles protected by Row-Level Security (`org_id = auth.jwt() ->> 'org_id'`), and streams stage transitions over **Supabase Realtime**.
- **Static analysis (`parser/`):** Standalone parser package using the official **TypeScript Compiler API (`typescript`)** (`ts.createSourceFile`) with framework adapters for **Next.js**, **NestJS**, **Express**, and **React**.
- **AI Agent (`cartograph-agent`):** Standalone **Node.js / TypeScript** HTTP + SSE service (`cartograph-agent/src/server.ts` on port `2024`) built with **LangGraph (`@langchain/langgraph`)** and **`deepagents`**, constrained to seven read-only `/api/agent/*` lookup tools.
- **Persistent conversation state:** **Amazon DynamoDB** (`DynamoDBCheckpointSaver`) stores multi-turn LangGraph thread checkpoints and pending writes across ECS Fargate tasks using a zero-dependency AWS SigV4 HTTP client.
- **Asynchronous ingestion pipeline:** **Amazon SQS**, **AWS Lambda** (`lambda/parse-worker.ts`), and **Amazon S3** (tarball caching by commit SHA) offload heavy repository cloning and parsing from the Next.js request lifecycle.
- **Container deployment & CI/CD:** **Amazon ECR**, **Amazon ECS Fargate (`linux/arm64`)**, **Application Load Balancer (ALB)**, and **GitHub Actions** (`.github/workflows/deploy-agent.yml`).

---

### System architecture

![Cartograph AWS system architecture](/images/Cartograph/2-Proposal/Cartograph_architecture.png)

---

### Data flows

#### 1. Repository analysis flow (async ingestion)

1. An authenticated user submits a public GitHub URL in the dashboard, invoking `POST /api/analyses`.
2. Next.js calls `prepareAnalysisRun` to verify Clerk organization ownership and create an `analyses` row in Supabase.
3. `dispatchAnalysisExecution` checks `ANALYSIS_SQS_QUEUE_URL`. When configured, it sends a job message (`analysisId`, `projectId`, `orgId`, `parsedUrl`) to **Amazon SQS**; otherwise it falls back to local `after()` execution.
4. **AWS Lambda** (`lambda/parse-worker.ts`) consumes the SQS message, fetches GitHub metadata and commit SHA, checks **Amazon S3** (`CARTOGRAPH_S3_CACHE_BUCKET`) for a cached tarball (`tarballs/<owner>/<repo>/<commitHash>.tar.gz`), downloads from GitHub on cache miss, parses the repository AST, and writes `files`, `edges`, `routes`, and `coverage` into **Supabase**.
5. PostgreSQL triggers broadcast stage changes (`fetch -> select -> parse -> store`) through **Supabase Realtime** to the browser, which renders the graph in React Flow.

#### 2. AI Q&A flow (Ask pane)

1. When a user asks a question on a completed analysis, the browser calls `POST /api/analyses/[id]/ask`.
2. Next.js verifies ownership and mints a short-lived HS256 token (`mintAgentCredential`, scope `agent:read`) signed with `SUPABASE_JWT_SECRET`.
3. Next.js forwards the question and `analysisCredential` (attaching `X-User-Id` and `X-Internal-Secret`) through the **ALB** to **`cartograph-agent`** on **ECS Fargate**.
4. `cartograph-agent` loads prior thread state from **Amazon DynamoDB** (`DYNAMODB_CHECKPOINTS_TABLE`), invokes its seven read-only tools against `/api/agent/*` on `cartograph-web`, streams SSE events (`thread`, `tool_start`, `tool_end`, `text`, `done`) back to the UI, and persists updated checkpoints to DynamoDB.

---

### What you will build in this workshop

By completing modules `5.2.2` through `5.2.6`, you will:

- Prepare third-party services (**Clerk**, **Supabase**, **Google Gemini**, and optional **LangSmith**) and local tooling.
- Provision **Amazon S3**, **Amazon DynamoDB**, **Amazon SQS**, **AWS Lambda**, **Amazon ECR**, **Application Load Balancer**, and **Amazon ECS Fargate (`linux/arm64`)**.
- Configure GitHub Actions to build and deploy `cartograph-agent` automatically to ECS Fargate.
- Connect the Next.js application to your AWS backend, run four end-to-end verification tests, and clean up all AWS resources safely.
