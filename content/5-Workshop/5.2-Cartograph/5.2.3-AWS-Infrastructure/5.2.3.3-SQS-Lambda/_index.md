---
title: "Amazon SQS and AWS Lambda worker"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Because cloning, decompressing, and AST-parsing repositories can exceed Next.js serverless request budgets (`MAX_RUN_DURATION_MS = 4 * 60 * 1000` in `lib/pipeline/run.ts`), Cartograph offloads analysis execution through **Amazon SQS** (`lib/pipeline/dispatch.ts`) to an **AWS Lambda** worker (`lambda/parse-worker.ts`).

The worker reads `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SECRET_KEY` to write stage transitions and parsed `files`, `edges`, `routes`, and `coverage` into Supabase, and optionally reads/writes tarball archives in `CARTOGRAPH_S3_CACHE_BUCKET`.

---

### Step 1 — Create the Dead Letter Queue (DLQ) and main SQS queue

**Objective**

Create a Dead Letter Queue to capture repeatedly failing parse jobs and a main queue (`cartograph-parse-queue`) with an appropriate visibility timeout and redrive policy.

**Instructions**

1. Open the [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) in `<AWS_REGION>`.
2. Click **Create queue** to create the DLQ first:
   - **Type:** `Standard`
   - **Name:** `cartograph-parse-dlq`
   - **Message retention period:** `14` days
   - Click **Create queue** and copy its **ARN**.

![overview](/images/Cartograph/5-Workshop/sqs-1.png)
![overview](/images/Cartograph/5-Workshop/sqs-2.png)
![overview](/images/Cartograph/5-Workshop/sqs-3.png)

3. Click **Create queue** again for the main queue:
   - **Type:** `Standard`
   - **Name:** `cartograph-parse-queue`
   - **Visibility timeout:** `5` minutes (`300` seconds — must exceed the Lambda function timeout so a second worker never picks up an active job mid-parse).
   - **Message retention period:** `4` days (`345600` seconds).
   - Under **Dead-letter queue**, select **Enabled**, choose `cartograph-parse-dlq`, and set **Maximum receives** to `3`.
4. Click **Create queue** and copy the main queue **URL** and **ARN**.

![overview](/images/Cartograph/5-Workshop/sqs-4.png)
![overview](/images/Cartograph/5-Workshop/sqs-5.png)
![overview](/images/Cartograph/5-Workshop/sqs-6.png)
![overview](/images/Cartograph/5-Workshop/sqs-7.png)

Or create both queues via AWS CLI:

```bash
export SQS_DLQ_URL=$(aws sqs create-queue \
  --queue-name cartograph-parse-dlq \
  --region "$AWS_REGION" \
  --query QueueUrl --output text)

export SQS_DLQ_ARN=$(aws sqs get-queue-attributes \
  --queue-url "$SQS_DLQ_URL" \
  --attribute-names QueueArn \
  --region "$AWS_REGION" \
  --query "Attributes.QueueArn" --output text)

export SQS_QUEUE_URL=$(aws sqs create-queue \
  --queue-name cartograph-parse-queue \
  --attributes "{\"VisibilityTimeout\":\"300\",\"MessageRetentionPeriod\":\"345600\",\"RedrivePolicy\":\"{\\\"deadLetterTargetArn\\\":\\\"${SQS_DLQ_ARN}\\\",\\\"maxReceiveCount\\\":\\\"3\\\"}\"}" \
  --region "$AWS_REGION" \
  --query QueueUrl --output text)

export SQS_QUEUE_ARN=$(aws sqs get-queue-attributes \
  --queue-url "$SQS_QUEUE_URL" \
  --attribute-names QueueArn \
  --region "$AWS_REGION" \
  --query "Attributes.QueueArn" --output text)
```

---

### Step 2 — Bundle the Lambda worker package

**Objective**

Bundle `lambda/parse-worker.ts` into a self-contained CommonJS deployment archive (`.lambda-out/index.js`) using the project's `esbuild` script (`scripts/build-lambda.mjs`).

**Instructions**

From the root of the Cartograph repository:

```bash
pnpm lambda:build
cd .lambda-out
zip -r ../lambda-parse-worker.zip index.js index.js.map
cd ..
```

*Why bundle instead of raw upload:* `scripts/build-lambda.mjs` resolves `@/*` TypeScript path aliases, strips Next.js `server-only` markers, and bundles `typescript`, `parser/`, and `lib/pipeline/run.ts` into a single `node20` CJS entry point (`index.handler`).

**Verification**

```bash
ls -lh .lambda-out/index.js lambda-parse-worker.zip
```

Expected result: `.lambda-out/index.js` and `lambda-parse-worker.zip` exist and are sized well under Lambda's direct upload/unzipped deployment limits.

---

### Step 3 — Create the Lambda execution role

**Objective**

Create an IAM role for `cartograph-parse-worker` with CloudWatch Logs permissions, SQS polling permissions, and scoped S3 tarball cache access.

**Instructions**

