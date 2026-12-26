# Resource Allocation

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Resource allocation** is how a Spark application on Kubernetes decides **how much CPU, memory, and local storage each driver and executor Pod gets, how many executor Pods exist, and when they are added or removed** — and then expresses those decisions as Kubernetes resource requests and limits that the scheduler can honour.

It has two distinct layers that are easy to confuse:

- **Spark's configuration layer:** `spark.executor.memory`, `spark.executor.cores`, `spark.executor.instances`, `spark.dynamicAllocation.*`, `spark.driver.memory`, and the `spark.kubernetes.*` overrides.
- **Kubernetes' scheduling layer:** the Pod's `resources.requests` and `resources.limits`, which determine whether the Pod can be scheduled and what it is allowed to consume at runtime.

The most common mistake is treating the two as the same thing. **Spark's memory setting is not the Pod's memory limit**; the limit is the **sum of heap and overhead** . And **CPU requests decide schedulability**, while CPU limits decide the burst ceiling — they are separate knobs .

Think of it this way:

- **Driver allocation:** One Pod. Enough memory for the DAG, broadcast variables, and scheduling metadata. Smaller than executors, but not negligible.
- **Executor allocation:** A fleet of Pods. Enough memory for data, cache, and shuffle. Sized for throughput per Pod, not for orchestration.
- **Static allocation:** A fixed executor count for the whole job.
- **Dynamic allocation:** Executor count grows and shrinks with task backlog and idle time, subject to a shuffle-preservation mechanism.

For example, a PySpark ETL job might be configured as:

```text
Driver:     spark.driver.memory=4g    + memoryOverhead=1g  →  Pod limit ≥ 5 GiB
Executors:  spark.executor.memory=8g  + memoryOverhead=2g  →  Pod limit ≥ 10 GiB
            spark.executor.cores=4, dynamic allocation 2–50 executors
```

The driver does not process data; the executors do. Sizing them independently — and checking that the Kubernetes limit actually covers the sum — is the core of resource allocation.

### How resource allocation works on Kubernetes

1. Spark computes each Pod's CPU and memory request and limit from Spark configuration and translates them into a Pod spec.
2. For **memory**, the request and limit are set by summing `spark.{driver,executor}.memory` and `spark.{driver,executor}.memoryOverhead` .
3. For **CPU**, `spark.{driver,executor}.cores` sets the request; `spark.kubernetes.{driver,executor}.limit.cores` sets the limit. The Kubernetes-specific `spark.kubernetes.{driver,executor}.request.cores` takes precedence over `spark.{driver,executor}.cores` for the Pod's CPU request **without changing task parallelism** .
4. The Kubernetes scheduler uses **requests** to decide placement. A Pod whose request exceeds every node's allocatable capacity stays `Pending`; lowering the request to make it schedulable can cause eviction later if actual usage exceeds the request .
5. With **dynamic allocation**, the driver requests more executors when tasks are backlogged and releases idle executors, provided shuffle data can be preserved .
6. **Pod templates** supply scheduling fields Spark configuration cannot express — node selectors, affinity, tolerations, priority classes — and are the standard way to isolate driver and executor Pods onto different node pools .
7. Namespace-level **ResourceQuota** and **LimitRange** bound total consumption and provide defaults; they can also create quota deadlocks when multiple jobs compete .

### Driver vs executor resource profiles

| Dimension | Driver | Executors |
|---|---|---|
| **Count** | 1 | Many (fixed or dynamic) |
| **Memory setting** | `spark.driver.memory` | `spark.executor.memory` |
| **Overhead setting** | `spark.driver.memoryOverhead` | `spark.executor.memoryOverhead` |
| **Pod memory limit** | heap + overhead | heap + overhead |
| **Cores** | Usually 1–2 | Usually 3–5, up to 5–8 to avoid excessive context switching  |
| **Typical heap** | 2–4 GiB | 8–16 GiB, often 14–20 GiB per guidance with 20–30% headroom  |
| **Primary consumer** | DAG, metadata, broadcasts, task scheduling | Data, cache, shuffle |
| **Scales?** | No | Yes, with dynamic allocation |
| **Failure impact** | Application fails | Tasks retried; executor replaced |

