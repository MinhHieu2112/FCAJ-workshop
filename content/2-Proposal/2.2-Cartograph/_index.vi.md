---
title: "Cartograph"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 2.2. </b> "
---

### 1. Đặt vấn đề

Khi một dự án TypeScript hoặc JavaScript vượt quá vài chục file—đặc biệt là khi nhiều đoạn mã được tạo qua các phiên làm việc với AI—rất khó để một lập trình viên nhớ hết toàn bộ cấu trúc phụ thuộc. Để trả lời những câu hỏi cơ bản như file này import gì, sửa module này thì phần nào bị ảnh hưởng hay tại sao file A lại kéo theo file B, người đọc thường phải dò thủ công qua nhiều lớp re-export `index.ts`.

Việc giao thẳng toàn bộ codebase cho LLM tóm tắt cũng không giải quyết được vấn đề. Nếu không có phân tích tĩnh làm nền, model rất dễ bỏ sót alias import hoặc tự suy ra các liên kết không có thật; một sơ đồ chỉ đúng phần lớn nhưng không biết sai ở đâu thì không thể dùng để refactor. Ngoài ra, sơ đồ tạo cục bộ trên máy cá nhân khó dùng chung khi thành viên mới tham gia vào dự án của nhóm.

---

### 2. Giải pháp

Cartograph dựng bản đồ phụ thuộc trực tiếp từ phân tích cú pháp tĩnh và chỉ dùng AI để giải thích hoặc trả lời câu hỏi dựa trên dữ liệu đồ thị đã kiểm chứng. Mọi node, cạnh phụ thuộc, vùng ảnh hưởng (blast radius) và đường đi ngắn nhất đều được tính từ mã nguồn thật thay vì để mô hình đoán.

Các chức năng chính:
- **Parser TypeScript AST độc lập:** Quét các repository TypeScript/JavaScript công khai trên GitHub, phân giải relative import, `tsconfig` path alias (`extends` và `references`), monorepo workspace, ánh xạ ESM `.js` sang `.ts`, re-export, dynamic `import()`, `require()` và `type-only` import, đồng thời báo cáo rõ tỷ lệ và lý do các import chưa phân giải được.
- **Giao diện khám phá đồ thị:** Gom thư mục tất định từ cấp sâu nhất lên trên rồi dựng bản đồ tương tác bằng React Flow (`@xyflow/react`) và `@dagrejs/dagre`, hỗ trợ mở rộng từng thư mục, tìm kiếm nhanh `⌘K` phía client và mở thẳng tới đúng dòng code trên GitHub (`commitHash#L{line}`).
- **Tính toán đồ thị trực tiếp trên trình duyệt:** Tính fan-in/fan-out, phát hiện chu trình, vùng ảnh hưởng N-hop và đường đi ngắn nhất theo BFS (`A → … → B`) ngay trên dữ liệu đã tải.
- **Tách riêng quy ước framework bằng adapter:** Tách logic nhận diện Next.js, NestJS, React và Express sang các adapter riêng để không làm rối lõi parser.
- **Giải thích AI và agent Q&A có kiểm chứng:** Lưu cache phần giải thích và phân loại vai trò kèm trace trên LangSmith, kết hợp với dịch vụ LangGraph agent (`cartograph-agent`) chỉ được phép gọi 7 endpoint `/api/agent/*` chỉ đọc và có bước kiểm tra chống bịa đường dẫn file.
- **Phân quyền theo tổ chức:** Quản lý workspace bằng Clerk Organizations và cô lập dữ liệu ở tầng PostgreSQL thông qua Supabase Row-Level Security (RLS).

---

### 3. Các công nghệ sử dụng

