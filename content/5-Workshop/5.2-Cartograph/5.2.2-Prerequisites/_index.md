---
title: "Prerequisites"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

Before touching the AWS Console, let's get your local toolchain, external SaaS accounts, AWS CLI session, and environment files in order so every later step has real values to plug in.

---

### Step 1 — Install local development tools

The Dockerfiles build with `node:22-alpine` and run on `node:20-alpine`, so make sure you have **Node.js 20+** and **Git** installed locally. Enable Corepack and activate **pnpm `11.1.1`** (matching `packageManager` in `package.json`):

```bash
corepack enable
corepack prepare pnpm@11.1.1 --activate
```

You will also need **Docker** (with Docker Buildx enabled if you are cross-building `linux/arm64` images on an x86_64 machine) and **AWS CLI v2**.

Run a quick sanity check across all four tools to make sure they are on your `PATH`:

```bash
node -v
pnpm -v
docker buildx version
aws --version
```

---

### Step 2 — Set up third-party accounts

Cartograph relies on Clerk for authentication, Supabase for PostgreSQL and Realtime, and Google Gemini for AI analysis and agent reasoning:

1. **Clerk:** Create an application with **Organizations** enabled. Grab your publishable key and secret key, and set up a webhook endpoint for organization sync (`CLERK_WEBHOOK_SIGNING_SECRET`).
2. **Supabase:** Create a project and apply every SQL migration in `supabase/migrations/` in order (`20261123000000_create_core_schema.sql` through `20261211000000_idempotent_edges_routes_constraints.sql`). From **Project Settings → API**, save:
   - Project URL (`NEXT_PUBLIC_SUPABASE_URL`)
   - Publishable / anon key (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`)
   - Service / secret key (`SUPABASE_SECRET_KEY`)
   - HS256 JWT Secret (`SUPABASE_JWT_SECRET`, under **JWT Settings**)
3. **Google Gemini (and optional providers):** Generate a `GOOGLE_API_KEY` in Google AI Studio for `cartograph-agent` (default model `gemini-3.5-flash-lite`). If you want OpenAI or Anthropic models for file explanations and role classification, keep those keys handy too.
4. **LangSmith (optional):** Create a `LANGSMITH_API_KEY` if you plan to inspect agent traces or run the `eval:invented-paths` and `eval:roles` suites.

---

### Step 3 — Configure AWS CLI identity and region

Pick one AWS Region for the entire workshop and stick with it—the CI/CD workflow defaults to `us-east-1`. Throughout the guide, replace `<AWS_REGION>` with your chosen region and `<ACCOUNT_ID>` with your 12-digit AWS account ID.

Prefer **AWS IAM Identity Center (SSO)** or an IAM role over generating long-lived IAM user access keys on your laptop:

```bash
aws configure sso
aws sso login --profile cartograph-dev
export AWS_PROFILE=cartograph-dev
export AWS_REGION=us-east-1
```

Export `ACCOUNT_ID` and confirm your active caller identity before creating anything:

```bash
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "Account ID: $ACCOUNT_ID | Region: $AWS_REGION"
aws sts get-caller-identity
```

{{% notice warning %}}
Avoid using the AWS root account for daily work, and never commit `.env`, `.env.local`, or raw AWS access keys to Git.
{{% /notice %}}

---

### Step 4 — Clone the repository and check the workspace

Clone Cartograph, install dependencies with the lockfile, and copy the environment templates:

```bash
git clone https://github.com/MinhHieu2112/Cartograph.git
cd Cartograph
pnpm install --frozen-lockfile

cp .env.example .env.local
cp cartograph-agent/.env.example cartograph-agent/.env
```

Install the agent workspace packages and confirm the standalone parser builds and passes its isolation check:

```bash
pnpm --filter cartograph-agent install
pnpm parser:build && pnpm parser:check-deps
```

Both commands should exit with status `0`.

---

### Step 5 — Environment variable reference

Keep these two tables open while walking through Module `5.2.3`. Many AWS values (`CARTOGRAPH_S3_CACHE_BUCKET`, `ANALYSIS_SQS_QUEUE_URL`, `CARTOGRAPH_AGENT_URL`) will be filled in right after you provision those resources.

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
**Note on `DELETE /api/analyses/[id]` variables:** In `app/api/analyses/[id]/route.ts`, best-effort cleanup checks `CARTOGRAPH_S3_BUCKET` (prefix `analyses/<id>/`) and `CARTOGRAPH_DDB_TABLE` (key `analysisId`). Tarball caching (`lib/aws/s3.ts`) uses `CARTOGRAPH_S3_CACHE_BUCKET`, while agent checkpointing (`cartograph-agent`) uses `DYNAMODB_CHECKPOINTS_TABLE` (`thread_id` + `checkpoint_id`). Module `5.2.5` walks through how these interact during verification.
{{% /notice %}}
