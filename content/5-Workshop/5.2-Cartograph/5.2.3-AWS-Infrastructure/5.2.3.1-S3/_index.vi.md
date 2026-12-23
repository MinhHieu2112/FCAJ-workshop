---
title: "Amazon S3 lưu cache tarball"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Nếu không có lớp cache trung gian, mỗi lần chạy lại phân tích hoặc SQS retry job thì Cartograph lại phải tải nguyên archive của repository từ GitHub. Bộ tải mã nguồn (`lib/pipeline/github.ts` và `lib/aws/s3.ts`) kiểm tra S3 bucket (`CARTOGRAPH_S3_CACHE_BUCKET`) theo đường dẫn `tarballs/<owner>/<repo>/<commitHash>.tar.gz` trước và chỉ tải từ GitHub khi cache miss.

---

### Bước 1 — Tạo S3 bucket riêng tư

Mở [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home) tại `<AWS_REGION>` (ví dụ `us-east-1`) và nhấn **Create bucket**.

1. Ở mục **General configuration**, giữ loại **General purpose** và nhập tên bucket duy nhất toàn cầu, chẳng hạn `cartograph-tarball-cache-<ACCOUNT_ID>-<AWS_REGION>`.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-1.png)

2. Tại **Object Ownership**, giữ nguyên **ACLs disabled (recommended)**.
3. Tại **Block Public Access settings for this bucket**, giữ dấu chọn **Block *all* public access**. Cartograph chỉ truy cập S3 qua request ký AWS SigV4 từ backend hoặc Lambda nên bucket này không bao giờ cần mở public.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-2.png)

4. Ở phần **Default encryption**, chọn **Server-side encryption with Amazon S3 managed keys (SSE-S3)**, bật **Bucket Key** rồi nhấn **Create bucket**.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-3.png)

Nếu muốn tạo bằng AWS CLI:

```bash
export S3_CACHE_BUCKET="cartograph-tarball-cache-${ACCOUNT_ID}-${AWS_REGION}"

aws s3api create-bucket \
  --bucket "$S3_CACHE_BUCKET" \
  --region "$AWS_REGION" \
  $([ "$AWS_REGION" != "us-east-1" ] && echo "--create-bucket-configuration LocationConstraint=$AWS_REGION")

aws s3api put-public-access-block \
  --bucket "$S3_CACHE_BUCKET" \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

---

### Bước 2 — Thiết lập lifecycle rule tự xóa sau 30 ngày

Do mỗi file nén được lưu theo commit SHA cố định, dung lượng cache sẽ phình dần nếu không dọn định kỳ. Mở bucket vừa tạo, chuyển sang tab **Management** và nhấn **Create lifecycle rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-1.png)

1. Đặt **Lifecycle rule name** là `expire-tarball-cache-30d`.
2. Chọn **Limit the scope of this rule using one or more filters** và nhập **Prefix** là `tarballs/`.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-2.png)

3. Đánh dấu **Expire current versions of objects**, điền **Days after object creation** là `30` rồi nhấn **Create rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-3.png)
![overview](/images/Cartograph/5-Workshop/s3-lifecycle-4.png)

Không cần thêm bucket policy công khai ở đây; sang mục `3.3`, chúng ta sẽ cấp quyền `s3:GetObject` và `s3:PutObject` cho riêng Lambda role trong phạm vi `arn:aws:s3:::<BUCKET_NAME>/tarballs/*`.

Lưu lại tên bucket để điền vào `.env.local` và cấu hình Lambda:

| Giá trị | Mô tả |
| --- | --- |
| `CARTOGRAPH_S3_CACHE_BUCKET` | Tên S3 bucket (ví dụ `cartograph-tarball-cache-<ACCOUNT_ID>-<AWS_REGION>`) |

Kiểm tra bucket đã sẵn sàng và cả bốn cờ chặn truy cập công khai đều đang bật `true`:

```bash
aws s3 ls
aws s3api get-public-access-block --bucket "$S3_CACHE_BUCKET"
```

{{% notice warning %}}
`lib/aws/s3.ts` giới hạn kích thước tarball cache tối đa 50 MB sau nén (`DEFAULT_MAX_BYTES = 50 * 1024 * 1024`) và áp dụng cơ chế **fail-open**. Nếu thiếu quyền S3 hoặc bucket chưa truy cập được, việc phân tích vẫn chạy bình thường bằng cách tải từ GitHub và log CloudWatch sẽ ghi cảnh báo `[cartograph/s3-cache] Cache read/write skipped`.
{{% /notice %}}
