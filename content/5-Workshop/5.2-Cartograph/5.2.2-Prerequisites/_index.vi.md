---
title: "Chuẩn bị môi trường"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

Trước khi khởi tạo tài nguyên AWS, bạn cần chuẩn bị bộ công cụ cục bộ, các dịch vụ bên thứ ba, danh tính AWS CLI và danh sách biến môi trường.

---

### Bước 1 — Cài đặt công cụ phát triển cục bộ

**Mục tiêu**

Cài đặt runtime, trình quản lý gói, công cụ build Docker đa kiến trúc và AWS CLI phục vụ build Next.js, đóng gói Lambda worker và đẩy image ARM64 lên AWS.

**Hướng dẫn**

1. Cài đặt **Node.js 20+** (các Dockerfile dùng `node:22-alpine` để build và `node:20-alpine` để chạy) và **Git**.
2. Kích hoạt Corepack và cài **pnpm `11.1.1`** (khớp với `packageManager` trong `package.json`):

```bash
corepack enable
corepack prepare pnpm@11.1.1 --activate
```

3. Cài đặt **Docker** (kèm Docker Buildx để cross-build `linux/arm64` nếu bạn dùng máy x86_64).
4. Cài đặt **AWS CLI v2**.

*(Lưu ý: Cartograph không yêu cầu Python hay `uv` vì cả `cartograph-agent` và `lambda/parse-worker.ts` đều viết bằng TypeScript/Node.js.)*

**Kiểm tra**

```bash
node -v
pnpm -v
docker buildx version
aws --version
```

Kết quả mong đợi: Node.js `v20+` (hoặc `v22`), `pnpm` `11.1.1`, `docker buildx` và `aws-cli/2.x` hiển thị phiên bản hợp lệ không báo lỗi.

---

### Bước 2 — Thiết lập các dịch vụ bên thứ ba

**Mục tiêu**

Khởi tạo tài khoản và lấy khóa kết nối cho hệ thống xác thực, cơ sở dữ liệu/realtime và nhà cung cấp mô hình AI.

**Hướng dẫn**

