---
title: "Cleanup"
date: 2026-12-18
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Delete all workshop-specific AWS resources in reverse dependency order so no Application Load Balancer, Fargate task, or storage volume continues accruing charges.

{{% notice warning %}}
Only delete resources created specifically for this workshop. Do **not** delete shared VPCs, subnets, Internet Gateways, or IAM roles used by other projects in your AWS account.
{{% /notice %}}

---

### Step 1 — Delete the ECS Service and ECS Cluster

1. Open [Amazon ECS Console → Clusters](https://console.aws.amazon.com/ecs/v2/clusters), select `cartograph-cluster`, select service `cartograph-agent-fargate`, click **Update**, set **Desired tasks** to `0`, wait for running tasks to stop, then click **Delete service**.
2. Click **Delete cluster** to remove `cartograph-cluster`.

Or via AWS CLI:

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

### Step 2 — Delete the Application Load Balancer and Target Group

1. Open [EC2 Console → Load Balancers](https://console.aws.amazon.com/ec2/home#LoadBalancers:), select `cartograph-agent-alb`, and choose **Actions → Delete load balancer**.
2. Wait ~30 seconds for network interfaces to detach, then go to **Target Groups**, select `cartograph-agent-tg`, and choose **Actions → Delete**.

---

### Step 3 — Delete the Amazon ECR repository

1. Open [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories), select `cartograph-agent`, and click **Delete** (confirm force deletion of pushed images).

Or via AWS CLI:

```bash
aws ecr delete-repository \
  --repository-name cartograph-agent \
  --force \
  --region "$AWS_REGION"
```

---

### Step 4 — Delete the Lambda function, Event Source Mapping, and SQS queues

1. Open [AWS Lambda Console](https://console.aws.amazon.com/lambda/home), select `cartograph-parse-worker`, delete the SQS trigger under **Configuration → Triggers**, then choose **Actions → Delete function**.
2. Open [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) and delete both `cartograph-parse-queue` and `cartograph-parse-dlq`.

Or via AWS CLI:

```bash
aws lambda delete-function --function-name cartograph-parse-worker --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_QUEUE_URL" --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_DLQ_URL" --region "$AWS_REGION"
```

---

### Step 5 — Delete DynamoDB table and S3 bucket

1. **DynamoDB:** Open [DynamoDB Console → Tables](https://console.aws.amazon.com/dynamodbv2/home#tables), select `cartograph-checkpoints`, and click **Delete**.
2. **S3:** Open [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home), select your tarball cache bucket, click **Empty** first (an S3 bucket cannot be deleted while non-empty), confirm permanent deletion, and then click **Delete**.

Or via AWS CLI:

```bash
aws dynamodb delete-table --table-name cartograph-checkpoints --region "$AWS_REGION"
aws s3 rb "s3://${S3_CACHE_BUCKET}" --force --region "$AWS_REGION"
```

---

### Step 6 — Delete workshop IAM roles, CloudWatch Log Groups, and Security Groups

1. **IAM Roles:** Delete only the roles created for this workshop (`cartograph-lambda-worker-role`, `cartograph-ecs-execution-role`, `cartograph-ecs-task-role`, and any workshop CI/CD role) after detaching managed/inline policies.
2. **CloudWatch Log Groups:** Delete `/ecs/cartograph-agent` and `/aws/lambda/cartograph-parse-worker` under **CloudWatch → Log groups**.
3. **Networking:** Delete `cartograph-agent-sg` first, then `cartograph-alb-sg`, and any VPC Gateway Endpoints created solely for this workshop (only after the ALB and ECS ENIs are gone).

**Verification**

```bash
aws ecs list-clusters --region "$AWS_REGION"
aws elbv2 describe-load-balancers --region "$AWS_REGION" --query "LoadBalancers[?LoadBalancerName=='cartograph-agent-alb']"
aws dynamodb list-tables --region "$AWS_REGION"
aws s3 ls | grep cartograph || echo "No cartograph S3 buckets remaining"
```

Expected result: No `cartograph-cluster`, `cartograph-agent-alb`, `cartograph-checkpoints`, or workshop S3 buckets remain, ensuring zero ongoing AWS charges.
