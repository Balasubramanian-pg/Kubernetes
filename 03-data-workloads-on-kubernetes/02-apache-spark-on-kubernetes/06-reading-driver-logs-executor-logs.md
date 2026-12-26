# Reading Driver Logs & Executor Logs

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Reading driver logs and executor logs** is how you diagnose a Spark application on Kubernetes at the container level: `kubectl logs` for **live output**, `kubectl describe pod` for **scheduling and termination events**, and the Spark UI / History Server for **structured job, stage, and task state** that survives the Pods.

The single most important fact is an **asymmetry in log lifetime**:

- **Driver Pod logs survive completion.** When an application finishes, executor Pods terminate and are cleaned up, but the driver Pod persists in `Completed` state with its logs until it is garbage-collected or manually deleted.
- **Executor Pod logs disappear with the Pod.** Spark deletes executor Pods as soon as they finish or fail, and their logs go with them. A `kubectl logs` on an executor that has already been removed returns nothing.

This asymmetry drives the entire logging strategy. The driver log is a durable, in-cluster artifact you can read after the fact; the executor log is **ephemeral** and must be captured while the Pod is alive, or shipped somewhere durable before the Pod disappears.

Think of it this way:

- **Driver log:** Scheduling decisions, DAG construction, executor allocation, application-level aborts. The first place to look when a job fails.
- **Executor log:** Task execution, OOM kills, shuffle fetch failures, Python worker tracebacks. Explains *what* went wrong inside a task.
- **`describe pod` events:** *Why Kubernetes* killed or failed to schedule the Pod — `OOMKilled`, `Evicted`, `NodeLost`, insufficient CPU, untolerated taint.
- **Spark UI / History Server:** Stage and task state, metrics, and (when configured) links to executor logs.

For example, a job that fails after “Lost executor N” requires two different log reads: the **driver log** shows the executor-loss event and the decision to abort or retry; the **executor log** (if captured before deletion) shows the task-level exception or OOM.

### How log reading works on Kubernetes

1. **Live Pods:** `kubectl logs <pod>` streams the container's stdout/stderr. The driver container is usually named `spark-kubernetes-driver`; executor Pods have their own container (commonly `spark-kubernetes-executor`).
2. **`kubectl describe pod`** shows `Events`, `Last State`, and exit codes — the Kubernetes-level cause, independent of Spark's own error messages.
3. **Completed driver Pods** remain queryable with `kubectl logs` because the Pod object and its container logs are still present until cleanup.
4. **Failed executor Pods** may be replaced by the driver; once the failed Pod is deleted, its logs are gone unless a log collection mechanism captured them.
5. **Spark UI** on port 4040 (reachable via `kubectl port-forward`) shows stage/task details while the application runs; **History Server** replays event logs for completed applications.
6. **Log shipping** to object storage (S3, GCS, ADLS) or a cluster logging pipeline is the production answer for executor logs and for driver logs after driver Pod cleanup.

### Driver vs executor log characteristics

| Aspect | Driver log | Executor log |
|---|---|---|
| **Pod lifecycle after app completes** | Persists in `Completed` state | Pod is deleted; logs disappear |
| **Readable with `kubectl logs` after completion** | **Yes**, until Pod is cleaned up | **No** — Pod is gone |
| **Container name** | `spark-kubernetes-driver` | `spark-kubernetes-executor` (or default) |
| **What it explains** | DAG, scheduling, executor allocation, app aborts | Task execution, OOM, shuffle fetch failures |
| **Typical failure signal** | `Lost executor`, `Max number of executor failures`, `OutOfMemoryError` on driver | Task `OutOfMemoryError`, Python traceback, exit code 137 |
| **Default output target** | Pod stdout/stderr | Pod stdout/stderr |
| **Retention risk** | Driver Pod cleanup deletes the log | Pod deletion deletes the log immediately |
| **Primary durable fix** | Don't delete the driver Pod until logs are collected; ship to S3 | Ship logs before Pod termination, or use a log collector |

### Exit codes you will read from `describe pod`

The exit code is often the fastest path to the root cause, independent of Spark's error message.

