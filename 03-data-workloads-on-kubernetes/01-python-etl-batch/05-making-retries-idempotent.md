# Making Retries Idempotent

> Phase 3 — Data workloads on Kubernetes › Python ETL batch

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Making retries idempotent** means ensuring that running the same logical ETL batch more than once — because Kubernetes retried a failed Pod, a CronJob overlapped, a node was drained, or an operator manually re-ran a backfill — produces the **same final state** and does **not** create duplicate rows, duplicate objects, duplicate side effects, or corrupt partial output.

Kubernetes does not give you exactly-once execution. A Job is a “run until it succeeds” controller, and the same program can be started more than once even with `parallelism: 1`, `completions: 1`, and `restartPolicy: Never`. The Job’s retry behavior is at-least-once from the application’s perspective. Idempotency is how you turn at-least-once execution into an **effectively-once** result.

Think of it this way:

- **Retry:** Kubernetes runs the Pod again.
- **Idempotency:** The second run is harmless — the sink ends up in the same state.
- **Idempotency key:** The stable identifier that makes “this is the same logical batch” knowable.
- **Side effect:** Anything outside the Pod that changed — a database row, an S3 object, an API call, a notification.

For example, a daily orders ETL job may be retried after writing half of its output. A correct design makes the retry either overwrite the same partition cleanly, upsert on the same business keys, or skip because the batch is already committed. An incorrect design appends the half-written batch again and doubles the row count.

The relationship looks like this:

```text
Kubernetes Job (at-least-once)
   │
   │ Pod fails → replacement Pod runs with the same logical inputs
   ▼
Application derives a stable batch_id
   │
   ├── database sink: unique key + UPSERT / transaction + dedup ledger
   ├── object storage: deterministic keys + manifest or single-object PUT
   ├── warehouse/table format: MERGE or transactional idempotent write
   └── external API: Idempotency-Key header or outbox
   │
   ▼
Same final state, no duplicated side effects
```

### How retries happen in Kubernetes

A retry is not only “the application threw an exception.” Retries come from several layers:

1. **Container restart:** With `restartPolicy: OnFailure`, the kubelet restarts the failed container in the same Pod. With `Never`, the Pod fails and the Job controller creates a replacement Pod.
2. **Pod replacement:** Node drain, node failure, eviction, or OOM kill can cause the Job controller to start a new Pod. Even an Indexed Job can occasionally start more than one Pod for the same index because of node failures, kubelet restarts, or evictions.
3. **Backoff retries:** Failed Pods are recreated with exponential backoff. `backoffLimit` defaults to 6, and the delay grows from 10s to 20s to 40s, capped at six minutes.
4. **Deadline termination:** `activeDeadlineSeconds` caps the total Job runtime and takes precedence over `backoffLimit`; a Job that is still retrying will be terminated when the deadline is reached.
5. **CronJob overlap:** A CronJob can start a new Job while the previous one is still running unless `concurrencyPolicy: Forbid` is set.
6. **Manual reruns and backfills:** An operator may delete and recreate a Job, or create a new Job with the same logical `run_date`. Kubernetes sees a new Job; the sink sees the same logical batch.
7. **Application-level retries:** The ETL code may retry a database write or an HTTP call internally. These retries happen *inside* one Pod and can multiply side effects if the operation is not idempotent.

The important consequence: **retry safety cannot depend on “the Job only runs once.”** It must hold for sequential retries, concurrent duplicates, and partial failures.

### At-least-once, at-most-once, and effectively-once

| Guarantee | What it means | Typical cause | ETL consequence |
|---|---|---|---|
| **At-most-once** | The batch may run zero or one time; failures can lose data | Checkpoint advanced before output commit; message acked before write | Data loss is possible |
| **At-least-once** | The batch runs one or more times; failures are retried | Kubernetes Job retries; queue redelivery | Duplicates are possible unless the sink is idempotent |
| **Effectively-once** | The batch may execute multiple times, but the final state is as if it ran once | At-least-once delivery + idempotent writes or transactional commits | The practical target for ETL |

