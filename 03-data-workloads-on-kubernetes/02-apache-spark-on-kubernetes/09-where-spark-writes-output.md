# Where Spark Writes Output

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Where Spark writes output** is the decision about **which storage system receives the final result of a Spark job** — object storage (S3, GCS, Azure Blob, MinIO), a distributed filesystem (HDFS, NFS via PVC), or local disk inside the executor Pod — and the **write mechanics** that determine whether that output is **complete, non-duplicated, and survivable across retries**.

It is not just "the path in `.write.parquet(path)`." The path's **scheme** decides everything downstream: whether the write is atomic, whether speculative tasks can corrupt it, whether an executor failure produces duplicates, and whether the result survives after the Pod exits.

Think of it this way:

- **The output path is a storage contract.** `s3a://bucket/prefix` and `/data/output` behave completely differently under failure.
- **Local disk inside a Pod is ephemeral.** `emptyDir` volumes do not persist beyond the life of the Pod; anything written there disappears when the executor is replaced or the job ends.
- **Object storage is the cloud-native default.** For most Spark on Kubernetes, object storage is the primary data store; executors need only ephemeral storage for shuffle and temp files.
- **The committer is the write's transaction manager.** On HDFS it renames task files into place atomically; on S3 the classic committer is unsafe and must be replaced.

For example, the same DataFrame write can mean three different things:

```text
df.write.parquet("s3a://bucket/out/run_date=2025-01-01")   → object storage, needs S3-safe committer
df.write.parquet("/data/out/run_date=2025-01-01")          → executor Pod local disk, lost on Pod exit
df.write.parquet("hdfs:///warehouse/out")                  → distributed FS, classic committer is safe
```

### How Spark writes output on Kubernetes

1. **Executors write task attempts to a temporary job-attempt directory** under the output path — this is the `FileOutputCommitter` model Spark inherits from Hadoop. For HDFS, the driver then renames each task's files into the final directory at job commit.
2. **On object storage, rename is not native.** S3A implements `rename()` as copy + delete, which is not atomic and can fail partway through; the classic committer therefore risks loss or corruption on S3. The S3A committers are the safe alternative.
3. **The `OutputCommitCoordinator` enforces "first committer wins" per task.** If a speculative or retried attempt is already authorized to commit, other attempts for the same partition are denied. This is what prevents duplicate task output under speculation — but it is a Spark-level coordinator, not a storage-level transaction.
4. **After the job commits**, the temporary directory is cleaned up, and the `_SUCCESS` marker (if enabled) signals completion. The committer used can be identified from the `_SUCCESS` file: the classic committer writes a 0-byte file; S3A committers write a non-empty JSON file listing the committer.
5. **The output survives only if the storage is durable.** Executor Pod local disk (`emptyDir`) is deleted with the Pod; the driver Pod persists but does not hold data output. Object storage or a mounted PVC is where the result must land to outlive the job.

### Output targets compared

| Target | Persistence | Write atomicity | Speculation-safe by default? | Best for |
|---|---|---|---|---|
| **Object storage (S3, GCS, Azure Blob, MinIO)** | Durable, external | **Only with an S3A/object-store committer**; classic committer is unsafe | With S3A magic/directory committer, yes | Data lake output; cloud-native default |
| **Distributed filesystem (HDFS, NFS via PVC)** | Durable, external | Rename is atomic on HDFS | Yes (classic committer) | Workloads requiring POSIX/HDFS semantics |
| **Executor Pod local disk (`emptyDir`)** | **Ephemeral** — deleted with the Pod | Local rename is atomic on one node | Only within the Pod's lifetime | Shuffle spill, temp files — **never final output** |
| **Driver Pod local disk** | Persists only while the driver Pod exists | N/A for distributed writes | N/A | Small debug artifacts; not for production output |

### The S3 committer problem

The classic `FileOutputCommitter` assumes filesystem semantics S3 does not have: consistent directory listings and an O(1) atomic rename. S3A emulates rename as copy + delete, which can fail midway and leaves data in an unknown state; concurrent commits can produce a directory containing both processes' results. The S3A committers solve this:

| Committer | How it commits | Trade-off |
|---|---|---|
| **Classic `FileOutputCommitter`** | Task writes to temp dir; job commit renames files into final path | **Risks loss or corruption on S3**; commit time proportional to data size |
| **S3A "directory" committer** | Tasks write to a job-specific directory; job commit renames the directory | Atomic directory rename; still uses rename semantics |
| **S3A "magic" committer** | Tasks write to the final path with a magic prefix; job commit is a metadata operation only | **Fastest**; no per-file rename; requires target path to be empty on first write |

