---
title: "Event 5"
date: 2026-10-24
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# First Cloud AI Journey: Weekly Meet Up 24/10

## Giới thiệu sự kiện

- **Sự kiện:** First Cloud AI Journey: Weekly Meet Up 24/10
- **Thời gian:** 24/10/2026
- **Đơn vị tổ chức:** Cộng đồng AWS First Cloud AI Journey (FCAJ)
- **Video ghi hình:** [First Cloud AI Journey: Weekly Meet Up 24/10 (YouTube)](https://www.youtube.com/watch?v=dJiP5890kTg)
- **Chủ đề chính:** Xây dựng Voice AI Agent cho phỏng vấn ứng viên và Contact Center, chia sẻ tài nguyên đa tài khoản với AWS Resource Access Manager (RAM), tự động hóa Design/Code Review và Pentest bằng AWS Security Agent, Amazon Bedrock AgentCore (Runtime & Memory) và ứng dụng autonomous agent với Kiro Crew.

Em tham gia buổi meetup để tìm hiểu cách các kỹ sư triển khai pipeline Voice AI thực tế, quản trị mạng đa tài khoản trên AWS và vận hành các AI agent có trạng thái hoặc chạy tự động đi kèm lớp bảo vệ an toàn.

---

## Nội dung các phần trình bày

### 1. Xây dựng Voice AI Agent phỏng vấn ứng viên & Contact Center
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.1.png)
**Diễn giả:** Kiệt Trần — Engineer, Reai (AWS Partner)

- **3 kiến trúc Voice AI phổ biến:**
  - *Cascaded (phân tầng ASR/STT → LLM → TTS):* Mô hình phổ biến và ổn định nhất hiện nay; dù độ trễ cao hơn nhưng dễ tinh chỉnh để xử lý tốt tiếng Việt và từ vựng chuyên ngành (trên AWS tương ứng với **Amazon Transcribe**, **Amazon Bedrock** và **Amazon Polly**).
  - *Speech-to-Speech:* Nhận và trả âm thanh trực tiếp nên tốc độ phản hồi rất nhanh, nhưng xử lý các tác vụ phức tạp và hỗ trợ tiếng Việt còn hạn chế (ví dụ mô hình Nova 2 Sonic / speech-to-speech trên AWS).
  - *Full-duplex kết hợp reasoning chạy ngầm:* Phối hợp một mô hình giao tiếp trực tiếp và một mô hình suy luận chạy nền để vừa giữ phản hồi nhanh vừa xử lý được quy trình dài hơi.
- **Luồng xử lý cuộc gọi & hạ tầng thực tế:** Luồng đi qua `Người dùng → SIP Server → Media Server (WebRTC/UDP) → Noise Cancellation → VAD (nhận diện ngắt câu) → LLM/TTS`, đạt độ trễ phản hồi thực tế khoảng 1,8 giây. Hệ thống triển khai Multi-AZ, dùng GPU cho model STT/TTS và kết nối nội bộ qua **AWS PrivateLink**.
- **Case study ngân hàng, Live Demo & bài học:**
  - Ứng dụng cho cả cuộc gọi inbound (khóa thẻ, tra cứu 24/7) và outbound (tuyển dụng, mời mở thẻ); demo đạt 90% nhận diện đúng ý định (intent), còn chiến dịch tuyển dụng thực tế phỏng vấn ~282 ứng viên với tỷ lệ bắt máy 62%.
  - *Demo & Q&A:* Thực hiện cuộc gọi trực tiếp đóng vai trợ lý tuyển dụng AI phỏng vấn vị trí Cloud Engineer AWS (hỏi kinh nghiệm, kiến thức VPC/subnet, mô tả công việc và mức lương mong muốn). Diễn giả rút ra 3 bài học quan trọng: không thể dùng nguyên benchmark tiếng Anh cho tiếng Việt (cần tự đo và tinh chỉnh VAD/endpointing), cần chuẩn hóa văn bản đầu vào cho TTS (như cách đọc `"500k"`), và bắt buộc có guardrails kiểm duyệt câu trả lời của LLM trước khi phát âm thanh. Chi phí vận hành thực tế vào khoảng 3.000đ/cuộc gọi (gồm hạ tầng, token và hosting).

---

### 2. AWS Resource Access Manager (RAM) — Chia sẻ tài nguyên đa tài khoản
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.2.png)
**Diễn giả:** Long — Cloud / DevOps Engineer

