---
title: "Amazon S3 lưu cache tarball"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Bộ tải mã nguồn của Cartograph (`lib/pipeline/github.ts` và `lib/aws/s3.ts`) sử dụng một Amazon S3 bucket (`CARTOGRAPH_S3_CACHE_BUCKET`) để lưu cache file nén của repository theo khóa `tarballs/<owner>/<repo>/<commitHash>.tar.gz`. Cơ chế này giúp tránh tải lại mã nguồn từ GitHub khi chạy lại phân tích hoặc khi SQS thử lại job.

---

### Bước 1 — Tạo S3 bucket riêng tư

**Mục tiêu**

Tạo một S3 bucket có tên duy nhất toàn cầu, bật mã hóa mặc định và chặn hoàn toàn truy cập công khai.

**Hướng dẫn**

1. Truy cập [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home) và chọn `<AWS_REGION>` của bạn (ví dụ `us-east-1`).
2. Nhấn **Create bucket**.
3. Tại mục **General configuration**:
   - **Bucket type:** `General purpose`
   - **Bucket name:** Nhập tên duy nhất toàn cầu như `cartograph-cache-workshop-<ACCOUNT_ID>-<AWS_REGION>` (thay `<ACCOUNT_ID>` và `<AWS_REGION>` bằng giá trị của bạn).

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-1.png)

4. Tại **Object Ownership**, giữ nguyên **ACLs disabled (recommended)**.
5. Tại **Block Public Access settings for this bucket**, giữ tích **Block *all* public access**. Cartograph truy cập S3 thông qua các lời gọi server và Lambda được ký bằng AWS SigV4.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-2.png)

6. Tại **Default encryption**, chọn **Server-side encryption with Amazon S3 managed keys (SSE-S3)** và bật **Bucket Key**.
7. Nhấn **Create bucket**.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-3.png)

Hoặc tạo bằng AWS CLI:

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

### Bước 2 — Cấu hình Lifecycle Rule hết hạn cache

**Mục tiêu**

Tự động xóa các tarball cache cũ sau 30 ngày để kiểm soát dung lượng lưu trữ.

**Hướng dẫn**

1. Mở bucket vừa tạo trên S3 Console và chuyển sang tab **Management**.
2. Tại **Lifecycle rules**, nhấn **Create lifecycle rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-1.png)

3. Đặt **Lifecycle rule name** là `expire-tarball-cache-30d`.
4. Tại **Choose a rule scope**, chọn **Limit the scope of this rule using one or more filters** và nhập **Prefix**: `tarballs/`.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-2.png)

5. Tại **Lifecycle rule actions**, tích **Expire current versions of objects**.
6. Đặt **Days after object creation** bằng `30`, sau đó nhấn **Create rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-3.png)
![overview](/images/Cartograph/5-Workshop/s3-lifecycle-4.png)

*Lưu ý quyền IAM:* Không gắn bucket policy cho phép truy cập công khai. Ở bước `3.3`, bạn sẽ cấp quyền `s3:GetObject` và `s3:PutObject` cho Lambda execution role giới hạn đúng trong `arn:aws:s3:::<BUCKET_NAME>/tarballs/*`.

**Lưu các giá trị này**

| Giá trị | Mô tả |
| --- | --- |
| `CARTOGRAPH_S3_CACHE_BUCKET` | Tên S3 bucket (ví dụ `cartograph-tarball-cache-<ACCOUNT_ID>-<AWS_REGION>`) |

**Kiểm tra**

```bash
aws s3 ls
aws s3api get-public-access-block --bucket "$S3_CACHE_BUCKET"
```

Kết quả mong đợi: `aws s3 ls` liệt kê bucket mới tạo và `get-public-access-block` trả về cả 4 thuộc tính đều là `true`.

**Xử lý sự cố**

{{% notice warning %}}
`lib/aws/s3.ts` giới hạn kích thước file nén tối đa 50 MB (`DEFAULT_MAX_BYTES = 50 * 1024 * 1024`) và áp dụng cơ chế cache **fail-open**. Nếu thiếu quyền IAM S3, lượt phân tích vẫn chạy thành công nhờ fallback tải trực tiếp từ GitHub, đồng thời ghi cảnh báo `[cartograph/s3-cache] Cache read/write skipped` trong log. Hãy kiểm tra CloudWatch Logs nếu thấy cache S3 không được ghi.
{{% /notice %}}
