# Executor Pods

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Executor Pods** are the worker Pods that Apache Spark creates on Kubernetes to run the actual data-processing tasks of an application. They are the compute fleet of a Spark job: one Pod per executor, each running a JVM process that executes tasks, caches data, and performs shuffle reads and writes.

The driver Pod plans the work and creates executor Pods through the Kubernetes API; the executor Pods **do the work** and then disappear when the application completes. They are intentionally disposable — Spark replaces a lost executor and retries its tasks — which is the central design assumption behind how you size, schedule, and operate them.

Think of it this way:

- **Driver:** Decides *what* to do and *how many* executor Pods to request.
- **Executor Pods:** Do the processing, hold cached data, and move shuffle bytes.
- **Pod template:** Customizes executor Pod fields that Spark configuration cannot express (affinity, tolerations, volumes, sidecars).
- **Dynamic allocation:** Adds and removes executor Pods as workload demand changes.

For example, a PySpark ETL job submitted in cluster mode might produce:

```text
Driver Pod (single, orchestrator)
      │
      │ creates and manages via Kubernetes API
      ├──► Executor Pod 1   (4 cores, 8 GiB heap + 2 GiB overhead)
      ├──► Executor Pod 2   (4 cores, 8 GiB heap + 2 GiB overhead)
      └──► Executor Pod N   (4 cores, 8 GiB heap + 2 GiB overhead)
```

Each executor Pod is a normal Kubernetes Pod with a `spark-kubernetes-executor` container, but its lifecycle is **controlled by the driver**, not by a Deployment or StatefulSet controller.

### How executor Pods work

1. The driver's `KubernetesClusterSchedulerBackend` computes executor Pod resource requests from Spark configuration and asks the Kubernetes API to create them.
2. Each executor Pod starts a JVM executor process, connects back to the driver via `SPARK_DRIVER_URL`, and registers as an available worker.
3. The driver schedules tasks onto executors. Executors execute tasks, cache RDDs/DataFrames in memory or on disk, and serve shuffle data to other executors.
4. If an executor Pod is lost — `OOMKilled`, evicted, node failure, heartbeat timeout — the driver marks its tasks as failed, retries them on surviving or replacement executors, and continues (subject to failure thresholds).
5. With **dynamic allocation**, the driver adds executors when tasks are backlogged and removes idle ones to reclaim cluster resources.
6. When the application completes, executor Pods terminate and are cleaned up; the driver Pod persists in a completed state with logs.

### Executor Pod configuration surfaces

| Surface | What it controls | Example |
|---|---|---|
| **Spark configuration** | Core count, memory, heap, overhead, instance count, dynamic allocation | `spark.executor.memory`, `spark.executor.cores`, `spark.executor.instances` |
| **Pod template file** | Anything Spark configuration cannot express: affinity, tolerations, node selector, volumes, sidecars, init containers | `spark.kubernetes.executor.podTemplateFile` |
| **Pod template (operator spec)** | Same fields, declaratively in the SparkApplication `executor` block | `spec.executor.template` in Spark Operator |
| **Kubernetes resource limits** | The actual Pod `resources.requests` / `resources.limits` | Derived from heap + overhead; can be overridden by template |

Spark configuration and the Pod template are merged; **template fields fill in what Spark configuration cannot express**, while Spark still owns the main container's resource requests and limits in most cases.

### Resource sizing: heap + overhead is the Pod limit

The most common executor misconfiguration is assuming `spark.executor.memory` is the Pod's memory limit. It is not. The Kubernetes memory request and limit are set by **summing heap and overhead**:

```text
Kubernetes memory limit  =  spark.executor.memory
                          + spark.executor.memoryOverhead
```

`memoryOverhead` covers JVM non-heap memory, off-heap allocations, serialization/deserialization buffers, compression workspaces, native libraries, and **Python worker processes for PySpark**. Its default is `max(384 MB, 0.10 × executor memory)` for JVM jobs and **0.40 × executor memory for non-JVM jobs** (PySpark, SparkR), though the exact factor is configurable via `spark.kubernetes.memoryOverheadFactor` or per-role `spark.executor.memoryOverhead`.

