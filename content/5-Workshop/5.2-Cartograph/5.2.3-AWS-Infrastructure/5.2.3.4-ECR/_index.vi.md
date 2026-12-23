---
title: "Amazon ECR và Docker image ARM64"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

`cartograph-agent` được đóng gói từ `cartograph-agent/Dockerfile` theo kiến trúc `linux/arm64` để chạy trên AWS Graviton Fargate. Trước khi dựng ECS service hoặc chạy pipeline GitHub Actions, bạn cần tạo kho chứa ECR riêng tư và đẩy sẵn bản image `:latest` đầu tiên.

---

### Bước 1 — Tạo ECR repository

Mở [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories) tại `<AWS_REGION>` và nhấn **Create repository**. Chọn **Visibility** là **Private**, đặt **Repository name** là `cartograph-agent` cho khớp với `.github/workflows/deploy-agent.yml`, có thể bật thêm **Scan on push**, rồi nhấn **Create**.

![overview](/images/Cartograph/5-Workshop/ecr-1.png)
![overview](/images/Cartograph/5-Workshop/ecr-2.png)

Hoặc tạo qua AWS CLI và xuất luôn URI:

```bash
export ECR_REPO_URI=$(aws ecr create-repository \
  --repository-name cartograph-agent \
  --image-scanning-configuration scanOnPush=true \
  --region "$AWS_REGION" \
  --query "repository.repositoryUri" --output text)

echo "ECR Repository URI: $ECR_REPO_URI"
```

---

### Bước 2 — Build và push image `linux/arm64`

Đăng nhập Docker vào registry ECR trước:

```bash
aws ecr get-login-password --region "$AWS_REGION" | \
  docker login --username AWS --password-stdin "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

Nếu bạn dùng máy `x86_64` (Linux hoặc Windows), hãy tạo một builder Buildx có QEMU để biên dịch chéo `linux/arm64` (máy Mac Apple Silicon chạy thẳng được `linux/arm64`):

```bash
docker buildx create --name cartograph-builder --use 2>/dev/null || docker buildx use cartograph-builder
docker buildx inspect --bootstrap
```

Tiếp theo, build từ thư mục ngữ cảnh `./cartograph-agent` (khớp với `context: ./cartograph-agent` trong `.github/workflows/deploy-agent.yml`) và push tag `:latest`:

```bash
docker buildx build \
  --platform linux/arm64 \
  -t "${ECR_REPO_URI}:latest" \
  --push ./cartograph-agent
```

Trong quá trình build, `cartograph-agent/Dockerfile` chạy `pnpm build && pnpm build:dist && pnpm lint:langgraph-json`, chuyển sang user `agent` không có quyền root ở cổng `2024`, và tự động khởi chạy `node dist/server.js` khi phát hiện biến `DYNAMODB_CHECKPOINTS_TABLE`.

Lưu lại các thông số này cho ECS Task Definition và CI/CD:

| Giá trị | Mô tả |
| --- | --- |
| `ECR_REPOSITORY` | `cartograph-agent` |
| Repository URI | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent` |
| Image tag ban đầu | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent:latest` |

Kiểm tra ECR đã nhận tag `:latest`:

```bash
aws ecr describe-images \
  --repository-name cartograph-agent \
  --region "$AWS_REGION" \
  --query "imageDetails[0].{Tags:imageTags,PushedAt:imagePushedAt,SizeBytes:imageSizeInBytes}"
```
