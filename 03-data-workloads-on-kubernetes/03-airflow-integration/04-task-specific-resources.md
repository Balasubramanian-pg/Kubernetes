# Task-Specific Resources

> Phase 3 — Data workloads on Kubernetes › Airflow integration

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Task-specific resources** means giving **one Airflow task** its own CPU, memory, GPU, or ephemeral-storage requests and limits — instead of sizing every task from the same Airflow worker or deployment default.

It is **not one universal Airflow setting**. The mechanism depends on **how the task executes**:

- **KubernetesExecutor / CeleryKubernetesExecutor:** the task runs in a dedicated Airflow worker Pod. Resources are set through `executor_config={"pod_override": V1Pod(...)}` on the task, targeting the `base` container.
- **KubernetesPodOperator (KPO):** the task launches its own Pod. Resources are set through the operator's `container_resources=V1ResourceRequirements(...)`.
- **Plain CeleryExecutor:** tasks run inside long-lived Celery worker Pods. There is no task-level Kubernetes Pod to size; use separate queues and worker Deployments for isolation.

The key distinction: **`executor_config` sizes the Airflow worker Pod that runs the task; `container_resources` sizes the Pod that the KPO task launches.** When KubernetesExecutor and KPO are combined, these are **two separate Pods** and both settings may be needed.

Think of it this way:

- **Task needs more memory than the default worker:** set `pod_override` on a KubernetesExecutor task.
- **Task needs a different image, GPU, or runtime:** use KPO and set `container_resources`.
- **Task runs on Celery:** change the queue and worker Deployment; per-task Pod sizing does not apply.

For example:

```text
KubernetesExecutor task
  executor_config → pod_override → base container → requests/limits
        │
        ▼
  Airflow worker Pod (runs the task)

KubernetesPodOperator task
  container_resources → V1ResourceRequirements
        │
        ▼
  KPO Pod (runs the user container)
```

### How task-specific resources work

1. **KubernetesExecutor path:** The task is queued, the executor builds a worker Pod from the default `pod_template_file`, then merges the task's `pod_override` into that Pod spec. The `base` container at `spec.containers[0]` receives the resource requests and limits. If the task does not define resources, it uses the template/default Pod resources.
2. **KPO path:** The operator builds a Pod from its arguments and optional Pod templates. `container_resources` is applied to the KPO base container. The operator's field-specific arguments take precedence over `full_pod_spec`, `pod_template_file`, and `V1Pod` templates.
3. **Scheduling and runtime:** Kubernetes uses **requests** to decide whether a Pod can be placed. It uses **limits** to enforce the runtime ceiling. Memory over the limit is killed (`OOMKilled`); CPU over the limit is throttled, not killed.
4. **Namespace guardrails still apply:** `ResourceQuota` limits total namespace consumption, and `LimitRange` can set defaults or maximums. A task request that exceeds the namespace quota or platform max Pod size fails Pod creation or leaves the Pod `Pending`.
5. **CeleryKubernetesExecutor routing:** If the task's queue is the configured Kubernetes queue, it goes to KubernetesExecutor and `pod_override` applies. Otherwise it goes to Celery, and task-level Pod resources do not apply.

### Execution path comparison

| Execution path | Task-level field | What it sizes | When it applies |
|---|---|---|---|
| **KubernetesExecutor** | `executor_config={"pod_override": k8s.V1Pod(...)}` | Airflow worker Pod, `base` container | Task is routed to KubernetesExecutor |
| **CeleryKubernetesExecutor** | Same `pod_override`, with `queue="kubernetes"` | Airflow worker Pod for that task | Task queue selects KubernetesExecutor |
| **KubernetesPodOperator** | `container_resources=k8s.V1ResourceRequirements(...)` | The Pod launched by KPO | KPO task, regardless of executor |
| **Plain CeleryExecutor** | No per-task Pod resource field | Shared Celery worker Pod | Not available at task level |
| **LocalExecutor** | No per-task Pod isolation | Scheduler process | Not available |

### Requests vs limits

| Setting | What Kubernetes does | Common symptom |
|---|---|---|
| **`requests.cpu` / `requests.memory`** | Reserves capacity for scheduling | Too large → Pod `Pending`; too small → node pressure/eviction risk |
| **`limits.cpu`** | Caps CPU usage; excess is throttled | Too low → task runs slowly, CPU throttling |
| **`limits.memory`** | Caps memory; excess kills the container | Too low → `OOMKilled`, exit code 137 |
| **Requests = limits** | Pod gets Guaranteed QoS | Less eviction risk; billing may be based on limits on managed platforms |

