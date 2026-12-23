---
title: "Cartograph"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

### 1. Đặt vấn đề

Các nhóm kỹ thuật hiện nay ngày càng triển khai nhiều mã nguồn được tạo qua các phiên làm việc với AI mà không ai đọc lại toàn bộ từ đầu đến cuối. Theo thời gian, repository tích tụ các cấu trúc phụ thuộc phức tạp: nhiều tầng barrel re-export, các module tiện ích có mức độ phụ thuộc chéo cao và các thành phần bị bỏ quên.

Các hạn chế chính bao gồm:
- **Khó nắm bắt cấu trúc khi quy mô tăng:** Việc tự trả lời các câu hỏi cấu trúc (*file này import gì, file nào phụ thuộc vào nó, thay đổi sẽ làm hỏng phần nào*) trở nên bất khả thi khi dự án vượt quá vài chục file.
- **Bản đồ chỉ dựa trên AI thiếu độ tin cậy:** Việc giao toàn bộ repository cho LLM suy đoán cấu trúc thường sinh ra cạnh phụ thuộc giả hoặc bỏ sót import, không đủ tin cậy để làm cơ sở refactor.
- **Thiếu ngữ cảnh dùng chung theo tổ chức:** Các sơ đồ phân tích cục bộ khó chia sẻ và đồng bộ; các thành viên mới cần một bản đồ phụ thuộc lưu trữ bền vững theo từng tổ chức thay vì tự phân tích lại từ đầu.

---

### 2. Giải pháp

**Cartograph** là nền tảng phân tích mã nguồn được xây dựng theo **nguyên tắc deterministic-first**: mọi node, cạnh phụ thuộc, vùng ảnh hưởng (blast radius) và đường đi ngắn nhất đều được trích xuất từ phân tích cú pháp tĩnh Abstract Syntax Tree (AST) bằng `ts-morph`, trong khi AI chỉ đóng vai trò giải thích và truy vấn dựa trên dữ liệu đồ thị đã được kiểm chứng.

Các chức năng chính bao gồm:
- **Phân tích AST tất định & báo cáo coverage:** Gói parser `ts-morph` độc lập quét các repository TypeScript/JavaScript công khai, phân giải relative import, `tsconfig` alias, monorepo workspace, ánh xạ ESM `.js` sang `.ts`, re-export, dynamic `import()`, `require()` và phân loại `type-only` edge, đồng thời báo cáo rõ tỷ lệ và lý do các import chưa phân giải được.
- **Canvas đồ thị phụ thuộc tương tác:** Giao diện workspace 3 cột dùng React Flow (`@xyflow/react`) và `@dagrejs/dagre`, hỗ trợ gom thư mục tất định, nối cạnh theo từng dòng file, làm nổi bật khi chọn, tìm kiếm nhanh `⌘K` phía client và liên kết trực tiếp tới đúng dòng code trên GitHub (`commitHash#L{line}`).
- **Tính toán đồ thị thuần túy & truy vết blast radius:** Tính toán tức thì phía client các chỉ số fan-in/fan-out, phát hiện chu trình, vùng ảnh hưởng N-hop và đường đi ngắn nhất bằng BFS (`A → … → B`).
- **Framework adapters tách biệt:** Hỗ trợ các adapter cho Next.js, NestJS, React và Express nhằm phân loại vai trò file và trích xuất route cụ thể mà không làm lẫn logic framework vào lõi parser.
- **Giải thích AI có kiểm chứng & LangGraph agent:** Giải thích file/thư mục và phân loại vai trò có lưu cache trên Supabase và theo dõi qua LangSmith, kết hợp với dịch vụ LangGraph deep agent (`cartograph-agent`) giới hạn trong 7 tool chỉ đọc và bộ đánh giá chống suy diễn đường dẫn file.
- **Không gian làm việc đa tenant & xử lý bất đồng bộ trên AWS:** Phân quyền theo tổ chức bằng Clerk Organizations đồng bộ với Supabase PostgreSQL RLS, cùng pipeline tách tác vụ nặng sang SQS + Lambda worker và cache S3.

---

### 3. Các công nghệ sử dụng