If the Kubernetes limit is smaller than heap + overhead, the kernel OOM killer terminates the Pod with exit code 137 **even when the Spark UI shows heap usage below the configured heap size**.

A practical sizing starting point from production guidance:

| Parameter | Typical range | Notes |
|---|---|---|
| Cores per executor | 3–5 (up to 5–8) | Balances parallelism against thread context-switching overhead |
| Memory per executor | 14–20 GiB | Add 20–30% headroom for safety |
| Overhead | 20–30% of heap (more for PySpark) | Off-heap, Python workers, native buffers |
| Node utilization | 80–90% of available memory/CPU | Avoid overloading individual nodes |

### Dynamic allocation and external shuffle

Dynamic allocation lets the driver **scale executor Pods up and down** with workload demand instead of running a fixed fleet for the entire job duration.

- When pending tasks exceed `spark.dynamicAllocation.schedulerBacklogTimeout` (default 1s), the driver requests executors in exponentially growing batches: 1, 2, 4, 8, and so on.
- When an executor stays idle longer than `spark.dynamicAllocation.executorIdleTimeout` (default 60s), the driver releases it.

Removing an executor would normally lose its shuffle data, forcing recomputation of upstream stages. Dynamic allocation therefore requires a **shuffle data preservation mechanism**. On Kubernetes, the practical options are:

- **Shuffle tracking:** `spark.dynamicAllocation.shuffleTracking.enabled=true` — Spark tracks shuffle data and preserves executors that hold it. This is the default for Spark on Kubernetes.
- **External Shuffle Service (ESS):** `spark.shuffle.service.enabled=true` — shuffle files survive executor removal. ESS must be deployed on each worker node.
- **Celeborn or another ShuffleDataIO plugin:** for Spark 3.5+, configure `spark.shuffle.sort.io.plugin.class`. With Celeborn, **disable shuffle tracking** (`shuffleTracking.enabled=false`) because it prevents idle executors from being released.

`spark.dynamicAllocation.maxExecutors` should always be set to a finite value to prevent unbounded Pod creation.

### Failure semantics and retry limits

Executor Pods are **designed to fail**. A lost executor is absorbed by Spark: tasks are retried, a replacement executor is requested, and the job continues. The question is not *whether* executors will fail but **how many failures you are willing to absorb before the job should stop**.

Spark 3.x removed the old hard limit on executor losses. On Kubernetes, the relevant controls are:

- **`spark.kubernetes.max.executor.failures`** — global cumulative count of unexpected executor losses (OOMKilled, evicted, heartbeat timeout, node failure). Gracefully decommissioned executors from dynamic scale-down do **not** count. Once the threshold is reached, the driver aborts the application with `Max number of executor failures (N) reached`.
- **`spark.executor.maxNumFailures`** — introduced in Spark 3.5.0 with default `numExecutors * 2, minimum 3`. On Kubernetes, this property was **buggy in all 3.5.x releases** (executor OOMs could loop infinitely); it works as expected starting in **Spark 4.0.0**. On Spark 3.5.x on Kubernetes, prefer `spark.kubernetes.max.executor.failures`.
- **`spark.task.maxFailures`** — counts **task-level retries**, not executor-level losses. An executor that dies while idle, or whose tasks are successfully rescheduled, does not increment this counter. It is not a substitute for an executor-loss threshold.
- **`spark.kubernetes.executor.maxRetries`** — limits how many times the driver retries **creating** an executor Pod. `0` means “try once”; useful when the cluster is resource-constrained and Pending executor Pods are piling up.

If you leave executor failure handling unset, a poisoned workload (every executor OOMs) will churn executors indefinitely, consuming cluster resources without making progress.

### Scheduling executor Pods: spread and isolation

By default, all executor Pods of an application are created from the same Pod specification and Kubernetes may place many of them on the same node. That concentrates risk: a single node failure or memory-pressure event can take out multiple executors at once.

