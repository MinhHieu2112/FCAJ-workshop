---
title: "Cấu hình Frontend và kiểm thử"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Sau khi các dịch vụ AWS đã sẵn sàng, bạn cần cấu hình kết nối cho ứng dụng Next.js 16 (`cartograph-web`) tới Supabase, Clerk, hàng đợi SQS, bucket S3 và endpoint ALB của ECS Fargate, sau đó thực hiện 4 bài kiểm thử toàn trình.

---

### Bước 1 — Cấu hình `cartograph-web` và khởi chạy ứng dụng

**Mục tiêu**

Điền đầy đủ biến môi trường vào `.env.local` (hoặc cấu hình trên Vercel) để `cartograph-web` đẩy job phân tích sang SQS và chuyển tiếp yêu cầu Ask AI tới ALB.

**Hướng dẫn**

1. Cập nhật tệp `.env.local` ở thư mục gốc repository với các giá trị thu thập ở mục `5.2.2` và `5.2.3`:

```env
# Clerk & Supabase
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=<pk_...>
CLERK_SECRET_KEY=<sk_...>
CLERK_WEBHOOK_SIGNING_SECRET=<whsec_...>

NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<sb_publishable_...>
SUPABASE_SECRET_KEY=<sb_secret_...>
SUPABASE_JWT_SECRET=<hs256-jwt-secret>

# AI Provider (phục vụ Explain & Role Classification)
GOOGLE_API_KEY=<your-gemini-key>

# ECS Fargate ALB & URL công khai của web app
CARTOGRAPH_AGENT_URL=http://<ALB_DNS>
CARTOGRAPH_APP_URL=https://<YOUR_PUBLIC_WEB_URL>
INTERNAL_API_SECRET=<shared-secret>

# AWS SQS + S3 Tarball Cache
ANALYSIS_SQS_QUEUE_URL=https://sqs.<AWS_REGION>.amazonaws.com/<ACCOUNT_ID>/cartograph-parse-queue
CARTOGRAPH_S3_CACHE_BUCKET=<S3_CACHE_BUCKET>
AWS_REGION=<AWS_REGION>
```

{{% notice warning %}}
`cartograph-agent` trên ECS Fargate sẽ gọi ngược lại `CARTOGRAPH_APP_URL` để truy vấn các endpoint `/api/agent/*`. Nếu bạn chỉ chạy Next.js tại `http://localhost:3000`, container trên AWS sẽ không thể gọi vào `localhost`. Hãy triển khai `cartograph-web` lên Vercel (khuyến nghị) hoặc mở tunnel công khai tạm thời và gán URL HTTPS đó cho `CARTOGRAPH_APP_URL`.
{{% /notice %}}

2. Khởi chạy `cartograph-web`:
   - **Cách A — Triển khai trên Vercel (đúng kiến trúc production):** Import repository vào Vercel, khai báo các biến môi trường ở trên và deploy (`README.md` có thiết lập Ignore Build Step lọc thay đổi trong `cartograph-agent/`).
   - **Cách B — Chạy máy chủ Next.js cục bộ (kèm `CARTOGRAPH_APP_URL` truy cập được từ ngoài):**

```bash
pnpm build && pnpm start
```

**Kiểm tra**

```bash
curl -s "https://<YOUR_PUBLIC_WEB_URL>/api/health"
```

Kết quả mong đợi: Trả về HTTP `200` với JSON `{"ok":true,"service":"cartograph-web",...}`.

---

### Bước 2 — Thực hiện các kịch bản kiểm thử end-to-end

#### Test 1 — Xác thực và phân quyền theo tổ chức

- **Các bước:**
  1. Truy cập giao diện frontend của Cartograph và nhấn **Sign in**.
  2. Đăng nhập qua Clerk, tạo hoặc chọn một tổ chức (`org-switcher`).
  3. Mở `/dashboard` và kiểm tra chuyển đổi giữa các tổ chức.
- **Kết quả mong đợi:** Chuyển hướng mượt sang `/dashboard`, chỉ hiển thị danh sách dự án thuộc tổ chức đang chọn và dữ liệu được cô lập hoàn toàn khi đổi tổ chức.
- **Khi thất bại:** Kiểm tra lại `NEXT_PUBLIC_CLERK_*`, `CLERK_SECRET_KEY` và đảm bảo JWT claim từ Clerk có trường `org_id` khớp với migration RLS (`20261127000001_support_clerk_v2_org_claim.sql`).

#### Test 2 — Phân tích repository (SQS + Lambda + S3 + Supabase + React Flow)

- **Các bước:**
  1. Tại `/dashboard`, gửi URL một repository TypeScript công khai cỡ vừa/nhỏ (ví dụ `https://github.com/colinhacks/zod`).
  2. Theo dõi thanh tiến độ chuyển qua các chặng `fetch -> select -> parse -> store`.
  3. Kiểm tra message đã qua SQS, Lambda chạy thành công, S3 có tarball cache, Supabase có dữ liệu và React Flow hiển thị đồ thị.
