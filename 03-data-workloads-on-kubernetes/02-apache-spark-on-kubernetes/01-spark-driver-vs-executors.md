# Spark Driver vs Executors

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Spark driver vs executors** is the fundamental division of labour in an Apache Spark application on Kubernetes: the **driver** is the single orchestrator Pod that plans, schedules, and coordinates the job; the **executors** are the worker Pods that actually execute tasks against the data.

Unlike a typical Kubernetes Deployment where all replicas are interchangeable, a Spark application has **two distinct roles with different lifecycle, failure semantics, and resource profiles**. Treating them as “just Pods” is the most common source of confusion — the driver is a single point of failure for the job, while executors are disposable and replaceable.

Think of it this way:

- **Driver:** What should happen, in what order, and on which executors? It holds the SparkContext, builds the DAG, schedules stages and tasks, and talks to the Kubernetes API to request executor Pods.
- **Executors:** Do the work. Each executor is a JVM process inside its own Pod that runs tasks, caches data, and performs shuffle reads and writes.
- **External Shuffle Service:** Keeps shuffle data alive beyond an executor's lifetime, enabling dynamic scaling without losing computation.
- **Kubernetes API:** The control plane the driver uses to create and delete executor Pods.

For example, a PySpark ETL job submitted in cluster mode produces:

```text
spark-submit (submission host / CI)
      │
      │ creates the driver Pod via the Kubernetes API
      ▼
Driver Pod  (single, orchestrator)
      │
      │ creates N executor Pods via the Kubernetes API
      ├──► Executor Pod 1  (tasks, cache, shuffle)
      ├──► Executor Pod 2  (tasks, cache, shuffle)
      └──► Executor Pod N  (tasks, cache, shuffle)
```

The driver Pod does **not** process data. The executor Pods do **not** schedule work. Mixing these responsibilities — or sizing them the same way — leads to driver OOM kills and under-provisioned executors.

### How the driver and executors work on Kubernetes

1. `spark-submit --master k8s://https://<apiserver>:<port> --deploy-mode cluster` asks the Kubernetes API to create the **driver Pod**.
2. The driver Pod starts the `SparkContext`, registers with the cluster manager, and begins planning stages and tasks.
3. The driver's `KubernetesClusterSchedulerBackend` creates **executor Pods** via the Kubernetes API, using the executor pod template and resource settings from the Spark configuration.
4. Each executor Pod receives the driver's address through the `SPARK_DRIVER_URL` environment variable (set in the executor pod specification) and connects back to the driver to receive tasks.
5. Executors run tasks, cache RDDs/DataFrames, and perform shuffle operations. When a task fails, the driver retries it — possibly on a different executor.
6. When the application completes, **executor Pods terminate and are cleaned up**, but the driver Pod **persists in a completed state** with its logs until garbage collected or manually deleted.
7. If an executor Pod is lost, Spark replaces it (subject to failure limits); if the **driver Pod** is lost, the application fails.

### Driver vs Executor

| Feature | Spark Driver | Spark Executors |
|---|---|---|
| **Role** | Orchestrates the job: builds the DAG, schedules stages and tasks, coordinates executors | Executes tasks: processes data, caches, shuffles |
| **Count** | Exactly **one** per application | **Many**, from 1 to hundreds/thousands |
| **Created by** | `spark-submit` (or Spark Operator) via the Kubernetes API | The driver, via the Kubernetes API |
| **Runs in** | One Kubernetes Pod (cluster mode) | One Kubernetes Pod per executor |
| **Holds SparkContext** | Yes | No |
| **Processes data** | No | Yes |
| **Failure impact** | **Application fails** — the job cannot continue without a driver | Task retried or executor replaced; application continues (within retry limits) |
| **Lifecycle after completion** | Pod persists in `Completed` state with logs | Pods terminate and are cleaned up |
| **Resource profile** | Smaller: coordination, scheduling, metadata | Larger: heap for data processing, shuffle, cache |
| **Scaling** | Fixed — one driver per application | Dynamic allocation can add/remove executors |
| **Kubernetes API access** | **Needs RBAC** to create/delete Pods, Services, ConfigMaps | Does not need Kubernetes API access |
| **Typical failure** | Driver OOM, node loss, lost connection to API server | Executor OOM, node eviction, shuffle fetch failure |

