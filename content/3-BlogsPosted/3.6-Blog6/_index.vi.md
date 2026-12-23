---
title: "Blog 6"
date: 2026-12-07
weight: 6
chapter: false
pre: " <b> 3.6. </b> "
---

# Kiến trúc bất đồng bộ và triển khai Cartograph trên AWS với SQS, Lambda, S3 và ECS Fargate

Việc clone một repository GitHub công khai, giải nén tarball, duyệt hàng trăm file TypeScript, dựng AST, phân giải alias trong monorepo và ghi hàng nghìn dòng `files`/`edges` vào PostgreSQL khác hoàn toàn với một HTTP API thông thường. Nếu chạy trực tiếp quy trình này trong vòng đời request của Next.js, tác vụ dễ chạm giới hạn thời gian thực thi của môi trường serverless — đó cũng là lý do `lib/pipeline/run.ts` giới hạn mức chạy qua `after()` ở `MAX_RUN_DURATION_MS = 4 * 60 * 1000`.

Để tách biệt luồng giao diện tương tác khỏi tác vụ phân tích nặng và các phiên hỏi đáp AI kéo dài, Cartograph kết hợp frontend trên Vercel (hoặc container độc lập) với pipeline xử lý theo sự kiện trên AWS (SQS + Lambda + S3) và dịch vụ agent đóng gói `linux/arm64` trên Amazon ECS Fargate.

## Tổng quan kiến trúc AWS Multi-AZ

![Sơ đồ kiến trúc hệ thống Cartograph trên AWS](/images/Cartograph/Cartograph_architecture.png)

Trong mô hình Multi-AZ minh họa ở trên, luồng dữ liệu được phân tách theo từng loại tác vụ:

- **Luồng web và dữ liệu quan hệ:** Ứng dụng Next.js 16 giao tiếp trực tiếp với Clerk (xác thực, organization JWT claim), Supabase (PostgreSQL có RLS và Supabase Realtime) và LangSmith.
- **Luồng streaming AI Agent:** Next.js proxy các request từ `/api/analyses/[id]/ask` kèm header `X-Internal-Secret` và `X-User-Id` qua AWS WAF, Internet Gateway và Application Load Balancer (ALB) tới các task `cartograph-agent` trên ECS Fargate chạy ở hai Availability Zone.
- **Xử lý bất đồng bộ và lưu trữ nội bộ AWS:** Các task Fargate truy cập Amazon DynamoDB và Amazon S3 qua VPC Gateway Endpoint, còn tác vụ phân tích mã nguồn nặng được đẩy qua Amazon SQS cho AWS Lambda worker (`lambda/parse-worker.ts`).

*Ghi chú phạm vi triển khai:* Các thành phần hạ tầng như WAF, ALB, VPC Gateway Endpoint, IAM role, SSM Parameter Store, KMS, CloudWatch và AWS Budget trên sơ đồ thuộc phần cấu hình môi trường AWS bên ngoài mã nguồn (repository không chứa script Terraform hay AWS CDK); trong khi producer SQS, Lambda worker, cache S3, DynamoDB checkpointer, Dockerfile và workflow CI/CD ECS nằm trực tiếp trong codebase.

## Tách tác vụ phân tích sang Amazon SQS và AWS Lambda

Khi người dùng gửi URL repository vào `POST /api/analyses` (`app/api/analyses/route.ts`), Next.js kiểm tra đầu vào, gọi `prepareAnalysisRun` để tạo bản ghi phân tích và chuyển cho `dispatchAnalysisExecution` (`lib/pipeline/dispatch.ts`):

```ts
if (queueUrl) {
  const enqueue = input.sendToSqs ?? sendAnalysisJobToSqs;
  const { messageId } = await enqueue(queueUrl, {
    analysisId: input.analysisId,
    projectId: input.projectId,
    orgId,
    parsedUrl: prepared.parsedUrl,
  });
  return { mode: "sqs", messageId };
}

input.scheduleBackground(async () => {
  await run({ supabase: input.adminSupabase, ... });
});
return { mode: "local" };
```

Khi biến `ANALYSIS_SQS_QUEUE_URL` được thiết lập, `lib/aws/sqs.ts` ký request `AmazonSQS.SendMessage` bằng module SigV4 tự viết (`lib/aws/sigv4.ts`) và thử lại tối đa 3 lần nếu gặp lỗi HTTP 5xx, `Throttling` hoặc `ServiceUnavailable`. Nếu vẫn thất bại, hàm cập nhật trạng thái bản phân tích sang `failed` ngay tại bước `fetch` để tránh bản ghi bị kẹt ở `running`.

Ở phía worker, `lambda/parse-worker.ts` (được `scripts/build-lambda.mjs` đóng gói bằng `esbuild` thành file CommonJS `.lambda-out/index.js`, handler `index.handler`) gọi `executeAnalysisRun` thông qua `@supabase/supabase-js` admin client. Worker trả về `SqsBatchResponse` (`batchItemFailures`) để báo lỗi riêng từng message cho cơ chế retry hoặc Dead Letter Queue cấu hình ở phía SQS mà không làm hỏng cả batch.

## Cache tarball trên Amazon S3 và đồng bộ tiến độ realtime

Trong `lib/pipeline/github.ts`, hàm `fetchAndExtractArchive` kiểm tra `CARTOGRAPH_S3_CACHE_BUCKET` trước khi tải mã nguồn từ GitHub. Tarball được lưu theo khóa xác định bằng commit SHA `tarballs/<owner>/<repo>/<commitHash>.tar.gz` qua `lib/aws/s3.ts`, với giới hạn kích thước 50 MB nén và 150 MB sau giải nén.

