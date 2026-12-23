---
title: "Amazon DynamoDB lưu checkpoints"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Khi `cartograph-agent` chạy trên nhiều task ECS Fargate phía sau Application Load Balancer, việc giữ lịch sử hội thoại trong RAM của container sẽ làm mất ngữ cảnh ở câu hỏi tiếp theo nếu ALB điều hướng request sang container khác. `DynamoDBCheckpointSaver` (`cartograph-agent/src/agent/dynamodb-checkpointer.ts`) giải quyết bài toán này bằng cách lưu checkpoint và pending writes của LangGraph vào Amazon DynamoDB.

---

### Bước 1 — Tạo bảng DynamoDB checkpoints

**Mục tiêu**

Khởi tạo bảng DynamoDB có đúng tên Partition Key và Sort Key như định nghĩa trong `DynamoDBCheckpointSaver`.

**Hướng dẫn**

1. Truy cập [Amazon DynamoDB Console](https://console.aws.amazon.com/dynamodbv2/home) tại `<AWS_REGION>`.
2. Chọn **Tables → Create table**.

![overview](/images/Cartograph/5-Workshop/dynamo-1.png)

3. Điền thông tin khóa khớp với `cartograph-agent/src/agent/dynamodb-checkpointer.ts`:
   - **Table name:** `cartograph-checkpoints`
   - **Partition key:** `thread_id` (Kiểu: `String`)
   - **Sort key:** `checkpoint_id` (Kiểu: `String`)

![overview](/images/Cartograph/5-Workshop/dynamo-2.png)

4. Tại **Table settings**, chọn **Customize settings**:
   - **Capacity mode:** `On-demand` (tránh phí cố định theo WCU/RCU khi thực hành).
   - **Encryption at rest:** Giữ mặc định **Owned by Amazon DynamoDB**.

![overview](/images/Cartograph/5-Workshop/dynamo-3.png)
![overview](/images/Cartograph/5-Workshop/dynamo-4.png)

5. Nhấn **Create table** và đợi trạng thái chuyển sang **Active**.

![overview](/images/Cartograph/5-Workshop/dynamo-5.png)

Hoặc tạo qua AWS CLI:

```bash
export DDB_TABLE_NAME="cartograph-checkpoints"

aws dynamodb create-table \
  --table-name "$DDB_TABLE_NAME" \
  --attribute-definitions \
    AttributeName=thread_id,AttributeType=S \
    AttributeName=checkpoint_id,AttributeType=S \
  --key-schema \
    AttributeName=thread_id,KeyType=HASH \
    AttributeName=checkpoint_id,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --region "$AWS_REGION"
```

---

### Bước 2 — Bật Time to Live (TTL)

**Mục tiêu**

Cấu hình thuộc tính TTL để DynamoDB tự động dọn các checkpoint hội thoại hết hạn mà không phát sinh thêm chi phí.

**Hướng dẫn**

1. Mở bảng `cartograph-checkpoints` trên DynamoDB Console.
2. Chuyển sang tab **Additional settings** và tìm mục **Time to Live (TTL)**.
3. Nhấn **Turn on**.
4. Nhập **TTL attribute name:** `ttl` (khớp với `DynamoDBCheckpointSaver`, ghi Unix epoch seconds mặc định 30 ngày qua biến `DYNAMODB_CHECKPOINT_TTL_DAYS`).
5. Nhấn **Turn on TTL**.

Hoặc qua AWS CLI:

```bash
aws dynamodb update-time-to-live \
  --table-name "$DDB_TABLE_NAME" \
  --time-to-live-specification "Enabled=true,AttributeName=ttl" \
  --region "$AWS_REGION"
```

**Lưu các giá trị này**

| Giá trị | Mô tả |
| --- | --- |
| `DYNAMODB_CHECKPOINTS_TABLE` | `cartograph-checkpoints` |
| Table ARN | `arn:aws:dynamodb:<AWS_REGION>:<ACCOUNT_ID>:table/cartograph-checkpoints` |

**Kiểm tra**

```bash
aws dynamodb describe-table \
  --table-name "$DDB_TABLE_NAME" \
  --region "$AWS_REGION" \
  --query "Table.{Name:TableName,Status:TableStatus,KeySchema:KeySchema,Billing:BillingModeSummary.BillingMode}"
```

Kết quả mong đợi: `TableStatus` là `ACTIVE`, `KeySchema` gồm `thread_id` (`HASH`) và `checkpoint_id` (`RANGE`), `Billing` là `PAY_PER_REQUEST`.

**Xử lý sự cố**

{{% notice tip %}}
`DynamoDBCheckpointSaver` lưu bản ghi checkpoint theo khóa `c#<checkpoint_ns>#<checkpoint_id>` và pending writes theo `w#<checkpoint_ns>#<checkpoint_id>#<task_id>#<padded_idx>`. Nếu đặt sai tên khóa dù chỉ sai chữ hoa/thường (ví dụ `threadId` thay vì `thread_id`), mọi lệnh `PutCheckpoint` và `Query` của agent sẽ gặp lỗi `ValidationException`.
{{% /notice %}}