1. **Clerk:** Tạo ứng dụng Clerk và bật tính năng **Organizations**. Lấy Publishable Key, Secret Key và thiết lập endpoint webhook đồng bộ tổ chức (`CLERK_WEBHOOK_SIGNING_SECRET`).
2. **Supabase:** Tạo project Supabase và chạy tuần tự toàn bộ các file SQL migration trong `supabase/migrations/` (`20261123000000_create_core_schema.sql` đến `20261211000000_idempotent_edges_routes_constraints.sql`). Lưu lại:
   - Project URL (`NEXT_PUBLIC_SUPABASE_URL`)
   - Publishable / anon key (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`)
   - Service / secret key (`SUPABASE_SECRET_KEY`)
   - HS256 JWT Secret (`SUPABASE_JWT_SECRET`, tại **Project Settings → API → JWT Settings**)
3. **AI Provider:** Tạo API key **Google Gemini** (`GOOGLE_API_KEY`) cho `cartograph-agent` (mô hình mặc định `gemini-3.5-flash-lite`), và tùy chọn OpenAI/Anthropic key cho chức năng giải thích file và phân loại vai trò.
4. **LangSmith (tùy chọn):** Tạo `LANGSMITH_API_KEY` nếu muốn theo dõi trace runtime và chạy các bộ đánh giá `eval:invented-paths` / `eval:roles`.

---

### Bước 3 — Xác nhận tài khoản AWS và danh tính CLI

**Mục tiêu**

Chọn Region triển khai và xác thực AWS CLI bằng IAM Identity Center (SSO) hoặc IAM role phù hợp trước khi tạo tài nguyên.

**Hướng dẫn**

1. Chọn một AWS Region thống nhất cho toàn bộ bài lab (mặc định trong repo là `us-east-1`). Trong các lệnh bên dưới, thay `<AWS_REGION>` bằng Region bạn chọn và `<ACCOUNT_ID>` bằng mã tài khoản AWS gồm 12 chữ số của bạn.
2. Cấu hình **AWS IAM Identity Center (SSO)** thay vì tạo access key dài hạn của Root hay IAM user trên máy cá nhân:

```bash
aws configure sso
aws sso login --profile cartograph-dev
export AWS_PROFILE=cartograph-dev
export AWS_REGION=us-east-1
```

3. Lấy và xuất biến `ACCOUNT_ID` để dùng cho các lệnh sau:

```bash
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "Account ID: $ACCOUNT_ID | Region: $AWS_REGION"
```

{{% notice warning %}}
Không sử dụng AWS Root Account cho các thao tác hàng ngày và tuyệt đối không commit `.env`, `.env.local` hoặc khóa AWS lên Git.
{{% /notice %}}

**Kiểm tra**

```bash
aws sts get-caller-identity
```

Kết quả mong đợi: Trả về JSON gồm `UserId`, `Account` và `Arn` đúng với role SSO hoặc danh tính IAM bạn vừa đăng nhập.

---

### Bước 4 — Clone repository và cài đặt thư viện

**Mục tiêu**

Tải mã nguồn Cartograph và cài đặt toàn bộ dependencies theo cấu hình workspace `pnpm`.

**Hướng dẫn**

```bash
git clone https://github.com/MinhHieu2112/Cartograph.git
cd Cartograph
pnpm install --frozen-lockfile
```

Sao chép các tệp mẫu biến môi trường để chuẩn bị cấu hình ở Bước 5 và Mô-đun 5:

```bash
cp .env.example .env.local
cp cartograph-agent/.env.example cartograph-agent/.env
```

**Kiểm tra**

```bash
pnpm --filter cartograph-agent install
pnpm parser:build && pnpm parser:check-deps
```

Kết quả mong đợi: Cài đặt hoàn tất và script kiểm tra ranh giới phụ thuộc của `parser/` trả về mã thoát `0`.

---

### Bước 5 — Bảng tra cứu biến môi trường

**Mục tiêu**

Đối chiếu từng biến môi trường trong `.env.example`, `cartograph-agent/.env.example` và mã nguồn với nơi lấy giá trị và thành phần sử dụng.

#### Biến môi trường của Web & Worker (`.env.example`)

| Biến môi trường | Nơi lấy giá trị | Thành phần sử dụng |
| --- | --- | --- |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` | Đường dẫn cố định (`/sign-in`, `/sign-up`, `/dashboard`) | `cartograph-web` |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk Dashboard → **API Keys** | `cartograph-web` (build + runtime) |
| `CLERK_SECRET_KEY` | Clerk Dashboard → **API Keys** | `cartograph-web` |
| `CLERK_WEBHOOK_SIGNING_SECRET` | Clerk Dashboard → **Webhooks** | `cartograph-web` (`/api/webhooks/clerk`) |
| `CLERK_DEFAULT_ADMIN_USER_ID` | Clerk Dashboard → **Users** (ID quản trị dự phòng) | `cartograph-web` (`/api/webhooks/supabase`) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → **Project Settings → API** | `cartograph-web`, `lambda/parse-worker.ts` |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase → **Project Settings → API** | `cartograph-web` |
| `SUPABASE_SECRET_KEY` | Supabase → **Project Settings → API** | `cartograph-web`, `lambda/parse-worker.ts` |
| `SUPABASE_JWT_SECRET` | Supabase → **Project Settings → API → JWT Settings** | `cartograph-web` (`mintAgentCredential`) |
| `SUPABASE_WEBHOOK_SECRET` | Chuỗi bí mật tự tạo cho Supabase Database Webhooks (`x-webhook-secret`) | `cartograph-web` (`/api/webhooks/supabase`) |
| `GOOGLE_API_KEY` | Google AI Studio | `cartograph-web`, `cartograph-agent`, `lambda` (nếu chạy phân loại AI) |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` | OpenAI / Anthropic Console (nhà cung cấp tùy chọn) | `cartograph-web` (`lib/ai/client.ts`) |
| `LANGSMITH_API_KEY`, `LANGSMITH_ENDPOINT`, `LANGSMITH_PROJECT`, `LANGSMITH_TRACING` | LangSmith → **Settings → API Keys** (tùy chọn) | `cartograph-web`, `cartograph-agent` |
| `CARTOGRAPH_AGENT_URL` | ALB DNS URL (ví dụ `http://<ALB_DNS>`) hoặc `http://localhost:2024` | `cartograph-web` (`/api/analyses/[id]/ask`) |
| `CARTOGRAPH_APP_URL` | URL công khai của `cartograph-web` (làm callback URL cho `/api/agent/*`) | `cartograph-web` → `cartograph-agent` |
| `INTERNAL_API_SECRET` | Chuỗi bí mật tự tạo gửi qua header `X-Internal-Secret` | `cartograph-web` (kiểm soát ở tầng biên/WAF) |
| `ANALYSIS_SQS_QUEUE_URL` | Amazon SQS Console / CLI (Mục `3.3`) | `cartograph-web` (`lib/aws/sqs.ts`) |
| `CARTOGRAPH_S3_CACHE_BUCKET` | Amazon S3 Console / CLI (Mục `3.1`) | `cartograph-web`, `lambda/parse-worker.ts` |
| `AWS_REGION` | Region AWS triển khai (ví dụ `us-east-1`) | `cartograph-web`, `lambda`, `cartograph-agent` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Để trống trên ECS/Lambda để dùng IAM Role; điền khi test AWS từ máy cá nhân | `cartograph-web`, `cartograph-agent` |
| `AWS_ENDPOINT_URL_SQS`, `AWS_ENDPOINT_URL_S3` | Endpoint giả lập cục bộ (để trống khi chạy AWS thật) | Môi trường giả lập cục bộ |

#### Biến môi trường của Agent (`cartograph-agent/.env.example`)

| Biến môi trường | Nơi lấy giá trị | Thành phần sử dụng |
| --- | --- | --- |
| `GOOGLE_API_KEY` | Google AI Studio | `cartograph-agent` (`ChatGoogle`) |
| `CARTOGRAPH_MODEL` | Mặc định `gemini-3.5-flash-lite` | `cartograph-agent` |
| `CARTOGRAPH_API_URL` | URL dự phòng của `cartograph-web` (bị ghi đè bởi `CARTOGRAPH_APP_URL` theo từng lượt chạy) | `cartograph-agent` (`analysis-client.ts`) |
| `LANGSMITH_API_KEY`, `LANGSMITH_ENDPOINT`, `LANGSMITH_PROJECT`, `LANGSMITH_TRACING` | LangSmith (tùy chọn) | `cartograph-agent` |
| `DYNAMODB_CHECKPOINTS_TABLE` | Amazon DynamoDB Console / CLI (Mục `3.2`, ví dụ `cartograph-checkpoints`) | `cartograph-agent` (`DynamoDBCheckpointSaver`) |
| `DYNAMODB_CHECKPOINT_TTL_DAYS` | Số ngày lưu giữ (mặc định `30`) | `cartograph-agent` |
| `AWS_REGION` | Region AWS triển khai (ví dụ `us-east-1`) | `cartograph-agent` |

{{% notice tip %}}
**Lưu ý về biến môi trường của `DELETE /api/analyses/[id]`:** Trong `app/api/analyses/[id]/route.ts`, API xóa đọc `CARTOGRAPH_S3_BUCKET` (tiền tố `analyses/<id>/`) và `CARTOGRAPH_DDB_TABLE` (khóa `analysisId`). Trong khi đó, cache tarball (`lib/aws/s3.ts`) dùng `CARTOGRAPH_S3_CACHE_BUCKET` và checkpoint của agent (`cartograph-agent`) dùng `DYNAMODB_CHECKPOINTS_TABLE` (`thread_id` + `checkpoint_id`). Mục `5.2.5` sẽ hướng dẫn kiểm tra chi tiết hành vi này.
{{% /notice %}}