“Exactly-once” is not a property Kubernetes provides for arbitrary Pods. Some table formats provide transactional or transaction-ID-based idempotent writes, but the edges of the pipeline still need idempotent handling. Treat “exactly-once” as a claim about the whole path, not about the Job controller.

### Idempotency is a property of the whole side-effect path

A Job is only idempotent if **every external effect** is safe to repeat:

- Database inserts and updates
- Object storage writes
- Search index updates
- External API calls
- Emails and notifications
- Metrics counters and audit events
- Downstream job triggers

A database upsert does not make the pipeline idempotent if the same run also sends a duplicate “batch complete” email. Conversely, an API with an `Idempotency-Key` header does not help if the database write appends rows without a unique key.

### Idempotency keys: stable identity, not a fresh UUID

The core design decision is how to identify a logical batch. The key should be:

- **Deterministic:** Derived from the logical inputs, not from the current time or a random UUID.
- **Stable across retries:** The same logical batch must produce the same key on every attempt.
- **Unique across different logical batches:** A different run date, source snapshot, or partition must produce a different key.
- **Recorded outside the Pod:** If the key must be remembered, store it in a durable sink, not in container-local memory or `/tmp`.

Good examples:

```text
daily_orders:2025-01-01
daily_orders:2025-01-01:source_snapshot=abc123
hourly_events:2025-01-01T14:00
backfill:orders:2024-01-01:2024-03-31
```

Poor examples:

```text
run-$(uuidgen)                 # new key on every retry
daily_orders:$(date +%F)       # changes at midnight; retry may use a different date
batch-$(date +%s)              # different every second
```

A UUID is not inherently wrong if it is **persisted before the first side effect** and reused on retry. But a Pod-local UUID is lost when the Pod is replaced, so the retry generates a new one. For batch ETL, a deterministic logical key is usually simpler and safer.

### Idempotency strategies by sink

| Sink | Idempotent pattern | Key idea | Main caveat |
|---|---|---|---|
| **Relational database** | `INSERT ... ON CONFLICT DO UPDATE` on a unique business key | One row per key; retries update instead of append | Requires a unique constraint; concurrent writers need conflict handling |
| **Relational database, full partition** | Transaction: delete partition, insert new rows, commit | Readers see old or new partition atomically under MVCC | Concurrent jobs on the same partition must be serialized or use upserts |
| **Relational database, batch ledger** | `processed_batches` table with `batch_id` primary key, written in the same transaction as the data | A duplicate `batch_id` means “already done” | The marker and the data must commit or roll back together |
| **Object storage, single object** | Deterministic key + overwrite with a single `PutObject` | S3 single-key updates are atomic; readers see old or new object, never partial | No multi-object atomicity |
| **Object storage, multiple files/partition** | Immutable attempt files + a manifest object written last; readers resolve the manifest | The manifest is the atomic commit point | Old attempt files need lifecycle cleanup |
| **Object storage, prevent duplicate creation** | Conditional `PutObject` with `If-None-Match: *` | First writer wins; second writer gets a conflict | Useful as a lock/marker, not as a full transaction |
| **Data warehouse / table format** | `MERGE` on a unique key, or transactional overwrite of a partition | The table format commits atomically | Depends on the engine and table format |
| **Delta Lake-style table** | Transaction ID (`app_id`, `version`) attached to the commit; duplicate write becomes a no-op | The commit log remembers the logical write | Version scheme must be monotonic and consistent |
| **Search index / document store** | Deterministic document ID + upsert | Same ID replaces the document | Reindexing may still need version checks |
| **Message queue** | Idempotent producer or consumer-side dedup on message ID | Duplicate delivery is ignored | At-least-once queues can redeliver after ack loss |
| **External HTTP API** | `Idempotency-Key` header, if the API supports it | Server deduplicates repeated requests | Not all APIs support it; crash between call and record can still duplicate |
| **Email / notification** | Outbox table + dedup on event ID | Write the event in the same transaction as the data; relay sends once per event | The relay itself must be idempotent |

