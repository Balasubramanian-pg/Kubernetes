# Passing XComs & Parameters to Pods

> Phase 3 — Data workloads on Kubernetes › Airflow integration

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Passing XComs and parameters to Pods** covers the two directions of data flow between Airflow and a Pod-launched task: **Airflow → Pod** (supplying run-specific values as arguments or environment variables) and **Pod → Airflow** (returning a small result to downstream tasks via XCom).

The mechanisms are asymmetric. **Into the Pod** is Jinja templating applied to templated fields before the Pod is created. **Out of the Pod** is a **sidecar-based file contract**: the task container writes JSON to `/airflow/xcom/return.json`, and a sidecar reads it back to Airflow. These are not the same path, and failures in one rarely look like failures in the other.

Think of it this way:

- **Parameters in:** Jinja renders `{{ ti.xcom_pull(...) }}`, `{{ ds }}`, `{{ params.x }}` into the operator's `arguments`, `env_vars`, or `cmds` **at task runtime**.
- **XCom out:** `do_xcom_push=True` creates an **xcom sidecar**; the task container must write `/airflow/xcom/return.json`.
- **The contract:** The sidecar reads that file and the operator pushes its content as the task's `return_value` XCom — **only if the task succeeds**.
- **Scale:** XCom is for **small structured results** (IDs, counts, paths). Large data belongs in object storage, not XCom.

For example, a `extract` task returns a row count as XCom, and a downstream KPO task receives it as an environment variable:

```text
extract (PythonOperator) → return_value = 1042
        │
        ▼
transform (KubernetesPodOperator)
   env_vars={"ROW_COUNT": "{{ ti.xcom_pull(task_ids='extract', key='return_value') }}"}
        │
        │ runs in Pod; writes /airflow/xcom/return.json = {"rows": 1042}
        ▼
load (PythonOperator) → xcom_pull(task_ids='transform') → {"rows": 1042}
```

### How passing values into a Pod works

1. The operator's templated fields — `arguments`, `cmds`, `env_vars`, `labels`, `annotations`, and (in newer providers) `container_resources` — are rendered by Airflow's Jinja engine **before** the Pod spec is sent to the Kubernetes API.
2. A template like `{{ ti.xcom_pull(task_ids='extract', key='return_value') }}` is evaluated in the task's context; the resolved value is embedded in the Pod spec.
3. For `env_vars`, the rendered string becomes the environment variable's value inside the task container.
4. For `arguments`, the rendered value becomes an element of the container's `args` list.

Two traps dominate this path:

- **Nested braces break the expression.** Writing `{ti.xcom_pull(...)}` or wrapping the call in extra braces produces a literal string, not a rendered value. The expression must be inside `{{ ... }}` and the call itself must not contain nested braces around variables.
- **A string that looks like a list is still a string.** If you write `arguments="""['--flag', '{{ x }}']"""`, even with `render_template_as_native_obj=True`, Airflow renders it as a **string**, not a Python list; the Kubernetes API expects a list and rejects or misinterprets it. The correct pattern is to render the list itself or use a templated native object.

For non-string XCom values (dicts, lists), the `tojson` filter is the safe way to serialize them into a single argument:

```python
arguments=["{{ ti.xcom_pull(task_ids='extract') | tojson }}"]
```

### How passing values out of a Pod works

1. The task sets `do_xcom_push=True`. The operator adds an **xcom sidecar** container to the Pod spec alongside the task container.
2. The task container writes a **valid JSON document** to `/airflow/xcom/return.json` inside the Pod's filesystem. The sidecar reads that path.
3. On task completion, the operator extracts the sidecar's output and pushes it as the `return_value` XCom — **only when the task is marked successful**.
4. Downstream tasks pull it with `ti.xcom_pull(task_ids='<task>', key='return_value')` or, if the content is a dict and `multiple_outputs` is used, by key.
5. The sidecar must stay alive until Airflow reads it; if the Pod is deleted or garbage-collected before extraction, the XCom is lost.

