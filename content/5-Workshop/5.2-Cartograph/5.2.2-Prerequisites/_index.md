---
title: "Prerequisites"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

Before provisioning AWS infrastructure, prepare your local toolchain, external SaaS accounts, AWS CLI identity, and environment variables.

---

### Step 1 — Install local development tools

**Objective**

Install the runtimes, package manager, container builder, and CLI tools required to build the Next.js app, bundle the Lambda worker, and push ARM64 images to AWS.

**Instructions**

1. Install **Node.js 20+** (the Dockerfiles use `node:22-alpine` for building and `node:20-alpine` for runtime) and **Git**.
2. Enable Corepack and install **pnpm `11.1.1`** (matching `packageManager` in `package.json`):

```bash
corepack enable
corepack prepare pnpm@11.1.1 --activate
```

3. Install **Docker** (with Docker Buildx enabled for `linux/arm64` cross-builds on non-ARM machines).
4. Install **AWS CLI v2**.

**Verification**

```bash
node -v
pnpm -v
docker buildx version
aws --version
```

Expected result: Node.js `v20+` (or `v22`), `pnpm` `11.1.1`, `docker buildx`, and `aws-cli/2.x` print without errors.

---

### Step 2 — Configure third-party services

**Objective**

Set up authentication, database/realtime storage, and AI model credentials required by Cartograph.

**Instructions**

