---
title: "Nhật ký tuần 2"
date: 2026-11-09
weight: 2
chapter: false
pre: " <b> 1.2.2. </b> "
---

### Mục tiêu tuần 2:

* Thiết lập khung ứng dụng Next.js 16, các trang đăng nhập/đăng ký với Clerk và đồng bộ theme qua cookie.
* Chuẩn hóa tích hợp giữa Supabase, Clerk và hệ thống theme với Supabase client mang JWT token.
* Thiết kế và chạy migration cho schema PostgreSQL đa tenant bật Row-Level Security (RLS) trên các bảng dữ liệu.
* Xây dựng organization dashboard và kiểm thử cô lập dữ liệu giữa các tổ chức.

---

### Các công việc triển khai trong tuần:

| Thứ | Công việc | Ngày | Nguồn tài liệu |
|-----|-----------|------|----------------|
| 2 | - Khởi tạo cấu trúc Next.js 16 (`app/layout.tsx`, `app/globals.css`, `app/sign-in`, `app/sign-up`, `proxy.ts`) <br> - Chuyển cấu hình redirect từ trang gốc về dashboard sang `next.config.ts` để tránh lỗi prerender | 09/11/2026 | <https://nextjs.org/docs/app> |
| 3 | - Triển khai layout sau đăng nhập (`app/(app)/layout.tsx`), đồng bộ theme bằng cookie (`theme-toggle.tsx`) và bộ chuyển tổ chức (`org-switcher.tsx`) <br> - Chuẩn hóa tích hợp Clerk và Supabase để mọi client đều đính kèm JWT token của phiên đăng nhập | 10/11/2026 | <https://clerk.com/docs> |
| 4 | - Viết migration tạo schema đa tenant (`supabase/migrations/20261123000000_create_core_schema.sql`) và cấu hình `supabase/config.toml` <br> - Bật chính sách RLS cho các bảng dữ liệu dựa trên claim tổ chức trong JWT | 11/11/2026 | <https://supabase.com/docs/guides/database/postgres/row-level-security> |
| 5 | - Xây dựng giao diện organization dashboard (`app/(app)/dashboard/page.tsx`) hiển thị danh sách dự án theo workspace <br> - Tạo dữ liệu mẫu (`supabase/seed.sql`) phục vụ kiểm thử đa tổ chức | 12/11/2026 | |
| 6 | - Xây dựng và chạy script kiểm thử `scripts/verify-phase-02.sh` nhằm xác nhận cơ chế cô lập dữ liệu RLS <br> - Rà soát luồng xác thực, lưu trạng thái theme khi tải lại trang và quyền truy vấn theo tổ chức | 13/11/2026 | |

---

### Kết quả đạt được tuần 2:

* Hoàn thiện khung ứng dụng Next.js 16 với xác thực Clerk, chuyển đổi tổ chức và đồng bộ theme qua cookie không gây nháy giao diện.

* Triển khai schema PostgreSQL đa tenant (`20261123000000_create_core_schema.sql`) với chính sách RLS mặc định theo `org_id`.

* Kiểm chứng qua `scripts/verify-phase-02.sh` rằng truy vấn từ một tổ chức khác hoàn toàn không đọc được dữ liệu chéo ở tầng cơ sở dữ liệu.

---

### Kiến thức / Kinh nghiệm học được:

* Nắm được cách gắn JWT của Clerk vào Supabase client (SSR và trình duyệt) để tầng PostgreSQL tự động thực thi phân quyền mà không phụ thuộc điều kiện lọc ở mã nguồn ứng dụng.

* Hiểu cách xử lý điều hướng gốc bằng `next.config.ts` thay vì `redirect()` lúc runtime để tương thích với cơ chế prerender của Next.js 16.
