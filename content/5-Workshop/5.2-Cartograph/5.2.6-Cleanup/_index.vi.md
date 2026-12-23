---
title: "Dọn dẹp tài nguyên"
date: 2026-12-18
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Sau khi kiểm thử xong, hãy xóa toàn bộ tài nguyên AWS của workshop theo thứ tự ngược lại với lúc tạo để Application Load Balancer, task Fargate hoặc dung lượng lưu trữ còn sót không tiếp tục phát sinh phí.

{{% notice warning %}}
Chỉ xóa các tài nguyên được tạo riêng cho Cartograph. Tuyệt đối **không** xóa VPC dùng chung, subnet mặc định, Internet Gateway hay các IAM role đang phục vụ dự án khác trong tài khoản AWS.
{{% /notice %}}

---

### Bước 1 — Xóa ECS Service và ECS Cluster

Giảm **Desired tasks** về `0` trước để task đang chạy dừng hẳn, xóa service `cartograph-agent-fargate`, rồi mới xóa `cartograph-cluster`.

Trên [Amazon ECS Console → Clusters](https://console.aws.amazon.com/ecs/v2/clusters), chọn `cartograph-cluster` → `cartograph-agent-fargate` → **Update**, đặt **Desired tasks** về `0`, đợi task dừng xong rồi bấm **Delete service**, sau đó bấm **Delete cluster**. Hoặc chạy qua AWS CLI:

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

Mở [EC2 Console → Load Balancers](https://console.aws.amazon.com/ec2/home#LoadBalancers:), chọn `cartograph-agent-alb` rồi chọn **Actions → Delete load balancer**. Chờ khoảng 30 giây để AWS giải phóng các Elastic Network Interface của ALB, sau đó sang **Target Groups**, chọn `cartograph-agent-tg` và chọn **Actions → Delete**.

---

### Bước 3 — Xóa Amazon ECR repository

Mở [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories), chọn `cartograph-agent` và nhấn **Delete** (bật tùy chọn xóa cưỡng bức toàn bộ image bên trong), hoặc chạy CLI:

```bash
aws ecr delete-repository \
  --repository-name cartograph-agent \
  --force \
  --region "$AWS_REGION"
```

---

### Bước 4 — Xóa Lambda function, SQS trigger và các hàng đợi

Mở [AWS Lambda Console](https://console.aws.amazon.com/lambda/home), chọn `cartograph-parse-worker`, xóa SQS trigger ở mục **Configuration → Triggers**, rồi chọn **Actions → Delete function**. Tiếp theo, vào [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) và xóa cả hai hàng đợi `cartograph-parse-queue` và `cartograph-parse-dlq`.

Hoặc xóa cả ba thành phần bằng CLI:

```bash
aws lambda delete-function --function-name cartograph-parse-worker --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_QUEUE_URL" --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_DLQ_URL" --region "$AWS_REGION"
```

---

### Bước 5 — Xóa bảng DynamoDB và S3 bucket

1. **DynamoDB:** Mở [DynamoDB Console → Tables](https://console.aws.amazon.com/dynamodbv2/home#tables), chọn `cartograph-checkpoints` và nhấn **Delete**.
2. **S3:** Mở [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home), chọn bucket lưu cache tarball, nhấn **Empty** để xóa hết object bên trong trước (S3 không cho xóa bucket khi vẫn còn dữ liệu), rồi mới nhấn **Delete**.

Lệnh CLI tương ứng:

```bash
aws dynamodb delete-table --table-name cartograph-checkpoints --region "$AWS_REGION"
aws s3 rb "s3://${S3_CACHE_BUCKET}" --force --region "$AWS_REGION"
```

---

### Bước 6 — Xóa IAM roles, log groups và security groups của workshop

Dọn nốt các tài nguyên phụ trợ chỉ tạo riêng cho bài lab:

1. **IAM roles:** Gỡ các managed/inline policy rồi xóa `cartograph-lambda-worker-role`, `cartograph-ecs-execution-role`, `cartograph-ecs-task-role` cùng role CI/CD riêng (nếu có).
2. **CloudWatch log groups:** Xóa `/ecs/cartograph-agent` và `/aws/lambda/cartograph-parse-worker` tại **CloudWatch → Log groups**.
3. **Security groups & VPC endpoint:** Sau khi các ENI của ALB và ECS đã giải phóng hoàn toàn, xóa `cartograph-agent-sg` trước (vì nó đang tham chiếu tới `cartograph-alb-sg`), tiếp theo xóa `cartograph-alb-sg` và các VPC Gateway Endpoint tạo riêng cho workshop.

Kiểm tra lại lần cuối để chắc chắn không còn tài nguyên tính phí nào của bài lab sót lại:

```bash
aws ecs list-clusters --region "$AWS_REGION"
aws elbv2 describe-load-balancers --region "$AWS_REGION" --query "LoadBalancers[?LoadBalancerName=='cartograph-agent-alb']"
aws dynamodb list-tables --region "$AWS_REGION"
aws s3 ls | grep cartograph || echo "No cartograph S3 buckets remaining"
```
