# Dynamic Allocation

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Dynamic allocation** is Spark's mechanism for **scaling the number of executor Pods up and down during a job**, based on workload demand — instead of holding a fixed executor fleet for the job's entire duration.

It is a **Spark-level feature**, not a Kubernetes autoscaler. The Spark driver, not the Kubernetes scheduler or HPA, decides when to request more executors and when to release idle ones. Kubernetes only executes those decisions by creating and deleting Pods.

The feature is **disabled by default** in every deployment mode, including Kubernetes. Enabling it requires two decisions: turn on dynamic allocation, and choose a **shuffle-data preservation mechanism** — because removing an executor that still holds shuffle blocks would force recomputation or cause `ShuffleFetchFailedException`.

Think of it this way:

- **Request policy:** "Are there pending tasks waiting?" → ask for more executors.
- **Remove policy:** "Has this executor been idle long enough, and is it safe to let go?" → release it.
- **Shuffle preservation:** "Will removing this executor lose data another stage needs?" → if yes, keep it alive.

For example, a long ETL job with a heavy transform phase followed by a small write phase can run 50 executors during the transform and shrink to 2 during the write, instead of reserving 50 for the entire runtime.

The relationship looks like this:

```text
Driver (ExecutorAllocationManager)
   │
   ├── pending tasks > schedulerBacklogTimeout → request executors
   │        batch sizes: 1, 2, 4, 8 … (exponential)
   │
   └── executor idle > executorIdleTimeout
            │
            ├── holds shuffle data? → keep (shuffle tracking / ESS / plugin)
            └── safe to remove → release Pod
```

### How dynamic allocation works

1. **Enable it explicitly.** Set `spark.dynamicAllocation.enabled=true`. Without this, `minExecutors`, `maxExecutors`, and the timeout properties have no effect.
2. **Initial fleet:** The driver starts with `max(instances, minExecutors, initialExecutors)` executors — `initialExecutors` defaults to `minExecutors`.
3. **Request policy:** When pending tasks exceed `spark.dynamicAllocation.schedulerBacklogTimeout` (default **1 second**), the driver requests executors. If the backlog persists, it requests additional batches every `sustainedSchedulerBacklogTimeout` (default 1 second), growing **exponentially: 1, 2, 4, 8…**.
4. **Remove policy:** When an executor has no pending tasks and remains idle longer than `spark.dynamicAllocation.executorIdleTimeout` (default **60 seconds**), the driver releases it.
5. **Shuffle preservation:** The driver checks whether the executor holds shuffle data. With shuffle tracking, executors holding shuffle blocks are kept until `shuffleTracking.timeout` expires or the job completes — even if they are idle.
6. **Scale-down is not instantaneous.** Because shuffle-holding executors are retained, **"idle" does not mean "removed"**. A job may show idle executors for minutes after the last task completes.

### The four shuffle-preservation mechanisms

Dynamic allocation is only safe if shuffle data survives executor removal. Spark offers four mechanisms; pick **one** that matches the deployment.

| Mechanism | Configuration | Best for | Key caveat |
|---|---|---|---|
| **Shuffle tracking** | `spark.dynamicAllocation.shuffleTracking.enabled=true` | Kubernetes **without** an external shuffle service — the default on K8s | Idle executors holding shuffle data are **not released** until `shuffleTracking.timeout` or job completion |
| **External Shuffle Service (ESS)** | `spark.shuffle.service.enabled=true` | Clusters where ESS is deployed on every worker node | Must be deployed **in advance**; not available out of the box on most managed Kubernetes |
| **Node decommissioning** | `spark.decommission.enabled=true` + `spark.storage.decommission.shuffleBlocks.enabled=true` | Spot/preemptible nodes being drained | Copies shuffle blocks to peer executors before the node goes away |
| **ShuffleDataIO plugin** | `spark.shuffle.sort.io.plugin.class=…` | Celeborn, or a custom remote shuffle service | With Celeborn, **disable shuffle tracking** or idle executors are never released |