A driver sized like an executor wastes cluster capacity; an executor sized like a driver starves the data path. Size them from different evidence: driver logs and the DAG for the driver, Spark UI task metrics for executors.

### Memory: heap, overhead, and the Pod limit

Spark's memory model on Kubernetes is a sum, not a single number:

```text
Pod memory limit  ≥  spark.{driver,executor}.memory
                     + spark.{driver,executor}.memoryOverhead
```

`memoryOverhead` covers off-heap memory, non-JVM tasks, native libraries, and system processes. Its default factor is **0.10 for JVM jobs and 0.40 for non-JVM jobs** (PySpark, SparkR), set by `spark.kubernetes.memoryOverheadFactor` and overridden per role by `spark.driver.memoryOverheadFactor` and `spark.executor.memoryOverheadFactor` . The higher non-JVM default exists because Python worker processes live outside the JVM heap and commonly trigger "Memory Overhead Exceeded" failures .

If the Kubernetes limit is smaller than heap + overhead, the kernel OOM killer terminates the Pod with exit code 137 **even when the Spark UI shows heap usage below the configured heap size**. In PySpark, a 2 GiB overhead on an 8 GiB heap is only 25% and is often too small; 30% is a more realistic reserve .

### CPU: request, limit, and task parallelism

CPU has a subtler split than memory:

| Property | Effect | Changes task parallelism? |
|---|---|---|
| `spark.{driver,executor}.cores` | Sets the Spark task concurrency and, by default, the Kubernetes CPU request | Yes |
| `spark.kubernetes.{driver,executor}.request.cores` | Overrides the Kubernetes CPU **request** | **No** — task parallelism is unaffected  |
| `spark.kubernetes.{driver,executor}.limit.cores` | Sets the Kubernetes CPU **limit** (burst ceiling) | No |

This separation lets an I/O-bound ETL job run many concurrent tasks per executor while reserving few physical cores — the Kubernetes request can be lower than `spark.executor.cores` because the workload is mostly waiting on JDBC or object storage . The reverse (request higher than cores) also works when the workload is CPU-heavy and you want the scheduler to reserve real capacity.

### Dynamic allocation and shuffle preservation

Dynamic allocation turns a fixed executor fleet into a responsive one. It is **disabled by default** .

**Request policy:** When pending tasks exceed `spark.dynamicAllocation.schedulerBacklogTimeout` (default 1s), the driver requests executors. If the backlog persists, it requests additional batches every `sustainedSchedulerBacklogTimeout` (default 1s), growing exponentially: 1, 2, 4, 8, and so on .

**Remove policy:** When an executor stays idle longer than `spark.dynamicAllocation.executorIdleTimeout` (default 60s), the driver releases it . Executors holding cached data use `cachedExecutorIdleTimeout`, which defaults to infinity — cached executors are not released unless you lower it .

**Shuffle preservation is mandatory.** Removing an executor loses its shuffle data, so dynamic allocation requires one of:

| Mechanism | Configuration | When to use |
|---|---|---|
| **Shuffle tracking** | `spark.dynamicAllocation.shuffleTracking.enabled=true` | Default for Spark on Kubernetes without an external shuffle service  |
| **External Shuffle Service** | `spark.shuffle.service.enabled=true` | When ESS is deployed on each worker node  |
| **Node decommissioning** | `spark.decommission.enabled=true` + `spark.storage.decommission.shuffleBlocks.enabled=true` | Copies shuffle blocks off decommissioned nodes  |
| **Celeborn / ShuffleDataIO** | `spark.shuffle.sort.io.plugin.class` | Spark 3.5+, external shuffle service; **disable shuffle tracking** or idle executors will never be released  |

`spark.dynamicAllocation.maxExecutors` should always be finite. Leaving it unset means unbounded Pod creation .

### Static vs dynamic allocation

