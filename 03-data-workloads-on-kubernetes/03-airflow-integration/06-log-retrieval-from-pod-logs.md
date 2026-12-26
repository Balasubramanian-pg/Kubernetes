# Log Retrieval from Pod Logs

> Phase 3 — Data workloads on Kubernetes › Airflow integration

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Log retrieval from Pod logs** is how Airflow gets a **Pod-launched task's stdout/stderr** into the Airflow UI, the task log, and (optionally) durable storage — before the Pod disappears.

It is not one mechanism. The path depends on **which execution path produced the Pod**:

- **KubernetesPodOperator (KPO):** the operator reads the Pod's container logs through the Kubernetes API (`pods/log`) and writes them into the task log while the Pod runs. `get_logs=True` enables this.
- **KubernetesExecutor:** the worker Pod writes task logs to the **Airflow task log handler** (local filesystem or remote store). Whether those logs are also visible via `kubectl logs` or from the Pod itself depends on **where the handler writes** and whether direct Pod log retrieval is enabled.

Both paths depend on **RBAC permission to `get` the `pods/log` subresource**. A missing permission is often **silently denied** — the task succeeds, but the log is empty.

Think of it this way:

- **KPO + `get_logs=True`:** the operator streams the **base container's** stdout/stderr from the Pod into the Airflow task log.
- **KPO + `container_logs`:** selects which containers' logs are published (`True` = all containers).
- **KubernetesExecutor:** the worker's log handler decides where logs go; `GET_LOGS_FROM_WORKER_CONTAINERS` lets the webserver pull logs **directly from the worker Pod** instead of a shared filesystem.
- **Remote logging:** the durable answer. Logs go to S3/GCS/Azure Blob and survive Pod deletion.

For example:

```text
KPO task
  get_logs=True → operator calls pods/log → streams base container stdout → task log

KubernetesExecutor task
  worker Pod → log handler → local PVC (default) or remote store (S3/GCS)
  webserver → reads from the same store, OR pulls from Pod if GET_LOGS_FROM_WORKER_CONTAINERS=True
```

### How log retrieval works

**KPO path (synchronous mode):**

1. The operator creates the Pod and, while it is `Pending`, logs Pod **events** to the task log (scheduling, image pull, container start).
2. When the base container starts, the operator calls the Kubernetes API `pods/log` endpoint and **streams the container's stdout/stderr** into the Airflow task log.
3. `get_logs=True` targets the **base container** by default; `container_logs` can select a specific container, a list, or `True` for **all containers**.
4. If the Pod is deleted before the log stream is fully read, the log is truncated at the point the connection ended — it is **streaming**, not backfill.

**KubernetesExecutor path:**

1. The worker Pod runs the task and writes logs through Airflow's **task log handler**.
2. By default, the handler writes to the **local filesystem** (commonly a shared PVC mounted at `/opt/airflow/logs`). The webserver reads from the same location.
3. Alternatively, `AIRFLOW__KUBERNETES__GET_LOGS_FROM_WORKER_CONTAINERS=True` lets the webserver **pull logs directly from the worker Pod** via `pods/log`, without a shared volume.
4. **Worker Pod logs are lost when the Pod is deleted** unless remote logging or another durable sink is configured. A successful task's worker Pod is deleted with its log; a failed task's Pod may be retained via `delete_worker_pods_on_failure=False` so `kubectl logs` still works.

### KPO log retrieval vs KubernetesExecutor log retrieval

| Aspect | KubernetesPodOperator | KubernetesExecutor |
|---|---|---|
| **Who retrieves logs** | The **operator** (in the worker/scheduler process) | The **webserver** (from filesystem or Pod) |
| **Primary config** | `get_logs=True` | `GET_LOGS_FROM_WORKER_CONTAINERS=True` + log handler |
| **Log source** | Base container stdout/stderr via `pods/log` | Task log handler (filesystem or remote) or Pod via `pods/log` |
| **Container selection** | `container_logs`（base / list / `True` = all） | `kubernetes_get_logs_all_containers` |
| **Default target** | Base container only | Task log file (local PVC) |
| **Permission needed** | `get` on `pods/log` | `get` on `pods/log`（direct pull）or shared volume access |
| **Pod deleted?** | Log must be streamed before deletion | Log must be written to durable store before deletion |
| **Failure mode** | Empty log, task still `success` | Empty log window in UI; 404 after Pod deletion |

