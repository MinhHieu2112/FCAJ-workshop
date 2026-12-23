---
title: "Event 4"
date: 2026-08-22
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# AWS FCAJ Community Day - August 2026
## Giới thiệu sự kiện
- **Sự kiện:** AWS Community Day August 2026 (AWS FCAJ Community Day)
- **Thời gian:** 22/08/2026
- **Đơn vị tổ chức:** Cộng đồng AWS First Cloud AI Journey (FCAJ)
- **Video ghi hình:** [AWS FCAJ Community Day (YouTube)](https://www.youtube.com/watch?v=25BbjYNwewk)
- **Chủ đề chính:** Mô hình ứng dụng Serverless, tối ưu chi phí và hiệu năng cơ sở dữ liệu qua data archiving, Vision AI và OCR trên AWS, Agentic AI Ops (`AWS DevOps Agent`), đưa sản phẩm GenAI từ local lên AWS, Agentic Decision Intelligence trong tài chính – ngân hàng cùng Amazon QuickSight và cách mang tư duy kỹ thuật AWS ra ngoài hệ sinh thái AWS.

Em tham gia sự kiện nhằm học hỏi kinh nghiệm triển khai hệ thống thực tế từ các kỹ sư và thực tập sinh đang làm việc tại doanh nghiệp phần mềm, ngân hàng và các đội ngũ SRE / Cloud Native.

---

## Nội dung các phần trình bày

### 1. Developing Applications with AWS Serverless
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.1.png)
**Diễn giả:** Lâm Tuấn Kiệt — Senior Engineer, FPT Software
- **Khái niệm Serverless & kiến trúc cốt lõi:** Lập trình viên tập trung vào logic nghiệp vụ thay vì quản trị máy chủ hay hệ điều hành, tận dụng khả năng tự động co giãn (kể cả scale to zero) và mô hình tính phí theo lượt dùng (pay-per-use). Kiến trúc hướng sự kiện cốt lõi xoay quanh 4 dịch vụ: **AWS Lambda**, **Amazon API Gateway**, **Amazon DynamoDB** và **Amazon S3**.
- **So sánh Traditional vs. Serverless:** Đối chiếu trên 5 tiêu chí gồm quản lý hạ tầng, đơn vị triển khai (monolith/container so với function), cơ chế scaling, mô hình chi phí và tính sẵn sàng.
- **Các đánh đổi (trade-offs) và cách khắc phục:**
  - *Cold start:* Có thể cấu hình giữ sẵn concurrency cho các tác vụ quan trọng, chấp nhận tăng nhẹ chi phí để đảm bảo độ trễ ổn định.
  - *Debug & tracing:* Do khó mô phỏng toàn bộ dịch vụ AWS ở môi trường local, nên dựng môi trường dev riêng trên AWS thông qua CI/CD.
  - *Vendor lock-in:* Phụ thuộc vào hệ sinh thái AWS khi có nhu cầu chuyển sang nhà cung cấp khác hoặc hạ tầng on-premises.
  - *Chi phí khi chạy liên tục 24/7:* Với lưu lượng đều và liên tục, Serverless có thể đắt hơn container; cần đo đạc thực tế trước khi quyết định chuyển sang kiến trúc container.
  - *Giới hạn gói triển khai:* Lambda giới hạn package size 250 MB (thường gặp với các thư viện AI nặng), giải quyết bằng **Lambda Layer**.
  - *Kết nối cơ sở dữ liệu:* Nhiều Lambda chạy song song dễ gây quá tải connection tới DB, khắc phục bằng **Amazon RDS Proxy**.
- **4 mô hình Serverless phổ biến:** (1) Synchronous API (API Gateway + Lambda + DB), (2) Authentication (Amazon Cognito + API Gateway Authorizer), (3) Scheduled Job (EventBridge Scheduler + Lambda) và (4) Event-driven Queue (Amazon SQS + Lambda cho tác vụ bất đồng bộ như gửi email).
- **Cấu trúc dự án & Q&A:** Giới thiệu cách tách thư mục cho từng Lambda, thư viện dùng chung và mã hạ tầng; đồng thời chia sẻ bài toán dùng Serverless cho ứng dụng nội bộ ngân hàng chỉ hoạt động trong giờ hành chính nhằm tránh lãng phí tài nguyên nhàn rỗi.

---

