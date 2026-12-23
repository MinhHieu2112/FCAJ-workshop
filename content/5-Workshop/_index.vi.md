---
title: "Workshop"
date: 2026-08-06
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

#### Tổng quan

Mục này tổng hợp các bài thực hành (hands-on workshop) chi tiết, ghi lại toàn bộ quá trình thiết kế kiến trúc, triển khai và vận hành từng dự án thực tập trên AWS. Mỗi workshop đều hướng dẫn từng bước từ khâu khởi tạo hạ tầng, tích hợp dịch vụ, tự động hóa CI/CD cho đến dọn dẹp tài nguyên an toàn để bạn có thể tự tái lập hệ thống từ đầu.

**[5.1 Rentiful](5.1-Rentiful/)**  
Hướng dẫn triển khai hoàn chỉnh cho nền tảng cho thuê bất động sản tích hợp tìm kiếm theo vị trí địa lý và quản lý hình ảnh. Bạn sẽ xây dựng mô hình tách rời (decoupled)—lưu trữ giao diện **Next.js** trên Vercel và backend **NestJS** đóng gói bằng Docker trên **Amazon EC2** (qua Caddy HTTPS)—kết nối với **Amazon RDS** (PostgreSQL + PostGIS), **Cognito**, **S3**, **Amazon Location Service**, tự động hóa bằng **GitHub Actions CI/CD** và giám sát qua **CloudWatch**.

**[5.2 Cartograph](5.2-Cartograph/)**  
Hướng dẫn chuyên sâu cách triển khai nền tảng trực quan hóa phụ thuộc mã nguồn và hỏi đáp repository tích hợp AI. Workshop đi sâu vào việc thiết kế kiến trúc AWS tách rời đa vùng khả dụng (multi-AZ) để vận hành luồng phân tích tĩnh cùng AI agent **LangGraph** có lưu trạng thái—lần lượt qua các bước thiết kế kiến trúc, triển khai **ECS Fargate**, **ALB**, **SQS**, **Lambda**, **S3**, **DynamoDB**, tự động hóa build/deploy qua **ECR** và dọn dẹp tài nguyên để tối ưu chi phí.