The **default** for `spark.dynamicAllocation.shuffleTracking.enabled` is **`true`** when dynamic allocation is enabled on Kubernetes, and Spark Operator made this the default so existing manifests do not break.

### Shuffle tracking: the subtle part

Shuffle tracking is the path of least resistance on Kubernetes, but it has a behaviour that surprises operators:

**An executor holding shuffle data is not removed on `executorIdleTimeout`.** It stays alive until the shuffle data is no longer needed — controlled by `spark.dynamicAllocation.shuffleTracking.timeout` (default **infinity**) — or the job completes. Setting the timeout too short risks removing an executor while its shuffle data is still needed, causing `ShuffleFetchFailedException`.

This is why a job can show **idle executors that will not terminate** even after `executorIdleTimeout` has passed: the executors are holding shuffle blocks for downstream stages. It is not a bug — it is the preservation mechanism working as designed. To let them go earlier, lower `shuffleTracking.timeout` (with the recomputation risk that entails) or move to an external shuffle service.

### Dynamic allocation with Celeborn

Celeborn is a remote shuffle service that removes the dependency on local disk. With Celeborn, **shuffle tracking must be disabled** — otherwise idle executors holding shuffle data are never released.

```bash
# Spark 3.5.0+ with Celeborn
spark.shuffle.sort.io.plugin.class=org.apache.spark.shuffle.celeborn.CelebornShuffleDataIO
spark.dynamicAllocation.shuffleTracking.enabled=false
```

On **Spark 3.4.0+**, disabling shuffle tracking is **highly recommended** when using Celeborn. On **Spark earlier than 3.5.0**, Celeborn required a Spark patch to support dynamic allocation at all.

### Dynamic allocation with persistent shuffle storage (e.g. FSx Lustre)

A related trap: using a plugin such as `KubernetesLocalDiskShuffleDataIO` to persist shuffle data on a shared volume (FSx Lustre, EFS) **while shuffle tracking is enabled**. The tracking mechanism only understands local-disk shuffle; it cannot tell whether shuffle data on external storage has been fully read, so it **keeps executors alive indefinitely**.

The fix is to align the preservation mechanism with the storage layer: if shuffle data lives on durable external storage that survives executor removal, use the corresponding ShuffleDataIO plugin and disable shuffle tracking, rather than layering tracking on top.

## Key points

