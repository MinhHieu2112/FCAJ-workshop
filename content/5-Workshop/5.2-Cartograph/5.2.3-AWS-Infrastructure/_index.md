---
title: "AWS infrastructure"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This module provisions the AWS resources required by Cartograph in dependency order. Storage and queue services are created first so IAM roles, Lambda environment variables, and ECS Task Definitions can reference exact ARNs and resource names without circular dependencies.

#### Provisioning order

1. **[3.1. Amazon S3](5.2.3.1-s3/):** Private bucket for caching repository tarballs by commit SHA (`CARTOGRAPH_S3_CACHE_BUCKET`).
2. **[3.2. Amazon DynamoDB](5.2.3.2-dynamodb/):** Checkpoint table for multi-turn LangGraph conversations (`DYNAMODB_CHECKPOINTS_TABLE`).
3. **[3.3. Amazon SQS and AWS Lambda](5.2.3.3-sqs-lambda/):** Dead Letter Queue, main parse queue (`ANALYSIS_SQS_QUEUE_URL`), and `esbuild`-bundled Node.js 20 Lambda worker (`lambda/parse-worker.ts`).
4. **[3.4. Amazon ECR](5.2.3.4-ecr/):** Private container registry for `cartograph-agent` (`linux/arm64`).
5. **[3.5. Amazon ECS Fargate and Application Load Balancer](5.2.3.5-ecs-fargate-alb/):** VPC networking, security groups, IAM roles, CloudWatch log group, ALB + Target Group, ECS cluster, task definition, and Fargate service.

{{% notice tip %}}
Keep a scratch note open throughout this section to record every resource name, ARN, URL, and DNS endpoint in the **Save these values** tables. You will need them in Modules `5.2.4`, `5.2.5`, and `5.2.6`.
{{% /notice %}}
