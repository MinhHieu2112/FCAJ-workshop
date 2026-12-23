---
title: "Amazon SQS and AWS Lambda worker"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Downloading, decompressing, and parsing a TypeScript repository can easily exceed serverless HTTP request timeouts (`MAX_RUN_DURATION_MS = 4 * 60 * 1000` in `lib/pipeline/run.ts`). Cartograph decouples ingestion from the API route by pushing analysis jobs onto **Amazon SQS** (`lib/pipeline/dispatch.ts`) and processing them in an **AWS Lambda** worker (`lambda/parse-worker.ts`).

The worker needs `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SECRET_KEY` to write progress transitions and AST results into Supabase, plus `CARTOGRAPH_S3_CACHE_BUCKET` to read and populate commit-SHA tarball caches.

---

### Step 1 — Create the Dead Letter Queue and main SQS queue

Create the Dead Letter Queue (`cartograph-parse-dlq`) first so you already have its ARN when configuring the redrive policy on the main queue (`cartograph-parse-queue`).

1. Open the [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) in `<AWS_REGION>` and click **Create queue**.
2. Create the DLQ with **Type** `Standard`, **Name** `cartograph-parse-dlq`, and **Message retention period** `14` days, then copy its **ARN**.

![overview](/images/Cartograph/5-Workshop/sqs-1.png)
![overview](/images/Cartograph/5-Workshop/sqs-2.png)
![overview](/images/Cartograph/5-Workshop/sqs-3.png)

3. Click **Create queue** again for the main queue:
   - **Type:** `Standard`
   - **Name:** `cartograph-parse-queue`
   - **Visibility timeout:** `300` seconds (`5` minutes). Keeping this above the 240-second Lambda timeout ensures SQS does not re-deliver a message to a second worker while the first invocation is still parsing.
   - **Message retention period:** `4` days (`345600` seconds).
   - **Dead-letter queue:** Enabled, pointing to `cartograph-parse-dlq` with **Maximum receives** set to `3`.
4. Create the queue and save its **URL** and **ARN**.

![overview](/images/Cartograph/5-Workshop/sqs-4.png)
![overview](/images/Cartograph/5-Workshop/sqs-5.png)
![overview](/images/Cartograph/5-Workshop/sqs-6.png)
![overview](/images/Cartograph/5-Workshop/sqs-7.png)

The equivalent AWS CLI setup:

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

### Step 2 — Bundle the Lambda worker with esbuild

Instead of uploading raw TypeScript or the entire `node_modules` tree, Cartograph provides `scripts/build-lambda.mjs`. Running the build resolves `@/*` path aliases, strips Next.js `server-only` imports, and emits a single `node20` CommonJS bundle (`.lambda-out/index.js`) exposing `index.handler`:

```bash
pnpm lambda:build
cd .lambda-out
zip -r ../lambda-parse-worker.zip index.js index.js.map
cd ..
```

Verify both artifacts exist and stay comfortably within Lambda's package limits:

```bash
ls -lh .lambda-out/index.js lambda-parse-worker.zip
```

---

### Step 3 — Create the Lambda execution role

The worker needs basic CloudWatch Logs access, permission to poll and delete messages from `cartograph-parse-queue`, and read/write permissions scoped strictly to the `tarballs/*` prefix inside your S3 cache bucket.

1. Save the trust policy as `lambda-trust-policy.json`:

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

2. Save the inline permissions policy as `lambda-worker-policy.json` (with placeholders `<AWS_REGION>`, `<ACCOUNT_ID>`, and `<S3_CACHE_BUCKET>`):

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

3. Create `cartograph-lambda-worker-role` and attach both policies:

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

### Step 4 — Deploy the Lambda function and wire the SQS trigger

Create `cartograph-parse-worker` using `Node.js 20.x` on `arm64`. We give the function `1024` MB of memory so AST parsing and tarball extraction finish quickly, and cap timeout at `240` seconds (`4` minutes) to stay well under the `300`-second SQS Visibility Timeout.

1. In **AWS Lambda Console → Create function** (Author from scratch), configure:
   - **Function name:** `cartograph-parse-worker`
   - **Runtime:** `Node.js 20.x`
   - **Architecture:** `arm64`
   - **Execution role:** `cartograph-lambda-worker-role`
   - **Handler:** `index.handler`
   - **Memory:** `1024` MB
   - **Timeout:** `240` seconds (`4` minutes)

![overview](/images/Cartograph/5-Workshop/lambda-1.png)
![overview](/images/Cartograph/5-Workshop/lambda-2.png)
![overview](/images/Cartograph/5-Workshop/lambda-3.png)

Or deploy the ZIP bundle via CLI:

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

2. Under **Configuration → Environment variables**, set:
   - `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL
   - `SUPABASE_SECRET_KEY`: Your Supabase service secret key
   - `CARTOGRAPH_S3_CACHE_BUCKET`: `<S3_CACHE_BUCKET>` (from Module `3.1`)
   - *(Optional)* `GOOGLE_API_KEY`: Enables AI role classification for files that do not match deterministic heuristics (`lib/pipeline/run.ts`).

3. Under **Add trigger → SQS**, bind `cartograph-parse-queue` with **Batch size** set to `1`—one large repository should not stall another—and check **Report batch item failures** so `processParseWorkerEvent` can return `{ batchItemFailures }` cleanly:

```bash
aws lambda create-event-source-mapping \
  --function-name cartograph-parse-worker \
  --event-source-arn "$SQS_QUEUE_ARN" \
  --batch-size 1 \
  --function-response-types ReportBatchItemFailures \
  --region "$AWS_REGION"
```

Save these identifiers before moving on:

| Value | Description |
| --- | --- |
| `ANALYSIS_SQS_QUEUE_URL` | `https://sqs.<AWS_REGION>.amazonaws.com/<ACCOUNT_ID>/cartograph-parse-queue` |
| Lambda function name | `cartograph-parse-worker` |
| DLQ ARN | `arn:aws:sqs:<AWS_REGION>:<ACCOUNT_ID>:cartograph-parse-dlq` |

Confirm the function is `Active` on `arm64` and the SQS mapping is `Enabled` with `BatchSize: 1`:

```bash
aws lambda get-function --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "Configuration.{State:State,Runtime:Runtime,Arch:Architectures[0],Timeout:Timeout,Memory:MemorySize}"

aws lambda list-event-source-mappings --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "EventSourceMappings[0].{State:State,BatchSize:BatchSize,ResponseTypes:FunctionResponseTypes}"
```

{{% notice warning %}}
When `lambda/parse-worker.ts` rejects a malformed payload or hits a transient error, it returns the failed `messageId` inside `batchItemFailures`. Always keep **Visibility Timeout (300s) > Lambda Timeout (240s)** so SQS waits for the invocation to finish before re-queuing.
{{% /notice %}}
