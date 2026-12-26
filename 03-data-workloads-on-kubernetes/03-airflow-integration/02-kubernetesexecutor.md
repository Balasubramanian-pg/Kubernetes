# KubernetesExecutor

> Phase 3 — Data workloads on Kubernetes › Airflow integration

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**KubernetesExecutor** is Airflow’s execution backend that runs **each Task Instance in its own Kubernetes Pod**. The Pod is created when the task is queued, runs the Airflow task process, reports the result, and terminates.

It is **not** a long-running worker pool. It is also **not** the same thing as `KubernetesPodOperator`. KubernetesExecutor is an **executor** — it decides how *every* task in the Airflow instance is executed. `KubernetesPodOperator` is an **operator** — it runs one user-specified Pod as one task, and can be used with CeleryExecutor or any other executor.

KubernetesExecutor runs as a **process inside the Airflow scheduler**. The scheduler does not have to run on Kubernetes, but it must have access to a Kubernetes cluster and permission to create and monitor Pods. It requires a **non-SQLite database**.

Think of it this way:

- **Scheduler:** Decides which Task Instances are runnable.
- **KubernetesExecutor:** A process inside the scheduler that turns a runnable Task Instance into a worker Pod.
- **Worker Pod:** A one-shot Pod that executes one task and exits.
- **Pod template:** The blueprint for every worker Pod — image, resources, volumes, service account, scheduling constraints.
- **`pod_override`:** Per-task overrides layered on top of the template.

For example, a DAG with three independent tasks produces three worker Pods, each with its own resources and lifecycle:

```text
Airflow Scheduler
   │  KubernetesExecutor process
   │
   ├── create worker Pod ──► runs extract   ──► reports ──► terminates
   ├── create worker Pod ──► runs transform ──► reports ──► terminates
   └── create worker Pod ──► runs load      ──► reports ──► terminates
```

### How KubernetesExecutor works

1. The scheduler evaluates dependencies and moves a Task Instance to `queued`.
2. The KubernetesExecutor process in the scheduler builds a worker Pod from the **Pod template**, adds the task command and identity, and calls the Kubernetes API to create it.
3. The worker Pod starts, runs the Airflow task process, and writes task logs.
4. When the task finishes, the worker reports success or failure to the metadata store or API server, then terminates.
5. A Kubernetes **watcher thread** observes Pod events. If a worker Pod dies before reporting, the executor discovers the failed Pod and reports the task as failed.
6. The executor also handles cleanup. By default, worker Pods are deleted after completion; failed worker Pods can be retained for investigation.
7. If the **scheduler** restarts, it recovers watcher state using a stored Kubernetes `resourceVersion`. Tasks already running in worker Pods continue independently; a scheduler crash does not normally fail or rerun them.

### Worker Pod lifecycle

```text
Task queued
    │
    ▼
Worker Pod created  (Pending → Running)
    │
    ├── task succeeds ──► reports success ──► Pod terminates
    ├── task fails    ──► reports failure ──► Pod terminates, may be retained
    └── Pod dies      ──► watcher detects   ──► task marked failed
```

The worker Pod is **single-use**. It is not reused for another task. That is the source of both its isolation advantage and its startup-overhead cost.

### KubernetesExecutor vs CeleryExecutor vs KubernetesPodOperator

| Dimension | KubernetesExecutor | CeleryExecutor | KubernetesPodOperator |
|---|---|---|---|
| **What it is** | An executor backend | An executor backend | An operator |
| **Execution unit** | One Pod per Task Instance | Long-running worker Pods, multiple tasks per Pod | One Pod specified by the task |
| **Scope** | Every task in the Airflow instance | Every task routed to Celery | Only tasks that use the operator |
| **Requires Redis / broker** | No | Yes | No |
| **Requires Kubernetes API access** | Yes — from the scheduler | No, not for task execution | Yes — from the component running the operator |
| **Task startup latency** | Higher — Pod must be created and started | Lower — workers are already running | Higher — Pod must be created |
| **Resource isolation** | Per-task Pod and per-task requests/limits | Tasks share worker Pods | Per-task Pod |
| **Task images** | Airflow worker image by default; can override per task | Worker image | Arbitrary container image |
| **Can run any Airflow operator?** | Yes | Yes | The operator runs a container entrypoint; not the same as running arbitrary Airflow operators |
| **Best for** | Burstable workloads, heterogeneous resource needs, long-running tasks, strong isolation | Steady task volume, low latency, simpler operational model | Running a specific containerized job from any executor |
| **Main cost** | Pod startup overhead and API pressure | Always-on workers; noisy-neighbour risk inside a worker | Additional Pod layer; image/command must be packaged correctly |