- **Tổng quan & quy trình chia sẻ:** **AWS RAM** cho phép chia sẻ tài nguyên tới một Account ID cụ thể, một nhóm account, toàn bộ **AWS Organization** hoặc ra ngoài Organization. Quy trình gồm 4 bước: bật tính năng chia sẻ → đính kèm tài nguyên → gán quyền (permission) → chia sẻ tới đối tượng nhận (cần kiểm soát chặt nếu chia sẻ ra ngoài Organization).
- **Phạm vi hỗ trợ & mô hình quyền:** Hỗ trợ hơn 40 dịch vụ về networking (VPC, subnet), security, Reserved EC2 Instances (không áp dụng cho On-Demand) và dữ liệu. Quyền sử dụng thực tế là phần giao nhau giữa cấu hình RAM, IAM Policy và Service Control Policy (SCP) của Organization.
- **Lưu ý kỹ thuật, chi phí & use cases:**
  - Khi chia sẻ subnet qua Terraform/CloudFormation, cần đối chiếu đúng **AZ ID** giữa các tài khoản để tránh phát sinh phí truyền dữ liệu chéo AZ.
  - Bản thân việc chia sẻ qua AWS RAM không mất phí; người dùng chỉ trả tiền cho tài nguyên thực tế vận hành.
  - Các tình huống thực tế gồm: chia sẻ VPC/subnet từ account cha xuống account con để quản lý mạng tập trung, dùng Hub account kết nối từ cloud về on-premises, và phân tách OU trong Landing Zone (`Infrastructure OU`, `Security OU`, `Workload OU`).
- **Giám sát & tự động hóa:** Kết hợp **Amazon EventBridge** để thông báo khi có thay đổi chia sẻ, ghi log audit vào **AWS CloudTrail** và khuyến nghị triển khai bằng IaC (Terraform / CloudFormation) thay vì thao tác thủ công trên console.

---

### 3. AWS Security Agent — Tự động hóa Design Review, Code Review & Pentest
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.3.png)
**Diễn giả:** Thịnh — Steel Solution

- **3 tính năng chính & hạn mức dùng thử:**
  - *Design Review:* Quét bản thiết kế hoặc mã Terraform để phát hiện lỗi cấu hình như đặt EC2 internet-facing trong public subnet (gói dùng thử miễn phí 200 lượt/tháng trong 2 tháng).
  - *Security Review (Code/CI-CD):* Tích hợp trực tiếp vào Pull Request trên GitHub/GitLab để phân tích lỗ hổng theo luồng ứng dụng và gợi ý cách sửa ngay trong code (miễn phí 1.000 lượt review trong gói trial).
  - *Automated Pentest:* Tự động dựng attack graph và mô phỏng tấn công như người dùng thật qua các bước đăng nhập, thao tác giao diện (dùng thử 2 tháng với 400 task-hours/tháng).
- **Demo kết quả, lưu ý môi trường & Q&A:** Nhấn mạnh chỉ chạy automated pentest trên môi trường **SIT/UAT**, tuyệt đối không chạy lên production. Báo cáo trả về phân loại mức độ (ví dụ 3 lỗi High, 3 lỗi Medium), risk score, mô tả chi tiết, các bước tái hiện (reproduce steps) và bằng chứng (evidence) để lập trình viên xác minh. Phần Q&A giải đáp thêm về mô hình trách nhiệm chia sẻ bảo mật (Shared Responsibility) và cách tích hợp an toàn với GitLab nội bộ hoặc đẩy mã nguồn qua S3 private bucket.

---

### 4. Amazon Bedrock AgentCore — Runtime & Memory
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.4.png)
**Diễn giả:** Nguyễn Xuân An — Leader, AWS Student Builder Group (HCMUTE)

- **Bối cảnh & hệ sinh thái:** Phân biệt AI Agent, Agentic AI và Agentic System, đồng thời giới thiệu **Amazon Bedrock AgentCore** như nền tảng hợp nhất giúp đưa agent từ prototype lên production gồm các thành phần: Runtime, Memory, Gateway, Browser Tool, Code Interpreter, Identity, Observability và hỗ trợ đa giao thức (`HTTP`, `MCP`, `A2A`, `A2U`).
- **AgentCore Runtime:** Môi trường serverless cô lập mỗi phiên chạy (session) trong một **MicroVM** riêng trên EC2 Spot Instance chứa Docker image của agent, hỗ trợ cả streaming và non-streaming. Lập trình viên chỉ cần đóng gói Docker/Zip đẩy lên ECR/S3 để AgentCore + CodeBuild dựng hạ tầng và endpoint (lưu ý một số tài khoản mới có thể cần xin mở quota CodeBuild). Chi phí tính theo thời gian CPU thực thi (không tính lúc chờ) và dung lượng Memory sử dụng.
- **AgentCore Memory:**
  - *Short-term Memory:* Lưu đồng bộ lịch sử hội thoại thô theo `sessionId` / `actorId` và hỗ trợ phân nhánh (**branching** tương tự Git) để tránh chồng chéo ngữ cảnh giữa các sub-agent.
  - *Long-term Memory:* Tự động trích xuất bất đồng bộ theo các chiến lược như **Summary** (giảm token), **User Preference** (sở thích/phong cách), **Semantic** (sự kiện/thuật ngữ chính xác) và **Episodic** (kinh nghiệm thực thi tác vụ).
- **Demo Console & chia sẻ cộng đồng:** Hướng dẫn tạo Runtime/Memory trên AWS Console và qua CLI (`agentcore configure`, `agentcore deploy`), đồng thời chia sẻ kinh nghiệm tự học cloud và mạng lưới AWS Student Builder Group tại các trường đại học ở TP.HCM.

