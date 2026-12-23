---
title: "Nhật ký tuần 5"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 1.2.5. </b> "
---

### Mục tiêu tuần 5:

* Bổ sung adapter cho Express và triển khai tính năng giải thích file/thư mục, phân loại vai trò bằng AI có cache và trace.
* Xây dựng bộ đánh giá trên LangSmith nhằm kiểm tra độ bám sát đường dẫn file và độ chính xác phân loại vai trò qua các phiên bản prompt.
* Triển khai deep agent dùng LangGraph (`cartograph-agent`) kết nối qua các endpoint `/api/agent/*` chỉ đọc theo phạm vi và giao diện Ask pane.
* Xây dựng landing page công khai hỗ trợ chuyển tiếp repository sau đăng nhập và đồng bộ tổ chức hai chiều giữa Clerk và Supabase.

---

### Các công việc triển khai trong tuần:

| Thứ | Công việc | Ngày | Nguồn tài liệu |
|-----|-----------|------|----------------|
| 2 | - Bổ sung Express route adapter (`parser/adapters/express.ts`) và migration `20261130000000_phase10_explanations_and_roles.sql` <br> - Triển khai module giải thích và phân loại vai trò bằng AI có lưu cache và trace trên LangSmith (`lib/ai/explain.ts`, `classify.ts`, `staleness.ts`, `client.ts`) cùng route `/api/analyses/[id]/explain`, `/classify` <br> - Xử lý các góp ý từ CodeRabbit ở parser, AI pipeline và workspace UI (`0b85515`) | 30/11/2026 | <https://docs.smith.langchain.com/> |
| 3 | - Xây dựng bộ đánh giá LangSmith (`evals/invented-paths.ts`, `evals/role-accuracy.ts`, `evals/prompt-versions.ts`, `lib/ai/path-check.ts`) phát hiện đường dẫn bị suy diễn và chấm điểm vai trò <br> - Khắc phục lỗi chuẩn hóa đường dẫn, chấm điểm vai trò và quản lý phiên bản prompt (`5ff4b15`) | 01/12/2026 | <https://docs.smith.langchain.com/evaluation> |
| 4 | - Triển khai gói `cartograph-agent` độc lập dùng LangGraph (`src/agent/graph.ts`, `tools.ts`, `analysis-client.ts`) kèm unit/integration test bằng Jest <br> - Mở 6 endpoint `/api/agent/*` chỉ đọc, xây dựng `lib/agent/ask-relay.ts`, cấp credential ngắn hạn (`lib/agent/credential.ts`) và `components/workspace/ask-pane.tsx` | 02/12/2026 | <https://langchain-ai.github.io/langgraphjs/> |
| 5 | - Xây dựng landing page công khai (`app/page.tsx`, `hero-repo-form.tsx`, `illustrations.tsx`, `landing-header.tsx`) giữ URL repository qua bước đăng nhập <br> - Sửa lỗi đồng bộ tổ chức Clerk–Supabase và xử lý JWT token (`app/api/webhooks/clerk/route.ts`) | 03/12/2026 | <https://clerk.com/docs/webhooks/overview> |
| 6 | - Hoàn thiện đồng bộ tổ chức hai chiều Clerk–Supabase (`app/api/webhooks/supabase/route.ts`, `lib/organizations/sync.ts`) <br> - Chạy kiểm thử unit test cho đồng bộ tổ chức (`lib/organizations/sync.test.ts`), credential agent và relay (`4a8383d`) | 04/12/2026 | |

---

### Kết quả đạt được tuần 5:

* Hoàn thiện giải thích file/thư mục và phân loại vai trò bằng AI có cache trên Supabase, kiểm tra độ mới dữ liệu và ghi nhận trace trên LangSmith cho cả cache miss lẫn cache hit.

* Thiết lập quy trình đánh giá tự động trên LangSmith để kiểm chứng giải thích AI không tạo đường dẫn không tồn tại và chuẩn hóa prompt.

* Triển khai dịch vụ `cartograph-agent` kết nối Ask pane thông qua các endpoint `/api/agent/*` chỉ đọc theo từng tổ chức.

* Hoàn thành landing page chuyển tiếp sau đăng nhập và cơ chế đồng bộ webhook hai chiều Clerk–Supabase kèm unit test.

---

### Kiến thức / Kinh nghiệm học được:

* Hiểu cách đặt bước đọc cache bên trong hàm được trace trên LangSmith để xác minh các lần cache hit không gọi tới model.

* Nắm được cách cô lập agent runtime sau lớp HTTP tool chỉ đọc có phạm vi tổ chức thay vì cấp quyền truy vấn trực tiếp vào PostgreSQL.
