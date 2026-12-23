---
title: "Triển khai Agent và CI/CD"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

Cartograph tự động hóa quá trình build container và triển khai `cartograph-agent` lên ECS Fargate qua tệp `.github/workflows/deploy-agent.yml`. Mỗi lần push lên nhánh `main` có thay đổi trong `cartograph-agent/**` hoặc chính tệp workflow (hay kích hoạt thủ công bằng `workflow_dispatch`), GitHub Actions sẽ cross-build image ARM64, đẩy lên Amazon ECR và cập nhật service ECS.

---

### Bước 1 — Kiểm tra cấu hình workflow CI/CD

**Mục tiêu**

Đối chiếu từng biến môi trường, tên tài nguyên AWS và lệnh triển khai trong `.github/workflows/deploy-agent.yml`.

**Hướng dẫn**

Kiểm tra nội dung tệp workflow trong repository của bạn:

```yaml
name: Build & Deploy Cartograph Agent (ECR + ECS)

on:
  push:
    branches:
      - main
    paths:
      - "cartograph-agent/**"
      - ".github/workflows/deploy-agent.yml"
  workflow_dispatch:

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: cartograph-agent
  ECS_CLUSTER: cartograph-cluster
  ECS_SERVICE: cartograph-agent-fargate
```

Job trên `ubuntu-latest` thực hiện 7 bước:

1. **Checkout code:** `actions/checkout@v4`.
2. **Configure AWS credentials:** `aws-actions/configure-aws-credentials@v4` đọc `secrets.AWS_ACCESS_KEY_ID` và `secrets.AWS_SECRET_ACCESS_KEY`.
3. **Login to Amazon ECR:** `aws-actions/amazon-ecr-login@v2`.
4. **Set up QEMU:** `docker/setup-qemu-action@v3` để giả lập kiến trúc ARM64 trên `ubuntu-latest`.
5. **Set up Docker Buildx:** `docker/setup-buildx-action@v3`.
6. **Build and push ARM64 image to ECR:** `docker/build-push-action@v6` (`context: ./cartograph-agent`, `platforms: linux/arm64`, đẩy tag `:latest` và `:${{ github.sha }}` dùng cache `type=gha`).
7. **Force new deployment on ECS Fargate:** Chạy `aws ecs update-service --cluster "$ECS_CLUSTER" --service "$ECS_SERVICE" --force-new-deployment --region "$AWS_REGION"`.

*(Lưu ý: Vì workflow dùng `--force-new-deployment` thay vì đăng ký revision Task Definition mới, ECS Task Definition của bạn cần trỏ tới tag `:latest` trên ECR. Nếu bạn triển khai ở Region khác `us-east-1`, hãy cập nhật biến `AWS_REGION` trong `.github/workflows/deploy-agent.yml`.)*

---

### Bước 2 — Cấu hình thông tin xác thực trên GitHub Actions

**Mục tiêu**

Cấp cho GitHub Actions quyền tối thiểu để đẩy image vào repository `cartograph-agent` trên ECR và cập nhật service `cartograph-agent-fargate` trên ECS.

**Hướng dẫn**

Tệp `.github/workflows/deploy-agent.yml` hiện tại sử dụng chính xác hai GitHub Secrets sau:

| Tên Secret | Giá trị / Mục đích |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key ID của IAM user dùng cho CI/CD |
| `AWS_SECRET_ACCESS_KEY` | Secret access key tương ứng |

Chỉ cấp bộ quyền tối thiểu cho ECR và ECS như dưới đây:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:CompleteLayerUpload",
        "ecr:InitiateLayerUpload",
        "ecr:PutImage",
        "ecr:UploadLayerPart",
        "ecr:BatchGetImage"
      ],
      "Resource": "arn:aws:ecr:<AWS_REGION>:<ACCOUNT_ID>:repository/cartograph-agent"
    },
    {
      "Effect": "Allow",
      "Action": "ecs:UpdateService",
      "Resource": "arn:aws:ecs:<AWS_REGION>:<ACCOUNT_ID>:service/cartograph-cluster/cartograph-agent-fargate"
    }
  ]
}
```

1. Mở GitHub repository của bạn → **Settings → Secrets and variables → Actions → Repository secrets**.
2. Thêm hai secret `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY`.

{{% notice tip %}}
**Khuyến nghị bảo mật nâng cao (GitHub OIDC):** Để không phải lưu AWS key tĩnh trong GitHub Secrets, bạn có thể:
- Tạo IAM OIDC Identity Provider (`token.actions.githubusercontent.com`) 
- Gắn trust policy cho nhánh `repo:<YOUR_GITHUB_USER>/Cartograph:ref:refs/heads/main`
- Thêm `permissions: { id-token: write, contents: read }` vào `.github/workflows/deploy-agent.yml` 
- Thay cặp access key bằng `role-to-assume: arn:aws:iam::<ACCOUNT_ID>:role/<OIDC_DEPLOY_ROLE>`.
{{% /notice %}}

---

### Bước 3 — Kích hoạt và kiểm tra lượt triển khai tự động

**Mục tiêu**

Đẩy một thay đổi nhỏ trong `cartograph-agent/`, theo dõi tiến trình trên GitHub Actions và xác nhận task mới chạy ổn định trên ECS Fargate.

**Hướng dẫn**

1. Chỉnh sửa nhẹ một tệp trong `cartograph-agent/` (ví dụ thêm một dòng chú thích vào `cartograph-agent/README.md`) rồi push lên `main`:

```bash
git add cartograph-agent/README.md
git commit -m "chore(agent): verify ECR and ECS deploy workflow"
git push origin main
```

*(Hoặc chạy thủ công từ tab **GitHub → Actions → Build & Deploy Cartograph Agent (ECR + ECS) → Run workflow**.)*

2. Theo dõi job `build-and-deploy` trên **GitHub → Actions** cho đến khi hoàn tất toàn bộ các bước.

**Kiểm tra**

```bash
# 1. Xác nhận image mang tag commit SHA mới đã có trên ECR
aws ecr describe-images \
  --repository-name cartograph-agent \
  --region "$AWS_REGION" \
  --query "sort_by(imageDetails, &imagePushedAt)[-1].{Tags:imageTags,PushedAt:imagePushedAt}"

# 2. Xác nhận ECS Fargate triển khai xong và ALB health check đạt 200 OK
aws ecs describe-services \
  --cluster cartograph-cluster \
  --services cartograph-agent-fargate \
  --region "$AWS_REGION" \
  --query "services[0].deployments[*].{Status:status,Desired:desiredCount,Running:runningCount,Rollout:rolloutState}"

curl -s "http://<ALB_DNS>/ok"
```

Kết quả mong đợi: ECR hiển thị cả tag `latest` lẫn tag commit SHA mới nhất, deployment chính trên ECS báo `Rollout: COMPLETED` với `Running: 1`, và `/ok` trả về `{"ok":true}`.
