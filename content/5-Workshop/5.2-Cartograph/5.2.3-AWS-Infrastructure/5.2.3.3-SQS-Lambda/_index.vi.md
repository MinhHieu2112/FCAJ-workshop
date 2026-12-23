---
title: "Amazon SQS và AWS Lambda worker"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

Do quá trình clone, giải nén và phân tích AST các repository lớn có thể vượt quá giới hạn thời gian request của Next.js (`MAX_RUN_DURATION_MS = 4 * 60 * 1000` trong `lib/pipeline/run.ts`), Cartograph tách tác vụ chạy phân tích qua **Amazon SQS** (`lib/pipeline/dispatch.ts`) tới **AWS Lambda** worker (`lambda/parse-worker.ts`).

Worker đọc biến `NEXT_PUBLIC_SUPABASE_URL` và `SUPABASE_SECRET_KEY` để cập nhật tiến độ và ghi kết quả `files`, `edges`, `routes`, `coverage` vào Supabase, đồng thời đọc/ghi cache tarball trên `CARTOGRAPH_S3_CACHE_BUCKET` nếu được cấu hình.

---

### Bước 1 — Tạo Dead Letter Queue (DLQ) và hàng đợi SQS chính

**Mục tiêu**

Tạo Dead Letter Queue để giữ lại các job phân tích lỗi nhiều lần và hàng đợi chính (`cartograph-parse-queue`) có thời gian visibility timeout cùng redrive policy hợp lý.

**Hướng dẫn**

