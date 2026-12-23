---
title: "Amazon ECS Fargate và Application Load Balancer"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

Ở bước này, bạn triển khai `cartograph-agent` trên **Amazon ECS Fargate (`linux/arm64`)** phía sau **Application Load Balancer (ALB)** với tên cluster và service khớp hoàn toàn với `.github/workflows/deploy-agent.yml` (`cartograph-cluster` và `cartograph-agent-fargate`).

---

### Bước 1 — Cấu hình mạng VPC và Security Groups

**Mục tiêu**

Xác định hai Public Subnet trên hai Availability Zone và tách riêng Security Group cho ALB và ECS Fargate tasks.

**Hướng dẫn**

1. Truy cập [Amazon VPC Console](https://console.aws.amazon.com/vpc/home) tại `<AWS_REGION>`.
2. Chọn VPC của bạn (VPC mặc định hoặc VPC 2 AZ có Public Subnets và Internet Gateway). Ghi lại **VPC ID** và hai **Public Subnet ID** thuộc hai Availability Zone khác nhau.
   - *(Tối ưu chi phí tùy chọn:)* Tạo **VPC Gateway Endpoint** cho `com.amazonaws.<AWS_REGION>.dynamodb` và `com.amazonaws.<AWS_REGION>.s3` gắn vào route table để lưu lượng tới DynamoDB và S3 đi hoàn toàn trong mạng nội bộ AWS.

![overview](/images/Cartograph/5-Workshop/ecs-1.png)
![overview](/images/Cartograph/5-Workshop/ecs-2.png)

3. Tạo **ALB Security Group** (`cartograph-alb-sg`):
   - **Inbound rule:** `HTTP` (TCP `80`) từ `0.0.0.0/0` (hoặc `HTTPS` `443` nếu bạn gắn chứng chỉ ACM).
   - **Outbound rule:** Cho phép outbound (hoặc giới hạn TCP `2024` tới `cartograph-agent-sg`).

![overview](/images/Cartograph/5-Workshop/alb-security-1.png)
![overview](/images/Cartograph/5-Workshop/alb-security-2.png)

4. Tạo **ECS Task Security Group** (`cartograph-agent-sg`):
   - **Inbound rule:** Custom TCP cổng `2024`, trường **Source** trỏ duy nhất từ `cartograph-alb-sg`.
   - **Outbound rule:** Cho phép `0.0.0.0/0` để agent gọi Google Gemini API, LangSmith, DynamoDB và gọi ngược các endpoint `/api/agent/*` của `cartograph-web`.

![overview](/images/Cartograph/5-Workshop/agent-security-1.png)
![overview](/images/Cartograph/5-Workshop/agent-security-2.png)

---

### Bước 2 — Tạo ECS Task Execution Role và Task Role

**Mục tiêu**

Tách quyền hạ tầng (kéo image ECR, đẩy CloudWatch Logs) khỏi quyền chạy ứng dụng (đọc/ghi bảng `cartograph-checkpoints` trên DynamoDB).

**Hướng dẫn**

1. Tạo tệp `ecs-trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

2. Tạo **Task Execution Role** (`cartograph-ecs-execution-role`):

```bash
aws iam create-role \
  --role-name cartograph-ecs-execution-role \
  --assume-role-policy-document file://ecs-trust-policy.json

aws iam attach-role-policy \
  --role-name cartograph-ecs-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

*(Nếu lưu `GOOGLE_API_KEY` hoặc `LANGSMITH_API_KEY` trong AWS Systems Manager Parameter Store thay vì biến môi trường trực tiếp, hãy cấp thêm `ssm:GetParameters` và `kms:Decrypt` cho `cartograph-ecs-execution-role`.)*

3. Tạo **Task Role** (`cartograph-ecs-task-role`) với quyền DynamoDB giới hạn cho `DynamoDBCheckpointSaver`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DynamoDBCheckpointer",
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem",
        "dynamodb:BatchWriteItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:<AWS_REGION>:<ACCOUNT_ID>:table/cartograph-checkpoints"
    }
  ]
}
```

```bash
aws iam create-role \
  --role-name cartograph-ecs-task-role \
  --assume-role-policy-document file://ecs-trust-policy.json

sed -e "s/<AWS_REGION>/${AWS_REGION}/g" \
    -e "s/<ACCOUNT_ID>/${ACCOUNT_ID}/g" \
    ecs-task-policy.json > /tmp/ecs-task-policy-resolved.json

