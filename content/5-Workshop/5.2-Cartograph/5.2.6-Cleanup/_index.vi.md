---
title: "Dọn dẹp tài nguyên"
date: 2026-12-18
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Xóa toàn bộ tài nguyên AWS đã khởi tạo trong bài workshop theo thứ tự ngược lại của cây phụ thuộc để tránh phát sinh chi phí từ Application Load Balancer, task ECS Fargate hay dung lượng lưu trữ còn sót lại.

{{% notice warning %}}
Chỉ xóa các tài nguyên được tạo riêng cho workshop này. Tuyệt đối **không** xóa VPC dùng chung, subnet hệ thống, Internet Gateway hoặc các IAM role đang phục vụ cho dự án khác.
{{% /notice %}}

---

### Bước 1 — Xóa ECS Service và ECS Cluster

1. Mở [Amazon ECS Console → Clusters](https://console.aws.amazon.com/ecs/v2/clusters), chọn `cartograph-cluster`, chọn service `cartograph-agent-fargate`, nhấn **Update** giảm **Desired tasks** về `0`, đợi task dừng hẳn rồi nhấn **Delete service**.
2. Nhấn **Delete cluster** để xóa `cartograph-cluster`.

Hoặc chạy qua AWS CLI:

```bash
aws ecs update-service \
  --cluster cartograph-cluster \
  --service cartograph-agent-fargate \
  --desired-count 0 \
  --region "$AWS_REGION"

aws ecs delete-service \
  --cluster cartograph-cluster \
  --service cartograph-agent-fargate \
  --force \
  --region "$AWS_REGION"

aws ecs delete-cluster \
  --cluster cartograph-cluster \
  --region "$AWS_REGION"
```

---

### Bước 2 — Xóa Application Load Balancer và Target Group

1. Mở [EC2 Console → Load Balancers](https://console.aws.amazon.com/ec2/home#LoadBalancers:), chọn `cartograph-agent-alb`, nhấn **Actions → Delete load balancer**.
2. Đợi khoảng 30 giây để network interface tách hoàn toàn, sau đó vào **Target Groups**, chọn `cartograph-agent-tg` và nhấn **Actions → Delete**.

---

### Bước 3 — Xóa Amazon ECR repository

1. Mở [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories), chọn `cartograph-agent` và nhấn **Delete** (xác nhận xóa toàn bộ image bên trong).

Hoặc qua AWS CLI:

```bash
aws ecr delete-repository \
  --repository-name cartograph-agent \
  --force \
  --region "$AWS_REGION"
```

---

### Bước 4 — Xóa Lambda function, Event Source Mapping và SQS queues

1. Mở [AWS Lambda Console](https://console.aws.amazon.com/lambda/home), chọn `cartograph-parse-worker`, xóa SQS trigger tại **Configuration → Triggers**, sau đó chọn **Actions → Delete function**.
2. Mở [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) và xóa cả hai hàng đợi `cartograph-parse-queue` và `cartograph-parse-dlq`.

Hoặc qua AWS CLI:

```bash
aws lambda delete-function --function-name cartograph-parse-worker --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_QUEUE_URL" --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_DLQ_URL" --region "$AWS_REGION"
```

---

### Bước 5 — Xóa bảng DynamoDB và S3 bucket

1. **DynamoDB:** Mở [DynamoDB Console → Tables](https://console.aws.amazon.com/dynamodbv2/home#tables), chọn `cartograph-checkpoints` và nhấn **Delete**.
2. **S3:** Mở [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home), chọn bucket lưu cache tarball, nhấn **Empty** trước (S3 không cho phép xóa bucket khi còn object), xác nhận làm rỗng, rồi mới nhấn **Delete**.

Hoặc qua AWS CLI:

```bash
aws dynamodb delete-table --table-name cartograph-checkpoints --region "$AWS_REGION"
aws s3 rb "s3://${S3_CACHE_BUCKET}" --force --region "$AWS_REGION"
```

---

### Bước 6 — Xóa IAM roles, CloudWatch Log Groups và Security Groups của workshop

1. **IAM Roles:** Chỉ xóa các role tạo riêng cho workshop (`cartograph-lambda-worker-role`, `cartograph-ecs-execution-role`, `cartograph-ecs-task-role` và role CI/CD riêng nếu có) sau khi gỡ policy.
2. **CloudWatch Log Groups:** Xóa `/ecs/cartograph-agent` và `/aws/lambda/cartograph-parse-worker` trong **CloudWatch → Log groups**.
3. **Mạng:** Xóa `cartograph-agent-sg` trước, tiếp theo xóa `cartograph-alb-sg` và các VPC Gateway Endpoint tạo riêng cho workshop (sau khi ALB và ECS ENI đã xóa xong).

**Kiểm tra**

```bash
aws ecs list-clusters --region "$AWS_REGION"
aws elbv2 describe-load-balancers --region "$AWS_REGION" --query "LoadBalancers[?LoadBalancerName=='cartograph-agent-alb']"
aws dynamodb list-tables --region "$AWS_REGION"
aws s3 ls | grep cartograph || echo "No cartograph S3 buckets remaining"
```

Kết quả mong đợi: Không còn `cartograph-cluster`, `cartograph-agent-alb`, `cartograph-checkpoints` hay bucket S3 nào của workshop, đảm bảo không phát sinh thêm chi phí AWS.