- **Frontend và web API:** Next.js 16 (App Router, Server Actions), TypeScript 5, Tailwind CSS v4, React Flow (`@xyflow/react`) và `@dagrejs/dagre`.
- **Phân tích mã nguồn tĩnh:** Gói `parser/` độc lập dùng trực tiếp TypeScript Compiler API (`typescript`), có script kiểm tra ranh giới phụ thuộc (`parser/check-deps.ts`) và bộ framework adapter.
- **AI và đánh giá:** LangGraph (`cartograph-agent` chạy trên Node.js), `deepagents`, LangSmith (tracing và offline eval) cùng client cố định phiên bản model cho Gemini, OpenAI và Anthropic.
- **Xác thực và cơ sở dữ liệu:** Clerk (Organizations, JWT claim, webhook) và Supabase PostgreSQL áp dụng RLS cùng Supabase Realtime.
- **Hạ tầng AWS và CI/CD:** Amazon ECS Fargate (`linux/arm64`), Amazon ECR, Application Load Balancer (ALB), AWS WAF, Amazon SQS, AWS Lambda, Amazon S3, Amazon DynamoDB, VPC Gateway Endpoint, IAM, SSM Parameter Store, AWS KMS, Amazon CloudWatch, AWS Budget, GitHub Actions và Vercel.

---

### 4. Kiến trúc hạ tầng

Cartograph tách phần web tương tác trên Vercel khỏi tác vụ phân tích mã nguồn nặng và dịch vụ streaming agent chạy trong VPC Multi-AZ trên AWS.

Ứng dụng Next.js 16 trên Vercel xử lý đăng nhập Clerk, truy vấn Supabase (theo RLS) và gửi trace về LangSmith. Khi người dùng đặt câu hỏi trong Ask pane, Next.js ký một token HS256 ngắn hạn giới hạn đúng theo `analysis_id` và `org_id`, rồi chuyển tiếp request kèm header `X-Internal-Secret` và `X-User-Id` qua AWS WAF và Application Load Balancer (ALB) trải trên hai Availability Zone tới các task `cartograph-agent` chạy trên Amazon ECS Fargate (`linux/arm64`).

Để container Fargate không giữ trạng thái trong RAM khi chạy trên nhiều AZ, `cartograph-agent` lưu checkpoint hội thoại vào Amazon DynamoDB (khóa `thread_id` và `checkpoint_id`, tự hết hạn sau 30 ngày qua TTL). Các tác vụ clone và phân tích AST nặng được đẩy qua Amazon SQS cho AWS Lambda worker (`lambda/parse-worker.ts`), còn tarball mã nguồn được cache trên Amazon S3 và truy cập nội bộ qua VPC Gateway Endpoint.

![Sơ đồ kiến trúc hệ thống Cartograph trên AWS](/images/Cartograph/2-Proposal/Cartograph_architecture.png)

---

### 5. Chi phí dự kiến

Theo biểu đồ AWS Cost Explorer ghi nhận trong tháng 12/2026 khi thử nghiệm và triển khai, tổng chi phí AWS thực tế là **$10.64**:

![Chi phí ước tính trên AWS](/images/Cartograph/2-Proposal/Cartograph_cost.png)

Phần lớn chi phí đến từ các thành phần mạng và cân bằng tải chạy thường trực: Elastic Load Balancing ($4.12), VPC ($2.85), Amazon ECS ($2.22) và AWS WAF ($1.17), trong khi Amazon ECR và Amazon S3 đều ở mức $0.00.

Để giữ chi phí ở mức thấp, hệ thống áp dụng một số lựa chọn thực tế:
- **Đóng gói `linux/arm64`:** Cả `cartograph-web`, `cartograph-agent` và Lambda worker đều chạy kiến trúc `arm64` để tận dụng đơn giá AWS Graviton.
- **Dùng VPC Gateway Endpoint cho S3 và DynamoDB:** Truy cập dữ liệu nội bộ qua mạng AWS mà không cần dựng NAT Gateway tốn phí theo giờ.
- **SQS + Lambda kết hợp cache nhiều tầng:** Tác vụ phân tích nặng chỉ chạy theo sự kiện khi có yêu cầu thay vì giữ máy chủ chạy liên tục; song song đó, cache tarball trên S3, LRU cache phía server và cache câu trả lời AI trên Supabase giúp tránh tải lại GitHub, giảm truy vấn lặp lên DB và không gọi model trùng lặp.

---

### 6. Demo

Ứng dụng đã được triển khai trực tuyến:

- Đường dẫn ứng dụng thực tế: [https://cartograph-web.vercel.app/](https://cartograph-web.vercel.app/)

Ảnh minh họa giao diện:
![Giao diện phân tích phụ thuộc Cartograph](/images/Cartograph/2-Proposal/Cartograph_demo.png)