For batch ETL tasks, a common pattern is **requests close to observed steady-state usage** and **limits slightly above the burst**. Setting memory limits too tight causes `OOMKilled`; setting CPU limits too tight causes throttling without a clear failure.

## Key points

- **Task-specific resources are not executor-independent.** KubernetesExecutor uses `pod_override`; KPO uses `container_resources`; plain CeleryExecutor has no per-task Pod resource setting.
- **`executor_config` is a task-level override, not a global default.** It applies only when the task is routed to an executor that understands it.
- **For KubernetesExecutor, `pod_override` must target the `base` container.** The first container at `spec.containers[0]` must be named `base`.
- **`pod_override` is merged into the Pod template, not always replacing it.** Volumes, init containers, volume mounts, environment variables, ports, and devices are extended; resources are set on the base container.
- **`pod_template_file` can be set per task as well.** A task can use a custom template and still layer `pod_override` on top.
- **If a task does not define resources, it inherits the default Pod template/resources.** It does not automatically get an isolated resource envelope.
- **KPO `container_resources` is the correct field for Kubernetes CPU/memory.** Do not use the operator's generic `resources` parameter for Kubernetes container resources.
- **KPO `container_resources` is templated.** It can be built from Airflow template context where supported.
- **KPO field-specific arguments take precedence.** `container_resources`, `cmds`, and other operator arguments override the same fields in `full_pod_spec` or `pod_template_file`.
- **KPO does not require KubernetesExecutor.** It works with any executor; KubernetesExecutor is not a prerequisite.
- **KubernetesExecutor plus KPO means two Pods.** `executor_config` sizes the worker Pod that launches KPO; `container_resources` sizes the KPO Pod itself.
- **With plain CeleryExecutor, tasks share worker Pods.** Use separate Celery queues and worker Deployments for coarse isolation; do not expect per-task Kubernetes resource limits.
- **With CeleryKubernetesExecutor, queue routing decides the path.** `queue="kubernetes"` selects KubernetesExecutor; other queues go to Celery.
- **Requests drive scheduling; limits drive runtime enforcement.** A Pod can be schedulable but still OOMKill later if its memory limit is too low.
- **A request larger than any node leaves the Pod `Pending`.** Check `FailedScheduling` events for `Insufficient cpu` or `Insufficient memory`.
- **Namespace quotas and LimitRanges still apply.** Task-level resources are not a way around namespace-level limits.
- **Platform max Pod size can reject large requests.** On managed Airflow platforms, a task requesting more than the platform maximum fails Pod creation.
- **Guaranteed QoS reduces eviction risk.** On some platforms, setting requests equal to limits automatically gives the Pod Guaranteed QoS.
- **Sidecars and init containers have their own resources.** `container_resources` normally sizes the base container; sidecar resources must be set in the Pod spec separately.
- **Resource settings are static at Pod creation.** Airflow does not dynamically resize a running task Pod based on usage.
- **Sizing should be based on observed usage.** Use task duration, memory peaks, shuffle/spill, and OOM history to set requests and limits rather than copying values.
- **`pool` and `max_active_tasks` are concurrency controls, not resource controls.** They limit how many tasks run; they do not cap CPU or memory per task.
- **`pod_override` is a `V1Pod` object in current Airflow docs.** Some Airflow versions/UI paths have shown JSON serialization errors with `V1Pod` in the DAG UI; if that happens, a dictionary matching the Pod schema can work, but `V1Pod` is the documented form.

## Commands / manifests

### 1. KubernetesExecutor: set resources per task with `pod_override`

```python
from kubernetes.client import models as k8s

heavy_executor_config = {
    "pod_override": k8s.V1Pod(
        spec=k8s.V1PodSpec(
            containers=[
                k8s.V1Container(
                    name="base",
                    resources=k8s.V1ResourceRequirements(
                        requests={"cpu": "2", "memory": "4Gi"},
                        limits={"cpu": "4", "memory": "8Gi"},
                    ),
                )
            ]
        )
    )
}

@task(executor_config=heavy_executor_config)
def transform():
    ...
```

The `base` container must be present at index 0. If the task does not specify `pod_override`, it uses the default worker Pod configuration.

### 2. KubernetesExecutor: light task with small resources

