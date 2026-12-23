---
title: "Blog 6"
date: 2026-12-07
weight: 6
chapter: false
pre: " <b> 3.6. </b> "
---

# Asynchronous repository processing and AWS deployment with SQS, Lambda, S3 and ECS Fargate

Cloning a public GitHub repository, decompressing its tarball, walking hundreds of TypeScript files, constructing ASTs, resolving monorepo aliases, and writing thousands of file and edge rows into PostgreSQL is fundamentally different from serving a typical web API request. Running that pipeline inside a Next.js request lifecycle hits serverless execution limits quickly—which is why `lib/pipeline/run.ts` explicitly caps synchronous `after()` runs (`MAX_RUN_DURATION_MS = 4 * 60 * 1000`).

To separate interactive UI requests from heavy ingestion and stateful AI streaming, Cartograph splits its architecture across Vercel (or standalone containers), an event-driven AWS ingestion pipeline (SQS + Lambda + S3), and a containerized agent tier on Amazon ECS Fargate (`linux/arm64`).

## Target AWS Multi-AZ architecture overview

![Cartograph AWS system architecture](/images/Cartograph/Cartograph_architecture.png)

In the target Multi-AZ topology shown above, traffic flows through distinct paths depending on the workload:

- **Web and database path:** The Next.js 16 frontend interacts directly with Clerk (authentication and organization JWT claims), Supabase (PostgreSQL with RLS and Realtime progress updates), and LangSmith.
- **Agent streaming path:** Next.js proxies `/api/analyses/[id]/ask` requests with `X-Internal-Secret` and `X-User-Id` headers through AWS WAF, an Internet Gateway, and a Multi-AZ Application Load Balancer (ALB) to `cartograph-agent` tasks running on ECS Fargate across two Availability Zones.
- **Private AWS storage and async ingestion:** Fargate tasks communicate with Amazon DynamoDB and Amazon S3 through a VPC Gateway Endpoint, while heavy repository parsing is queued onto Amazon SQS for an AWS Lambda worker (`lambda/parse-worker.ts`).

## Offloading repository parsing with SQS and Lambda

When a user submits a repository URL to `POST /api/analyses` (`app/api/analyses/route.ts`), Next.js validates the request, runs `prepareAnalysisRun` to create or reuse the analysis row, and calls `dispatchAnalysisExecution` (`lib/pipeline/dispatch.ts`):

```ts
if (queueUrl) {
  const enqueue = input.sendToSqs ?? sendAnalysisJobToSqs;
  const { messageId } = await enqueue(queueUrl, {
    analysisId: input.analysisId,
    projectId: input.projectId,
    orgId,
    parsedUrl: input.parsedUrl,
  });
  return { mode: "sqs", messageId };
}

input.scheduleBackground(async () => {
  await run({ supabase: input.adminSupabase, ... });
});
return { mode: "local" };
```

When `ANALYSIS_SQS_QUEUE_URL` is configured, `lib/aws/sqs.ts` signs an `AmazonSQS.SendMessage` request using a zero-dependency SigV4 helper (`lib/aws/sigv4.ts`) and retries up to 3 times on HTTP 5xx, `Throttling`, or `ServiceUnavailable` errors. If `SendMessage` still fails, `dispatchAnalysisExecution` marks the row `failed` at stage `fetch` so no analysis remains stuck in `running`.

On the worker side, `lambda/parse-worker.ts` (bundled into CommonJS `.lambda-out/index.js` by `scripts/build-lambda.mjs` using `esbuild`) executes `executeAnalysisRun` with a standalone `@supabase/supabase-js` admin client. It processes `SqsEvent` records and returns `SqsBatchResponse` (`batchItemFailures`) so failed messages can be retried individually or routed to a Dead Letter Queue configured on SQS rather than failing an entire batch.

## Tarball caching on Amazon S3 and real-time progress

