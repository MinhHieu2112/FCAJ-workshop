---
title: "Blog 5"
date: 2026-12-06
weight: 5
chapter: false
pre: " <b> 3.5. </b> "
---

# Thiết kế AI agent có trạng thái cho codebase Q&A với LangGraph, DynamoDB và LangSmith

Một lời gọi LLM đơn lẻ rất khó giải quyết bài toán hỏi đáp trên một repository có hàng trăm file: toàn bộ mã nguồn không thể đưa vừa vào một prompt duy nhất, còn các câu hỏi nối tiếp như *"nếu sửa file đó thì phần nào bị ảnh hưởng?"* lại dễ mất ngữ cảnh hội thoại lẫn độ chính xác cấu trúc. Nếu để mô hình tự trả lời theo trí nhớ thay vì tra cứu dữ liệu đồ thị, kết quả rất dễ xuất hiện đường dẫn file hoặc liên kết không tồn tại.

Cartograph tách bài toán hỏi đáp mã nguồn khỏi mô hình chat đơn thuần bằng một dịch vụ agent có trạng thái (`cartograph-agent`) xây dựng trên Node.js, TypeScript, LangGraph (`@langchain/langgraph`) và `deepagents`. Thay vì đọc toàn bộ mã nguồn thô trong prompt, agent tra cứu từng bước trên đồ thị phụ thuộc đã phân tích qua các HTTP tool giới hạn phạm vi và lưu trạng thái hội thoại vào Amazon DynamoDB.

## Kiến trúc dịch vụ agent và luồng giao tiếp với Next.js

Khác với nhiều hệ thống agent viết bằng Python/FastAPI, `cartograph-agent` trong Cartograph chạy trên Node.js (`cartograph-agent/src/server.ts`) như một HTTP/SSE server độc lập mở các endpoint `/ok`, `/threads` và `/threads/:threadId/runs/stream` tại cổng `2024`. Việc giữ cùng hệ sinh thái TypeScript giúp đồng bộ kiểu dữ liệu với ứng dụng Next.js chính, đồng thời vẫn đóng gói và triển khai riêng được trên Amazon ECS Fargate.

Khi người dùng gửi câu hỏi trong Ask pane, request đi qua `POST /api/analyses/[id]/ask` (`app/api/analyses/[id]/ask/route.ts`) theo 4 bước:

1. **Xác thực người dùng và quyền sở hữu:** Next.js kiểm tra phiên Clerk (`userId`, `orgId`) và truy vấn `public.analyses` qua Supabase client có RLS để xác nhận bản phân tích thuộc tổ chức hiện tại và đã ở trạng thái `completed`.
2. **Cấp credential ngắn hạn:** Next.js ký một JWT HS256 ngắn hạn (`mintAgentCredential` trong `lib/agent/credential.ts`, TTL mặc định 15 phút) bằng `SUPABASE_JWT_SECRET`, chứa `org_id`, `analysis_id` và `scope: "agent:read"`.
3. **Khởi tạo thread và mở luồng SSE:** Nếu chưa có `threadId`, Next.js gọi `POST /threads` sang `CARTOGRAPH_AGENT_URL` kèm header `X-User-Id` và `X-Internal-Secret`, sau đó gọi `POST /threads/:threadId/runs/stream` truyền `analysisCredential`, `analysisApiBaseUrl` cùng đường dẫn file/thư mục đang được chọn trên UI.
4. **Chuẩn hóa sự kiện SSE:** `createKeepAliveAskStream` (`lib/agent/ask-relay.ts`) chuyển đổi các event thô `updates` và `messages/partial` của LangGraph thành các sự kiện gọn cho giao diện (`thread`, `tool_start`, `tool_end`, `text`, `done`, `error`) mà không làm lộ tên node nội bộ hay credential.

## Giới hạn agent bằng 7 tool chỉ đọc trên đồ thị

Trong `cartograph-agent/src/agent/graph.ts`, hàm `createCartographAgent` khởi tạo `createDeepAgent` với model `ChatGoogle` (`gemini-3.5-flash-lite` mặc định, `temperature: 0.1`). Vì `deepagents` mặc định gắn thêm các tool thao tác file hệ thống và sub-agent, middleware `cartographScopeMiddleware` lọc cả danh sách tool gửi cho model lẫn lúc thực thi để chỉ giữ lại đúng 7 tool tra cứu chỉ đọc (`CARTOGRAPH_TOOLS` trong `cartograph-agent/src/agent/tools.ts`):

- `get_analysis_summary` → `GET /api/agent/summary`
- `search_files` → `GET /api/agent/files/search`
- `list_files_by_role` → `GET /api/agent/files/roles`
- `get_direct_neighbours` → `GET /api/agent/files/neighbours`
- `walk_dependency_graph` → `GET /api/agent/graph/walk` (duyệt BFS nhiều bước cho blast radius hoặc chuỗi phụ thuộc)
- `get_routes` → `GET /api/agent/routes`
- `find_dependency_path` → `GET /api/agent/graph/path` (tìm đường đi ngắn nhất theo BFS giữa hai file)

Không có tool nào trong số trên nhận tham số `analysisId`, `orgId` hay token. Toàn bộ ngữ cảnh truy cập được `fetchCartographAgentEndpoint` (`cartograph-agent/src/agent/analysis-client.ts`) đọc từ `config.configurable.analysisCredential` của runtime và gửi qua header `Authorization: Bearer`.

