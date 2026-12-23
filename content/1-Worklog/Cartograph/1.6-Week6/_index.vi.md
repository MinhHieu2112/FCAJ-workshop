---
title: "Nhật ký tuần 6"
date: 2026-12-07
weight: 6
chapter: false
pre: " <b> 1.2.6. </b> "
---

### Mục tiêu tuần 6:

* Đóng gói Docker kiến trúc `linux/arm64` cho ứng dụng web Next.js và dịch vụ LangGraph agent, đồng thời hoàn thiện giao diện monochrome.
* Nâng cấp parser và tầng truy vấn với phân loại `type-only` edge, bộ phân giải monorepo, LRU context cache phía server, command palette (`⌘K`), tìm đường đi ngắn nhất bằng BFS và link tới dòng code GitHub.
* Soạn tài liệu kiến trúc AWS Multi-AZ và triển khai `DynamoDBCheckpointer`, bộ ký AWS SigV4 cùng standalone agent HTTP/SSE server cho ECS Fargate.
* Tách luồng phân tích repository bất đồng bộ sang Amazon SQS + AWS Lambda worker kèm lưu trữ Amazon S3 và ràng buộc idempotent ở PostgreSQL.

---

### Các công việc triển khai trong tuần:

| Thứ | Công việc | Ngày | Nguồn tài liệu |
|-----|-----------|------|----------------|
| 2 | - Cấu hình multi-stage `Dockerfile` chuẩn `linux/arm64` cho Next.js standalone, `cartograph-agent/Dockerfile` và `docker-compose.local.yml`; xử lý build Tailwind CSS v4 với webpack trong `next.config.ts` (`8aaffb1`) <br> - Hoàn thiện bộ component UI monochrome (`components/ui/*`, `file-explorer.tsx`), focus ring bàn phím và validation form (`96ce2f2`) | 07/12/2026 | <https://docs.docker.com/build/building/multi-platform/> |
| 3 | - Thêm phân loại `type-only` edge (`20261209000000_phase16_type_only_edges.sql`), nâng cấp bộ phân giải monorepo (`tsconfig` `extends`, `pnpm-workspace.yaml`, `#imports`, `exports`), endpoint `/api/health` và unit test parser (`parser/parser.test.ts`) <br> - Triển khai server-side LRU cache cho `LoadedAnalysisContext` (`lib/pipeline/context-cache.ts`) có kiểm tra quyền sở hữu RLS (`f107401`) | 08/12/2026 | |
| 4 | - Xây dựng command palette `⌘K` phía client (`command-palette.tsx`), thuật toán BFS tìm đường đi ngắn nhất (`/api/agent/graph/path` và tool thứ 7 `find_dependency_path`) và link dòng nguồn GitHub theo `commitHash#L{line}` (`lib/github-links.ts`) (`260eacb`) <br> - Viết tài liệu kiến trúc AWS Multi-AZ (`docs/aws-architecture.md`, `docs/aws-multi-az-deployment-guide.md`) và đặc tả Phase 15–16 (`d9b65c9`) | 09/12/2026 | |
| 5 | - Triển khai `DynamoDBCheckpointer` (`cartograph-agent/src/agent/dynamodb-checkpointer.ts`), bộ ký AWS SigV4 không phụ thuộc ngoài (`aws-sigv4.ts`) và standalone HTTP/SSE server (`cartograph-agent/src/server.ts`) kèm unit test (`94452e3`) <br> - Tạo view `project_latest_analyses` và ràng buộc idempotent cho bảng edges/routes (`20261210000000`, `20261211000000`) chống trùng lặp khi chạy lại (`99999a0`) | 10/12/2026 | <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html> |
| 6 | - Tách luồng phân tích sang Amazon SQS + AWS Lambda worker (`lambda/parse-worker.ts`, `scripts/build-lambda.mjs`, `lib/aws/sqs.ts`, `lib/aws/s3.ts`, `lib/aws/sigv4.ts`) kèm test cô lập (`s3-cache.test.ts`, `sqs-and-worker.test.ts`, `run-isolation.test.ts`) (`36ab688`) <br> - Khử trùng lặp danh sách phân tích trên dashboard và cập nhật quy tắc ignore khi build (`8683d49`) | 11/12/2026 | <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html> |

---

### Kết quả đạt được tuần 6:

* Hoàn thiện đóng gói Docker image `linux/arm64` cho cả `cartograph-web` và `cartograph-agent` hướng tới AWS Graviton / ECS Fargate cùng cấu hình chạy cục bộ qua Docker Compose.

* Loại bỏ chu trình phụ thuộc giả nhờ lọc `isTypeOnly`, cải thiện phân giải alias trong monorepo và giảm truy vấn lặp lại lên Supabase nhờ LRU cache có kiểm tra RLS.

* Bổ sung tìm kiếm nhanh `⌘K`, truy vết đường đi phụ thuộc bằng BFS trên cả UI và agent, cùng liên kết trực tiếp tới dòng code trên GitHub.

* Chuyển pipeline phân tích sang mô hình bất đồng bộ SQS + Lambda kết hợp cache S3 và lưu trữ checkpoint hội thoại của standalone ECS agent server trên DynamoDB.

---

### Kiến thức / Kinh nghiệm học được:

* Nắm được cách đóng gói container `linux/arm64` và bundle riêng mã nguồn AWS Lambda worker (`scripts/build-lambda.mjs`) tách biệt khỏi runtime của Next.js.

* Thực hành viết bộ ký AWS SigV4 và lưu checkpoint LangGraph trên DynamoDB mà không cần kéo thêm chuỗi thư viện runtime nặng.

* Hiểu cách kết hợp ràng buộc duy nhất ở PostgreSQL với view tổng hợp để đảm bảo xử lý idempotent khi SQS gửi thông điệp theo cơ chế at-least-once hoặc khi chạy lại phân tích.
