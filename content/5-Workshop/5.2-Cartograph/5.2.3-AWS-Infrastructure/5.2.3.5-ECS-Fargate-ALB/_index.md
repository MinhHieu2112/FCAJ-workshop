---
title: "Amazon ECS Fargate and Application Load Balancer"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

With the ARM64 image pushed to ECR and DynamoDB ready, we can deploy `cartograph-agent` on **Amazon ECS Fargate (`linux/arm64`)** behind an **Application Load Balancer (ALB)**. The cluster and service names here match `.github/workflows/deploy-agent.yml` (`cartograph-cluster` and `cartograph-agent-fargate`) so CI/CD picks them up automatically in the next module.

---

### Step 1 — Pick VPC subnets and create security groups

Fargate tasks and an internet-facing ALB need two subnets in separate Availability Zones. We also split security groups so the agent container only accepts port `2024` traffic routed through the ALB.

1. Open the [Amazon VPC Console](https://console.aws.amazon.com/vpc/home) in `<AWS_REGION>`, choose your VPC (the default VPC or a two-AZ VPC with public subnets and an Internet Gateway), and note the **VPC ID** plus two **Public Subnet IDs** in different AZs.
   - *(Optional cost optimization:)* Attach **VPC Gateway Endpoints** for `com.amazonaws.<AWS_REGION>.dynamodb` and `com.amazonaws.<AWS_REGION>.s3` to your route tables so DynamoDB and S3 requests stay on the AWS internal network.

![overview](/images/Cartograph/5-Workshop/ecs-1.png)
![overview](/images/Cartograph/5-Workshop/ecs-2.png)

2. Create the **ALB Security Group** (`cartograph-alb-sg`):
   - **Inbound rule:** `HTTP` (TCP `80`) from `0.0.0.0/0` (or `HTTPS` `443` if you terminate TLS with an ACM certificate).
   - **Outbound rule:** Allow all outbound traffic (or restrict to TCP `2024` toward `cartograph-agent-sg`).

![overview](/images/Cartograph/5-Workshop/alb-security-1.png)
![overview](/images/Cartograph/5-Workshop/alb-security-2.png)

3. Create the **ECS Task Security Group** (`cartograph-agent-sg`):
   - **Inbound rule:** Custom TCP port `2024` with **Source** referencing `cartograph-alb-sg`.
   - **Outbound rule:** Allow all outbound traffic (`0.0.0.0/0`) so the agent can call Google Gemini APIs, LangSmith, DynamoDB, and `cartograph-web`'s `/api/agent/*` endpoints.

![overview](/images/Cartograph/5-Workshop/agent-security-1.png)
![overview](/images/Cartograph/5-Workshop/agent-security-2.png)

---

### Step 2 — Create the ECS execution and task roles

ECS uses two distinct IAM roles: an **execution role** so the Fargate agent can pull images from ECR and push logs to CloudWatch, and a **task role** so your application code (`DynamoDBCheckpointSaver`) can read and write `cartograph-checkpoints`.

1. Save `ecs-trust-policy.json`:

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

2. Create `cartograph-ecs-execution-role` and attach the AWS managed execution policy:

```bash
aws iam create-role \
  --role-name cartograph-ecs-execution-role \
  --assume-role-policy-document file://ecs-trust-policy.json

aws iam attach-role-policy \
  --role-name cartograph-ecs-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

*(If you inject `GOOGLE_API_KEY` or `LANGSMITH_API_KEY` via AWS Systems Manager Parameter Store `secrets` instead of plain task environment variables, grant `ssm:GetParameters` and `kms:Decrypt` to `cartograph-ecs-execution-role`.)*

3. Save the scoped DynamoDB policy as `ecs-task-policy.json`:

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

4. Create `cartograph-ecs-task-role` and attach the resolved policy:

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

### Step 3 — Create the CloudWatch log group

Create `/ecs/cartograph-agent` beforehand with a 14-day retention policy so container logs are captured from the very first task launch:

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

### Step 4 — Create the Target Group and Application Load Balancer

Because Fargate runs in `awsvpc` mode, the Target Group must register **IP addresses** rather than EC2 instance IDs. Meanwhile, `cartograph-agent/src/server.ts` serves a lightweight health check at `GET /ok` returning HTTP `200` (`{ "ok": true }`).

1. Open [Amazon EC2 Console → Target Groups](https://console.aws.amazon.com/ec2/home#TargetGroups:) and click **Create target group**:
   - **Target type:** `IP addresses`
   - **Target group name:** `cartograph-agent-tg`
   - **Protocol / Port:** `HTTP` / `2024`
   - **VPC:** Select your VPC.
   - **Health check protocol / path:** `HTTP` and `/ok`
   - Click **Next → Create target group**.

![overview](/images/Cartograph/5-Workshop/target-group-1.png)
![overview](/images/Cartograph/5-Workshop/target-group-2.png)
![overview](/images/Cartograph/5-Workshop/target-group-3.png)
![overview](/images/Cartograph/5-Workshop/target-group-4.png)
![overview](/images/Cartograph/5-Workshop/target-group-5.png)
![overview](/images/Cartograph/5-Workshop/target-group-6.png)
![overview](/images/Cartograph/5-Workshop/target-group-7.png)

2. Open **Load Balancers → Create load balancer → Application Load Balancer**:
   - **Name:** `cartograph-agent-alb`
   - **Scheme:** `Internet-facing`
   - **VPC & Mappings:** Select your VPC and both **Public Subnets**.
   - **Security groups:** `cartograph-alb-sg`
   - **Listeners and routing:** `HTTP:80` → Forward to `cartograph-agent-tg`
3. Click **Create load balancer** and copy its **DNS name**. Once active, open the ALB **Attributes** tab and raise **Idle timeout** from `60` to `300` seconds so long-running Server-Sent Events streams on `/threads/:threadId/runs/stream` are not cut off mid-answer.

![overview](/images/Cartograph/5-Workshop/alb-1.png)
![overview](/images/Cartograph/5-Workshop/alb-2.png)
![overview](/images/Cartograph/5-Workshop/alb-3.png)
![overview](/images/Cartograph/5-Workshop/alb-4.png)
![overview](/images/Cartograph/5-Workshop/alb-5.png)
![overview](/images/Cartograph/5-Workshop/alb-6.png)

*(Production hardening note: For live workloads, terminate TLS (`HTTPS:443`) with an ACM certificate on the ALB and attach AWS WAF rules checking the `X-Internal-Secret` header sent by `app/api/analyses/[id]/ask/route.ts`.)*

---

### Step 5 — Create the ECS cluster and task definition

The container image was built for `linux/arm64`, so the Task Definition must select `Linux/ARM64` as well; leaving it on `X86_64` fails at task startup with an architecture mismatch (`exec format error`).

1. Open the [Amazon ECS Console](https://console.aws.amazon.com/ecs/v2/clusters) in `<AWS_REGION>`, click **Create cluster**, name it `cartograph-cluster`, keep **AWS Fargate (serverless)** selected, and click **Create**.

![overview](/images/Cartograph/5-Workshop/cluster-1.png)
![overview](/images/Cartograph/5-Workshop/cluster-2.png)

2. Open **Task definitions → Create new task definition** and configure:
   - **Task definition family:** `cartograph-agent`
   - **Launch type:** `AWS Fargate`
   - **Operating system / Architecture:** `Linux/ARM64`
   - **Task size:** `0.5 vCPU` (`512`) and `1 GB` (`1024`) memory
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
       - `GOOGLE_API_KEY`: `<YOUR_GOOGLE_API_KEY>` *(or inject via SSM Parameter Store `secrets`)*
       - *(Optional)* `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT=cartograph-agent`, `LANGSMITH_TRACING=true`
     - **Log configuration:** `awslogs` driver writing to `/ecs/cartograph-agent`

![overview](/images/Cartograph/5-Workshop/ecs-task-3.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-4.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-5.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-6.png)

---

### Step 6 — Launch the ECS service

1. Inside `cartograph-cluster`, open the **Services** tab and click **Create**.

![overview](/images/Cartograph/5-Workshop/ecs-service-1.png)

2. Under **Compute configuration**, select launch type `FARGATE`, task definition `cartograph-agent` (latest revision), service name `cartograph-agent-fargate`, and **Desired tasks** `1` (set to `2` across AZs when testing Multi-AZ failover).

![overview](/images/Cartograph/5-Workshop/ecs-service-2.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-3.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-4.png)

3. Under **Networking**, select your VPC, both **Public Subnets**, security group `cartograph-agent-sg`, and leave **Public IP** **Turned on** (without a NAT Gateway, Fargate tasks in public subnets need a public IP to pull ECR images and reach Gemini/LangSmith).

![overview](/images/Cartograph/5-Workshop/ecs-service-5.png)

4. Under **Load balancing**, pick **Application Load Balancer**, attach the existing `cartograph-agent-alb`, and route to `cartograph-agent-tg` (`2024:HTTP`).

![overview](/images/Cartograph/5-Workshop/ecs-service-6.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-7.png)

5. Click **Create** and wait for the task to reach `RUNNING`.

![overview](/images/Cartograph/5-Workshop/ecs-service-8.png)

Record these values for Modules `5.2.4` and `5.2.5`:

| Value | Description |
| --- | --- |
| `ECS_CLUSTER` | `cartograph-cluster` |
| `ECS_SERVICE` | `cartograph-agent-fargate` |
| `CARTOGRAPH_AGENT_URL` | `http://<cartograph-agent-alb-dns>` (e.g., `http://cartograph-agent-alb-123456.us-east-1.elb.amazonaws.com`) |

Confirm that `runningCount` equals `1`, the target passes its ALB health check, and `/ok` responds with `{"ok":true}`:

```bash
aws ecs describe-services \
  --cluster cartograph-cluster \
  --services cartograph-agent-fargate \
  --region "$AWS_REGION" \
  --query "services[0].{Status:status,Desired:desiredCount,Running:runningCount}"

curl -i "http://<ALB_DNS>/ok"
```