### Client mode vs cluster mode

| Mode | Driver runs where | Executors run | Use when |
|---|---|---|---|
| **Cluster mode** | Inside a Pod in the cluster | Inside Pods in the cluster | Production jobs; driver managed by Kubernetes | |
| **Client mode** | On the submission host (laptop, CI runner) | Inside Pods in the cluster | Development, interactive `spark-shell`; driver lives outside the cluster | |

In **client mode**, the driver is outside the cluster: if the submission host dies, the job fails. In **cluster mode**, the driver is a Pod, but it is still a single Pod — node failure terminates it, and Kubernetes does **not** reschedule it the way it reschedules a Deployment replica. This is why driver resilience is a separate design concern from executor resilience.

### Resource configuration: the K8s limit must cover Spark's memory plus overhead

A frequent and painful failure: Kubernetes kills an executor Pod with `OOMKilled` even though the Spark UI shows heap usage below the configured limit. The reason is that **the Kubernetes memory limit is not the same as `spark.executor.memory`**.

Spark's memory model:

```text
Kubernetes memory limit  ≥  spark.executor.memory
                          + spark.executor.memoryOverhead
```

`memoryOverhead` covers JVM non-heap memory, off-heap allocations, Python worker processes (for PySpark), and other native overhead. If the Kubernetes limit is smaller than the sum, the kernel OOM killer terminates the Pod regardless of what the Spark heap is doing.

For the driver, the same relationship applies:

```text
Driver Pod memory limit  ≥  spark.driver.memory
                          + spark.driver.memoryOverhead
```

A practical starting point: `memoryOverhead` of 20–30% of heap for executors, and enough driver headroom for the DAG, broadcast variables, and task scheduling metadata.

### Failure semantics: the asymmetry

**Executor failure is routine.** Executors are stateless from Spark's perspective (shuffle data is the exception, handled by the shuffle service). When an executor Pod is lost — OOM, eviction, node failure — the driver marks its tasks as failed, retries them on surviving or replacement executors, and continues. Spark 3.x removed the implicit hard limit on executor losses and added a configurable global threshold (`spark.kubernetes.max.executor.failures`); by default there is **no limit**, so a persistently failing workload can churn executors indefinitely unless you set one.

**Driver failure is terminal.** The driver holds the SparkContext, the DAG, the task scheduler state, and the connection to the cluster manager. If the driver Pod dies, the application fails; executors that are still running are eventually cleaned up by Kubernetes garbage collection. There is no automatic “reschedule the driver like a Deployment” behaviour — the driver is a Pod, not a managed workload with a stable identity.

This asymmetry drives two design rules:

- **Make the driver stable.** Give it sufficient memory, avoid placing it on preemptible/spot nodes if the job is long-running, and monitor it separately from executors.
- **Make executors disposable.** Use dynamic allocation, external shuffle service, and idempotent output writes so executor churn does not corrupt or duplicate results.

## Key points

