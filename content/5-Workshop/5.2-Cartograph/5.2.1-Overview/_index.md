---
title: "Overview"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### What Cartograph actually does

**Cartograph** takes a public TypeScript or JavaScript GitHub repository, parses its files deterministically, turns the imports and exports into an interactive dependency graph, and backs an AI Q&A assistant with the real graph data. Rather than letting an LLM guess how modules wire together, Cartograph computes file nodes, import edges, blast radius, and shortest dependency paths from static analysis first, then restricts the agent to summarizing and querying those verified records.

---

### How the pieces fit together

The codebase is split across four runtime layers so heavy parsing and stateful AI conversations stay off the Next.js request path:

- **Web app & API (`cartograph-web`):** **Next.js 16** (App Router), **TypeScript 5**, **Tailwind CSS v4**, **React Flow (`@xyflow/react`)**, and **`@dagrejs/dagre`** for deterministic directory folding and left-to-right layout.
- **Auth & multi-tenancy:** **Clerk** handles user sessions, organizations, and JWT claims, synced bidirectionally with **Supabase** through webhooks.
- **Database & progress updates:** **Supabase (PostgreSQL)** stores `projects`, `analyses`, `files`, `edges`, `routes`, `explanations`, and `file_roles` behind Row-Level Security (`org_id = auth.jwt() ->> 'org_id'`), and streams stage changes via **Supabase Realtime**.
- **Static parser (`parser/`):** A standalone workspace package using the **TypeScript Compiler API (`typescript`)** (`ts.createSourceFile`) directly, with framework adapters for **Next.js**, **NestJS**, **Express**, and **React**.
- **AI agent (`cartograph-agent`):** A **Node.js / TypeScript** HTTP + SSE server (`cartograph-agent/src/server.ts` on port `2024`) built with **LangGraph (`@langchain/langgraph`)** and **`deepagents`**, restricted to seven read-only `/api/agent/*` tools.
- **Conversation memory:** **Amazon DynamoDB** (`DynamoDBCheckpointSaver`) persists multi-turn LangGraph checkpoints and pending writes across ECS Fargate tasks using a zero-dependency AWS SigV4 HTTP client.
- **Async ingestion:** **Amazon SQS**, **AWS Lambda** (`lambda/parse-worker.ts`), and **Amazon S3** (commit-SHA tarball cache) offload repository downloading and AST parsing from `cartograph-web`.
- **Container hosting & CI/CD:** **Amazon ECR**, **Amazon ECS Fargate (`linux/arm64`)**, **Application Load Balancer (ALB)**, and **GitHub Actions** (`.github/workflows/deploy-agent.yml`).

---

### System architecture

![Cartograph AWS system architecture](/images/Cartograph/2-Proposal/Cartograph_architecture.png)

---

### Request and data flows

#### 1. Repository analysis (async ingestion)

1. A signed-in user submits a public GitHub URL from the dashboard, hitting `POST /api/analyses`.
2. Next.js runs `prepareAnalysisRun` to check Clerk organization ownership and insert an `analyses` row in Supabase.
3. `dispatchAnalysisExecution` looks for `ANALYSIS_SQS_QUEUE_URL`. If it is set, the route publishes a job (`analysisId`, `projectId`, `orgId`, `parsedUrl`) to **Amazon SQS**; otherwise it falls back to local `after()` execution.
4. **AWS Lambda** (`lambda/parse-worker.ts`) picks up the SQS message, fetches repository metadata and the target commit SHA from GitHub, checks **Amazon S3** (`CARTOGRAPH_S3_CACHE_BUCKET`) for a cached archive (`tarballs/<owner>/<repo>/<commitHash>.tar.gz`), downloads the tarball from GitHub only on a cache miss, parses the AST, and writes `files`, `edges`, `routes`, and `coverage` into **Supabase**.
5. PostgreSQL triggers broadcast stage transitions (`fetch -> select -> parse -> store`) over **Supabase Realtime** so the browser updates live and renders the graph in React Flow.

#### 2. AI Q&A (Ask pane)

1. On a completed analysis, asking a question in the workspace hits `POST /api/analyses/[id]/ask`.
2. Next.js verifies organization membership and mints a short-lived HS256 token (`mintAgentCredential`, scope `agent:read`) signed with `SUPABASE_JWT_SECRET`.
3. Next.js sends the prompt and `analysisCredential` (along with `X-User-Id` and `X-Internal-Secret`) through the **ALB** to **`cartograph-agent`** on **ECS Fargate**.
4. `cartograph-agent` restores thread history from **Amazon DynamoDB** (`DYNAMODB_CHECKPOINTS_TABLE`), calls its seven read-only tools against `/api/agent/*` on `cartograph-web`, streams SSE events (`thread`, `tool_start`, `tool_end`, `text`, `done`) back to the UI, and saves updated checkpoints back to DynamoDB.

---

### What we will set up

By the end of modules `5.2.2` through `5.2.6`, you will have a working deployment with:

- External accounts and secrets ready for **Clerk**, **Supabase**, **Google Gemini**, and optionally **LangSmith**.
- **Amazon S3**, **Amazon DynamoDB**, **Amazon SQS**, **AWS Lambda**, **Amazon ECR**, **Application Load Balancer**, and **Amazon ECS Fargate (`linux/arm64`)** running in your AWS account.
- Automated `linux/arm64` builds and ECS deployments via GitHub Actions whenever `cartograph-agent/` changes.
- End-to-end verification across auth, async parsing, stateful agent Q&A, and analysis cleanup, followed by a reverse-order teardown of every AWS resource created.
