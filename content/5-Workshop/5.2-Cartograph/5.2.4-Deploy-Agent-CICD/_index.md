---
title: "Deploy agent and CI/CD"
date: 2026-12-18
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

Cartograph automates container builds and ECS Fargate deployments for `cartograph-agent` via `.github/workflows/deploy-agent.yml`. Any push to `main` modifying `cartograph-agent/**` or the workflow file itself (or a manual `workflow_dispatch`) cross-compiles an ARM64 image, pushes it to Amazon ECR, and triggers a rolling deployment on ECS.

---

### Step 1 — Inspect the CI/CD workflow

**Objective**

Verify every environment variable, AWS resource identifier, and deployment command defined in `.github/workflows/deploy-agent.yml`.

**Instructions**

Review the workflow in your cloned repository:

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

The job executes seven steps on `ubuntu-latest`:

1. **Checkout code:** `actions/checkout@v4`.
2. **Configure AWS credentials:** `aws-actions/configure-aws-credentials@v4` reading `secrets.AWS_ACCESS_KEY_ID` and `secrets.AWS_SECRET_ACCESS_KEY`.
3. **Login to Amazon ECR:** `aws-actions/amazon-ecr-login@v2`.
4. **Set up QEMU:** `docker/setup-qemu-action@v3` for ARM64 emulation on `ubuntu-latest`.
5. **Set up Docker Buildx:** `docker/setup-buildx-action@v3`.
6. **Build and push ARM64 image to ECR:** `docker/build-push-action@v6` (`context: ./cartograph-agent`, `platforms: linux/arm64`, pushing `:latest` and `:${{ github.sha }}` with `type=gha` cache).
7. **Force new deployment on ECS Fargate:** Runs `aws ecs update-service --cluster "$ECS_CLUSTER" --service "$ECS_SERVICE" --force-new-deployment --region "$AWS_REGION"`.

*(Note: Because the workflow runs `--force-new-deployment` against the existing Task Definition rather than registering a new revision, your ECS Task Definition must reference the `:latest` image tag in ECR. If you deploy in a region other than `us-east-1`, update `AWS_REGION` in `.github/workflows/deploy-agent.yml`.)*

---

### Step 2 — Configure GitHub Actions credentials (IAM role or Secrets)

**Objective**

Grant GitHub Actions minimum permissions to push images to `cartograph-agent` in ECR and update `cartograph-agent-fargate` in ECS.

**Instructions**

The committed `.github/workflows/deploy-agent.yml` references two GitHub Secrets verbatim:

| Secret name | Value / Purpose |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key ID for a scoped CI/CD IAM user |
| `AWS_SECRET_ACCESS_KEY` | Secret access key for that IAM user |

Attach only the minimal ECR push + ECS update policy below to your CI/CD IAM identity:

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

1. Open your GitHub repository → **Settings → Secrets and variables → Actions → Repository secrets**.
2. Add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

{{% notice tip %}}
**Recommended hardening (GitHub OIDC):** To avoid storing static AWS keys in GitHub Secrets, create an AWS IAM OIDC Identity Provider (`token.actions.githubusercontent.com`), bind a role trust policy to `repo:<YOUR_GITHUB_USER>/Cartograph:ref:refs/heads/main`, add `permissions: { id-token: write, contents: read }` to `.github/workflows/deploy-agent.yml`, and replace `aws-access-key-id` / `aws-secret-access-key` with `role-to-assume: arn:aws:iam::<ACCOUNT_ID>:role/<OIDC_DEPLOY_ROLE>`.
{{% /notice %}}

---

### Step 3 — Trigger and verify an automated deployment

**Objective**

Push a small change under `cartograph-agent/`, monitor the GitHub Actions run, and confirm the updated container reaches `RUNNING` on ECS Fargate.

**Instructions**

1. Make a harmless edit inside `cartograph-agent/` (for example, append a comment line to `cartograph-agent/README.md`) and push to `main`:

```bash
git add cartograph-agent/README.md
git commit -m "chore(agent): verify ECR and ECS deploy workflow"
git push origin main
```

*(Alternatively, run the workflow manually from **GitHub → Actions → Build & Deploy Cartograph Agent (ECR + ECS) → Run workflow**.)*

2. Open **GitHub → Actions** and watch the `build-and-deploy` job complete all steps.

**Verification**

```bash
# 1. Confirm the commit SHA tag exists in ECR
aws ecr describe-images \
  --repository-name cartograph-agent \
  --region "$AWS_REGION" \
  --query "sort_by(imageDetails, &imagePushedAt)[-1].{Tags:imageTags,PushedAt:imagePushedAt}"

# 2. Confirm ECS Fargate deployment completed and ALB health check passes
aws ecs describe-services \
  --cluster cartograph-cluster \
  --services cartograph-agent-fargate \
  --region "$AWS_REGION" \
  --query "services[0].deployments[*].{Status:status,Desired:desiredCount,Running:runningCount,Rollout:rolloutState}"

curl -s "http://<ALB_DNS>/ok"
```

Expected result: ECR shows both `latest` and the new commit SHA tag, the primary ECS deployment shows `Rollout: COMPLETED` with `Running: 1`, and `/ok` returns `{"ok":true}`.