- **Dynamic allocation is disabled by default** in all deployment modes. Enable it with `spark.dynamicAllocation.enabled=true`.
- **It is a Spark driver feature, not a Kubernetes autoscaler.** The driver decides; Kubernetes creates and deletes the Pods.
- **Enabling it requires a shuffle-preservation mechanism.** Without one of shuffle tracking, ESS, decommissioning, or a ShuffleDataIO plugin, Spark rejects the configuration or the job fails at runtime.
- **Shuffle tracking is the Kubernetes default**, and `shuffleTracking.enabled` defaults to `true` when dynamic allocation is enabled.
- **Idle ≠ removed.** Executors holding shuffle data are kept until `shuffleTracking.timeout` (default infinity) or job completion — even after `executorIdleTimeout` passes.
- **`shuffleTracking.timeout` defaults to infinity.** Setting it too short risks removing executors while shuffle data is still needed, causing `ShuffleFetchFailedException`.
- **`maxExecutors` defaults to infinity.** Set a finite value to prevent unbounded Pod creation and surprise cloud bills.
- **`minExecutors` defaults to 0.** If the cluster is busy, a job with `minExecutors=0` may struggle to get executors back; size it so a long-running job retains a floor.
- **Initial fleet is `max(instances, minExecutors, initialExecutors)`.** `initialExecutors` defaults to `minExecutors`.
- **Request policy is exponential.** Backlog triggers batches of 1, 2, 4, 8 executors; the first batch fires after 1 second by default.
- **`executorIdleTimeout` defaults to 60 seconds.** This is the idle threshold for executors **without** shuffle or cached data.
- **Executors holding cached data use `cachedExecutorIdleTimeout`**, which defaults to infinity — cached executors are not released unless you lower it.
- **With Celeborn, disable shuffle tracking.** Leaving it on prevents idle executors from ever being released.
- **With a persistent-storage shuffle plugin, tracking cannot tell when data is done.** Layering shuffle tracking on top of external shuffle storage keeps executors alive indefinitely.
- **ESS requires pre-deployment.** `spark.shuffle.service.enabled=true` only works if an external shuffle service is already running on the cluster; managed Kubernetes platforms often do not provide one.
- **Node decommissioning is for graceful node removal**, such as spot interruption or drain — not for routine scale-down. It requires `spark.decommission.enabled` and `spark.storage.decommission.shuffleBlocks.enabled`.
- **Dynamic allocation applies to executors only.** The driver count is fixed at one per application.
- **PVC reuse matters with dynamic allocation.** If executors mount dynamically provisioned PVCs, use `WaitForFirstConsumer` binding and `Delete` reclaim policy to avoid multi-attach errors, and enable PVC reuse on Spark 3.4+ (`spark.kubernetes.driver.reusePersistentVolumeClaim=true`).
- **`spark.kubernetes.allocation.batch.delay` (1s) and `batch.size` (20)** control how fast executor Pods are created; they are separate from the dynamic allocation request policy.
- **A custom shuffle manager may not be recognized as ESS.** The allocator can then run conservatively, refusing to scale down idle executors and leaving hundreds of Pods running.
- **Kueue and other quota schedulers are aware of dynamic allocation.** For elastic SparkApplications, `PodsReady` waits for `max(instances, minExecutors, initialExecutors)` executors to start before declaring the job ready.
- **The `initialExecutors` target can exceed `maxExecutors` during ramp-up.** Spark does not cap the initial target at `maxExecutors`, so startup may briefly request more than the maximum before settling.
- **Dynamic allocation changes the failure surface.** Executors are removed on purpose now, so shuffle preservation and output idempotency matter more than in a static deployment.

## Commands / manifests

### 1. Enable dynamic allocation with shuffle tracking (Kubernetes default)

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode cluster \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  --conf spark.dynamicAllocation.enabled=true \
  --conf spark.dynamicAllocation.shuffleTracking.enabled=true \
  --conf spark.dynamicAllocation.minExecutors=2 \
  --conf spark.dynamicAllocation.maxExecutors=50 \
  --conf spark.dynamicAllocation.initialExecutors=10 \
  --conf spark.dynamicAllocation.executorIdleTimeout=60s \
  --conf spark.dynamicAllocation.shuffleTracking.timeout=300s \
  local:///opt/spark/jobs/etl.py
```

`shuffleTracking.timeout=300s` is a deliberate compromise: it lets shuffle-holding executors be released after 5 minutes rather than waiting for job completion, at the cost of potential recomputation if a downstream stage still needs the data.

### 2. SparkApplication with dynamic allocation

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
  driver:
    serviceAccount: spark
  executor:
    cores: 4
    memory: "8g"
  sparkConf:
    "spark.dynamicAllocation.enabled": "true"
    "spark.dynamicAllocation.shuffleTracking.enabled": "true"
    "spark.dynamicAllocation.minExecutors": "2"
    "spark.dynamicAllocation.maxExecutors": "50"
    "spark.dynamicAllocation.initialExecutors": "10"
    "spark.dynamicAllocation.executorIdleTimeout": "60s"
    "spark.dynamicAllocation.shuffleTracking.timeout": "300s"
```

The Spark Operator defaults `shuffleTracking.enabled` to `true` when dynamic allocation is enabled; set it explicitly to `false` when using an external shuffle service.

### 3. Dynamic allocation with Celeborn (Spark 3.5.0+)

