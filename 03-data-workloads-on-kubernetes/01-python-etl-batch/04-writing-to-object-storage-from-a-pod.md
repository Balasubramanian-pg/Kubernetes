# Writing to Object Storage from a Pod

> Phase 3 — Data workloads on Kubernetes › Python ETL batch

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Writing to object storage from a Pod** means an application running inside Kubernetes uploads data to an S3-compatible object store — Amazon S3, MinIO, Ceph RGW, or a cloud provider's object storage — using an SDK such as `boto3`, without relying on a mounted filesystem or a PersistentVolume.

It is the **sink side** of an ETL job. The Pod extracts and transforms data locally or in memory, then writes the result to object storage over HTTP(S) using the S3 API. The storage is not mounted into the container; it is a network service reached by endpoint URL and credentials.

Think of it this way:

- **Endpoint:** Where is the object store? (AWS regional endpoint, or in-cluster MinIO service DNS)
- **Credentials:** Who is writing? (IRSA, Pod Identity, or a static key in a Secret)
- **Client configuration:** How should `boto3` talk to it? (region, path-style, checksum behavior, chunk size)
- **Write pattern:** How is the data uploaded? (single `put_object`, `upload_file` with multipart, streaming)

For example, a daily ETL Pod may transform records into Parquet and upload to:

```text
s3://example-etl-output/daily_orders/run_date=2025-01-01/part-00000.parquet
```

The Pod does not need a PV. It needs a reachable endpoint, valid credentials, and a client configured for that endpoint's quirks.

The relationship looks like this:

```text
ETL Pod (namespace: etl)
   │
   │ boto3.client("s3", endpoint_url=..., region_name=...)
   │ credentials from: projected SA token (IRSA) / Pod Identity / Secret
   ▼
Object storage endpoint
   ├── AWS S3: s3.<region>.amazonaws.com
   ├── MinIO:  http://minio.minio.svc.cluster.local:9000
   └── Ceph RGW: https://rgw.example.com
   │
   ▼
Bucket → prefix → object key
```

### How writing to object storage from a Pod works

1. The Pod's **ServiceAccount** is associated with an identity: an IAM role via IRSA, an EKS Pod Identity association, or a static credential stored in a Kubernetes Secret.
2. The application constructs an S3 client. For AWS S3 with IRSA, `boto3` discovers temporary credentials from the projected service account token; **`region_name` must be set explicitly** or credential resolution can fail with `NoCredentialsError`.
3. The client sends `PutObject` or `UploadPart` requests to the endpoint. For non-AWS S3-compatible stores, `endpoint_url` points at the in-cluster service DNS or the external gateway.
4. For files larger than a threshold (commonly 8 MiB), `boto3` switches to **multipart upload**: the file is split into parts, uploaded concurrently, and finalized with `CompleteMultipartUpload`.
5. On success, the object appears at the target key. On failure, a non-zero exit code lets the Kubernetes Job retry.
6. Object storage is **not a filesystem**: there are no directories, no rename, and no append. The key is a flat name, and overwriting replaces the whole object.

### Credential mechanisms compared

| Mechanism | How the Pod gets credentials | Best for | Rotation | Main pitfall |
|---|---|---|---|---|
| **IRSA** (IAM Roles for Service Accounts) | Projected SA token exchanged for temporary IAM credentials | EKS, pod-level least privilege | Automatic | `region_name` not set → `NoCredentialsError` |
| **EKS Pod Identity** | EKS agent exchanges SA token via `AssumeRoleForPodIdentity` | Newer EKS clusters, simpler than IRSA | Automatic | Requires the Pod Identity agent DaemonSet |
| **Static keys in Secret** | `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` from `secretKeyRef` | Non-AWS S3 (MinIO, Ceph), local dev | Manual — rotate regularly | Keys leak if passed as empty strings or logged |
| **Instance profile** (node role) | EC2 metadata service | Legacy setups | Automatic | Grants *every* Pod on the node the role's permissions — avoid |

