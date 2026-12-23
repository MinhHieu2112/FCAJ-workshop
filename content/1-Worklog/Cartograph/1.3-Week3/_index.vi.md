---
title: "Nhật ký tuần 3"
date: 2026-11-16
weight: 3
chapter: false
pre: " <b> 1.2.3. </b> "
---

### Mục tiêu tuần 3:

* Thiết kế và xây dựng gói parser TypeScript độc lập (`parser/`) sử dụng `ts-morph`.
* Hỗ trợ phân giải đường dẫn tương đối, `tsconfig.json` alias, ánh xạ ESM `.js` sang `.ts`, re-export, dynamic `import()` và CommonJS `require()`.
* Tính toán chỉ số fan-in/fan-out, khử trùng lặp cạnh phụ thuộc và xuất báo cáo tỷ lệ phân giải import.
* Đảm bảo tách biệt hoàn toàn khỏi framework web thông qua script kiểm tra phụ thuộc và công cụ CLI độc lập.

---

### Các công việc triển khai trong tuần:

| Thứ | Công việc | Ngày | Nguồn tài liệu |
|-----|-----------|------|----------------|
| 2 | - Định nghĩa hợp đồng dữ liệu đầu ra (`parser/types.ts`) và cấu hình biên dịch riêng (`tsconfig.parser.json`) <br> - Xây dựng bộ duyệt cây thư mục (`parser/walker.ts`) để quét file JS/TS, tính hash nội dung, đếm số dòng và phân nhóm thư mục | 16/11/2026 | <https://ts-morph.com/> |
| 3 | - Triển khai bộ trích xuất AST (`parser/extractor.ts`) thu thập static import, re-export, dynamic `import()` và `require()` kèm số dòng | 17/11/2026 | <https://github.com/dsherret/ts-morph> |
| 4 | - Xây dựng bộ phân giải đường dẫn (`parser/resolver.ts`) hỗ trợ relative import, path alias, ánh xạ `.js` sang `.ts` và file barrel `index.ts` <br> - Phân loại rõ nguyên nhân các import chưa phân giải được (thư viện ngoài, thiếu file cục bộ hoặc alias chưa khai báo) | 18/11/2026 | |
| 5 | - Hoàn thiện bộ dựng đồ thị (`parser/graph.ts`) khử trùng lặp cạnh, tính fan-in/fan-out cho từng file và tổng hợp tỷ lệ coverage <br> - Tạo giao diện đăng ký adapter (`parser/adapters.ts`) và điểm vào `parser/index.ts` | 19/11/2026 | |
| 6 | - Xây dựng CLI chạy độc lập (`parser/cli.ts`) và script kiểm tra ranh giới phụ thuộc (`parser/check-deps.ts`) xác nhận không import Next.js, React, Clerk hay Supabase <br> - Chạy thử và kiểm tra đầu ra JSON với dữ liệu mẫu (`lib/preview/zod.json`) | 20/11/2026 | |

---

### Kết quả đạt được tuần 3:

* Hoàn thiện gói `parser/` chạy độc lập qua CLI để phân tích repository TypeScript/JavaScript mà không cần khởi chạy web server hay cơ sở dữ liệu.

* Triển khai cơ chế báo cáo coverage minh bạch, ghi nhận đầy đủ vị trí và nguyên nhân các import không phân giải được thay vì bỏ qua âm thầm.

* Xác nhận tính cô lập bằng `parser/check-deps.ts` và kiểm tra trên fixture `zod` gồm 525 file (đạt tỷ lệ phân giải 99.71% được ghi nhận ở commit `9d9d184`).

---

### Kiến thức / Kinh nghiệm học được:

* Hiểu cách TypeScript Compiler API / `ts-morph` xử lý các trường hợp phức tạp như import `.js` trong ESM trỏ tới file `.ts` và chuỗi re-export qua barrel file.

* Thực hành kiểm soát ranh giới kiến trúc bằng kiểm tra tự động (`parser:check-deps`) trong `package.json`.