### 2. Optimize Database Cost and Performance with Data Archiving
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.2.png)
**Diễn giả:** Lý Hoàng Việt (AWS Community Builder, DevOps) & Nguyễn Tuấn Kiệt (Software / Data Engineer) — VPBank
- **Bài toán & phân loại dữ liệu:** Cơ sở dữ liệu RDS vận hành lâu năm ngày càng phình to, làm tăng chi phí lưu trữ và giảm tốc độ truy vấn dù đã đánh index. Giải pháp là phân tách **Hot data** (dữ liệu dưới 1 năm, truy cập thường xuyên, giữ trên RDS) và **Cold data** (dữ liệu lịch sử ít truy cập, chuyển sang vùng lưu trữ chi phí thấp hơn).
- **Kiến trúc lưu trữ & vận hành:**
  - Di chuyển dữ liệu cũ sang **Amazon S3** và truy vấn lại khi cần bằng **Amazon Athena**.
  - *Initial load:* Dùng **AWS DMS** kéo dữ liệu lịch sử sang thư mục raw trên S3, sau đó dùng **AWS Glue** chuẩn hóa và chia phân vùng (partition).
  - *Daily job:* Kết hợp **Amazon EventBridge** + **AWS Lambda** + **AWS Glue** chạy tự động vào ban đêm để chuyển dữ liệu cũ định kỳ.
  - *Lợi ích & đánh đổi:* Giảm dung lượng instance RDS, cải thiện tốc độ query và có thể kết hợp S3 Lifecycle/Glacier để tiết kiệm sâu hơn; đổi lại luồng xử lý và giám sát phức tạp hơn để tránh trùng lặp hoặc sai lệch dữ liệu.
- **Demo thực tế & ước tính chi phí:**
  - Mô phỏng trên RDS PostgreSQL với mốc cắt dữ liệu 90 ngày trước: chạy DMS xuất ra S3 (raw), dùng Glue phân vùng theo chuẩn Hive (`year/month/day`), xóa 629 dòng đã archive trên RDS và kiểm tra truy vấn lại bằng Athena.
  - *Chi phí ước tính cho Initial load (DMS `t3.medium` + 2 Glue worker):* khoảng 1,48 USD cho 100 GB (DMS chạy 4 giờ, Glue 1 giờ) và khoảng 8,88 USD cho 1 TB (DMS 24 giờ, Glue 6 giờ). Chi phí daily job chủ yếu phụ thuộc thời gian chạy Glue worker, còn EventBridge, Step Functions và Lambda gần như không đáng kể.
- **Từ khóa & Q&A:** Tổng kết 5 nguyên tắc (*Categorize data, incremental processing, optimizing data format, right-size compute, keep data accessible*) và giải đáp về hỗ trợ Multi-AZ của DMS, tối ưu truy vấn cold data bằng partitioning / table format (Iceberg, Hudi) cũng như kết hợp Redshift.

---

### 3. Vision AI, Text-to-Image, Image-to-Text & OCR trên AWS
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.3.png)
**Diễn giả:** Huỳnh Hoàng Long — Solutions Architect Intern, eCloudValley
- **Nền tảng công nghệ:** Giải thích nguyên lý **Diffusion** (biến đổi từ nhiễu thành hình ảnh có nghĩa theo prompt), **OCR** kết hợp AI hiểu ngữ nghĩa (ứng dụng cho CCCD, biển số xe) và **Vision AI** để hiểu bối cảnh tổng thể của bức ảnh.
- **Kiến trúc trên AWS & demo:** Kết hợp **Amazon S3** và **AWS Lambda** để gọi mô hình tạo ảnh (tích hợp Claude làm giàu prompt, hỗ trợ negative prompt) và **Amazon Rekognition** cho tác vụ Image-to-Text, phân tích khuôn mặt, kiểm duyệt nội dung nhạy cảm. Phần demo sao lưu dùng Rekognition phân tích poster sự kiện, trích xuất chữ và nhận diện 9 khuôn mặt kèm độ tuổi và cảm xúc ước tính.
- **Lưu ý chi phí:** Tổng chi phí thử nghiệm theo mô hình pay-as-you-go vào khoảng 5,06 USD; diễn giả khuyến nghị tối ưu kích thước ảnh đầu vào để giảm thời gian xử lý và chi phí.

---

### 4. Agentic AI Ops on AWS — Inside AWS DevOps Agent
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.4.png)
**Diễn giả:** Trần Đại Vĩ — Cloud Ops Engineer, VIB