```python
light_executor_config = {
    "pod_override": k8s.V1Pod(
        spec=k8s.V1PodSpec(
            containers=[
                k8s.V1Container(
                    name="base",
                    resources=k8s.V1ResourceRequirements(
                        requests={"cpu": "100m", "memory": "256Mi"},
                        limits={"cpu": "500m", "memory": "512Mi"},
                    ),
                )
            ]
        )
    )
}

@task(executor_config=light_executor_config)
def extract():
    ...
```

This gives each task a different Pod size without changing the global Pod template.

### 3. KubernetesPodOperator: set resources with `container_resources`

```python
from airflow.providers.cncf.kubernetes.operators.pod import KubernetesPodOperator
from kubernetes.client import models as k8s

compute_resources = k8s.V1ResourceRequirements(
    requests={"cpu": "800m", "memory": "3Gi"},
    limits={"cpu": "800m", "memory": "3Gi"},
)

KubernetesPodOperator(
    task_id="run_spark_job",
    image="registry.example.com/spark:3.5.1",
    cmds=["python", "-m", "etl.main"],
    arguments=["--run-date", "{{ ds }}"],
    container_resources=compute_resources,
    get_logs=True,
)
```

`container_resources` is the KPO field for the launched Pod's container resources. Do not use `resources` for this.

### 4. KubernetesExecutor + KubernetesPodOperator: both layers

```python
# Outer Airflow worker Pod: sized by executor_config
worker_config = {
    "pod_override": k8s.V1Pod(
        spec=k8s.V1PodSpec(
            containers=[
                k8s.V1Container(
                    name="base",
                    resources=k8s.V1ResourceRequirements(
                        requests={"cpu": "250m", "memory": "512Mi"},
                        limits={"cpu": "500m", "memory": "1Gi"},
                    ),
                )
            ]
        )
    )
}

# Inner KPO Pod: sized by container_resources
kpo_resources = k8s.V1ResourceRequirements(
    requests={"cpu": "2", "memory": "8Gi"},
    limits={"cpu": "4", "memory": "16Gi"},
)

KubernetesPodOperator(
    task_id="run_custom_job",
    image="registry.example.com/etl:1.4.2",
    container_resources=kpo_resources,
    executor_config=worker_config,
    get_logs=True,
)
```

Here the worker Pod is small; the KPO Pod gets the heavy resource allocation. If only `executor_config` is set, the KPO Pod may still use defaults; if only `container_resources` is set, the worker Pod may be undersized.

### 5. Per-task Pod template

```python
executor_config_template = {
    "pod_template_file": "/opt/airflow/pod_templates/heavy-task.yaml",
    "pod_override": k8s.V1Pod(
        metadata=k8s.V1ObjectMeta(labels={"task-size": "heavy"})
    ),
}
```

`pod_template_file` replaces the default template for that task; `pod_override` is then layered on top. This is useful when a task needs a different service account, volume, or scheduling constraint in addition to resources.

### 6. CeleryKubernetesExecutor: route a task to KubernetesExecutor

```python
@task(queue="kubernetes", executor_config=heavy_executor_config)
def heavy_transform():
    ...
```

With CeleryKubernetesExecutor, tasks on the `kubernetes` queue go to KubernetesExecutor and `pod_override` applies. Tasks on other queues go to Celery, where per-task Pod resources do not apply.

### 7. Verify the effective resources

```bash
# KubernetesExecutor worker Pod
kubectl get pod <worker-pod> -n airflow \
  -o jsonpath='{.spec.containers[?(@.name=="base")].resources}{"\n"}'

# KPO Pod
kubectl get pod <kpo-pod> -n spark-jobs \
  -o jsonpath='{.spec.containers[0].resources}{"\n"}'

# Describe events for Pending or OOMKilled
kubectl describe pod <pod-name> -n <namespace> | grep -A10 Events
```

### 8. Check namespace quotas and limits

```bash
kubectl describe resourcequota -n airflow
kubectl describe limitrange -n airflow
```

If the task requests more than the namespace allows, Pod creation fails with a quota error even though the task-level config is valid.

### 9. Inspect the KPO Pod before running

```python
k = KubernetesPodOperator(
    task_id="dry_run_demo",
    image="debian",
    cmds=["bash", "-cx"],
    arguments=["echo", "10"],
    container_resources=compute_resources,
)
k.dry_run()
```

`dry_run()` prints the Pod manifest the operator would submit, which is the fastest way to confirm that `container_resources` is present and no `resources` conflict exists.

## Common failures & fixes

