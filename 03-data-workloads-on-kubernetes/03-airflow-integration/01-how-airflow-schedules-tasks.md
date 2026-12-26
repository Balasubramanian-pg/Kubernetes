# How Airflow Schedules Tasks

> Phase 3 — Data workloads on Kubernetes › Airflow integration

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Task scheduling in Airflow** is the continuous loop that turns **DAG definitions** into **DAG Runs**, turns DAG Runs into **Task Instances**, and hands runnable Task Instances to an **executor** — which on Kubernetes is usually either **Celery workers** or a **worker Pod per task** via `KubernetesExecutor`.

It is not a cron daemon that “starts a job at 2am.” The scheduler is a **persistent service** that repeatedly reads the metadata database, evaluates dependencies and concurrency limits, and moves Task Instances through their lifecycle. The clock only decides **when a DAG Run becomes eligible**; it does not directly start a container.

Think of it this way:

- **DAG:** What should run, and in what order.
- **DAG Run:** One instantiation of the DAG for a **data interval**.
- **Task Instance (TI):** One task inside one DAG Run, with a state.
- **Scheduler:** The loop that moves TIs from `none` → `scheduled` → `queued`.
- **Executor:** The component that takes `queued` TIs and runs them — locally, on Celery workers, or as Kubernetes worker Pods.

For example, a DAG with `schedule="@daily"` and `start_date=2025-01-01` does **not** run at 2025-01-01 00:00. The run covering the 2025-01-01 data interval becomes eligible **after the interval ends**, at 2025-01-02 00:00. Airflow calls this “running a day late”; it is deliberate, so that all data for the interval exists before the run starts.

The relationship looks like this:

```text
DAG file (Python)
      │ parsed by DagFileProcessor
      ▼
DAG (serialized)
      │ scheduler creates
      ▼
DAG Run  (data interval, logical_date)
      │ scheduler instantiates
      ▼
Task Instance  (none → scheduled → queued → running → success)
      │ queued to
      ▼
Executor  (Local / Celery / Kubernetes)
      │
      ▼
Worker  (process or Pod) executes the operator
```

### How Airflow schedules tasks

1. **DAG parsing.** The scheduler’s `DagFileProcessorManager` scans the DAG directory every `dag_dir_list_interval` (default 5 minutes), starts up to `parsing_processes` parser processes, and re-parses a file after `min_file_process_interval` (default 30 seconds). Parsing is bounded by `dag_file_processor_timeout` and `dagbag_import_timeout`. Changes to a DAG are not visible until it is re-parsed .
2. **DAG Run creation.** The scheduler checks for DAGs whose next data interval has ended and creates a DAG Run, subject to `max_active_runs` and `catchup`. A DAG at `max_active_runs` will not get a new run until an existing one finishes or times out .
3. **Task Instance creation.** For each DAG Run, TIs are created in state `none`. The scheduler evaluates upstream dependencies; when they are met, the TI becomes `scheduled` .
4. **The critical section.** The scheduler fetches a batch of `scheduled` TIs, filters them in memory against **pool slots**, `max_active_tasks` per DAG, `max_active_tis_per_dag` / per DAG Run, and executor slots, then moves the survivors to `queued` and hands them to the executor .
5. **Executor submission.** The executor takes `queued` TIs. `KubernetesExecutor` requests a worker Pod per TI; Celery sends the task to a broker; `LocalExecutor` runs it in a subprocess .
6. **Heartbeat and state sync.** The scheduler heartbeats the executor and syncs the states of running tasks. It also runs periodic checks: orphan adoption, zombie detection, trigger timeouts, and tasks stuck in `queued` .
7. **Sensors and deferred tasks.** A sensor in `mode="reschedule"` releases its worker slot and is re-queued later. A deferrable operator calls `defer()` and enters `deferred`; the **triggerer** watches the condition and resumes the task when it fires, so the worker slot is freed entirely .
8. **Completion and unlocking.** The executor reports `success` or `failed`. The scheduler updates the TI and DAG Run state; downstream TIs whose dependencies are now satisfied become `scheduled` on a subsequent loop.

### Scheduler vs Executor vs Worker

