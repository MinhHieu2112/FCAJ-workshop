---
title: "Chuẩn bị môi trường"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

Trước khi tạo bất kỳ tài nguyên nào trên AWS Console, hãy chuẩn bị sẵn bộ công cụ phát triển cục bộ, tài khoản dịch vụ bên thứ ba, phiên đăng nhập AWS CLI và các file biến môi trường.

---

### Bước 1 — Cài đặt công cụ cục bộ

Các Dockerfile của Cartograph build bằng `node:22-alpine` và chạy trên `node:20-alpine`, vì vậy máy bạn cần có **Node.js 20+** và **Git**. Tiếp theo, bật Corepack và kích hoạt **pnpm `11.1.1`** (khớp với `packageManager` trong `package.json`):

```bash
corepack enable
corepack prepare pnpm@11.1.1 --activate
```

Bạn cũng cần cài **Docker** (bật sẵn Docker Buildx nếu build chéo image `linux/arm64` từ máy x86_64) và **AWS CLI v2**. Cartograph viết hoàn toàn bằng TypeScript/Node.js nên bạn không cần cài Python hay `uv`.

Kiểm tra nhanh để chắc chắn cả bốn công cụ đều chạy được:

```bash
node -v
pnpm -v
docker buildx version
aws --version
```

---

### Bước 2 — Thiết lập các dịch vụ bên thứ ba

Cartograph sử dụng Clerk để xác thực, Supabase làm cơ sở dữ liệu và kênh Realtime, cùng Google Gemini cho phần hỏi đáp agent và giải thích mã nguồn:

1. **Clerk:** Tạo ứng dụng mới và bật **Organizations**. Lưu lại publishable key, secret key và thiết lập webhook đồng bộ organization (`CLERK_WEBHOOK_SIGNING_SECRET`).
2. **Supabase:** Tạo project và chạy toàn bộ SQL migration trong `supabase/migrations/` theo đúng thứ tự (`20261123000000_create_core_schema.sql` đến `20261211000000_idempotent_edges_routes_constraints.sql`). Trong **Project Settings → API**, lấy bốn giá trị:
   - Project URL (`NEXT_PUBLIC_SUPABASE_URL`)
   - Publishable / anon key (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`)
   - Service / secret key (`SUPABASE_SECRET_KEY`)
   - HS256 JWT Secret (`SUPABASE_JWT_SECRET`, nằm ở mục **JWT Settings**)
3. **Google Gemini (và các provider tùy chọn):** Tạo `GOOGLE_API_KEY` trên Google AI Studio cho `cartograph-agent` (mặc định dùng `gemini-3.5-flash-lite`). Nếu muốn dùng OpenAI hoặc Anthropic cho phần giải thích file và phân loại vai trò, hãy chuẩn bị thêm key tương ứng.
4. **LangSmith (tùy chọn):** Tạo `LANGSMITH_API_KEY` nếu bạn muốn xem trace runtime hoặc chạy hai bộ eval `eval:invented-paths` và `eval:roles`.

---

### Bước 3 — Xác thực AWS CLI và chọn Region

Chọn một AWS Region thống nhất cho toàn bộ bài lab—workflow CI/CD mặc định dùng `us-east-1`. Trong suốt tài liệu, hãy thay `<AWS_REGION>` bằng Region bạn chọn và `<ACCOUNT_ID>` bằng mã tài khoản AWS 12 chữ số của bạn.

Nên dùng **AWS IAM Identity Center (SSO)** hoặc IAM role tạm thời thay vì tạo access key dài hạn dưới máy cá nhân:

```bash
aws configure sso
aws sso login --profile cartograph-dev
export AWS_PROFILE=cartograph-dev
export AWS_REGION=us-east-1
```

Xuất biến `ACCOUNT_ID` và kiểm tra lại danh tính đang dùng trước khi tạo tài nguyên:

```bash
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "Account ID: $ACCOUNT_ID | Region: $AWS_REGION"
aws sts get-caller-identity
```

{{% notice warning %}}
Không dùng tài khoản AWS Root cho các thao tác hằng ngày, và tuyệt đối không commit `.env`, `.env.local` hay AWS access key lên Git.
{{% /notice %}}

---

### Bước 4 — Clone repository và kiểm tra workspace

Clone mã nguồn Cartograph, cài dependency đúng theo lockfile và sao chép các file mẫu biến môi trường:

```bash
git clone https://github.com/MinhHieu2112/Cartograph.git
cd Cartograph
pnpm install --frozen-lockfile

cp .env.example .env.local
cp cartograph-agent/.env.example cartograph-agent/.env
```

Cài dependency cho workspace `cartograph-agent` và xác nhận gói `parser` biên dịch thành công, không phụ thuộc ngược vào app:

```bash
pnpm --filter cartograph-agent install
pnpm parser:build && pnpm parser:check-deps
```

Cả hai lệnh cần thoát với mã `0`.

---

### Bước 5 — Bảng tra cứu biến môi trường

Giữ hai bảng dưới đây bên cạnh khi thực hiện mục `5.2.3`. Các biến trỏ tới tài nguyên AWS (`CARTOGRAPH_S3_CACHE_BUCKET`, `ANALYSIS_SQS_QUEUE_URL`, `CARTOGRAPH_AGENT_URL`) sẽ được điền ngay sau khi bạn tạo xong từng dịch vụ.

#### Biến môi trường của ứng dụng web và thành phần dùng chung (`.env.example`)

| Biến | Nơi lấy giá trị | Thành phần sử dụng |
| --- | --- | --- |
| `NEXT_PUBLIC_CLERK_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` | Đường dẫn cố định (`/sign-in`, `/sign-up`, `/dashboard`) | `cartograph-web` |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk Dashboard → **API Keys** | `cartograph-web` (build + runtime) |
| `CLERK_SECRET_KEY` | Clerk Dashboard → **API Keys** | `cartograph-web` |
| `CLERK_WEBHOOK_SIGNING_SECRET` | Clerk Dashboard → **Webhooks** | `cartograph-web` (`/api/webhooks/clerk`) |
| `CLERK_DEFAULT_ADMIN_USER_ID` | Clerk Dashboard → **Users** (ID người dùng dự phòng) | `cartograph-web` (`/api/webhooks/supabase`) |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → **Project Settings → API** | `cartograph-web`, `lambda/parse-worker.ts` |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase → **Project Settings → API** | `cartograph-web` |
| `SUPABASE_SECRET_KEY` | Supabase → **Project Settings → API** | `cartograph-web`, `lambda/parse-worker.ts` |
| `SUPABASE_JWT_SECRET` | Supabase → **Project Settings → API → JWT Settings** | `cartograph-web` (`mintAgentCredential`) |
| `SUPABASE_WEBHOOK_SECRET` | Chuỗi bí mật tự tạo cho Supabase DB Webhook (`x-webhook-secret`) | `cartograph-web` (`/api/webhooks/supabase`) |
| `GOOGLE_API_KEY` | Google AI Studio | `cartograph-web`, `cartograph-agent`, `lambda` (nếu chạy phân loại AI) |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` | OpenAI / Anthropic Console (tùy chọn thay thế) | `cartograph-web` (`lib/ai/client.ts`) |
| `LANGSMITH_API_KEY`, `LANGSMITH_ENDPOINT`, `LANGSMITH_PROJECT`, `LANGSMITH_TRACING` | LangSmith → **Settings → API Keys** (tùy chọn) | `cartograph-web`, `cartograph-agent` |
| `CARTOGRAPH_AGENT_URL` | Địa chỉ DNS của ALB (ví dụ `http://<ALB_DNS>`) hoặc `http://localhost:2024` | `cartograph-web` (`/api/analyses/[id]/ask`) |
| `CARTOGRAPH_APP_URL` | URL công khai của `cartograph-web` (truyền cho agent gọi ngược `/api/agent/*`) | `cartograph-web` → `cartograph-agent` |
| `INTERNAL_API_SECRET` | Chuỗi bí mật tự tạo gửi qua header `X-Internal-Secret` | `cartograph-web` (tùy chọn kiểm tra ở WAF/ALB) |
| `ANALYSIS_SQS_QUEUE_URL` | Amazon SQS Console / CLI (mục `3.3`) | `cartograph-web` (`lib/aws/sqs.ts`) |
| `CARTOGRAPH_S3_CACHE_BUCKET` | Amazon S3 Console / CLI (mục `3.1`) | `cartograph-web`, `lambda/parse-worker.ts` |
| `AWS_REGION` | AWS Region sử dụng (ví dụ `us-east-1`) | `cartograph-web`, `lambda`, `cartograph-agent` |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Để trống trên ECS/Lambda để dùng IAM Role; điền khi thử nghiệm từ localhost | `cartograph-web`, `cartograph-agent` |
| `AWS_ENDPOINT_URL_SQS`, `AWS_ENDPOINT_URL_S3` | Chỉ dùng khi giả lập endpoint cục bộ (để trống khi chạy AWS thật) | Môi trường giả lập AWS |

#### Biến môi trường riêng của Agent (`cartograph-agent/.env.example`)

| Biến | Nơi lấy giá trị | Thành phần sử dụng |
| --- | --- | --- |
| `GOOGLE_API_KEY` | Google AI Studio | `cartograph-agent` (`ChatGoogle`) |
| `CARTOGRAPH_MODEL` | Mặc định `gemini-3.5-flash-lite` | `cartograph-agent` |
| `CARTOGRAPH_API_URL` | URL dự phòng của `cartograph-web` (bị ghi đè theo từng request bởi `CARTOGRAPH_APP_URL`) | `cartograph-agent` (`analysis-client.ts`) |
| `LANGSMITH_API_KEY`, `LANGSMITH_ENDPOINT`, `LANGSMITH_PROJECT`, `LANGSMITH_TRACING` | LangSmith (tùy chọn) | `cartograph-agent` |
| `DYNAMODB_CHECKPOINTS_TABLE` | Amazon DynamoDB Console / CLI (mục `3.2`, ví dụ `cartograph-checkpoints`) | `cartograph-agent` (`DynamoDBCheckpointSaver`) |
| `DYNAMODB_CHECKPOINT_TTL_DAYS` | Số ngày giữ checkpoint (mặc định `30`) | `cartograph-agent` |
| `AWS_REGION` | AWS Region sử dụng (ví dụ `us-east-1`) | `cartograph-agent` |

{{% notice tip %}}
**Lưu ý về biến xóa dữ liệu (`DELETE /api/analyses/[id]`):** Trong `app/api/analyses/[id]/route.ts`, thao tác dọn dẹp best-effort đọc `CARTOGRAPH_S3_BUCKET` (tiền tố `analyses/<id>/`) và `CARTOGRAPH_DDB_TABLE` (khóa `analysisId`). Trong khi đó, cache tarball (`lib/aws/s3.ts`) dùng `CARTOGRAPH_S3_CACHE_BUCKET` và checkpoint agent (`cartograph-agent`) dùng `DYNAMODB_CHECKPOINTS_TABLE` (`thread_id` + `checkpoint_id`). Mục `5.2.5` sẽ kiểm tra kỹ phần này.
{{% /notice %}}