1. **Clerk:** Create a Clerk application with **Organizations** enabled. Copy your publishable key, secret key, and configure a webhook endpoint for organization events (`CLERK_WEBHOOK_SIGNING_SECRET`).
2. **Supabase:** Create a Supabase project and run all SQL migrations in `supabase/migrations/` in chronological order (`20261123000000_create_core_schema.sql` through `20261211000000_idempotent_edges_routes_constraints.sql`). Retrieve:
   - Project URL (`NEXT_PUBLIC_SUPABASE_URL`)
   - Publishable / anon key (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`)
   - Service / secret key (`SUPABASE_SECRET_KEY`)
   - HS256 JWT Secret (`SUPABASE_JWT_SECRET`, under **Project Settings → API → JWT Settings**)
3. **AI Provider:** Create a **Google Gemini** API key (`GOOGLE_API_KEY`) for `cartograph-agent` (default model `gemini-3.5-flash-lite`), and optionally OpenAI or Anthropic keys for file explanations/role classification.
4. **LangSmith (optional):** Create a LangSmith API key (`LANGSMITH_API_KEY`) if you want runtime tracing and `eval:invented-paths` / `eval:roles` evaluation runs.

---

### Step 3 — Verify AWS account and CLI identity

**Objective**

Select a target AWS Region and verify CLI credentials using IAM Identity Center (SSO) or a least-privilege IAM role before creating resources.

**Instructions**

1. Choose one AWS Region for all workshop resources (the repository defaults to `us-east-1`). Replace `<AWS_REGION>` with your chosen region and `<ACCOUNT_ID>` with your 12-digit AWS Account ID throughout this workshop.
2. Configure **AWS IAM Identity Center (SSO)** rather than creating long-lived root or IAM user access keys locally:

```bash
aws configure sso
aws sso login --profile cartograph-dev
export AWS_PROFILE=cartograph-dev
export AWS_REGION=us-east-1
```

3. Retrieve and export your AWS Account ID for subsequent CLI commands:

```bash
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "Account ID: $ACCOUNT_ID | Region: $AWS_REGION"
```

{{% notice warning %}}
Never use the AWS Root Account for daily operations or commit `.env`, `.env.local`, or AWS access keys to Git.
{{% /notice %}}

**Verification**

```bash
aws sts get-caller-identity
```

Expected result: Returns a JSON object containing `UserId`, `Account`, and `Arn` matching your IAM Identity Center role or workshop IAM identity.

---

### Step 4 — Clone repository and install dependencies

**Objective**

Download the Cartograph source code and install workspace dependencies locally.

**Instructions**

```bash
git clone https://github.com/MinhHieu2112/Cartograph.git
cd Cartograph
pnpm install --frozen-lockfile
```

Copy the environment templates so they are ready for population in Step 5 and Module 5:

```bash
cp .env.example .env.local
cp cartograph-agent/.env.example cartograph-agent/.env
```

**Verification**

```bash
pnpm --filter cartograph-agent install
pnpm parser:build && pnpm parser:check-deps
```

Expected result: Both workspace installs and parser isolation checks exit with status `0`.

---

### Step 5 — Understand environment variables

**Objective**

Map every variable defined in `.env.example`, `cartograph-agent/.env.example`, and runtime modules to its source and target component.

#### Web & shared application variables (`.env.example`)

| Variable | Where to get it | Used by |
| --- | --- | --- |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` | Static routes (`/sign-in`, `/sign-up`, `/dashboard`) | `cartograph-web` |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk Dashboard → **API Keys** | `cartograph-web` (build + runtime) |
| `CLERK_SECRET_KEY` | Clerk Dashboard → **API Keys** | `cartograph-web` |
| `CLERK_WEBHOOK_SIGNING_SECRET` | Clerk Dashboard → **Webhooks** | `cartograph-web` (`/api/webhooks/clerk`) |
| `CLERK_DEFAULT_ADMIN_USER_ID` | Clerk Dashboard → **Users** (fallback user ID) | `cartograph-web` (`/api/webhooks/supabase`) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → **Project Settings → API** | `cartograph-web`, `lambda/parse-worker.ts` |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase → **Project Settings → API** | `cartograph-web` |
| `SUPABASE_SECRET_KEY` | Supabase → **Project Settings → API** | `cartograph-web`, `lambda/parse-worker.ts` |
| `SUPABASE_JWT_SECRET` | Supabase → **Project Settings → API → JWT Settings** | `cartograph-web` (`mintAgentCredential`) |
| `SUPABASE_WEBHOOK_SECRET` | Self-generated shared secret for Supabase DB Webhook (`x-webhook-secret`) | `cartograph-web` (`/api/webhooks/supabase`) |
| `GOOGLE_API_KEY` | Google AI Studio | `cartograph-web`, `cartograph-agent`, `lambda` (if AI classify runs) |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` | OpenAI / Anthropic Console (optional alternatives) | `cartograph-web` (`lib/ai/client.ts`) |
| `LANGSMITH_API_KEY`, `LANGSMITH_ENDPOINT`, `LANGSMITH_PROJECT`, `LANGSMITH_TRACING` | LangSmith → **Settings → API Keys** (optional) | `cartograph-web`, `cartograph-agent` |
| `CARTOGRAPH_AGENT_URL` | ALB DNS URL (e.g., `http://<ALB_DNS>`) or `http://localhost:2024` | `cartograph-web` (`/api/analyses/[id]/ask`) |
| `CARTOGRAPH_APP_URL` | Public URL of `cartograph-web` (passed as callback URL for `/api/agent/*`) | `cartograph-web` → `cartograph-agent` |
| `INTERNAL_API_SECRET` | Self-generated random secret sent as `X-Internal-Secret` header | `cartograph-web` (optional edge/WAF validation) |
| `ANALYSIS_SQS_QUEUE_URL` | Amazon SQS Console / CLI (Module `3.3`) | `cartograph-web` (`lib/aws/sqs.ts`) |
| `CARTOGRAPH_S3_CACHE_BUCKET` | Amazon S3 Console / CLI (Module `3.1`) | `cartograph-web`, `lambda/parse-worker.ts` |
| `AWS_REGION` | Target AWS Region (e.g., `us-east-1`) | `cartograph-web`, `lambda`, `cartograph-agent` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Leave unset on ECS/Lambda to use IAM Roles; set locally if testing AWS from localhost | `cartograph-web`, `cartograph-agent` |
| `AWS_ENDPOINT_URL_SQS`, `AWS_ENDPOINT_URL_S3` | Custom local endpoints only (leave blank on AWS) | Local AWS emulation |

#### Agent variables (`cartograph-agent/.env.example`)

| Variable | Where to get it | Used by |
| --- | --- | --- |
| `GOOGLE_API_KEY` | Google AI Studio | `cartograph-agent` (`ChatGoogle`) |
| `CARTOGRAPH_MODEL` | Default `gemini-3.5-flash-lite` | `cartograph-agent` |
| `CARTOGRAPH_API_URL` | Fallback URL of `cartograph-web` (overridden per run by `CARTOGRAPH_APP_URL`) | `cartograph-agent` (`analysis-client.ts`) |
| `LANGSMITH_API_KEY`, `LANGSMITH_ENDPOINT`, `LANGSMITH_PROJECT`, `LANGSMITH_TRACING` | LangSmith (optional) | `cartograph-agent` |
| `DYNAMODB_CHECKPOINTS_TABLE` | Amazon DynamoDB Console / CLI (Module `3.2`, e.g., `cartograph-checkpoints`) | `cartograph-agent` (`DynamoDBCheckpointSaver`) |
| `DYNAMODB_CHECKPOINT_TTL_DAYS` | Retention days (default `30`) | `cartograph-agent` |
| `AWS_REGION` | Target AWS Region (e.g., `us-east-1`) | `cartograph-agent` |

{{% notice tip %}}
**Note on `DELETE /api/analyses/[id]` variables:** In the repository's `app/api/analyses/[id]/route.ts`, cleanup checks `CARTOGRAPH_S3_BUCKET` (prefix `analyses/<id>/`) and `CARTOGRAPH_DDB_TABLE` (key `analysisId`). Tarball caching (`lib/aws/s3.ts`) uses `CARTOGRAPH_S3_CACHE_BUCKET`, and agent checkpointing (`cartograph-agent`) uses `DYNAMODB_CHECKPOINTS_TABLE` (`thread_id` + `checkpoint_id`). Module `5.2.5` covers how to verify this behavior accurately.
{{% /notice %}}