| Aspect | Static | Dynamic |
|---|---|---|
| Executor count | Fixed at submission | Scales between min and max |
| Cluster utilization | Reserves for the full job duration | Reclaims idle capacity |
| Shuffle preservation | Not required | Required (tracking, ESS, or ShuffleDataIO) |
| Best for | Short, predictable jobs; clusters with reserved capacity | Long jobs with variable phases; shared clusters |
| Main risk | Over-provisioning during idle phases | Shuffle data pinned to executors; scale-down stalls if preservation is misconfigured  |

### Heterogeneous executors and resource profiles

Spark also supports **different executor shapes within one application**, through two complementary mechanisms:

- **Declarative (`ResourceProfile` / stage-level scheduling):** The application states up front which resources each stage needs; executors for a custom profile are requested with those fixed resources, typically via dynamic allocation . A common pattern is an ETL stage on CPU-only executors followed by an ML stage that needs GPUs .
- **Observation-driven (Spark 4.x):** Built-in plugins grow running executors in place when memory usage crosses a threshold, and a recovery mode changes how replacement executors are created after an OOM. `ExecutorResizePlugin` patches the Pod's memory request and limit through the `resize` subresource without restarting the container, using the Kubernetes metrics API .

Stage-level scheduling is supported on Kubernetes; when dynamic allocation is disabled, tasks with different resource requirements share executors with the default profile, and when dynamic allocation is enabled, new executors are acquired per `ResourceProfile` and must match exactly . Pod template resources apply **only to the base default profile**, not to custom profiles .

### Scheduling placement and namespace bounds

Resource allocation is not only “how much” but “where” and “within what ceiling.”

- **Node selection:** `nodeSelector`, affinity, and tolerations decide which nodes are eligible. A common mismatch is a templated node label that has drifted from the cluster, or a tainted dedicated pool without a matching toleration .
- **Driver/executor separation:** Driver and executor scheduling can be configured independently — for example, driver on a stable node pool and executors on a scalable or spot pool .
- **Priority:** `priorityClassName` in a driver or executor Pod template gives the Pod a Kubernetes priority for preemption .
- **Namespace quotas:** `ResourceQuota` caps total namespace consumption; `LimitRange` sets per-container defaults and min/max . Multiple jobs submitting concurrently can fill the quota with requests, leaving running jobs unable to add executors — a quota deadlock .
- **External scheduling (Kueue):** Kueue reproduces Spark's resource computation to reserve quota for the driver and executors. Spark, not the operator, computes the CPU and memory requests, and Kueue mirrors that calculation . Dynamic allocation is supported only for SparkApplications annotated `kueue.x-k8s.io/elastic-job: "true"` .

## Key points

