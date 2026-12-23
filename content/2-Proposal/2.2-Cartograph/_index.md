---
title: "Cartograph"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

### 1. Problem statement

When a TypeScript or JavaScript codebase grows beyond a few dozen files—especially when large parts of it are written across separate AI coding sessions—nobody on the team holds the full file structure in their head anymore. Answering simple questions like what imports a helper, what breaks if a module changes, or why file A pulls in file B means jumping through barrel `index.ts` re-exports one file at a time.

Relying purely on an LLM to summarize repository structure does not solve this either. Without deterministic static parsing, models miss alias imports or invent connections that do not exist, and an architecture diagram that is only mostly right cannot be trusted during refactoring. On top of that, local diagrams generated on one developer's laptop are hard to share when new teammates join an organization.

---

### 2. Solution

Cartograph builds an interactive dependency map directly from static analysis and uses AI strictly as an explanation and Q&A layer over verified graph data. Every node, edge, blast radius, and shortest dependency path comes from parsing the code rather than LLM guesses.

Main capabilities:
- **Standalone TypeScript AST parser:** Scans public GitHub TypeScript/JavaScript repositories, resolves relative imports, `tsconfig` path aliases (`extends` and `references`), monorepo workspace packages, ESM `.js`-to-`.ts` mappings, re-exports, dynamic `import()`, `require()`, and `type-only` imports, while explicitly reporting unresolved specifiers and coverage percentages.
- **Interactive dependency workspace:** Folds directories deterministically from deepest folder upward into a React Flow (`@xyflow/react`) and `@dagrejs/dagre` map, supporting folder expansion, `⌘K` client-side search, and direct `commitHash#L{line}` GitHub source links.
- **In-memory graph math:** Computes fan-in/fan-out, dependency cycles, N-hop blast radius, and BFS shortest paths (`A → … → B`) in the browser from loaded edges.
- **Framework adapters:** Isolates Next.js, NestJS, React, and Express conventions in separate adapters so file roles and syntax-verified routes do not leak into the core parser.
- **Grounded explanations and agent Q&A:** Caches file explanations and role classifications with LangSmith tracing, paired with a LangGraph agent (`cartograph-agent`) restricted to seven read-only `/api/agent/*` tools and checked against hallucinated file paths.
- **Multi-tenant workspaces:** Scopes projects and analyses to Clerk organizations enforced at the database layer through Supabase PostgreSQL Row-Level Security (RLS).

---

### 3. Technologies used

- **Frontend and web API:** Next.js 16 (App Router, Server Actions), TypeScript 5, Tailwind CSS v4, React Flow (`@xyflow/react`), and `@dagrejs/dagre`.
- **Static analysis:** Standalone `parser/` package built on the TypeScript Compiler API (`typescript`) with dependency boundary checks (`parser/check-deps.ts`) and framework adapters.
- **AI and evaluation:** LangGraph (`cartograph-agent` running on Node.js), `deepagents`, LangSmith (tracing and offline evals), and pinned Gemini, OpenAI, and Anthropic model clients.
- **Auth and database:** Clerk (Organizations, JWT claims, webhooks) and Supabase PostgreSQL with RLS and Realtime progress updates.
- **AWS infrastructure and CI/CD:** Amazon ECS Fargate (`linux/arm64`), Amazon ECR, Application Load Balancer (ALB), AWS WAF, Amazon SQS, AWS Lambda, Amazon S3, Amazon DynamoDB, VPC Gateway Endpoints, IAM, SSM Parameter Store, AWS KMS, Amazon CloudWatch, AWS Budget, GitHub Actions, and Vercel.

---

### 4. Infrastructure architecture

Cartograph separates the interactive web frontend on Vercel from heavy repository parsing and stateful agent streaming running inside a Multi-AZ AWS VPC.

The Next.js 16 app on Vercel handles Clerk authentication, Supabase queries (protected by RLS), and LangSmith tracing. When a user opens a Q&A thread in the Ask pane, Next.js mints a short-lived HS256 token scoped to that single analysis and organization, then proxies the request with `X-Internal-Secret` and `X-User-Id` headers through AWS WAF and an Internet-facing Application Load Balancer (ALB) across two Availability Zones to `cartograph-agent` tasks on Amazon ECS Fargate (`linux/arm64`).

To keep Fargate containers stateless across AZs, `cartograph-agent` stores conversation checkpoints in Amazon DynamoDB (`thread_id` and `checkpoint_id` with a 30-day TTL). Heavy repository cloning and AST parsing are dispatched through Amazon SQS to an AWS Lambda worker (`lambda/parse-worker.ts`), with repository tarballs cached in Amazon S3 and accessed over a VPC Gateway Endpoint.

![Cartograph AWS system architecture](/images/Cartograph/2-Proposal/Cartograph_architecture.png)

---

### 5. Estimated costs

In December 2026 AWS Cost Explorer usage during testing and deployment, total AWS spend reached **$10.64**:

![Estimated cost](/images/Cartograph/2-Proposal/Cartograph_cost.png)

Most of the cost comes from always-on networking and ingress components rather than storage or serverless execution: Elastic Load Balancing ($4.12), VPC ($2.85), Amazon ECS ($2.22), and AWS WAF ($1.17), while Amazon ECR and Amazon S3 stayed at $0.00.

To keep running costs low, the architecture makes three practical choices:
- **ARM64 containers and Lambda:** Both `cartograph-web`, `cartograph-agent`, and the Lambda worker target `linux/arm64` to match AWS Graviton pricing.
- **VPC Gateway Endpoints for S3 and DynamoDB:** Keeps storage and checkpoint traffic on the private AWS network without running a NAT Gateway.
- **SQS + Lambda with multi-layer caching:** Heavy parsing runs on demand instead of idling on dedicated compute, while S3 tarball caching, server-side LRU context caching, and cached AI explanations in Supabase avoid duplicate downloads, repeated DB pagination, and redundant model calls.

---

### 6. Demo

The deployed application is accessible online:

- Production App URL: [https://cartograph-web.vercel.app/](https://cartograph-web.vercel.app/)

Feature screenshots:
![Cartograph dependency workspace](/images/Cartograph/2-Proposal/Cartograph_demo.png)
