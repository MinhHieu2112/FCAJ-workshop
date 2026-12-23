---
title: "Amazon ECS Fargate and Application Load Balancer"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

In this module, you deploy `cartograph-agent` on **Amazon ECS Fargate (`linux/arm64`)** behind an **Application Load Balancer (ALB)**, configured to match the cluster and service names referenced in `.github/workflows/deploy-agent.yml` (`cartograph-cluster` and `cartograph-agent-fargate`).

---

### Step 1 — Configure VPC networking and security groups

**Objective**

Identify subnets across two Availability Zones and create separate security groups for the ALB and the ECS Fargate tasks.

**Instructions**

1. Open the [Amazon VPC Console](https://console.aws.amazon.com/vpc/home) in `<AWS_REGION>`.
2. Select your VPC (default VPC or a dedicated two-AZ VPC with public subnets and an Internet Gateway). Record the **VPC ID** and two **Public Subnet IDs** in different Availability Zones.
   - *(Optional cost optimization:)* Create a **VPC Gateway Endpoint** for `com.amazonaws.<AWS_REGION>.dynamodb` and `com.amazonaws.<AWS_REGION>.s3` attached to your route tables so DynamoDB and S3 traffic stays on the AWS internal network.

![overview](/images/Cartograph/5-Workshop/ecs-1.png)
![overview](/images/Cartograph/5-Workshop/ecs-2.png)

3. Create the **ALB Security Group** (`cartograph-alb-sg`):
   - **Inbound rule:** `HTTP` (TCP `80`) from `0.0.0.0/0` (or `HTTPS` `443` if you attach an ACM certificate).
   - **Outbound rule:** Allow all traffic (or restrict to TCP `2024` toward `cartograph-agent-sg`).
4. Create the **ECS Task Security Group** (`cartograph-agent-sg`):
   - **Inbound rule:** Custom TCP port `2024` with **Source** set strictly to `cartograph-alb-sg`.
   - **Outbound rule:** Allow all outbound traffic (`0.0.0.0/0`) so the agent can reach Google Gemini APIs, LangSmith, DynamoDB, and `cartograph-web`'s `/api/agent/*` endpoints.

---

### Step 2 — Create ECS Task Execution Role and Task Role

**Objective**

Separate infrastructure permissions (pulling ECR images, pushing CloudWatch Logs) from application runtime permissions (reading/writing `cartograph-checkpoints` in DynamoDB).

**Instructions**

1. Create `ecs-trust-policy.json`:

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

2. Create the **Task Execution Role** (`cartograph-ecs-execution-role`):

```bash
aws iam create-role \
  --role-name cartograph-ecs-execution-role \
  --assume-role-policy-document file://ecs-trust-policy.json

aws iam attach-role-policy \
  --role-name cartograph-ecs-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

*(If you store `GOOGLE_API_KEY` or `LANGSMITH_API_KEY` in AWS Systems Manager Parameter Store instead of plain task environment variables, grant `ssm:GetParameters` and `kms:Decrypt` to `cartograph-ecs-execution-role`.)*

3. Create the **Task Role** (`cartograph-ecs-task-role`) with scoped DynamoDB access for `DynamoDBCheckpointSaver`:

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

### Step 3 — Create CloudWatch Log Group

**Objective**

Create a log group so ECS container stdout/stderr and agent execution errors are captured centrally.

**Instructions**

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

### Step 4 — Create Target Group and Application Load Balancer

**Objective**

Provision an ALB forwarding external traffic to Fargate task IP addresses on port `2024` with health checks hitting `GET /ok`.

**Instructions**

1. Open the [Amazon EC2 Console → Target Groups](https://console.aws.amazon.com/ec2/home#TargetGroups:) and click **Create target group**:
   - **Target type:** `IP addresses` (required for Fargate `awsvpc` networking).
   - **Target group name:** `cartograph-agent-tg`
   - **Protocol / Port:** `HTTP` / `2024`
   - **VPC:** Select your VPC.
   - **Health check protocol / path:** `HTTP` and `/ok` (implemented in `cartograph-agent/src/server.ts`, returning HTTP `200` `{ "ok": true }`).
   - Click **Next → Create target group**.

![overview](/images/Cartograph/5-Workshop/alb-1.png)
![overview](/images/Cartograph/5-Workshop/alb-2.png)
![overview](/images/Cartograph/5-Workshop/alb-3.png)
![overview](/images/Cartograph/5-Workshop/alb-4.png)
![overview](/images/Cartograph/5-Workshop/alb-5.png)
![overview](/images/Cartograph/5-Workshop/alb-6.png)

2. Go to **Load Balancers → Create load balancer → Application Load Balancer**:
   - **Name:** `cartograph-agent-alb`
   - **Scheme:** `Internet-facing`
   - **VPC & Mappings:** Select your VPC and both **Public Subnets**.
   - **Security groups:** Select `cartograph-alb-sg`.
   - **Listeners and routing:** `HTTP:80` → Forward to `cartograph-agent-tg`.
   - **Idle timeout (Attributes tab after creation):** Increase **Idle timeout** from `60` to `300` seconds so long-running SSE streams from `/threads/:threadId/runs/stream` are not closed prematurely.
3. Click **Create load balancer** and record its **DNS name**.

![overview](/images/Cartograph/5-Workshop/target-group-1.png)
![overview](/images/Cartograph/5-Workshop/target-group-2.png)
![overview](/images/Cartograph/5-Workshop/target-group-3.png)
![overview](/images/Cartograph/5-Workshop/target-group-4.png)
![overview](/images/Cartograph/5-Workshop/target-group-5.png)
![overview](/images/Cartograph/5-Workshop/target-group-6.png)

*(Production hardening note: For production traffic, attach an HTTPS:443 ACM certificate to the ALB and place AWS WAF in front of the ALB checking the `X-Internal-Secret` header sent by `app/api/analyses/[id]/ask/route.ts`.)*

---

### Step 5 — Create ECS Cluster and Task Definition

**Objective**

Create `cartograph-cluster` and register an `ARM64` Fargate Task Definition for `cartograph-agent`.

**Instructions**

1. Open the [Amazon ECS Console](https://console.aws.amazon.com/ecs/v2/clusters) in `<AWS_REGION>`.
2. Click **Create cluster**:
   - **Cluster name:** `cartograph-cluster`
   - **Infrastructure:** `AWS Fargate (serverless)`
   - Click **Create**.

![overview](/images/Cartograph/5-Workshop/cluster-1.png)
![overview](/images/Cartograph/5-Workshop/cluster-2.png)

3. Go to **Task definitions → Create new task definition → Create new task definition with JSON** (or UI):
   - **Task definition family:** `cartograph-agent`
   - **Launch type:** `AWS Fargate`
   - **Operating system / Architecture:** `Linux/ARM64`
   - **Task size:** `0.5 vCPU` (`512`) and `1 GB` (`1024`) memory (adjust upward if needed)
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
       - `GOOGLE_API_KEY`: `<YOUR_GOOGLE_API_KEY>` *(or inject via SSM Parameter Store `secrets` block)*
       - *(Optional)* `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT=cartograph-agent`, `LANGSMITH_TRACING=true`
     - **Log configuration:** `awslogs` driver with `/ecs/cartograph-agent`

![overview](/images/Cartograph/5-Workshop/ecs-task-3.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-4.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-5.png)
![overview](/images/Cartograph/5-Workshop/ecs-task-6.png)

---

### Step 6 — Create the ECS Service

**Objective**

Launch `cartograph-agent-fargate` inside `cartograph-cluster`, attach it to `cartograph-agent-tg`, and confirm a `RUNNING` task.

**Instructions**

1. Inside `cartograph-cluster`, go to the **Services** tab and click **Create**.

![overview](/images/Cartograph/5-Workshop/ecs-service-1.png)

2. Configure **Compute configuration**:
   - **Launch type:** `FARGATE`
   - **Task definition:** `cartograph-agent` (latest revision)
   - **Service name:** `cartograph-agent-fargate`
   - **Desired tasks:** `1` (increase to `2` across AZs for Multi-AZ high availability)

![overview](/images/Cartograph/5-Workshop/ecs-service-2.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-3.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-4.png)

3. Configure **Networking**:
   - **VPC & Subnets:** Select your VPC and both **Public Subnets**.
   - **Security group:** `cartograph-agent-sg`.
   - **Public IP:** `Turned on` (required when running in public subnets without a NAT Gateway so containers can pull ECR images and call Gemini/LangSmith).

![overview](/images/Cartograph/5-Workshop/ecs-service-5.png)
![overview](/images/Cartograph/5-Workshop/ecs-service-6.png)

4. Configure **Load balancing**:
   - **Load balancer type:** `Application Load Balancer`
   - **Existing load balancer:** `cartograph-agent-alb`
   - **Existing target group:** `cartograph-agent-tg` (`2024:HTTP`)

![overview](/images/Cartograph/5-Workshop/ecs-service-7.png)

5. Click **Create**.

![overview](/images/Cartograph/5-Workshop/ecs-service-8.png)

**Save these values**

| Value | Description |
| --- | --- |
| `ECS_CLUSTER` | `cartograph-cluster` |
| `ECS_SERVICE` | `cartograph-agent-fargate` |
| `CARTOGRAPH_AGENT_URL` | `http://<cartograph-agent-alb-dns>` (e.g., `http://cartograph-agent-alb-123456.us-east-1.elb.amazonaws.com`) |

**Verification**

```bash
aws ecs describe-services \
  --cluster cartograph-cluster \
  --services cartograph-agent-fargate \
  --region "$AWS_REGION" \
  --query "services[0].{Status:status,Desired:desiredCount,Running:runningCount}"

curl -i "http://<ALB_DNS>/ok"
```

Expected result: `Running` equals `1`, Target Group health is `healthy`, and `GET http://<ALB_DNS>/ok` returns HTTP `200` with `{"ok":true}`.