A common point of confusion: **using KubernetesPodOperator with KubernetesExecutor does not make them the same thing**. With KubernetesExecutor, the task already runs in a worker Pod; if the task is a KubernetesPodOperator, that worker Pod then creates **another** Pod. That nested pattern can be valid, but it is often unnecessary. Choose KubernetesExecutor when you want *all* tasks to be Pods; choose KubernetesPodOperator when you want *specific* tasks to run custom containers under any executor.

### Worker Pod configuration surfaces

| Surface | What it controls | Where it is set |
|---|---|---|
| **`pod_template_file`** | Base Pod spec for every worker: image, resources, volumes, service account, node selector, tolerations, affinity, sidecars | `[kubernetes_executor] pod_template_file` in `airflow.cfg` |
| **`worker_container_repository` / `worker_container_tag`** | Worker image, if not using a full template | `[kubernetes_executor]` |
| **`executor_config` / `pod_override`** | Per-task overrides: resources, volumes, env, sidecars, labels | On the task |
| **`pod_template_file` per task** | A different template for one task | `executor_config={"pod_template_file": "..."}` |
| **RBAC** | Permission for the scheduler to create, watch, and delete worker Pods | Role/RoleBinding bound to the scheduler’s ServiceAccount |

### Pod template requirements

Airflow has two strict requirements for a `pod_template_file`:

- The Pod must have a container named **`base`** at **`spec.containers[0]`**, and its `image` must be specified.
- The Pod’s **`metadata.name`** must be present and must not be blank. Airflow overwrites it dynamically at launch to guarantee uniqueness.

Airflow assumes the Airflow worker container is the first container and is named `base`. Sidecar containers are allowed **after** it. Airflow may override the base container image — for example through `pod_override` — but the `base` container must exist in the template.

## Key points

- **One Task Instance equals one worker Pod.** KubernetesExecutor does not run multiple tasks in a long-lived worker.
- **KubernetesExecutor runs inside the scheduler.** It is not a separate Deployment or worker pool.
- **The scheduler does not have to be on Kubernetes**, but it must be able to reach the Kubernetes API and create Pods.
- **KubernetesExecutor requires a non-SQLite database.** SQLite is not supported for this executor.
- **No Redis or Celery broker is required.** The Kubernetes API replaces the broker as the task-dispatch mechanism.
- **Worker Pods are single-use.** They are created when a task is queued and terminate when the task finishes.
- **Task startup latency is higher than Celery.** A Pod must be scheduled, started, and initialized before the task begins.
- **Per-task isolation is the main advantage.** Each task gets its own Pod, its own resources, and its own failure domain.
- **Kubernetes-native monitoring applies.** Worker Pods are ordinary Pods; `kubectl`, events, and cluster monitoring work on them.
- **The Pod template must include everything the worker needs.** That includes the Airflow image, database/API configuration, Fernet key, DAG source, logs destination, and any connections the task requires.
- **Custom Airflow configuration must be passed explicitly to worker Pods.** A custom `airflow.cfg`, SQL connection, DAG folder, or logging config that exists in the scheduler is not automatically present in the worker.
- **The `base` container must be first and named `base`.** A template that renames it or puts a sidecar first will fail.
- **`metadata.name` must be present in the template**, even though Airflow always overrides it.
- **The worker Pod itself normally uses `LocalExecutor`.** The scheduler uses `KubernetesExecutor`; the worker container runs the task locally inside the Pod.
- **`pod_override` is per-task and uses a `V1Pod` object.** It is the Airflow 2+ replacement for the old dictionary-style `executor_config`.
- **Some `pod_override` fields are extended, not replaced.** Volumes, init containers, volume mounts, environment variables, ports, and devices are extended; other fields can be overwritten.
- **A sidecar can be added with `pod_override`**, but the first container must still be an empty container named `base`.
- **Worker Pods are deleted by default after completion.** `delete_worker_pods` defaults to `True`.
- **Failed worker Pods are retained by default for investigation.** `delete_worker_pods_on_failure` defaults to `False`.
- **A failed task is not the same as a failed worker Pod.** A task can fail normally and its Pod may still be deleted; the retention setting is aimed at worker-level failures.
- **The executor uses a Kubernetes watcher to detect crashed workers.** If a Pod dies before reporting, the watcher marks the task failed.
- **Scheduler restart recovery uses `resourceVersion`.** Running tasks are not automatically failed just because the scheduler restarted.
- **`pod_launch_failure_retries` can transparently requeue a Pod that failed before task code started.** This covers node drain, autoscaler scale-down, node boot races, and transient image pull failures. The default is 1 in newer provider versions.
- **A requeue before task start does not consume a task-level retry**, because the task code never ran.
- **Do not set `pod_launch_failure_retries=-1` with a permanently broken Pod.** Failed Pods can accumulate if `delete_worker_pods_on_failure=False`.
- **KubernetesExecutor can be combined with CeleryExecutor.** Multiple executors concurrently is supported; tasks can be routed to one or the other.
- **KubernetesPodOperator is independent of KubernetesExecutor.** KPO can be used with CeleryExecutor; KubernetesExecutor can run tasks that are not KPO.
- **Using KPO with KubernetesExecutor creates a worker Pod that creates another Pod.** This double layer is sometimes intentional but should be a deliberate choice.
- **DAG files must be available inside the worker Pod.** Common options are baking DAGs into the image, mounting a PVC, or using `git-sync`.
- **Logs are lost when worker Pods are deleted unless logging persistence or remote logging is enabled.** This is the KubernetesExecutor equivalent of ephemeral executor logs.
- **`delete_worker_pods_on_failure=False` helps investigation**, but it also means failed Pods accumulate if a bad image or bad template keeps failing.
- **`airflow kubernetes cleanup-pods` exists for cleanup.** It removes Pods in terminal or stale states; newer provider versions delay cleanup of recently completed Pods to avoid races.