To spread executors across nodes, use **Pod anti-affinity** — not affinity. Affinity pulls Pods together; anti-affinity pushes them apart. Spark automatically labels executor Pods with `spark-app-name` and `spark-app-selector`, so anti-affinity rules can reference those runtime labels without hard-coding the application name:

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
              - key: spark-app-name
                operator: In
                values: ["${spark.app.name}"]
          topologyKey: kubernetes.io/hostname
```

`preferred...` is a soft constraint: if the cluster lacks nodes, Pods are still scheduled, just less spread. `required...` is a hard constraint and can leave Pods `Pending` if there are not enough distinct nodes — use it only when the cluster is guaranteed to have capacity.

For **isolation** (for example, running executors on a dedicated Spark node pool), use node selectors and tolerations. Spark exposes node selector settings directly, but **executor tolerations historically require a Pod template** because older spark-on-k8s versions do not have an executor-toleration flag. Node selectors, affinity, tolerations, and priority classes can all be supplied through `spark.kubernetes.executor.podTemplateFile`.

## Key points

- **Executor Pods are created by the driver, not by a Deployment or StatefulSet.** They are managed at Pod granularity, which is why Kubernetes-level self-healing does not apply to them.
- **One Pod per executor.** `spark.executor.instances`, `spark.dynamicAllocation.minExecutors` / `maxExecutors`, and the operator's `executor.instances` control how many executor Pods exist.
- **The Pod memory limit is heap + overhead, not heap alone.** If `limit < spark.executor.memory + spark.executor.memoryOverhead`, the Pod is OOMKilled regardless of heap utilization.
- **PySpark needs a larger overhead factor.** Non-JVM jobs default to 0.40 rather than 0.10 because Python worker processes live outside the JVM heap. Under-provisioning overhead is the usual cause of PySpark executor OOM kills.
- **Executor sizing is a starting point, not a law.** 3–5 cores and 14–20 GiB per executor with 20–30% headroom is a common baseline; tune from the Spark UI's task input sizes, spill, and GC metrics rather than copying a number.
- **Spark configuration and Pod templates merge, with limits.** The template can add affinity, tolerations, volumes, sidecars, and init containers, but Spark still computes the main container's resources from heap + overhead in many paths. A typed field or template value does not always override Spark's resource formula.
- **Programmatic `SparkConf` overrides submitted configuration.** If the application JAR sets `spark.executor.memory` or `spark.executor.cores` at runtime, the effective executor Pod resources differ from what the SparkApplication spec says. This can silently under-reserve quota in schedulers like Kueue.
- **Dynamic allocation scales executors, not the driver.** Set `maxExecutors` to a finite value; unbounded growth is a common cost and capacity surprise.
- **Dynamic allocation requires shuffle preservation.** Use shuffle tracking on Kubernetes by default, ESS where available, or a ShuffleDataIO plugin (Celeborn) — but disable shuffle tracking when using Celeborn.
- **Executor failure is recoverable; driver failure is not.** Spark retries tasks and replaces executors; a dead driver fails the whole application.
- **Set an executor failure threshold.** `spark.kubernetes.max.executor.failures` is the reliable control on Spark 3.x on Kubernetes. `spark.executor.maxNumFailures` exists but was broken on Kubernetes in 3.5.x and only works correctly from 4.0.0.
- **`spark.task.maxFailures` is not an executor-loss limit.** It counts task retries; executor Pod losses that do not fail a task do not trip it.
- **Limit executor Pod creation retries in constrained clusters.** `spark.kubernetes.executor.maxRetries=0` (or `1`) prevents the driver from piling up `Pending` executor Pods when the cluster has no capacity.
- **`spark.kubernetes.allocation.maxPendingPods` can bound concurrent pending Pods**, but it also slows startup under normal conditions. Prefer `maxRetries` for the “no capacity” case and `maxPendingPods` only when you need a hard concurrency cap.
- **Executor Pods on spot/preemptible nodes are acceptable; the driver should not be.** Executor eviction is absorbed by retries; driver eviction fails the application.
- **Pod anti-affinity spreads executors across nodes.** Use `preferred...` for a soft spread; use `required...` only when the cluster has enough distinct nodes, or Pods will stay `Pending`.
- **Affinity is the wrong tool for spreading.** Affinity co-locates Pods; anti-affinity separates them. Data-locality use cases (co-locating executors with Cassandra) are the exception where affinity is intentional.
- **Executor tolerations typically require a Pod template.** Older spark-on-k8s versions have no executor toleration flag; the template is the supported path.
- **Pod templates are the extension point for fields Spark configuration cannot express.** Affinity, tolerations, volumes, init containers, sidecars, and priority classes belong there, not in `sparkConf`.
- **Init containers in an executor Pod template run before the executor starts.** A failing init container prevents the executor from ever registering; Spark may retry the Pod, but a deterministic init failure produces a churn loop.
- **Completed executor Pods can linger.** Set a TTL annotation in the executor Pod template (`kubernetes.io/ttlSecondsAfterFinished`) to clean them up automatically rather than accumulating terminated Pods.
- **Owner references tie executor Pods to the driver Pod.** With `spark.kubernetes.executor.ownerReference.type=Pod`, Kubernetes garbage-collects executor Pods when the driver goes away. This matters if the driver is killed without a graceful shutdown.
- **A driver killed by a liveness probe can leave `Completed` executor Pods behind.** Extend `spark.shutdownHook.timeout` and tune the driver's liveness probe so the graceful shutdown can send cleanup instructions before the process is killed.
- **Executor Pods are not homogeneous by requirement.** Newer Spark versions support plugins that resize executor memory in place or adjust replacement executors after OOM, so not every executor in an application must have identical resources.
- **The executor Pod's main container name is fixed** (`spark-kubernetes-executor`). You cannot rename it via the template; sidecar containers are added alongside it.
- **Do not confuse “executor Pods” with “Spark executors”.** One executor Pod runs one executor process in the normal case; the Pod is the Kubernetes unit, the executor is the Spark unit.

## Commands / manifests

### 1. `spark-submit` executor configuration

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:<port> \
  --deploy-mode cluster \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  --conf spark.executor.instances=10 \
  --conf spark.executor.cores=4 \
  --conf spark.executor.memory=8g \
  --conf spark.executor.memoryOverhead=2g \
  --conf spark.kubernetes.max.executor.failures=5 \
  --conf spark.dynamicAllocation.enabled=true \
  --conf spark.dynamicAllocation.minExecutors=2 \
  --conf spark.dynamicAllocation.maxExecutors=50 \
  --conf spark.dynamicAllocation.shuffleTracking.enabled=true \
  local:///opt/spark/jobs/etl.py
```

