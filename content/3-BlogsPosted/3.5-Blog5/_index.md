---
title: "Blog 5"
date: 2026-12-06
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

# Designing a stateful codebase Q&A agent with LangGraph, DynamoDB and LangSmith

Asking a single-turn LLM prompt about a 500-file repository fails in two predictable ways: the entire codebase does not fit cleanly into one prompt, and follow-up questions like *"what breaks if I change that?"* lose both conversational context and structural precision. If the model answers from memory instead of querying the parsed graph, it invents file paths and module connections.

Cartograph separates repository Q&A from ad-hoc chat by running a stateful agent (`cartograph-agent`) built with Node.js, TypeScript, LangGraph (`@langchain/langgraph`), and `deepagents`. Rather than stuffing raw source code into a prompt, the agent inspects the parsed dependency graph iteratively through scoped HTTP tools and persists conversation state in Amazon DynamoDB.

## Agent architecture and Next.js relay flow

Contrary to typical Python-based agent stacks, `cartograph-agent` runs on Node.js (`cartograph-agent/src/server.ts`) as a standalone HTTP/SSE server exposing `/ok`, `/threads`, and `/threads/:threadId/runs/stream` on port `2024`. Keeping the agent in TypeScript aligns types and tooling with the main Next.js application while allowing independent deployment on Amazon ECS Fargate.

When a user submits a question in the Ask pane, the request passes through `POST /api/analyses/[id]/ask` (`app/api/analyses/[id]/ask/route.ts`):

1. **Identity and ownership check:** Next.js verifies the Clerk session (`userId`, `orgId`) and queries `public.analyses` via the user's RLS-scoped Supabase client to confirm the analysis exists, belongs to the active organization, and has status `completed`.
2. **Scoped credential minting:** Next.js mints a short-lived HS256 JWT (`mintAgentCredential` in `lib/agent/credential.ts`, default TTL 15 minutes) signed with `SUPABASE_JWT_SECRET` containing `org_id`, `analysis_id`, and `scope: "agent:read"`.
3. **Thread creation and upstream streaming:** If no `threadId` is provided, Next.js sends `POST /threads` to `CARTOGRAPH_AGENT_URL`, attaching `X-User-Id` and `X-Internal-Secret` headers, then streams `POST /threads/:threadId/runs/stream` with `analysisCredential`, `analysisApiBaseUrl`, and any currently selected UI file or folder path.
4. **SSE normalization:** `createKeepAliveAskStream` (`lib/agent/ask-relay.ts`) translates raw LangGraph `updates` and `messages/partial` events into clean UI events (`thread`, `tool_start`, `tool_end`, `text`, `done`, `error`) without leaking internal node names or credentials.

## Constraining the agent to verified graph tools

In `cartograph-agent/src/agent/graph.ts`, `createCartographAgent` wraps `ChatGoogle` (`gemini-3.5-flash-lite` by default, `temperature: 0.1`) inside `createDeepAgent`. Because `deepagents` includes built-in filesystem and subagent tools by default, a custom middleware (`cartographScopeMiddleware`) filters both tool selection and tool execution down to seven read-only lookup tools (`CARTOGRAPH_TOOLS` in `cartograph-agent/src/agent/tools.ts`):

- `get_analysis_summary` → `GET /api/agent/summary`
- `search_files` → `GET /api/agent/files/search`
- `list_files_by_role` → `GET /api/agent/files/roles`
- `get_direct_neighbours` → `GET /api/agent/files/neighbours`
- `walk_dependency_graph` → `GET /api/agent/graph/walk` (multi-hop BFS for blast radius or dependency chain)
- `get_routes` → `GET /api/agent/routes`
- `find_dependency_path` → `GET /api/agent/graph/path` (shortest directed BFS path between two files)

Notice what is absent from every tool schema: none of the seven tools accept an `analysisId`, `orgId`, or token. Instead, `fetchCartographAgentEndpoint` (`cartograph-agent/src/agent/analysis-client.ts`) reads `config.configurable.analysisCredential` from LangGraph runtime configuration and sends it as a Bearer token to `/api/agent/*`.