```yaml
sparkConf:
  "spark.dynamicAllocation.enabled": "true"
  "spark.dynamicAllocation.minExecutors": "1"
  "spark.dynamicAllocation.maxExecutors": "100"
  "spark.shuffle.sort.io.plugin.class": "org.apache.spark.shuffle.celeborn.CelebornShuffleDataIO"
  "spark.dynamicAllocation.shuffleTracking.enabled": "false"
  "spark.celeborn.master.endpoints": "celeborn-master-0.celeborn-master-svc.celeborn.svc.cluster.local:9097"
```

Disabling shuffle tracking is **required** here — with Celeborn, tracking prevents idle executors from being released.

### 4. Dynamic allocation with an external shuffle service

```bash
--conf spark.dynamicAllocation.enabled=true \
--conf spark.shuffle.service.enabled=true \
--conf spark.dynamicAllocation.shuffleTracking.enabled=false \
--conf spark.shuffle.service.port=7337
```

The ESS must already be deployed on every worker node; on Kubernetes this means a DaemonSet plus a Service, not a Spark configuration flag alone. Set `spark.shuffle.service.port` to match the ESS listening port.

### 5. Node decommissioning for graceful scale-down

```bash
--conf spark.decommission.enabled=true \
--conf spark.storage.decommission.enabled=true \
--conf spark.storage.decommission.shuffleBlocks.enabled=true \
--conf spark.storage.decommission.maxReplicationFailuresPerBlock=3
```

When an executor is removed (for example, `kubectl delete pod`), it finishes running tasks and migrates shuffle data to peer executors before terminating. This pairs well with spot nodes, where interruption is expected.

### 6. Bound the shuffle-tracking retention

```bash
--conf spark.dynamicAllocation.shuffleTracking.timeout=300s \
--conf spark.dynamicAllocation.cachedExecutorIdleTimeout=300s
```

Without these, shuffle-holding executors wait indefinitely and cached executors wait indefinitely; both can make a job look “stuck” at idle.

### 7. Inspect dynamic allocation behaviour

```bash
# Driver log: allocation decisions
kubectl logs <driver-pod> -n spark-jobs | grep -iE 'dynamic|executor.*alloc|remov|idle'

# Current executor Pods
kubectl get pods -n spark-jobs -l spark-role=executor

# Executor count over time
kubectl get pods -n spark-jobs -l spark-role=executor --watch
```

The driver log is the primary evidence: it records requests, grants, and removals. The Spark UI's Executors tab shows which executors are alive and whether they hold shuffle data.

### 8. Verify shuffle preservation is actually configured

```bash
# Check the effective Spark configuration from the driver log
kubectl logs <driver-pod> -n spark-jobs | grep -E 'dynamicAllocation|shuffle.service|shuffleTracking|decommission'
```

If `dynamicAllocation.enabled=true` but none of `shuffleTracking.enabled`, `shuffle.service.enabled`, `decommission.enabled`, or a ShuffleDataIO plugin is set, the job will fail at startup or on the first scale-down attempt.

### 9. Diagnose “idle executors will not terminate”

```bash
# Are the idle executors holding shuffle data?
kubectl logs <driver-pod> -n spark-jobs | grep -i 'shuffle'

# Effective shuffle-tracking timeout and cached idle timeout
kubectl logs <driver-pod> -n spark-jobs | grep -E 'shuffleTracking.timeout|cachedExecutorIdleTimeout'

# Is a shuffle plugin or external shuffle service active?
kubectl logs <driver-pod> -n spark-jobs | grep -E 'shuffle.sort.io.plugin|shuffle.service.enabled'
```

If `shuffleTracking.enabled=true` and `shuffleTracking.timeout` is unset (infinity), idle shuffle-holding executors are expected to persist until job completion. If a plugin such as `KubernetesLocalDiskShuffleDataIO` is active alongside tracking, tracking cannot observe external storage reads and keeps executors alive indefinitely.

### 10. Check dynamic allocation with persistent shuffle storage (FSx/EFS)