1. Create a trust policy file `lambda-trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

2. Create a least-privilege inline permissions policy `lambda-worker-policy.json` (replace `<AWS_REGION>`, `<ACCOUNT_ID>`, and `<S3_CACHE_BUCKET>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SQSPoll",
      "Effect": "Allow",
      "Action": [
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:<AWS_REGION>:<ACCOUNT_ID>:cartograph-parse-queue"
    },
    {
      "Sid": "S3TarballCache",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::<S3_CACHE_BUCKET>/tarballs/*"
    }
  ]
}
```

3. Create the role via AWS CLI (or **IAM Console → Roles → Create role**):

```bash
aws iam create-role \
  --role-name cartograph-lambda-worker-role \
  --assume-role-policy-document file://lambda-trust-policy.json

aws iam attach-role-policy \
  --role-name cartograph-lambda-worker-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

sed -e "s/<AWS_REGION>/${AWS_REGION}/g" \
    -e "s/<ACCOUNT_ID>/${ACCOUNT_ID}/g" \
    -e "s/<S3_CACHE_BUCKET>/${S3_CACHE_BUCKET}/g" \
    lambda-worker-policy.json > /tmp/lambda-worker-policy-resolved.json

aws iam put-role-policy \
  --role-name cartograph-lambda-worker-role \
  --policy-name cartograph-lambda-sqs-s3 \
  --policy-document file:///tmp/lambda-worker-policy-resolved.json

rm -f lambda-trust-policy.json lambda-worker-policy.json /tmp/lambda-worker-policy-resolved.json
```

---

### Step 4 — Deploy the Lambda function and SQS trigger

**Objective**

Create `cartograph-parse-worker` on Node.js 20 (`arm64`), set runtime environment variables, and connect `cartograph-parse-queue` with **Report batch item failures** enabled.

**Instructions**

1. Create the Lambda function via **AWS Lambda Console → Create function** (Author from scratch) or AWS CLI:
   - **Function name:** `cartograph-parse-worker`
   - **Runtime:** `Node.js 20.x`
   - **Architecture:** `arm64`
   - **Execution role:** `cartograph-lambda-worker-role`
   - **Handler:** `index.handler`
   - **Memory:** `1024` MB (recommended for AST parsing and archive extraction)
   - **Timeout:** `4` minutes (`240` seconds — stays below the `300`s SQS Visibility Timeout)

![overview](/images/Cartograph/5-Workshop/lambda-1.png)
![overview](/images/Cartograph/5-Workshop/lambda-2.png)
![overview](/images/Cartograph/5-Workshop/lambda-3.png)

```bash
export LAMBDA_ROLE_ARN="arn:aws:iam::${ACCOUNT_ID}:role/cartograph-lambda-worker-role"

aws lambda create-function \
  --function-name cartograph-parse-worker \
  --runtime nodejs20.x \
  --architectures arm64 \
  --role "$LAMBDA_ROLE_ARN" \
  --handler index.handler \
  --zip-file fileb://lambda-parse-worker.zip \
  --memory-size 1024 \
  --timeout 240 \
  --region "$AWS_REGION"
```

2. Configure environment variables on `cartograph-parse-worker` (**Configuration → Environment variables**):
   - `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL
   - `SUPABASE_SECRET_KEY`: Your Supabase service secret key
   - `CARTOGRAPH_S3_CACHE_BUCKET`: `<S3_CACHE_BUCKET>` (from Module `3.1`)
   - *(Optional)* `GOOGLE_API_KEY`: Set if you want the worker to run AI role classification for unmatched files during parsing (`lib/pipeline/run.ts`).

3. Attach the SQS Event Source Mapping (**Add trigger → SQS** or CLI):
   - **SQS queue:** `cartograph-parse-queue`
   - **Batch size:** `1` (matching `lambda/parse-worker.ts` design so one heavy repository does not block another)
   - **Report batch item failures:** **Checked / Enabled** (`--function-response-types ReportBatchItemFailures`, because `processParseWorkerEvent` returns `{ batchItemFailures }`)

```bash
aws lambda create-event-source-mapping \
  --function-name cartograph-parse-worker \
  --event-source-arn "$SQS_QUEUE_ARN" \
  --batch-size 1 \
  --function-response-types ReportBatchItemFailures \
  --region "$AWS_REGION"
```

**Save these values**

| Value | Description |
| --- | --- |
| `ANALYSIS_SQS_QUEUE_URL` | `https://sqs.<AWS_REGION>.amazonaws.com/<ACCOUNT_ID>/cartograph-parse-queue` |
| Lambda function name | `cartograph-parse-worker` |
| DLQ ARN | `arn:aws:sqs:<AWS_REGION>:<ACCOUNT_ID>:cartograph-parse-dlq` |

**Verification**

Send a malformed test message to confirm SQS invokes the Lambda worker and logs the validation error (use a unique test or purge it afterward so it does not stay in the DLQ):

```bash
aws lambda get-function --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "Configuration.{State:State,Runtime:Runtime,Arch:Architectures[0],Timeout:Timeout,Memory:MemorySize}"

aws lambda list-event-source-mappings --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "EventSourceMappings[0].{State:State,BatchSize:BatchSize,ResponseTypes:FunctionResponseTypes}"
```

Expected result: Lambda `State` is `Active`, `Arch` is `arm64`, and the event source mapping shows `State: Enabled`, `BatchSize: 1`, and `FunctionResponseTypes: ["ReportBatchItemFailures"]`.

**Troubleshooting**

{{% notice warning %}}
If `lambda/parse-worker.ts` encounters an invalid SQS payload or transient error, it returns that `messageId` in `batchItemFailures`. Ensure **Visibility Timeout (300s) > Lambda Timeout (240s)**; otherwise SQS will re-deliver a message while the first invocation is still running.
{{% /notice %}}
