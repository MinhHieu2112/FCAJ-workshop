---
title: "Amazon S3 tarball cache"
date: 2026-12-18
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Cartograph's repository fetcher (`lib/pipeline/github.ts` and `lib/aws/s3.ts`) uses an Amazon S3 bucket (`CARTOGRAPH_S3_CACHE_BUCKET`) to cache compressed GitHub archives at `tarballs/<owner>/<repo>/<commitHash>.tar.gz`. Caching tarballs prevents repeated GitHub downloads when re-running analyses or retrying SQS jobs.

---

### Step 1 — Create the private S3 bucket

**Objective**

Provision a globally unique, private S3 bucket with encryption enabled and public access completely blocked.

**Instructions**

1. Open the [Amazon S3 Console](https://s3.console.aws.amazon.com/s3/home) and select your target `<AWS_REGION>` (e.g., `us-east-1`).
2. Click **Create bucket**.
3. Configure **General configuration**:
   - **Bucket type:** `General purpose`
   - **Bucket name:** Enter a globally unique name such as `cartograph-tarball-cache-<ACCOUNT_ID>-<AWS_REGION>` (replace `<ACCOUNT_ID>` and `<AWS_REGION>`).

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-1.png)

4. Under **Object Ownership**, keep **ACLs disabled (recommended)**.
5. Under **Block Public Access settings for this bucket**, keep **Block *all* public access** checked. Cartograph accesses S3 solely through AWS SigV4-signed server and Lambda requests.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-2.png)

6. Under **Default encryption**, select **Server-side encryption with Amazon S3 managed keys (SSE-S3)** and enable **Bucket Key**.
7. Click **Create bucket**.

![overview](/images/Cartograph/5-Workshop/s3-create-bucket-3.png)

Or create the bucket via AWS CLI:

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

### Step 2 — Configure a lifecycle expiration rule

**Objective**

Expire cached tarballs automatically after 30 days so storage costs stay bounded.

**Instructions**

1. Open your bucket in the S3 Console and go to the **Management** tab.
2. Under **Lifecycle rules**, click **Create lifecycle rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-1.png)

3. Set **Lifecycle rule name** to `expire-tarball-cache-30d`.
4. Under **Choose a rule scope**, select **Limit the scope of this rule using one or more filters** and enter **Prefix**: `tarballs/`.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-2.png)

5. Under **Lifecycle rule actions**, check **Expire current versions of objects**.
6. Set **Days after object creation** to `30`, then click **Create rule**.

![overview](/images/Cartograph/5-Workshop/s3-lifecycle-3.png)
![overview](/images/Cartograph/5-Workshop/s3-lifecycle-4.png)

*IAM permissions note:* Do not attach a public bucket policy. Later in Module `3.3`, you will grant the Lambda execution role least-privilege `s3:GetObject` and `s3:PutObject` permissions scoped strictly to `arn:aws:s3:::<BUCKET_NAME>/tarballs/*`.

**Save these values**

| Value | Description |
| --- | --- |
| `CARTOGRAPH_S3_CACHE_BUCKET` | S3 bucket name (e.g., `cartograph-tarball-cache-<ACCOUNT_ID>-<AWS_REGION>`) |

**Verification**

```bash
aws s3 ls
aws s3api get-public-access-block --bucket "$S3_CACHE_BUCKET"
```

Expected result: `aws s3 ls` lists your new bucket, and `get-public-access-block` returns all four flags set to `true`.

**Troubleshooting**

{{% notice warning %}}
`lib/aws/s3.ts` enforces a 50 MB compressed archive cap (`DEFAULT_MAX_BYTES = 50 * 1024 * 1024`) and implements **fail-open** cache behavior. If S3 permissions are missing, analyses still succeed by falling back to GitHub, and a warning appears in Lambda/Next.js logs (`[cartograph/s3-cache] Cache read/write skipped`). Always check CloudWatch Logs if you suspect S3 caching is bypassed.
{{% /notice %}}
