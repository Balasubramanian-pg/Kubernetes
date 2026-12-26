# KubernetesPodOperator

> Phase 3 — Data Workloads on Kubernetes › Airflow integration

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**`KubernetesPodOperator` (KPO)** is an Airflow operator that runs a **Docker image in a dedicated Kubernetes Pod** as a single task — launched from DAG code via the Kubernetes API, independent of which executor Airflow uses.

It is **not an executor**. KPO works with **LocalExecutor, CeleryExecutor, KubernetesExecutor, or CeleryKubernetesExecutor**; you do not need KubernetesExecutor to use it. KPO is for running **arbitrary containers** — Scala, Go, custom Python environments, GPU workloads — while the executor decides *where Airflow tasks run*, KPO decides *what a specific task runs*.

Think of it this way:

- **KPO:** "Run this image with this command, in this namespace, with these resources."
- **KubernetesExecutor:** "Run **every** Airflow task in a Pod."
- **Sidecar / init container:** Additional containers inside the **KPO Pod itself**, declared through the operator.

For example, a PySpark ETL job that needs Spark 3.5 and a custom JAR can run as a KPO task without changing the Airflow worker image:

```text
Airflow scheduler (any executor)
   │  KubernetesPodOperator task
   │
   ├── create Pod: spark:3.5.1 + custom JAR + /opt/jobs/etl.py
   │       │
   │       ▼
   │   runs task → reports → Pod terminates (or is retained)
   │
   └── downstream Airflow task (Python) runs on the executor as usual
```

### How KubernetesPodOperator works

1. The operator builds a **Pod spec** from its arguments and optional templates (`pod_template_file`, `full_pod_spec`, `pod_template_dict`).
2. It uses the Kubernetes Python client to **create the Pod** via the Kubernetes API. Users can specify a kubeconfig with `config_file`; otherwise it defaults to `~/.kube/config`.
3. While the Pod is `Pending`, the operator reads **Pod events** and writes them to the task log (scheduling, image pull, container start, `FailedScheduling`) — best-effort, polling every `startup_check_interval_seconds` in synchronous mode.
4. In **synchronous mode**, the operator waits for the Pod to reach a terminal phase and reports the task result. In **deferrable mode** (`deferrable=True`), it hands off to a trigger and frees the worker slot; a triggerer watches the Pod and resumes the task.
5. **XCom:** with `do_xcom_push=True`, the operator reads `/airflow/xcom/return.json` from the Pod (or the sidecar) and pushes it as the task's XCom value.
6. **Cleanup:** `is_delete_operator_pod` controls whether the Pod is deleted after it reaches a terminal state (default `True`). `ttl_seconds_after_finished` provides a delay-based alternative.

### KPO vs KubernetesExecutor

| Dimension | KubernetesPodOperator | KubernetesExecutor |
|---|---|---|
| **What it is** | An **operator** | An **executor** |
| **Scope** | One specific task | **Every** task in the Airflow instance |
| **Executor dependency** | Works with any executor | Is itself the executor |
| **Container image** | Any image you choose | Airflow worker image (by default) |
| **Resource isolation** | Per-task Pod | Per-task Pod |
| **Typical reason to choose** | Control the task's runtime environment (language, dependencies, GPU, custom network) | Control resource allocation for all tasks |
| **Nested Pod risk** | With KubernetesExecutor, KPO creates a **second Pod** inside the worker Pod | — |

It is common — and valid — to use **both** in the same Airflow environment: KubernetesExecutor for isolation of all tasks, KPO for the handful that need a different image or runtime.

### Argument precedence

When KPO arguments and templates overlap, the order of precedence is:

```text
KPO field-specific arguments (cmds, secrets, affinity, …)
        >
full_pod_spec
        >
pod_template_file
        >
pod_template_dict
        >
V1Pod
```