### RBAC: the permission that fails silently

Both paths require permission on the **`pods/log` subresource**. A Role that grants `pods` but not `pods/log` is a common and confusing misconfiguration: the task runs, the Pod succeeds, and the Airflow log contains only scheduling metadata.

The minimal namespace-scoped pod-launch Role commonly needs:

```yaml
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
```

`pods/exec` is for **XCom extraction** (sidecar), not log retrieval; `events` is for diagnostics. Log retrieval specifically needs `pods/log` `get`.

On managed platforms (for example Cloud Composer), the same `pods/log` requirement applies through the platform's service account; a `403 Forbidden` on `pods/log` is the signature.

### The durability problem: Pod logs are ephemeral

Kubernetes does **not** retain a deleted Pod's logs. `kubectl logs` on a removed Pod returns nothing. For batch tasks, the sequence is:

1. Task finishes.
2. Worker/KPO Pod is deleted (by default for successful tasks).
3. The log that lived in the Pod is gone.

This is why **remote logging** is the production answer for both KPO and KubernetesExecutor: the task log handler writes each log line to **S3, GCS, Azure Blob, or a log platform** as the task runs, so the log outlives the Pod and the Airflow UI reads from the durable store.

### Failure modes by symptom

| Symptom | Likely path | Likely cause |
|---|---|---|
| Airflow log shows only “scheduling succeeded”, no business output | KPO | Missing `pods/log` `get` permission; `get_logs=False`; wrong container name |
| Airflow log window empty for a completed task | KubernetesExecutor | Local logs on a deleted worker Pod; remote logging not configured |
| `403 Forbidden` in logs, task still `success` | KPO / deferrable | Service account cannot `get` `pods/log` |
| Log truncated at some point | KPO | Streaming connection ended before Pod finished; short-lived Pod deleted too fast |
| Logs missing only for **failed** tasks | KubernetesExecutor | Worker Pod retained but webserver cannot reach it; direct-pull config missing |
| `404 NOT FOUND` fetching log | KubernetesExecutor | Pod already deleted before webserver requested its log |

## Key points

- **KPO and KubernetesExecutor retrieve logs differently.** KPO streams from the Pod via `pods/log`; KubernetesExecutor writes through the log handler and the webserver reads from storage or pulls from the Pod.
- **`get_logs=True` is the KPO switch.** Without it, only Pod events and status are visible, not container stdout.
- **`get_logs=True` defaults to the base container.** Use `container_logs` to target a specific container or `True` for all containers.
- **`container_logs` as a plain string is a substring match.** A name that merely **contains** `base`（such as `base-metrics`）can trigger unintended side effects; prefer an explicit list or `True`.
- **`get_logs` is streaming, not backfill.** If the Pod exits or is deleted before the stream finishes, the log is truncated at that point.
- **Short-lived Pods are the classic truncation case.** A task that exits in under a second can be deleted before the log request connects; `terminationGracePeriodSeconds` and `remove_pod_on_success=False` give the stream time to finish.
- **Missing `pods/log` permission is often silent.** The task can be marked `success` while the log is empty — check RBAC before debugging the application.
- **The minimal RBAC grant is `get` on `pods/log`.** It is separate from `pods` `create/delete` and from `pods/exec` (XCom).
- **KubernetesExecutor does not write logs to container stdout by default.** Logs go to the task log handler; `kubectl logs` may show nothing unless stdout is also configured.
- **`GET_LOGS_FROM_WORKER_CONTAINERS=True` enables direct Pod log retrieval** for KubernetesExecutor, removing the shared-volume requirement.
- **A shared log PVC must be mounted by both the webserver and worker Pods.** A PVC mounted only on workers leaves the webserver with nothing to read.
- **Pod deletion removes the Pod's logs.** Remote logging is the only durable option for finished tasks; `delete_worker_pods_on_failure=False` is a debugging aid, not a retention strategy.
- **Remote logging writes from inside the task**, so it does not depend on the Pod living long enough to be tailed by a cluster log collector.
- **`PYTHONUNBUFFERED=1` avoids buffered logs.** Without it, Python may buffer output so nothing reaches stdout or the log handler until the process exits, producing an empty-looking log.
- **Init container logs are a separate selection.** `init_container_logs` exists on KPO but was silently ignored in deferrable mode in some provider versions; verify the provider version if init logs matter.
- **Deferrable mode changes the retrieval timing.** The triggerer, not the operator process, handles the Pod; `get_logs=True` + `deferrable=True` has had permission and timing regressions on some platforms.
- **KubernetesExecutor streams only the last ~100 lines while running** in some versions; the full log appears once the task completes. Do not treat a partial live log as the whole log.
- **Failed Pods can be retained for `kubectl logs`**, but that only helps while the Pod exists; it does not populate the Airflow UI.
- **The webserver's identity needs `pods/log` access for direct pull**, not just the worker's. On KubernetesExecutor the webserver is the component fetching the log.

