---
title: "Nhật ký tuần 4"
date: 2026-11-23
weight: 4
chapter: false
pre: " <b> 1.2.4. </b> "
---

### Mục tiêu tuần 4:

* Xây dựng layout workspace 3 cột, canvas đồ thị tương tác React Flow, thuật toán gom thư mục tất định và detail pane.
* Triển khai tính toán graph insights phía client (blast radius, chu trình phụ thuộc, xếp hạng fan-in/fan-out) và xử lý lỗi hover state.
* Kết nối luồng fetch repository trực tiếp từ GitHub, chạy phân tích phía server và cập nhật tiến độ qua Supabase Realtime.
* Củng cố kiểm soát đồng thời trong pipeline và bổ sung framework adapters cho Next.js, NestJS và React.

---

### Các công việc triển khai trong tuần:

| Thứ | Công việc | Ngày | Nguồn tài liệu |
|-----|-----------|------|----------------|
| 2 | - Xây dựng khung workspace 3 cột (`workspace-shell.tsx`) gồm rail danh mục bên trái, vùng canvas ở giữa và detail pane bên phải <br> - Triển khai thuật toán gom thư mục tất định (`lib/graph/folding.ts`) và bố cục DAG qua `@dagrejs/dagre` (`lib/graph/layout.ts`) | 23/11/2026 | <https://reactflow.dev/> |
| 3 | - Xây dựng canvas React Flow tương tác (`graph-canvas.tsx`) hỗ trợ mở rộng/thu gọn thư mục, nối cạnh theo từng dòng file, làm nổi bật khi chọn và thu phóng hợp lý <br> - Triển khai detail pane (`detail-pane.tsx`) và sửa lỗi tràn vùng chọn (PR #1); thêm `.coderabbit.yaml` quy định kiến trúc | 24/11/2026 | <https://github.com/xyflow/xyflow> |
| 4 | - Triển khai tính toán đồ thị thuần túy (`lib/graph/insights.ts`) tính blast radius, phát hiện chu trình và thống kê rail cùng `insights-panel.tsx` <br> - Sửa lỗi tồn dư trạng thái hover khi thu gọn panel thư mục và insights | 25/11/2026 | |
| 5 | - Xây dựng pipeline tải repository GitHub (`lib/pipeline/github.ts`), chạy phân tích (`lib/pipeline/run.ts`), truyền tiến độ qua Supabase Realtime (`lib/pipeline/realtime.ts`, `analysis-progress.tsx`, `coverage-banner.tsx`) <br> - Chuyển sang live explorer (`/analyses/[id]`, `/analyses/[id]/map`) và thêm migration `20261127000001_support_clerk_v2_org_claim.sql` | 26/11/2026 | <https://supabase.com/docs/guides/realtime> |
| 6 | - Củng cố khóa quyền chạy đồng thời, ràng buộc phân tích đang chạy duy nhất (`20261128000000`) và phục hồi kết nối realtime <br> - Hoàn thiện adapter cho Next.js, NestJS, React (`parser/adapters/`), bảng route (`routes-table.tsx`) và phân loại vai trò (`lib/rail-taxonomy.ts`) | 27/11/2026 | |

---

### Kết quả đạt được tuần 4:

* Hoàn thiện giao diện khám phá phụ thuộc hỗ trợ gom thư mục tất định (`<= 24` node cấp trên), làm nổi bật cạnh vào/ra tức thì và không có chuyển động thụ động.

* Triển khai phần tính toán graph insights hoàn toàn trong bộ nhớ (`lib/graph/insights.ts`) cho blast radius và phát hiện chu trình không cần gọi thêm API.

* Vận hành thông suốt pipeline phân tích repository thực tế từ lúc nhập URL GitHub đến màn hình theo dõi tiến độ realtime và bản đồ lưu trên Supabase.

* Bổ sung các framework adapter (`nextjs`, `nestjs`, `react`) giúp phân loại vai trò file và trích xuất route mà không làm ảnh hưởng lõi parser.

---

### Kiến thức / Kinh nghiệm học được:

* Hiểu cách thiết lập handle theo từng hàng file và thuộc tính chọn node trong React Flow ảnh hưởng đến định tuyến cạnh và thao tác mở rộng thư mục.

* Nắm được cách dùng ràng buộc và trigger ở tầng PostgreSQL (`20261128000000_active_analysis_unique_and_trigger_fix.sql`) để ngăn xung đột khi nhiều yêu cầu phân tích cùng chạy.