For safe, high-performance output to S3, the S3A committers must be explicitly selected — they are not the default. The magic committer is the highest-throughput option but requires the target path to be empty on first write; overwriting an existing result requires an explicit `mode("overwrite")`.

### Speculative execution and duplicate output

Speculation is a **silent data-loss and duplication hazard** when the sink is not speculation-safe. With `spark.speculation=true`, two attempts of the same task can run concurrently. The original attempt may finish and upload its file, then the speculative attempt fails and its partial output overwrites the correct file — or a killed speculative attempt truncates a valid file.

The `OutputCommitCoordinator` prevents duplicate commits at the Spark level, but only if the committer participates correctly. On S3, the classic committer does not give the same protection. The practical options are:

- Use an **S3A committer** that is speculation-safe (magic or directory).
- **Disable speculation** (`spark.speculation=false`) when the sink is not speculation-safe — a common recommendation for Spark on S3 alongside committer algorithm version 2.
- Ensure the output format's committer is speculation-aware; old `DirectParquetOutputCommitter` was removed precisely because speculation could overwrite correct output with a failed attempt's partial file.

### Partition overwrite and idempotency

`mode("overwrite")` without partition scoping **deletes the entire target path** before writing. For partitioned ETL this is rarely what you want: it wipes partitions the job did not touch, and a retry that writes a different set of partitions can destroy earlier work.

`spark.sql.sources.partitionOverwriteMode=dynamic` changes this: only the partitions present in the DataFrame are overwritten, and other partitions are left intact. This makes reruns of the same logical partition **idempotent** — the same partition is replaced with the same data rather than appended or duplicated. The default is `static`, which overwrites the whole table/path.

For non-partitioned output, idempotency requires a deterministic path: a retry overwrites the same files rather than adding new ones. A path that includes a timestamp or UUID produces a new output directory on every attempt, defeating deduplication.

### Local disk is not an output location

A frequent Kubernetes-specific failure: the job "succeeds" but no output appears in S3, because the code wrote to `/tmp/output` inside the executor Pods. Each executor writes to **its own node-local `/tmp`**, the driver cannot see those files, and the `emptyDir` is deleted when the Pod exits. The fix is to write directly to object storage (`s3a://…`) — Spark natively supports it, with no local intermediate step.

Writing locally and then uploading from the driver is a poor pattern: it requires `coalesce(1)` (which funnels all data through one task and risks driver OOM) or a custom upload step, and it introduces a crash window where partial output is uploaded. For batch data, direct writes to object storage are the recommended path.

## Key points

- **The output path's scheme decides the write semantics.** `s3a://` needs an object-store committer; `hdfs://`/PVC can use the classic committer; a bare local path is ephemeral.
- **Object storage is the default data store for cloud-native Spark.** Executors need only ephemeral local storage for shuffle and temp files.
- **Executor Pod local disk (`emptyDir`) does not persist beyond the Pod's lifetime.** Never use it for final output.
- **The classic `FileOutputCommitter` is unsafe on S3.** It relies on atomic rename, which S3A emulates as copy + delete; this risks loss or corruption.
- **S3A committers must be explicitly configured.** They are not the default; safe S3 output requires selecting a committer via `fs.s3a.committer.name` or the committer factory.
- **The magic committer is the fastest S3 commit path.** It performs only a metadata-level commit at job end, skipping per-file rename.
- **The magic committer requires the target path to be empty on first write.** Overwriting an existing result needs an explicit overwrite mode.
- **`_SUCCESS` tells you which committer ran.** A 0-byte `_SUCCESS` means the classic committer; a non-empty JSON means an S3A committer.
- **The `OutputCommitCoordinator` enforces "first committer wins" per task.** It is what protects against duplicate task commits under retries and speculation.
- **Speculation can corrupt output on non-speculation-safe sinks.** Disable speculation or use a committer that participates correctly.
- **`mode("overwrite")` without partition scoping deletes the whole path.** Use `partitionOverwriteMode=dynamic` to overwrite only the partitions present in the DataFrame.
- **Dynamic partition overwrite makes reruns idempotent for partitioned ETL.** The same partition is replaced, not appended.
- **The default `partitionOverwriteMode` is `static`.** Set `spark.sql.sources.partitionOverwriteMode=dynamic` explicitly.
- **Deterministic output paths make retries idempotent.** A path containing a timestamp or UUID produces a new output directory on every attempt.
- **Writing to executor-local `/tmp` is a common "output missing" cause.** Each executor writes to its own local disk; the driver cannot see it and the Pod's `emptyDir` is deleted on exit.
- **Write directly to object storage, not locally then upload.** Spark's native S3 write handles parallelism, retries, and temp-directory cleanup.
- **Coalescing to a single partition for a local write risks driver OOM.** It funnels all data through one task.
- **The driver Pod persists but does not hold output data.** Completed driver Pods keep logs; the data lives in the sink.
- **Executor failure after partial write is the duplicate-output window.** The job retries the failed task; the sink must overwrite or deduplicate, not append.
- **Kubernetes does not clean up output.** `kubectl delete pod` or `kubectl delete job` removes controller objects, not S3 objects or database rows.
- **The temporary directory is cleaned up only after a successful job commit.** A failed job can leave `_temporary` data under the output path.
- **Two concurrent jobs writing to the same output path can corrupt each other.** The commit coordinator is per-application; it does not arbitrate between separate Spark applications.