### The commit-order rule

For any stateful sink, the order of operations matters:

```text
Wrong order:
  advance checkpoint  →  write output
  (crash between them = data loss; retry skips the write)

Also wrong:
  write output  →  crash  →  retry writes output again
  (duplicates unless the write is idempotent)

Correct order:
  write output idempotently  →  commit checkpoint / dedup marker
  (crash before marker = retry redoes the idempotent write; no loss, no duplicate)
```

The checkpoint must be **after** the output commit, and the output write must be **idempotent** because the crash can happen after the output but before the checkpoint. If the output and the checkpoint can be committed in the **same transaction**, that is the strongest pattern.

For object storage, there is no transaction spanning data objects and a checkpoint table. Use one of:

- A single atomic object write as the commit point.
- A manifest object written last, with immutable attempt files.
- A table format that provides transactional multi-file commits.

## Key points

- **Kubernetes is at-least-once for Jobs.** The same program can be started more than once even with a single completion and `restartPolicy: Never`. Idempotency is the application’s responsibility.
- **A Job succeeding does not prove exactly-once side effects.** A Pod can write output, then fail before exiting; the replacement Pod runs the same logical batch again.
- **`backoffLimit` is a retry budget, not a correctness mechanism.** The default is 6, with exponential backoff. A larger budget increases duplicate exposure; a smaller budget fails faster but does not make writes safe.
- **`activeDeadlineSeconds` caps total runtime**, not attempts, and takes precedence over `backoffLimit`. Use it to prevent a stuck retry loop from running indefinitely.
- **`podFailurePolicy` separates permanent failures from retryable ones.** `FailJob` can stop the Job immediately on a known bad exit code, `Ignore` can exclude evictions from the retry budget, and `Count` applies normal accounting. This prevents a configuration bug from burning through `backoffLimit`.
- **`restartPolicy: Never` creates a replacement Pod; `OnFailure` restarts the container in the same Pod.** Either way, the application must handle restarted execution, temporary files, locks, and incomplete output. Do not rely on container-local state surviving a retry.
- **Multiple Pods can run concurrently.** `parallelism > 1`, work-queue Jobs, or even rare duplicate starts for the same index mean idempotency must handle **concurrent** duplicates, not only sequential retries.
- **`concurrencyPolicy: Forbid` prevents CronJob overlap**, but it does not prevent manual reruns, backfills, or a new Job created from the same CronJob template. The sink still needs idempotency.
- **Idempotency keys must be deterministic and stable.** A new UUID, `now()`, or a timestamp on every attempt defeats deduplication. Derive the key from `run_date`, source snapshot, partition, or business keys.
- **Do not recompute the logical run date from `now()` on retry.** A retry that crosses midnight can derive a different date and process a different batch. Pass the logical date explicitly, or persist it in the Job spec/args.
- **A unique constraint is the enforcement mechanism.** “Check if the row exists, then insert” is a check-then-act race. Use a database unique index plus `ON CONFLICT`, or a conditional write.
- **PostgreSQL `INSERT ... ON CONFLICT DO UPDATE` is atomic under concurrency.** It guarantees an insert-or-update outcome, not a duplicate insert, when a unique constraint or index is present.
- **Add a newer-wins guard to upserts.** If an older retry can overwrite a newer row, data can regress. Use a `WHERE target.updated_at < EXCLUDED.updated_at` condition, or compare source versions.
- **A dedup marker must be committed in the same transaction as the data it protects.** If the marker commits but the data does not, retries skip the batch and data is lost. If the data commits but the marker does not, retries reprocess — which is safe only if the data write is idempotent.
- **For object storage, single-key `PUT` is atomic; multi-object “partition commit” is not.** S3 provides strong read-after-write consistency and atomic updates to a single key, but there is no atomic rename across keys. Do not treat “copy all files then delete old files” as an atomic commit.
- **A manifest object is the commit point for multi-file partitions.** Write immutable attempt files, then write `_manifest.json` with a single atomic `PutObject`. Readers resolve the manifest and ignore unreferenced files.
- **S3 conditional writes prevent overwrites, not duplicate processing.** `If-None-Match: *` makes a create fail if the key already exists. It is useful for a “first writer wins” marker or lock, but it does not make a multi-step pipeline transactional.
- **S3 versioning preserves old data; it does not deduplicate.** Versioning helps audit and recovery, but a retry still creates a new version. Readers must know which version or manifest to use.
- **Table formats can provide transactional idempotent writes.** Delta-style transaction identifiers make a repeated logical write a no-op by recording the `app_id` and version in the transaction log. This is stronger than a manual “check then write” pattern, but it depends on the format and engine.
- **dbt incremental models are not automatically idempotent.** Appending without a `unique_key` can duplicate boundary rows on rerun; a `unique_key` with `merge` or `delete+insert` updates matching rows instead of appending.
- **Full-table rebuilds are often naturally idempotent.** `CREATE OR REPLACE TABLE` or “delete partition + insert” replaces the old state. Incremental models require deliberate idempotency design.
- **Idempotency applies to side effects, not just rows.** Emails, webhooks, payments, metrics increments, and downstream job triggers can duplicate even if the database is correct. Use an outbox, an idempotency key, or a dedup ledger.
- **An outbox pattern solves the dual-write problem.** Write the business data and the “event to publish” row in one database transaction. A separate relay reads the outbox and publishes idempotently. This avoids the crash window between “write data” and “call the API.”
- **Application-level retries multiply attempts.** If the code retries three times and the Job retries three times, the sink can see nine attempts. Use one retry layer where possible, or ensure every layer uses the same idempotency key.
- **Retry only transient failures.** A missing required argument, a schema mismatch, or a permission error will not become valid on retry. Exit non-zero with a distinct code and let `podFailurePolicy` fail the Job immediately.
- **OOM kills are retried by default.** Exit code 137 usually means the memory limit is too low or the workload is buffering too much. Retrying without changing the limit can produce a loop of partial writes and duplicate side effects.
- **Log the idempotency key and the attempt identity.** Log `batch_id`, `run_date`, and the Pod/Job name at startup. This makes every run and retry reproducible from logs without logging credentials.
- **Test idempotency by running the same batch twice.** Compare row counts, checksums, object manifests, and side-effect counts. Then simulate a crash mid-write and run again.
- **Test concurrent duplicates.** Start two Jobs with the same `batch_id` and verify that one either wins cleanly or both converge to the same state without duplicates.
- **A dedup ledger can block legitimate reprocessing.** If the business logic changes and you need to recompute the same date, the ledger may say “already done.” Include a `pipeline_version` or explicit `force`/`revision` parameter in the key, and document how to replay.
- **Do not use `latest` image tags or mutable output paths as part of identity.** A rerun with a different image may produce different bytes under the same key. Use immutable image tags and record the code version with the batch record.
- **Deleting a Job or Pod does not undo side effects.** `kubectl delete job` removes the controller objects, not the database rows, S3 objects, or API calls. Cleanup must be a separate, deliberate operation.

