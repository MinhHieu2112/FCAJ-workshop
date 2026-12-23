---
title: "Cartograph"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

#### Tổng quan

Trong bài thực hành này, bạn sẽ khởi tạo hạ tầng AWS và triển khai hệ thống **Cartograph** — nền tảng lập bản đồ phụ thuộc mã nguồn và hỏi đáp codebase bằng AI chạy trên kiến trúc lai tách biệt giữa **Next.js 16 (Vercel / Docker độc lập)**, **Supabase (PostgreSQL + RLS + Realtime)**, **Clerk** và **AWS** (`Amazon S3`, `Amazon DynamoDB`, `Amazon SQS`, `AWS Lambda`, `Amazon ECR`, `Amazon ECS Fargate ARM64`, `Application Load Balancer` và `GitHub Actions`).

#### Nội dung bài lab

1. [Tổng quan và kiến trúc hệ thống](5.2.1-overview/)
2. [Chuẩn bị môi trường và điều kiện tiên quyết](5.2.2-prerequisites/)
3. [Triển khai hạ tầng AWS](5.2.3-aws-infrastructure/)
   - [3.1. Amazon S3 lưu cache tarball](5.2.3-aws-infrastructure/5.2.3.1-s3/)
   - [3.2. Amazon DynamoDB lưu checkpoints](5.2.3-aws-infrastructure/5.2.3.2-dynamodb/)
   - [3.3. Amazon SQS và AWS Lambda worker](5.2.3-aws-infrastructure/5.2.3.3-sqs-lambda/)
   - [3.4. Amazon ECR và Docker image ARM64](5.2.3-aws-infrastructure/5.2.3.4-ecr/)
   - [3.5. Amazon ECS Fargate và Application Load Balancer](5.2.3-aws-infrastructure/5.2.3.5-ecs-fargate-alb/)
4. [Triển khai Agent và CI/CD với GitHub Actions](5.2.4-deploy-agent-cicd/)
5. [Cấu hình Frontend và kiểm thử end-to-end](5.2.5-frontend-and-verification/)
6. [Dọn dẹp tài nguyên](5.2.6-cleanup/)