## Commands / manifests

### 1. Configure KubernetesExecutor

`airflow.cfg`:

```ini
[core]
executor = KubernetesExecutor

[kubernetes_executor]
pod_template_file = /opt/airflow/pod_template.yaml
namespace = airflow
delete_worker_pods = True
delete_worker_pods_on_failure = False
```

Environment-variable equivalents:

```bash
AIRFLOW__CORE__EXECUTOR=KubernetesExecutor
AIRFLOW__KUBERNETES_EXECUTOR__POD_TEMPLATE_FILE=/opt/airflow/pod_template.yaml
AIRFLOW__KUBERNETES_EXECUTOR__NAMESPACE=airflow
```

### 2. Minimal worker Pod template

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: placeholder-name          # required, dynamically overwritten
spec:
  restartPolicy: Never
  serviceAccountName: airflow-worker
  containers:
    - name: base                  # must be spec.containers[0]
      image: registry.example.com/airflow:3.0.0
      env:
        - name: AIRFLOW__CORE__EXECUTOR
          value: LocalExecutor    # the worker runs the task locally
        - name: AIRFLOW__DATABASE__SQL_ALCHEMY_CONN
          valueFrom:
            secretKeyRef:
              name: airflow-metadata
              key: connection
        - name: AIRFLOW__CORE__FERNET_KEY
          valueFrom:
            secretKeyRef:
              name: airflow-fernet-key
              key: fernet-key
      volumeMounts:
        - name: logs
          mountPath: /opt/airflow/logs
        - name: dags
          mountPath: /opt/airflow/dags
          readOnly: true
  volumes:
    - name: logs
      emptyDir: {}
    - name: dags
      persistentVolumeClaim:
        claimName: airflow-dags
```

The `logs` volume is an `emptyDir` here, so logs disappear with the Pod unless remote logging is enabled. Use a shared PVC or object-storage logging in production.

### 3. Per-task override with `pod_override`

```python
from kubernetes.client import models as k8s

executor_config = {
    "pod_override": k8s.V1Pod(
        spec=k8s.V1PodSpec(
            containers=[
                k8s.V1Container(
                    name="base",
                    resources=k8s.V1ResourceRequirements(
                        requests={"cpu": "500m", "memory": "1Gi"},
                        limits={"cpu": "2", "memory": "4Gi"},
                    ),
                    volume_mounts=[
                        k8s.V1VolumeMount(
                            name="scratch",
                            mount_path="/scratch",
                        )
                    ],
                )
            ],
            volumes=[
                k8s.V1Volume(
                    name="scratch",
                    empty_dir=k8s.V1EmptyDirVolumeSource(),
                )
            ],
        )
    )
}

@task(executor_config=executor_config)
def transform():
    ...