| Component | Responsibility | State it owns | Kubernetes form |
|---|---|---|---|
| **Scheduler** | DAG Run creation, TI state transitions, concurrency limits, executor heartbeat | The scheduling decision | Deployment (one or more replicas) |
| **Executor** | Accepts `queued` TIs and runs them | Queue / worker allocation | `KubernetesExecutor` in the scheduler, or Celery workers |
| **Worker** | Actually executes the operator | The running process | One Pod per TI (`KubernetesExecutor`) or a Celery worker Pod |
| **Metadata DB** | Shared source of truth and **coordination primitive** | DAG Runs, TIs, pools, slots | Managed PostgreSQL / MySQL |
| **Triggerer** | Watches deferred tasks and resumes them | Trigger state | Deployment |
| **API server** (Airflow 3) | The only entry point to the DB for workers and task code | Task Execution API | Deployment |

### Scheduler HA: the database is the lock

Airflow supports **multiple schedulers** for throughput and resilience, with **no Raft or ZooKeeper** — the metadata database is the coordination primitive. Only one scheduler may be in the **critical section** at a time, otherwise pool and concurrency limits would be violated. This is enforced with database row-level locks (`SELECT ... FOR UPDATE` on the `slot_pool` rows), and on PostgreSQL with a transaction-scoped advisory lock (`pg_try_advisory_xact_lock`) .

PostgreSQL 10+ and MySQL 8+ work out of the box. MariaDB lacks `SKIP LOCKED`/`NOWAIT` and can block rather than skip, which turns an HA deployment into a lock-contention problem .

### Where Airflow’s pieces run on Kubernetes

| Airflow component | Typical Kubernetes object | Scaling model |
|---|---|---|
| Scheduler | Deployment, 1–2 replicas | HA via DB locks; more replicas increase throughput but contend on the critical section |
| API server (Airflow 3) | Deployment | Stateless; scale horizontally |
| DAG processor | Deployment or standalone process | Scale with `parsing_processes` |
| Triggerer | Deployment | One or more; watches deferred tasks |
| Worker | **One Pod per task** with `KubernetesExecutor`, or Celery worker Deployment | Per-task isolation or queue-based |
| Metadata DB | Managed Postgres/MySQL | Vertical scaling; the DB is the bottleneck and the lock |

In Airflow 3, workers and task code **no longer talk to the metadata database directly**. The API server is the only entry point, and tasks use the **Task Execution API** for state transitions, heartbeats, XCom, and variable/connection access .

## Key points

