---
title: "Amazon ECS Fargate và Application Load Balancer"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

Khi image ARM64 đã có trên ECR và bảng DynamoDB đã sẵn sàng, chúng ta sẽ triển khai `cartograph-agent` lên **Amazon ECS Fargate (`linux/arm64`)** phía sau **Application Load Balancer (ALB)**. Tên cluster và service giữ đúng theo `.github/workflows/deploy-agent.yml` (`cartograph-cluster` và `cartograph-agent-fargate`) để pipeline CI/CD ở mục sau tự động nhận diện.

---

### Bước 1 — Chọn VPC subnet và tạo Security Groups

Fargate task và ALB internet-facing cần hai public subnet nằm ở hai Availability Zone khác nhau. Chúng ta cũng tách làm hai Security Group để container agent chỉ nhận lưu lượng cổng `2024` đi qua ALB.

1. Mở [Amazon VPC Console](https://console.aws.amazon.com/vpc/home) tại `<AWS_REGION>`, chọn VPC bạn sẽ dùng (VPC mặc định hoặc VPC 2 AZ có Public Subnets và Internet Gateway), rồi ghi lại **VPC ID** cùng hai **Public Subnet ID** thuộc hai AZ khác nhau.
   - *(Tối ưu chi phí tùy chọn:)* Gắn **VPC Gateway Endpoint** cho `com.amazonaws.<AWS_REGION>.dynamodb` và `com.amazonaws.<AWS_REGION>.s3` vào route table để kết nối tới DynamoDB và S3 đi hoàn toàn trong mạng nội bộ AWS.

![overview](/images/Cartograph/5-Workshop/ecs-1.png)
![overview](/images/Cartograph/5-Workshop/ecs-2.png)

2. Tạo **ALB Security Group** (`cartograph-alb-sg`):
   - **Inbound rule:** `HTTP` (TCP `80`) từ `0.0.0.0/0` (hoặc `HTTPS` `443` nếu bạn gắn chứng chỉ ACM).
   - **Outbound rule:** Cho phép outbound (hoặc giới hạn TCP `2024` tới `cartograph-agent-sg`).

![overview](/images/Cartograph/5-Workshop/alb-security-1.png)
![overview](/images/Cartograph/5-Workshop/alb-security-2.png)

3. Tạo **ECS Task Security Group** (`cartograph-agent-sg`):
   - **Inbound rule:** Custom TCP cổng `2024`, trường **Source** trỏ duy nhất tới `cartograph-alb-sg`.
   - **Outbound rule:** Cho phép `0.0.0.0/0` để agent gọi Google Gemini API, LangSmith, DynamoDB và gọi ngược các endpoint `/api/agent/*` của `cartograph-web`.

![overview](/images/Cartograph/5-Workshop/agent-security-1.png)
![overview](/images/Cartograph/5-Workshop/agent-security-2.png)

---

### Bước 2 — Tạo ECS Execution Role và Task Role

ECS tách làm hai role: **execution role** để Fargate agent kéo image từ ECR và ghi log ra CloudWatch, còn **task role** dùng cho mã ứng dụng (`DynamoDBCheckpointSaver`) khi đọc ghi bảng `cartograph-checkpoints`.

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

2. Tạo **Task Execution Role** (`cartograph-ecs-execution-role`) và gắn managed policy chuẩn của ECS:

```bash
aws iam create-role \
  --role-name cartograph-ecs-execution-role \
  --assume-role-policy-document file://ecs-trust-policy.json

aws iam attach-role-policy \
  --role-name cartograph-ecs-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

*(Nếu lưu `GOOGLE_API_KEY` hay `LANGSMITH_API_KEY` trong AWS Systems Manager Parameter Store thay vì truyền thẳng biến môi trường, hãy cấp thêm `ssm:GetParameters` và `kms:Decrypt` cho `cartograph-ecs-execution-role`.)*

3. Lưu inline policy giới hạn quyền DynamoDB vào tệp `ecs-task-policy.json`:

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

4. Tạo `cartograph-ecs-task-role` và gắn policy vừa chuẩn bị:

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

Tạo sẵn `/ecs/cartograph-agent` với thời gian giữ log 14 ngày để container đẩy log ra ngay từ lần khởi chạy đầu tiên:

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

Do Fargate dùng chế độ mạng `awsvpc`, Target Group bắt buộc phải chọn đích là **IP addresses** thay vì instance EC2. Phía ứng dụng, `cartograph-agent/src/server.ts` cung cấp endpoint `GET /ok` trả về HTTP `200` (`{ "ok": true }`) để ALB kiểm tra sức khỏe task.

1. Mở [Amazon EC2 Console → Target Groups](https://console.aws.amazon.com/ec2/home#TargetGroups:) và nhấn **Create target group**:
   - **Target type:** `IP addresses`
   - **Target group name:** `cartograph-agent-tg`
   - **Protocol / Port:** `HTTP` / `2024`
   - **VPC:** Chọn VPC của bạn.
   - **Health check protocol / path:** `HTTP` và `/ok`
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
   - **Security groups:** `cartograph-alb-sg`
   - **Listeners and routing:** `HTTP:80` → Forward tới `cartograph-agent-tg`
3. Nhấn **Create load balancer** và lưu lại **DNS name**. Sau khi ALB hoạt động, mở tab **Attributes** và tăng **Idle timeout** từ `60` lên `300` giây để các luồng Server-Sent Events dài trên `/threads/:threadId/runs/stream` không bị ngắt kết nối giữa chừng.

![overview](/images/Cartograph/5-Workshop/alb-1.png)
![overview](/images/Cartograph/5-Workshop/alb-2.png)
![overview](/images/Cartograph/5-Workshop/alb-3.png)
![overview](/images/Cartograph/5-Workshop/alb-4.png)
![overview](/images/Cartograph/5-Workshop/alb-5.png)
![overview](/images/Cartograph/5-Workshop/alb-6.png)

*(Lưu ý cho môi trường production: Nên gắn chứng chỉ HTTPS:443 trên ALB và đặt AWS WAF kiểm tra header `X-Internal-Secret` gửi từ `app/api/analyses/[id]/ask/route.ts`.)*

---

### Bước 5 — Tạo ECS Cluster và Task Definition

Vì Docker image đã được build cho `linux/arm64`, phần Task Definition cũng phải chọn đúng `Linux/ARM64`; nếu để nhầm `X86_64`, task sẽ báo lỗi lệch kiến trúc (`exec format error`) ngay khi khởi động container.

1. Mở [Amazon ECS Console](https://console.aws.amazon.com/ecs/v2/clusters) tại `<AWS_REGION>`, nhấn **Create cluster**, đặt tên `cartograph-cluster`, giữ nguyên **AWS Fargate (serverless)** rồi nhấn **Create**.

![overview](/images/Cartograph/5-Workshop/cluster-1.png)
![overview](/images/Cartograph/5-Workshop/cluster-2.png)

2. Vào **Task definitions → Create new task definition** và cấu hình:
   - **Task definition family:** `cartograph-agent`
   - **Launch type:** `AWS Fargate`
   - **Operating system / Architecture:** `Linux/ARM64`
   - **Task size:** `0.5 vCPU` (`512`) và `1 GB` (`1024`) RAM
   - **Task role:** `cartograph-ecs-task-role`
   - **Task execution role:** `cartograph-ecs-execution-role`

![overview](/images/Cartograph/5-Workshop/ecs-task-1.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-2.png)

   - **Container (`cartograph-agent`):**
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

### Bước 6 — Khởi chạy ECS Service

1. Trong `cartograph-cluster`, mở tab **Services** và nhấn **Create**.

![overview](/images/Cartograph/5-Workshop/ecs-service-1.png)

2. Ở mục **Compute configuration**, chọn launch type `FARGATE`, task definition `cartograph-agent` (revision mới nhất), tên service `cartograph-agent-fargate` và **Desired tasks** bằng `1` (tăng lên `2` qua 2 AZ khi muốn thử nghiệm dự phòng Multi-AZ).

![overview](/images/Cartograph/5-Workshop/ecs-service-2.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-3.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-4.png)

3. Ở mục **Networking**, chọn VPC, cả hai **Public Subnets**, security group `cartograph-agent-sg` và bật **Public IP** (`Turned on`)—khi chạy trong public subnet không có NAT Gateway, container cần IP công khai để kéo image ECR và gọi Gemini/LangSmith.

![overview](/images/Cartograph/5-Workshop/ecs-service-5.png)

4. Ở mục **Load balancing**, chọn **Application Load Balancer**, gắn `cartograph-agent-alb` và trỏ về target group `cartograph-agent-tg` (`2024:HTTP`).

![overview](/images/Cartograph/5-Workshop/ecs-service-6.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-7.png)

5. Nhấn **Create** và đợi task chuyển sang trạng thái `RUNNING`.

![overview](/images/Cartograph/5-Workshop/ecs-service-8.png)

Lưu lại các thông số này cho mục `5.2.4` và `5.2.5`:

| Giá trị | Mô tả |
| --- | --- |
| `ECS_CLUSTER` | `cartograph-cluster` |
| `ECS_SERVICE` | `cartograph-agent-fargate` |
| `CARTOGRAPH_AGENT_URL` | `http://<cartograph-agent-alb-dns>` (ví dụ `http://cartograph-agent-alb-123456.us-east-1.elb.amazonaws.com`) |

Kiểm tra `runningCount` đạt `1`, Target Group báo `healthy` và `/ok` trả về `{"ok":true}`:

```bash
aws ecs describe-services \
  --cluster cartograph-cluster \
  --services cartograph-agent-fargate \
  --region "$AWS_REGION" \
  --query "services[0].{Status:status,Desired:desiredCount,Running:runningCount}"

curl -i "http://<ALB_DNS>/ok"
```
