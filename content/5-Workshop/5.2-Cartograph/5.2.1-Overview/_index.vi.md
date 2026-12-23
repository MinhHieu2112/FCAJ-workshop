---
title: "Tổng quan"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### Cartograph giải quyết bài toán gì

**Cartograph** nhận vào một repository TypeScript hoặc JavaScript công khai trên GitHub, phân tích tĩnh toàn bộ file để dựng đồ thị phụ thuộc tương tác trên trình duyệt và cung cấp trợ lý hỏi đáp mã nguồn bám sát dữ liệu đồ thị đó. Thay vì để LLM đoán xem file nào gọi file nào, Cartograph tính toán tất định từng node, cạnh import, vùng ảnh hưởng (blast radius) và đường đi ngắn nhất từ Abstract Syntax Tree (AST) trước, rồi giới hạn AI chỉ được truy vấn và tổng hợp trên dữ liệu đã kiểm chứng.

---

### Các thành phần trong hệ thống

Hệ thống tách thành bốn lớp chạy độc lập để tác vụ parse mã nguồn nặng và phiên hỏi đáp có trạng thái không làm nghẽn web server Next.js:

- **Web app & API (`cartograph-web`):** Dùng **Next.js 16** (App Router), **TypeScript 5**, **Tailwind CSS v4**, **React Flow (`@xyflow/react`)** và **`@dagrejs/dagre`** để gom nhóm thư mục tất định và sắp xếp bố cục từ trái sang phải.
- **Xác thực & phân quyền tổ chức:** **Clerk** quản lý đăng nhập, organization và JWT claim, đồng bộ hai chiều với **Supabase** qua webhook.
- **Cơ sở dữ liệu & tiến độ thời gian thực:** **Supabase (PostgreSQL)** lưu `projects`, `analyses`, `files`, `edges`, `routes`, `explanations` và `file_roles` có Row-Level Security (`org_id = auth.jwt() ->> 'org_id'`), đồng thời đẩy trạng thái xử lý về trình duyệt qua **Supabase Realtime**.
- **Bộ phân tích mã nguồn (`parser/`):** Gói thư viện độc lập dùng trực tiếp **TypeScript Compiler API (`typescript`)** (`ts.createSourceFile`) với adapter cho **Next.js**, **NestJS**, **Express** và **React**.
- **AI Agent (`cartograph-agent`):** Máy chủ HTTP + SSE chạy **Node.js / TypeScript** độc lập (`cartograph-agent/src/server.ts`, cổng `2024`) dùng **LangGraph (`@langchain/langgraph`)** và **`deepagents`**, chỉ được phép gọi 7 endpoint đọc dữ liệu tại `/api/agent/*`.
- **Bộ nhớ hội thoại:** **Amazon DynamoDB** (`DynamoDBCheckpointSaver`) lưu checkpoint và pending writes cho các luồng LangGraph nhiều lượt giữa nhiều task ECS Fargate bằng client AWS SigV4 viết thuần không phụ thuộc SDK ngoài.
- **Pipeline phân tích bất đồng bộ:** **Amazon SQS**, **AWS Lambda** (`lambda/parse-worker.ts`) và **Amazon S3** (cache tarball theo commit SHA) tách việc tải và parse repository khỏi vòng đời request Next.js.
- **Triển khai container & CI/CD:** **Amazon ECR**, **Amazon ECS Fargate (`linux/arm64`)**, **Application Load Balancer (ALB)** và **GitHub Actions** (`.github/workflows/deploy-agent.yml`).

---

### Kiến trúc hệ thống

![Sơ đồ kiến trúc hệ thống Cartograph trên AWS](/images/Cartograph/2-Proposal/Cartograph_architecture.png)

---

### Hai luồng dữ liệu chính

#### 1. Phân tích repository (bất đồng bộ)

1. Người dùng đăng nhập và gửi URL repository GitHub công khai trên dashboard, kích hoạt `POST /api/analyses`.
2. Next.js chạy `prepareAnalysisRun` để xác nhận quyền tổ chức Clerk và tạo bản ghi mới trong bảng `analyses` của Supabase.
3. `dispatchAnalysisExecution` kiểm tra biến `ANALYSIS_SQS_QUEUE_URL`. Nếu đã cấu hình, route đẩy message (`analysisId`, `projectId`, `orgId`, `parsedUrl`) vào **Amazon SQS**; nếu chưa, hàm chạy fallback cục bộ qua `after()`.
4. **AWS Lambda** (`lambda/parse-worker.ts`) nhận message từ SQS, gọi GitHub lấy metadata và commit SHA, kiểm tra cache tarball trong **Amazon S3** (`CARTOGRAPH_S3_CACHE_BUCKET`, key `tarballs/<owner>/<repo>/<commitHash>.tar.gz`), chỉ tải từ GitHub khi cache miss, parse AST rồi ghi `files`, `edges`, `routes`, `coverage` vào **Supabase**.
5. Trigger trong PostgreSQL phát các mốc trạng thái (`fetch -> select -> parse -> store`) qua **Supabase Realtime** để giao diện cập nhật trực tiếp và vẽ đồ thị bằng React Flow.

#### 2. Hỏi đáp mã nguồn (Ask pane)

1. Khi người dùng đặt câu hỏi trên một bản phân tích đã hoàn tất, trình duyệt gửi request tới `POST /api/analyses/[id]/ask`.
2. Next.js kiểm tra quyền truy cập và tạo một token HS256 ngắn hạn (`mintAgentCredential`, scope `agent:read`) ký bằng `SUPABASE_JWT_SECRET`.
3. Next.js chuyển tiếp câu hỏi kèm `analysisCredential` (và các header `X-User-Id`, `X-Internal-Secret`) qua **ALB** tới **`cartograph-agent`** trên **ECS Fargate**.
4. `cartograph-agent` khôi phục lịch sử hội thoại từ **Amazon DynamoDB** (`DYNAMODB_CHECKPOINTS_TABLE`), gọi 7 tool chỉ đọc tới `/api/agent/*` trên `cartograph-web`, stream các sự kiện SSE (`thread`, `tool_start`, `tool_end`, `text`, `done`) về trình duyệt và lưu checkpoint mới vào DynamoDB.

---

### Những gì bạn sẽ hoàn thành

Sau khi đi hết các mục `5.2.2` đến `5.2.6`, bạn sẽ có:

- Tài khoản và cấu hình sẵn sàng cho **Clerk**, **Supabase**, **Google Gemini** và tùy chọn **LangSmith**.
- Toàn bộ hạ tầng gồm **Amazon S3**, **Amazon DynamoDB**, **Amazon SQS**, **AWS Lambda**, **Amazon ECR**, **Application Load Balancer** và **Amazon ECS Fargate (`linux/arm64`)** chạy thực tế trong tài khoản AWS.
- Pipeline GitHub Actions tự động build image `linux/arm64` và cập nhật ECS Fargate mỗi khi có thay đổi trong `cartograph-agent/`.
- Bộ 4 bước kiểm thử end-to-end từ đăng nhập, phân tích async, hỏi đáp agent có trạng thái đến xóa dữ liệu và dọn dẹp sạch tài nguyên AWS.