Cơ chế đọc và ghi cache S3 được thiết kế theo nguyên tắc **fail-open**: nếu gặp lỗi kết nối hoặc chưa cấp quyền đọc/ghi S3, worker chỉ ghi cảnh báo và tự động chuyển về tải trực tiếp từ GitHub để không làm gián đoạn quá trình phân tích.

Song song đó, `executeAnalysisRun` cập nhật từng chặng (`fetch -> select -> parse -> store`) vào bảng `public.analyses`. Trigger của PostgreSQL phát thông báo qua Supabase Realtime (`lib/pipeline/realtime.ts`) tới component `AnalysisProgress` trên trình duyệt, giúp giao diện hiển thị tiến độ đồng nhất dù pipeline chạy cục bộ qua `after()` hay chạy ngầm trên AWS Lambda. Để thích ứng với cơ chế gửi thông điệp ít nhất một lần (at-least-once) của SQS và thao tác phân tích lại, hai migration `20261210000000` và `20261211000000` bổ sung ràng buộc duy nhất có tính idempotent cho `edges` và `routes`.

## Đóng gói Docker `linux/arm64` và CI/CD lên ECR / ECS Fargate

Cả hai tệp `Dockerfile` (`cartograph-web`, Next.js 16 standalone chạy cổng `3000`) và `cartograph-agent/Dockerfile` (Node.js server `dist/server.js` chạy cổng `2024`) đều đóng gói multi-stage trên nền Alpine (`node:22-alpine` để build, `node:20-alpine` để chạy với user không phải root `nextjs` và `agent`) cho kiến trúc `linux/arm64`. Kiến trúc ARM64 đồng bộ môi trường phát triển cục bộ trên Apple Silicon (`docker-compose.local.yml`) với chi phí tối ưu của AWS Graviton trên ECS Fargate.

Trong `cartograph-agent/Dockerfile`, lệnh khởi chạy tự động chọn `node dist/server.js` khi biến `DYNAMODB_CHECKPOINTS_TABLE` tồn tại, đi kèm health check qua endpoint `/ok`.

Quy trình triển khai tự động trong `.github/workflows/deploy-agent.yml` kích hoạt khi có thay đổi trong `cartograph-agent/**` trên nhánh `main`:

1. Thiết lập thông tin xác thực AWS (sử dụng `AWS_ACCESS_KEY_ID` và `AWS_SECRET_ACCESS_KEY` trong GitHub Secrets) và đăng nhập Amazon ECR.
2. Khởi tạo QEMU và Docker Buildx để cross-build image `linux/arm64` có cache layer của GitHub Actions (`type=gha`), sau đó đẩy đồng thời hai tag `:latest` và `:${{ github.sha }}` lên repository ECR `cartograph-agent`.
3. Gọi lệnh `aws ecs update-service --cluster cartograph-cluster --service cartograph-agent-fargate --force-new-deployment` để cập nhật task mới.

*(Lưu ý đối chiếu thực tế: Dù `README.md` mô tả hướng dùng OIDC và có đề cập đóng gói cho `cartograph-web`, workflow `.github/workflows/deploy-agent.yml` hiện tại dùng IAM access key trong GitHub Secrets và chỉ tự động triển khai `cartograph-agent`, còn `cartograph-web` được cấu hình triển khai trên Vercel.)*

## Xóa bản phân tích và dọn dẹp dữ liệu đa dịch vụ

Thao tác xóa từ dashboard gọi tới `DELETE /api/analyses/[id]` (`app/api/analyses/[id]/route.ts`). Endpoint này xác thực `userId` và `orgId` từ Clerk, kiểm tra quyền sở hữu trên Supabase và trả về HTTP `409` nếu bản phân tích đang ở trạng thái `pending` hoặc `processing` để tránh xóa dữ liệu trong lúc Lambda đang chạy.

Sau bước kiểm tra, API thực hiện dọn dẹp best-effort trên Amazon S3 (`CARTOGRAPH_S3_BUCKET`, xóa các object theo prefix `analyses/${analysisId}/`) và Amazon DynamoDB (`CARTOGRAPH_DDB_TABLE`), rồi mới xóa bản ghi trong bảng `analyses` trên Supabase để cascade xóa tiếp các bảng phụ thuộc (`files`, `edges`, `routes`, `explanations`, `file_roles`, `insights`).

## Đánh đổi kỹ thuật

Kiến trúc tách luồng giúp loại bỏ giới hạn timeout của web server cho tác vụ phân tích AST, tận dụng cache tarball trên S3 theo commit SHA và giữ container `cartograph-agent` gọn nhẹ trên ECS Fargate ARM64. Đổi lại, hệ thống phải duy trì hai chế độ chạy (`after()` cục bộ và SQS/Lambda trên production), tự quản lý các module SigV4 không phụ thuộc ngoài và xử lý đồng bộ việc dọn dẹp tài nguyên giữa Supabase, S3 và DynamoDB.

## Tài liệu tham khảo

- Amazon SQS developer guide: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html
- AWS Lambda partial batch responses for SQS: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Amazon ECS on AWS Fargate: https://docs.aws.amazon.com/ecs/latest/developerguide/AWS_Fargate.html
- Docker multi-platform builds: https://docs.docker.com/build/building/multi-platform/
