---
title: "Frontend and verification"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

With the AWS services and CI/CD pipeline online, wire `cartograph-web` to Supabase, Clerk, SQS, S3, and your ECS ALB endpoint, then verify the four core flows from sign-in to resource cleanup.

---

### Step 1 — Configure `cartograph-web` and start the web server

Populate `.env.local` in the repository root (or copy the same values into your Vercel project's Environment Variables) using the values recorded in Modules `5.2.2` and `5.2.3`:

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
When answering questions, `cartograph-agent` inside ECS Fargate calls back to `CARTOGRAPH_APP_URL` to query `/api/agent/*`. If `CARTOGRAPH_APP_URL` points to `http://localhost:3000`, the AWS container cannot reach your laptop. Either deploy `cartograph-web` to Vercel (recommended) or expose your local server via a public tunnel and set `CARTOGRAPH_APP_URL` to that HTTPS tunnel URL.
{{% /notice %}}

Start `cartograph-web` using either deployment option:

- **Option A — Vercel (production architecture):** Import the repository into Vercel, add the environment variables above, and deploy. Note that `README.md` documents a path-filtered build ignore rule so commits inside `cartograph-agent/` do not trigger unnecessary Vercel builds.
- **Option B — Local Next.js server (paired with a reachable `CARTOGRAPH_APP_URL`):**

```bash
pnpm build && pnpm start
```

Hit `/api/health` on your public web URL to confirm `cartograph-web` is serving traffic (`200` with `{"ok":true,"service":"cartograph-web",...}`):

```bash
curl -s "https://<YOUR_PUBLIC_WEB_URL>/api/health"
```

---

### Step 2 — Run end-to-end verification checks

#### Test 1 — Authentication and organization isolation

Open your frontend URL, click **Sign in**, authenticate with Clerk, and create or switch between organizations via the `org-switcher` before opening `/dashboard`.

You should land cleanly on `/dashboard`, see only projects belonging to the active organization, and observe strict isolation when switching organizations. If projects leak across organizations or fail to load, check `NEXT_PUBLIC_CLERK_*` and `CLERK_SECRET_KEY`, and verify Clerk's session JWT claims include `org_id` as required by `20261127000001_support_clerk_v2_org_claim.sql`.

#### Test 2 — Repository analysis pipeline (`SQS` → `Lambda` → `S3` → `Supabase` → `React Flow`)

On `/dashboard`, submit a small public TypeScript GitHub repository (such as `https://github.com/colinhacks/zod`) and watch the stage indicator step through `fetch -> select -> parse -> store`.

Behind the scenes, `POST /api/analyses` should return HTTP `202`/`200` with `status: "running"`, CloudWatch logs under `/aws/lambda/cartograph-parse-worker` should finish cleanly, S3 should hold `tarballs/<owner>/<repo>/<commitHash>.tar.gz`, and React Flow should render folded directory boxes (`<= 24` top-level nodes) that expand into file rows with green incoming and amber outgoing edges:

```bash
aws s3 ls "s3://${S3_CACHE_BUCKET}/tarballs/" --recursive
```

![Cartograph React Flow dependency map and Ask AI workspace](/images/Cartograph/2-Proposal/Cartograph_demo.png)

If an analysis stalls, verify `ANALYSIS_SQS_QUEUE_URL` and local AWS credentials on `cartograph-web`, check whether the job landed in `cartograph-parse-dlq`, and inspect `/aws/lambda/cartograph-parse-worker` CloudWatch logs for missing `SUPABASE_SECRET_KEY` values or timeouts.

#### Test 3 — Stateful AI Agent (`Ask` pane + `/api/agent/*` + `DynamoDB`)

Open the completed dependency map, click a file node, open the **Ask** pane, and ask `"What depends on this file, and what is its blast radius?"`. Once it finishes, send a follow-up in the same thread: `"Explain the shortest path to an entry file."`

`POST /api/analyses/[id]/ask` should stream SSE tool progress (`Searching files`, `Walking blast radius`, `Finding dependency path`) and return answers citing only real file paths from the repository. Inspect DynamoDB afterward to confirm thread state (`c#...` checkpoints and `w#...` pending writes) is persisted, and check `/ecs/cartograph-agent` CloudWatch logs (plus LangSmith if enabled):

```bash
aws dynamodb scan --table-name cartograph-checkpoints --max-items 5 --region "$AWS_REGION"
```

If callbacks fail, verify `SUPABASE_JWT_SECRET` matches Supabase's JWT signing secret (`mintAgentCredential`), confirm `CARTOGRAPH_APP_URL` is reachable from ECS Fargate, and double-check `cartograph-ecs-task-role`'s DynamoDB permissions on `cartograph-checkpoints`.

#### Test 4 — Delete analysis and AWS cleanup behavior

Return to `/dashboard`, delete your test analysis (`DELETE /api/analyses/[id]`), confirm, and refresh the page.

`DELETE /api/analyses/[id]` returns HTTP `200` (`{"deleted":true,"id":"<analysisId>"}`), and PostgreSQL foreign keys cascade-delete the analysis along with its `files`, `edges`, `routes`, `explanations`, `file_roles`, and `insights` rows in Supabase. In `app/api/analyses/[id]/route.ts`, best-effort AWS cleanup looks for `CARTOGRAPH_S3_BUCKET` (prefix `analyses/<analysisId>/`) and `CARTOGRAPH_DDB_TABLE` (key `analysisId`); meanwhile, cached tarballs in `CARTOGRAPH_S3_CACHE_BUCKET` expire automatically after 30 days via your S3 lifecycle rule, and agent checkpoints in `DYNAMODB_CHECKPOINTS_TABLE` expire automatically after 30 days via DynamoDB `ttl`.

If deletion returns HTTP `409`, the analysis is still in `pending` or `processing` state (intentionally blocked by the API). Otherwise, check Next.js server logs for Supabase RLS permissions or AWS SDK errors.