## Commands / manifests

### 1. Job with a bounded retry policy and permanent-failure handling

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: etl-daily-2025-01-01
spec:
  backoffLimit: 3
  activeDeadlineSeconds: 7200
  ttlSecondsAfterFinished: 86400
  podFailurePolicy:
    rules:
      # Configuration/validation bug: fail the Job, do not retry.
      - action: FailJob
        onExitCodes:
          containerName: etl
          operator: In
          values: [2, 42]
      # Node drain/eviction: do not consume the retry budget.
      - action: Ignore
        onPodConditions:
          - type: DisruptionTarget
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: etl
          image: registry.example.com/etl:1.4.2
          args: ["--job", "daily_orders", "--run-date", "2025-01-01"]
          env:
            - name: BATCH_ID
              value: "daily_orders:2025-01-01"
            - name: RUN_DATE
              value: "2025-01-01"
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
```

Exit code 2 commonly means “bad CLI arguments” from `argparse`. Exit code 42 can be a project-defined validation failure. Both should fail the Job, not retry until `backoffLimit` is exhausted.

### 2. Derive a stable idempotency key in Python

```python
import hashlib
import os
import sys

def make_batch_id(job: str, run_date: str, source_snapshot: str | None = None) -> str:
    parts = [job, run_date]
    if source_snapshot:
        parts.append(f"snapshot={source_snapshot}")
    return ":".join(parts)