| Exit code | Signal | Typical meaning |
|---|---|---|
| **137** | `OOMKilled` | Kubernetes memory limit exceeded — often limit < `spark.executor.memory + spark.executor.memoryOverhead` |
| **143** | SIGTERM | Graceful termination, preemption, timeout, or Spark killing the process |
| **1** | Application error | Generic Spark/JVM failure; read the log |
| **134** | SIGABRT | JVM crash, native library failure |

### Spark UI and History Server: the structured layer

Container logs tell you *what the process printed*. Spark UI tells you *what the application did*.

- **Live Spark UI:** `kubectl port-forward <driver-pod-name> 4040:4040`, then open `http://localhost:4040`. The Executors tab shows executor state and, if configured, a custom executor log URL via `spark.ui.custom.executor.log.url`.
- **History Server:** replays **event logs** from a persistent directory (`spark.eventLog.dir` on S3, GCS, ADLS, or HDFS) so completed applications remain inspectable. It reads **structured event logs**, not container stdout/stderr — unless you also enable log upload and configure `spark.history.ui.logSourceType=HYBRID`.
- **Executor log links in the UI:** `spark.ui.custom.executor.log.url='https://log-server/log?appId=&execId='` points the Executors tab at an external log system, which is how you make ephemeral executor logs discoverable from the UI.

## Key points

- **The driver Pod persists after completion; executor Pods do not.** Driver logs remain readable with `kubectl logs` until cleanup; executor logs vanish with the Pod.
- **`kubectl logs` on an executor is a race against Pod deletion.** Read it while the Pod is running or in a failed-but-not-yet-deleted state, or rely on a log collector.
- **`kubectl logs` returns only the newest log file by default** (kubelet rotates at ~10 MiB), so a very long driver log may need `--previous` or a shipped log for the full history.
- **`kubectl describe pod` is not optional.** Spark error messages are symptoms; Events show the Kubernetes cause — `OOMKilled`, `Evicted`, `NodeLost`, insufficient CPU, untolerated taint.
- **Exit code 137 means OOMKilled, not a Spark error.** Check whether the Pod's `memory limit` equals `spark.executor.memory + spark.executor.memoryOverhead` before blaming the workload.
- **Exit code 143 is SIGTERM**, which can be graceful shutdown, preemption, or a timeout — not necessarily a crash.
- **The driver container is usually `spark-kubernetes-driver`.** Use `-c spark-kubernetes-driver` when a Pod has multiple containers.
- **The Spark UI is the structured view; container logs are the raw view.** Stage and task failures are visible in the UI even when the executor log is gone.
- **The History Server needs persistent event logs.** Without `spark.eventLog.dir` on durable storage, completed applications disappear when the driver Pod is cleaned up.
- **The History Server does not read container logs by default.** It reads event logs; to show stdout/stderr in the UI, enable log upload and `spark.history.ui.logSourceType=HYBRID`.
- **Custom executor log URLs bridge ephemeral logs and the UI.** `spark.ui.custom.executor.log.url` points the Executors tab at an external log server.
- **Spark 4.0.0+ can serve driver logs from the driver UI** with `spark.driver.log.localDir=/tmp`, reachable at `http://localhost:4040/logs/`.
- **Driver Pod cleanup is controlled separately.** `spark.kubernetes.driver.deleteOnTermination=true` deletes the driver Pod after completion (cluster mode only); TTL annotations such as `spark.kubernetes.driver.annotation.kubernetes.io/ttl=300` delete it after N seconds in `Completed` state.
- **Don't delete the driver Pod until you have its logs** if `deleteOnTermination` is enabled or a TTL is short.
- **Log shipping to object storage is the durable executor-log answer.** `spark.kubernetes.driver.log.outputDir` and `spark.kubernetes.executor.log.outputDir` with `syncInterval` upload console logs to S3/GCS/ADLS.
- **Deleting the driver Pod cleans up the entire application**, including executors and the associated Service — so it is the nuclear “stop everything” action, not just a log cleanup.
- **Executor logs are not kept by default in many deployments.** Wikimedia's Spark-on-Kubernetes planning notes explicitly record that executor logs go with the Pod and are not retained unless a collector ships them.
- **Log access control matters.** Spark logs can contain PII; a shared logging pipeline may be readable more broadly than the original namespace.
- **The driver is where executor-allocation failures surface.** If no executors are created, the driver log shows RBAC errors, image pull failures, or quota rejections — executor logs do not exist yet.
- **The executor is where task-level failures surface.** Skew, OOM inside a task, and Python worker exceptions appear only in the executor log.
- **`spark.ui.retainedStages` / `retainedTasks` limit UI history.** A failed stage may be evicted from the live UI in a long-running application; the History Server and event logs are the durable record.