## Commands / manifests

### 1. Write directly to object storage (recommended)

```python
df.write \
  .mode("overwrite") \
  .partitionBy("run_date") \
  .parquet("s3a://example-bucket/daily_orders")
```

The `s3a://` scheme uses the Hadoop S3A connector; Spark creates a hidden temporary directory under the same filesystem and commits it at job end.

### 2. Configure the S3A magic committer

```bash
--conf spark.hadoop.fs.s3a.committer.name=magic \
--conf spark.hadoop.fs.s3a.committer.magic.enabled=true \
--conf spark.hadoop.mapreduce.outputcommitter.factory.scheme.s3a=org.apache.hadoop.fs.s3a.commit.S3ACommitterFactory
```

The factory property routes `s3a://` writes to the S3A committer factory; `fs.s3a.committer.name=magic` selects the metadata-only commit path.

### 3. Use the directory committer instead of magic

```bash
--conf spark.hadoop.fs.s3a.committer.name=directory \
--conf spark.hadoop.mapreduce.outputcommitter.factory.scheme.s3a=org.apache.hadoop.fs.s3a.commit.S3ACommitterFactory
```

The directory committer renames a job-specific directory at commit time and is less restrictive than magic about pre-existing target paths.

### 4. Disable speculation when the sink is not speculation-safe

```bash
--conf spark.speculation=false \
--conf spark.hadoop.mapreduce.fileoutputcommitter.algorithm.version=2
```

Algorithm version 2 commits each task's output as it finishes rather than waiting for the job, which pairs with disabling speculation for S3 workloads.

### 5. Dynamic partition overwrite for idempotent ETL reruns

```python
spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")

df.write \
  .mode("overwrite") \
  .partitionBy("run_date") \
  .parquet("s3a://example-bucket/daily_orders")
```

Only the `run_date` partitions present in `df` are replaced; other partitions remain untouched.

### 6. Verify which committer ran

```bash
# Read the _SUCCESS marker
aws s3 cp s3a://example-bucket/daily_orders/_SUCCESS - 2>/dev/null | head -c 500

# 0 bytes -> classic FileOutputCommitter
# Non-empty JSON -> S3A committer; the "committer" field names it
```

The `_SUCCESS` file's size and content distinguish the classic committer from the S3A committers.

### 7. Check for leftover temporary output after a failed job

```bash
aws s3 ls s3a://example-bucket/daily_orders/_temporary/ --recursive
```

A failed job may leave `_temporary` data under the output path. A successful commit cleans it up; a retry overwrites the temporary directory.

### 8. Confirm output is not on local disk

```bash
# If the write path has no scheme (or file://), it is local to the executor Pod
grep -R "\.parquet(\"/" etl/ || echo "no bare local output paths found"
```

A bare path such as `/data/output` writes to each executor's local filesystem, not to shared storage.

### 9. Inspect executor ephemeral storage usage

```bash
kubectl describe pod <executor-pod> -n spark-jobs | grep -A5 'EphemeralStorage'
kubectl exec <executor-pod> -n spark-jobs -- df -h /tmp
```

If output is accidentally written locally, ephemeral storage usage grows with data size and the Pod may be evicted when the node's ephemeral storage is exhausted.

## Common failures & fixes

- **Job succeeds but no output appears in S3**
  - Cause: The write path is a bare local path (for example `/tmp/output`), so each executor wrote to its own Pod's local disk, which is deleted on exit.
  - Fix: Write directly to `s3a://bucket/prefix`; verify the output path includes the scheme.

- **Output is slow to commit and warnings mention `FileOutputCommitter`**
  - Cause: The classic committer is renaming every file on S3, where rename is copy + delete.
  - Fix: Configure the S3A committer factory and `fs.s3a.committer.name=magic` (or `directory`).

- **`_SUCCESS` is 0 bytes and output is missing or corrupted**
  - Cause: The classic `FileOutputCommitter` committed the job on S3, which is not safe for object storage.
  - Fix: Switch to an S3A committer; do not use the classic committer on S3.

