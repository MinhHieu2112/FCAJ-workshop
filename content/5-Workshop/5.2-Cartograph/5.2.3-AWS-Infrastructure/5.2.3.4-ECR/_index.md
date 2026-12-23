---
title: "Amazon ECR and ARM64 container image"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

The LangGraph agent service (`cartograph-agent`) is packaged via `cartograph-agent/Dockerfile` targeting `linux/arm64` (AWS Graviton). Before creating an ECS Fargate service or enabling GitHub Actions CI/CD, create an Amazon ECR repository and push the initial image.

---

### Step 1 — Create the ECR repository

**Objective**

Create a private Amazon ECR repository named `cartograph-agent` matching `.github/workflows/deploy-agent.yml`.

**Instructions**

1. Open the [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories) in `<AWS_REGION>`.
2. Click **Create repository**.
3. Configure repository settings:
   - **Visibility:** `Private`
   - **Repository name:** `cartograph-agent`
   - **Image scan settings:** Enable **Scan on push** (optional vulnerability scanning on image push).
4. Click **Create**.

![overview](/images/Cartograph/5-Workshop/ecr-1.png)
![overview](/images/Cartograph/5-Workshop/ecr-2.png)

Or via AWS CLI:

```bash
export ECR_REPO_URI=$(aws ecr create-repository \
  --repository-name cartograph-agent \
  --image-scanning-configuration scanOnPush=true \
  --region "$AWS_REGION" \
  --query "repository.repositoryUri" --output text)

echo "ECR Repository URI: $ECR_REPO_URI"
```

---

### Step 2 — Build and push the `linux/arm64` Docker image

**Objective**

Authenticate Docker with Amazon ECR, build `cartograph-agent/Dockerfile` for `linux/arm64`, and push the `:latest` tag.

**Instructions**

1. Authenticate Docker against ECR:

```bash
aws ecr get-login-password --region "$AWS_REGION" | \
  docker login --username AWS --password-stdin "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

2. Ensure a multi-platform Buildx builder is active (if running on `x86_64`/Linux or Windows, install/enable QEMU; Apple Silicon Macs support `linux/arm64` natively):

```bash
docker buildx create --name cartograph-builder --use 2>/dev/null || docker buildx use cartograph-builder
docker buildx inspect --bootstrap
```

3. Build and push from the `cartograph-agent/` context directory (matching `context: ./cartograph-agent` in `.github/workflows/deploy-agent.yml`):

```bash
docker buildx build \
  --platform linux/arm64 \
  -t "${ECR_REPO_URI}:latest" \
  --push ./cartograph-agent
```

*Dockerfile check:* `cartograph-agent/Dockerfile` compiles TypeScript via `pnpm build && pnpm build:dist && pnpm lint:langgraph-json`, runs as non-root user `agent` on port `2024`, and switches to `node dist/server.js` automatically when `DYNAMODB_CHECKPOINTS_TABLE` is set.

**Save these values**

| Value | Description |
| --- | --- |
| `ECR_REPOSITORY` | `cartograph-agent` |
| Repository URI | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent` |
| Initial image tag | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent:latest` |

**Verification**

```bash
aws ecr describe-images \
  --repository-name cartograph-agent \
  --region "$AWS_REGION" \
  --query "imageDetails[0].{Tags:imageTags,PushedAt:imagePushedAt,SizeMB:imageSizeInBytes}"
```

Expected result: Shows the pushed `latest` tag in ECR.