## Commands / manifests

### 1. Find driver and executor Pods

```bash
# All Pods for the application (Spark sets spark-role and spark-app-name labels)
kubectl get pods -n spark-jobs -l spark-role=driver
kubectl get pods -n spark-jobs -l spark-role=executor

# Broader: by application name
kubectl get pods -n spark-jobs -l spark-app-name=etl-daily-2025-01-01 -o wide
```

Spark automatically labels its Pods, which makes filtering straightforward.

### 2. Stream live driver logs

```bash
# Live driver log
kubectl logs -n spark-jobs <driver-pod-name> -f

# With an explicit container name (multi-container Pod)
kubectl logs -n spark-jobs <driver-pod-name> -c spark-kubernetes-driver
```

The container name `spark-kubernetes-driver` is the standard Spark driver container in EMR-on-EKS and most distributions. Use `-f` to follow live output.

### 3. Read driver logs after completion

```bash
# Completed driver Pod still has logs until cleanup
kubectl logs -n spark-jobs <driver-pod-name>

# If the container restarted, read the previous attempt
kubectl logs -n spark-jobs <driver-pod-name> --previous
```

The driver Pod remains in `Completed` state with its logs until garbage-collected or deleted. `--previous` is essential when the container restarted and the current log no longer contains the failure.

### 4. Read executor logs before they disappear

```bash
# Live executor log
kubectl logs -n spark-jobs <executor-pod-name>

# Follow a specific executor
kubectl logs -n spark-jobs <executor-pod-name> -f

# Previous attempt of an executor that restarted
kubectl logs -n spark-jobs <executor-pod-name> --previous
```

Executor Pods are deleted on completion or failure, so this must happen while the Pod exists. If the Pod is already gone, use the log-shipping destination instead.

### 5. Diagnose the Kubernetes-level cause with `describe pod`

```bash
kubectl describe pod -n spark-jobs <driver-or-executor-pod> | grep -A15 Events
```

Look for `OOMKilled`, `Evicted`, `NodeLost`, `Insufficient cpu`, `untolerated taint`, and `FailedScheduling`. This is the first command when a Pod disappears unexpectedly — Spark's own error message is a consequence, not the root cause.

### 6. Read termination state and exit code

```bash
kubectl get pod <pod-name> -n spark-jobs \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}'
```

`137` = OOMKilled, `143` = SIGTERM, `134` = SIGABRT, `1` = application error.

### 7. Confirm the memory limit covers heap + overhead

```bash
# Kubernetes limit on the executor Pod
kubectl get pod <executor-pod> -n spark-jobs \
  -o jsonpath='{.spec.containers[?(@.name=="spark-kubernetes-executor")].resources.limits.memory}{"\n"}'

# Spark's configured heap and overhead from the driver log
kubectl logs <driver-pod> -n spark-jobs | grep -E 'executor.memory|executor.memoryOverhead'
```

If the limit is lower than the sum, the Pod is an `OOMKilled` waiting to happen regardless of heap utilization.

### 8. Open the Spark UI with port-forward

```bash
kubectl port-forward -n spark-jobs <driver-pod-name> 4040:4040
# Then open http://localhost:4040
```

The Spark UI shows Jobs, Stages, Executors, Storage, Environment, and SQL tabs while the application runs. The Executors tab is where executor state and custom log links appear.

### 9. Point the Spark UI at an external log server

```bash
--conf spark.ui.custom.executor.log.url='https://log-server/log?appId=&execId='
```

This makes executor logs discoverable from the Executors tab even though the Pods are ephemeral. Additional variables can be populated from executor environment variables.