```

The first container in the override must still be named `base`. Volumes and volume mounts are extended rather than replaced.

### 4. Add a sidecar with `pod_override`

```python
executor_config = {
    "pod_override": k8s.V1Pod(
        spec=k8s.V1PodSpec(
            containers=[
                k8s.V1Container(
                    name="base",
                    volume_mounts=[
                        k8s.V1VolumeMount(
                            name="shared",
                            mount_path="/shared",
                        )
                    ],
                ),
                k8s.V1Container(
                    name="sidecar",
                    image="busybox:1.36",
                    command=["sh", "-c"],
                    args=["echo ready > /shared/ready && sleep 3600"],
                    volume_mounts=[
                        k8s.V1VolumeMount(
                            name="shared",
                            mount_path="/shared",
                        )
                    ],
                ),
            ],
            volumes=[
                k8s.V1Volume(
                    name="shared",
                    empty_dir=k8s.V1EmptyDirVolumeSource(),
                )
            ],
        )
    )
}
```

### 5. RBAC for the scheduler’s ServiceAccount

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: airflow-pod-launcher
  namespace: airflow
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["create", "get", "list", "watch", "patch", "delete"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["pods/exec"]
    verbs: ["create", "get"]
  - apiGroups: [""]
    resources: ["events"]
    verbs: ["list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: airflow-pod-launcher-binding
  namespace: airflow
subjects:
  - kind: ServiceAccount
    name: airflow-scheduler
    namespace: airflow
roleRef:
  kind: Role
  name: airflow-pod-launcher
  apiGroup: rbac.authorization.k8s.io
```

`pods/exec` is needed only if an operator uses exec-based functionality. Events access is for diagnostics.

### 6. Find worker Pods

```bash
# All KubernetesExecutor worker Pods in the namespace
kubectl get pods -n airflow -l kubernetes_executor=True

# Worker Pods for one DAG and task
kubectl get pods -n airflow \
  -l dag_id=etl_daily,task_id=extract

# Include node and phase
kubectl get pods -n airflow \
  -l dag_id=etl_daily,task_id=extract \
  -o wide
```

Worker Pods carry labels such as `dag_id`, `task_id`, `try_number`, `airflow-worker`, and `kubernetes_executor=True`. Exact labels vary by Airflow version.

### 7. Read worker Pod logs

```bash
kubectl logs -n airflow <worker-pod-name> -c base
kubectl logs -n airflow <worker-pod-name> -c base --follow
kubectl logs -n airflow <worker-pod-name> -c base --previous
```

`--previous` is for a container that restarted. If the Pod has already been deleted, the log is gone unless remote logging or a shared log volume is configured.

### 8. Diagnose a worker Pod

```bash
kubectl describe pod -n airflow <worker-pod-name>
```

Look at `Events` for:

- `FailedScheduling` — insufficient CPU/memory, node selector mismatch, untolerated taint, unbound PVC.
- `ImagePullBackOff` — wrong image, private registry without pull secret.
- `Forbidden` — scheduler ServiceAccount lacks RBAC.
- `OOMKilled` — task exceeded Pod memory limit.
- `Evicted` — node pressure or ephemeral-storage exhaustion.

### 9. Generate the Pod YAML Airflow would create

```bash
airflow kubernetes generate-dag-yaml etl_daily 2025-01-01 -o /tmp/pods
```

This is useful for inspecting the effective Pod spec without launching it. It shows the merged result of template and overrides.

### 10. Clean up old worker Pods

```bash
airflow kubernetes cleanup-pods --namespace airflow
```

Newer provider versions support `--min-completed-minutes`; the default is 1 minute, so recently completed Pods are not deleted immediately.

### 11. Verify scheduler RBAC

```bash
kubectl auth can-i create pods \
  --as=system:serviceaccount:airflow:airflow-scheduler \
  -n airflow

kubectl auth can-i list pods \
  --as=system:serviceaccount:airflow:airflow-scheduler \
  -n airflow
```

Both should return `yes`. If `create pods` is `no`, KubernetesExecutor cannot launch workers.

## Common failures & fixes

- **Tasks stay in `queued` and no worker Pod is created**
  - Cause: Scheduler cannot create Pods — missing RBAC, wrong namespace, invalid `pod_template_file`, or scheduler not using `KubernetesExecutor`.
  - Fix: Check scheduler logs for `kubernetes_executor` and `pod_creation` errors. Verify `kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<scheduler-sa>`.

- **Worker Pod is created but stays `Pending`**
  - Cause: Insufficient CPU/memory, node selector or affinity mismatch, untolerated taint, unbound PVC, or namespace quota exhausted.
  - Fix: `kubectl describe pod` and read `FailedScheduling` events. Fix the request, selector, toleration, PVC, or quota.

- **Worker Pod is `Pending` with `ImagePullBackOff`**
  - Cause: Image name/tag wrong, private registry without `imagePullSecrets`, or image built for a different architecture.
  - Fix: Verify the image exists and is pullable from the node. Add `imagePullSecrets` to the Pod template or `pod_override`.