For **EKS**, IRSA and Pod Identity are the production choices. For **MinIO or Ceph**, static keys from a Secret are the normal path unless the cluster has its own identity federation.

### The empty-string credential trap

A subtle and common failure: application configuration defaults `aws_access_key_id` and `aws_secret_access_key` to `""` (empty string) rather than `None`. When passed explicitly to `boto3.client()`, **an empty string is used verbatim instead of falling back to the credential provider chain**. IRSA, Pod Identity, and instance profiles all stop working, producing `AuthorizationHeaderMalformed: a non-empty Access Key (AKID) must be provided` or `NoCredentialsError`.

The fix is to **omit the credential arguments entirely** when no static keys are configured, so `boto3` walks its default chain:

```python
# Wrong: empty strings override the chain
boto3.client("s3", aws_access_key_id="", aws_secret_access_key="")

# Right: only pass keys when they are real
kwargs = {"endpoint_url": endpoint, "region_name": region}
if access_key:
    kwargs["aws_access_key_id"] = access_key
    kwargs["aws_secret_access_key"] = secret_key
boto3.client("s3", **kwargs)
```

### S3-compatible store quirks

Non-AWS S3 implementations are *mostly* compatible, not *fully* compatible. Two configuration points matter most:

**Checksum calculation.** Newer `boto3`/`botocore` versions calculate request checksums by default. Some S3-compatible services (including certain Ceph RGW and on-premises deployments) do not support chunked uploads without an explicit `Content-Length`, producing `ValidationError` or `NotFound` during `UploadPart`. Setting `request_checksum_calculation="WHEN_REQUIRED"` and `response_checksum_validation="WHEN_REQUIRED"` resolves this.

**`Expect: 100-continue`.** `boto3` by default sends headers first with `Expect: 100-continue` and waits for the server's `100 Continue` before sending the body. Ceph RGW in some configurations does not send that interim response, causing the upload to hang or fail. A `before-send` hook that removes the `Expect` header is the common workaround.

## Key points