Field-specific arguments win. If you set `cmds` on the operator **and** in a `pod_template_file`, the operator's `cmds` is used. This matters when debugging "my template is ignored" — check for a field-specific argument overriding it.

### Key configuration surfaces

| Surface | What it controls |
|---|---|
| `image` | Container image to run |
| `cmds` / `arguments` | Entrypoint override and arguments（templated） |
| `namespace` | Namespace for the Pod; defaults to the current namespace, then `default` |
| `name` | Pod name; defaults to `task_id` plus a random suffix |
| `resources` | `k8s.V1ResourceRequirements` for the **base** container |
| `volumes` / `volume_mounts` | ConfigMaps, PVCs, `emptyDir` |
| `secrets` | Airflow `Secret` convenience class — env vars or mounted files |
| `env_vars` / `env_from` | Environment variables, including from ConfigMaps/Secrets |
| `pod_template_file` | YAML template for the Pod spec |
| `full_pod_spec` | Complete `V1Pod` object; overrides template files |
| `deferrable` | Run asynchronously via triggerer |
| `get_logs` | Stream container logs into the Airflow task log |
| `is_delete_operator_pod` | Delete the Pod on terminal state（default `True`） |
| `skip_on_exit_code` | Treat a specific exit code as **skipped**, not failed |
| `log_events_on_startup` / `log_events_on_failure` | Pod event logging during Pending / after failure |

### Secrets, ConfigMaps, and volumes

The recommended way to add Kubernetes-native objects is to import the Kubernetes model API and pass `V1…` objects:

```python
from kubernetes.client import models as k8s
```

The Airflow `Secret` class remains as a convenience for secret env vars or volume-mounted files. `cmds` is templated, so DAG context such as `{{ ds }}` can be passed as an argument.

### Managed-Kubernetes operator variants

Airflow provides specialized subclasses for managed clusters: **`GKEStartPodOperator`** and **`EksPodOperator`**. They simplify Kubernetes authorization and cluster-specific configuration. Note that some features (for example `log_events_on_startup` opt-out) apply to these variants only in synchronous mode; in deferrable mode their own triggers may not receive the parameter yet.

## Key points

- **KPO is an operator, not an executor.** It works with any executor; KubernetesExecutor is not required.
- **One task = one Pod.** The Pod runs the image and command you specify, then terminates or is retained based on `is_delete_operator_pod`.
- **KPO gives per-task control over the runtime environment.** Use it for custom Python dependencies, non-Python languages, GPU workloads, or special network/permission requirements.
- **KubernetesExecutor and KPO can coexist.** KPO is for specific tasks; the executor decides how all tasks are executed.
- **Using KPO with KubernetesExecutor creates a nested Pod.** The worker Pod creates another Pod for the KPO task; this is sometimes intentional but should be a deliberate choice.
- **Argument precedence is field-specific arguments → `full_pod_spec` → `pod_template_file` → `pod_template_dict` → `V1Pod`**.
- **`pod_template_file` is the recommended way to supply a complex Pod spec.** It avoids huge inline Python objects and is reusable across tasks.
- **`dry_run()` prints the Pod manifest that would be created.** Use it to verify the merged result of operator arguments and templates without launching.
- **Pod events are logged to the task log while Pending.** This makes `FailedScheduling`, image pull failures, and container start issues visible in Airflow logs.
- **`log_events_on_startup=False` can reduce API server load** in namespaces with high Pod churn; the event watch is disabled for the startup phase.
- **`deferrable=True` frees the worker slot.** The triggerer watches the Pod and resumes the task when it completes; this is the KPO equivalent of a deferrable operator.
- **`get_logs=True` streams container logs into the Airflow task log.** Without it, only the Pod status is visible from Airflow.
- **The Pod must be able to report XCom.** `do_xcom_push=True` reads `/airflow/xcom/return.json`; the container or a sidecar must write that file for the value to be captured.
- **`skip_on_exit_code` turns a specific exit code into `skipped` rather than `failed`.** Useful when a job returns a documented "nothing to do" code.
- **Pod names default to `task_id` plus a random suffix.** If you set `name` explicitly, ensure it is unique and within the 63-character Kubernetes limit.
- **Namespace resolution:** `namespace` argument → current namespace (if running in Kubernetes) → `default`.
- **The operator uses `~/.kube/config` by default** unless `config_file` or in-cluster configuration is provided.
- **The Airflow service account needs RBAC to create, get, list, watch, and delete Pods** in the target namespace, plus `pods/log` if `get_logs=True`.
- **Prefer a namespaced Role over a ClusterRole** when KPO only creates Pods in a fixed namespace.
- **A missing ConfigMap or Secret causes Pod creation to fail.** The Pod spec is validated by the API server; a referenced Secret that does not exist prevents the Pod from being created.
- **`ttl_seconds_after_finished` is an alternative to immediate deletion.** It gives a window to inspect logs and events before the Pod is removed.
- **Failed KPO Pods are retained when `is_delete_operator_pod=False`.** Plan cleanup; otherwise failed Pods accumulate.
- **`full_pod_spec` overrides template files but not field-specific arguments.** Check precedence before combining them.
- **The base container is the one whose resources you configure via `resources`.** Sidecars and init containers are added through `full_pod_spec` or `pod_template_file`.
- **KPO can run on a remote cluster** (for example, an EKS cluster from Airflow running elsewhere); this requires a kubeconfig or connection with credentials and network access.
- **The operator is language-agnostic.** Airflow becomes a job orchestrator regardless of the language inside the Pod.