def make_content_key(batch_id: str, payload: bytes) -> str:
    digest = hashlib.sha256(payload).hexdigest()
    return f"{batch_id}:sha256={digest}"

def main() -> int:
    job = os.environ["ETL_JOB"]
    run_date = os.environ["RUN_DATE"]          # explicit, not now()
    snapshot = os.environ.get("SOURCE_SNAPSHOT")
    batch_id = make_batch_id(job, run_date, snapshot)
    print(f"batch_id={batch_id}")
    # The same batch_id must be passed to the sink, dedup table, and logs.
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

The key is derived from the logical batch, not from the Pod name or a random UUID.

### 3. PostgreSQL upsert with a newer-wins guard

```sql
CREATE TABLE orders (
    order_id       bigint PRIMARY KEY,
    customer_id    bigint NOT NULL,
    amount         numeric(12,2) NOT NULL,
    source_updated_at timestamptz NOT NULL,
    ingested_at    timestamptz NOT NULL DEFAULT now()
);
```

```sql
INSERT INTO orders (order_id, customer_id, amount, source_updated_at)
VALUES (%s, %s, %s, %s)
ON CONFLICT (order_id) DO UPDATE
SET customer_id = EXCLUDED.customer_id,
    amount = EXCLUDED.amount,
    source_updated_at = EXCLUDED.source_updated_at,
    ingested_at = now()
WHERE orders.source_updated_at < EXCLUDED.source_updated_at;
```

The `WHERE` clause prevents an older retry from overwriting a newer row. If the retry carries the same `source_updated_at`, the update is a no-op.

### 4. Dedup ledger in the same transaction as the data

```sql
CREATE TABLE processed_batches (
    batch_id     text PRIMARY KEY,
    run_date     date NOT NULL,
    completed_at timestamptz NOT NULL DEFAULT now()
);
```

```python
import psycopg

def write_batch(conn, batch_id: str, run_date: str, rows: list[tuple]) -> bool:
    with conn.transaction():
        # Try to claim the batch. If another attempt already committed it,
        # rowcount is 0 and this attempt should exit successfully without writing.
        with conn.cursor() as cur:
            cur.execute(
                """
                INSERT INTO processed_batches (batch_id, run_date)
                VALUES (%s, %s)
                ON CONFLICT (batch_id) DO NOTHING
                """,
                (batch_id, run_date),
            )
            if cur.rowcount == 0:
                print(f"batch {batch_id} already committed; skipping")
                return False

            # The data write and the dedup marker commit together.
            cur.executemany(
                """
                INSERT INTO orders (order_id, customer_id, amount, source_updated_at)
                VALUES (%s, %s, %s, %s)
                ON CONFLICT (order_id) DO UPDATE
                SET customer_id = EXCLUDED.customer_id,
                    amount = EXCLUDED.amount,
                    source_updated_at = EXCLUDED.source_updated_at
                WHERE orders.source_updated_at < EXCLUDED.source_updated_at
                """,
                rows,
            )
    return True
```

The `processed_batches` insert and the data writes are in one transaction. If the data write fails, the marker rolls back. If the marker already exists, the second attempt does not write data.

### 5. Serialize concurrent full-partition replacement

For a full-partition overwrite, use an advisory lock or a unique constraint so two attempts cannot delete and insert the same partition concurrently:

```sql
BEGIN;
SELECT pg_advisory_xact_lock(hashtext('daily_orders:2025-01-01'));
DELETE FROM orders WHERE run_date = '2025-01-01';
INSERT INTO orders (order_id, customer_id, amount, run_date)
SELECT order_id, customer_id, amount, '2025-01-01'
FROM staging_orders;
COMMIT;
```

