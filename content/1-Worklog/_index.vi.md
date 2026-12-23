---
title: "Nhật ký công việc"
date: 2026-06-01
period: "06/2026 - 12/2026"
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

## Giới thiệu

Nhật ký công việc ghi lại quá trình thực tập qua hai dự án từ **22/06/2026** đến **18/12/2026**: **[Real Estate](realestate/)** (8 tuần) và **[Cartograph](cartograph/)** (7 tuần). Nội dung được sắp xếp theo từng tuần làm việc (Thứ Hai đến Thứ Sáu), phản ánh các đầu việc kỹ thuật, kết quả đạt được và kiến thức tích lũy.

### [1.1. Real Estate (22/06/2026 – 15/08/2026)](realestate/)

- **Tuần 1:** [Làm quen với môi trường làm việc và các dịch vụ AWS](realestate/1.1-week1/)
- **Tuần 2:** [Phân tích yêu cầu, thiết kế kiến trúc và tích hợp Amazon Cognito](realestate/1.2-week2/)
- **Tuần 3:** [Phát triển các module nghiệp vụ tenant, manager, lease và application](realestate/1.3-week3/)
- **Tuần 4:** [Phát triển module property và chức năng tìm kiếm, bộ lọc](realestate/1.4-week4/)
- **Tuần 5:** [Hoàn thiện dashboard chủ nhà, chỉnh sửa bất động sản và chuyển CSDL sang Amazon RDS](realestate/1.5-week5/)
- **Tuần 6:** [Phát triển chức năng trò chuyện thời gian thực và thông báo qua Amazon SES](realestate/1.6-week6/)
- **Tuần 7:** [Tối ưu hệ thống, xử lý N+1 query, race condition và tích hợp Amazon Location Service](realestate/1.7-week7/)
- **Tuần 8:** [Kiểm thử tổng thể, hoàn thiện tài liệu kỹ thuật, proposal và bàn giao hệ thống](realestate/1.8-week8/)

### [1.2. Cartograph (02/11/2026 – 18/12/2026)](cartograph/)

Cartograph chuyển đổi các repository TypeScript và JavaScript công khai thành đồ thị phụ thuộc dựa trên Abstract Syntax Tree (AST), tính toán vùng ảnh hưởng (blast radius), truy vết đường đi phụ thuộc và cung cấp giải thích, hỏi đáp bằng AI gắn với dữ liệu đồ thị trên kiến trúc kết hợp Vercel (Next.js 16) và AWS (ECS Fargate ARM64, ECR, SQS, Lambda, S3, DynamoDB).

- **Tuần 1 (02/11 – 06/11/2026):** [Khảo sát bài toán, thiết kế kiến trúc và chuẩn bị môi trường](cartograph/1.1-week1/)
- **Tuần 2 (09/11 – 13/11/2026):** [Xây dựng khung xác thực, schema PostgreSQL đa tenant và kiểm tra RLS](cartograph/1.2-week2/)
- **Tuần 3 (16/11 – 20/11/2026):** [Phát triển parser TypeScript AST độc lập và CLI](cartograph/1.3-week3/)
- **Tuần 4 (23/11 – 27/11/2026):** [Phát triển canvas React Flow, graph insights, pipeline thời gian thực và framework adapters](cartograph/1.4-week4/)
- **Tuần 5 (30/11 – 04/12/2026):** [Giải thích AI gắn ngữ cảnh đồ thị, LangSmith evals, LangGraph deep agent và đồng bộ tổ chức Clerk–Supabase](cartograph/1.5-week5/)
- **Tuần 6 (07/12 – 11/12/2026):** [Đóng gói Docker ARM64, bộ phân giải monorepo, truy vết đường đi ngắn nhất, DynamoDB checkpointer và worker SQS/Lambda](cartograph/1.6-week6/)
- **Tuần 7 (14/12 – 18/12/2026):** [Chuẩn hóa cấu hình môi trường, CI/CD triển khai ECR/ECS Fargate, xóa phân tích và hoàn thiện tài liệu](cartograph/1.7-week7/)