## Commands / manifests

### 1. Minimal KubernetesPodOperator task

```python
from airflow.providers.cncf.kubernetes.operators.pod import KubernetesPodOperator

run_etl = KubernetesPodOperator(
    task_id="run_etl",
    name="etl-daily-2025-01-01",
    namespace="spark-jobs",
    image="registry.example.com/spark:3.5.1",
    cmds=["python", "-m", "etl.main"],
    arguments=["--run-date", "{{ ds }}"],
    get_logs=True,
    is_delete_operator_pod=True,
)
```

`{{ ds }}` is a templated DAG context variable; `cmds` and `arguments` are templated.

### 2. Pod template file

```yaml
# pod_template.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kpo-worker
  labels:
    app: etl
spec:
  restartPolicy: Never
  serviceAccountName: kpo-runner
  nodeSelector:
    workload: spark
  containers:
    - name: base
      image: registry.example.com/spark:3.5.1
      resources:
        requests:
          cpu: "500m"
          memory: "2Gi"
        limits:
          cpu: "2"
          memory: "4Gi"
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: etl-data
```

```python
KubernetesPodOperator(
    task_id="run_spark",
    pod_template_file="/opt/airflow/pod_templates/pod_template.yaml",
    cmds=["python", "-m", "etl.main"],
    arguments=["--run-date", "{{ ds }}"],
)
```

Field-specific arguments such as `cmds` override the template; the template supplies scheduling and volume fields the operator arguments do not express.

### 3. Resources and sidecar via `full_pod_spec`

```python
from kubernetes.client import models as k8s

full_pod_spec = k8s.V1Pod(
    metadata=k8s.V1ObjectMeta(labels={"app": "etl"}),
    spec=k8s.V1PodSpec(
        restart_policy="Never",
        containers=[
            k8s.V1Container(
                name="base",
                image="registry.example.com/etl:1.4.2",
                resources=k8s.V1ResourceRequirements(
                    requests={"cpu": "500m", "memory": "1Gi"},
                    limits={"cpu": "2", "memory": "4Gi"},
                ),
                volume_mounts=[k8s.V1VolumeMount(name="shared", mount_path="/shared")],
            ),
            k8s.V1Container(
                name="sidecar",
                image="busybox:1.36",
                command=["sh", "-c", "sleep 3600"],
                volume_mounts=[k8s.V1VolumeMount(name="shared", mount_path="/shared")],
            ),
        ],
        volumes=[k8s.V1Volume(name="shared", empty_dir=k8s.V1EmptyDirVolumeSource())],
    ),
)

KubernetesPodOperator(
    task_id="run_with_sidecar",
    full_pod_spec=full_pod_spec,
    get_logs=True,
)
```

