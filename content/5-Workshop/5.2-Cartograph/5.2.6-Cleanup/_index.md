---
title: "Cleanup"
date: 2026-12-18
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Once you finish testing, tear down the workshop AWS resources in reverse dependency order so the Application Load Balancer, Fargate task, or idle storage does not keep billing your account.

{{% notice warning %}}
Only remove resources you created for Cartograph. Do **not** delete shared VPCs, subnets, Internet Gateways, or IAM roles used by other workloads in your AWS account.
{{% /notice %}}

---

### Step 1 — Remove the ECS service and cluster

Scale the Fargate service down to `0` desired tasks first, wait for running containers to drain, delete `cartograph-agent-fargate`, and then remove `cartograph-cluster`.

On the [Amazon ECS Console → Clusters](https://console.aws.amazon.com/ecs/v2/clusters), select `cartograph-cluster` → `cartograph-agent-fargate` → **Update**, set **Desired tasks** to `0`, wait for tasks to stop, click **Delete service**, and finally **Delete cluster**. Or run the same steps from the CLI:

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

Open [EC2 Console → Load Balancers](https://console.aws.amazon.com/ec2/home#LoadBalancers:), select `cartograph-agent-alb`, and choose **Actions → Delete load balancer**. Give AWS ~30 seconds to release the ALB's Elastic Network Interfaces, then open **Target Groups**, select `cartograph-agent-tg`, and click **Actions → Delete**.

---

### Step 3 — Delete the Amazon ECR repository

In [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories), delete `cartograph-agent` with force image deletion enabled, or run:

```bash
aws ecr delete-repository \
  --repository-name cartograph-agent \
  --force \
  --region "$AWS_REGION"
```

---

### Step 4 — Delete the Lambda function, SQS trigger, and queues

Open [AWS Lambda Console](https://console.aws.amazon.com/lambda/home), select `cartograph-parse-worker`, remove the SQS trigger under **Configuration → Triggers**, and choose **Actions → Delete function**. Next, open [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) and delete both `cartograph-parse-queue` and `cartograph-parse-dlq`.

Or remove all three from the terminal:

```bash
aws lambda delete-function --function-name cartograph-parse-worker --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_QUEUE_URL" --region "$AWS_REGION"
aws sqs delete-queue --queue-url "$SQS_DLQ_URL" --region "$AWS_REGION"
```

---

### Step 5 — Delete the DynamoDB table and S3 bucket

1. **DynamoDB:** Open [DynamoDB Console → Tables](https://console.aws.amazon.com/dynamodbv2/home#tables), select `cartograph-checkpoints`, and click **Delete**.
2. **S3:** Open [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home), select your tarball cache bucket, **Empty** it first (S3 refuses to delete a non-empty bucket), and then **Delete** the bucket.

Or via AWS CLI:

```bash
aws dynamodb delete-table --table-name cartograph-checkpoints --region "$AWS_REGION"
aws s3 rb "s3://${S3_CACHE_BUCKET}" --force --region "$AWS_REGION"
```

---

### Step 6 — Remove workshop IAM roles, log groups, and security groups

Clean up the remaining supporting resources created solely for this workshop:

1. **IAM roles:** Detach managed and inline policies, then delete `cartograph-lambda-worker-role`, `cartograph-ecs-execution-role`, `cartograph-ecs-task-role`, and any workshop CI/CD role.
2. **CloudWatch log groups:** Delete `/ecs/cartograph-agent` and `/aws/lambda/cartograph-parse-worker` under **CloudWatch → Log groups**.
3. **Security groups & VPC endpoints:** Once the ALB and ECS ENIs are fully detached, delete `cartograph-agent-sg` first (because it references `cartograph-alb-sg`), then delete `cartograph-alb-sg` and any workshop-only VPC Gateway Endpoints.

Run a quick check to make sure nothing billable from the workshop remains:

```bash
aws ecs list-clusters --region "$AWS_REGION"
aws elbv2 describe-load-balancers --region "$AWS_REGION" --query "LoadBalancers[?LoadBalancerName=='cartograph-agent-alb']"
aws dynamodb list-tables --region "$AWS_REGION"
aws s3 ls | grep cartograph || echo "No cartograph S3 buckets remaining"
```
