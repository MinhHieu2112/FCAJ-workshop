---
title: "Amazon ECR và Docker image ARM64"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

Dịch vụ LangGraph agent (`cartograph-agent`) được đóng gói qua `cartograph-agent/Dockerfile` theo kiến trúc `linux/arm64` (AWS Graviton). Trước khi tạo ECS Fargate service hoặc chạy GitHub Actions CI/CD, bạn cần tạo kho chứa Amazon ECR và đẩy image khởi tạo lên trước.

---

### Bước 1 — Tạo ECR repository

**Mục tiêu**

Tạo ECR repository riêng tư mang tên `cartograph-agent` khớp với `.github/workflows/deploy-agent.yml`.

**Hướng dẫn**

1. Truy cập [Amazon ECR Console](https://console.aws.amazon.com/ecr/repositories) tại `<AWS_REGION>`.
2. Nhấn **Create repository**.
3. Cấu hình kho chứa:
   - **Visibility:** `Private`
   - **Repository name:** `cartograph-agent`
   - **Image scan settings:** Bật **Scan on push** (tùy chọn quét lỗ hổng khi đẩy image).
4. Nhấn **Create**.

![overview](/images/Cartograph/5-Workshop/ecr-1.png)
![overview](/images/Cartograph/5-Workshop/ecr-2.png)

Hoặc qua AWS CLI:

```bash
export ECR_REPO_URI=$(aws ecr create-repository \
  --repository-name cartograph-agent \
  --image-scanning-configuration scanOnPush=true \
  --region "$AWS_REGION" \
  --query "repository.repositoryUri" --output text)

echo "ECR Repository URI: $ECR_REPO_URI"
```

---

### Bước 2 — Build và push Docker image `linux/arm64`

**Mục tiêu**

Đăng nhập Docker vào Amazon ECR, build `cartograph-agent/Dockerfile` theo nền tảng `linux/arm64` và đẩy tag `:latest`.

**Hướng dẫn**

1. Xác thực Docker với Amazon ECR:

```bash
aws ecr get-login-password --region "$AWS_REGION" | \
  docker login --username AWS --password-stdin "${ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
```

2. Đảm bảo trình builder Buildx đa nền tảng đã sẵn sàng (nếu dùng Linux/Windows `x86_64`, cần cài/bật QEMU; máy Mac Apple Silicon hỗ trợ `linux/arm64` trực tiếp):

```bash
docker buildx create --name cartograph-builder --use 2>/dev/null || docker buildx use cartograph-builder
docker buildx inspect --bootstrap
```

3. Build và push từ thư mục ngữ cảnh `cartograph-agent/` (khớp với `context: ./cartograph-agent` trong `.github/workflows/deploy-agent.yml`):

```bash
docker buildx build \
  --platform linux/arm64 \
  -t "${ECR_REPO_URI}:latest" \
  --push ./cartograph-agent
```

*Kiểm tra Dockerfile:* `cartograph-agent/Dockerfile` biên dịch TypeScript qua `pnpm build && pnpm build:dist && pnpm lint:langgraph-json`, chạy dưới user không phải root `agent` tại cổng `2024` và tự động chạy `node dist/server.js` khi biến `DYNAMODB_CHECKPOINTS_TABLE` được thiết lập.

**Lưu các giá trị này**

| Giá trị | Mô tả |
| --- | --- |
| `ECR_REPOSITORY` | `cartograph-agent` |
| Repository URI | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent` |
| Image tag ban đầu | `<ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com/cartograph-agent:latest` |

**Kiểm tra**

```bash
aws ecr describe-images \
  --repository-name cartograph-agent \
  --region "$AWS_REGION" \
  --query "imageDetails[0].{Tags:imageTags,PushedAt:imagePushedAt,SizeMB:imageSizeInBytes}"
```

Kết quả mong đợi: Hiển thị tag `latest` đã có trên ECR.
