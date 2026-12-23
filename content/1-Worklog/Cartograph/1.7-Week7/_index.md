---
title: "Week 7 worklog"
date: 2026-12-14
weight: 7
chapter: false
pre: " <b> 1.2.7. </b> "
---

### Week 7 objectives:

* Standardize environment variable templates across Next.js web, Lambda worker, and `cartograph-agent`.
* Consolidate AWS architecture diagrams and project documentation (`README.md`, `docs/aws/Cartograph.drawio.png`).
* Automate `linux/arm64` image builds and rolling ECS Fargate deployments via GitHub Actions and Amazon ECR.
* Implement analysis deletion with cleanup across Supabase, Amazon S3, and DynamoDB, resolve dashboard tooltip clipping, and perform final verification.

---

### Tasks carried out this week:

| Day | Task | Date | Reference |
|-----|------|------|-----------|
| Mon | - Audit environment variables required by `cartograph-web`, `lambda/parse-worker.ts`, and `cartograph-agent` <br> - Author `.env.example` and `cartograph-agent/.env.example` with documented placeholders (`a014d21`) | 14/12/2026 | <https://github.com/MinhHieu2112/Cartograph> |
| Tue | - Consolidate AWS architecture diagram (`docs/aws/Cartograph.drawio.png`), remove superseded draft docs, and update `README.md` <br> - Align ask relay and AWS SigV4 configuration across web and agent services (`a014d21`) | 15/12/2026 | <https://github.com/MinhHieu2112/Cartograph/blob/main/README.md> |
| Wed | - Implement GitHub Actions CI/CD workflow `.github/workflows/deploy-agent.yml` using QEMU and Docker Buildx to build `linux/arm64` images, push to Amazon ECR (`cartograph-agent`), and force new deployment on ECS Fargate (`cartograph-cluster`) (`3ec4976`) | 16/12/2026 | <https://docs.github.com/en/actions> |
| Thu | - Implement `DELETE /api/analyses/[id]` (`app/api/analyses/[id]/route.ts`) with organization ownership verification, active-job guard (`pending`/`processing`), and S3 prefix + DynamoDB checkpoint cleanup <br> - Update dashboard analyses UI (`components/dashboard/analyses-list.tsx`) for deletion, fix tooltip clipping, and finalize `README.md` and `docs/aws/Cartograph.drawio.png` (`6a3f378`) | 17/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObjects.html> |
| Fri | - Review end-to-end application configuration, verify repository commit traceability, and finalize bilingual Cartograph worklog documentation | 18/12/2026 | |

---

### Week 7 achievements:

* Standardized `.env.example` templates and consolidated `README.md` alongside the final AWS architecture diagram (`docs/aws/Cartograph.drawio.png`).

* Automated `cartograph-agent` CI/CD deployment via GitHub Actions on pushes to `cartograph-agent/**`, building `linux/arm64` images to Amazon ECR and updating the ECS Fargate service.

* Delivered the `DELETE /api/analyses/[id]` feature coordinating relational record removal in Supabase with S3 object cleanup and DynamoDB checkpoint deletion, plus dashboard UI fixes.

---

### Knowledge / experience gained:

* Learned how to cross-build `linux/arm64` Docker images on `ubuntu-latest` GitHub Actions runners using QEMU, Docker Buildx, and GitHub Actions build caching (`type=gha`).

* Practiced implementing safe cross-store deletion workflows that validate tenant ownership, prevent deleting active runs, and clean up AWS S3 and DynamoDB artifacts reliably.