`8g + 2g` means the Pod's Kubernetes memory limit should be at least 10 GiB. Spark derives that from the configuration; do not set a separate smaller limit in the template.

### 2. SparkApplication executor block

```yaml
apiVersion: sparkoperator.k8s.io/v1beta2
kind: SparkApplication
metadata:
  name: etl-daily-2025-01-01
  namespace: spark-jobs
spec:
  type: Python
  mode: cluster
  image: registry.example.com/spark:3.5.1
  mainApplicationFile: local:///opt/spark/jobs/etl.py
  restartPolicy:
    type: Never
  driver:
    cores: 2
    memory: "4g"
    memoryOverhead: "1g"
    serviceAccount: spark
  executor:
    cores: 4
    coreLimit: "4"
    instances: 10
    memory: "8g"
    memoryOverhead: "2g"
    labels:
      role: executor
  sparkConf:
    "spark.kubernetes.max.executor.failures": "5"
    "spark.dynamicAllocation.enabled": "true"
    "spark.dynamicAllocation.minExecutors": "2"
    "spark.dynamicAllocation.maxExecutors": "50"
    "spark.dynamicAllocation.shuffleTracking.enabled": "true"
```

The operator's `executor` block is a typed alternative to `sparkConf` for the common resource fields. Typed fields take precedence over the equivalent `sparkConf` entries.

### 3. Executor Pod template with anti-affinity and tolerations