aws iam put-role-policy \
  --role-name cartograph-ecs-task-role \
  --policy-name cartograph-agent-dynamodb \
  --policy-document file:///tmp/ecs-task-policy-resolved.json

rm -f ecs-trust-policy.json ecs-task-policy.json /tmp/ecs-task-policy-resolved.json
```

---

### Bước 3 — Tạo CloudWatch Log Group

**Mục tiêu**

Tạo log group để tập trung toàn bộ stdout/stderr và lỗi runtime từ container ECS.

**Hướng dẫn**

```bash
aws logs create-log-group \
  --log-group-name /ecs/cartograph-agent \
  --region "$AWS_REGION"

aws logs put-retention-policy \
  --log-group-name /ecs/cartograph-agent \
  --retention-in-days 14 \
  --region "$AWS_REGION"
```

---

### Bước 4 — Tạo Target Group và Application Load Balancer

**Mục tiêu**

Khởi tạo ALB chuyển tiếp traffic tới IP của Fargate task tại cổng `2024` với health check kiểm tra đường dẫn `GET /ok`.

**Hướng dẫn**

1. Truy cập [Amazon EC2 Console → Target Groups](https://console.aws.amazon.com/ec2/home#TargetGroups:) và nhấn **Create target group**:
   - **Target type:** `IP addresses` (bắt buộc cho chế độ mạng `awsvpc` của Fargate).
   - **Target group name:** `cartograph-agent-tg`
   - **Protocol / Port:** `HTTP` / `2024`
   - **VPC:** Chọn VPC của bạn.
   - **Health check protocol / path:** `HTTP` và `/ok` (endpoint trong `cartograph-agent/src/server.ts`, trả về HTTP `200` `{ "ok": true }`).
   - Nhấn **Next → Create target group**.

![overview](/images/Cartograph/5-Workshop/target-group-1.png)
![overview](/images/Cartograph/5-Workshop/target-group-2.png)
![overview](/images/Cartograph/5-Workshop/target-group-3.png)
![overview](/images/Cartograph/5-Workshop/target-group-4.png)
![overview](/images/Cartograph/5-Workshop/target-group-5.png)
![overview](/images/Cartograph/5-Workshop/target-group-6.png)
![overview](/images/Cartograph/5-Workshop/target-group-7.png)

2. Vào **Load Balancers → Create load balancer → Application Load Balancer**:
   - **Name:** `cartograph-agent-alb`
   - **Scheme:** `Internet-facing`
   - **VPC & Mappings:** Chọn VPC và cả hai **Public Subnets**.
   - **Security groups:** Chọn `cartograph-alb-sg`.
   - **Listeners and routing:** `HTTP:80` → Forward tới `cartograph-agent-tg`.
   - **Idle timeout (tab Attributes sau khi tạo):** Tăng **Idle timeout** từ `60` lên `300` giây để các phiên SSE streaming dài từ `/threads/:threadId/runs/stream` không bị ngắt kết nối sớm.
3. Nhấn **Create load balancer** và lưu lại **DNS name**.

![overview](/images/Cartograph/5-Workshop/alb-1.png)
![overview](/images/Cartograph/5-Workshop/alb-2.png)
![overview](/images/Cartograph/5-Workshop/alb-3.png)
![overview](/images/Cartograph/5-Workshop/alb-4.png)
![overview](/images/Cartograph/5-Workshop/alb-5.png)
![overview](/images/Cartograph/5-Workshop/alb-6.png)

*(Lưu ý môi trường production: Nên gắn chứng chỉ HTTPS:443 trên ALB và đặt AWS WAF phía trước kiểm tra header `X-Internal-Secret` gửi từ `app/api/analyses/[id]/ask/route.ts`.)*

---

### Bước 5 — Tạo ECS Cluster và Task Definition

**Mục tiêu**

Tạo `cartograph-cluster` và đăng ký Fargate Task Definition chuẩn `Linux/ARM64` cho `cartograph-agent`.

**Hướng dẫn**

1. Truy cập [Amazon ECS Console](https://console.aws.amazon.com/ecs/v2/clusters) tại `<AWS_REGION>`.
2. Nhấn **Create cluster**:
   - **Cluster name:** `cartograph-cluster`
   - **Infrastructure:** `AWS Fargate (serverless)`
   - Nhấn **Create**.

![overview](/images/Cartograph/5-Workshop/cluster-1.png)
![overview](/images/Cartograph/5-Workshop/cluster-2.png)

3. Vào **Task definitions → Create new task definition**:
   - **Task definition family:** `cartograph-agent`
   - **Launch type:** `AWS Fargate`
   - **Operating system / Architecture:** `Linux/ARM64`
   - **Task size:** `0.5 vCPU` (`512`) và `1 GB` (`1024`) RAM (có thể tăng thêm nếu cần)
   - **Task role:** `cartograph-ecs-task-role`
   - **Task execution role:** `cartograph-ecs-execution-role`

![overview](/images/Cartograph/5-Workshop/ecs-task-1.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-2.png)

   - **Container:**
     - **Name:** `cartograph-agent`
     - **Image URI:** `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent:latest`
     - **Port mapping:** Container port `2024`, Protocol `TCP`
     - **Environment variables:**
       - `PORT`: `2024`
       - `HOST`: `0.0.0.0`
       - `AWS_REGION`: `<AWS_REGION>`
       - `DYNAMODB_CHECKPOINTS_TABLE`: `cartograph-checkpoints`
       - `DYNAMODB_CHECKPOINT_TTL_DAYS`: `30`
       - `CARTOGRAPH_MODEL`: `gemini-3.5-flash-lite`
       - `GOOGLE_API_KEY`: `<YOUR_GOOGLE_API_KEY>` *(hoặc truyền qua `secrets` từ SSM Parameter Store)*
       - *(Tùy chọn)* `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT=cartograph-agent`, `LANGSMITH_TRACING=true`
     - **Log configuration:** driver `awslogs` trỏ về `/ecs/cartograph-agent`

![overview](/images/Cartograph/5-Workshop/ecs-task-3.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-4.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-5.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-6.png)

---

### Bước 6 — Tạo ECS Service

**Mục tiêu**

Khởi chạy service `cartograph-agent-fargate` trong `cartograph-cluster`, gắn vào `cartograph-agent-tg` và xác nhận task đạt trạng thái `RUNNING`.

**Hướng dẫn**

1. Trong `cartograph-cluster`, chọn tab **Services → Create**.

![overview](/images/Cartograph/5-Workshop/ecs-service-1.png)

2. Cấu hình **Compute**:
   - **Launch type:** `FARGATE`
   - **Task definition:** `cartograph-agent` (revision mới nhất)
   - **Service name:** `cartograph-agent-fargate`
   - **Desired tasks:** `1` (tăng lên `2` trên 2 AZ khi muốn chạy dự phòng Multi-AZ)

![overview](/images/Cartograph/5-Workshop/ecs-service-2.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-3.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-4.png)

3. Cấu hình **Networking**:
   - **VPC & Subnets:** Chọn VPC và cả hai **Public Subnets**.
   - **Security group:** `cartograph-agent-sg`.
   - **Public IP:** `Turned on` (bắt buộc nếu chạy trong public subnet không có NAT Gateway để container tải được image ECR và gọi Gemini/LangSmith).

![overview](/images/Cartograph/5-Workshop/ecs-service-5.png)

4. Cấu hình **Load balancing**:
   - **Load balancer type:** `Application Load Balancer`
   - **Existing load balancer:** `cartograph-agent-alb`
   - **Existing target group:** `cartograph-agent-tg` (`2024:HTTP`)

![overview](/images/Cartograph/5-Workshop/ecs-service-6.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-7.png)

5. Nhấn **Create**.

![overview](/images/Cartograph/5-Workshop/ecs-service-8.png)

**Lưu các giá trị này**

| Giá trị | Mô tả |
| --- | --- |
| `ECS_CLUSTER` | `cartograph-cluster` |
| `ECS_SERVICE` | `cartograph-agent-fargate` |
| `CARTOGRAPH_AGENT_URL` | `http://<cartograph-agent-alb-dns>` (ví dụ `http://cartograph-agent-alb-123456.us-east-1.elb.amazonaws.com`) |

**Kiểm tra**

```bash
aws ecs describe-services \
  --cluster cartograph-cluster \
  --services cartograph-agent-fargate \
  --region "$AWS_REGION" \
  --query "services[0].{Status:status,Desired:desiredCount,Running:runningCount}"

curl -i "http://<ALB_DNS>/ok"
```

Kết quả mong đợi: `Running` bằng `1`, Target Group báo `healthy` và `GET http://<ALB_DNS>/ok` trả về HTTP `200` với `{"ok":true}`.