- **The scheduler creates DAG Runs; it does not directly start containers.** The executor and workers are the execution path.
- **Scheduling is data-interval based.** A run for interval `[2025-01-01, 2025-01-02)` becomes eligible when the interval **ends**, not when it begins.
- **Airflow 3 renamed `execution_date` to `logical_date`.** The model is data-interval based; the logical date identifies the interval, not the wall-clock time the run started .
- **`catchup` controls backfilling.** DAG-level `catchup` defaults to `True` in the model, but Airflow 3’s `scheduler.catchup_by_default` defaults to `False` — missed intervals are not backfilled unless explicitly enabled .
- **`max_active_runs` caps concurrent DAG Runs.** Once reached, the scheduler creates no new runs for that DAG until one completes or hits `dagrun_timeout` .
- **`max_active_tasks` caps concurrent TIs per DAG**, summed across all runs of that DAG. The global default is `[core] max_active_tasks_per_dag` .
- **Pool slots are a cross-DAG limit.** A TI can consume more than one slot via `pool_slots`; the scheduler filters against pool availability in the critical section.
- **Only one scheduler at a time is in the critical section.** The lock is on the `slot_pool` rows; on PostgreSQL an advisory transaction lock is also used .
- **PostgreSQL 10+ and MySQL 8+ support HA schedulers without extra configuration.** MariaDB does not implement `SKIP LOCKED`/`NOWAIT` and is a poor choice for HA scheduling .
- **DAG parsing is asynchronous.** A newly added or modified DAG file is not schedulable until the parser picks it up; `dag_dir_list_interval` and `min_file_process_interval` set the latency.
- **Parsing latency is not scheduling latency.** Once a DAG is parsed, the scheduling loop runs continuously; when idle it sleeps `scheduler_idle_sleep_time` (default 1 second) .
- **The scheduler loop has distinct phases:** harvest parsing results, find runnable TIs, change state in DB, queue to executor, heartbeat executor, sync running task states .
- **`queued` means “assigned to an executor”, not “running”.** A TI can sit in `queued` for minutes if the executor cannot start a worker.
- **A TI stuck in `scheduled` is a concurrency-limit symptom.** Pool exhaustion, `max_active_tasks`, or scheduler not running are the usual causes.
- **A TI stuck in `queued` is an executor symptom.** On Kubernetes this is usually a worker Pod stuck `Pending`, an image pull failure, RBAC, or a quota.
- **`zombie_detection_interval` (default 10s)** decides how quickly a task whose worker died is marked failed and possibly retried .
- **`orphaned_tasks_check_interval` (default 300s)** controls how quickly tasks orphaned by a scheduler restart are adopted or reset .
- **Reschedule-mode sensors free the worker slot.** The scheduler re-queues them later; the task still exists as a TI and still counts against limits while `scheduled`/`queued`.
- **Deferrable operators free the worker slot entirely.** The TI enters `deferred` and the triggerer watches it; if the triggerer is down, the task does not resume .
- **`KubernetesExecutor` runs as a process inside the scheduler** and needs API access to the Kubernetes cluster. The scheduler does not have to run on Kubernetes, but it must be able to create Pods .
- **`KubernetesExecutor` requires a non-SQLite database.** It is not a single-node toy executor .
- **With `KubernetesExecutor`, the worker Pod runs the task, reports the result, and terminates.** The Pod is not a long-lived worker .
- **Tasks survive scheduler restarts with `KubernetesExecutor` or Celery** because they run outside the scheduler; the executor, not the operator, determines survivability .
- **`KubernetesPodOperator` is not an executor.** It is a task operator that runs a user-specified Pod as a task; `KubernetesExecutor` is the executor that runs **every** task as a Pod .
- **The scheduler itself is a Deployment, not a CronJob.** It is a persistent service that must remain running to schedule anything.
- **Airflow 3 removes direct DB access from task code.** Workers go through the API server and Task Execution API, which also changes how you debug state transitions .
- **Scheduler CPU is dominated by DAG parsing and the scheduling loop**, not by task execution. Scaling workers does not fix a scheduler bottleneck.
- **The metadata DB is the shared bottleneck.** HA schedulers, workers, API servers, and the UI all contend on it.

## Commands / manifests

### 1. Inspect DAGs, runs, and task instances from the CLI

```bash
# List parsed DAGs
airflow dags list

# List tasks in a DAG
airflow tasks list etl_daily

# List DAG runs and their states
airflow dags list-runs -d etl_daily

# List task instances for a specific run
airflow tasks states-for-dag-run etl_daily 2025-01-01
```

### 2. Trigger a run manually

```bash
# Trigger a run for a specific logical date
airflow dags trigger etl_daily --logical-date 2025-01-01

# Trigger without a logical date
airflow dags trigger etl_daily
```

A manual trigger bypasses the schedule but still goes through the scheduler’s TI state machine.

### 3. Run a single task outside the scheduler

```bash
# Run one task instance for a specific logical date
airflow tasks run etl_daily extract 2025-01-01

# Test the whole DAG for a date
airflow dags test etl_daily 2025-01-01
```

`airflow tasks run` executes in the local process and does **not** go through the executor queue. It is a debugging tool, not a scheduling path.

### 4. Run the scheduler and tune the loop

```bash
airflow scheduler
```

Key configuration in `airflow.cfg`:

```ini
[scheduler]
dag_dir_list_interval = 300
min_file_process_interval = 30
parsing_processes = 2
scheduler_idle_sleep_time = 1
zombie_detection_interval = 10
orphaned_tasks_check_interval = 300
```

`min_file_process_interval` is the delay before a DAG file is re-parsed; lowering it increases CPU usage .

### 5. KubernetesExecutor configuration

```ini
[core]
executor = KubernetesExecutor

[kubernetes_executor]
pod_template_file = /opt/airflow/pod_template.yaml
```

`pod_template_file` must have a container named `base` at `spec.containers[0]`, an image, and `metadata.name` set .