```yaml
# executor-pod-template.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    role: executor
  annotations:
    kubernetes.io/ttlSecondsAfterFinished: "120"
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchExpressions:
                - key: spark-app-name
                  operator: In
                  values: ["${spark.app.name}"]
            topologyKey: kubernetes.io/hostname
  nodeSelector:
    workload: spark
  tolerations:
    - key: dedicated
      operator: Equal
      value: spark
      effect: NoSchedule
```

Submit with:

```bash
--conf spark.kubernetes.executor.podTemplateFile=executor-pod-template.yaml
```

`${spark.app.name}` is replaced by Spark with the application name, which matches the `spark-app-name` label Spark adds to executor Pods.

### 4. Enable dynamic allocation with shuffle tracking

```yaml
sparkConf:
  "spark.dynamicAllocation.enabled": "true"
  "spark.dynamicAllocation.minExecutors": "2"
  "spark.dynamicAllocation.maxExecutors": "100"
  "spark.dynamicAllocation.executorIdleTimeout": "60s"
  "spark.dynamicAllocation.schedulerBacklogTimeout": "1s"
  "spark.dynamicAllocation.shuffleTracking.enabled": "true"
```

On Kubernetes without an external shuffle service, shuffle tracking is the default preservation mechanism. If you deploy Celeborn or another ShuffleDataIO plugin, set `shuffleTracking.enabled=false` so idle executors can actually be released.

### 5. Bound executor failures and creation retries

```yaml
sparkConf:
  "spark.kubernetes.max.executor.failures": "5"
  "spark.kubernetes.executor.maxRetries": "0"
```

- `max.executor.failures` aborts the application after N cumulative unexpected executor losses.
- `maxRetries=0` prevents the driver from repeatedly creating `Pending` executor Pods when the cluster has no capacity.

If you are on Spark 3.5.x, do not rely on `spark.executor.maxNumFailures` alone — it was fixed only in Spark 4.0.0 for Kubernetes.

### 6. List and inspect executor Pods

```bash
# All Pods for the application
kubectl get pods -n spark-jobs -l spark-app-name=etl-daily-2025-01-01 -o wide

# Executor Pods only
kubectl get pods -n spark-jobs -l spark-role=executor

# Count executors by phase
kubectl get pods -n spark-jobs -l spark-role=executor \
  -o custom-columns=NAME:.metadata.name,PHASE:.status.phase,NODE:.spec.nodeName

# Executor logs (pick one Pod)
kubectl logs -n spark-jobs <executor-pod-name>

# Why did an executor Pod die?
kubectl describe pod -n spark-jobs <executor-pod-name> | grep -A10 Events

# Last termination exit code (137 = OOMKilled, 143 = SIGTERM/preempted)
kubectl get pod <executor-pod-name> -n spark-jobs \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}'
```

Common exit codes on executor Pods: `137` = OOMKilled, `143` = SIGTERM (timeout, preemption, node decommission), `134` = SIGABRT (JVM crash), `1` = general application error, `-100` = container preempted or node lost.

### 7. Confirm the Pod memory limit matches heap + overhead

```bash
# Kubernetes limit on the executor Pod
kubectl get pod <executor-pod-name> -n spark-jobs \
  -o jsonpath='{.spec.containers[?(@.name=="spark-kubernetes-executor")].resources.limits.memory}{"\n"}'

# Spark's configured heap and overhead from the driver logs
kubectl logs <driver-pod-name> -n spark-jobs | grep -E 'executor.memory|executor.memoryOverhead'
```

If the limit is lower than the sum, the Pod is an `OOMKilled` waiting for a memory spike.

### 8. Clean up lingering Completed executor Pods

```bash
# Delete completed executor Pods for one application
kubectl delete pods -n spark-jobs \
  -l spark-role=executor,spark-app-name=etl-daily-2025-01-01 \
  --field-selector=status.phase=Succeeded

# Delete Pending executor Pods when the cluster is out of capacity
kubectl delete pods -n spark-jobs \
  -l spark-role=executor,spark-app-name=etl-daily-2025-01-01 \
  --field-selector=status.phase=Pending
```

Prefer the TTL annotation in the executor Pod template for automatic cleanup; these commands are for immediate remediation.