The file is the contract. A Pod that exits successfully **without writing `/airflow/xcom/return.json`** produces no XCom (or `None`), not an error — this is the most common silent failure in KPO XCom usage.

### XCom sidecar and Airflow 3 changes

Several behavior details matter when you operate on newer provider versions:

- **The sidecar image is pinned.** The default xcom sidecar image moved from the unpinned `alpine` (which resolved to `alpine:latest` with `imagePullPolicy: Always`) to a pinned `alpine:3.23` in recent provider releases, so the kubelet uses `IfNotPresent` by default.
- **XCom can be pushed even when the Pod fails**, in provider versions that include the “push xcom after failed pod” feature. Do not assume a failed task never has an XCom.
- **Deferrable mode has a known XCom-loss window.** If the Pod is gone when the deferred task re-enters, the task can be marked `SUCCESS` **without pushing `return_value`**, and the downstream task then fails at templating time with `NoneType`. `activeDeadlineSeconds` on the Pod and aggressive Pod garbage collection make this more likely.
- **`do_xcom_push` with `deferrable=True` has had multiple regressions** where `return_value` was not pushed on successful deferred execution. Pin the provider version and test XCom delivery in deferrable mode explicitly.
- **`reattach_on_restart` and XCom interact.** With `do_xcom_push=True`, a restarted Pod is **deleted and recreated** rather than reattached, because the old Pod's result can no longer be read.

### Parameters vs XComs

| Aspect | Parameters (Airflow → Pod) | XCom (Pod → Airflow) |
|---|---|---|
| **Direction** | Into the Pod | Out of the Pod |
| **Mechanism** | Jinja rendering of `arguments`, `env_vars`, `cmds` | xcom sidecar + `/airflow/xcom/return.json` |
| **Size limit** | Bounded by Pod spec size and env var limits | Small structured values only |
| **Failure mode** | Rendered `None` or literal template string | File missing or invalid JSON → `None` or parse error |
| **Requires `do_xcom_push`?** | No | **Yes** |
| **Requires RBAC `pods/exec`?** | No | **Yes** — the operator execs into the Pod to read the file |
| **Survives Pod deletion?** | N/A — already in the Pod spec | **No** — must be read before the Pod is gone |

## Key points

- **Parameters in are Jinja; XCom out is a file contract.** They fail differently and are debugged differently.
- **Use `{{ ti.xcom_pull(...) }}` with single braces around the expression, no nested braces**.
- **A list-shaped string is not a list.** `arguments` must render to a real Python list; use `render_template_as_native_obj=True` or render the list structure in Jinja.
- **Serialize complex XComs with `| tojson`.** Passing a dict or list raw into `arguments` or `env_vars` produces an unreadable string.
- **`do_xcom_push=True` adds an xcom sidecar.** The sidecar reads `/airflow/xcom/return.json` from the task container's filesystem.
- **The task container must write `/airflow/xcom/return.json`.** No file means no XCom, even when the task exits `0`.
- **The file must be valid JSON.** A malformed file can surface as a parse error or a raw string; it does not silently become a dict.
- **XCom is pushed only on task success** in the default path; provider versions with “push xcom after failed pod” broaden this, so do not rely on the absence of XCom after failure.
- **`do_xcom_push` should be enabled only if the container actually writes the file.** Enabling it unconditionally creates a sidecar that reads nothing and can contribute to task failure or noise.
- **The sidecar image is now pinned** (`alpine:3.23`), which changes pull behavior from `Always` to `IfNotPresent` and improves startup reliability.
- **Deferrable mode has an XCom-loss window when the Pod is gone at re-entry.** A `SUCCESS` task with no `return_value` and a downstream `NoneType` error is the signature.
- **`reattach_on_restart` does not preserve XCom.** With `do_xcom_push=True`, a restarted Pod is recreated, not reattached.
- **The Airflow service account needs `pods/exec` and `pods` patch permission** for the sidecar-based XCom extraction path. A Role that grants only `get/list/watch/create/delete` on Pods is insufficient.
- **`pods/log` is separate from `pods/exec`.** `get_logs=True` needs `pods/log`; XCom extraction needs `pods/exec`. Missing either produces a distinct failure.
- **A missing `/airflow/xcom/return.json` produces a “No such file or directory” log** during extraction and the XCom is `None` or the task fails at extraction depending on version.
- **KubernetesExecutor adds an execution layer.** With KubernetesExecutor + KPO, the worker Pod runs the KPO operator, which creates a **second** Pod; the xcom sidecar is on the **KPO Pod**, not the worker Pod.
- **With plain PythonOperator on KubernetesExecutor**, XCom is pushed by the worker process directly; the file/sidecar contract applies only to Pod-launched tasks.
- **XCom is not a data plane.** Do not pass DataFrames, file contents, or large payloads through XCom; write to object storage and pass the URI.
- **`return_value` is the default key** when `do_xcom_push=True` and `multiple_outputs` is not set. Downstream `xcom_pull` must use the matching key.
- **`multiple_outputs=True` requires the returned dict's keys to match downstream pulls.** A `None` for a key often means the upstream task succeeded without writing the corresponding JSON structure.
- **Task-level XCom size is bounded by the metadata database, not by Kubernetes.** Large values slow scheduling and can hit serialization limits.