`full_pod_spec` gives complete control but bypasses `pod_template_file`; do not set both unless you understand the precedence.

### 4. ConfigMap and Secret volume

```python
import kubernetes.client.models as k8s

volume = k8s.V1Volume(
    name="config-vol",
    config_map=k8s.V1ConfigMapVolumeSource(name="etl-config"),
)

volume_mount = k8s.V1VolumeMount(
    name="config-vol",
    mount_path="/etc/etl",
    read_only=True,
)

KubernetesPodOperator(
    task_id="run_with_config",
    image="registry.example.com/etl:1.4.2",
    volumes=[volume],
    volume_mounts=[volume_mount],
    get_logs=True,
)
```

A common mistake is defining the volume as a PVC when the source is actually a ConfigMap; the API server rejects the Pod and, in some provider versions, the error is not surfaced at normal log level.

### 5. Airflow `Secret` convenience class

```python
from airflow.providers.cncf.kubernetes.secret import Secret

secret_env = Secret(
    deploy_type="env",
    deploy_target="DB_PASSWORD",
    secret="etl-secrets",
    key="db-password",
)

secret_file = Secret(
    deploy_type="volume",
    deploy_target="/etc/etl/credentials.json",
    secret="etl-secrets",
    key="credentials.json",
)

KubernetesPodOperator(
    task_id="run_with_secrets",
    image="registry.example.com/etl:1.4.2",
    secrets=[secret_env, secret_file],
    get_logs=True,
)
```

The `Secret` class generates the appropriate env or volume wiring; the underlying Secret must exist before the Pod is created.

### 6. Deferrable mode

```python
KubernetesPodOperator(
    task_id="run_async",
    image="registry.example.com/etl:1.4.2",
    cmds=["python", "-m", "etl.main"],
    arguments=["--run-date", "{{ ds }}"],
    deferrable=True,
    get_logs=True,
)
```

In deferrable mode, the operator defers to a trigger and frees the worker slot; a triggerer must be running for the task to resume.

### 7. XCom push from the Pod

```python
KubernetesPodOperator(
    task_id="run_and_push_xcom",
    image="registry.example.com/etl:1.4.2",
    cmds=["sh", "-c", "echo '{\"rows\": 100}' > /airflow/xcom/return.json"],
    do_xcom_push=True,
    get_logs=True,
)
```

With `do_xcom_push=True`, KPO reads `/airflow/xcom/return.json` and pushes its content as the task's XCom value.

### 8. Debug with `dry_run()`

```python
k = KubernetesPodOperator(
    task_id="dry_run_demo",
    name="hello-dry-run",
    image="debian",
    cmds=["bash", "-cx"],
    arguments=["echo", "10"],
    do_xcom_push=True,
)
k.dry_run()
```

`dry_run()` prints the Kubernetes manifest the operator would submit, without creating the Pod. This is the fastest way to check the merged spec and catch invalid volume or resource definitions.

