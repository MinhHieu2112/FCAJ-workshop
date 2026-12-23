---
title: "Cartograph"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### Overview

In this hands-on workshop, you will provision the AWS infrastructure and deploy **Cartograph**, a codebase dependency mapper and AI Q&A platform running a decoupled hybrid architecture across **Next.js 16 (Vercel / standalone Docker)**, **Supabase (PostgreSQL + RLS + Realtime)**, **Clerk**, and **AWS** (`Amazon S3`, `Amazon DynamoDB`, `Amazon SQS`, `AWS Lambda`, `Amazon ECR`, `Amazon ECS Fargate ARM64`, `Application Load Balancer`, and `GitHub Actions`).

#### Workshop modules

1. [Overview and system architecture](5.2.1-overview/)
2. [Prerequisites and environment setup](5.2.2-prerequisites/)
3. [AWS infrastructure provisioning](5.2.3-aws-infrastructure/)
   - [3.1. Amazon S3 tarball cache](5.2.3-aws-infrastructure/5.2.3.1-s3/)
   - [3.2. Amazon DynamoDB checkpoints table](5.2.3-aws-infrastructure/5.2.3.2-dynamodb/)
   - [3.3. Amazon SQS and AWS Lambda worker](5.2.3-aws-infrastructure/5.2.3.3-sqs-lambda/)
   - [3.4. Amazon ECR and ARM64 container image](5.2.3-aws-infrastructure/5.2.3.4-ecr/)
   - [3.5. Amazon ECS Fargate and Application Load Balancer](5.2.3-aws-infrastructure/5.2.3.5-ecs-fargate-alb/)
4. [Deploy agent and CI/CD with GitHub Actions](5.2.4-deploy-agent-cicd/)
5. [Frontend configuration and end-to-end verification](5.2.5-frontend-and-verification/)
6. [Resource cleanup](5.2.6-cleanup/)