## Commands / manifests

### 1. KPO: enable base container log retrieval

```python
from airflow.providers.cncf.kubernetes.operators.pod import KubernetesPodOperator

KubernetesPodOperator(
    task_id="run_etl",
    image="registry.example.com/etl:1.4.2",
    cmds=["python", "-m", "etl.main"],
    get_logs=True,
    container_logs="base",          # default; base container only
    is_delete_operator_pod=True,
)
```

Without `get_logs=True`, the Airflow task log contains only operator messages and Pod events.

### 2. KPO: publish logs from all containers

```python
KubernetesPodOperator(
    task_id="run_with_sidecar",
    image="registry.example.com/etl:1.4.2",
    get_logs=True,
    container_logs=True,            # all containers
)
```

`container_logs=True` publishes the logs of **all** containers, including sidecars and init containers, to the task log.

### 3. KPO: short-lived task with a grace period

```python
KubernetesPodOperator(
    task_id="fast_task",
    image="registry.example.com/etl:1.4.2",
    cmds=["sh", "-c", "echo done"],
    get_logs=True,
    termination_grace_period_seconds=30,   # give the log stream time to finish
    remove_pod_on_success=False,           # temporarily keep the Pod for verification
)
```

A grace period prevents the Pod from disappearing before the log stream connects. Disable `remove_pod_on_success` only while diagnosing.

### 4. KubernetesExecutor: enable direct worker Pod log retrieval

```bash
AIRFLOW__KUBERNETES__GET_LOGS_FROM_WORKER_CONTAINERS=True
AIRFLOW__LOGGING__WORKER_LOG_SERVER_PORT=8793
```

This lets the webserver pull logs directly from worker Pods through `pods/log`, without a shared PVC. The webserver's ServiceAccount needs `get` on `pods/log`.

### 5. KubernetesExecutor: ensure logs reach stdout and the task log

```bash
AIRFLOW__LOGGING__LOGGING_LEVEL=INFO
AIRFLOW__LOGGING__FAB_LOGGING_LEVEL=INFO
PYTHONUNBUFFERED=1
```

`PYTHONUNBUFFERED=1` prevents Python from buffering output until exit, which otherwise makes logs appear empty while the task runs.

### 6. Remote logging to S3

```ini
[logging]
remote_logging = True
remote_log_conn_id = aws_default
remote_base_log_folder = s3://your-airflow-log-bucket/logs/
encrypt_s3_logs = False
```

The Airflow component must have `s3:PutObject` and `s3:GetObject` on the bucket. With remote logging, the log is written **from inside the task**, so it survives Pod deletion and does not depend on the Pod being tailed.

### 7. Remote logging via environment variables

```bash
AIRFLOW__LOGGING__REMOTE_LOGGING=True
AIRFLOW__LOGGING__REMOTE_BASE_LOG_FOLDER=s3://your-bucket/airflow/logs
AIRFLOW__LOGGING__REMOTE_LOG_CONN_ID=aws_default
```

### 8. Minimal RBAC for log retrieval

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: airflow-log-reader
  namespace: airflow
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get"]
```

Bind this to the **component that retrieves the log**: the worker/scheduler for KPO, the webserver for KubernetesExecutor direct pull.

### 9. Verify RBAC before debugging the application

```bash
# KPO path: can the worker read Pod logs?
kubectl auth can-i get pods/log \
  --as=system:serviceaccount:airflow:airflow-worker \
  -n spark-jobs