### 9. RBAC for the Airflow service account

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: kpo-pod-launcher
  namespace: spark-jobs
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["create", "get", "list", "watch", "delete"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["events"]
    verbs: ["list", "watch"]
```

Bind this Role to the Airflow worker or scheduler ServiceAccount (depending on the executor) in the namespace where KPO creates Pods. Prefer a namespaced Role over a ClusterRole when KPO is restricted to fixed namespaces.

### 10. Verify permissions before running

```bash
kubectl auth can-i create pods \
  --as=system:serviceaccount:airflow:airflow-worker \
  -n spark-jobs

kubectl auth can-i get pods/log \
  --as=system:serviceaccount:airflow:airflow-worker \
  -n spark-jobs

kubectl auth can-i list events \
  --as=system:serviceaccount:airflow:airflow-worker \
  -n spark-jobs
```

A `no` on `create pods` explains “no Pod created”; a `no` on `get pods/log` explains missing container logs with `get_logs=True`.

### 11. Find KPO Pods

```bash
# KPO Pods usually carry labels from the task or template
kubectl get pods -n spark-jobs -l app=etl

# Describe a KPO Pod
kubectl describe pod -n spark-jobs <pod-name>

# Read base container logs directly
kubectl logs -n spark-jobs <pod-name> -c base

# Events sorted by time
kubectl get events -n spark-jobs --sort-by='.metadata.creationTimestamp' | tail -30
```

### 12. TTL cleanup

```python
KubernetesPodOperator(
    task_id="run_etl",
    image="registry.example.com/etl:1.4.2",
    ttl_seconds_after_finished=3600,  # delete 1 hour after finishing
)
```

`ttl_seconds_after_finished` provides a delayed cleanup window; `is_delete_operator_pod=False` keeps the Pod indefinitely for inspection.

## Common failures & fixes

- **Task succeeds but no Pod is created**
  - Cause: In older Airflow versions, a Pod name longer than the 63-character Kubernetes limit can cause the operator to mark the task successful without creating a Pod. Missing RBAC or a failed `pod_template_file` read can also be silent in some versions.
  - Fix: Shorten the DAG/task ID or set an explicit short `name`. Verify RBAC with `kubectl auth can-i create pods`. Confirm the `pod_template_file` path exists and is readable. Enable DEBUG logging for `airflow.providers.cncf.kubernetes` to see API errors.

- **Pod is not created; task log shows nothing useful**
  - Cause: Kubernetes API rejected the Pod spec (invalid volume source, missing ConfigMap/Secret, invalid resource quantity) and the error is not surfaced at default log level.
  - Fix: Use `dry_run()` to inspect the manifest. Check `kubectl get events` in the namespace. Enable provider DEBUG logging to see the API response.

- **`FailedScheduling` in the task log**
  - Cause: Insufficient CPU/memory, node selector or affinity mismatch, untolerated taint, or unbound PVC.
  - Fix: Read the event text logged by KPO during Pending. Adjust `resources`, node selectors, tolerations, or PVC.

- **`ImagePullBackOff`**
  - Cause: Wrong image tag, private registry without `imagePullSecrets`, or architecture mismatch.
  - Fix: Add `image_pull_secrets` or `image_pull_policy` to the operator or template. Verify the image exists and is pullable from the cluster.

- **ConfigMap or Secret volume mount fails**
  - Cause: The volume is defined as a PVC when the source is a ConfigMap, or the referenced object does not exist. The API server rejects Pod creation.
  - Fix: Use `k8s.V1ConfigMapVolumeSource` for ConfigMaps and `k8s.V1SecretVolumeSource` for Secrets. Confirm the object exists in the same namespace as the Pod.

- **Pod is `OOMKilled`**
  - Cause: The base container exceeded its memory limit; `resources` were not set or were set too low.
  - Fix: Set `resources` on the KPO operator or in the template. The Pod limit is the task's real memory ceiling, unlike a Celery worker where tasks share memory.

- **Container logs are missing despite `get_logs=True`**
  - Cause: The Airflow service account lacks `pods/log` permission; the Kubernetes client's log request is rejected and the task still appears successful.
  - Fix: Grant `get` on `pods/log` to the ServiceAccount used by the executor component running KPO.

- **Task stays in `running` even though the Pod has completed**
  - Cause: The operator cannot watch the Pod — RBAC missing `watch`/`list`, API server connectivity issue, or the Pod was deleted before the operator observed completion.
  - Fix: Check RBAC for `pods` (`get`, `list`, `watch`) and the operator's logs. Look for API connectivity errors.

- **Task fails with exit code but the container log is not shown**
  - Cause: `get_logs` is `False`, or the log was fetched after Pod deletion.
  - Fix: Set `get_logs=True` and `is_delete_operator_pod=False` or `ttl_seconds_after_finished` to keep the Pod long enough to read logs.

- **XCom value is `None` despite `do_xcom_push=True`**
  - Cause: The container did not write `/airflow/xcom/return.json`, or a sidecar wrote it but the operator read too early.
  - Fix: Ensure the container or sidecar writes the file before exiting. In deferrable mode, verify the provider version handles `multiple_outputs` correctly; there were fixes for this in newer provider releases.

- **`pod_template_file` appears to be ignored**
  - Cause: A field-specific argument (`cmds`, `secrets`, `affinity`, etc.) takes precedence over the template.
  - Fix: Remove the conflicting operator argument or move the setting into the template. Use `dry_run()` to confirm the merged spec.

- **KPO Pod cannot reach a remote cluster**
  - Cause: Missing or incorrect `config_file`/kubeconfig, or the Airflow environment cannot reach the remote API server.
  - Fix: Provide a valid kubeconfig through `config_file` or an Airflow Kubernetes connection. Check network connectivity from the worker to the remote API server.

- **GKE/EKS KPO Pod is silently blocked**
  - Cause: GKE admission controllers, Pod security policies, or workload identity configuration reject the Pod spec without a clear Airflow error.
  - Fix: Check `kubectl get events` in the namespace. Use the specialized `GKEStartPodOperator` or `EksPodOperator` for managed clusters to simplify authorization.

- **ServiceAccount permission `403` on Pod creation**
  - Cause: The Airflow worker/scheduler ServiceAccount lacks `create pods` in the KPO namespace; or a ClusterRole binding was lost.
  - Fix: Bind a Role with `create`, `get`, `list`, `watch`, `delete` on `pods` to the correct ServiceAccount in the target namespace.

- **Tasks accumulate because `is_delete_operator_pod=False`**
  - Cause: Failed or completed KPO Pods are retained indefinitely.
  - Fix: Use `ttl_seconds_after_finished` for a cleanup window, or periodically clean up completed Pods. Retain Pods only when debugging.

## References

- [Apache Airflow documentation: KubernetesPodOperator](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/operators.html) — operator overview, how it works, `dry_run()`, Pod event logging, argument precedence
- [Apache Airflow documentation: KubernetesPodOperator (staged)](https://airflow.staged.apache.org/docs/apache-airflow-providers-cncf-kubernetes/10.12.4/operators.html) — namespace resolution, pod naming, ConfigMap/Secret/Volume usage, `Secret` class
- [Astronomer: Use the KubernetesPodOperator](https://www.astronomer.io/docs/learn/2.x/kubepod-operator) — KPO vs KubernetesExecutor, executor compatibility, remote cluster usage
- [Astronomer: KPO vs Kubernetes executor comparison](https://www.astronomer.io/docs/airflow/kubepod-operator) — environment control vs resource optimization, coexistence in one environment
- [Volcengine: GKE Airflow KubernetesExecutor cannot start KubernetesPodOperator](https://www.volcengine.com/article/3355793) — RBAC verification, Pod name length limit, template path validity, DEBUG logging
- [Volcengine: KPO ConfigMap volume mount failure](https://www.volcengine.com/article/4639289) — PVC vs ConfigMap volume source mistake, silent Pod creation failure
- [Airflow provider changelog: KubernetesPodOperator fixes](https://airflow.staged.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/changelog.html) — `reattach_on_restart` → `durable`, transient registry error handling
- [Airflow PR #67226: multiple_outputs on deferrable KubernetesPodOperator](https://github.com/apache/airflow/pull/67226) — XCom behavior in deferrable mode