## Commands / manifests

### 1. Pull an upstream XCom into `env_vars`

```python
from airflow.providers.cncf.kubernetes.operators.pod import KubernetesPodOperator

transform = KubernetesPodOperator(
    task_id="transform",
    image="registry.example.com/etl:1.4.2",
    cmds=["python", "-m", "etl.transform"],
    env_vars={
        "ROW_COUNT": "{{ ti.xcom_pull(task_ids='extract', key='return_value') }}",
        "RUN_DATE": "{{ ds }}",
    },
    do_xcom_push=True,
    get_logs=True,
)
```

The XCom value is rendered into an environment variable before the Pod is created.

### 2. Pull an upstream XCom into `arguments`

```python
transform = KubernetesPodOperator(
    task_id="transform",
    image="registry.example.com/etl:1.4.2",
    cmds=["python", "-m", "etl.transform"],
    arguments=[
        "--run-date", "{{ ds }}",
        "--row-count", "{{ ti.xcom_pull(task_ids='extract', key='return_value') }}",
    ],
    do_xcom_push=True,
)
```

Arguments are rendered as strings; the task code parses them.

### 3. Serialize a complex XCom with `tojson`

```python
arguments=[
    "--config", "{{ ti.xcom_pull(task_ids='build_config', key='return_value') | tojson }}"
]
```

Without `| tojson`, a dict is rendered as a Python repr string that the container must parse with `ast.literal_eval`, which is fragile.

### 4. Render a dynamic argument list as a native Python list

```python
with DAG(
    "dynamic_args_dag",
    render_template_as_native_obj=True,
    ...
) as dag:
    run_task = KubernetesPodOperator(
        task_id="run_task",
        image="registry.example.com/etl:1.4.2",
        arguments="{{ ['--job', 'daily_orders'] + ['--entity', e] }}",
    )
```

With `render_template_as_native_obj=True`, Jinja's rendered result is converted to a native Python list rather than a string.

### 5. Write XCom from the task container

```python
transform = KubernetesPodOperator(
    task_id="transform",
    image="registry.example.com/etl:1.4.2",
    cmds=["sh", "-c"],
    arguments=[
        """
        python -m etl.transform &&
        mkdir -p /airflow/xcom &&
        echo '{"rows": 1042, "status": "ok"}' > /airflow/xcom/return.json
        """
    ],
    do_xcom_push=True,
    get_logs=True,
)
```

The container creates the directory (it may not exist) and writes valid JSON to the exact path. **Write the file only after the task logic succeeds**, or the XCom may describe a failed run.

### 6. Downstream task pulls the XCom

```python
from airflow.decorators import task

@task
def load(**context):
    result = context["ti"].xcom_pull(
        task_ids="transform",
        key="return_value",
    )
    rows = result["rows"]
    print(f"loading {rows} rows")
```

The downstream task receives the parsed JSON structure, not a string, when the file contained valid JSON.