# KubernetesExecutor direct pull: can the webserver read Pod logs?
kubectl auth can-i get pods/log \
  --as=system:serviceaccount:airflow:airflow-webserver \
  -n airflow
```

A `no` explains an empty log with a successful task.

### 10. Compare Airflow log with `kubectl logs`

```bash
# Direct Pod log (while the Pod still exists)
kubectl logs <pod-name> -n <namespace> -c base

# Airflow task log from the CLI
airflow tasks logs <dag_id> <task_id> <logical_date>
```

If `kubectl logs` shows output but Airflow does not, the problem is in the retrieval path (RBAC, `get_logs`, container selection). If both are empty, the problem is in the application's output.

### 11. Check the worker Pod's log handler configuration

```bash
kubectl exec <worker-pod> -n airflow -- env | grep -E 'AIRFLOW__LOGGING|GET_LOGS_FROM_WORKER'
```

Confirm whether remote logging is enabled and whether `GET_LOGS_FROM_WORKER_CONTAINERS` is set in the environment the worker actually sees.

### 12. Retrieve logs from a recently deleted Pod's node (non-durable)

```bash
# Find the node the Pod ran on
kubectl describe pod <old-pod> | grep Node:

# Debug the node and read the container log file directly
kubectl debug node/<node-name> -it --image=busybox --target=node
cat /var/log/pods/<namespace>_<pod-name>_<uid>/<container-name>/*.log
```

This only works while the node has not rotated or cleaned the file; it is a last-resort debugging step, not a retention strategy.

## Common failures & fixes

- **Airflow log shows only scheduling metadata, no business output (KPO)**
  - Cause: `get_logs` is `False`, or the Airflow service account lacks `get` on `pods/log`, which is often **silently denied**.
  - Fix: Set `get_logs=True`. Grant `get` on `pods/log` to the ServiceAccount used by the component running KPO. Verify with `kubectl auth can-i get pods/log`.

- **KPO log is truncated partway through**
  - Cause: The log stream is **live**, not backfilled; the Pod exited or was deleted before the stream finished. Short-lived tasks are the common case.
  - Fix: Add `termination_grace_period_seconds` to keep the Pod alive briefly. Temporarily set `remove_pod_on_success=False` to verify. Do not rely on KPO streaming for logs that must be complete.

- **KPO log misses a sidecar or init container**
  - Cause: `container_logs` defaults to the **base** container only.
  - Fix: Set `container_logs=True` for all containers, or pass an explicit list. Note that a plain string is a substring match and can match unintended names.

- **KPO task succeeds, but log contains only events and a “log not found” line**
  - Cause: The container name configured in the operator does not match the Pod's container, or the Pod was deleted before retrieval.
  - Fix: Confirm the container name with `kubectl get pod -o jsonpath='{.spec.containers[*].name}'`. Use `container_logs` matching the actual name.

- **`403 Forbidden` on `pods/log` in deferrable mode**
  - Cause: The **triggerer** performs the log retrieval in deferrable mode and does not have `pods/log` permission; or the provider version's deferrable path does not pass the permission context correctly.
  - Fix: Grant `pods/log` `get` to the triggerer's ServiceAccount. Test with `deferrable=False` to isolate whether the issue is mode-specific.

- **KubernetesExecutor: Airflow UI log window is empty for a completed task**
  - Cause: Logs were written to the worker Pod's local filesystem and the Pod was deleted. Without remote logging or direct Pod pull, the UI has nothing to read.
  - Fix: Enable remote logging (`REMOTE_LOGGING=True` + object storage), or set `GET_LOGS_FROM_WORKER_CONTAINERS=True` and grant the webserver `pods/log` access.

- **KubernetesExecutor: `kubectl logs` shows nothing even while the task runs**
  - Cause: Airflow's default log handler writes to files, not to container stdout/stderr; `kubectl logs` only sees stdout.
  - Fix: Add a `StreamHandler` to the task logging config alongside the file handler (dual-write), or use a sidecar that tails the log directory.

- **`404 NOT FOUND` when fetching a worker Pod log**
  - Cause: The Pod was deleted before the webserver requested its log; direct pull requires the Pod to still exist.
  - Fix: Use remote logging for durable logs. If direct pull is required, reduce the gap between task completion and Pod deletion, or retain Pods longer.

- **KubernetesExecutor: only the last ~100 lines appear while the task is running**
  - Cause: Some versions stream only a tail of the worker log while the task is in `running` state; the full log appears on completion.
  - Fix: Wait for task completion to view the full log, or use remote logging that writes continuously.

- **Python task produces no log until exit**
  - Cause: Python output buffering; nothing is flushed to stdout or the handler until the process ends.
  - Fix: Set `PYTHONUNBUFFERED=1` in the worker Pod environment.

- **Logs appear in `kubectl logs` but not in the Airflow UI**
  - Cause: The application wrote to stdout, but the retrieval path (KPO `get_logs`, KubernetesExecutor handler, or RBAC) is not configured to read stdout.
  - Fix: For KPO, set `get_logs=True`. For KubernetesExecutor, enable direct Pod log retrieval or configure the handler to write to a location the webserver reads.

- **Init container logs are missing**
  - Cause: `init_container_logs` was set but ignored in deferrable mode in some provider versions; init containers are not included in default base-container retrieval.
  - Fix: Verify the provider version supports init container log streaming in the mode you use. In synchronous mode, check `init_container_logs` is set; in deferrable mode, test explicitly.

- **Managed platform (Cloud Composer): `get_logs=True` works locally but returns `Forbidden` in production**
  - Cause: The platform's service account lacks the IAM/Kubernetes permission for `pods/log` in the user-workloads namespace; the error is `cannot get resource "pods/log"`.
  - Fix: Grant the platform service account `container.pods.getLogs` (Cloud IAM) or the equivalent Kubernetes RBAC `get` on `pods/log`.

## References

- [Apache Airflow: KubernetesPodOperator API — `get_logs` and `container_logs`](https://airflow.staged.apache.org/docs/apache-airflow-providers-cncf-kubernetes/10.5.0/_api/airflow/providers/cncf/kubernetes/operators/pod/index.html) — base container default, all-containers option
- [Apache Airflow: Kubernetes RBAC permissions](https://github.com/apache/airflow/blob/619a787ac81e8b7c8a9102fc78e3f0b00625d04e/providers/cncf/kubernetes/docs/kubernetes_rbac.rst) — `pods/log` `get`, `pods/exec` for XCom, component-to-ServiceAccount mapping
- [Volcengine: KubernetesPodOperator `get_logs=True` not capturing stdout](https://www.volcengine.com/article/4509968) — silent RBAC denial, short-lived Pod timing, container name mismatch
- [Volcengine: Kubernetes-deployed Airflow cannot view task logs](https://www.volcengine.com/article/3519753) — `GET_LOGS_FROM_WORKER_CONTAINERS`, `WORKER_LOG_SERVER_PORT`, `PYTHONUNBUFFERED`
- [Volcengine: KubernetesExecutor logs in UI and `kubectl logs`](https://www.volcengine.com/article/3197578) — logs written to files not stdout by default, dual-write StreamHandler, sidecar tail
- [Astronomer: Configure logging for Remote Execution Agents](https://astronomer.mintlify.site/docs/astro/remote-execution/remote-execution-logging-overview) — Pod logs lost on termination, object storage and external logging options
- [Volcengine: How to get logs from deleted Pods on Kubernetes](https://www.volcengine.com/article/1622989) — remote logging to S3, cluster-level collection, node-level emergency retrieval
- [Airflow issue: task logs vanish with their task pod](https://github.com/DanielH2018/server/issues/9202) — successful worker Pod deleted with log, failed Pod retained, remote logging as durable option
- [Airflow provider changelog: KPO log retrieval and XCom fixes](https://airflow.staged.apache.org/docs/apache-airflow-providers-cncf-kubernetes/10.23.0/changelog.html) — container_logs substring behavior, deferrable init-container log gaps
- [Astronomer Cosmos issue #3040: 403 on `pods/log` on Cloud Composer 3](https://github.com/astronomer/astronomer-cosmos/issues/3040) — managed-platform permission signature
- [Airflow issue #48710: KubernetesExecutor streams only last 100 lines while running](https://github.com/apache/airflow/issues/48710) — partial live log, full log on completion
- [Airflow issue #66795: surface Pod log tail for Failed-state Pods](https://github.com/apache/airflow/issues/66795) — `failure_pod_log_lines` opt-in for failed worker Pods