- **`Forbidden` when creating worker Pods**
  - Cause: The scheduler ServiceAccount lacks `create pods` or `delete pods` permission.
  - Fix: Bind the RBAC Role to the scheduler’s ServiceAccount in the worker namespace.

- **Worker Pod starts but task never runs**
  - Cause: The Pod template is invalid — no `base` container at index 0, blank image, blank `metadata.name`, or the worker container cannot load Airflow configuration.
  - Fix: Run `airflow kubernetes generate-dag-yaml` to inspect the effective Pod. Confirm `base` is first and named correctly, and that the template includes DB/API, Fernet, and DAG configuration.

- **Worker Pod completes, but Airflow still shows the task as running or queued**
  - Cause: The worker could not report the result — metadata/API connectivity failure, missing credentials, or scheduler reconciliation has not caught up.
  - Fix: Read worker Pod logs for reporting errors. Confirm the worker can reach the metadata store or API server. Check scheduler logs for watcher and reconciliation errors.

- **Worker Pod is `OOMKilled`**
  - Cause: Task memory exceeds the Pod memory limit. With KubernetesExecutor, the Pod limit is the task’s real memory ceiling.
  - Fix: Raise `resources.limits.memory` in the template or `pod_override`, or reduce task memory usage.

- **Task logs are missing after the task finishes**
  - Cause: Worker Pod was deleted and logs were only on the Pod’s local filesystem.
  - Fix: Enable remote logging or mount a shared log PVC on both the webserver and worker Pods. Do not rely on `emptyDir` logs in production.

- **`delete_worker_pods_on_failure=False` causes many failed Pods to accumulate**
  - Cause: Failed worker Pods are retained for debugging by default.
  - Fix: Clean them up with `airflow kubernetes cleanup-pods` or a TTL mechanism. Change the setting only if you no longer need failed Pod logs.

- **A transient node drain or image pull failure fails the task immediately**
  - Cause: Older provider versions fail the task on the first Pod launch failure.
  - Fix: Use a provider version that supports `pod_launch_failure_retries`; the default requeues once when the task process never started.

- **A broken image causes an infinite requeue loop**
  - Cause: `pod_launch_failure_retries=-1` requeues forever, and failed Pods are retained.
  - Fix: Do not use unlimited retries. Fix the image or template, and clean up accumulated Pods.

- **Worker Pod cannot find DAG files**
  - Cause: DAGs are not in the worker image and no PVC or `git-sync` is mounted.
  - Fix: Bake DAGs into the image, mount a shared DAG PVC, or add a `git-sync` init container. Confirm the DAG path in the worker matches the scheduler’s.

- **`KubernetesExecutor requires a non-sqlite database`**
  - Cause: Airflow is configured with SQLite.
  - Fix: Use PostgreSQL or MySQL. KubernetesExecutor is not supported with SQLite.

- **`KubernetesPodOperator` and `KubernetesExecutor` are conflated**
  - Cause: Both involve Kubernetes Pods, but one is an operator and the other is an executor.
  - Fix: Use KubernetesExecutor if you want *every* task to run in a Pod. Use KubernetesPodOperator if you want *one specific task* to run a custom container. With KubernetesExecutor, KPO creates a second, nested Pod.

## References

- [Apache Airflow documentation: KubernetesExecutor](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/kubernetes_executor.html) — per-task Pods, scheduler-side execution, template requirements, `pod_override`, Celery comparison, fault tolerance
- [Apache Airflow documentation: Kubernetes RBAC permissions](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/kubernetes_rbac.html) — scheduler permissions for Pod creation and monitoring
- [Apache Airflow documentation: KubernetesExecutor configuration reference](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/configurations-ref.html) — `delete_worker_pods`, `delete_worker_pods_on_failure`, `pod_launch_failure_retries`, `pod_template_file`, namespace
- [Apache Airflow documentation: Customizing Workers](https://airflow.apache.org/docs/apache-airflow/stable/administration-and-deployment/customizing-workers.html) — `pod_template_file` for KubernetesExecutor and CeleryKubernetesExecutor
- [Apache Airflow documentation: KubernetesPodOperator](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/operators.html) — operator-based Pod execution, independent of the executor
- [Apache Airflow documentation: Command Line Interface reference](https://airflow.apache.org/docs/apache-airflow/stable/cli-and-env-variables-ref.html) — `airflow kubernetes generate-dag-yaml`
- [Apache Airflow documentation: Managing DAGs and logs with KubernetesExecutor](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/kubernetes_executor.html#managing-dags-and-logs) — persistent volumes, git-sync, remote logging, ephemeral log loss