- **Kết quả mong đợi:**
  - `POST /api/analyses` trả về HTTP `202`/`200` kèm `status: "running"`.
  - Log trên `/aws/lambda/cartograph-parse-worker` hoàn tất không lỗi.
  - Bucket S3 xuất hiện tệp `tarballs/<owner>/<repo>/<commitHash>.tar.gz`:
    ```bash
    aws s3 ls "s3://${S3_CACHE_BUCKET}/tarballs/" --recursive
    ```
  - React Flow hiển thị các khối thư mục gom nhóm (`<= 24` node cấp trên) và mở ra danh sách file kèm cạnh vào màu xanh lá / cạnh ra màu vàng cam.

![Giao diện bản đồ phụ thuộc React Flow và Ask AI của Cartograph](/images/Cartograph/2-Proposal/Cartograph_demo.png)

- **Khi thất bại:** Kiểm tra `ANALYSIS_SQS_QUEUE_URL` và AWS credentials phía `cartograph-web`; kiểm tra xem message có rơi vào `cartograph-parse-dlq` không; mở log `/aws/lambda/cartograph-parse-worker` để soát lỗi thiếu `SUPABASE_SECRET_KEY` hoặc timeout.

#### Test 3 — AI Agent có trạng thái (Ask pane + `/api/agent/*` + DynamoDB)

- **Các bước:**
  1. Mở bản đồ vừa phân tích và chọn một file node.
  2. Mở khung **Ask**, gửi câu hỏi: `"What depends on this file, and what is its blast radius?"`
  3. Gửi tiếp câu hỏi nối tiếp trong cùng hội thoại: `"Explain the shortest path to an entry file."`
  4. Kiểm tra dữ liệu checkpoint trong DynamoDB và log CloudWatch / LangSmith.
- **Kết quả mong đợi:**
  - `POST /api/analyses/[id]/ask` stream các bước tool (`Searching files`, `Walking blast radius`, `Finding dependency path`) và chỉ trích dẫn các đường dẫn file có thật trong repository.
  - Bảng DynamoDB xuất hiện các bản ghi khóa `thread_id` (`c#...` và `w#...`):
    ```bash
    aws dynamodb scan --table-name cartograph-checkpoints --max-items 5 --region "$AWS_REGION"
    ```
  - Log `/ecs/cartograph-agent` không có lỗi callback `401`/`500`; nếu bật LangSmith, trace hiển thị dưới `LANGSMITH_PROJECT`.
- **Khi thất bại:** Kiểm tra `SUPABASE_JWT_SECRET` có khớp với project Supabase hay không (`mintAgentCredential`), kiểm tra `CARTOGRAPH_APP_URL` có thể truy cập từ ECS Fargate hay không, và rà soát quyền DynamoDB của `cartograph-ecs-task-role`.

#### Test 4 — Xóa bản phân tích và dọn dẹp dữ liệu

- **Các bước:**
  1. Quay lại `/dashboard`, nhấn xóa bản phân tích thử nghiệm (`DELETE /api/analyses/[id]`) và xác nhận.
  2. Tải lại `/dashboard` và kiểm tra dữ liệu liên quan trên Supabase và S3.
- **Kết quả mong đợi:**
  - `DELETE /api/analyses/[id]` trả về HTTP `200` (`{"deleted":true,"id":"<analysisId>"}`), đồng thời ràng buộc `ON DELETE CASCADE` trong PostgreSQL xóa toàn bộ các dòng liên quan ở `files`, `edges`, `routes`, `explanations`, `file_roles` và `insights`.
  - Lưu ý phạm vi dọn dẹp trên AWS: Trong mã nguồn `app/api/analyses/[id]/route.ts`, thao tác xóa best-effort tìm biến `CARTOGRAPH_S3_BUCKET` (tiền tố `analyses/<analysisId>/`) và `CARTOGRAPH_DDB_TABLE` (khóa `analysisId`), trong khi tarball cache nằm ở `CARTOGRAPH_S3_CACHE_BUCKET` (`tarballs/...`, tự hết hạn sau 30 ngày theo S3 Lifecycle Rule) và checkpoint hội thoại nằm ở `DYNAMODB_CHECKPOINTS_TABLE` theo `thread_id` (tự hết hạn sau 30 ngày theo thuộc tính DynamoDB `ttl`).
- **Khi thất bại:** Đảm bảo bản phân tích không còn ở trạng thái `pending` hay `processing` (API cố tình chặn và trả HTTP `409`), và kiểm tra log Next.js cho quyền xóa RLS trên Supabase hoặc lỗi AWS SDK.
