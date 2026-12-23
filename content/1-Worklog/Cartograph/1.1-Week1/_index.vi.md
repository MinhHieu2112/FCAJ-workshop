---
title: "Nhật ký tuần 1"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.2.1. </b> "
---

### Mục tiêu tuần 1:

* Phân tích bài toán trực quan hóa phụ thuộc mã nguồn và xác lập các nguyên tắc kiến trúc cốt lõi trong `docs/project-doc.md`.
* Lựa chọn bộ công nghệ và phân định ranh giới giữa lớp xác thực, cô lập dữ liệu và hiển thị đồ thị.
* Thiết lập quy chuẩn giao diện công cụ kỹ thuật mật độ cao (4 màu ngữ nghĩa, nền đơn sắc, lưu trạng thái theme).
* Chuẩn bị tài liệu đặc tả giai đoạn đầu (`docs/specs/phase-01.md`–`phase-02.md`) và cấu hình công cụ workspace (`pnpm`, TypeScript, ESLint).

---

### Các công việc triển khai trong tuần:

| Thứ | Công việc | Ngày | Nguồn tài liệu |
|-----|-----------|------|----------------|
| 2 | - Phân tích vấn đề đọc hiểu mã nguồn lớn có nhiều lớp re-export và mã nguồn do AI sinh ra <br> - Xác lập nguyên tắc deterministic-first trong `docs/project-doc.md`: mọi node và cạnh phụ thuộc phải xuất phát từ phân tích AST tĩnh, không suy đoán bằng LLM | 02/11/2026 | <https://github.com/MinhHieu2112/Cartograph> |
| 3 | - Phân định ranh giới kiến trúc: parser độc lập khỏi framework web và CSDL, tri thức framework tách thành adapter, tính toán đồ thị dùng hàm thuần túy <br> - Xác định phạm vi loại trừ ở v1 (không chấm điểm review code, không lưu token repo riêng tư, không hiển thị route ước lượng) | 03/11/2026 | <https://ts-morph.com/> |
| 4 | - Khảo sát và chọn stack công nghệ: `Next.js 16` (App Router), `TypeScript 5`, `Tailwind CSS`, `React Flow` (`@xyflow/react`), `@dagrejs/dagre`, `Clerk` và `Supabase` (PostgreSQL) | 04/11/2026 | <https://nextjs.org/docs> |
| 5 | - Thiết kế luồng ủy quyền JWT theo tổ chức từ Clerk sang Supabase Row-Level Security (RLS) <br> - Quy định thiết kế giao diện trong `docs/project-doc.md`: bề mặt đơn sắc, màu xanh cho selection, xanh lá/vàng cam cho cạnh vào/ra, không dùng animation thụ động | 05/11/2026 | <https://supabase.com/docs/guides/auth/row-level-security> |
| 6 | - Soạn đặc tả các phase khởi tạo (`phase-01.md`, `phase-02.md`) và quy tắc phát triển (`AGENTS.md`, `CLAUDE.md`) <br> - Thiết lập cấu hình dự án ban đầu (`package.json`, `pnpm-workspace.yaml`, `tsconfig.json`, `eslint.config.mjs`) | 06/11/2026 | |

---

### Kết quả đạt được tuần 1:

* Hoàn thành tài liệu phân tích bài toán và đặc tả sản phẩm (`docs/project-doc.md`), xác lập ranh giới rõ ràng giữa lớp phân tích tĩnh tất định và lớp giải thích AI.

* Thiết kế xong mô hình bảo mật đa tenant kết hợp Clerk organization token và chính sách RLS ở tầng PostgreSQL.

* Chốt cấu trúc công nghệ và bộ cấu hình workspace (`pnpm`, TypeScript strict mode, ESLint).

---

### Kiến thức / Kinh nghiệm học được:

* Hiểu tầm quan trọng của việc đặt ra các ràng buộc kiến trúc từ đầu (cô lập parser, bật RLS mặc định) để tránh phá vỡ cấu trúc khi mở rộng về sau.

* Nắm được lý do cần tách biệt hoàn toàn bước dựng đồ thị tĩnh khỏi bước suy luận của LLM nhằm đảm bảo tính chính xác của dữ liệu phụ thuộc.