```bash
# Typical configuration that keeps executors alive
spark.dynamicAllocation.enabled=true
spark.dynamicAllocation.shuffleTracking.enabled=true
spark.shuffle.sort.io.plugin.class=org.apache.spark.shuffle.KubernetesLocalDiskShuffleDataIO
```

This combination is the known cause of idle executors that never terminate: the plugin persists shuffle data externally, but shuffle tracking is tracking local disk and cannot see when external shuffle data has been consumed. Align the preservation mechanism with the storage: if shuffle data lives on durable external storage, use the matching plugin and disable shuffle tracking.

### 11. Kueue and elastic SparkApplications

```yaml
metadata:
  annotations:
    kueue.x-k8s.io/elastic-job: "true"
```

For elastic Jobs with dynamic allocation, Kueue waits for `max(instances, minExecutors, initialExecutors)` executors to start before marking `PodsReady`. Without this annotation, Kueue's readiness logic may not match the dynamic allocation behaviour.

## Common failures & fixes

- **Job fails at startup: “Dynamic allocation requires an external shuffle service or shuffle tracking”**
  - Cause: `spark.dynamicAllocation.enabled=true` was set without any shuffle-preservation mechanism; on Kubernetes without ESS, `shuffleTracking.enabled` is the required fallback.
  - Fix: Set `spark.dynamicAllocation.shuffleTracking.enabled=true` (Kubernetes default) or deploy an external shuffle service and set `spark.shuffle.service.enabled=true`. Verify the effective configuration in the driver log.

- **Idle executors never terminate even after `executorIdleTimeout`**
  - Cause: The executors are holding shuffle data and `shuffleTracking.timeout` is at its default (infinity), or `cachedExecutorIdleTimeout` is unset (infinity).
  - Fix: Set a finite `spark.dynamicAllocation.shuffleTracking.timeout` and `spark.dynamicAllocation.cachedExecutorIdleTimeout`; accept that lowering them trades recomputation risk for faster scale-down.

- **Dynamic allocation with Celeborn: executors never scale down**
  - Cause: `spark.dynamicAllocation.shuffleTracking.enabled` is still `true`; with Celeborn, tracking prevents idle executors from being released.
  - Fix: Set `spark.dynamicAllocation.shuffleTracking.enabled=false` when Celeborn is enabled.

- **Dynamic allocation with persistent shuffle storage (FSx, EFS): executors never scale down**
  - Cause: Shuffle tracking is enabled alongside a persistent-storage ShuffleDataIO plugin; tracking only observes local disk and cannot tell when external shuffle data has been consumed.
  - Fix: Align the preservation mechanism with the storage: use the matching plugin and disable shuffle tracking, or remove the external storage plugin and rely on shuffle tracking.

- **Executors do not scale up despite a task backlog**
  - Cause: `maxExecutors` is already reached; `minExecutors`/`initialExecutors` consumed the available quota; the driver cannot create Pods (RBAC or quota); or the backlog is below `schedulerBacklogTimeout`.
  - Fix: Check the driver log for allocation errors and the effective `maxExecutors`; verify the driver ServiceAccount can create Pods and the namespace quota has room.

- **`minExecutors=0` causes starvation in a busy cluster**
  - Cause: The job releases all executors during an idle phase and cannot get them back when the cluster is saturated.
  - Fix: Set `minExecutors` to a floor that keeps the job alive (for example 2–5) and `initialExecutors` to a reasonable ramp-up starting point.

- **`maxExecutors` unset leads to unbounded Pod creation**
  - Cause: `maxExecutors` defaults to infinity.
  - Fix: Set a finite `maxExecutors` aligned with namespace quota and cluster capacity.

- **PVC multi-attach errors when dynamic allocation scales executors**
  - Cause: Dynamically provisioned PVCs with `ReadWriteOnce` and default binding can attach to multiple nodes as executors are replaced.
  - Fix: Use `WaitForFirstConsumer` volume binding and `Delete` reclaim policy; on Spark 3.4+, enable PVC reuse (`spark.kubernetes.driver.reusePersistentVolumeClaim=true`).