- **One driver, many executors.** The driver is a singleton per application; executors are a fleet. They are not interchangeable.
- **The driver does not process data.** Sizing the driver like an executor (or vice versa) is a common misconfiguration. The driver needs memory for the DAG, scheduling, and broadcast variables; executors need memory for data, cache, and shuffle.
- **The driver creates executor Pods via the Kubernetes API.** Its ServiceAccount therefore needs RBAC to create, list, and delete Pods, Services, and ConfigMaps.
- **Cluster mode is the production default on Kubernetes.** The driver runs as a Pod; executor Pods are created and destroyed by the driver.
- **Client mode puts the driver outside the cluster.** Fine for development and interactive work; a poor fit for production because the submission host becomes a failure domain.
- **Driver Pod persists after completion; executor Pods do not.** The completed driver Pod keeps logs for debugging and is a useful artifact; it consumes no compute resources once completed.
- **Kubernetes memory limit must cover heap + overhead.** `spark.executor.memory` alone is not the Pod limit. If `limit < memory + memoryOverhead`, the Pod is OOMKilled even when the heap looks fine.
- **Executor failure is recoverable; driver failure is not.** Spark retries tasks and replaces executors; it does not resurrect a dead driver.
- **Executor loss is unlimited by default in Spark 3.x.** Set `spark.kubernetes.max.executor.failures` to a finite threshold so a poisoned workload fails instead of churning executors forever.
- **`spark.task.maxFailures` is not an executor-loss limit.** It counts task retries across executors; an executor that dies while idle, or whose tasks are successfully rescheduled, does not necessarily trip it.
- **Dynamic allocation scales executors, not the driver.** The driver count is fixed; executor count can grow and shrink with `spark.dynamicAllocation.*`.
- **External shuffle service decouples shuffle data from executor lifetime.** Without it, losing an executor can force recomputation of shuffle stages; with it, shuffle files survive executor removal.
- **Driver on a spot/preemptible node is a job-level risk.** Executor eviction is absorbed by Spark; driver eviction fails the application. Keep the driver on stable capacity or accept the rerun cost.
- **Executor Pods are created directly, not via a Deployment or StatefulSet.** The driver controls their lifecycle at Pod granularity, which is why Kubernetes-level “self-healing” for executors is Spark's job, not the ReplicaSet controller's.
- **Node selectors and affinities apply to both roles.** You can schedule the driver and executors on different node pools (for example, driver on on-demand, executors on spot) using separate configuration properties.
- **Heterogeneous executors are supported in newer Spark versions.** Plugins can resize executor memory in place or adjust replacement executors after OOM, so not every executor in an application must have identical resources.
- **PySpark adds Python worker processes inside executor Pods.** Those processes consume memory outside the JVM heap, which is why `memoryOverhead` is larger for PySpark than for pure Scala jobs.
- **The driver's ServiceAccount must exist before submission.** A missing ServiceAccount or insufficient RBAC produces a driver Pod that cannot create executors, leaving the job stuck at “driver running, zero executors”.
- **Driver logs are the first place to look when the job fails.** Executor logs explain task-level failures; driver logs explain scheduling failures, executor allocation failures, and application-level aborts.
- **Do not confuse the driver Pod with a Spark “master”.** There is no long-lived Spark master on Kubernetes; the driver is created per application and disappears (or completes) with it.

## Commands / manifests

### 1. Submit a job in cluster mode with `spark-submit`

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:<port> \
  --deploy-mode cluster \
  --name etl-daily-2025-01-01 \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  --conf spark.driver.memory=4g \
  --conf spark.driver.memoryOverhead=1g \
  --conf spark.executor.memory=8g \
  --conf spark.executor.memoryOverhead=2g \
  --conf spark.executor.instances=10 \
  --conf spark.executor.cores=4 \
  --conf spark.kubernetes.max.executor.failures=5 \
  local:///opt/spark/jobs/etl.py \
  --run-date 2025-01-01
```

`local://` refers to a file already inside the image; use `s3a://` or `https://` for remotely hosted job code. The driver ServiceAccount must have RBAC to create executor Pods.

### 2. SparkApplication manifest (Spark Operator)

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
  imagePullPolicy: IfNotPresent
  mainApplicationFile: local:///opt/spark/jobs/etl.py
  arguments:
    - "--run-date"
    - "2025-01-01"
  sparkVersion: "3.5.1"
  restartPolicy:
    type: Never
  driver:
    cores: 2
    coreLimit: "2"
    memory: "4g"
    memoryOverhead: "1g"
    serviceAccount: spark
    labels:
      role: driver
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
    "spark.shuffle.service.enabled": "true"