- **Speculative task overwrites correct output with partial data**
  - Cause: Speculation is enabled and the committer does not prevent a failed attempt from overwriting the successful attempt's file.
  - Fix: Use an S3A committer that participates in the commit protocol, or set `spark.speculation=false`.

- **`mode("overwrite")` deletes partitions the job did not touch**
  - Cause: `partitionOverwriteMode` is `static` (the default), so the whole path is cleared before writing.
  - Fix: Set `spark.sql.sources.partitionOverwriteMode=dynamic` and ensure the DataFrame contains the intended partitions.

- **Rerunning a job duplicates rows or files**
  - Cause: The sink appends, or the output path includes a timestamp/UUID so each attempt writes a new directory.
  - Fix: Use `mode("overwrite")` with dynamic partition overwrite, and a deterministic path per logical batch.

- **Magic committer fails on overwrite**
  - Cause: The magic committer requires the target path to be empty on first write.
  - Fix: Use explicit `mode("overwrite")`, or use the directory committer for paths that may already contain data.

- **Driver OOM after `coalesce(1)` before writing local output**
  - Cause: Funneling all data through one task to produce a single local file concentrates the dataset on the driver.
  - Fix: Write distributed output to object storage and let Spark produce multiple part files; compact downstream if a single file is required.

- **`FileNotFoundException` or path errors when mixing file APIs**
  - Cause: Using `java.io.File` with an `s3a://` path; the JVM file API does not understand object-store URIs.
  - Fix: Use Spark's DataFrame write API or the Hadoop `FileSystem` API for object storage paths.

- **Two jobs writing the same output path corrupt each other**
  - Cause: The `OutputCommitCoordinator` is per-application; it does not arbitrate between separate Spark applications.
  - Fix: Use unique paths per job or per logical batch; do not run concurrent writers against the same output directory.

## References

- [Running Spark on Kubernetes — persistent storage options and common pitfalls](https://github.com/sempervent/sempervent.github.io/blob/main/docs/best-practices/data-processing/spark/spark-on-kubernetes.md#1) — object storage as primary data store, ephemeral local storage for shuffle and temp files
- [Hadoop AWS documentation: Committing work to S3 with the S3A Committers](https://apache.googlesource.com/hadoop/+show/1a09da7400295cba7f9a39b58eb8fff735222935/hadoop-tools/hadoop-aws/src/site/markdown/tools/hadoop-aws/committers.md#1) — classic committer unsafe on S3, rename is copy + delete, first-committer-wins
- [Hadoop AWS documentation: S3A committer options and `_SUCCESS` marker](https://apache.googlesource.com/hadoop/+show/1a09da7400295cba7f9a39b58eb8fff735222935/hadoop-tools/hadoop-aws/src/site/markdown/tools/hadoop-aws/committers.md#1) — 0-byte `_SUCCESS` vs JSON, committer factory configuration
- [Volcengine: Configuring Spark to write DataFrames to S3 efficiently](https://www.volcengine.com/article/4598442#1) — classic committer warning, magic committer configuration, target-path-empty requirement
- [Volcengine: Spark dynamic allocation with FSx Lustre and shuffle tracking](https://www.volcengine.com/article/988906#1) — shuffle data persistence and executor lifecycle interaction
- [Apache Spark: OutputCommitCoordinator source](https://apache.googlesource.com/spark/+/refs/heads/master/core/src/main/scala/org/apache/spark/scheduler/OutputCommitCoordinator.scala) — "first committer wins" policy, task-attempt authorization
- [Apache Spark issue SPARK-10063: Remove DirectParquetOutputCommitter](https://issues.apache.org/jira/browse/SPARK-10063) — speculation with direct committer can overwrite correct output with partial data
- [Apache Spark documentation: Running on Kubernetes — local storage](https://spark.apache.org/docs/4.2.1/running-on-kubernetes.html#spark-properties) — `emptyDir` volumes do not persist beyond the Pod's life
- [AWS documentation: Dynamic partition overwrite mode](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-spark-configure.html) — `partitionOverwriteMode=dynamic` overwrites only written partitions; default is `static`
- [Volcengine: Spark overwrite mode on S3 deletes non-target partitions](https://www.volcengine.com/article/1167629#1) — dynamic partition overwrite for idempotent ETL
- [Volcengine: Spark writing to local `/tmp` produces no visible files](https://www.volcengine.com/article/1606798#1) — executor-local writes, driver cannot see them, direct S3 write recommended
- [Volcengine: Spark write to S3 FileNotFoundException and local-vs-S3 trade-off](https://www.volcengine.com/article/4469090#1) — cross-filesystem temp paths introduce consistency problems; direct write preferred