- **Pod memory limit = heap + overhead, not heap alone.** If the limit is below the sum, the Pod is OOMKilled regardless of heap utilization .
- **Overhead default is 0.10 for JVM and 0.40 for non-JVM.** PySpark and SparkR need the larger reserve because Python workers live outside the JVM heap .
- **`spark.kubernetes.memoryOverheadFactor` is the Kubernetes-level default**; `spark.executor.memoryOverheadFactor` and `spark.driver.memoryOverheadFactor` override it per role .
- **CPU requests decide schedulability; limits decide burst.** A Pod whose request exceeds every node's allocatable capacity stays `Pending`; a limit above the request lets it burst .
- **`spark.kubernetes.{driver,executor}.request.cores` changes the Pod request without changing task parallelism.** It takes precedence over `spark.{driver,executor}.cores` for the request only .
- **`spark.executor.cores` is both task concurrency and the default CPU request.** Use the Kubernetes override when the two need to differ.
- **Driver is smaller than executors, but not by a fixed ratio.** Driver memory covers DAG, metadata, and broadcasts; executor memory covers data, cache, and shuffle .
- **Executor cores of 3–5 (up to 5–8) are a practical band.** Too many cores per executor increases context-switching overhead without proportional throughput .
- **Dynamic allocation is disabled by default.** Enable it explicitly and set a finite `maxExecutors` .
- **Dynamic allocation requires shuffle preservation.** Shuffle tracking is the Kubernetes default; ESS, node decommissioning, or Celeborn are alternatives .
- **Disable shuffle tracking when using Celeborn.** Shuffle tracking prevents idle executors from being released in that configuration .
- **Executors with cached data are not released by default.** `cachedExecutorIdleTimeout` defaults to infinity; lower it if cached executors should be reclaimed .
- **Executor request policy is exponential.** Backlog triggers batches of 1, 2, 4, 8 executors by default; the first batch fires after `schedulerBacklogTimeout` (1s) .
- **Executor Pods can be shaped differently within one application** through `ResourceProfile` / stage-level scheduling, or in Spark 4.x through observation-driven resize and recovery plugins .
- **Pod template resources apply only to the default resource profile.** Custom profiles do not inherit them .
- **Pod templates are the path for scheduling fields.** Node selectors, affinity, tolerations, and `priorityClassName` belong in the driver and executor templates, not in `sparkConf` .
- **Use a Pod anti-affinity rule to spread executors.** Executors created from the same spec may otherwise concentrate on a few nodes, so a single node failure can take out many at once.
- **Driver and executor can be placed on different node pools.** For example, driver on stable on-demand nodes, executors on scalable or spot capacity .
- **ResourceQuota can deadlock concurrent jobs.** Requests from new jobs can fill the quota before running jobs finish scaling, leaving executors `Pending` .
- **LimitRange supplies defaults; it does not guarantee resources.** It sets per-container defaults and bounds, while requests and queueing provide guarantees .
- **Kueue reserves quota by mirroring Spark's resource computation.** For dynamic allocation it requires the elastic-job annotation .
- **Lowering requests to make a Pod schedulable can cause later eviction.** The scheduler places on requests, but node pressure is judged against actual usage .
- **`spark.kubernetes.local.dirs.tmpfs=true` charges local scratch to Pod memory.** If tmpfs-backed local dirs are enabled, increase `memoryOverheadFactor` accordingly .
- **CPU limits are optional; memory limits are effectively mandatory.** Without a memory limit the Pod can consume node memory and trigger eviction of neighbours; without a CPU limit it can burst but will be throttled.
- **The driver's ServiceAccount needs permission to create executor Pods.** Resource allocation fails at zero executors if the driver cannot create Pods, regardless of how well the numbers are sized.
- **Size from evidence, not folklore.** Driver logs and the Spark UI's task metrics (input size, spill, GC time) tell you whether memory is going to heap, overhead, or skew; a fixed “14–20 GiB per executor” is a starting point, not a rule .

## Commands / manifests

### 1. Static allocation with explicit driver and executor sizing

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode cluster \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  --conf spark.driver.memory=4g \
  --conf spark.driver.memoryOverhead=1g \
  --conf spark.executor.memory=8g \
  --conf spark.executor.memoryOverhead=2g \
  --conf spark.executor.cores=4 \
  --conf spark.executor.instances=10 \
  local:///opt/spark/jobs/etl.py
```

The executor Pod limit should be at least `8g + 2g = 10 GiB`; the driver Pod limit at least `4g + 1g = 5 GiB`.

### 2. Dynamic allocation with shuffle tracking

```bash
--conf spark.dynamicAllocation.enabled=true \
--conf spark.dynamicAllocation.minExecutors=2 \
--conf spark.dynamicAllocation.maxExecutors=50 \
--conf spark.dynamicAllocation.executorIdleTimeout=60s \
--conf spark.dynamicAllocation.schedulerBacklogTimeout=1s \
--conf spark.dynamicAllocation.shuffleTracking.enabled=true
```

Set `shuffleTracking.enabled=false` if using Celeborn or an external shuffle service that already preserves shuffle data .

### 3. CPU request separate from task parallelism

```bash
--conf spark.executor.cores=8 \
--conf spark.kubernetes.executor.request.cores=4 \
--conf spark.kubernetes.executor.limit.cores=8
```

The executor runs up to 8 concurrent tasks, but the Kubernetes scheduler reserves only 4 CPU cores and allows bursting to 8 . Use this for I/O-bound ETL workloads that spend most of their time waiting on JDBC or object storage .

### 4. PySpark with a raised overhead reserve

```bash
--conf spark.executor.memory=8g \
--conf spark.executor.memoryOverhead=2.5g \
--conf spark.executor.pyspark.memory=1g
```

For PySpark, 30% overhead on the heap is a realistic starting point because Python worker processes are not part of the JVM heap . `spark.executor.pyspark.memory` accounts for the Python process separately where needed .

### 5. Driver and executor Pod templates for placement and priority

```yaml
# driver-template.yaml
apiVersion: v1
kind: Pod
spec:
  nodeSelector:
    workload: spark-driver
  tolerations:
    - key: dedicated
      operator: Equal
      value: spark-driver
      effect: NoSchedule
  priorityClassName: spark-critical
