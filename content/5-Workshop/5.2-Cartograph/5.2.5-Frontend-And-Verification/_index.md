---
title: "Frontend and verification"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

With AWS services running, wire the Next.js 16 application (`cartograph-web`) to your Supabase project, Clerk application, SQS parse queue, S3 tarball cache, and ECS Fargate ALB endpoint, then verify all four core flows end to end.

---

### Step 1 — Configure `cartograph-web` and start the application

**Objective**

Populate `.env.local` (or Vercel project environment variables) so `cartograph-web` dispatches parsing jobs to SQS and relays Ask AI requests to the ALB.

**Instructions**

1. Edit `.env.local` in the repository root with values collected from Modules `5.2.2` and `5.2.3`:

```env
# Clerk & Supabase
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<pk_...>
CLERK_SECRET_KEY=<sk_...>
CLERK_WEBHOOK_SIGNING_SECRET=<whsec_...>

NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<sb_publishable_...>
SUPABASE_SECRET_KEY=<sb_secret_...>
SUPABASE_JWT_SECRET=<hs256-jwt-secret>

# AI Provider (for Explain & Role Classification)
GOOGLE_API_KEY=<your-gemini-key>

# ECS Fargate ALB & Public Web Callback
CARTOGRAPH_AGENT_URL=http://<ALB_DNS>
CARTOGRAPH_APP_URL=https://<YOUR_PUBLIC_WEB_URL>
INTERNAL_API_SECRET=<shared-secret>

# AWS SQS + S3 Tarball Cache
ANALYSIS_SQS_QUEUE_URL=https://sqs.<AWS_REGION>.amazonaws.com/<ACCOUNT_ID>/cartograph-parse-queue
CARTOGRAPH_S3_CACHE_BUCKET=<S3_CACHE_BUCKET>
AWS_REGION=<AWS_REGION>
```

{{% notice warning %}}
`cartograph-agent` on ECS Fargate calls back to `CARTOGRAPH_APP_URL` to query `/api/agent/*`. If you run Next.js on `http://localhost:3000`, the remote ECS container cannot reach `localhost`. Either deploy `cartograph-web` to Vercel (recommended) or expose localhost temporarily via a tunnel and set `CARTOGRAPH_APP_URL` to that reachable HTTPS URL.
{{% /notice %}}

2. Start `cartograph-web`:
   - **Option A — Vercel (production architecture):** Import the repository into Vercel, add the environment variables above, and deploy. Note `README.md` uses a path-filtered build rule so edits under `cartograph-agent/` do not trigger unnecessary Vercel rebuilds.
   - **Option B — Local Next.js server (paired with a reachable `CARTOGRAPH_APP_URL`):**

```bash
pnpm build && pnpm start
```

**Verification**

```bash
curl -s "https://<YOUR_PUBLIC_WEB_URL>/api/health"
```

Expected result: Returns HTTP `200` with `{"ok":true,"service":"cartograph-web",...}`.

---

### Step 2 — Run end-to-end verification tests

#### Test 1 — Authentication and organization scope

- **Steps:**
  1. Open your Cartograph frontend URL and click **Sign in**.
  2. Authenticate with Clerk and create or select an organization (`org-switcher`).
  3. Open `/dashboard` and inspect browser network calls / cookies.
- **Expected result:** Redirects to `/dashboard` cleanly, displays only projects belonging to the active organization, and switching organizations isolates visible analyses.
- **If it fails:** Check `NEXT_PUBLIC_CLERK_*`, `CLERK_SECRET_KEY`, and verify Clerk JWT template / session claims include `org_id` matching Supabase RLS policies (`20261127000001_support_clerk_v2_org_claim.sql`).

#### Test 2 — Repository analysis (SQS + Lambda + S3 + Supabase + React Flow)

- **Steps:**
  1. On `/dashboard`, submit a small public TypeScript GitHub repository (e.g., `https://github.com/colinhacks/zod`).
  2. Watch the progress indicator transition through `fetch -> select -> parse -> store`.
  3. Verify the SQS queue drains, Lambda executes, S3 caches the tarball, Supabase persists rows, and React Flow renders the map.
