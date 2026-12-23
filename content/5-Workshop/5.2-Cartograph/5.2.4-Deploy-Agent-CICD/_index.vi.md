---
title: "Triển khai Agent và CI/CD"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

Khi ECR và ECS Fargate đã chạy ổn định, mọi thay đổi sau này trong `cartograph-agent/` nên đi qua CI thay vì tự build Docker dưới máy. Tệp `.github/workflows/deploy-agent.yml` tự động chạy mỗi khi nhánh `main` có commit sửa `cartograph-agent/**` hoặc chính tệp workflow (hay khi bạn bấm chạy tay bằng `workflow_dispatch`), cross-build image `linux/arm64`, đẩy lên ECR rồi kích hoạt ECS cập nhật container mới.

---

### Bước 1 — Kiểm tra cấu hình workflow CI/CD

Mở `.github/workflows/deploy-agent.yml` trong repo của bạn và đối chiếu phần `env` với tên tài nguyên vừa tạo ở mục `3`:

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

Job trên `ubuntu-latest` chạy tuần tự 7 bước:

1. **Checkout code:** `actions/checkout@v4`.
2. **Configure AWS credentials:** `aws-actions/configure-aws-credentials@v4` lấy `secrets.AWS_ACCESS_KEY_ID` và `secrets.AWS_SECRET_ACCESS_KEY`.
3. **Login to Amazon ECR:** `aws-actions/amazon-ecr-login@v2`.
4. **Set up QEMU:** `docker/setup-qemu-action@v3` để runner x86_64 giả lập được kiến trúc ARM64.
5. **Set up Docker Buildx:** `docker/setup-buildx-action@v3`.
6. **Build and push ARM64 image to ECR:** `docker/build-push-action@v6` (`context: ./cartograph-agent`, `platforms: linux/arm64`, gắn cả `:latest` lẫn `:${{ github.sha }}` và dùng cache `type=gha`).
7. **Force new deployment on ECS Fargate:** Chạy `aws ecs update-service --cluster "$ECS_CLUSTER" --service "$ECS_SERVICE" --force-new-deployment --region "$AWS_REGION"`.

Lưu ý là workflow dùng `--force-new-deployment` thay vì đăng ký revision Task Definition mới ở mỗi lần deploy. Đó là lý do Task Definition ở mục `3.5` trỏ tới tag `:latest` trên ECR—khi `:latest` được ghi đè và ECS nhận lệnh force deploy, task mới sẽ tự kéo image vừa build. Nếu bạn không dùng `us-east-1`, nhớ sửa `AWS_REGION` trong `.github/workflows/deploy-agent.yml`.

---

### Bước 2 — Cấu hình thông tin xác thực trên GitHub Actions

Mặc định `.github/workflows/deploy-agent.yml` đọc đúng hai GitHub Repository Secrets sau:

| Tên Secret | Giá trị / Mục đích |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key ID của IAM user phục vụ CI/CD |
| `AWS_SECRET_ACCESS_KEY` | Secret access key tương ứng |

Chỉ cấp cho IAM identity này quyền đẩy image vào `cartograph-agent` trên ECR và gọi `UpdateService` trên đúng service `cartograph-agent-fargate`:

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

Mở GitHub repository → **Settings → Secrets and variables → Actions → Repository secrets**, rồi thêm `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY`.

{{% notice tip %}}
**Khuyến nghị nâng cao với GitHub OIDC:** Để không lưu AWS access key tĩnh trong GitHub Secrets, bạn có thể tạo IAM OIDC Identity Provider (`token.actions.githubusercontent.com`), giới hạn trust policy cho `repo:<YOUR_GITHUB_USER>/Cartograph:ref:refs/heads/main`, thêm `permissions: { id-token: write, contents: read }` vào `.github/workflows/deploy-agent.yml` và thay cặp access key bằng `role-to-assume: arn:aws:iam::<ACCOUNT_ID>:role/<OIDC_DEPLOY_ROLE>`.
{{% /notice %}}

---

### Bước 3 — Kích hoạt và kiểm tra deploy tự động

Thử thêm một dòng chú thích vào `cartograph-agent/README.md` rồi push lên `main` (hoặc bấm chạy tay trong **GitHub → Actions → Build & Deploy Cartograph Agent (ECR + ECS) → Run workflow**):

```bash
git add cartograph-agent/README.md
git commit -m "chore(agent): verify ECR and ECS deploy workflow"
git push origin main
```

Theo dõi job `build-and-deploy` trên **GitHub → Actions** cho đến khi hoàn tất, sau đó kiểm tra image mới trên ECR và trạng thái rollout trên ECS:

```bash
aws ecr describe-images \
  --repository-name cartograph-agent \
  --region "$AWS_REGION" \
  --query "sort_by(imageDetails, &imagePushedAt)[-1].{Tags:imageTags,PushedAt:imagePushedAt}"

aws ecs describe-services \
  --cluster cartograph-cluster \
  --services cartograph-agent-fargate \
  --region "$AWS_REGION" \
  --query "services[0].deployments[*].{Status:status,Desired:desiredCount,Running:runningCount,Rollout:rolloutState}"

curl -s "http://<ALB_DNS>/ok"
```

Nếu mọi thứ khớp, image mới nhất sẽ mang cả tag `latest` lẫn commit SHA, deployment chính trên ECS báo `Rollout: COMPLETED` với `Running: 1`, và `/ok` trả về `{"ok":true}`.