```

```yaml
# executor-template.yaml
apiVersion: v1
kind: Pod
spec:
  nodeSelector:
    workload: spark-executor
  tolerations:
    - key: dedicated
      operator: Equal
      value: spark-executor
      effect: NoSchedule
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

```bash
--conf spark.kubernetes.driver.podTemplateFile=driver-template.yaml \
--conf spark.kubernetes.executor.podTemplateFile=executor-template.yaml
```

Use `preferredDuringSchedulingIgnoredDuringExecution` for the anti-affinity rule unless the cluster has enough distinct nodes for a hard constraint .

### 6. Namespace quota and defaults

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: spark-quota
  namespace: spark-jobs
spec:
  hard:
    requests.cpu: "200"
    requests.memory: 800Gi
    limits.cpu: "400"
    limits.memory: 1200Gi
    pods: "300"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: spark-defaults
  namespace: spark-jobs
spec:
  limits:
    - type: Container
      default:
        cpu: "1"
        memory: 2Gi
      defaultRequest:
        cpu: 500m
        memory: 1Gi
```

`ResourceQuota` caps total namespace consumption; `LimitRange` supplies defaults for containers that declare none .

### 7. Verify what the Pod actually requests and limits

```bash
# Driver Pod resources
kubectl get pod <driver-pod> -n spark-jobs \
  -o jsonpath='{.spec.containers[0].resources}{"\n"}'

# Executor Pod resources
kubectl get pod <executor-pod> -n spark-jobs \
  -o jsonpath='{.spec.containers[?(@.name=="spark-kubernetes-executor")].resources}{"\n"}'

# Spark's configured heap and overhead, from driver logs
kubectl logs <driver-pod> -n spark-jobs | grep -E 'executor.memory|executor.memoryOverhead'
```

If the Pod limit is lower than the sum of heap and overhead, the Pod is an OOMKilled waiting to happen .

### 8. Diagnose a Pending executor Pod

```bash
kubectl describe pod <executor-pod> -n spark-jobs | grep -A10 Events
```

Typical events and their meaning :

```text
0/6 nodes are available: 3 Insufficient cpu,
2 node(s) didn't match node selector, 1 node(s) had untolerated taint.
```

Read the event first: it tells you whether the cause is CPU/memory shortage, node selector mismatch, an untolerated taint, an unbound PVC, or a namespace quota .

### 9. Inspect namespace quota usage

```bash
kubectl describe quota -n spark-jobs
kubectl describe limitrange -n spark-jobs
```

Compare used against hard limits; if used is near the ceiling and the waiting Pods are replacements for a running job, it is a quota deadlock, not a node shortage .

### 10. Enable dynamic allocation with a finite ceiling

```yaml
sparkConf:
  "spark.dynamicAllocation.enabled": "true"
  "spark.dynamicAllocation.minExecutors": "2"
  "spark.dynamicAllocation.maxExecutors": "50"
  "spark.dynamicAllocation.shuffleTracking.enabled": "true"
  "spark.dynamicAllocation.cachedExecutorIdleTimeout": "300s"