- **Vai trò & 4 khả năng chính:** Hoạt động như một kỹ sư trực vận hành (on-call engineer) hỗ trợ **Detect, Investigate, Resolve và Prevent**:
  1. Tự động điều tra và lập báo cáo nguyên nhân gốc khi xuất hiện **CloudWatch Alarm**.
  2. Chủ động đề xuất cải thiện hạ tầng từ lịch sử sự cố trước đó.
  3. Đóng vai trò trợ lý vận hành bằng ngôn ngữ tự nhiên (hữu ích trong môi trường ngân hàng giới hạn quyền truy cập trực tiếp).
  4. Hỗ trợ Release Management bằng cách rà soát thay đổi mã nguồn theo policy/dependency và gợi ý phạm vi kiểm thử.
- **Cơ chế hoạt động & bảo mật:** Tự động dựng bản đồ phụ thuộc dịch vụ (**Topology**) kết hợp tri thức nội bộ (runbook, tài liệu kiến trúc) để điều tra theo giả thuyết qua 5 bước: tiếp nhận cảnh báo → đặt giả thuyết → đào sâu log/metric → xác định root cause kèm bằng chứng → xuất kế hoạch khắc phục (giữ nguyên tắc **human-in-the-loop** để con người duyệt và thực thi). Hệ thống dùng **Agent Space** với quyền IAM chỉ đọc (read-only), hỗ trợ multi-account, đăng nhập qua SSO tách khỏi AWS Console và tích hợp Grafana, Datadog, GitHub/GitLab, PagerDuty, Slack.
- **Demo & chi phí:** Trình diễn cấu hình Agent Space, tích hợp MCP/Slack, khung chat hỏi đáp, báo cáo sự cố và sơ đồ topology, với chi phí ước tính khoảng 0,08 USD cho mỗi lượt điều tra.

---

### 5. From Local to Global: Migrating Product to AWS
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.5.png)
**Diễn giả:** Trần Vũ Bảo Ngọc — SRE Intern, Accenture Vietnam
- **Giới thiệu sản phẩm & khó khăn khi chạy local:** Xây dựng ứng dụng web hỗ trợ viết nội dung mạng xã hội/bài báo (tương tự QuillBot) tích hợp **Tavily** tìm nguồn dẫn chứng để hạn chế hallucination, kiểm tra ngữ pháp, cải thiện văn phong và trình soạn thảo. Giai đoạn phát triển local gặp các vấn đề như gửi file `.env` thủ công qua chat, thiếu nguồn dữ liệu tập trung, lỗi *"it works on my computer"* và khó truy vết log/audit.
- **Kiến trúc sau khi chuyển lên AWS:** GitHub + IAM Identity Center → **AWS Amplify Hosting** (React SPA, đăng nhập Google SSO qua **Amazon Cognito**) → **Amazon API Gateway** → **AWS Lambda** → **Amazon DynamoDB** & **Amazon S3** (lưu nội dung và phiên bản tài liệu) → **Amazon Bedrock** (Global Inference).
- **So sánh Azure OpenAI vs. Amazon Bedrock & bài học:** Chuyển từ key lab Azure OpenAI (độ trễ cao 30–40 giây với O4-mini, GPT-5, GPT-4.1) sang **Amazon Bedrock**, phân tầng dùng **Claude Haiku 4.5** cho tác vụ kiểm tra ngữ pháp tần suất cao và **Claude Sonnet 4.6** kèm guardrails chống prompt injection cho tác vụ sáng tạo văn bản. Kinh nghiệm rút ra là cần bám sát ngân sách ngay từ đầu (chuyển từ Supabase sang Cognito + DynamoDB + S3 để tận dụng Free Tier) và tập trung tối ưu chi phí ở tầng AI inference.

---

### 6. Agentic Decision Intelligence (ADI) trong Tài chính – Ngân hàng & Demo Amazon QuickSight
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.6.png)
**Diễn giả:** Xuân Lê & Hiếu Nghị
- **Bối cảnh nghiệp vụ & khung ADI 6 bước (Xuân Lê):** Trên danh mục cho vay 60.000 tỷ đồng (doanh thu 1.000 tỷ/tháng), sai số dự báo 5% tương ứng 50 tỷ đồng. Để chuyển từ báo cáo cuối tháng sang mô phỏng dự báo theo ngày có khả năng giải thích, khung ADI kết hợp mô hình toán học, AI agent và phê duyệt của con người:
  1. Thu thập trạng thái khoản vay (`B0` tốt, `B1–B4` quá hạn, `Write-off`).
  2. Ước lượng ma trận xác suất chuyển trạng thái tháng kế tiếp bằng **Markov Chain**.
  3. Chọn hành động tối ưu (ví dụ nhắc nợ sớm) qua **MDP Agent** để giảm chuyển nhóm nợ xấu.
  4. Chạy 10.000 kịch bản **Monte Carlo Simulation** để xuất phân phối doanh thu kỳ vọng và xác suất trượt ngân sách.
  5. Chuyển kết quả định lượng sang ngôn ngữ tự nhiên qua tầng **LLM Explanation**.
  6. Con người duyệt, từ chối hoặc điều chỉnh quyết định kèm lưu vết audit.
