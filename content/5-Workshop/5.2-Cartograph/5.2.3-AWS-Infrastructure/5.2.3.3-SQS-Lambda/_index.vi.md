---
title: "Amazon SQS và AWS Lambda worker"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Việc clone, giải nén và phân tích AST các repository lớn rất dễ vượt quá giới hạn thời gian HTTP request của Next.js (`MAX_RUN_DURATION_MS = 4 * 60 * 1000` trong `lib/pipeline/run.ts`). Cartograph tách khâu xử lý nặng này bằng cách đẩy job phân tích vào **Amazon SQS** (`lib/pipeline/dispatch.ts`) để **AWS Lambda** (`lambda/parse-worker.ts`) chạy nền độc lập.

Worker cần `NEXT_PUBLIC_SUPABASE_URL` và `SUPABASE_SECRET_KEY` để ghi tiến trình và kết quả AST vào Supabase, cùng `CARTOGRAPH_S3_CACHE_BUCKET` để đọc ghi cache tarball theo commit SHA.

---

### Bước 1 — Tạo Dead Letter Queue và hàng đợi SQS chính

Tạo Dead Letter Queue (`cartograph-parse-dlq`) trước để có sẵn ARN gắn vào chính sách redrive của hàng đợi chính (`cartograph-parse-queue`).

1. Mở [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) tại `<AWS_REGION>` và nhấn **Create queue**.
2. Tạo DLQ chọn **Type** `Standard`, **Name** `cartograph-parse-dlq`, **Message retention period** `14` ngày, sau đó sao chép **ARN**.

![overview](/images/Cartograph/5-Workshop/sqs-1.png)
![overview](/images/Cartograph/5-Workshop/sqs-2.png)
![overview](/images/Cartograph/5-Workshop/sqs-3.png)

3. Nhấn **Create queue** lần nữa để tạo hàng đợi chính:
   - **Type:** `Standard`
   - **Name:** `cartograph-parse-queue`
   - **Visibility timeout:** `300` giây (`5` phút). Giá trị này phải lớn hơn timeout `240` giây của Lambda để SQS không giao lại message cho worker khác trong lúc worker đầu tiên vẫn đang parse.
   - **Message retention period:** `4` ngày (`345600` giây).
   - **Dead-letter queue:** Bật **Enabled**, trỏ tới `cartograph-parse-dlq` và đặt **Maximum receives** bằng `3`.
4. Tạo hàng đợi và lưu lại **URL** cùng **ARN**.

![overview](/images/Cartograph/5-Workshop/sqs-4.png)
![overview](/images/Cartograph/5-Workshop/sqs-5.png)
![overview](/images/Cartograph/5-Workshop/sqs-6.png)
![overview](/images/Cartograph/5-Workshop/sqs-7.png)

Các lệnh AWS CLI tương ứng:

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

### Bước 2 — Đóng gói Lambda worker bằng esbuild

Thay vì nén nguyên thư mục `node_modules` cồng kềnh, hãy dùng script `scripts/build-lambda.mjs` có sẵn trong repo. Script này tự động resolve path alias `@/*`, loại bỏ marker `server-only` của Next.js và xuất ra một file CommonJS duy nhất (`.lambda-out/index.js`) với hàm `index.handler`:

```bash
pnpm lambda:build
cd .lambda-out
zip -r ../lambda-parse-worker.zip index.js index.js.map
cd ..
```

Kiểm tra nhanh file `.lambda-out/index.js` và `lambda-parse-worker.zip` đã được tạo gọn trong giới hạn tải lên của Lambda:

```bash
ls -lh .lambda-out/index.js lambda-parse-worker.zip
```

---

### Bước 3 — Tạo IAM Execution Role cho Lambda

Worker cần quyền ghi log CloudWatch cơ bản, quyền nhận/xóa message từ `cartograph-parse-queue` và quyền đọc/ghi S3 giới hạn trong nhánh `tarballs/*` của bucket cache.