## Common failures & fixes

- **Executor Pods are `OOMKilled` (exit code 137) while the Spark UI shows low heap usage**
  - Cause: Kubernetes memory limit is below `spark.executor.memory + spark.executor.memoryOverhead`. Off-heap buffers, Python workers, or native allocations exceed the difference.
  - Fix: Raise the Pod limit or the overhead so `limit ≥ heap + overhead`. For PySpark, increase `memoryOverhead` (default factor 0.40) or set `spark.executor.pyspark.memory` if Python memory is the driver.

- **PySpark executors OOM even though `spark.executor.memory` looks generous**
  - Cause: Python worker processes live outside the JVM heap and are charged to `memoryOverhead`; the JVM heap setting does not cover them.
  - Fix: Raise `spark.executor.memoryOverhead` or `spark.kubernetes.memoryOverheadFactor`. Do not try to fix it by inflating `spark.executor.memory` alone.

- **Executors churn indefinitely when the workload is poisoned**
  - Cause: Spark 3.x defaults to unlimited executor retries on Kubernetes; every replacement executor OOMs, and the driver keeps requesting more.
  - Fix: Set `spark.kubernetes.max.executor.failures` to a finite threshold. On Spark 3.5.x, do not rely on `spark.executor.maxNumFailures` — it was buggy on Kubernetes and fixed only in 4.0.0.

- **`spark.task.maxFailures` is configured but the job still churns executors**
  - Cause: `spark.task.maxFailures` counts task-level retries, not executor Pod losses. An executor that dies while idle, or whose tasks are successfully rescheduled, never increments it.
  - Fix: Use `spark.kubernetes.max.executor.failures` for the executor-loss threshold.

- **Executor Pods pile up in `Pending` when the cluster has no capacity**
  - Cause: The driver keeps requesting replacements up to the configured instance count, and there is no retry limit on Pod creation.
  - Fix: Set `spark.kubernetes.executor.maxRetries=0` (or `1`) and clean up existing `Pending` Pods. Consider `spark.kubernetes.allocation.maxPendingPods` only if you need a hard concurrency cap.

- **Executor Pods are concentrated on a few nodes and a node failure wipes out many at once**
  - Cause: All executor Pods use the same Pod spec and Kubernetes schedules them without spread constraints.
  - Fix: Add Pod anti-affinity on `spark-app-name` with `topologyKey: kubernetes.io/hostname` in the executor Pod template. Use `preferred...` unless the cluster has enough distinct nodes for `required...`.

- **`required` anti-affinity leaves executor Pods `Pending`**
  - Cause: Hard anti-affinity requires a distinct node per executor Pod; the cluster has fewer suitable nodes than executors.
  - Fix: Switch to `preferredDuringSchedulingIgnoredDuringExecution`, or add nodes to the eligible pool. A soft constraint still spreads where possible without blocking scheduling.

- **Executor Pods cannot be scheduled onto the intended Spark node pool**
  - Cause: The node pool has a taint, but the executor Pod has no matching toleration; or the node selector is missing.
  - Fix: Add node selector and tolerations to the executor Pod template. Older spark-on-k8s versions do not expose an executor toleration flag, so the template is the supported path.

- **Executor Pods start but never register; the driver reports zero executors**
  - Cause: An init container in the executor Pod template fails, the executor image is not pullable, or the executor cannot reach the driver.
  - Fix: Check `kubectl describe pod` Events and the init container logs. Verify the driver's `SPARK_DRIVER_URL` and network policy allow executor-to-driver connectivity.

- **Executor Pods remain `Completed` after the application finishes**
  - Cause: Executor Pods are not automatically deleted by default, and the driver was killed without sending cleanup instructions.
  - Fix: Add `kubernetes.io/ttlSecondsAfterFinished` to the executor Pod template. Extend `spark.shutdownHook.timeout` and tune the driver's liveness probe so graceful shutdown can complete.

- **Dynamic allocation releases executors but shuffle stages recompute**
  - Cause: Shuffle data lived on released executors and no preservation mechanism was configured.
  - Fix: Enable shuffle tracking on Kubernetes (`spark.dynamicAllocation.shuffleTracking.enabled=true`), deploy an external shuffle service, or use a ShuffleDataIO plugin such as Celeborn.

