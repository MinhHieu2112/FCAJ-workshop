---
title: "Amazon S3 tarball cache"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Re-running an analysis or retrying an SQS message should not force Cartograph to download the same repository tarball from GitHub every time. The fetcher (`lib/pipeline/github.ts` and `lib/aws/s3.ts`) checks an S3 bucket (`CARTOGRAPH_S3_CACHE_BUCKET`) for a cached archive at `tarballs/<owner>/<repo>/<commitHash>.tar.gz` and only falls back to GitHub on a cache miss.

---

### Step 1 — Create a private S3 bucket

Open the [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home) in your chosen `<AWS_REGION>` (for example, `us-east-1`) and click **Create bucket**.

1. Under **General configuration**, keep **General purpose** selected and enter a globally unique bucket name such as `cartograph-tarball-cache-<ACCOUNT_ID>-<AWS_REGION>`.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-1.png)

2. Under **Object Ownership**, leave **ACLs disabled (recommended)** selected.
3. Under **Block Public Access settings for this bucket**, keep **Block *all* public access** checked. Cartograph reads and writes archives exclusively through AWS SigV4-signed server and Lambda requests, so nothing in this bucket should ever be public.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-2.png)

4. Under **Default encryption**, choose **Server-side encryption with Amazon S3 managed keys (SSE-S3)** with **Bucket Key** enabled, then click **Create bucket**.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-3.png)

If you prefer creating it from the terminal:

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

### Step 2 — Add a 30-day lifecycle expiration rule

Because each cached object is keyed by an immutable commit SHA, older tarballs pile up quickly unless you expire them. Open your bucket, switch to the **Management** tab, and click **Create lifecycle rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-1.png)

1. Name the rule `expire-tarball-cache-30d`.
2. Choose **Limit the scope of this rule using one or more filters** and set **Prefix** to `tarballs/`.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-2.png)

3. Check **Expire current versions of objects**, set **Days after object creation** to `30`, and click **Create rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-3.png)
![overview](/images/Cartograph/5-Workshop/s3-lifecycle-4.png)

Leave the bucket policy empty here—in Module `3.3`, you will grant the Lambda worker role least-privilege `s3:GetObject` and `s3:PutObject` access scoped specifically to `arn:aws:s3:::<BUCKET_NAME>/tarballs/*`.

Record the bucket name for `.env.local` and your Lambda configuration:

| Value | Description |
| --- | --- |
| `CARTOGRAPH_S3_CACHE_BUCKET` | S3 bucket name (e.g., `cartograph-tarball-cache-<ACCOUNT_ID>-<AWS_REGION>`) |

Confirm the bucket exists and all four public access block flags return `true`:

```bash
aws s3 ls
aws s3api get-public-access-block --bucket "$S3_CACHE_BUCKET"
```

{{% notice warning %}}
`lib/aws/s3.ts` caps cached archives at 50 MB compressed (`DEFAULT_MAX_BYTES = 50 * 1024 * 1024`) and fails open. If S3 permissions are missing or the bucket cannot be reached, analyses still complete by downloading directly from GitHub, and CloudWatch Logs will record `[cartograph/s3-cache] Cache read/write skipped`.
{{% /notice %}}
