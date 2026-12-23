---
title: "Workshop"
date: 2026-08-06
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

#### Overview

This section provides end-to-end, hands-on workshops documenting how each internship project is architected, deployed, and operated on AWS. Every workshop walks through infrastructure provisioning, service integration, CI/CD automation, and clean teardown so the setup can be reproduced safely from scratch.

**[5.1. Rentiful](5.1-Rentiful/)**  
A production-ready deployment walkthrough for a full-stack property rental platform with geospatial search and media management. You will set up a decoupled architecture—hosting the **Next.js** frontend on Vercel and a containerized **NestJS** backend on **Amazon EC2** behind Caddy HTTPS—integrated with **Amazon RDS** (PostgreSQL + PostGIS), **Cognito**, **S3**, **Amazon Location Service**, **GitHub Actions CI/CD**, and **CloudWatch** monitoring.

**[5.2. Cartograph](5.2-Cartograph/)**  
A deep-dive deployment guide for an AI-powered codebase dependency visualization and repository Q&A platform. This workshop covers designing a multi-AZ, decoupled AWS architecture to run static analysis pipelines and a stateful **LangGraph** AI agent—walking through architecture design, **ECS Fargate**, **ALB**, **SQS**, **Lambda**, **S3**, **DynamoDB**, and automated **ECR** deployments, followed by cost-safe resource cleanup.