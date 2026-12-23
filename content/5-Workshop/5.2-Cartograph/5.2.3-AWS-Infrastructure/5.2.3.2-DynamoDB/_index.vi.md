---
title: "Amazon DynamoDB lưu checkpoints"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Khi `cartograph-agent` chạy trên nhiều task ECS Fargate phía sau Application Load Balancer, giữ lịch sử chat trong RAM của container sẽ làm đứt mạch hội thoại ngay khi ALB điều hướng câu hỏi tiếp theo sang task khác. `DynamoDBCheckpointSaver` (`cartograph-agent/src/agent/dynamodb-checkpointer.ts`) giải quyết việc này bằng cách ghi checkpoint và pending writes của LangGraph xuống Amazon DynamoDB.

---

### Bước 1 — Tạo bảng checkpoints

Mở [Amazon DynamoDB Console](https://console.aws.amazon.com/dynamodbv2/home) tại `<AWS_REGION>` và chọn **Tables → Create table**.

![overview](/images/Cartograph/5-Workshop/dynamo-1.png)

1. Nhập đúng tên bảng và khóa chính mà `cartograph-agent/src/agent/dynamodb-checkpointer.ts` đang sử dụng:
   - **Table name:** `cartograph-checkpoints`
   - **Partition key:** `thread_id` (kiểu `String`)
   - **Sort key:** `checkpoint_id` (kiểu `String`)

![overview](/images/Cartograph/5-Workshop/dynamo-2.png)

2. Tại **Table settings**, chọn **Customize settings**, chuyển **Capacity mode** sang **On-demand** để chỉ trả phí theo lượt đọc ghi thực tế khi lab, và giữ mã hóa mặc định **Owned by Amazon DynamoDB**.

![overview](/images/Cartograph/5-Workshop/dynamo-3.png)
![overview](/images/Cartograph/5-Workshop/dynamo-4.png)

3. Nhấn **Create table** và đợi trạng thái chuyển sang **Active**.

![overview](/images/Cartograph/5-Workshop/dynamo-5.png)

Lệnh CLI tương ứng:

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

Mỗi bản ghi do `DynamoDBCheckpointSaver` ghi xuống đều kèm trường thời gian hết hạn `ttl` (tính theo Unix epoch seconds, mặc định 30 ngày qua biến `DYNAMODB_CHECKPOINT_TTL_DAYS`). Bật DynamoDB TTL giúp AWS tự động dọn các thread cũ mà không tốn thêm chi phí ghi xóa.

1. Mở bảng `cartograph-checkpoints` trong DynamoDB Console.
2. Vào tab **Additional settings**, tìm mục **Time to Live (TTL)** và nhấn **Turn on**.
3. Điền **TTL attribute name** là `ttl` và xác nhận **Turn on TTL**.

Hoặc bật qua AWS CLI:

```bash
aws dynamodb update-time-to-live \
  --table-name "$DDB_TABLE_NAME" \
  --time-to-live-specification "Enabled=true,AttributeName=ttl" \
  --region "$AWS_REGION"
```

Lưu lại tên bảng và ARN cho bước cấu hình Task Role và Task Definition:

| Giá trị | Mô tả |
| --- | --- |
| `DYNAMODB_CHECKPOINTS_TABLE` | `cartograph-checkpoints` |
| Table ARN | `arn:aws:dynamodb:<AWS_REGION>:<ACCOUNT_ID>:table/cartograph-checkpoints` |

Kiểm tra nhanh trạng thái `ACTIVE`, billing `PAY_PER_REQUEST` và đúng khóa `thread_id` (`HASH`) + `checkpoint_id` (`RANGE`):

```bash
aws dynamodb describe-table \
  --table-name "$DDB_TABLE_NAME" \
  --region "$AWS_REGION" \
  --query "Table.{Name:TableName,Status:TableStatus,KeySchema:KeySchema,Billing:BillingModeSummary.BillingMode}"
```

{{% notice tip %}}
`DynamoDBCheckpointSaver` đặt khóa phụ theo mẫu `c#<checkpoint_ns>#<checkpoint_id>` cho checkpoint và `w#<checkpoint_ns>#<checkpoint_id>#<task_id>#<padded_idx>` cho pending writes. Tên khóa phân biệt hoa thường—nếu đặt nhầm `threadId` thay vì `thread_id`, mọi lệnh `PutCheckpoint` và `Query` sẽ lỗi `ValidationException`.
{{% /notice %}}