### 7. KubernetesExecutor + KPO: XCom is on the inner Pod

```python
KubernetesPodOperator(
    task_id="run_with_ke",
    image="registry.example.com/etl:1.4.2",
    cmds=["sh", "-c", "mkdir -p /airflow/xcom && echo '{\"ok\": true}' > /airflow/xcom/return.json"],
    do_xcom_push=True,
    # executor_config sizes the worker Pod; container_resources sizes the KPO Pod
    executor_config={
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
    },
)
```

The xcom sidecar runs on the **KPO Pod**, not the Airflow worker Pod. The worker Pod only runs the operator logic that creates the KPO Pod and extracts its XCom.

### 8. Verify RBAC for XCom extraction

```bash
kubectl auth can-i create pods/exec \
  --as=system:serviceaccount:airflow:airflow-worker \
  -n spark-jobs

kubectl auth can-i patch pods \
  --as=system:serviceaccount:airflow:airflow-worker \
  -n spark-jobs

kubectl auth can-i get pods/log \
  --as=system:serviceaccount:airflow:airflow-worker \
  -n spark-jobs
```

All three should return `yes`. A `no` on `pods/exec` causes XCom extraction to fail with `403 Forbidden`; a `no` on `pods/log` causes `get_logs` to be empty.

### 9. Inspect the xcom sidecar and file

```bash
# List containers in the KPO Pod — the xcom sidecar appears alongside the task container
kubectl get pod <kpo-pod> -n spark-jobs \
  -o jsonpath='{.spec.containers[*].name}{"\n"}'

# Read the file from the task container before the Pod is deleted
kubectl exec <kpo-pod> -n spark-jobs -c <task-container> -- \
  cat /airflow/xcom/return.json

# Check sidecar logs for read errors
kubectl logs <kpo-pod> -n spark-jobs -c <xcom-sidecar-name>
```

The sidecar container name is typically generated; inspect the Pod spec to find it.

### 10. Reproduce the extraction failure from logs

```bash
kubectl logs <kpo-pod> -n spark-jobs -c <task-container> | grep -i 'xcom\|return.json'
```

A log line like `cat: can't open '/airflow/xcom/return.json': No such file or directory` followed by a failed XCom extraction means the container did not write the file.

## Common failures & fixes

- **Downstream `xcom_pull` returns `None`**
  - Cause: The upstream KPO task set `do_xcom_push=True` but never wrote `/airflow/xcom/return.json`, or the file was written to a different path.
  - Fix: Write valid JSON to the **exact** path `/airflow/xcom/return.json` inside the task container. Create the directory first (`mkdir -p /airflow/xcom`). Confirm the file exists with `kubectl exec` before the Pod is deleted.

- **Downstream task fails with `TypeError: the JSON object must be str, bytes or bytearray, not NoneType`**
  - Cause: A deferrable KPO task was marked `SUCCESS` without pushing `return_value`, often because the Pod was gone at re-entry or hit `activeDeadlineSeconds` before XCom extraction.
  - Fix: Pin a provider version with the fix, remove aggressive `activeDeadlineSeconds` on KPO Pods, and avoid `on_finish_action=delete_pod` with deferrable mode where possible. Verify XCom delivery in deferrable mode with a test DAG.

- **XCom extraction fails with `403 Forbidden` / `pods/exec`**
  - Cause: The Airflow service account lacks `create` on `pods/exec` (and `patch` on `pods`), which the sidecar-based extraction path requires.
  - Fix: Grant `pods/exec` create and `pods` patch in the Role bound to the Airflow worker/scheduler ServiceAccount in the KPO namespace.

- **`No such file or directory /airflow/xcom/return.json` in the task log**
  - Cause: The container did not create the file, wrote it to a relative path (for example `./airflow/xcom/return.json`), or the working directory is not `/`.
  - Fix: Use the absolute path `/airflow/xcom/return.json` and `mkdir -p /airflow/xcom` before writing.