### 10. Enable driver log viewing in Spark 4.0.0+

```bash
--conf spark.driver.log.localDir=/tmp
--conf spark.driver.log.layout="%m%n%ex"
```

The driver UI then exposes logs at `http://localhost:4040/logs/`.

### 11. Persist driver and executor logs to object storage

```bash
--conf spark.kubernetes.driver.log.outputDir=s3a://my-bucket/spark-logs/
--conf spark.kubernetes.executor.log.outputDir=s3a://my-bucket/spark-logs/
--conf spark.kubernetes.driver.log.syncInterval=10s
--conf spark.kubernetes.executor.log.syncInterval=10s
```

This uploads console logs to S3 (or GCS/ADLS) so executor logs survive Pod deletion and driver logs survive driver Pod cleanup.

### 12. Configure the History Server to show uploaded logs

```bash
--conf spark.history.ui.logSourceType=HYBRID
--conf spark.history.fs.logDirectory=s3a://my-bucket/spark-logs
```

The History Server reads event logs from `spark.history.fs.logDirectory`; `HYBRID` additionally enables the UI to show the uploaded stdout/stderr logs.

### 13. Control driver Pod cleanup

```bash
# Delete the driver Pod after the application terminates (cluster mode only)
--conf spark.kubernetes.driver.deleteOnTermination=true

# Or: keep the Pod for 5 minutes after completion, then let the TTL controller delete it
--conf spark.kubernetes.driver.annotation.kubernetes.io/ttl=300
```

`deleteOnTermination` requires the driver ServiceAccount to have `delete` permission on Pods. A TTL annotation is a safer fallback that leaves a window to collect logs.

### 14. Check whether logs reached object storage

```bash
aws s3 ls s3://my-bucket/spark-logs/ --recursive | tail -20
```

If a job failed before the sync interval fired, the log may not have been uploaded. A missing log in S3 for a job that terminated abnormally often points to a Pod-level termination before the application could flush logs.

## Common failures & fixes

- **`kubectl logs` on an executor returns “pods not found”**
  - Cause: The executor Pod was already deleted on completion or failure; its logs went with it.
  - Fix: Read executor logs while the Pod exists, or enable `spark.kubernetes.executor.log.outputDir` and read from object storage. Use `spark.ui.custom.executor.log.url` to link the UI to a log server.

- **Executor Pod is gone but the driver log says “Lost executor N”**
  - Cause: Normal Spark behavior — executor Pods are deleted and replaced; the old Pod's logs are not retained by default.
  - Fix: The driver log gives the removal reason; for task-level cause, enable log shipping before the next run. `kubectl describe pod` on a replacement Pod will not show the failed one's events.

- **Driver log is missing after the job finished**
  - Cause: The driver Pod was cleaned up (`deleteOnTermination=true`, a short TTL, or manual deletion), or `kubectl logs` is reading only the newest rotated file.
  - Fix: Disable `deleteOnTermination` until logs are collected; use `--previous` for restarted containers; ship logs to S3 with `spark.kubernetes.driver.log.outputDir`.

- **`kubectl logs` shows only the tail of a long driver log**
  - Cause: kubelet keeps only the newest log file (about 10 MiB by default) and rotates older ones.
  - Fix: Ship logs continuously to object storage or a log collector; read the shipped full log rather than the kubelet buffer.

- **`kubectl describe pod` shows `OOMKilled` but the Spark UI heap looks fine**
  - Cause: Kubernetes memory limit is below `spark.executor.memory + spark.executor.memoryOverhead`; off-heap or Python worker memory pushes the Pod over the limit.
  - Fix: Raise the Pod limit or `memoryOverhead` so the limit covers the sum. For PySpark, the non-JVM overhead factor (default 0.40) is often the right knob.

- **Driver log shows executor-allocation errors but there are no executor logs**
  - Cause: Executors never started — RBAC `Forbidden`, image pull failure, quota exhaustion, or unschedulable Pod. There is nothing to read on the executor side.
  - Fix: Read the driver log for the allocation error and `kubectl describe pod` on any executor Pod that did get created. Check `kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<sa>`.

