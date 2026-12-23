---
title: "Hạ tầng AWS"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Mô-đun này hướng dẫn khởi tạo từng dịch vụ AWS cho Cartograph theo đúng thứ tự phụ thuộc. Các dịch vụ lưu trữ và hàng đợi được tạo trước để IAM role, biến môi trường Lambda và ECS Task Definition có sẵn chính xác tên và ARN khi kết nối.

#### Thứ tự triển khai

1. **[3.1. Amazon S3](5.2.3.1-s3/):** Tạo bucket riêng tư lưu cache tarball repository theo commit SHA (`CARTOGRAPH_S3_CACHE_BUCKET`).
2. **[3.2. Amazon DynamoDB](5.2.3.2-dynamodb/):** Tạo bảng lưu checkpoint hội thoại LangGraph nhiều lượt (`DYNAMODB_CHECKPOINTS_TABLE`).
3. **[3.3. Amazon SQS và AWS Lambda](5.2.3.3-sqs-lambda/):** Tạo Dead Letter Queue, hàng đợi chính (`ANALYSIS_SQS_QUEUE_URL`) và Lambda worker Node.js 20 đóng gói bằng `esbuild` (`lambda/parse-worker.ts`).
4. **[3.4. Amazon ECR](5.2.3.4-ecr/):** Tạo kho chứa container image riêng tư cho `cartograph-agent` (`linux/arm64`).
5. **[3.5. Amazon ECS Fargate và Application Load Balancer](5.2.3.5-ecs-fargate-alb/):** Cấu hình mạng VPC, security group, IAM role, CloudWatch log group, ALB + Target Group, ECS cluster, task definition và Fargate service.

{{% notice tip %}}
Hãy mở sẵn một file ghi chú trong suốt phần này để lưu lại toàn bộ tên tài nguyên, ARN, URL và địa chỉ DNS trong các bảng **Lưu các giá trị này** để dùng tiếp ở các mục `5.2.4`, `5.2.5` và `5.2.6`.
{{% /notice %}}
