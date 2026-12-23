---
title: "Amazon DynamoDB checkpoints table"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

When `cartograph-agent` runs across multiple ECS Fargate tasks behind an Application Load Balancer, storing conversation memory inside container RAM breaks follow-up questions whenever the ALB routes the next turn to another container. `DynamoDBCheckpointSaver` (`cartograph-agent/src/agent/dynamodb-checkpointer.ts`) persists LangGraph thread checkpoints and pending writes in Amazon DynamoDB.

---

### Step 1 — Create the checkpoints table

**Objective**

Provision the DynamoDB table matching the exact Partition Key and Sort Key expected by `DynamoDBCheckpointSaver`.

**Instructions**

1. Open the [Amazon DynamoDB Console](https://console.aws.amazon.com/dynamodbv2/home) in `<AWS_REGION>`.
2. Choose **Tables → Create table**.

![overview](/images/Cartograph/5-Workshop/dynamo-1.png)

3. Configure table keys matching `cartograph-agent/src/agent/dynamodb-checkpointer.ts`:
   - **Table name:** `cartograph-checkpoints`
   - **Partition key:** `thread_id` (Type: `String`)
   - **Sort key:** `checkpoint_id` (Type: `String`)

![overview](/images/Cartograph/5-Workshop/dynamo-2.png)

4. Under **Table settings**, select **Customize settings**:
   - **Capacity mode:** `On-demand` (avoids fixed provisioned capacity charges during workshop testing).
   - **Encryption at rest:** Keep **Owned by Amazon DynamoDB** (default encryption).

![overview](/images/Cartograph/5-Workshop/dynamo-3.png)
![overview](/images/Cartograph/5-Workshop/dynamo-4.png)

5. Click **Create table** and wait until status becomes **Active**.

![overview](/images/Cartograph/5-Workshop/dynamo-5.png)

Or create the table via AWS CLI:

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

### Step 2 — Enable Time to Live (TTL)

**Objective**

Configure DynamoDB TTL so expired conversation checkpoints are purged automatically without extra charges.

**Instructions**

1. Open `cartograph-checkpoints` in the DynamoDB Console.
2. Go to the **Additional settings** tab and find **Time to Live (TTL)**.
3. Click **Turn on**.
4. Enter **TTL attribute name:** `ttl` (matching `DynamoDBCheckpointSaver`, which writes Unix epoch seconds defaulting to 30 days via `DYNAMODB_CHECKPOINT_TTL_DAYS`).
5. Click **Turn on TTL**.

Or via AWS CLI:

```bash
aws dynamodb update-time-to-live \
  --table-name "$DDB_TABLE_NAME" \
  --time-to-live-specification "Enabled=true,AttributeName=ttl" \
  --region "$AWS_REGION"
```

**Save these values**

| Value | Description |
| --- | --- |
| `DYNAMODB_CHECKPOINTS_TABLE` | `cartograph-checkpoints` |
| Table ARN | `arn:aws:dynamodb:<AWS_REGION>:<ACCOUNT_ID>:table/cartograph-checkpoints` |

**Verification**

```bash
aws dynamodb describe-table \
  --table-name "$DDB_TABLE_NAME" \
  --region "$AWS_REGION" \
  --query "Table.{Name:TableName,Status:TableStatus,KeySchema:KeySchema,Billing:BillingModeSummary.BillingMode}"
```

Expected result: `TableStatus` is `ACTIVE`, `KeySchema` shows `thread_id` (`HASH`) and `checkpoint_id` (`RANGE`), and `Billing` is `PAY_PER_REQUEST`.

**Troubleshooting**

{{% notice tip %}}
`DynamoDBCheckpointSaver` stores checkpoints under `c#<checkpoint_ns>#<checkpoint_id>` and pending writes under `w#<checkpoint_ns>#<checkpoint_id>#<task_id>#<padded_idx>`. If the key names differ even by casing (for example `threadId` instead of `thread_id`), every `PutCheckpoint` and `Query` call from the agent will fail with `ValidationException`.
{{% /notice %}}
