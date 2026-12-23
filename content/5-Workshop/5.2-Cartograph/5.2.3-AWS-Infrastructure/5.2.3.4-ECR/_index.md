---
title: "Amazon ECR and ARM64 container image"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

`cartograph-agent` ships as a `linux/arm64` Docker image built from `cartograph-agent/Dockerfile` so it runs on AWS Graviton Fargate capacity. Before creating the ECS service or letting GitHub Actions push updates, you need a private ECR repository and an initial `:latest` image in place.

---

### Step 1 — Create the ECR repository

Open the [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories) in `<AWS_REGION>` and click **Create repository**. Set **Visibility** to **Private**, name the repository `cartograph-agent` to match `.github/workflows/deploy-agent.yml`, optionally enable **Scan on push**, and click **Create**.

![overview](/images/Cartograph/5-Workshop/ecr-1.png)
![overview](/images/Cartograph/5-Workshop/ecr-2.png)

Or create the repository via AWS CLI and save its URI:

```bash
export ECR_REPO_URI=$(aws ecr create-repository \
  --repository-name cartograph-agent \
  --image-scanning-configuration scanOnPush=true \
  --region "$AWS_REGION" \
  --query "repository.repositoryUri" --output text)

echo "ECR Repository URI: $ECR_REPO_URI"
```

---

### Step 2 — Build and push the `linux/arm64` image

First authenticate your local Docker client with the ECR registry:

```bash
aws ecr get-login-password --region "$AWS_REGION" | \
  docker login --username AWS --password-stdin "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

If you are on an `x86_64` Linux or Windows machine, bootstrap a Buildx builder backed by QEMU so Docker can cross-compile `linux/arm64` (Apple Silicon Macs handle `linux/arm64` natively):

```bash
docker buildx create --name cartograph-builder --use 2>/dev/null || docker buildx use cartograph-builder
docker buildx inspect --bootstrap
```

Next, build from `./cartograph-agent` (matching `context: ./cartograph-agent` in `.github/workflows/deploy-agent.yml`) and push `:latest`:

```bash
docker buildx build \
  --platform linux/arm64 \
  -t "${ECR_REPO_URI}:latest" \
  --push ./cartograph-agent
```

Under the hood, `cartograph-agent/Dockerfile` runs `pnpm build && pnpm build:dist && pnpm lint:langgraph-json`, switches to a non-root `agent` user on port `2024`, and boots `node dist/server.js` automatically whenever `DYNAMODB_CHECKPOINTS_TABLE` is defined.

Keep these identifiers for the ECS Task Definition and CI/CD setup:

| Value | Description |
| --- | --- |
| `ECR_REPOSITORY` | `cartograph-agent` |
| Repository URI | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent` |
| Initial image tag | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent:latest` |

Verify that ECR lists the pushed `:latest` image:

```bash
aws ecr describe-images \
  --repository-name cartograph-agent \
  --region "$AWS_REGION" \
  --query "imageDetails[0].{Tags:imageTags,PushedAt:imagePushedAt,SizeBytes:imageSizeInBytes}"
```
