---
title: "Các bài blog đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### [Blog 1 - Hệ thống xác thực với Amazon Cognito](3.1-Blog1/)

Blog giới thiệu quá trình tích hợp **Amazon Cognito** vào hệ thống quản lý cho thuê bất động sản, từ cơ chế xác thực bằng JWT đến phân quyền theo vai trò (**Manager** và **Tenant**) với `JwtAuthGuard` và `RolesGuard`. Bài viết cũng chia sẻ những vấn đề gặp phải khi làm việc với Access Token, ID Token và cách tối ưu quy trình xác thực trong ứng dụng Next.js và NestJS.

### [Blog 2 - Quản lý hình ảnh với Amazon S3](3.2-Blog2/)

Blog trình bày cách sử dụng **Amazon S3** để lưu trữ hình ảnh bất động sản, tối ưu quá trình tải lên và hiển thị ảnh trong ứng dụng. Nội dung bao gồm cơ chế tải ảnh bằng Presigned URL, quản lý quyền truy cập thông qua AWS IAM, lưu trữ đường dẫn ảnh trong PostgreSQL và tối ưu hiển thị bằng thành phần `Image` của Next.js.

### [Blog 3 - Bản đồ và định vị với Amazon Location Service](3.3-Blog3/)

Blog giới thiệu việc tích hợp **Amazon Location Service** và **MapLibre GL JS** để xây dựng chức năng bản đồ trong hệ thống. Bài viết trình bày quy trình chuyển đổi địa chỉ thành tọa độ, hiển thị vị trí bất động sản trên bản đồ, quản lý quyền truy cập bằng AWS IAM và những kinh nghiệm khi xử lý SigV4 cũng như tối ưu Geocoding trong quá trình phát triển.

### [Blog 4 - Phân tích tĩnh và trực quan hóa dependency graph với TypeScript AST và React Flow](3.4-Blog4/)

Bài viết phân tích cách Cartograph chuyển đổi repository TypeScript/JavaScript thành đồ thị phụ thuộc tất định bằng TypeScript Compiler API, xử lý monorepo và type-only edge, gom thư mục và bố cục đồ thị với `@dagrejs/dagre` và React Flow, truy vết đường đi ngắn nhất bằng BFS (`find_dependency_path`) và bảo vệ dữ liệu qua Supabase RLS kết hợp LRU cache.

### [Blog 5 - Thiết kế AI agent có trạng thái cho codebase Q&A với LangGraph, DynamoDB và LangSmith](3.5-Blog5/)

Bài viết trình bày kiến trúc dịch vụ Node.js `cartograph-agent` dùng LangGraph và `deepagents`, cách giới hạn agent trong 7 tool chỉ đọc `/api/agent/*` qua JWT ngắn hạn và PostgreSQL RLS, lưu trạng thái hội thoại đa lượt vào Amazon DynamoDB bằng checkpointer SigV4 không phụ thuộc ngoài và kiểm chứng chất lượng qua LangSmith.

### [Blog 6 - Kiến trúc bất đồng bộ và triển khai Cartograph trên AWS với SQS, Lambda, S3 và ECS Fargate](3.6-Blog6/)

Bài viết phân tích lý do tách tác vụ phân tích mã nguồn khỏi vòng đời request Next.js bằng Amazon SQS và AWS Lambda worker kết hợp cache tarball trên S3, quy trình đóng gói Docker `linux/arm64` và CI/CD GitHub Actions đẩy lên Amazon ECR và ECS Fargate, cùng cơ chế dọn dẹp tài nguyên đa dịch vụ trong `DELETE /api/analyses/[id]`.