- **XCom value is a string that looks like a dict, not a dict**
  - Cause: The file contained a Python repr (single quotes) rather than valid JSON, or the value was passed through `arguments` without `| tojson`.
  - Fix: Write strict JSON with double quotes. When pulling into `arguments`, use `{{ ... | tojson }}` so the container receives a valid JSON string.

- **`arguments` is a string instead of a list**
  - Cause: The Jinja template rendered a string representation of a list (`"['--flag', 'value']"`), and Kubernetes received a string where it expected a list.
  - Fix: Enable `render_template_as_native_obj=True` on the DAG and render the list structure in Jinja, or build the list in Python before templating.

- **`env_vars` XCom template renders as literal `{{ ... }}`**
  - Cause: Nested braces around the expression, or the field is not actually templated in the provider version in use.
  - Fix: Use single `{{ ... }}` with no nested braces. Confirm the field is in the operator's `template_fields` for that provider version.

- **Task is `success` but downstream cannot find the XCom**
  - Cause: `do_xcom_push` is `False`, the Pod was deleted before extraction, or the sidecar was killed when the main container exited.
  - Fix: Set `do_xcom_push=True`, avoid deleting the Pod before extraction completes, and check provider version for known sidecar/XCom bugs (for example, sidecar kill failure discarding successful XCom).

- **XCom from a failed KPO task is unexpectedly present**
  - Cause: A provider version with the “push xcom after failed pod” feature pushes the sidecar output even when the Pod fails.
  - Fix: Do not rely on XCom absence to infer task failure. Use the task state, and validate the XCom content in the downstream task.

- **`reattach_on_restart` task loses its XCom**
  - Cause: With `do_xcom_push=True`, a restarted Pod is deleted and recreated rather than reattached, so the original result cannot be read.
  - Fix: Avoid `reattach_on_restart` for tasks that must return XCom; make the task idempotent so a recreated Pod can regenerate the result.

- **Large XCom slows scheduling or fails serialization**
  - Cause: Passing a large payload through XCom; the value is stored in the metadata database.
  - Fix: Write the payload to object storage from the Pod and pass only the URI or a small summary through XCom.

## References

- [Astronomer: Use the KubernetesPodOperator — XComs and `return.json`](https://www.astronomer.io/docs/airflow/kubepod-operator) — XCom pushed only on success; write `/airflow/xcom/return.json`; `env_vars` with `xcom_pull`; `do_xcom_push` caveat
- [Apache Airflow: KubernetesPodOperator — How does XCom work](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/8.0.1/operators.html) — sidecar mechanism, `/airflow/xcom/return.json` path
- [Volcengine: 如何在Kubernetes Pod Operator中正确传递XCom值作为参数](https://www.volcengine.com/article/2175769) — Jinja syntax errors, nested braces, `tojson` filter for complex values
- [Volcengine: 如何使用Jinja2为KubernetesPodOperator构造动态长度的实体参数列表](https://www.volcengine.com/article/192257) — `render_template_as_native_obj=True` for list arguments; string-vs-list pitfall
- [Airflow provider changelog: XCom sidecar image pin and deferred XCom fixes](https://airflow.staged.apache.org/docs/apache-airflow-providers-cncf-kubernetes/10.23.0/changelog.html) — pinned alpine sidecar, XCom push after failed pod, deferrable regressions
- [Airflow issue #73117: deferrable KPO marks SUCCESS without XCom when Pod is gone](https://github.com/apache/airflow/issues/73117) — `NoneType` downstream error, `activeDeadlineSeconds` and GC race
- [PR #359: grant `pods/exec` and `pods` patch for KPO XCom extraction](https://github.com/afonsoc12/homelab/pull/359) — RBAC required for sidecar-based extraction; 403 Forbidden symptom
- [Stack Overflow: No such file or directory `/airflow/xcom/return.json`](https://stackoverflow.com/questions/55230150/no-such-file-or-directory-airflow-xcom-return-json) — sidecar reads the task container's file; missing file symptom
- [Volcengine: 无法在KubernetesPodOperator环境变量中获取XCom值](https://www.volcengine.com/article/1379716) — pulling an upstream task's XCom vs. a task's own not-yet-existing XCom