- **Object storage is a network service, not a volume.** You need an endpoint URL and credentials; you do not mount a PV.
- **`region_name` is mandatory for IRSA.** Without it, `boto3` may fail to discover the projected SA token credentials and raise `NoCredentialsError`.
- **Never pass empty-string credentials.** `aws_access_key_id=""` disables the default credential chain. Omit the parameter when no static key exists.
- **Use `upload_file`, not `put_object`, for anything that may exceed ~100 MB.** `put_object` requires the whole body in memory or a seekable file; `upload_file` streams and uses multipart automatically.
- **`upload_file` still has a memory ceiling.** Multipart concurrency and part size determine peak memory. With `max_concurrency=5` and `multipart_chunksize=64MiB`, a large upload can buffer hundreds of MiB and trigger `OOMKilled` (exit code 137).
- **Tune `TransferConfig` to the Pod's memory limit.** Lower `max_concurrency` (2–3) and `multipart_chunksize` (8–16 MiB) when `resources.limits.memory` is tight. Alternatively, set `use_threads=False` for a simpler, slower, lower-memory path.
- **Stream from disk with a file object, not `BytesIO`.** `s3.upload_fileobj(fileobj, bucket, key)` reads from the file object incrementally; `upload_file` on a path does the same. Avoid reading the whole payload into a `bytes` variable before upload.
- **`boto3` does not follow HTTP redirects by default for some S3-compatible endpoints.** If the endpoint returns 307/308, verify `endpoint_url` scheme (`http` vs `https`) and path-style settings.
- **Path-style addressing is often required for MinIO and Ceph.** Set `config=Config(s3={"addressing_style": "path"})` when the bucket is not a subdomain of the endpoint.
- **`AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED`** is the environment-variable form of the checksum fix. Set it in the Pod `env` to apply it globally without code changes.
- **Bucket must exist before the write.** `PutObject` does not create a bucket. Create it once (via IaC, `mc mb`, or `aws s3 mb`) and treat it as infrastructure.
- **IAM permissions for writing:** `s3:PutObject` on `arn:aws:s3:::<bucket>/<prefix>/*`, and `s3:AbortMultipartUpload` if multipart is used. `s3:ListBucket` is only needed if the code lists objects. Scope the resource ARN to the output prefix, not `*`.
- **IRSA trust policy must match the ServiceAccount namespace and name.** A role annotated for `etl/etl-writer` will not work for `default/etl-writer`.
- **Pod must reference the ServiceAccount.** IRSA only takes effect if `spec.serviceAccountName` (or the Deployment's `serviceAccountName`) is set to the annotated SA. The `default` SA rarely has the annotation.
- **Do not use node instance profiles for workload S3 access.** Every Pod on the node inherits the node role's permissions, which breaks least privilege. Use IRSA or Pod Identity.
- **Object keys are flat.** `daily_orders/2025-01-01/part-00000.parquet` is a key with slashes, not a directory tree. There is no atomic rename; a "rename" is copy + delete.
- **Overwrites are whole-object replacements.** Writing the same key twice replaces the object. For idempotent retries, use a deterministic key (include `run_date` and a content hash) so a retry overwrites identical bytes rather than duplicating data.
- **Retries on non-zero exit reuse the same keys.** The Job's `backoffLimit` re-runs the Pod; make writes idempotent or use unique keys per attempt and clean up on success.
- **Log the bucket and key, not the credentials.** A startup log line `uploading to s3://bucket/prefix/run_date=...` makes every run reproducible from logs without leaking secrets.
- **`NoCredentialsError` and `AuthorizationHeaderMalformed` are credential-chain problems, not permission problems.** Check region, empty-string keys, and SA annotation before touching IAM policies.
- **`AccessDenied` is an IAM/permission problem.** Check the role's policy resource ARN, the bucket policy, and whether the role is actually attached to the Pod's SA.
- **`OOMKilled` during upload is a client-side buffering problem.** Inspect `kubectl describe pod` for exit code 137 and last state `OOMKilled`; reduce concurrency and chunk size before raising the memory limit.
- **Multipart uploads leave orphaned parts if the Pod dies.** S3 lifecycle rules can abort incomplete multipart uploads after N days; configure one on the output bucket.

## Commands / manifests

### 1. IRSA: ServiceAccount with IAM role annotation

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: etl-writer
  namespace: etl
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::111122223333:role/etl-s3-writer
```

The IAM role's trust policy must allow `sts:AssumeRoleWithWebIdentity` for this namespace and ServiceAccount. The role's permission policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:AbortMultipartUpload"
      ],
      "Resource": "arn:aws:s3:::example-etl-output/daily_orders/*"
    }
  ]
}
```

`s3:ListBucket` is deliberately omitted — the ETL job writes to a known prefix and does not list.

### 2. Job referencing the ServiceAccount

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: etl-daily-2025-01-01
  namespace: etl
spec:
  backoffLimit: 2
  template:
    spec:
      serviceAccountName: etl-writer     # ← IRSA only applies if set
      restartPolicy: Never
      containers:
        - name: etl
          image: registry.example.com/etl:1.4.2
          args: ["--job", "daily_orders", "--run-date", "2025-01-01"]
          env:
            - name: AWS_REGION
              value: "us-east-1"
            - name: OUTPUT_BUCKET
              value: "example-etl-output"
            - name: OUTPUT_PREFIX
              value: "daily_orders"
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
```

No `AWS_ACCESS_KEY_ID` or Secret volume. Credentials come from the projected SA token.

### 3. `boto3` client for AWS S3 with IRSA

```python
import os
import boto3

def make_s3_client():
    return boto3.client(
        "s3",
        region_name=os.environ["AWS_REGION"],   # required for IRSA
        # No access_key / secret_key: let boto3 use the credential chain
    )

def upload_file(local_path: str, bucket: str, key: str) -> None:
    s3 = make_s3_client()
    s3.upload_file(local_path, bucket, key)
    print(f"uploaded {local_path} -> s3://{bucket}/{key}")
```

The absence of `aws_access_key_id` and `aws_secret_access_key` is intentional — that is what lets IRSA work.

### 4. Static credentials for MinIO or Ceph via Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: minio-credentials
  namespace: etl
type: Opaque
stringData:
  access-key: "minio-writer"
  secret-key: "replace-with-real-secret"
```

```yaml
containers:
  - name: etl
    image: registry.example.com/etl:1.4.2
    env:
      - name: S3_ENDPOINT
        value: "http://minio.minio.svc.cluster.local:9000"
      - name: AWS_ACCESS_KEY_ID
        valueFrom:
          secretKeyRef:
            name: minio-credentials
            key: access-key
      - name: AWS_SECRET_ACCESS_KEY
        valueFrom:
          secretKeyRef:
            name: minio-credentials
            key: secret-key
      - name: AWS_REGION
        value: "us-east-1"                 # MinIO ignores it but boto3 needs a value
      - name: AWS_REQUEST_CHECKSUM_CALCULATION
        value: "WHEN_REQUIRED"
      - name: AWS_RESPONSE_CHECKSUM_VALIDATION
        value: "WHEN_REQUIRED"
```

The two checksum variables avoid the `ValidationError`/`NotFound` failure on S3-compatible stores that reject chunked uploads without `Content-Length`.

### 5. `boto3` client for S3-compatible stores

```python
import os
import boto3
from botocore.config import Config

def make_s3_client():
    return boto3.client(
        "s3",
        endpoint_url=os.environ["S3_ENDPOINT"],
        region_name=os.environ.get("AWS_REGION", "us-east-1"),
        aws_access_key_id=os.environ["AWS_ACCESS_KEY_ID"],
        aws_secret_access_key=os.environ["AWS_SECRET_ACCESS_KEY"],
        config=Config(
            s3={"addressing_style": "path"},          # MinIO / Ceph often need this
            request_checksum_calculation="when_required",
            response_checksum_validation="when_required",
        ),
    )
```

`addressing_style="path"` makes the client send `http://endpoint/bucket/key` instead of `http://bucket.endpoint/key`. Path-style is the safer default for in-cluster MinIO and Ceph RGW.

### 6. Large-file upload with bounded memory

```python
from boto3.s3.transfer import TransferConfig

def upload_large(local_path: str, bucket: str, key: str) -> None:
    s3 = make_s3_client()
    config = TransferConfig(
        multipart_threshold=64 * 1024 * 1024,      # switch to multipart at 64 MiB
        multipart_chunksize=16 * 1024 * 1024,      # 16 MiB per part
        max_concurrency=2,                          # bounded parallelism
        use_threads=True,
    )
    s3.upload_file(local_path, bucket, key, Config=config)
    print(f"uploaded {local_path} -> s3://{bucket}/{key}")
```

`max_concurrency=2` with `multipart_chunksize=16MiB` caps in-flight buffers at roughly 32–48 MiB, well within a 512 MiB limit. Raising both values increases throughput but risks `OOMKilled`.

### 7. Streaming upload from an open file

For generated output (for example, a Parquet file written to `/tmp`), pass the path directly:

```python
s3.upload_file("/tmp/output.parquet", bucket, key)
```

For an in-memory buffer, use `upload_fileobj` so `boto3` reads in chunks instead of requiring a second full copy:

```python
import io
buf = io.BytesIO(b"col1,col2\n1,2\n")
buf.seek(0)
s3.upload_fileobj(buf, bucket, "small/result.csv")
```

Avoid `s3.put_object(Bucket=..., Key=..., Body=large_bytes)` for anything large — the body must already be fully materialized in memory.

### 8. Remove `Expect: 100-continue` for Ceph RGW

If uploads hang against Ceph RGW despite valid credentials and endpoint, add a `before-send` hook that strips the `Expect` header:

```python
import boto3

def remove_expect_header(request, **kwargs):
    request.headers.pop("Expect", None)

s3 = boto3.client("s3", endpoint_url=endpoint, region_name=region)
s3.meta.events.register("before-send.s3.PutObject", remove_expect_header)
s3.meta.events.register("before-send.s3.UploadPart", remove_expect_header)
```

This works around the case where RGW returns an error or stalls without sending `100 Continue`.

### 9. Verify credentials and permissions from inside the Pod

```bash
# Which ServiceAccount is the Pod using?
kubectl get pod <pod-name> -o jsonpath='{.spec.serviceAccountName}{"\n"}'

# Is the IRSA annotation present on the SA?
kubectl get sa etl-writer -n etl -o jsonpath='{.metadata.annotations}{"\n"}'

# Are the projected token env vars visible in the container?
kubectl exec <pod-name> -- env | grep -E 'AWS_(WEB_IDENTITY|ROLE_ARN|REGION)'

# Can the Pod write? (use a tiny probe key)
kubectl exec <pod-name> -- python -c "
import boto3, os
s3 = boto3.client('s3', region_name=os.environ['AWS_REGION'])
s3.put_object(Bucket=os.environ['OUTPUT_BUCKET'], Key='_probe/hello.txt', Body=b'ok')
print('write ok')
"
```

If the probe fails with `NoCredentialsError`, the credential chain is broken (region or empty-string keys). If it fails with `AccessDenied`, the IAM policy or bucket policy is wrong.

### 10. Inspect a failed upload

```bash
# Exit code and last state — 137 means OOMKilled
kubectl describe pod <pod-name> | grep -A5 'Last State'

# Application logs — the boto3 exception type narrows the cause
kubectl logs <pod-name> | tail -50

# Check for orphaned multipart uploads (optional cleanup)
aws s3api list-multipart-uploads --bucket example-etl-output
```

### 11. Recommended environment variables for S3-compatible stores

```yaml
env:
  - name: AWS_REGION
    value: "us-east-1"
  - name: AWS_REQUEST_CHECKSUM_CALCULATION
    value: "WHEN_REQUIRED"
  - name: AWS_RESPONSE_CHECKSUM_VALIDATION
    value: "WHEN_REQUIRED"
  - name: AWS_MAX_ATTEMPTS
    value: "3"
  - name: AWS_RETRY_MODE
    value: "standard"
```

`AWS_MAX_ATTEMPTS` and `AWS_RETRY_MODE` bound retry behavior on transient network errors; the defaults are usually fine, but explicit values make retry storms easier to reason about.

## Common failures & fixes

- **`NoCredentialsError: Unable to locate credentials`**
  - Cause: IRSA is configured but `region_name` is missing from the `boto3.client()` call, so the SDK cannot resolve the projected SA token. Or the Pod does not use the annotated ServiceAccount.
  - Fix: Set `region_name` explicitly. Confirm `kubectl get pod -o jsonpath='{.spec.serviceAccountName}'` matches the annotated SA.

- **`AuthorizationHeaderMalformed: a non-empty Access Key (AKID) must be provided`**
  - Cause: `aws_access_key_id=""` and `aws_secret_access_key=""` were passed explicitly, disabling the credential chain even though IRSA/Pod Identity is present.
  - Fix: Omit the credential kwargs when no static key exists. Build the client kwargs conditionally.

- **`AccessDenied` on `PutObject`**
  - Cause: The IAM role lacks `s3:PutObject` on the target bucket/prefix, the resource ARN is too narrow, or a bucket policy denies the role.
  - Fix: Compare the role's policy resource ARN with the actual key prefix. Check for an explicit `Deny` in the bucket policy. Confirm the role ARN in the SA annotation matches the role you edited.

- **`ValidationError` or `NotFound` during `UploadPart` against an S3-compatible store**
  - Cause: The service does not support chunked uploads without `Content-Length`, and `boto3`'s default checksum calculation triggers that path.
  - Fix: Set `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` and `AWS_RESPONSE_CHECKSUM_VALIDATION=WHEN_REQUIRED` in the Pod env, or pass the equivalent `Config` fields.

- **Upload hangs against Ceph RGW**
  - Cause: `boto3` sends `Expect: 100-continue` and RGW does not respond with `100 Continue`, so the body is never sent.
  - Fix: Register a `before-send` hook that removes the `Expect` header on `PutObject` and `UploadPart`.

- **Pod is `OOMKilled` (exit code 137) during a large upload**
  - Cause: Multipart concurrency and chunk size buffer too much data in memory; or the code reads the whole payload into a `bytes` object before uploading.
  - Fix: Lower `max_concurrency` (2–3) and `multipart_chunksize` (8–16 MiB) in `TransferConfig`. Use `upload_file`/`upload_fileobj` instead of `put_object`. Raise `resources.limits.memory` only after tuning.

- **Upload succeeds from a laptop but fails from the Pod**
  - Cause: The Pod's network cannot reach the endpoint (NetworkPolicy, egress restriction, wrong DNS name), or the endpoint URL uses the wrong scheme.
  - Fix: From the Pod, test connectivity with `curl -v <endpoint>` or a Python `put_object` probe. For MinIO, use the in-cluster service DNS (`http://minio.minio.svc.cluster.local:9000`), not an external hostname.

- **`EndpointConnectionError` or DNS resolution failure**
  - Cause: `endpoint_url` points at a public hostname the Pod cannot resolve, or a missing FQDN with trailing dot.
  - Fix: Use the in-cluster service name and namespace. Verify with `kubectl exec <pod> -- nslookup minio.minio.svc.cluster.local`.

- **`NoSuchBucket`**
  - Cause: The bucket does not exist, or the endpoint resolves to a different S3 implementation than the one where the bucket was created.
  - Fix: Create the bucket once as infrastructure. Confirm `endpoint_url` and bucket name match the same store.

- **Object is uploaded but appears empty or truncated**
  - Cause: The file handle was not rewound (`seek(0)`) before `upload_fileobj`, or the writer was not flushed/closed before upload.
  - Fix: Call `buf.seek(0)` after writing to a `BytesIO`. Close file handles before passing the path to `upload_file`.

- **Retries create duplicate objects**
  - Cause: Each attempt writes to a different key (for example, including a timestamp or UUID), and the Job's `backoffLimit` retries on failure.
  - Fix: Use a deterministic key per logical output (`.../run_date=2025-01-01/part-00000.parquet`) so retries overwrite identical bytes. If unique keys are required, clean up prior attempts on success.

- **`RequestTimeTooSkewed`**
  - Cause: The node or container clock is skewed relative to the object store, invalidating SigV4 signatures.
  - Fix: Ensure NTP is running on nodes. In the container, verify `date -u` is accurate. This is an infrastructure issue, not an application bug.

- **IRSA works for `GetObject` but not `PutObject`**
  - Cause: The IAM policy grants `s3:GetObject` on the bucket ARN but omits `s3:PutObject` on the object ARN, or the resource ARN does not include the target prefix.
  - Fix: Add `s3:PutObject` (and `s3:AbortMultipartUpload` if multipart is used) on `arn:aws:s3:::<bucket>/<prefix>/*`. `GetObject` and `PutObject` operate on object ARNs, not the bucket ARN.

## References

- [AWS documentation: IAM Roles for Service Accounts (IRSA)](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- [AWS documentation: EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [boto3 documentation: S3 `upload_file` and `TransferConfig`](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/customizations/s3.html)
- [boto3 documentation: Configuration](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html)
- [botocore documentation: `Config` reference](https://botocore.amazonaws.com/v1/documentation/api/latest/reference/config.html)
- [MinIO documentation: Python SDK](https://min.io/docs/minio/linux/developers/python/minio-py.html)
- [Ceph documentation: RGW and S3 compatibility](https://docs.ceph.com/en/latest/radosgw/s3/)
- [Kubernetes documentation: Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
