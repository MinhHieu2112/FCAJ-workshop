---
title: "Published Blog Posts"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### [Blog 1 - Authentication System with AWS Cognito](3.1-Blog1/)

This blog describes the integration of **Amazon Cognito** into a real estate rental management system, covering JWT-based authentication and role-based access control (**Manager** and **Tenant**) using `JwtAuthGuard` and `RolesGuard`. It also discusses the challenges of working with Access Tokens and ID Tokens, as well as the optimized authentication workflow in a Next.js and NestJS application.

### [Blog 2 - Image Management with Amazon S3](3.2-Blog2/)

This blog explains how **Amazon S3** is used to store and manage property images efficiently. It covers image uploads using Presigned URLs, access control through AWS IAM, storing image URLs in PostgreSQL, and optimizing image delivery with the Next.js `Image` component.

### [Blog 3 - Maps and Location Services with Amazon Location Service](3.3-Blog3/)

This blog introduces the integration of **Amazon Location Service** and **MapLibre GL JS** to implement interactive maps in the system. It explains the geocoding workflow, property location visualization, IAM-based access control, and practical experiences with AWS Signature Version 4 (SigV4) and geocoding optimization during development.

### [Blog 4 - Static analysis and dependency graph visualization with TypeScript AST and React Flow](3.4-Blog4/)

This post details how Cartograph parses TypeScript and JavaScript repositories into deterministic dependency graphs using the TypeScript Compiler API, handles monorepo resolution and type-only edges, folds directories and renders the map with `@dagrejs/dagre` and React Flow, runs client-side BFS path tracing (`find_dependency_path`), and enforces organization isolation via Supabase RLS and LRU context caching.

### [Blog 5 - Designing a stateful codebase Q&A agent with LangGraph, DynamoDB, and LangSmith](3.5-Blog5/)

This post explains how Cartograph runs a standalone Node.js `cartograph-agent` service built with LangGraph and `deepagents`, constrains the model to seven read-only `/api/agent/*` tools backed by scoped HS256 credentials and PostgreSQL RLS, persists multi-turn threads in Amazon DynamoDB via a zero-dependency SigV4 checkpointer, and tracks cache hits and accuracy with LangSmith evaluations.

### [Blog 6 - Asynchronous repository processing and AWS deployment with SQS, Lambda, S3, and ECS Fargate](3.6-Blog6/)

This post examines why repository ingestion is decoupled from Next.js request lifecycles using Amazon SQS and an `esbuild`-bundled AWS Lambda worker with fail-open S3 tarball caching, covers `linux/arm64` containerization and GitHub Actions CI/CD to Amazon ECR and ECS Fargate, and reviews multi-store cleanup in `DELETE /api/analyses/[id]`.