The advisory lock is released at transaction end. This serializes attempts for the same logical partition; different partitions can proceed in parallel.

### 6. Object storage: single-object atomic write

For a single output file, write directly to the deterministic final key:

```python
s3.upload_file(
    "/tmp/output.parquet",
    "example-etl-output",
    "daily_orders/run_date=2025-01-01/part-00000.parquet",
)
```

A single-key `PUT` is atomic; a concurrent reader sees either the old object or the new object, never a partial object. A retry overwrites the same key with the same logical output.

### 7. Object storage: multi-file partition with a manifest commit

For a partition made of multiple files, do not let readers discover files by listing the prefix while a retry is rewriting them. Use immutable attempt files and a manifest written last:

```text
s3://example-etl-output/daily_orders/run_date=2025-01-01/
  attempt=7f3a/part-00000.parquet
  attempt=7f3a/part-00001.parquet
  _manifest.json
```

```python
import json
import uuid
import boto3

def write_partition(bucket: str, run_date: str, local_files: list[str]) -> None:
    s3 = boto3.client("s3")
    attempt = uuid.uuid4().hex[:8]
    prefix = f"daily_orders/run_date={run_date}"

    keys = []
    for i, path in enumerate(local_files):
        key = f"{prefix}/attempt={attempt}/part-{i:05d}.parquet"
        s3.upload_file(path, bucket, key)
        keys.append(key)

    manifest = {
        "run_date": run_date,
        "attempt": attempt,
        "files": keys,
    }
    s3.put_object(
        Bucket=bucket,
        Key=f"{prefix}/_manifest.json",
        Body=json.dumps(manifest).encode(),
        ContentType="application/json",
    )
```

Readers must read `_manifest.json` first and then read only the listed keys. A retry writes a new attempt prefix and replaces the manifest. Old attempt files become unreferenced and can be cleaned up with an S3 lifecycle rule. The manifest is the atomic commit point; the data files are immutable once written.

### 8. Conditional create for a “first writer wins” marker

If you need a marker that must not be overwritten, use S3 conditional writes:

```python
s3.put_object(
    Bucket="example-etl-output",
    Key="daily_orders/run_date=2025-01-01/_COMPLETE",
    Body=b"done",
    IfNoneMatch="*",
)
```

A second attempt gets a precondition failure instead of silently overwriting. This is useful for a completion marker or lock, but it is not a substitute for a multi-object transaction.

### 9. CronJob with overlap prevention

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: etl-daily
spec:
  schedule: "0 2 * * *"
  timeZone: "UTC"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 600
  jobTemplate:
    spec:
      backoffLimit: 3
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: etl
              image: registry.example.com/etl:1.4.2
              env:
                - name: BATCH_ID
                  value: "daily_orders:2025-01-01"
                - name: RUN_DATE
                  value: "2025-01-01"
```

`concurrencyPolicy: Forbid` prevents a new scheduled Job from starting while the previous one is still running. It does not prevent a manual `kubectl create job --from=cronjob/etl-daily`, so the sink must still be idempotent.

### 10. Test idempotency by running the same batch twice

```bash
# Run the Job once
kubectl apply -f job.yaml
kubectl wait --for=condition=complete job/etl-daily-2025-01-01 --timeout=600s

# Capture row count / checksum
kubectl exec <db-pod> -- psql -c \
  "SELECT count(*), md5(string_agg(order_id::text, ',' ORDER BY order_id)) FROM orders WHERE run_date = '2025-01-01';"

# Delete and recreate the same Job (same args, same BATCH_ID)
kubectl delete job etl-daily-2025-01-01
kubectl apply -f job.yaml
kubectl wait --for=condition=complete job/etl-daily-2025-01-01 --timeout=600s