- **Dynamic allocation never scales down when using Celeborn**
  - Cause: Shuffle tracking is enabled alongside Celeborn; it prevents idle executors from being released.
  - Fix: Set `spark.dynamicAllocation.shuffleTracking.enabled=false` when using Celeborn. For Spark 3.4+, the documented configuration is shuffle tracking off with Celeborn.

- **Executor Pod resources do not match the SparkApplication spec**
  - Cause: The application JAR sets `spark.executor.memory` or `spark.executor.cores` programmatically at runtime. Programmatic `SparkConf` overrides the submitted configuration, and the effective Pod resources are only known when the driver builds them.
  - Fix: Remove resource overrides from application code, or ensure the SparkApplication spec and quota accounting reflect the effective values. External schedulers such as Kueue may reserve based on the submitted config, not the runtime override.

- **Executor Pods on spot nodes are evicted faster than Spark can replace them**
  - Cause: Aggressive spot interruption combined with a bounded or exhausted retry budget.
  - Fix: Keep the driver on on-demand capacity; give executors enough replacement headroom and a finite but realistic `spark.kubernetes.max.executor.failures`. Monitor eviction rates and node interruption frequency.

## References

- [Apache Spark documentation: Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html) — executor Pod configuration, pod templates, resource formulas
- [Spark on Kubernetes design docs (running-on-kubernetes.md)](https://github.com/apache/spark/blob/master/docs/running-on-kubernetes.md) — pod template files, executor resource settings
- [Alibaba Cloud: Configure Dynamic Resource Allocation for Spark jobs](https://help.aliyun.com/en/ack/ack-managed-and-ack-dedicated/use-cases/configure-dynamic-resource-allocation-for-spark-jobsobs) — DRA request/remove policy, shuffle preservation options, Celeborn and shuffle tracking interaction
- [Microsoft Learn: Troubleshoot Spark memory and performance](https://learn.microsoft.com/en-us/fabric/data-engineering/troubleshoot-spark-memory-performance) — exit code 137/143/134 meanings, executor failure threshold, memory sizing
- [SPARK-53151: `spark.executor.maxNumFailures` not working on Kubernetes in 3.5.x](https://issues.apache.org/jira/browse/SPARK-53151) — bug fixed in Spark 4.0.0
- [SPARK-54596: Burst-aware memoryOverhead allocation](https://issues.apache.org/jira/browse/SPARK-54596) — why memoryOverhead is bursty and over-provisioned
- [Volcengine: Spark-on-K8s Pending and Completed executor Pod handling](https://www.volcengine.com/article/1893302) — `spark.kubernetes.executor.maxRetries`, TTL cleanup, shutdown hook timeout
- [Volcengine: Configuring executor failure threshold in Spark 3](https://www.volcengine.com/article/4471136) — `spark.kubernetes.max.executor.failures`, `spark.task.maxFailures` distinction
- [Volcengine: Spreading executor Pods across nodes](https://www.volcengine.com/article/2393760) — podAntiAffinity on `spark-app-name`, pod template example
- [Acceldata: Spark Resource Management](https://docs.acceldata.io/docs/acceldata/adoc/documentation/spark-resource-management) — executor sizing guidance (cores, memory, headroom)
- [Spark Operator API v1beta2](https://pkg.go.dev/github.com/mfarmer5102/spark-operator/api/v1beta2) — `SparkPodSpec`, `NodeSelector`, `Tolerations`, `MemoryOverheadFactor`, dynamic allocation fields
- [Radicalbit PR #302: configurable scheduling for Spark driver and executor pods](https://github.com/radicalbit/radicalbit-ai-monitoring/pull/302) — executor tolerations via pod template in spark-on-k8s 0.10.1
- [Kueue issue #1000: quota under-reserved when application hard-codes executor resources](https://github.com/apache/spark-kubernetes-operator/issues/1000) — programmatic `SparkConf` overrides and effective executor resources