- **Expected result:**
  - `POST /api/analyses` returns HTTP `202`/`200` with `status: "running"`.
  - AWS Lambda `/aws/lambda/cartograph-parse-worker` CloudWatch logs show clean completion without errors.
  - S3 contains `tarballs/<owner>/<repo>/<commitHash>.tar.gz`:
    ```bash
    aws s3 ls "s3://${S3_CACHE_BUCKET}/tarballs/" --recursive
    ```
  - React Flow displays folded directory nodes (`<= 24` top-level boxes) that expand into file rows with green incoming / amber outgoing dependency edges.

![Cartograph React Flow dependency map and Ask AI workspace](/images/Cartograph/2-Proposal/Cartograph_demo.png)

- **If it fails:** Check `ANALYSIS_SQS_QUEUE_URL` and local AWS credentials on `cartograph-web`; inspect `cartograph-parse-dlq` for failed messages; check `/aws/lambda/cartograph-parse-worker` CloudWatch logs for missing `SUPABASE_SECRET_KEY` or timeout errors.

#### Test 3 — Stateful AI Agent (Ask pane + `/api/agent/*` + DynamoDB)

- **Steps:**
  1. Open the completed analysis map and select a file node.
  2. Open the **Ask** pane and ask: `"What depends on this file, and what is its blast radius?"`
  3. Send a follow-up question in the same thread: `"Explain the shortest path to an entry file."`
  4. Verify DynamoDB persistence and CloudWatch / LangSmith logs.
- **Expected result:**
  - `POST /api/analyses/[id]/ask` streams SSE tool steps (`Searching files`, `Walking blast radius`, `Finding dependency path`) and answers referencing only verified repository file paths.
  - DynamoDB contains items keyed by `thread_id` (`c#...` and `w#...`):
    ```bash
    aws dynamodb scan --table-name cartograph-checkpoints --max-items 5 --region "$AWS_REGION"
    ```
  - `/ecs/cartograph-agent` CloudWatch logs show no HTTP `401`/`500` callback errors; if LangSmith is enabled, traces appear under your `LANGSMITH_PROJECT`.
- **If it fails:** Verify `SUPABASE_JWT_SECRET` matches Supabase's JWT secret (`mintAgentCredential`), `CARTOGRAPH_APP_URL` is reachable from ECS Fargate, and `cartograph-ecs-task-role` has DynamoDB permissions on `cartograph-checkpoints`.

#### Test 4 — Delete analysis and resource cleanup

- **Steps:**
  1. Return to `/dashboard`, click the delete action on your test analysis (`DELETE /api/analyses/[id]`), and confirm.
  2. Refresh `/dashboard` and inspect Supabase `analyses`, `files`, `edges`, and S3.
- **Expected result:**
  - `DELETE /api/analyses/[id]` returns HTTP `200` (`{"deleted":true,"id":"<analysisId>"}`), and cascading foreign keys remove the analysis along with its `files`, `edges`, `routes`, `explanations`, `file_roles`, and `insights` rows in Supabase.
  - Note on AWS cleanup scope: In `app/api/analyses/[id]/route.ts`, best-effort AWS cleanup targets `CARTOGRAPH_S3_BUCKET` under prefix `analyses/<analysisId>/` and `CARTOGRAPH_DDB_TABLE` by key `analysisId`, whereas tarball caches live in `CARTOGRAPH_S3_CACHE_BUCKET` under `tarballs/<owner>/<repo>/<commitHash>.tar.gz` (cleaned automatically by the 30-day S3 lifecycle rule) and agent threads live in `DYNAMODB_CHECKPOINTS_TABLE` keyed by `thread_id` (cleaned automatically by the 30-day DynamoDB `ttl`).
- **If it fails:** Verify the analysis is not in `pending` or `processing` state (which intentionally returns HTTP `409`), and inspect Next.js server logs for Supabase RLS delete permissions or AWS SDK errors.