---

### 5. Kiro Crew — Autonomous AI Agent, Bảo mật & Ứng dụng Code Review
![Overview](/images/Cartograph/4-EventParticipated/Event_5/Event_5.5.png)
**Diễn giả:** Hiếu Nghị & Khoa (Tech Lead, ACB)

- **Giới thiệu Kiro Crew & cơ chế bảo mật (Hiếu Nghị):** **Kiro Crew** là một client thuộc hệ sinh thái Kiro (AWS) hoạt động theo hướng agent chạy nền 24/7 (tương tự OpenClaw) trên máy cá nhân hoặc VPS/EC2, hỗ trợ chạy lịch định kỳ (scheduled jobs) và điều khiển từ xa qua điện thoại, Slack, Telegram hoặc Discord. Agent lưu các bài học và thói quen thành semantic memory/knowledge graph cùng skills tái sử dụng, đồng thời áp dụng các lớp bảo vệ: chặn đọc file chứa credentials/secrets, tự động che (mask/redact) thông tin nhạy cảm trong lịch sử chat và yêu cầu người dùng phê duyệt trước thao tác xóa hoặc triển khai hạ tầng.
- **Live Demo trong quy trình phát triển phần mềm (Khoa):**
  - *Tích hợp Telegram & Cron Jobs:* Kết nối Kiro Crew trên máy ảo với bot Telegram để kiểm tra CPU, dung lượng DB trên AWS và tạo API/PR trên GitHub từ xa; chạy 2 cron job kiểm tra trạng thái AWS mỗi 5 phút và tổng hợp tin công nghệ lúc 8 giờ sáng mỗi ngày.
  - *Automated Code Review:* Xây dựng ứng dụng nội bộ trên Kiro Crew giảm tải cho Tech Lead khi có quá nhiều PR do AI sinh ra — nạp bộ quy chuẩn kỹ thuật (security, logging, REST API) vào system prompt để tự rà soát, đề xuất sửa lỗi kèm dẫn chiếu tài liệu và bình luận trực tiếp lên Pull Request GitHub.
  - *Tính năng Artifact:* Yêu cầu agent thu thập dữ liệu tuyển dụng IT trong tuần và dựng thành dashboard biểu đồ thống kê mức lương và vị trí.
- **Q&A & Minigame:** Chia sẻ cách kiểm soát context window và chi phí token (auto-compact, theo dõi tỷ trọng token, dọn bớt memory/steering files thừa và chia việc cho sub-agent dùng model nhẹ như Haiku), kết thúc bằng minigame ôn lại Spec-driven development, 5 client của Kiro (`IDE`, `CLI`, `Crew`, `Web`, `Mobile`) và các họ model hỗ trợ.

---

## Kiến thức tiếp thu và ứng dụng vào dự án

- **Thiết kế pipeline Voice AI & kiểm soát đầu ra:** Thấy rõ lý do mô hình phân tầng STT → LLM → TTS vẫn là lựa chọn thực tế cho tiếng Việt khi cần tinh chỉnh từ vựng, cũng như tầm quan trọng của bước chuẩn hóa văn bản và guardrails trước khi đưa câu trả lời tới người dùng.
- **Quản trị đa tài khoản & kiểm thử bảo mật:** Ghi nhớ nguyên tắc khớp **AZ ID** khi chia sẻ subnet qua AWS RAM để tránh phí cross-AZ, hiểu sự giao thoa giữa SCP/IAM/RAM, và luôn khoanh vùng công cụ pentest tự động trong môi trường SIT/UAT.
- **Kiến trúc AI Agent & tối ưu token:** So sánh được mô hình chạy agent trên **Bedrock AgentCore** (MicroVM + branching memory) với hướng tự triển khai trên ECS Fargate + DynamoDB checkpointing, đồng thời áp dụng thói quen dọn steering files và phân tầng model lớn/nhỏ để kiểm soát chi phí.

## Hình ảnh sự kiện

![First Cloud AI Journey: Weekly Meet Up 24/10](https://img.youtube.com/vi/dJiP5890kTg/maxresdefault.jpg)

***Hình 1. Ảnh bìa video ghi hình sự kiện First Cloud AI Journey: Weekly Meet Up 24/10.***

## Kết luận

Buổi **First Cloud AI Journey: Weekly Meet Up 24/10** mang lại góc nhìn thực tiễn từ việc triển khai hệ thống Voice AI tiếng Việt, chia sẻ mạng đa tài khoản với AWS RAM, tự động hóa kiểm thử bảo mật bằng AWS Security Agent, đến vận hành agent có bộ nhớ trên Bedrock AgentCore và Kiro Crew. Các số liệu thực tế về độ trễ, chi phí và nguyên tắc an toàn từ diễn giả là tư liệu tham khảo giá trị cho quá trình phát triển và vận hành các dự án trên AWS.