# Compare: count and checksum must be identical
```

For object storage, compare the manifest and object count:

```bash
aws s3 cp s3://example-etl-output/daily_orders/run_date=2025-01-01/_manifest.json - | jq .
aws s3 ls s3://example-etl-output/daily_orders/run_date=2025-01-01/ --recursive | wc -l
```

### 11. Simulate a mid-write crash

```bash
# Start the Job, then delete the Pod after it begins writing
kubectl apply -f job.yaml
sleep 20
kubectl delete pod -l job-name=etl-daily-2025-01-01

# The Job controller creates a replacement Pod. Verify final state.
kubectl get pods -l job-name=etl-daily-2025-01-01 -w
kubectl logs -l job-name=etl-daily-2025-01-01 --tail=100
```

Then check for duplicate rows or partial objects. A correct design either overwrites, upserts, or skips the already-committed batch.

### 12. Inspect retries and exit codes

```bash
# Job status and failure reason
kubectl get job etl-daily-2025-01-01 -o jsonpath='{.status.conditions}'

# Pods created by the Job
kubectl get pods -l job-name=etl-daily-2025-01-01

# Previous container termination details (exit code, reason)
kubectl get pod <pod-name> \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}'

# Logs from the previous attempt
kubectl logs <pod-name> --previous
```

Exit code 137 usually means `OOMKilled`. Exit code 1 is a generic application failure. Exit code 2 is often argument parsing. Exit code 42 in the examples above is a deliberate permanent-failure code.

## Common failures & fixes

- **Duplicate rows after a Job retry**
  - Cause: The sink appends rows without a unique key; each attempt inserts the same batch again.
  - Fix: Add a unique constraint on the business key and use `INSERT ... ON CONFLICT DO UPDATE`; or use a `processed_batches` dedup ledger in the same transaction as the data.

- **Older retry overwrites newer data**
  - Cause: A delayed retry carries older values and unconditionally updates the row.
  - Fix: Add a newer-wins guard in the `ON CONFLICT DO UPDATE` `WHERE` clause, comparing `source_updated_at` or a version column.

- **Data missing after a retry**
  - Cause: The checkpoint or dedup marker was committed before the output write. A crash between them causes the retry to skip the batch.
  - Fix: Commit the checkpoint **after** the output, or commit output and marker in one transaction. Never advance the watermark before the data is durable.

- **Duplicates despite a dedup table**
  - Cause: The dedup marker was inserted in a separate transaction or after the data write. A crash between them leaves the data without the marker, so the retry writes again.
  - Fix: Put the marker and the data in the same transaction. If the sink is object storage, use an atomic manifest instead of a separate ledger table.

- **Concurrent duplicate processing**
  - Cause: Two attempts start at the same time — CronJob overlap, manual rerun, or Job parallelism — and both pass a “not processed yet” check before either commits.
  - Fix: Use a database unique constraint and `ON CONFLICT`; use `pg_advisory_xact_lock` to serialize the same partition; use S3 conditional create for a marker. Do not rely on check-then-act.

- **S3 readers see a partial partition**
  - Cause: The job uploads multiple files directly to the final prefix and a reader lists the prefix while the retry is halfway through.
  - Fix: Write immutable attempt files and a manifest object last; readers resolve the manifest. Or use a table format with transactional commits.

- **S3 “rename” is not atomic**
  - Cause: The code writes to a temporary key and then calls `copy_object` plus `delete_object`, assuming the move is atomic. S3 has no atomic rename across keys.
  - Fix: Use a single-key `PutObject` for atomic commit, or a manifest pointer. Do not use copy+delete as a transaction.

- **A retry creates a new object key every time**
  - Cause: The key includes a UUID, timestamp, or `now()`; each attempt writes to a different prefix.
  - Fix: Derive the key from the logical batch and content hash. If attempt-specific files are needed for a manifest, keep them unreferenced until the manifest swap and clean them up with lifecycle rules.

- **Idempotency key changes on retry**
  - Cause: The key is generated with `uuid4()` or `datetime.now()` inside the container, so a replacement Pod generates a different key.
  - Fix: Derive the key from stable inputs (`run_date`, job name, source snapshot). If a UUID is required, persist it externally before the first side effect and reuse it.

- **A configuration error burns the entire retry budget**
  - Cause: The application exits with a generic code for a permanent error, so the Job retries until `backoffLimit` is exhausted.
  - Fix: Use distinct exit codes for validation/configuration failures and a `podFailurePolicy` `FailJob` rule on those codes. Reserve retries for transient errors.

- **OOMKilled loops**
  - Cause: The memory limit is too low for the batch, and every retry is killed with exit code 137 after writing partial output.
  - Fix: Increase `resources.limits.memory`, reduce batch size or concurrency, and make partial writes idempotent. Consider a `podFailurePolicy` `FailJob` rule for exit code 137 if the limit cannot be fixed automatically.

- **CronJob runs overlap**
  - Cause: `concurrencyPolicy` defaults to `Allow`; a slow run is still active when the next schedule fires.
  - Fix: Set `concurrencyPolicy: Forbid` and make the sink idempotent. Overlap prevention is a scheduling control, not a correctness guarantee.

- **A manual backfill duplicates a scheduled run**
  - Cause: The backfill Job uses the same logical `run_date` as a scheduled Job, but a different Job name and no shared idempotency key.
  - Fix: Use the same deterministic `batch_id` in both Jobs. The sink should converge to the same state regardless of which Job writes first.

- **An external API call duplicates after a retry**
  - Cause: The API is not idempotent, and the Pod crashes after the call but before recording success.
  - Fix: Pass an `Idempotency-Key` if the API supports it; otherwise use an outbox table and a dedup event ID. Avoid calling non-idempotent APIs directly from the ETL transaction path.

- **A notification is sent twice**
  - Cause: The notification is sent inline after the database commit; a retry sends it again.
  - Fix: Write a notification event to an outbox table in the same transaction as the data. A relay sends it once per event ID and deduplicates on retry.

- **The dedup ledger blocks a legitimate reprocessing**
  - Cause: The pipeline logic changed, but the `batch_id` is unchanged, so the ledger says the batch is already done.
  - Fix: Include a `pipeline_version` or `revision` in the key when the output semantics change. Provide an explicit `--force` or `--replay` path that is audited.

- **The logical run date changes at midnight**
  - Cause: The container derives `RUN_DATE` from `now()`, and a retry after midnight computes the next day.
  - Fix: Pass the run date explicitly in `args` or env from the Job manifest. Do not recompute it from the wall clock inside a retryable Pod.

- **Idempotency only covers the database, not object storage**
  - Cause: The database upsert is correct, but the job also uploads output files with a new timestamped prefix on every attempt.
  - Fix: Treat every side effect as part of the idempotency design. Use deterministic object keys, a manifest, or cleanup of prior attempts before writing.

- **A “successful” Job still left duplicate objects**
  - Cause: The Job succeeded on the first attempt, but an earlier failed attempt had already uploaded objects under a different prefix. The successful attempt did not clean them up.
  - Fix: Use immutable attempt prefixes plus a manifest pointer, and lifecycle rules to delete unreferenced attempts. Or write to deterministic final keys so retries overwrite the same objects.

## References

- [Kubernetes documentation: Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [Kubernetes documentation: CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Kubernetes documentation: Pod failure policy](https://kubernetes.io/docs/concepts/workloads/controllers/job/#pod-failure-policy)
- [Amazon S3 documentation: Data consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#consistency)
- [Amazon S3 documentation: Conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [PostgreSQL documentation: INSERT — ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html)
- [dbt documentation: Idempotence in dbt](https://docs.getdbt.com/best-practices/idempotence)
- [dbt documentation: About incremental strategy](https://docs.getdbt.com/docs/build/incremental-strategy)
- [Delta documentation: Idempotent writes](https://docs.delta.io/kernel/rust/writing/idempotent_writes.html)
- [Kubernetes documentation: Backoff failure policy](https://kubernetes.io/docs/concepts/workloads/controllers/job/#pod-backoff-failure-policy)
