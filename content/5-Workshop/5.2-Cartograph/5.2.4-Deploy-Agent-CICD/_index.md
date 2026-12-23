---
title: "Deploy agent and CI/CD"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

With ECR and ECS Fargate in place, every subsequent change to `cartograph-agent/` should ship through CI rather than manual local Docker builds. `.github/workflows/deploy-agent.yml` watches pushes to `main` touching `cartograph-agent/**` or the workflow file itself (or manual `workflow_dispatch` runs), cross-compiles the `linux/arm64` image, pushes it to ECR, and rolls the ECS Fargate service.

---

### Step 1 — Understand the deployment workflow

Open `.github/workflows/deploy-agent.yml` in your cloned repo and confirm its environment block matches the resources you created in Module `3`:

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

The `ubuntu-latest` job walks through seven steps:

1. **Checkout code:** `actions/checkout@v4`.
2. **Configure AWS credentials:** `aws-actions/configure-aws-credentials@v4` loading `secrets.AWS_ACCESS_KEY_ID` and `secrets.AWS_SECRET_ACCESS_KEY`.
3. **Login to Amazon ECR:** `aws-actions/amazon-ecr-login@v2`.
4. **Set up QEMU:** `docker/setup-qemu-action@v3` so an x86_64 runner can compile ARM64 containers.
5. **Set up Docker Buildx:** `docker/setup-buildx-action@v3`.
6. **Build and push ARM64 image to ECR:** `docker/build-push-action@v6` (`context: ./cartograph-agent`, `platforms: linux/arm64`, tagging `:latest` and `:${{ github.sha }}` with `type=gha` layer caching).
7. **Force new deployment on ECS Fargate:** Runs `aws ecs update-service --cluster "$ECS_CLUSTER" --service "$ECS_SERVICE" --force-new-deployment --region "$AWS_REGION"`.

Notice the workflow calls `--force-new-deployment` instead of registering a new Task Definition revision each time. That is why the Task Definition in Step `3.5` points to `:latest` in ECR—updating `:latest` and forcing a deployment pulls the fresh image into a rolling replacement task. If your resources live outside `us-east-1`, update `AWS_REGION` in `.github/workflows/deploy-agent.yml`.

---

### Step 2 — Configure GitHub Actions credentials

Out of the box, `.github/workflows/deploy-agent.yml` expects two GitHub Repository Secrets:

| Secret name | Value / Purpose |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key ID for a scoped CI/CD IAM user |
| `AWS_SECRET_ACCESS_KEY` | Secret access key for that IAM user |

Scope the CI/CD IAM identity strictly to ECR pushes and updating that single ECS service:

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

Add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` under your GitHub repository's **Settings → Secrets and variables → Actions → Repository secrets**.

{{% notice tip %}}
**Hardening with GitHub OIDC:** If you want to avoid static IAM keys altogether, create an IAM OIDC Identity Provider for `token.actions.githubusercontent.com`, bind its trust policy to `repo:<YOUR_GITHUB_USER>/Cartograph:ref:refs/heads/main`, add `permissions: { id-token: write, contents: read }` to `.github/workflows/deploy-agent.yml`, and swap `aws-access-key-id` / `aws-secret-access-key` for `role-to-assume: arn:aws:iam::<ACCOUNT_ID>:role/<OIDC_DEPLOY_ROLE>`.
{{% /notice %}}

---

### Step 3 — Run and verify an automated deployment

Push a harmless edit inside `cartograph-agent/` (for instance, adding a note line to `cartograph-agent/README.md`) to trigger the workflow, or trigger it manually via **GitHub → Actions → Build & Deploy Cartograph Agent (ECR + ECS) → Run workflow**:

```bash
git add cartograph-agent/README.md
git commit -m "chore(agent): verify ECR and ECS deploy workflow"
git push origin main
```

Watch the `build-and-deploy` job finish in **GitHub → Actions**, then confirm both the new commit-SHA tag in ECR and the ECS rollout:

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

You should see the latest push carrying both `latest` and the commit SHA, the primary ECS deployment reporting `Rollout: COMPLETED` with `Running: 1`, and `/ok` returning `{"ok":true}`.
