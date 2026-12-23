---
title: "Cấu hình Frontend và kiểm thử"
date: 2026-12-18
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Khi các dịch vụ AWS và pipeline CI/CD đã chạy ổn định, hãy kết nối `cartograph-web` với Supabase, Clerk, SQS, S3 và endpoint ALB của ECS, rồi kiểm tra lần lượt bốn luồng chính từ đăng nhập đến xóa dữ liệu.

---

### Bước 1 — Cấu hình `cartograph-web` và khởi chạy web server

Điền đầy đủ giá trị thu thập ở mục `5.2.2` và `5.2.3` vào `.env.local` ở thư mục gốc repo (hoặc cấu hình trong Environment Variables của project trên Vercel):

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
Trong lúc trả lời câu hỏi, `cartograph-agent` trên ECS Fargate sẽ gọi ngược lại `CARTOGRAPH_APP_URL` để truy vấn `/api/agent/*`. Nếu bạn để `CARTOGRAPH_APP_URL` là `http://localhost:3000`, container trên AWS sẽ không gọi được vào máy cá nhân. Hãy deploy `cartograph-web` lên Vercel (khuyến nghị) hoặc mở tunnel công khai tạm thời và gán URL HTTPS đó cho `CARTOGRAPH_APP_URL`.
{{% /notice %}}

Khởi chạy `cartograph-web` theo một trong hai cách:

- **Cách A — Triển khai lên Vercel (đúng kiến trúc production):** Import repo vào Vercel, khai báo toàn bộ biến môi trường trên và deploy. `README.md` đã ghi sẵn Ignore Build Step lọc theo đường dẫn để các commit chỉ sửa `cartograph-agent/` không kích hoạt build lại frontend.
- **Cách B — Chạy Next.js cục bộ (kèm `CARTOGRAPH_APP_URL` truy cập được từ ngoài):**

```bash
pnpm build && pnpm start
```

Gọi `/api/health` trên URL công khai để xác nhận web app đang phản hồi HTTP `200` với JSON `{"ok":true,"service":"cartograph-web",...}`:

```bash
curl -s "https://<YOUR_PUBLIC_WEB_URL>/api/health"
```

---

### Bước 2 — Chạy bốn bài kiểm thử end-to-end

#### Test 1 — Đăng nhập và cô lập dữ liệu theo organization

Mở giao diện frontend của Cartograph, nhấn **Sign in**, đăng nhập qua Clerk, tạo hoặc chuyển đổi qua lại giữa các organization bằng `org-switcher` rồi vào `/dashboard`.

Ứng dụng cần chuyển về `/dashboard` mượt mà, chỉ liệt kê các dự án thuộc organization đang chọn và tách biệt hoàn toàn dữ liệu khi bạn đổi organization. Nếu dữ liệu bị lẫn hoặc không tải được, hãy kiểm tra lại `NEXT_PUBLIC_CLERK_*`, `CLERK_SECRET_KEY` và đảm bảo session JWT của Clerk có claim `org_id` khớp với migration `20261127000001_support_clerk_v2_org_claim.sql`.

#### Test 2 — Luồng phân tích repository (`SQS` → `Lambda` → `S3` → `Supabase` → `React Flow`)

Trên `/dashboard`, gửi URL một repository TypeScript công khai cỡ vừa (ví dụ `https://github.com/colinhacks/zod`) và quan sát thanh tiến độ chạy qua các bước `fetch -> select -> parse -> store`.

Ở phía backend, `POST /api/analyses` cần trả về HTTP `202`/`200` kèm `status: "running"`, log của `/aws/lambda/cartograph-parse-worker` hoàn tất không lỗi, S3 lưu lại archive tại `tarballs/<owner>/<repo>/<commitHash>.tar.gz`, và React Flow hiển thị các khối thư mục gom nhóm (`<= 24` node cấp trên) mở được thành từng file kèm cạnh vào màu xanh lá / cạnh ra màu vàng cam:

```bash
aws s3 ls "s3://${S3_CACHE_BUCKET}/tarballs/" --recursive
```

![Giao diện bản đồ phụ thuộc React Flow và Ask AI của Cartograph](/images/Cartograph/2-Proposal/Cartograph_demo.png)

Nếu tiến trình bị kẹt, hãy kiểm tra lại `ANALYSIS_SQS_QUEUE_URL` và AWS credentials trên `cartograph-web`, xem có message nào rớt sang `cartograph-parse-dlq` không, đồng thời đọc log `/aws/lambda/cartograph-parse-worker` để soát lỗi thiếu `SUPABASE_SECRET_KEY` hoặc timeout.

#### Test 3 — AI Agent có trạng thái (`Ask` pane + `/api/agent/*` + `DynamoDB`)

Mở bản đồ vừa phân tích xong, chọn một file node, mở khung **Ask** và gửi câu hỏi: `"What depends on this file, and what is its blast radius?"`. Sau khi agent trả lời xong, hỏi tiếp trong cùng luồng chat: `"Explain the shortest path to an entry file."`

`POST /api/analyses/[id]/ask` cần stream các bước gọi tool qua SSE (`Searching files`, `Walking blast radius`, `Finding dependency path`) và chỉ trích dẫn đúng các đường dẫn file có thật trong repository. Kiểm tra lại DynamoDB để thấy bản ghi checkpoint (`c#...`) và pending write (`w#...`), đồng thời kiểm tra log CloudWatch `/ecs/cartograph-agent` (và LangSmith nếu có bật):

```bash
aws dynamodb scan --table-name cartograph-checkpoints --max-items 5 --region "$AWS_REGION"
```

Nếu gặp lỗi callback `401` hoặc `500`, hãy kiểm tra `SUPABASE_JWT_SECRET` có khớp với project Supabase hay không (`mintAgentCredential`), chắc chắn `CARTOGRAPH_APP_URL` truy cập được từ ECS Fargate và rà lại quyền DynamoDB của `cartograph-ecs-task-role`.

#### Test 4 — Xóa bản phân tích và cơ chế dọn dẹp

Quay lại `/dashboard`, chọn xóa bản phân tích thử nghiệm (`DELETE /api/analyses/[id]`), xác nhận và tải lại trang.

`DELETE /api/analyses/[id]` trả về HTTP `200` (`{"deleted":true,"id":"<analysisId>"}`), và ràng buộc khóa ngoại trong PostgreSQL xóa dây chuyền toàn bộ dữ liệu liên quan ở `files`, `edges`, `routes`, `explanations`, `file_roles` và `insights`. Trong mã nguồn `app/api/analyses/[id]/route.ts`, thao tác xóa best-effort phía AWS kiểm tra hai biến `CARTOGRAPH_S3_BUCKET` (tiền tố `analyses/<analysisId>/`) và `CARTOGRAPH_DDB_TABLE` (khóa `analysisId`); còn file tarball trong `CARTOGRAPH_S3_CACHE_BUCKET` tự hết hạn sau 30 ngày nhờ S3 lifecycle rule và checkpoint trong `DYNAMODB_CHECKPOINTS_TABLE` tự hết hạn sau 30 ngày qua thuộc tính DynamoDB `ttl`.

Nếu API trả về HTTP `409`, bản phân tích vẫn đang ở trạng thái `pending` hoặc `processing` (hệ thống cố tình chặn để tránh xóa khi worker đang chạy). Với các lỗi khác, kiểm tra log server Next.js để xem chi tiết lỗi RLS trên Supabase hoặc AWS SDK.