```

`restartPolicy: Never` belongs at the **top level** of the `SparkApplication` spec, not inside the Pod template. If it is left at the default `OnFailure`, the operator restarts the application when the driver exits non-zero, which can mask a driver failure as a new run.

### 3. Driver and executor resource split (typical starting point)

| Setting | Driver | Executor | Rationale |
|---|---|---|---|
| `memory` | 2–4g | 8–16g | Driver holds DAG, metadata, broadcasts |
| `memoryOverhead` | ~20–25% of heap | ~25–30% of heap | JVM non-heap, PySpark workers, native |
| `cores` | 1–2 | 4–8 | Driver rarely needs many cores |
| `instances` | 1 (fixed) | dynamic or fixed | Executor count scales with data |
| Kubernetes `limits.memory` | ≥ memory + overhead | ≥ memory + overhead | Otherwise OOMKilled even if heap is fine |

The driver is typically **smaller** than an executor. A driver sized like an executor wastes capacity; an executor sized like a driver starves the data path.

### 4. Enable dynamic allocation and external shuffle

```yaml
sparkConf:
  "spark.dynamicAllocation.enabled": "true"
  "spark.dynamicAllocation.minExecutors": "2"
  "spark.dynamicAllocation.maxExecutors": "100"
  "spark.dynamicAllocation.executorIdleTimeout": "300s"
  "spark.shuffle.service.enabled": "true"
```

Dynamic allocation adds and removes executor Pods based on pending tasks. The external shuffle service keeps shuffle files available after an executor is removed, so scale-down does not lose shuffle data. Without the shuffle service, aggressive scale-down can trigger recomputation.

### 5. Inspect driver and executor Pods

```bash
# List all Pods for the application
kubectl get pods -n spark-jobs -l spark-app-selector=etl-daily-2025-01-01

# Identify the driver (usually one Pod with role=driver or spark-role=driver)
kubectl get pods -n spark-jobs \
  -l spark-role=driver \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName

# Executor count and states
kubectl get pods -n spark-jobs -l spark-role=executor

# Driver logs
kubectl logs -n spark-jobs <driver-pod-name>

# Executor logs (pick one executor)
kubectl logs -n spark-jobs <executor-pod-name>

# Why did a Pod die? Look for OOMKilled, Evicted, NodeLost in Events
kubectl describe pod -n spark-jobs <pod-name> | grep -A10 Events
```

The `spark-role` label is set by Spark's Kubernetes integration; the exact label may vary by Spark version, so also try `spark-app-selector` or `role`.

### 6. Confirm the memory limit covers heap + overhead

```bash
# Kubernetes limit as configured on the Pod
kubectl get pod <executor-pod> -n spark-jobs \
  -o jsonpath='{.spec.containers[?(@.name=="spark-kubernetes-executor")].resources.limits.memory}{"\n"}'

# Compare with Spark's configured values from the application config
kubectl logs <driver-pod> -n spark-jobs | grep -E 'executor.memory|executor.memoryOverhead'
```

If the limit is lower than `memory + memoryOverhead`, the Pod is a `OOMKilled` waiting to happen, regardless of heap utilization.

### 7. Diagnose driver vs executor failure from exit codes

```bash
# Last termination state for a Pod
kubectl get pod <pod-name> -n spark-jobs \
  -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}{"\n"}{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}'

# Previous logs (for a restarted container)
kubectl logs <pod-name> -n spark-jobs --previous
```

Common signals:

- **Executor exit code 137 (`OOMKilled`)** — memory limit below heap + overhead, or a data skew causing a single task to blow memory.
- **Driver exit code 137** — driver memory too low for the DAG, broadcast variables, or task metadata. This fails the whole application.
- **Executor `Evicted`** — node pressure or ephemeral storage exhaustion. Check node conditions and disk.
- **Driver `NodeLost`** — the driver's node went away. The application fails; there is no automatic driver reschedule.

### 8. Cap executor failures so a poisoned job stops

```yaml
sparkConf:
  "spark.kubernetes.max.executor.failures": "5"