- **Spark UI shows a failed stage but the executor log is unavailable**
  - Cause: The stage ran on an executor Pod that has since been deleted.
  - Fix: Use the History Server event logs for stage/task state, and enable executor log shipping so future failures retain the container log. The UI's custom executor log URL can point at the durable store.

- **History Server shows the application but no executor logs**
  - Cause: History Server reads structured event logs, not container stdout/stderr, unless log upload and `logSourceType=HYBRID` are configured.
  - Fix: Enable `spark.kubernetes.{driver,executor}.log.outputDir` and set `spark.history.ui.logSourceType=HYBRID` with `spark.history.fs.logDirectory` pointing at the same store.

- **Application fails with exit code 143 (SIGTERM)**
  - Cause: Graceful termination, preemption, deadline/timeout, or the driver killing the executor — not necessarily a crash.
  - Fix: Check `kubectl describe pod` Events and node conditions. If it is preemption or node drain, the executor loss is expected; adjust placement or retry budget rather than debugging the task.

- **Executor Pod restarts and the current log no longer contains the failure**
  - Cause: Container restart replaced the log stream; `kubectl logs` shows only the current container instance.
  - Fix: Use `kubectl logs <pod> --previous` to read the last terminated container instance.

- **Driver Pod is deleted and the whole application disappears**
  - Cause: Deleting the driver Pod cleans up the entire Spark application, including executors and the associated Service.
  - Fix: Treat driver Pod deletion as “stop the application,” not as log cleanup. Collect logs first, or rely on object-storage log shipping.

- **Cannot read driver logs because the Pod is in another namespace**
  - Cause: `kubectl logs` requires access to the Pod's namespace; the driver may be in a job-specific namespace.
  - Fix: Use `-n <namespace>` matching `spark.kubernetes.namespace`, and confirm RBAC allows reading Pods and `pods/log` in that namespace.

## References

- [Apache Spark documentation: Running Spark on Kubernetes — debugging and driver UI](https://apache.github.io/spark/running-on-kubernetes.html#3) — `kubectl logs -f`, `kubectl describe pod`, port-forward to UI, custom executor log URL, driver log localDir
- [Wikimedia Phabricator T443435: Plan the retrieval of Spark application logs on dse-k8s](https://phabricator.wikimedia.org/T443435#1) — executor Pods deleted with logs, driver Pod persistence, kubelet log rotation, access-control concerns
- [Apache Spark issue SPARK-27696: driver pod persists in Completed state](https://issues.apache.org/jira/browse/SPARK-27696) — driver Pod remains with logs until garbage-collected
- [Volcengine: Persist Driver/Executor logs to S3 and view in History Server](https://www.volcengine.com/article/3815900#1) — `spark.kubernetes.driver.log.outputDir`, `executor.log.outputDir`, `syncInterval`, `spark.history.ui.logSourceType=HYBRID`
- [Volcengine: Spark on Kubernetes Pod crash troubleshooting](https://www.volcengine.com/article/857732#1) — `kubectl describe pod` Events, OOMKilled vs memory limit, exit codes
- [Volcengine: Cleanup of Completed driver Pods](https://www.volcengine.com/article/3130479#1) — `spark.kubernetes.driver.deleteOnTermination`, TTL annotation, required RBAC
- [AWS re:Post: Troubleshoot Amazon EMR on EKS Spark driver](https://repost.aws/en/knowledge-center/emr-eks-spark-driver-executor#1) — `kubectl logs -c spark-kubernetes-driver`, exit codes 137/143, S3 log location
- [quazisohail/spark_on_k3s](https://github.com/quazisohail/spark_on_k3s#2) — `spark-role=driver` / `spark-role=executor` labels, `--previous` for restarted containers
- [Alibaba Cloud: View Spark jobs with Spark History Server](https://help.aliyun.com/document_detail/444860.html) — event log directory and History Server prerequisites
- [Spark WebUI deep dive](https://cloud.tencent.com.cn/developer/article/2762281?from=15425&frompage=seopage#1) — UI tabs, `spark.ui.retainedStages`/`retainedTasks`, History Server event-log replay