- **Task Pod stays `Pending`**
  - Cause: CPU or memory request exceeds every node's allocatable capacity, or the request exceeds a namespace quota/LimitRange maximum.
  - Fix: Read `kubectl describe pod` events for `Insufficient cpu`/`Insufficient memory` or `exceeded quota`. Lower the request only if it is genuinely oversized; otherwise add capacity.

- **Worker Pod is `OOMKilled` (exit code 137)**
  - Cause: The task exceeded the memory limit set in `pod_override` or the default Pod template.
  - Fix: Increase `resources.limits.memory` on the `base` container, or reduce task memory usage. Check events and `kubectl describe pod`.

- **CPU limit causes slow tasks but no failure**
  - Cause: CPU limit is too low; Kubernetes throttles the container.
  - Fix: Raise `resources.limits.cpu`, or raise requests if the task needs guaranteed CPU. CPU throttling does not produce an OOM kill.

- **KPO task ignores resource settings**
  - Cause: `resources` was used instead of `container_resources`, or `container_resources` is being overridden by a template.
  - Fix: Use `container_resources=k8s.V1ResourceRequirements(...)`. Check KPO argument precedence: field-specific arguments override templates.

- **KPO task and Airflow worker both need resources**
  - Cause: KubernetesExecutor + KPO creates two Pods; setting only one resource field leaves the other Pod at defaults.
  - Fix: Set `executor_config["pod_override"]` for the worker Pod and `container_resources` for the KPO Pod.

- **`executor_config` has no effect**
  - Cause: The task is running on Celery, not KubernetesExecutor; or the task is on a Celery queue under CeleryKubernetesExecutor.
  - Fix: Route the task to KubernetesExecutor (`queue="kubernetes"` under CeleryKubernetesExecutor) or use KPO with `container_resources` if the task needs its own Pod.

- **`pod_override` fails because the Pod has no `base` container**
  - Cause: The override or template does not include a first container named `base`.
  - Fix: Include `k8s.V1Container(name="base", ...)` at `spec.containers[0]`. Airflow assumes the Airflow worker container is first and named `base`.

- **KPO Pod creation fails with a resource error**
  - Cause: `container_resources` requests exceed the namespace `LimitRange` maximum or `ResourceQuota`.
  - Fix: Check `kubectl describe limitrange` and `kubectl describe resourcequota`. Align task resources with namespace limits or raise the quota.

- **Setting `resources` and `container_resources` together causes errors**
  - Cause: `resources` is the generic BaseOperator resource parameter, not the Kubernetes container resource spec; combining both can produce unexpected errors.
  - Fix: Use only `container_resources` for Kubernetes CPU/memory in KPO.

- **Pod is created but sidecar has no resources**
  - Cause: `container_resources` sizes the base container; sidecar resources were not set separately.
  - Fix: Set sidecar `resources` in `full_pod_spec` or the Pod template. Do not assume `container_resources` applies to every container.

- **DAG UI fails with `Object of type V1Pod is not JSON serializable`**
  - Cause: Some Airflow versions/UI paths cannot serialize the `V1Pod` object in `executor_config` for the web UI.
  - Fix: Use a dictionary matching the Kubernetes Pod schema for `pod_override`, or upgrade to a version where the UI serialization handles `V1Pod`. The documented form is still `V1Pod`.

- **Task requests are accepted but Pod is evicted later**
  - Cause: Requests were set below actual usage; the node experiences memory pressure and evicts the Pod.
  - Fix: Raise requests closer to observed usage, or set requests equal to limits for Guaranteed QoS where appropriate.

## References

- [Apache Airflow: KubernetesExecutor — `pod_override` and per-task overrides](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/kubernetes_executor.html)
- [Apache Airflow: KubernetesPodOperator — task-level resource configuration](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/operators.html)
- [Apache Airflow: KubernetesPodOperator API — `container_resources`](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/_api/airflow/providers/cncf/kubernetes/operators/pod/index.html)
- [Apache Airflow: CeleryKubernetesExecutor — queue-based executor selection](https://airflow.apache.org/docs/apache-airflow/2.5.3/_api/airflow/executors/celery_kubernetes_executor/)
- [Astronomer: Configure tasks to run with the Kubernetes executor](https://www.astronomer.io/docs/astro/kubernetes-executor)
- [Astronomer: Configure task-level Pod resources for KubernetesPodOperator](https://www.astronomer.io/docs/astro/kpo-task-level-resources)
- [Astronomer: Run KubernetesPodOperator — `executor_config` vs `container_resources`](https://www.astronomer.io/docs/astro-private-cloud/v-1-x/kube-pod-operator)