Inside `lib/pipeline/github.ts`, `fetchAndExtractArchive` checks `CARTOGRAPH_S3_CACHE_BUCKET` before downloading from GitHub. Tarballs are keyed deterministically by commit SHA at `tarballs/<owner>/<repo>/<commitHash>.tar.gz` via `lib/aws/s3.ts`, capped at 50 MB compressed and 150 MB uncompressed.

Both cache reads and cache writes are implemented as **fail-open**: if S3 returns a transient error or permission issue, the worker logs a warning and falls back to downloading from GitHub directly instead of aborting the analysis.

Meanwhile, `executeAnalysisRun` writes stage transitions (`fetch -> select -> parse -> store`) to `public.analyses`. Database triggers broadcast those updates over Supabase Realtime (`lib/pipeline/realtime.ts`) to the `AnalysisProgress` component in the browser, keeping the frontend synchronized whether parsing runs locally via `after()` or asynchronously inside AWS Lambda. Because SQS delivers messages at least once, migrations `20261210000000` and `20261211000000` enforce idempotent unique constraints on edges and routes on project re-runs.

## ARM64 containerization and ECS Fargate CI/CD

Both `Dockerfile` (`cartograph-web`, Next.js 16 standalone on port `3000`) and `cartograph-agent/Dockerfile` (standalone Node.js server `dist/server.js` on port `2024`) target `linux/arm64` using multi-stage Alpine builds (`node:22-alpine` builder, `node:20-alpine` runner, non-root `nextjs` and `agent` users). Targeting `linux/arm64` aligns local Apple Silicon development with AWS Graviton pricing efficiency on ECS Fargate, and `docker-compose.local.yml` wires both containers together locally.

In `cartograph-agent/Dockerfile`, the container entrypoint selects `node dist/server.js` automatically whenever `DYNAMODB_CHECKPOINTS_TABLE` is set, pairing the Multi-AZ HTTP/SSE server with DynamoDB checkpointing and a `/ok` health check.

Automated deployment in `.github/workflows/deploy-agent.yml` triggers on pushes to `main` touching `cartograph-agent/**`:

1. Configures AWS credentials (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` repository secrets) and logs in to Amazon ECR.
2. Sets up QEMU and Docker Buildx to cross-compile the `linux/arm64` image with GitHub Actions layer caching (`type=gha`) and pushes both `:latest` and `:${{ github.sha }}` tags to ECR repository `cartograph-agent`.
3. Triggers `aws ecs update-service --cluster cartograph-cluster --service cartograph-agent-fargate --force-new-deployment`.

## Analysis deletion and cross-store cleanup

Deleting an analysis from the dashboard invokes `DELETE /api/analyses/[id]` (`app/api/analyses/[id]/route.ts`). The handler verifies Clerk `userId` and `orgId`, queries Supabase to verify ownership, and rejects deletion with HTTP `409` if `status` is `pending` or `processing` to avoid deleting resources underneath an active Lambda run.

It then performs best-effort cleanup on Amazon S3 (`CARTOGRAPH_S3_BUCKET`, deleting paginated keys under `analyses/${analysisId}/`) and Amazon DynamoDB (`CARTOGRAPH_DDB_TABLE`), before deleting the `analyses` row in Supabase (which cascades to child `files`, `edges`, `routes`, `explanations`, `file_roles`, and `insights`).

## Trade-offs and operational notes

Adopting an event-driven AWS pipeline introduces operational surface area—two code paths (`after()` locally vs. SQS/Lambda in production), zero-dependency SigV4 clients to maintain, and cross-store cleanup coordination between Supabase, S3, and DynamoDB. In exchange, long-running AST parses no longer compete with Next.js web serving, S3 tarball caching avoids repeated GitHub archive downloads for identical commit SHAs, and ECS Fargate ARM64 tasks remain lightweight and replaceable.

## References

- Amazon SQS developer guide: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html
- AWS Lambda partial batch responses for SQS: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Amazon ECS on AWS Fargate: https://docs.aws.amazon.com/ecs/latest/developerguide/AWS_Fargate.html
- Docker multi-platform builds: https://docs.docker.com/build/building/multi-platform/
