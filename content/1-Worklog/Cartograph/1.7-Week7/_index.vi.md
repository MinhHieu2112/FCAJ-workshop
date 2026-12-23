---
title: "Nhật ký tuần 7"
date: 2026-12-14
weight: 7
chapter: false
pre: " <b> 1.2.7. </b> "
---

### Mục tiêu tuần 7:

* Chuẩn hóa tệp biến môi trường mẫu cho ứng dụng web Next.js, Lambda worker và `cartograph-agent`.
* Hợp nhất sơ đồ kiến trúc AWS và hoàn thiện tài liệu dự án (`README.md`, `docs/aws/Cartograph.drawio.png`).
* Tự động hóa build Docker image `linux/arm64` và triển khai lên Amazon ECR, Amazon ECS Fargate bằng GitHub Actions.
* Triển khai chức năng xóa phân tích kèm dọn dẹp dữ liệu trên Supabase, Amazon S3, DynamoDB, sửa lỗi cắt tooltip và rà soát tổng kết dự án.

---

### Các công việc triển khai trong tuần:

| Thứ | Công việc | Ngày | Nguồn tài liệu |
|-----|-----------|------|----------------|
| 2 | - Rà soát danh sách biến môi trường dùng cho `cartograph-web`, `lambda/parse-worker.ts` và `cartograph-agent` <br> - Tạo tệp `.env.example` và `cartograph-agent/.env.example` kèm giải thích từng biến cấu hình (`a014d21`) | 14/12/2026 | <https://github.com/MinhHieu2112/Cartograph> |
| 3 | - Hợp nhất sơ đồ kiến trúc AWS (`docs/aws/Cartograph.drawio.png`), dọn các tài liệu nháp cũ và cập nhật `README.md` <br> - Đồng bộ cấu hình ask relay và AWS SigV4 giữa dịch vụ web và agent (`a014d21`) | 15/12/2026 | <https://github.com/MinhHieu2112/Cartograph/blob/main/README.md> |
| 4 | - Thiết lập GitHub Actions workflow `.github/workflows/deploy-agent.yml` sử dụng QEMU và Docker Buildx build image `linux/arm64`, đẩy lên Amazon ECR (`cartograph-agent`) và kích hoạt `--force-new-deployment` trên ECS Fargate (`cartograph-cluster`) (`3ec4976`) | 16/12/2026 | <https://docs.github.com/en/actions> |
| 5 | - Triển khai API `DELETE /api/analyses/[id]` (`app/api/analyses/[id]/route.ts`) kiểm tra quyền sở hữu tổ chức, chặn xóa khi tác vụ đang chạy (`pending`/`processing`) và dọn object theo prefix trên S3 cùng checkpoint trên DynamoDB <br> - Cập nhật UI danh sách phân tích (`components/dashboard/analyses-list.tsx`) hỗ trợ xóa, sửa lỗi cắt tooltip và cập nhật `README.md` cùng `docs/aws/Cartograph.drawio.png` (`6a3f378`) | 17/12/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/API/API_DeleteObjects.html> |
| 6 | - Rà soát cấu hình tổng thể ứng dụng, đối chiếu khả năng truy vết lịch sử commit và hoàn thiện nhật ký công việc song ngữ cho dự án Cartograph | 18/12/2026 | |

---

### Kết quả đạt được tuần 7:

* Chuẩn hóa bộ tệp `.env.example`, hoàn thiện `README.md` và hợp nhất sơ đồ kiến trúc AWS (`docs/aws/Cartograph.drawio.png`).

* Tự động hóa pipeline CI/CD cho `cartograph-agent` qua GitHub Actions khi thay đổi mã nguồn `cartograph-agent/**`, đẩy image `linux/arm64` lên Amazon ECR và cập nhật dịch vụ ECS Fargate.

* Hoàn thiện chức năng xóa bản phân tích (`DELETE /api/analyses/[id]`) phối hợp xóa bản ghi trên Supabase với dọn dẹp object trên S3 và trạng thái trên DynamoDB, đồng thời khắc phục lỗi hiển thị tooltip.

---

### Kiến thức / Kinh nghiệm học được:

* Nắm được quy trình cross-build Docker image `linux/arm64` trên runner `ubuntu-latest` của GitHub Actions với QEMU, Docker Buildx và cache `type=gha`.

* Thực hành thiết kế API xóa tài nguyên đa dịch vụ đảm bảo kiểm tra quyền sở hữu tổ chức, ngăn xóa tác vụ đang chạy và thu hồi dữ liệu trên cả S3 lẫn DynamoDB.