1. Truy cập [Amazon SQS Console](https://console.aws.amazon.com/sqs/v2/home) tại `<AWS_REGION>`.
2. Nhấn **Create queue** để tạo DLQ trước:
   - **Type:** `Standard`
   - **Name:** `cartograph-parse-dlq`
   - **Message retention period:** `14` ngày
   - Nhấn **Create queue** và lưu lại **ARN**.

![overview](/images/Cartograph/5-Workshop/sqs-1.png)
![overview](/images/Cartograph/5-Workshop/sqs-2.png)
![overview](/images/Cartograph/5-Workshop/sqs-3.png)

3. Nhấn **Create queue** tiếp cho hàng đợi chính:
   - **Type:** `Standard`
   - **Name:** `cartograph-parse-queue`
   - **Visibility timeout:** `5` phút (`300` giây — phải lớn hơn timeout của Lambda để tránh worker thứ hai nhận trùng job đang xử lý).
   - **Message retention period:** `4` ngày (`345600` giây).
   - Tại **Dead-letter queue**, chọn **Enabled**, trỏ về `cartograph-parse-dlq` và đặt **Maximum receives** bằng `3`.
4. Nhấn **Create queue** và lưu **URL** cùng **ARN** của hàng đợi chính.

![overview](/images/Cartograph/5-Workshop/sqs-4.png)
![overview](/images/Cartograph/5-Workshop/sqs-5.png)
![overview](/images/Cartograph/5-Workshop/sqs-6.png)
![overview](/images/Cartograph/5-Workshop/sqs-7.png)

Hoặc tạo bằng AWS CLI:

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

### Bước 2 — Đóng gói mã nguồn Lambda worker

**Mục tiêu**

Bundle `lambda/parse-worker.ts` thành gói CommonJS độc lập (`.lambda-out/index.js`) bằng script `esbuild` của dự án (`scripts/build-lambda.mjs`).

**Hướng dẫn**

Chạy từ thư mục gốc của repository Cartograph:

```bash
pnpm lambda:build
cd .lambda-out
zip -r ../lambda-parse-worker.zip index.js index.js.map
cd ..
```

*Lý do phải bundle:* `scripts/build-lambda.mjs` tự phân giải các đường dẫn alias `@/*`, loại bỏ module chỉ thị `server-only` của Next.js và đóng gói `typescript`, `parser/`, `lib/pipeline/run.ts` thành một entrypoint CommonJS duy nhất cho `node20` (`index.handler`).

**Kiểm tra**

```bash
ls -lh .lambda-out/index.js lambda-parse-worker.zip
```

Kết quả mong đợi: Tệp `.lambda-out/index.js` và `lambda-parse-worker.zip` được tạo thành công với dung lượng nhỏ gọn dưới giới hạn upload trực tiếp của Lambda.

---

### Bước 3 — Tạo IAM Execution Role cho Lambda

**Mục tiêu**

Tạo IAM role cho `cartograph-parse-worker` với quyền ghi CloudWatch Logs, đọc/xóa message từ SQS và đọc/ghi cache tarball trên S3 theo nguyên tắc tối thiểu quyền hạn.

**Hướng dẫn**

1. Tạo tệp trust policy `lambda-trust-policy.json`:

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

2. Tạo inline policy `lambda-worker-policy.json` (thay `<AWS_REGION>`, `<ACCOUNT_ID>` và `<S3_CACHE_BUCKET>`):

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

3. Tạo role bằng AWS CLI (hoặc **IAM Console → Roles → Create role**):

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

### Bước 4 — Triển khai Lambda function và gắn SQS trigger

**Mục tiêu**

Tạo hàm `cartograph-parse-worker` trên `Node.js 20.x` (`arm64`), cấu hình biến môi trường và kết nối `cartograph-parse-queue` với chế độ **Report batch item failures**.

**Hướng dẫn**

1. Tạo Lambda function trên **AWS Lambda Console → Create function**
   - **Function name:** `cartograph-parse-worker`
   - **Runtime:** `Node.js 20.x`
   - **Architecture:** `arm64`
   - **Execution role:** `cartograph-lambda-worker-role`
   - **Handler:** `index.handler`
   - **Memory:** `1024` MB (khuyến nghị cho bước giải nén và phân tích AST)
   - **Timeout:** `4` phút (`240` giây — nhỏ hơn Visibility Timeout `300` giây của SQS)

![overview](/images/Cartograph/5-Workshop/lambda-1.png)
![overview](/images/Cartograph/5-Workshop/lambda-2.png)
![overview](/images/Cartograph/5-Workshop/lambda-3.png)

hoặc AWS CLI:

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

2. Cấu hình biến môi trường cho `cartograph-parse-worker` (**Configuration → Environment variables**):
   - `NEXT_PUBLIC_SUPABASE_URL`: URL project Supabase
   - `SUPABASE_SECRET_KEY`: Service secret key của Supabase
   - `CARTOGRAPH_S3_CACHE_BUCKET`: `<S3_CACHE_BUCKET>` (từ mục `3.1`)
   - *(Tùy chọn)* `GOOGLE_API_KEY`: Điền nếu muốn worker tự động phân loại vai trò bằng AI cho các file chưa khớp quy ước framework (`lib/pipeline/run.ts`).

3. Tạo SQS Event Source Mapping (**Add trigger → SQS** hoặc CLI):
   - **SQS queue:** `cartograph-parse-queue`
   - **Batch size:** `1` (khớp với thiết kế `lambda/parse-worker.ts` để một repo lớn không làm chậm các job khác)
   - **Report batch item failures:** **Bật** (`--function-response-types ReportBatchItemFailures`, vì `processParseWorkerEvent` trả về `{ batchItemFailures }`)

```bash
aws lambda create-event-source-mapping \
  --function-name cartograph-parse-worker \
  --event-source-arn "$SQS_QUEUE_ARN" \
  --batch-size 1 \
  --function-response-types ReportBatchItemFailures \
  --region "$AWS_REGION"
```

**Lưu các giá trị này**

| Giá trị | Mô tả |
| --- | --- |
| `ANALYSIS_SQS_QUEUE_URL` | `https://sqs.<AWS_REGION>.amazonaws.com/<ACCOUNT_ID>/cartograph-parse-queue` |
| Tên hàm Lambda | `cartograph-parse-worker` |
| DLQ ARN | `arn:aws:sqs:<AWS_REGION>:<ACCOUNT_ID>:cartograph-parse-dlq` |

**Kiểm tra**

```bash
aws lambda get-function --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "Configuration.{State:State,Runtime:Runtime,Arch:Architectures[0],Timeout:Timeout,Memory:MemorySize}"

aws lambda list-event-source-mappings --function-name cartograph-parse-worker --region "$AWS_REGION" \
  --query "EventSourceMappings[0].{State:State,BatchSize:BatchSize,ResponseTypes:FunctionResponseTypes}"
```

Kết quả mong đợi: Lambda có `State: Active`, `Arch: arm64`, và Event Source Mapping có `State: Enabled`, `BatchSize: 1`, `FunctionResponseTypes: ["ReportBatchItemFailures"]`.

**Xử lý sự cố**

{{% notice warning %}}
Khi `lambda/parse-worker.ts` gặp payload lỗi hoặc lỗi tạm thời, worker trả `messageId` đó trong `batchItemFailures`. Luôn đảm bảo **Visibility Timeout (300s) > Lambda Timeout (240s)** để SQS không giao lại message khi lần chạy đầu chưa kết thúc.
{{% /notice %}}