1. Lưu trust policy vào tệp `lambda-trust-policy.json`:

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

2. Lưu inline policy vào `lambda-worker-policy.json` (giữ các placeholder `<AWS_REGION>`, `<ACCOUNT_ID>`, `<S3_CACHE_BUCKET>` để thay thế bằng `sed`):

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

3. Tạo role `cartograph-lambda-worker-role` và gắn cả hai policy:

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

### Bước 4 — Triển khai Lambda function và gắn trigger SQS

Tạo function `cartograph-parse-worker` chạy `Node.js 20.x` trên kiến trúc `arm64`. Mức RAM `1024` MB giúp bước giải nén archive và parse AST chạy nhanh hơn, còn timeout `240` giây (`4` phút) đảm bảo luôn thấp hơn Visibility Timeout `300` giây của SQS.

1. Trong **AWS Lambda Console → Create function** (chọn Author from scratch), thiết lập:
   - **Function name:** `cartograph-parse-worker`
   - **Runtime:** `Node.js 20.x`
   - **Architecture:** `arm64`
   - **Execution role:** `cartograph-lambda-worker-role`
   - **Handler:** `index.handler`
   - **Memory:** `1024` MB
   - **Timeout:** `240` giây (`4` phút)

![overview](/images/Cartograph/5-Workshop/lambda-1.png)
![overview](/images/Cartograph/5-Workshop/lambda-2.png)
![overview](/images/Cartograph/5-Workshop/lambda-3.png)

Hoặc deploy gói zip bằng AWS CLI:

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

2. Vào **Configuration → Environment variables** và khai báo:
   - `NEXT_PUBLIC_SUPABASE_URL`: URL project Supabase của bạn
   - `SUPABASE_SECRET_KEY`: Service secret key của Supabase
   - `CARTOGRAPH_S3_CACHE_BUCKET`: `<S3_CACHE_BUCKET>` (từ mục `3.1`)
   - *(Tùy chọn)* `GOOGLE_API_KEY`: Bật thêm phân loại vai trò file bằng AI cho các file không khớp rule tất định (`lib/pipeline/run.ts`).

3. Vào **Add trigger → SQS**, chọn `cartograph-parse-queue`, đặt **Batch size** bằng `1` để một repo nặng không chặn repo khác, và bật **Report batch item failures** để `processParseWorkerEvent` trả về `{ batchItemFailures }` chính xác:

```bash
aws lambda create-event-source-mapping \
  --function-name cartograph-parse-worker \
  --event-source-arn "$SQS_QUEUE_ARN" \
  --batch-size 1 \
  --function-response-types ReportBatchItemFailures \
  --region "$AWS_REGION"
```

Lưu lại các giá trị dưới đây:

| Giá trị | Mô tả |
| --- | --- |
| `ANALYSIS_SQS_QUEUE_URL` | `https://sqs.<AWS_REGION>.amazonaws.com/<ACCOUNT_ID>/cartograph-parse-queue` |
| Tên Lambda function | `cartograph-parse-worker` |
| DLQ ARN | `arn:aws:sqs:<AWS_REGION>:<ACCOUNT_ID>:cartograph-parse-dlq` |

Kiểm tra function đã `Active` trên `arm64` và trigger SQS đang `Enabled` với `BatchSize: 1`:

```bash
aws lambda get-function --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "Configuration.{State:State,Runtime:Runtime,Arch:Architectures[0],Timeout:Timeout,Memory:MemorySize}"

aws lambda list-event-source-mappings --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "EventSourceMappings[0].{State:State,BatchSize:BatchSize,ResponseTypes:FunctionResponseTypes}"
```

{{% notice warning %}}
Khi `lambda/parse-worker.ts` gặp payload lỗi hoặc lỗi mạng tạm thời, worker trả về `messageId` thất bại trong `batchItemFailures`. Luôn giữ **Visibility Timeout (300s) > Lambda Timeout (240s)** để SQS không giao lại message khi lượt chạy trước chưa kết thúc.
{{% /notice %}}