On the Next.js side, `withScopedAgentAnalysis` (`lib/agent/http.ts`) verifies the signed JWT (`scope === "agent:read"`), extracts `analysis_id`, and constructs a Supabase client using `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` plus that raw token (`createClientWithToken(token)`). Because no `SUPABASE_SECRET_KEY` is used during `/api/agent/*` reads, PostgreSQL Row-Level Security enforces organization isolation even if application code has a bug.

## Persistent conversation state with DynamoDB Checkpointer

In local development (`langgraphjs dev`), conversation state can live in memory. Once `cartograph-agent` runs behind an Application Load Balancer across multiple ECS Fargate tasks and Availability Zones, an in-memory store breaks on the very next follow-up turn if the ALB routes the second request to a different container.

To make multi-turn threads stateless at the compute tier, `createConfiguredCheckpointer()` (`cartograph-agent/src/agent/graph.ts`) initializes `DynamoDBCheckpointSaver` (`cartograph-agent/src/agent/dynamodb-checkpointer.ts`) whenever `DYNAMODB_CHECKPOINTS_TABLE` is set:

- **Partition Key:** `thread_id` (String)
- **Sort Key:** `checkpoint_id` (String), storing checkpoints under `c#<checkpoint_ns>#<checkpoint_id>` and pending channel writes under `w#<checkpoint_ns>#<checkpoint_id>#<task_id>#<padded_idx>`
- **Automatic expiry:** Sets a numeric `ttl` attribute (defaulting to 30 days via `DYNAMODB_CHECKPOINT_TTL_DAYS`) so abandoned conversations expire cleanly without manual sweeps.

To keep the ECS container slim and avoid pulling the full AWS SDK v3 into `cartograph-agent`, DynamoDB calls go through a minimal zero-dependency AWS SigV4 HTTP client (`cartograph-agent/src/agent/aws-sigv4.ts`). `createAwsCredentialProvider` resolves credentials in order: static environment keys for local testing, ECS Task IAM Role credentials (`169.254.170.2` via `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`), or EC2 IMDSv2 fallback.

## Tracing, caching, and ground-truth evaluations with LangSmith

Observability and verification are split across runtime tracing and offline evaluation scripts:

- **Verifiable cache hits (`lib/ai/client.ts`):** For file/folder explanations and role classifications, `lib/ai/client.ts` is the sole module allowed to construct model clients (`ChatAnthropic`, `ChatOpenAI`, `ChatGoogle` with pinned model strings). Crucially, Supabase cache reads run inside the traced LangSmith `RunnableLambda` wrapper so a cache hit still records a trace with zero child LLM calls and zero token spend.
- **Invented-path detection (`evals/invented-paths.ts` & `lib/ai/path-check.ts`):** After generating explanations, a deterministic path-extraction check verifies every file-like token in the output against the exact `shownPaths` passed to the model, flagging any hallucinated paths without delegating judgment to another LLM.
- **Role accuracy benchmark (`evals/role-accuracy.ts`):** Uses files whose role was already determined deterministically by a framework adapter (`NextJsAdapter`, `ExpressAdapter`) as a held-out ground-truth dataset, hides their conventional role, and measures exact-match accuracy via LangSmith `evaluate()`.

## Trade-offs of the design

Splitting the agent into its own Node.js service communicating over `/api/agent/*` adds an extra network hop and requires managing a short-lived `SUPABASE_JWT_SECRET` credential bridge plus `X-Internal-Secret` headers. The payoff is clear separation of concerns: the LLM never receives raw database credentials, graph traversals (BFS path finding and blast radius) remain 100% deterministic code rather than model guesswork, and ECS Fargate tasks can restart or scale across Availability Zones without dropping active user threads.

## References

- LangGraph.js documentation: https://langchain-ai.github.io/langgraphjs/
- LangSmith evaluation & tracing: https://docs.smith.langchain.com/
- Amazon DynamoDB developer guide: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/
- AWS Signature Version 4 signing: https://docs.aws.amazon.com/IAM/latest/UserGuide/signing-elements.html