Ở phía Next.js, wrapper `withScopedAgentAnalysis` (`lib/agent/http.ts`) xác thực token có `scope === "agent:read"` và tạo Supabase client bằng `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` kết hợp chính token đó (`createClientWithToken(token)`). Do không sử dụng `SUPABASE_SECRET_KEY` ở tầng `/api/agent/*`, PostgreSQL RLS tự động chặn mọi truy vấn vượt phạm vi tổ chức.

## Lưu trữ trạng thái hội thoại bền vững với DynamoDB Checkpointer

Khi chạy cục bộ qua `langgraphjs dev`, trạng thái hội thoại có thể lưu tạm trong bộ nhớ. Tuy nhiên, khi triển khai `cartograph-agent` sau Application Load Balancer (ALB) trên nhiều task ECS Fargate ở nhiều Availability Zone, việc lưu state trong RAM sẽ làm đứt mạch hội thoại ngay ở lượt hỏi tiếp theo nếu ALB điều hướng request sang một container khác.

Để tầng compute hoàn toàn không lưu trạng thái (stateless), `createConfiguredCheckpointer()` (`cartograph-agent/src/agent/graph.ts`) tự động kích hoạt `DynamoDBCheckpointSaver` (`cartograph-agent/src/agent/dynamodb-checkpointer.ts`) khi biến môi trường `DYNAMODB_CHECKPOINTS_TABLE` được cấu hình:

- **Partition Key:** `thread_id` (String)
- **Sort Key:** `checkpoint_id` (String), phân tách bản ghi checkpoint theo tiền tố `c#<checkpoint_ns>#<checkpoint_id>` và các pending write theo tiền tố `w#<checkpoint_ns>#<checkpoint_id>#<task_id>#<padded_idx>`
- **Tự động hết hạn (TTL):** Gắn thuộc tính số `ttl` (mặc định 30 ngày qua `DYNAMODB_CHECKPOINT_TTL_DAYS`) để DynamoDB tự dọn các phiên hội thoại cũ.

Nhằm giữ container ECS gọn nhẹ mà không cần kéo thêm bộ AWS SDK v3 đầy đủ vào `cartograph-agent`, các lời gọi DynamoDB dùng trực tiếp client HTTP ký bằng AWS SigV4 không phụ thuộc ngoài (`cartograph-agent/src/agent/aws-sigv4.ts`). Hàm `createAwsCredentialProvider` tự động lấy credential theo thứ tự: biến môi trường tĩnh (khi test cục bộ), ECS Task IAM Role (`169.254.170.2` qua `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI`) hoặc EC2 IMDSv2.

## Tracing, cache và kiểm chứng chất lượng với LangSmith

Việc quan sát hành vi và đánh giá độ chính xác được triển khai ở hai tầng:

- **Ghi nhận trace cho cả cache hit (`lib/ai/client.ts`):** Với tính năng giải thích file/thư mục và phân loại vai trò, `lib/ai/client.ts` là nơi duy nhất trong codebase được phép khởi tạo model client (`ChatAnthropic`, `ChatOpenAI`, `ChatGoogle` với tên phiên bản model cố định). Bước đọc cache trên Supabase được đặt bên trong hàm `RunnableLambda` được LangSmith trace, giúp các lần cache hit vẫn xuất hiện trong lịch sử trace với 0 lời gọi model con và 0 token tiêu thụ.
- **Kiểm tra đường dẫn suy diễn (`evals/invented-paths.ts` & `lib/ai/path-check.ts`):** Sau khi sinh nội dung giải thích, bộ kiểm tra tất định trích xuất các chuỗi dạng đường dẫn file và đối chiếu với tập `shownPaths` thực tế đã cung cấp cho model, tránh tình trạng dùng chính LLM để chấm chéo LLM.
- **Đánh giá độ chính xác phân loại vai trò (`evals/role-accuracy.ts`):** Tận dụng các file đã được adapter (`NextJsAdapter`, `ExpressAdapter`) gắn vai trò tất định làm tập dữ liệu chuẩn (ground truth), ẩn nhãn vai trò và chạy đánh giá khớp chính xác thông qua `evaluate()` của LangSmith.

Riêng dịch vụ `cartograph-agent` sử dụng cơ chế trace mặc định của LangGraph qua biến môi trường (`LANGSMITH_TRACING` / `LANGCHAIN_TRACING_V2`), và các script unit test trong `cartograph-agent/package.json` chủ động tắt tracing để kết quả chạy CI ổn định và không phụ thuộc mạng.

## Đánh đổi của thiết kế

Tách `cartograph-agent` thành dịch vụ Node.js riêng giao tiếp qua `/api/agent/*` làm tăng thêm một chặng mạng nội bộ và đòi hỏi duy trì cơ chế cấp token `SUPABASE_JWT_SECRET` cùng header `X-Internal-Secret`. Đổi lại, LLM hoàn toàn không nắm giữ thông tin kết nối cơ sở dữ liệu, các phép duyệt đồ thị (tìm đường đi ngắn nhất, tính blast radius) luôn do mã nguồn tất định đảm nhiệm thay vì suy đoán, và các task ECS Fargate có thể scale hoặc khởi động lại giữa các Availability Zone mà không làm mất lịch sử hội thoại.

## Tài liệu tham khảo

- LangGraph.js documentation: https://langchain-ai.github.io/langgraphjs/
- LangSmith evaluation & tracing: https://docs.smith.langchain.com/
- Amazon DynamoDB developer guide: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/
- AWS Signature Version 4 signing: https://docs.aws.amazon.com/IAM/latest/UserGuide/signing-elements.html
