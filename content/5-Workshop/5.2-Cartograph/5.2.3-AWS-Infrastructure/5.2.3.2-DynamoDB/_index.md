---
title: "Amazon DynamoDB checkpoints table"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

Once `cartograph-agent` scales beyond a single ECS Fargate container behind an ALB, keeping conversation history in process memory breaks follow-up questions the moment a request lands on a different task. `DynamoDBCheckpointSaver` (`cartograph-agent/src/agent/dynamodb-checkpointer.ts`) solves this by persisting LangGraph thread checkpoints and pending writes in Amazon DynamoDB.

---

### Step 1 — Create the checkpoints table

Open the [Amazon DynamoDB Console](https://console.aws.amazon.com/dynamodbv2/home) in `<AWS_REGION>` and go to **Tables → Create table**.

![overview](/images/Cartograph/5-Workshop/dynamo-1.png)

1. Match the exact table name and key schema hardcoded in `cartograph-agent/src/agent/dynamodb-checkpointer.ts`:
   - **Table name:** `cartograph-checkpoints`
   - **Partition key:** `thread_id` (Type: `String`)
   - **Sort key:** `checkpoint_id` (Type: `String`)

![overview](/images/Cartograph/5-Workshop/dynamo-2.png)

2. Under **Table settings**, pick **Customize settings**, set **Capacity mode** to **On-demand** so you pay per request instead of fixed provisioned capacity, and keep **Owned by Amazon DynamoDB** for encryption at rest.

![overview](/images/Cartograph/5-Workshop/dynamo-3.png)
![overview](/images/Cartograph/5-Workshop/dynamo-4.png)

3. Click **Create table** and wait for its status to change to **Active**.

![overview](/images/Cartograph/5-Workshop/dynamo-5.png)

You can also create the table from the CLI:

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

### Step 2 — Turn on Time to Live (TTL)

`DynamoDBCheckpointSaver` stamps every checkpoint item with an expiration timestamp (`ttl` in Unix epoch seconds, defaulting to 30 days via `DYNAMODB_CHECKPOINT_TTL_DAYS`). Turning on DynamoDB TTL lets AWS expire stale agent threads automatically at no write cost.

1. Open `cartograph-checkpoints` in the DynamoDB Console.
2. Under **Additional settings**, locate **Time to Live (TTL)** and click **Turn on**.
3. Set **TTL attribute name** to `ttl` and confirm **Turn on TTL**.

Or enable it via AWS CLI:

```bash
aws dynamodb update-time-to-live \
  --table-name "$DDB_TABLE_NAME" \
  --time-to-live-specification "Enabled=true,AttributeName=ttl" \
  --region "$AWS_REGION"
```

Save the table name and ARN for the ECS Task Role policy and Task Definition:

| Value | Description |
| --- | --- |
| `DYNAMODB_CHECKPOINTS_TABLE` | `cartograph-checkpoints` |
| Table ARN | `arn:aws:dynamodb:<AWS_REGION>:<ACCOUNT_ID>:table/cartograph-checkpoints` |

Verify that the table is `ACTIVE`, uses `PAY_PER_REQUEST`, and defines `thread_id` (`HASH`) and `checkpoint_id` (`RANGE`):

```bash
aws dynamodb describe-table \
  --table-name "$DDB_TABLE_NAME" \
  --region "$AWS_REGION" \
  --query "Table.{Name:TableName,Status:TableStatus,KeySchema:KeySchema,Billing:BillingModeSummary.BillingMode}"
```

{{% notice tip %}}
`DynamoDBCheckpointSaver` formats sort keys as `c#<checkpoint_ns>#<checkpoint_id>` for checkpoints and `w#<checkpoint_ns>#<checkpoint_id>#<task_id>#<padded_idx>` for pending writes. Key names are case-sensitive—using `threadId` instead of `thread_id` causes `PutCheckpoint` and `Query` requests to fail with `ValidationException`.
{{% /notice %}}
