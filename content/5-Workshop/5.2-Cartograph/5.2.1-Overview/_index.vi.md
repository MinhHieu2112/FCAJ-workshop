---
title: "Tổng quan"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### Giới thiệu

**Cartograph** chuyển đổi các repository TypeScript và JavaScript công khai trên GitHub thành đồ thị phụ thuộc tương tác và cung cấp trợ lý hỏi đáp mã nguồn gắn chặt với dữ liệu Abstract Syntax Tree (AST) đã phân tích. Thay vì để LLM suy đoán cấu trúc liên kết giữa các file, Cartograph tính toán tất định từng node, cạnh import, vùng ảnh hưởng (blast radius) và đường đi ngắn nhất từ phân tích tĩnh, còn tầng AI đảm nhiệm việc tóm tắt và truy vấn trên dữ liệu đồ thị đã kiểm chứng.

---

### Các thành phần chính

- **Frontend & web API (`cartograph-web`):** Xây dựng với **Next.js 16** (App Router), **TypeScript 5**, **Tailwind CSS v4**, **React Flow (`@xyflow/react`)** và **`@dagrejs/dagre`** để gom thư mục tất định và bố cục đồ thị từ trái sang phải.
- **Xác thực & đa tenant:** **Clerk** quản lý phiên đăng nhập, tổ chức (Organizations) và JWT claim, đồng bộ hai chiều với **Supabase** qua webhook.
- **Cơ sở dữ liệu & tiến độ thời gian thực:** **Supabase (PostgreSQL)** lưu trữ `projects`, `analyses`, `files`, `edges`, `routes`, `explanations` và `file_roles` được bảo vệ bằng Row-Level Security (`org_id = auth.jwt() ->> 'org_id'`), đồng thời phát tiến độ qua **Supabase Realtime**.
- **Phân tích mã nguồn tĩnh (`parser/`):** Gói parser độc lập sử dụng trực tiếp **TypeScript Compiler API (`typescript`)** (`ts.createSourceFile`) kèm framework adapter cho **Next.js**, **NestJS**, **Express** và **React**. 
- **AI Agent (`cartograph-agent`):** Dịch vụ HTTP + SSE chạy **Node.js / TypeScript** độc lập (`cartograph-agent/src/server.ts` tại cổng `2024`) dùng **LangGraph (`@langchain/langgraph`)** và **`deepagents`**, bị giới hạn trong 7 tool chỉ đọc `/api/agent/*`. 
- **Lưu trữ trạng thái hội thoại:** **Amazon DynamoDB** (`DynamoDBCheckpointSaver`) lưu checkpoint và pending writes của các phiên LangGraph nhiều lượt giữa nhiều task ECS Fargate thông qua client AWS SigV4 không phụ thuộc ngoài.
- **Pipeline xử lý bất đồng bộ:** **Amazon SQS**, **AWS Lambda** (`lambda/parse-worker.ts`) và **Amazon S3** (cache tarball theo commit SHA) tách tác vụ clone và phân tích mã nguồn nặng khỏi vòng đời request Next.js.
- **Triển khai container & CI/CD:** **Amazon ECR**, **Amazon ECS Fargate (`linux/arm64`)**, **Application Load Balancer (ALB)** và **GitHub Actions** (`.github/workflows/deploy-agent.yml`).

---

### Kiến trúc hệ thống

![Sơ đồ kiến trúc hệ thống Cartograph trên AWS](/images/Cartograph/2-Proposal/Cartograph_architecture.png)

---

### Luồng dữ liệu

#### 1. Luồng phân tích repository (xử lý bất đồng bộ)

1. Người dùng đã đăng nhập gửi URL repository GitHub công khai trên dashboard, gọi `POST /api/analyses`.
2. Next.js gọi `prepareAnalysisRun` để kiểm tra quyền tổ chức Clerk và tạo bản ghi trong bảng `analyses` trên Supabase.
3. `dispatchAnalysisExecution` kiểm tra biến `ANALYSIS_SQS_QUEUE_URL`. Nếu được cấu hình, hệ thống gửi message (`analysisId`, `projectId`, `orgId`, `parsedUrl`) vào **Amazon SQS**; nếu chưa, hệ thống fallback về chạy nền cục bộ qua `after()`.
4. **AWS Lambda** (`lambda/parse-worker.ts`) nhận message từ SQS, lấy metadata và commit SHA từ GitHub, kiểm tra cache tarball tại **Amazon S3** (`CARTOGRAPH_S3_CACHE_BUCKET`, khóa `tarballs/<owner>/<repo>/<commitHash>.tar.gz`), tải từ GitHub nếu cache miss, phân tích AST và ghi `files`, `edges`, `routes`, `coverage` vào **Supabase**.
5. Trigger PostgreSQL phát chuyển trạng thái (`fetch -> select -> parse -> store`) qua **Supabase Realtime** về trình duyệt để hiển thị bản đồ trên React Flow.

#### 2. Luồng hỏi đáp AI (Ask pane)

1. Khi người dùng đặt câu hỏi trên một bản phân tích đã hoàn tất, trình duyệt gọi `POST /api/analyses/[id]/ask`.
2. Next.js xác thực quyền sở hữu và cấp token HS256 ngắn hạn (`mintAgentCredential`, scope `agent:read`) ký bằng `SUPABASE_JWT_SECRET`.
3. Next.js chuyển tiếp câu hỏi và `analysisCredential` (gắn header `X-User-Id` và `X-Internal-Secret`) qua **ALB** tới **`cartograph-agent`** trên **ECS Fargate**.
4. `cartograph-agent` đọc trạng thái hội thoại từ **Amazon DynamoDB** (`DYNAMODB_CHECKPOINTS_TABLE`), gọi 7 tool chỉ đọc tới `/api/agent/*` trên `cartograph-web`, stream các sự kiện SSE (`thread`, `tool_start`, `tool_end`, `text`, `done`) về giao diện và lưu checkpoint mới vào DynamoDB.

---

### Kết quả đạt được sau workshop

Khi hoàn thành từ mục `5.2.2` đến `5.2.6`, bạn sẽ:

- Chuẩn bị đầy đủ dịch vụ bên thứ ba (**Clerk**, **Supabase**, **Google Gemini**, tùy chọn **LangSmith**) và công cụ phát triển cục bộ.
- Khởi tạo và cấu hình **Amazon S3**, **Amazon DynamoDB**, **Amazon SQS**, **AWS Lambda**, **Amazon ECR**, **Application Load Balancer** và **Amazon ECS Fargate (`linux/arm64`)**.
- Thiết lập GitHub Actions tự động build và triển khai `cartograph-agent` lên ECS Fargate.
- Kết nối ứng dụng Next.js với hạ tầng AWS, thực hiện 4 kịch bản kiểm thử end-to-end và dọn dẹp tài nguyên an toàn.