### 6. Scheduler Deployment with HA replicas

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: airflow-scheduler
spec:
  replicas: 2
  selector:
    matchLabels:
      component: scheduler
  template:
    metadata:
      labels:
        component: scheduler
    spec:
      containers:
        - name: scheduler
          image: registry.example.com/airflow:3.0.0
          command: ["airflow", "scheduler"]
          env:
            - name: AIRFLOW__CORE__SQL_ALCHEMY_CONN
              valueFrom:
                secretKeyRef:
                  name: airflow-db
                  key: connection
```

Both replicas run the scheduling loop; the DB row lock serializes the critical section. This is HA, not active/passive.

### 7. KubernetesExecutor worker Pod template

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: airflow-worker
spec:
  restartPolicy: Never
  serviceAccountName: airflow-worker
  containers:
    - name: base
      image: registry.example.com/airflow:3.0.0
      env:
        - name: AIRFLOW__CORE__EXECUTOR
          value: KubernetesExecutor
```

The `base` container name and its first position are required by Airflow .

### 8. Inspect scheduling state in the metadata database

```sql
-- DAG runs for one DAG, newest first
SELECT dag_id, run_id, logical_date, state, run_type
FROM dag_run
WHERE dag_id = 'etl_daily'
ORDER BY logical_date DESC
LIMIT 10;

-- Task instances stuck in scheduled or queued
SELECT dag_id, task_id, run_id, state, queued_dttm
FROM task_instance
WHERE state IN ('scheduled', 'queued')
ORDER BY queued_dttm;
```

A growing set of `scheduled` TIs with a running scheduler points at pool or `max_active_tasks` saturation; `queued` TIs point at the executor.

### 9. Check the triggerer for deferred tasks

```bash
kubectl logs -l component=triggerer --tail=100
```

If deferrable tasks sit in `deferred` and do not resume, the triggerer is the first component to check .

### 10. Airflow 3 API server and Task Execution API

```bash
kubectl logs -l component=api-server --tail=100
```

In Airflow 3, workers and task code call the API server instead of the database. A worker that cannot reach the API server fails to report heartbeats or state transitions .

## Common failures & fixes

- **New DAG does not appear in the UI or get scheduled**
  - Cause: The parser has not picked up the file yet; `dag_dir_list_interval` defaults to 5 minutes and `min_file_process_interval` to 30 seconds.
  - Fix: Check `airflow dags list` and scheduler logs for parse errors. Confirm the file is in the configured DAG folder and imports cleanly.

- **DAG Run is created but tasks stay in `scheduled`**
  - Cause: Pool slots are exhausted, `max_active_tasks` for the DAG is reached, or the scheduler is not running.
  - Fix: Inspect pool usage and `dag_run`/`task_instance` state; check scheduler logs for the critical section and pool filtering .

- **Tasks stay in `queued` and never start**
  - Cause: The executor cannot start a worker. On Kubernetes this is usually a `Pending` worker Pod — insufficient resources, image pull failure, missing ServiceAccount/RBAC, or a ResourceQuota.
  - Fix: `kubectl get pods` and `kubectl describe pod` for the worker Pod; check events for `FailedScheduling`, `ImagePullBackOff`, or `Forbidden`.

- **No DAG Runs are created for past dates**
  - Cause: `catchup` is disabled. Airflow 3’s `scheduler.catchup_by_default` defaults to `False`.
  - Fix: Set `catchup=True` on the DAG or enable `catchup_by_default`; trigger a manual run for one date if backfill is not desired.

- **A DAG stops getting new runs**
  - Cause: `max_active_runs` is reached and previous runs are still `running`; or `dagrun_timeout` is not set so stuck runs never clear .
  - Fix: Inspect active DAG Runs; clear or mark failed the stuck runs, and set `dagrun_timeout` where appropriate.

- **Scheduler HA deployment throws lock errors**
  - Cause: Multiple schedulers contend on the `slot_pool` row locks. MariaDB does not implement `SKIP LOCKED`/`NOWAIT`, so a blocked scheduler waits instead of skipping .
  - Fix: Use PostgreSQL 10+ or MySQL 8+; on PostgreSQL, verify the advisory lock path is active. Do not run HA schedulers on MariaDB.

- **Tasks are marked failed as “zombie” while the worker is still running**
  - Cause: The worker missed heartbeats; the scheduler’s `zombie_detection_interval` (default 10s) declared it dead.
  - Fix: Check worker logs and network to the DB/API server. For long-running tasks that block the event loop, increase the heartbeat interval or use a heartbeat callback.