- **Quản trị hệ thống & demo Amazon QuickSight (Xuân Lê & Hiếu Nghị):** Đề xuất điều phối luồng qua **AWS Step Functions** theo cơ chế fail-closed (dừng lại để con người xử lý khi dữ liệu hoặc ràng buộc gặp lỗi) trong kiến trúc 5 lớp kết hợp **Bedrock AgentCore** và **Amazon QuickSight**. Phần demo minh họa đưa dữ liệu danh mục cho vay đã làm sạch lên QuickSight, dựng dashboard bằng AI, truy xuất nguồn cột dữ liệu, tạo story giải thích và đặt câu hỏi Q&A trực tiếp — đồng thời lưu ý cần tắt dịch vụ chủ động sau thời gian dùng thử 30 ngày miễn phí để tránh phát sinh chi phí cao.

---

### 7. AWS Principles Beyond AWS
![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.7.png)
**Diễn giả:** Huỳnh Nguyễn Quốc Bảo — Cloud Native Developer, Endava Việt Nam
- **Áp dụng tư duy CloudWatch ngoài AWS:** Khi gặp lỗi pipeline Jenkins, Docker, Kubernetes và Helm trong môi trường private cloud không dùng AWS, diễn giả áp dụng đúng quy trình suy luận của CloudWatch: xem lỗi đỏ như một alarm → đọc log tìm hành vi lỗi → kiểm tra trạng thái pod/node → tái hiện lỗi, qua đó xác định nguyên nhân đến từ thay đổi trong Helm template.
- **Đánh giá Amazon Inspector từ thực tế doanh nghiệp:** Do hệ thống doanh nghiệp có thể phát sinh hàng chục đến hàng trăm CVE mỗi ngày, không thể vá toàn bộ một cách máy móc. Qua quy trình 7 bước rà soát thủ công (kiểm tra package và function có thực sự được gọi không, mức độ phơi nhiễm và ảnh hưởng tới DB/user), diễn giả nhấn mạnh các công cụ như **Amazon Inspector** chỉ là bước phát hiện đầu vào vì không tự hiểu được ngữ cảnh riêng của sản phẩm.
- **Bài học về cách học công nghệ:** Thay vì chỉ học thuộc thao tác từng dịch vụ AWS, cần nắm triết lý và cách dịch vụ giải quyết vấn đề để áp dụng linh hoạt sang mọi nền tảng hạ tầng khác.

---

## Kiến thức tiếp thu và ứng dụng vào dự án

- **Cân nhắc kiến trúc Serverless & bất đồng bộ:** Củng cố hiểu biết về thời điểm nên tách tác vụ nặng sang **Amazon SQS + AWS Lambda** (như xử lý nền) so với khi cần kiểm soát chi phí container chạy 24/7 hay giới hạn kết nối CSDL bằng `RDS Proxy`.
- **Quản trị vòng đời dữ liệu & chi phí:** Tiếp thu mô hình tách Hot/Cold data (`RDS` sang `S3 + Glue + Athena`) và thói quen kiểm soát hạn mức Free Tier / dùng thử (như QuickSight hay AI inference).
- **An toàn khi đưa Agentic AI vào vận hành:** Thấy rõ giá trị của quyền chỉ đọc theo nguyên tắc least-privilege (`Agent Space`), guardrails, cơ chế fail-closed và giữ con người ở bước phê duyệt cuối cùng.

## Hình ảnh sự kiện

![Overview](/images/Cartograph/4-EventParticipated/Event_4/Event_4.png)

***Hình 1. Ảnh bìa video ghi hình sự kiện AWS FCAJ Community Day - August 2026.***

## Kết luận

Sự kiện **AWS FCAJ Community Day - August 2026** mang lại nhiều góc nhìn thực chiến từ quá trình thiết kế, vận hành và tối ưu hệ thống cloud/AI tại doanh nghiệp — từ Serverless, lưu trữ phân tầng trên S3, Agentic AI Ops đến các hệ thống hỗ trợ ra quyết định có kiểm soát rủi ro. Những chia sẻ về đánh đổi kỹ thuật, quản lý chi phí và tư duy nguyên lý nền tảng là cơ sở hữu ích để áp dụng cho các dự án tiếp theo.
