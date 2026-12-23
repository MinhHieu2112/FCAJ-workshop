---
title: "Event 6"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 4.6. </b> "
---

# AWS Re:Invent Watch and Build Party

## Giới thiệu sự kiện

- **Sự kiện:** AWS Re:Invent Watch and Build Party
- **Đơn vị tổ chức:** Cộng đồng AWS First Cloud AI Journey (FCAJ)
- **Diễn giả chính:** Anh Tịnh (AWS Community Builder)
- **Hình thức:** Chia sẻ chuyên môn, demo thực hành với Kiro và mini-hackathon xây dựng ứng dụng
- **Video ghi hình:** [AWS Re:Invent Watch and Build Party (YouTube)](https://www.youtube.com/watch?v=khOaNuF2U58)

Em tham gia buổi Watch and Build Party với vai trò người tham dự để trực tiếp trải nghiệm bài toán xây dựng ứng dụng full-stack trong giới hạn 50 credit miễn phí trên **Kiro**, tìm hiểu quy trình **AI-DLC (AI-Driven Development Life Cycle)** và cách phối hợp **Kiro Bot**, **Harness**, **MCP** cùng **Memory** trong phát triển phần mềm.

---

## Nội dung chính & trải nghiệm tham dự

### 1. Thể lệ Hackathon, đầu ra bắt buộc & bài toán tài nguyên (Host)
![Overview](/images/Cartograph/4-EventParticipated/Event_6/Event_6.1.png)
Mở đầu chương trình, Host giới thiệu mục tiêu của buổi build: tận dụng nguồn tài nguyên giới hạn (**50 credit miễn phí**) trên Kiro để xây dựng một ứng dụng full-stack cơ bản (frontend, backend, API đơn giản) và triển khai lên tài khoản **AWS Free Tier**.

- **Tài nguyên ban đầu:** Ban tổ chức cung cấp 3 mã QR gồm repo GitHub mẫu có sẵn file markdown và skill cho Kiro, tài liệu gợi ý quy tắc hackathon (khuyến khích sáng tạo giải quyết vấn đề thực tế) và biểu mẫu nộp bài.
- **Yêu cầu đầu ra để tham gia chấm điểm và Lucky Draw:**
  1. Một repository GitHub đã đổi tên theo dự án, chứa đầy đủ mã nguồn và artifact (chốt commit cuối trong ngày để chấm điểm và gửi kết quả qua email).
  2. Một bài đăng trên LinkedIn (hoặc AWS Builder Center) kèm ảnh chụp hoặc sơ đồ kiến trúc, gắn hashtag sự kiện và trình bày gọn gàng, hạn chế emoji.
- **Hướng dẫn thao tác & không khí nộp bài:** Host hướng dẫn chọn Workspace, phân biệt các chế độ chạy (`Normal`, `Read-only`, `YOLO`) và nhấn mạnh chiến thuật chọn model tiết kiệm trong 50 credit giống như ràng buộc ngân sách thực tế. Sau khi xử lý lỗi định dạng link LinkedIn trên Google Form, ban tổ chức chốt danh sách **51 bài nộp**, tổ chức mini-game đua vịt quay thưởng theo số lượng thành viên từng nhóm, trao quà và chụp ảnh tập thể.

---

### 2. Kiro, AI-DLC, Harness và Bot vs. Session
![Overview](/images/Cartograph/4-EventParticipated/Event_6/Event_6.2.png)
#### Cài đặt Kiro & tư duy AI-DLC
Khi đăng nhập Kiro bằng tài khoản Google/Gmail, người tham dự nhận ngay 50 credit miễn phí và có thể sử dụng nhiều họ model (Claude, ChatGPT và model của Amazon). Đối chiếu với quy trình SDLC truyền thống (gồm planning, requirement analysis, design, code implementation, testing, deployment và maintenance, thường đòi hỏi nhiều nhân sự và thời gian dài), anh Tịnh giới thiệu mô hình **AI-DLC** do AWS định nghĩa — nơi AI đề xuất kế hoạch và tác vụ để con người phê duyệt theo vòng lặp liên tục.

Diễn giả cũng điểm qua các cập nhật từ AWS re:Invent như khả năng điều khiển tác vụ từ xa qua điện thoại khi máy tính chạy nền ở nhà, đồng thời chỉ ra một lỗi phổ biến khi làm đồ án: kéo dài prompt quá lâu trong cùng một session khiến AI dễ hiểu sai ngữ cảnh và sửa hỏng sang đoạn code khác.

#### Harness & kết nối MCP
Anh Tịnh giải thích khái niệm **Harness** là môi trường và bộ công cụ bao quanh để điều phối model AI (giống như người đầu bếp có đầy đủ dụng cụ nấu ăn thay vì chỉ có công thức). Trong phần demo trực tiếp:
- Ra lệnh bằng ngôn ngữ tự nhiên để Kiro tự hướng dẫn kết nối **MCP** (ví dụ kết nối với **Figma**) mà không cần rành kỹ thuật cấu hình thủ công.
- Giới thiệu phần cài đặt **Harness**: cho phép chuyển đổi linh hoạt sang công cụ hoặc model khác (như Claude Code hoặc local model) khi hết credit mà vẫn giữ nguyên mạch công việc trên dự án đang làm.

#### Kiro Bot, tối ưu Context Window & Memory
Để giải quyết vấn đề tràn ngữ cảnh, diễn giả so sánh **Session** đơn lẻ với **Kiro Bot** (đóng vai trò như trợ lý cá nhân PDA – Personal Digital Assistant):
- Với một Session thông thường, khi ngữ cảnh đầy khoảng **70%**, hệ thống sẽ tự tóm tắt (auto-compact), dễ làm mất chi tiết quan trọng và tốn thêm token khi đọc lại lịch sử dài.
- **Kiro Bot** hoạt động như một Project Manager: tự động tách và tạo (spawn) các phiên làm việc con độc lập cho từng tác vụ nghiên cứu hoặc lập trình riêng biệt.

Trong phần thực hành build trực tiếp, Kiro Bot tự động clone repo mẫu, chọn workspace và điều phối các session chạy song song (vừa code ứng dụng vừa chuẩn bị bài đăng LinkedIn). Ngoài ra, tính năng **Memory / Lesson Learning** giúp bot ghi nhớ kiến thức, phong cách làm việc và kinh nghiệm tích lũy qua nhiều dự án; người dùng có thể xác nhận hoặc yêu cầu bot ghi nhớ để nâng độ tin cậy (confidence) lên 100%.

---

### 3. Phần giao lưu & Q&A cùng người tham dự
![Overview](/images/Cartograph/4-EventParticipated/Event_6/Event_6.3.png)
Xuyên suốt buổi chia sẻ có nhiều lượt trao đổi trực tiếp giữa người tham dự và diễn giả:
- **Nhắc lại SDLC truyền thống:** Liệt kê đầy đủ 7 giai đoạn cơ bản của SDLC làm nền tảng so sánh với quy trình AI-DLC.
- **Làm rõ khái niệm Harness:** Một bạn tham dự chia sẻ ví dụ trực quan về việc chuẩn bị môi trường để cùng một công thức nhưng cho ra chất lượng tốt hơn.
- **Câu hỏi kỹ thuật:** Giải đáp thắc mắc về cách gắn MCP của Figma trong Kiro và chiến lược điều phối (router) khi dùng nhiều công cụ AI miễn phí khác nhau.
- **Kinh nghiệm phân tách Bot và Session:** Một bạn tham dự góp ý góc nhìn thực tế là dùng **Bot** để thảo luận định hướng tổng thể, còn **Session** tách riêng để tập trung viết code nhằm tránh tràn context.

---

## Kiến thức tiếp thu và ứng dụng vào dự án

- **Quản trị Context Window chủ động:** Không dồn toàn bộ quá trình phân tích, sửa lỗi và viết code vào một session duy nhất; tách các nhánh công việc độc lập sang session riêng trước khi chạm ngưỡng auto-compact (~70%) để giữ độ chính xác của mã nguồn.
- **Kỷ luật tài nguyên & lựa chọn model:** Ràng buộc 50 credit trong buổi hackathon rèn thói quen phân bổ model hợp lý theo độ khó tác vụ và tận dụng kiến trúc Harness để chuyển đổi công cụ linh hoạt khi cần.
- **Tích hợp MCP, Skills và vòng duyệt của con người:** Kết hợp file markdown/skills chuẩn hóa ngay từ đầu dự án cùng bước con người kiểm tra kế hoạch theo tinh thần AI-DLC giúp tăng tốc độ dựng prototype mà vẫn kiểm soát được kiến trúc.

## Hình ảnh tham gia sự kiện

![AWS Re:Invent Watch and Build Party](https://img.youtube.com/vi/khOaNuF2U58/maxresdefault.jpg)

***Hình 1. Ảnh bìa video ghi hình sự kiện AWS Re:Invent Watch and Build Party.***

## Kết luận

Buổi **AWS Re:Invent Watch and Build Party** mang lại trải nghiệm thực chiến thú vị khi kết hợp lắng nghe chia sẻ về AI-DLC, Harness, MCP và trực tiếp chạy đua xây dựng ứng dụng full-stack trong giới hạn 50 credit. Những kỹ thuật tách session, quản lý context window và kiểm soát chi phí model học được từ sự kiện rất hữu ích để áp dụng vào quy trình phát triển dự án hàng ngày.