- **Frontend & Web Runtime:** Next.js 16 (App Router, Server Actions), TypeScript 5, Tailwind CSS v4, React Flow (`@xyflow/react`) và `@dagrejs/dagre`.
- **Phân tích mã nguồn tĩnh:** Gói parser AST độc lập dựa trên `ts-morph`, kèm kiểm tra ranh giới phụ thuộc (`parser/check-deps.ts`) và các framework adapter.
- **AI & Điều phối Agent:** LangGraph (`cartograph-agent` đóng gói Docker `linux/arm64`), LangSmith (trace thực thi và bộ đánh giá eval), cùng client SDK của Gemini / OpenAI / Anthropic với phiên bản model cố định.
- **Xác thực & Cơ sở dữ liệu:** Clerk (Organizations, session JWT claim, webhook) và Supabase PostgreSQL áp dụng Row-Level Security (RLS) kết hợp Supabase Realtime.
- **Hạ tầng đám mây AWS:** Amazon ECS Fargate (ARM64), Amazon ECR, Application Load Balancer (ALB), AWS WAF, Amazon SQS, AWS Lambda, Amazon S3, Amazon DynamoDB, VPC Gateway Endpoint, IAM, SSM Parameter Store, AWS KMS, Amazon CloudWatch và AWS Budget.
- **CI/CD & DevOps:** Multi-stage Docker build `linux/arm64`, GitHub Actions (QEMU/Buildx → Amazon ECR → ECS Fargate), Vercel và CodeRabbit.

---

### 4. Kiến trúc hạ tầng

Cartograph áp dụng kiến trúc lai tách biệt giữa frontend tương tác trên Vercel với tầng thực thi AI Agent container hóa và xử lý phân tích bất đồng bộ trong AWS VPC Multi-AZ:

- **Frontend (Vercel) & Dịch vụ ngoài:** Ứng dụng Next.js 16 trên Vercel giao tiếp với **Clerk** (xác thực, tổ chức, JWT), **Supabase** (PostgreSQL + RLS + Realtime) và **LangSmith** (trace), đồng thời proxy các request AI Agent kèm header `X-Internal-Secret` và `X-User-Id`.
- **Tầng bảo vệ biên & Cân bằng tải:** **AWS WAF** lọc truy cập trực tiếp và giới hạn lưu lượng trước khi đưa traffic qua **Internet Gateway** vào **Application Load Balancer (ALB)** trải ngang hai Availability Zone.
- **Tầng Compute (Public Subnet trên 2 AZ):** **Amazon ECS Fargate** (`linux/arm64`) chạy các task `cartograph-agent` tại AZ 1 và AZ 2 để phục vụ kết nối SSE streaming.
- **Xử lý bất đồng bộ & Lưu trữ:** **Amazon SQS** đẩy tác vụ clone và phân tích mã nguồn nặng sang **AWS Lambda** worker (`lambda/parse-worker.ts`). **VPC Gateway Endpoint** kết nối nội bộ riêng tư tới **Amazon S3** (lưu tarball mã nguồn và JSON đồ thị AST) và **Amazon DynamoDB** (lưu metadata và checkpoint hội thoại LangGraph).
- **Bảo mật & Giám sát:** **IAM**, **SSM Parameter Store** và **AWS KMS** quản lý quyền và bí mật; **Amazon CloudWatch** và **AWS Budget** giám sát vận hành và cảnh báo chi phí.

Sơ đồ kiến trúc tổng thể:

![Sơ đồ kiến trúc hệ thống Cartograph trên AWS](/images/Cartograph/Cartograph_architecture.png)

---

### 5. Chi phí dự kiến

Kiến trúc hệ thống được thiết kế theo hướng kiểm soát chi phí vận hành trong phạm vi AWS Free Tier và AWS Credits:
![Estimated cost](/images/Cartograph/Cartograph_cost.png)
- **Tối ưu compute với `linux/arm64`:** Đóng gói `cartograph-agent` và web runtime theo kiến trúc `linux/arm64` để tận dụng hiệu năng/chi phí của AWS Graviton trên ECS Fargate và AWS Lambda.
- **Kết nối lưu trữ nội bộ không qua NAT Gateway:** Sử dụng **VPC Gateway Endpoint** cho Amazon S3 và DynamoDB giúp truy xuất dữ liệu qua mạng nội bộ AWS mà không phát sinh phí theo giờ và phí lưu lượng của NAT Gateway.
- **Xử lý theo sự kiện (event-driven):** Tách tác vụ phân tích AST sang **Amazon SQS + AWS Lambda** giúp chỉ tính phí theo từng lượt thực thi thay vì duy trì máy chủ cấu hình cao chạy liên tục.
- **Cache đa tầng:** Cache tarball repository trên Amazon S3, LRU context cache trong bộ nhớ phía server và cache giải thích AI trên Supabase giúp giảm tải gọi GitHub, giảm truy vấn lặp lại lên CSDL và tránh gọi lại LLM trùng lặp.
- **Giám sát ngân sách:** Tích hợp **AWS Budget** cảnh báo chi phí và **Amazon CloudWatch** theo dõi tài nguyên sử dụng.

---

### 6. Demo

Ứng dụng thực tế đã được triển khai hoàn chỉnh trên môi trường production và sẵn sàng truy cập trải nghiệm:

- Đường dẫn ứng dụng thực tế (Production App): [https://cartograph-web.vercel.app/](https://cartograph-web.vercel.app/)

Hình ảnh minh họa chức năng hệ thống:

![Dashboard phân tích](/images/Cartograph/Cartograph_demo.png)