- **Tasks sit in `deferred` and never resume**
  - Cause: The triggerer is down or cannot reach the DB/API server.
  - Fix: Check the triggerer Deployment and logs; ensure it is running and can reach the metadata database .

- **A run for 2025-01-01 starts at 2025-01-02**
  - Cause: This is the intended data-interval behaviour: the run covering 2025-01-01 becomes eligible when the interval ends .
  - Fix: Do not “fix” it. If you need a run at the start of the interval, adjust the schedule or use a manual trigger with the intended logical date.

- **Scheduler restarts and tasks seem to be re-run**
  - Cause: With `LocalExecutor`, tasks run inside the scheduler process and die with it. With `KubernetesExecutor`/Celery, tasks run elsewhere and survive; the scheduler adopts or resets orphaned TIs after restart.
  - Fix: Use `KubernetesExecutor` or Celery for tasks that must survive scheduler restarts; verify `orphaned_tasks_check_interval` and adoption behaviour .

- **Worker Pods are created but tasks fail immediately**
  - Cause: The worker Pod cannot reach the metadata DB/API server, lacks the DAG files, or the `base` container is misconfigured.
  - Fix: Check worker Pod logs; verify the pod template has a `base` container at position 0, the image is correct, and the worker ServiceAccount has the required access .

- **Airflow 3 upgrade: task code fails with database access errors**
  - Cause: Airflow 3 removed direct metadata DB access from task code; state changes go through the Task Execution API and API server .
  - Fix: Remove direct `Session`/model imports from task code and use the Task SDK or operators. Check that the API server is reachable from workers.

## References

- [Apache Airflow documentation: Scheduler](https://apache.googlesource.com/airflow/+/57ed3abe2d3c3455a635d87ecd1d2064449f75a2/docs/apache-airflow/concepts/scheduler.rst) — scheduling loop, DAG parsing intervals, HA scheduler and DB locks
- [Apache Airflow documentation: Tasks and Task Instances](https://airflow.apache.org/docs/apache-airflow/2.1.4/concepts/tasks.html) — TI states and lifecycle
- [Apache Airflow source: scheduler_job_runner.py](https://apache.googlesource.com/airflow/+/6f2277c83a4a9ee8614cf31a348e8d10045de426/airflow/jobs/scheduler_job_runner.py) — scheduler loop phases, heartbeat, orphan and zombie checks
- [Apache Airflow source: scheduler_job.py](https://apache.googlesource.com/airflow/+/57ed3abe2d3c3455a635d87ecd1d2064449f75a2/airflow/jobs/scheduler_job.py) — critical section, pool row locks
- [Apache Airflow documentation: KubernetesExecutor](https://apache.googlesource.com/airflow/+/9a469d813fc083a7a5f402727e93df3e3f9c9118/docs/apache-airflow/executor/kubernetes.rst) — one Pod per TI, pod template requirements
- [Apache Airflow documentation: Deferrable Operators & Triggers](https://apache.googlesource.com/airflow/+/57ed3abe2d3c3455a635d87ecd1d2064449f75a2/docs/apache-airflow/concepts/deferring.rst) — deferred state and triggerer
- [Apache Airflow documentation: Upgrading to Airflow 3](https://airflow.apache.tw/docs/apache-airflow/stable/installation/upgrading_to_airflow3.html) — API server as the only DB entry point, Task Execution API
- [Apache Airflow release notes: Airflow 3.0.0](https://airflow.apache.org/docs/apache-airflow/stable/release_notes.html) — service-oriented architecture, Task SDK, logical_date rename
- [Apache Airflow AIP-100: Eliminate scheduler queueing starvation on concurrency limits](https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-100) — batch fetching and in-memory filtering against pool/`max_active_tasks` limits
- [Apache Airflow GitHub discussion #61734: KubernetesExecutor and scheduler restarts](https://github.com/apache/airflow/discussions/61734) — tasks survive scheduler restarts with KubernetesExecutor/Celery
- [Apache Airflow documentation: Configuration reference](https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html) — `min_file_process_interval`, `scheduler_idle_sleep_time`, `catchup_by_default`