```

Leaving `maxExecutors` unset permits unbounded executor creation .

### 11. Spark 4.x memory resize plugin

```bash
--conf spark.plugins=ExecutorResizePlugin \
--conf spark.kubernetes.executor.resizeInterval=1m \
--conf spark.kubernetes.executor.resizeThreshold=0.8 \
--conf spark.kubernetes.executor.resizeMaxMemory=16g
```

Requires Kubernetes 1.33+ with in-place Pod resize, a metrics server, and driver ServiceAccount permissions to list Pods, get `metrics.k8s.io`, and patch the `pods/resize` subresource .

## Common failures & fixes

- **Executor Pods `OOMKilled` (exit code 137) while the Spark UI shows low heap usage**
  - Cause: Kubernetes memory limit is below `spark.executor.memory + spark.executor.memoryOverhead`; off-heap, Python workers, or native buffers exceed the difference .
  - Fix: Raise the Pod limit or the overhead so `limit ≥ heap + overhead`. For PySpark, raise `spark.executor.memoryOverhead` or `spark.kubernetes.memoryOverheadFactor` rather than inflating the heap.

- **PySpark executors OOM despite a generous `spark.executor.memory`**
  - Cause: Python worker processes live outside the JVM heap and are charged to overhead; the default non-JVM overhead factor is 0.40 .
  - Fix: Reserve ~30% overhead on the heap or set `spark.executor.pyspark.memory` explicitly .

- **Driver Pod `OOMKilled` and the application aborts**
  - Cause: Driver memory is insufficient for the DAG, broadcasts, or a `collect()`/`toPandas()` that pulls data to the driver.
  - Fix: Raise `spark.driver.memory` and `spark.driver.memoryOverhead`; remove driver-side collects; inspect driver logs for the stage running when it died.

- **Executor Pods stay `Pending`**
  - Cause: CPU or memory request exceeds every node's allocatable capacity, a node selector or taint does not match, a PVC is unbound, or a namespace quota is exhausted .
  - Fix: Read `kubectl describe pod` Events first. Lower the request only if it is genuinely oversized; otherwise add capacity or fix the selector/toleration/quota.

- **Lowering requests to make a Pod schedulable causes later eviction**
  - Cause: The scheduler places on requests, but node pressure is judged on actual usage; an under-requested Pod is evicted under pressure .
  - Fix: Keep requests close to real usage; use limits above requests for burst instead of under-requesting.

- **Executors never scale down after enabling dynamic allocation**
  - Cause: Shuffle tracking holds executors that still have shuffle data; cached executors have an infinite idle timeout; or shuffle tracking is enabled alongside Celeborn .
  - Fix: Disable shuffle tracking when using Celeborn; lower `cachedExecutorIdleTimeout`; verify the shuffle-preservation mechanism matches the cluster.

- **Dynamic allocation never scales up**
  - Cause: Backlog is below `schedulerBacklogTimeout`; `maxExecutors` is already reached; or the driver cannot create Pods (RBAC or quota).
  - Fix: Check driver logs for executor allocation errors and `maxExecutors`; verify the driver ServiceAccount can create Pods and namespace quota has room.

- **Namespace quota deadlock between concurrent jobs**
  - Cause: New jobs' requests fill the quota before running jobs finish scaling, so running jobs cannot add executors .
  - Fix: Give different priority classes separate namespaces or quotas, reserve quota for critical jobs, or use a queueing system such as Kueue .

- **Executor Pods concentrate on a few nodes and a node failure kills many at once**
  - Cause: All executors come from the same spec and Kubernetes places them without spread constraints.
  - Fix: Add Pod anti-affinity on `spark-app-name` with `topologyKey: kubernetes.io/hostname` in the executor template.

- **Executor Pods cannot be scheduled on the intended node pool**
  - Cause: The node pool is tainted but the executor template lacks the matching toleration, or the node selector has drifted from the cluster's labels .
  - Fix: Put node selectors and tolerations in the executor Pod template; verify the labels exist on the nodes.

- **Driver and executor land on the same node pool despite separate requirements**
  - Cause: A global `nodeSelector` applied to both roles, rather than separate driver and executor templates .
  - Fix: Split the scheduling configuration into `spark.kubernetes.driver.podTemplateFile` and `spark.kubernetes.executor.podTemplateFile`.

- **CPU request override does not change task concurrency**
  - Cause: `spark.kubernetes.executor.request.cores` only changes the Kubernetes request; task parallelism still comes from `spark.executor.cores` .
  - Fix: Set both: `spark.executor.cores` for parallelism and `spark.kubernetes.executor.request.cores` for the reserved CPU.

- **Custom resource profile executors ignore the Pod template**
  - Cause: Pod template resources apply only to the base default profile; custom `ResourceProfile` executors do not inherit them .
  - Fix: Specify resources in the `ResourceProfile` itself rather than relying on the template.

- **`Pending` executor Pods pile up when the cluster is out of capacity**
  - Cause: The driver keeps requesting executors up to the instance count or `maxExecutors`.
  - Fix: Set `spark.kubernetes.executor.maxRetries=0` (or `1`) and a finite `maxExecutors`; clean up existing `Pending` Pods.

- **Driver cannot create executor Pods: `Forbidden`**
  - Cause: The driver ServiceAccount lacks permission to create Pods, Services, or ConfigMaps.
  - Fix: Bind a Role covering Pods, Services, and ConfigMaps to the driver ServiceAccount; verify with `kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<sa>`.

- **Memory limit looks sufficient but the Pod is still killed under load**
  - Cause: `spark.kubernetes.local.dirs.tmpfs=true` charges local scratch to Pod memory, so the limit needs to include local storage as well .
  - Fix: Increase `memoryOverheadFactor` when tmpfs local dirs are enabled, or disable tmpfs and use node-local disk.

## References

- [Apache Spark documentation: Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html) — resource requests and limits, memory sum, configuration properties
- [Spark source: running-on-kubernetes.md (container resources)](https://apache.googlesource.com/spark/+show/87c744b60507f82e1722f1488f1741cb2bb8e8e5/docs/running-on-kubernetes.md#6) — CPU request/limit, memory = heap + overhead, priority scheduling
- [Spark source: running-on-kubernetes.md (heterogeneous executors)](https://apache.googlesource.com/spark/+show/master/docs/running-on-kubernetes.md#3) — resize plugins, recovery mode, tmpfs local dirs
- [Spark documentation: Running Spark on Kubernetes 3.0.0](https://dlcdn.apache.org/spark/docs/4.0.0/running-on-kubernetes.html#4) — `memoryOverheadFactor` defaults for JVM and non-JVM
- [Spark documentation: Stage level scheduling](https://downloads.apache.org/spark/docs/4.0.0-preview1/configuration.html#stage-level-scheduling-overview) — ResourceProfile behavior with and without dynamic allocation
- [Alibaba Cloud: Configure Dynamic Resource Allocation for Spark jobs](https://www.alibabacloud.com/help/en/ack/ack-managed-and-ack-dedicated/use-cases/configure-dynamic-resource-allocation-for-spark-jobsobs#1) — request/remove policy, shuffle preservation options, Celeborn interaction
- [Acceldata: Spark Resource Management](https://docs.acceldata.io/docs/acceldata/adoc/documentation/spark-resource-management) — driver vs executor sizing, cores 3–5, 14–20 GB per executor with headroom
- [Kueue documentation: Run a SparkApplication](https://kueue.sigs.k8s.io/v0.21/docs/tasks/run/kubeflow/sparkapplications/) — quota computation, dynamic allocation and elastic-job annotation
- [Kubernetes documentation: ResourceQuota and LimitRange](https://kubernetes.io/docs/concepts/policy/resource-quotas/) — namespace-level bounds and defaults
- [Volcengine: Spark on Kubernetes troubleshooting (Pending and scheduling trade-offs)](https://www.dtstack.com/zh-cn/blogs/spark-on-kubernetes-troubleshooting#1) — event-based diagnosis, quota deadlock, request vs limit, node selector drift
- [Volcengine: Spark executor cores and memoryOverhead tuning](https://www.volcengine.com/article/857732) — cores band, overhead for PySpark
- [Volcengine: Configure different driver and executor node pools on AKS](https://www.volcengine.com/article/1706917) — independent node selectors for driver and executor
- [Alibaba Cloud: Use elastic container instances for Spark jobs](https://www.alibabacloud.com/help/en/ack/ack-managed-and-ack-dedicated/use-cases/use-elastic-container-instances-to-run-spark-jobs) — driver stability, executor overflow, taints and tolerations