```

Once the cumulative count of unexpected executor losses (OOMKilled, evicted, heartbeat timeout, node failure) reaches this threshold, the driver aborts the application instead of requesting replacement executors indefinitely. Gracefully decommissioned executors from dynamic scale-down do not count toward this total.

### 9. Set executor health probes with generous initial delays

Default liveness probes can kill an executor during a long GC pause or a busy shuffle before it has finished starting. Common adjustments:

```yaml
sparkConf:
  "spark.kubernetes.executor.livenessProbe.enabled": "true"
  "spark.kubernetes.executor.livenessProbe.initialDelaySeconds": "300"
  "spark.kubernetes.executor.livenessProbe.timeoutSeconds": "10"
  "spark.kubernetes.executor.readinessProbe.enabled": "true"
  "spark.kubernetes.executor.readinessProbe.initialDelaySeconds": "60"
```

These settings are from production troubleshooting guidance for Spark on Kubernetes; they give the executor time to start and avoid false-positive kills during shuffle-heavy phases.

## Common failures & fixes

- **Executor Pods are `OOMKilled` even though the Spark UI shows low heap usage**
  - Cause: Kubernetes memory limit is below `spark.executor.memory + spark.executor.memoryOverhead`.
  - Fix: Raise the Pod memory limit (or lower the Spark values) so the limit covers heap plus overhead. For PySpark, increase `memoryOverhead` to account for Python worker processes.

- **Driver Pod is `OOMKilled` and the application aborts**
  - Cause: Driver memory is insufficient for the DAG, broadcast variables, task scheduling metadata, or a large `collect()`/`toPandas()`.
  - Fix: Raise `spark.driver.memory` and `spark.driver.memoryOverhead`, avoid collecting large datasets to the driver, and inspect driver logs for the stage that was running when it died.

- **Driver Pod dies on a node failure and the job is lost**
  - Cause: The driver is a single Pod; Kubernetes does not reschedule a failed Pod the way a Deployment controller does.
  - Fix: Keep the driver on stable (non-spot) nodes, consider a controller that recreates the SparkApplication, and design output writes to be idempotent so a re-run is safe.

- **Executors keep being created and killed in a loop**
  - Cause: The workload OOMs every executor, and Spark 3.x defaults to unlimited executor retries (`spark.kubernetes.max.executor.failures` unset).
  - Fix: Set `spark.kubernetes.max.executor.failures` to a finite value; fix the underlying memory or skew issue before re-running.

- **`spark.task.maxFailures` is set but the job still churns executors**
  - Cause: `spark.task.maxFailures` counts task-level retries, not executor-level losses. An executor that dies while idle, or whose tasks are rescheduled successfully, does not increment this counter.
  - Fix: Use `spark.kubernetes.max.executor.failures` for the executor-loss threshold.

- **Driver is running but zero executors are created**
  - Cause: The driver's ServiceAccount lacks RBAC to create Pods, or the executor image is not pullable, or the executor Pod template is invalid.
  - Fix: Check driver logs for `KubernetesClusterSchedulerBackend` errors; verify the driver ServiceAccount can `create pods` in the namespace. Check `kubectl describe pod` events on any executor Pods that do start.

- **Executor Pod is evicted under node memory pressure**
  - Cause: Node is overcommitted; executor Pods have requests/limits that do not reflect their actual usage, or the node has other workloads competing for memory.
  - Fix: Right-size executor requests and limits; use dedicated node pools or taints/tolerations for Spark; monitor node pressure and disk.

- **Shuffle fetch failures after an executor disappears**
  - Cause: Shuffle data lived on the lost executor's local disk; without an external shuffle service, Spark must recompute upstream stages.
  - Fix: Enable `spark.shuffle.service.enabled` and dynamic allocation so shuffle data survives executor removal.

- **Driver cannot create executor Pods due to RBAC**
  - Cause: The driver ServiceAccount lacks `create`, `list`, or `delete` on `pods`, or lacks permissions on `services` and `configmaps`.
  - Fix: Grant the driver ServiceAccount a Role or ClusterRole covering Pods, Services, and ConfigMaps in the target namespace. The Kubernetes docs explicitly require these permissions for the driver's service account.

- **Executor Pods are scheduled on preemptible/spot nodes and keep getting evicted**
  - Cause: Executors are intentionally disposable, but aggressive spot interruption rates can outpace Spark's replacement and retry logic.
  - Fix: Keep the **driver** on stable capacity; allow executors on spot with sufficient replacement headroom and a bounded `spark.kubernetes.max.executor.failures`.

- **Driver and executor are sized identically, and one of them is wrong**
  - Cause: Copy-paste resource configuration without separating the roles.
  - Fix: Driver is usually smaller (1–2 cores, 2–4 GiB heap plus overhead); executors are larger (4–8 cores, 8–16 GiB heap plus overhead). Size them independently based on the Spark UI and driver logs.

- **Client-mode job fails when the submission host disconnects**
  - Cause: In client mode, the driver runs outside the cluster; losing the submission host loses the driver and the application.
  - Fix: Use cluster mode for production jobs. Reserve client mode for development and interactive use.

- **SparkApplication restarts the driver after a failure despite expecting it to stop**
  - Cause: `restartPolicy` defaults to `OnFailure` at the SparkApplication level; when the driver exits non-zero, the operator restarts the application.
  - Fix: Set `spec.restartPolicy.type: Never` at the top level of the SparkApplication, not inside the Pod template.

## References

- [Outshift: The anatomy of Spark applications on Kubernetes](https://outshift.cisco.com/blog/in-depth-tech/spark-k8s-internals) — driver and executor roles, external shuffle service, `SPARK_DRIVER_URL`
- [Apache Spark documentation: Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html) — driver/executor Pod lifecycle, ServiceAccount permissions
- [Spark on Kubernetes Design Proposal (SPARK-18278)](https://issues.apache.org/jira/secure/attachment/12881586/SPARK-18278%20Spark%20on%20Kubernetes%20Design%20Proposal%20Revision%202%20(1).pdf) — scheduler backend, executor allocation design
- [SPARK-23980: Resilient Spark driver on Kubernetes](https://issues.apache.org/jira/si/jira.issueviews:issue-html/SPARK-23980/SPARK-23980.html) — driver Pod is not rescheduled on node failure
- [Writing a SparkApplication (Kubeflow Spark Operator)](https://github.com/kubeflow/website/blob/0689ec66f717b3cccfe21d2bd1904a9f9e029cef/content/en/docs/components/spark-operator/user-guide/writing-sparkapplication.md) — SparkApplication manifest structure, cluster mode
- [Sempervent: Spark on Kubernetes best practices](https://github.com/sempervent/sempervent.github.io/blob/main/docs/best-practices/data-processing/spark/spark-on-kubernetes.md) — client vs cluster mode trade-offs, resource configuration
- [Acceldata: Spark Resource Management](https://documentation.acceldata.io/docs/acceldata/adoc/documentation/spark-resource-management) — driver and executor sizing guidance
- [Volcengine: Spark on Kubernetes Pod crash troubleshooting](https://www.volcengine.com/article/857732) — OOMKilled and memory limit vs heap + overhead, health probe delays, external shuffle service
- [Volcengine: Configuring executor failure threshold in Spark 3](https://www.volcengine.com/article/4471136) — `spark.kubernetes.max.executor.failures`, `spark.task.maxFailures` distinction, SparkApplication `restartPolicy`
- [Apache Spark: Running on Kubernetes (executor resize and recovery mode)](https://github.com/apache/spark/blob/63be6f82dd27ee48dd87b48c69d127020d68ab84/docs/running-on-kubernetes.md) — heterogeneous executor management, memory resize plugin