- **Custom shuffle manager is not recognized as an external shuffle service**
  - Cause: The allocator does not recognize the custom manager as a valid ESS and runs conservatively, refusing to scale down idle executors and leaving hundreds of Pods running.
  - Fix: Keep shuffle tracking enabled with a bounded timeout, or use a manager that Spark recognizes (Celeborn with the proper plugin class on Spark 3.5+, or a supported ESS).

- **`ShuffleFetchFailedException` after scale-down**
  - Cause: An executor was removed while downstream stages still needed its shuffle blocks — often because `shuffleTracking.timeout` was set too short, or shuffle preservation was not actually active.
  - Fix: Increase `shuffleTracking.timeout`, verify the preservation mechanism is enabled in the driver log, or move to an external shuffle service / ShuffleDataIO plugin with durable storage.

- **Driver cannot create executor Pods during scale-up: `Forbidden`**
  - Cause: The driver ServiceAccount lacks `create pods` permission.
  - Fix: Bind a Role covering Pods, Services, and ConfigMaps to the driver ServiceAccount; verify with `kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<sa>`.

- **Kueue marks the Job ready before initial executors start**
  - Cause: Kueue's `PodsReady` logic with dynamic allocation expects `max(instances, minExecutors, initialExecutors)` executors to start; if the annotation or configuration is missing, readiness may not match.
  - Fix: Annotate the SparkApplication with `kueue.x-k8s.io/elastic-job: "true"` and align `initialExecutors` with the expected starting fleet.

- **Dynamic allocation appears enabled but nothing scales**
  - Cause: The configuration was passed without the `spark.` prefix (for example `dynamicAllocation.enabled=true`), so Spark ignores it entirely.
  - Fix: Verify all properties start with `spark.` in the driver log's effective configuration.

## References

- [Alibaba Cloud: Configure Dynamic Resource Allocation for Spark jobs](https://help.aliyun.com/en/ack/ack-managed-and-ack-dedicated/use-cases/configure-dynamic-resource-allocation-for-spark-jobsobs#1) — request/remove policy, four preservation mechanisms, parameter reference, Celeborn configuration
- [AWS EMR Containers Best Practices: Dynamic Resource Allocation](https://aws.github.io/aws-emr-containers-best-practices/performance/docs/dra/#1) — shuffle tracking without ESS, idle timeout conditions, `shuffleTracking.timeout`, PVC reuse with DRA
- [Alibaba Cloud: Overview of Spark on ACK](https://help.aliyun.com/en/ack/ack-managed-and-ack-dedicated/use-cases/run-apache-spark-workloads-on-ack#2) — Celeborn configuration with `shuffleTracking.enabled=false`
- [Celeborn documentation: Spark Dynamic Resource Allocation support](https://github.com/apache/celeborn/blob/main/README.md#support-spark-dynamic-allocation) — plugin class requirement and disabling shuffle tracking
- [Spark Operator PR #2511: Add ShuffleTrackingEnabled to DynamicAllocation struct](https://github.com/kubeflow/spark-operator/pull/2511#1) — default `shuffleTracking.enabled=true` when dynamic allocation is enabled
- [Volcengine: EMR on EKS dynamic allocation with FSx Lustre troubleshooting](https://www.volcengine.com/article/988906#_3-是否存在emr专属配置覆盖动态分配？#1) — idle executors held by persistent shuffle storage and shuffle tracking
- [AWS re:Post: Troubleshoot Amazon EMR EKS Spark job configuration](https://repost.aws) — dynamic allocation with no ESS requires one of the remaining mechanisms; `shuffleTracking.timeout` example
- [Volcengine: Best practices for Spark dynamic allocation](https://docs.volcengine.com) — `minExecutors`, `initialExecutors`, `maxExecutors` sizing relationship
- [Kueue PR #18772: Wait for initial executors before PodsReady with dynamic allocation](https://github.com/kubernetes-sigs/kueue/pull/18772) — starting fleet computation for elastic SparkApplications
