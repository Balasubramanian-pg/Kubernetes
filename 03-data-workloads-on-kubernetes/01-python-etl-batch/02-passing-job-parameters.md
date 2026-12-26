# Passing Job Parameters

> Phase 3 — Data workloads on Kubernetes › Python ETL batch

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Passing job parameters** means supplying run-specific inputs — dates, batch sizes, source names, output paths, credentials, feature flags — to a containerized ETL job at run time, *without rebuilding the image*.

A reusable ETL image has a fixed **parameter interface**. Each Job supplies different values through that interface. This is the mechanism that lets one image serve daily runs, hourly runs, backfills, and ad-hoc reprocessing.

Think of it this way:

- **Args:** What should this run do? (job name, run date, batch size)
- **Env vars:** What context does the code need? (log level, timezone, bucket)
- **ConfigMap:** Shared non-sensitive defaults across jobs
- **Secret:** Credentials and tokens, injected only at run time

For example, a daily orders ETL image `etl:1.4.2` can run as:

```text
etl:1.4.2  --job daily_orders  --run-date 2025-01-01  --batch-size 500
etl:1.4.2  --job backfill      --start 2024-01-01     --end 2024-12-31
etl:1.4.2  --job hourly_events --run-date 2025-01-01T14:00
```

Same image, different inputs, different work.

The relationship looks like this:

```text
        Job manifest (declares parameters)
   ┌────────────────────────────────────────────┐
   │  args: [...]                               │
   │  env:  from ConfigMap / Secret / literal   │
   │  volumes: ConfigMap / Secret files         │
   └────────────────────────────────────────────┘
                     │
                     │ injected at container start
                     v
        Container entrypoint (python -m etl.main)
                     │
                     │ parses + validates
                     v
        ETL run with concrete values
```

Parameters are **resolved once, at container start**. They are not a live channel to a running job.

### How passing job parameters works

1. The image defines a parameter interface: CLI flags, environment variables, or mounted config files. The entrypoint parses them in a documented precedence order.
2. The Job (or CronJob's `jobTemplate`) declares concrete values: `args` for per-run inputs, `env`/`envFrom` for context, and `volumes` for larger or structured config.
3. Kubernetes resolves `valueFrom` references (ConfigMap keys, Secret keys, Downward API fields) and injects them into the container environment or mounts them as files.
4. The container starts; the entrypoint reads args and env, validates them, and fails fast with a non-zero exit if required values are missing or malformed.
5. For CronJobs, the manifest cannot template the schedule into args — the container must **derive** time-based parameters (for example "yesterday in UTC") from its clock and a configured timezone.
6. The Job runs, writes output, and exits. The parameters are recorded in the Job's Pod spec, which is useful for auditing and reproduction.

### Parameter mechanisms compared

| Mechanism | Set by | Best for | Sensitive data | Update behavior |
|---|---|---|---|---|
| `args` | Job manifest | Per-run values: job name, dates, sizes | No — visible in Pod spec | Fixed per Pod |
| `env` literal | Job manifest | Simple scalars and flags | No | Fixed per Pod |
| `env` via `valueFrom` | ConfigMap / Secret | Referencing shared values by key | Only via Secret | Snapshot at container start |
| `envFrom` | ConfigMap / Secret | Bulk-injecting all keys | Only via Secret | Snapshot at container start |
| ConfigMap as volume | ConfigMap | Structured config files (YAML/JSON), larger config | No | Eventually synced into the mounted file |
| Secret as volume | Secret | Certificates, credential files | Yes | Eventually synced |
| Downward API | Pod metadata | Pod name, namespace, labels, node name | No | Derived from Pod spec |

Key asymmetry to remember: **env vars from ConfigMaps/Secrets are snapshots taken at container start** and do not update if the source changes. **Volume-mounted ConfigMaps eventually sync** into the file, but the running process must re-read the file to see changes.

### Args vs command vs env

Kubernetes has three fields that are often confused:

| Field | Overrides | When to use |
|---|---|---|
| `command` | Image `ENTRYPOINT` | Almost never — let the image own its entrypoint |
| `args` | Image `CMD` (or args appended to `ENTRYPOINT`) | Per-run parameters — the normal case |
| `env` | Nothing — injects environment | Context, flags, credentials |

If the image sets `ENTRYPOINT ["python", "-m", "etl.main"]`, the Job only needs `args: ["--job", "...", "--run-date", "..."]`. Setting `command` in the manifest bypasses the image's entrypoint and breaks the parameter interface — avoid it.

### Parameter precedence

A predictable order makes debugging and documentation easier:

```text
CLI args  >  environment variables  >  mounted config file  >  code defaults
```

Implement this order in the entrypoint (for example, argparse defaults read from env, env read from a config file). Document it in the project README so operators know where to set a value.

### Time-based parameters in CronJobs

CronJob manifests do **not** support templating the schedule into `args`. There is no built-in `$(schedule)` variable. Common approaches:

- **Derive in the container:** The entrypoint computes the target date from `now()` in a configured timezone (for example, `TZ=UTC` and "yesterday"). Simple and self-contained.
- **Wrapper script:** The image entrypoint runs a small shell script that computes `RUN_DATE=$(date -u -d 'yesterday' +%F)` before invoking Python.
- **External controller:** Argo Workflows, Airflow, or a custom operator generates the Job with concrete args per schedule.

Whichever you choose, set `timeZone` on the CronJob and `TZ` in the container so the derived date matches the schedule's intent.

## Key points

- **Image owns the entrypoint; manifest supplies parameters.** Use `args`, not `command`. Overriding `command` breaks the reusable parameter interface.
- **Arguments are visible in the Pod spec.** `kubectl get pod -o yaml` shows every arg and env literal. Never put credentials in `args` or literal `env`.
- **Env from ConfigMap/Secret is a snapshot at container start.** Changing the ConfigMap does not update a running container. Restart the Job to pick up changes.
- **Volume-mounted ConfigMaps eventually sync.** Useful for long-running containers; irrelevant for short batch Jobs that read config once at startup.
- **Secret as env is convenient but riskier than Secret as a volume.** Env vars can leak into crash dumps and logs; mounted files are easier to scope with file permissions. For batch jobs, either is acceptable if the code does not log the value.
- **`envFrom` injects all keys from a ConfigMap/Secret.** Convenient for shared defaults; risky because an unrelated key can collide with a reserved name. Prefer explicit `env.valueFrom` for critical values.
- **`optional: true` on a ConfigMap/Secret reference** lets the Pod start even if the source is missing. Use it only when the code has a safe fallback; otherwise fail fast.
- **ConfigMap size limit is 1 MiB** (etcd constraint). Large configs belong in object storage, a mounted volume, or a PVC — not a ConfigMap.
- **ConfigMap and Secret names must exist before the Job starts.** A missing source produces `CreateContainerConfigError` and the Pod never runs.
- **Downward API exposes Pod metadata** (`metadata.name`, `metadata.namespace`, `metadata.labels`, `spec.nodeName`). Useful for logging correlation and for deriving a unique run ID.
- **`$(VAR)` expansion in `args`:** Kubernetes expands `$(VAR)` references to env vars defined in the same container. This lets you avoid repeating values across `env` and `args`.
- **`subPath` mounts a single file** from a ConfigMap/Secret volume without replacing the whole directory. Useful for mounting `config.yaml` into a directory that already contains code.
- **Immutable ConfigMaps and Secrets** (`immutable: true`) prevent accidental edits and reduce API server load. Create a new object with a new name instead of mutating.
- **Derive run dates in the container for CronJobs.** The manifest cannot template the schedule. Configure `timeZone` on the CronJob and `TZ` in the container so "yesterday" means the same thing in both places.
- **Manual runs of a CronJob:** `kubectl create job --from=cronjob/<name> <job-name>` clones the `jobTemplate`. Supply different args with `--dry-run=client -o yaml` and edit, or keep a separate Job manifest for backfills.
- **Unique Job names:** Use `generateName` or include the run date in the name so re-runs do not collide with a completed Job of the same name.
- **Validate parameters in the entrypoint.** Fail fast with a clear message and a non-zero exit code on missing or malformed values. Kubernetes retries on non-zero exit; a clear message makes the retry diagnosable.
- **Log resolved parameters (minus secrets) at startup.** This makes every run reproducible from logs alone.
- **Idempotency:** Retries reuse the same parameters. Writes must be safe to repeat — partition by run date, use atomic rename, or upsert on a natural key.
- **Do not mutate ConfigMaps/Secrets in place for a running batch.** Editing a shared ConfigMap affects the *next* Job, not the current one, which can produce confusing behavior during retries.
- **Backfills need a different parameter shape.** A daily job takes `--run-date`; a backfill takes `--start` and `--end`. Design the entrypoint to accept both, or keep separate job templates.

## Commands / manifests

### 1. Parameter interface in the entrypoint

`src/etl/main.py` (sketch):

```python
import argparse
import os
import sys

def parse_args():
    parser = argparse.ArgumentParser(description="Run an ETL batch job")

    # CLI args take precedence; env is the fallback; defaults are last.
    parser.add_argument("--job", default=os.getenv("ETL_JOB", "daily_orders"))
    parser.add_argument("--run-date", default=os.getenv("RUN_DATE"))
    parser.add_argument("--start", default=os.getenv("RUN_START"))
    parser.add_argument("--end", default=os.getenv("RUN_END"))
    parser.add_argument("--batch-size", type=int,
                        default=int(os.getenv("BATCH_SIZE", "500")))
    parser.add_argument("--log-level", default=os.getenv("LOG_LEVEL", "INFO"))

    args = parser.parse_args()

    if not args.run_date and not (args.start and args.end):
        parser.error("provide --run-date, or both --start and --end")
    if args.batch_size <= 0:
        parser.error("--batch-size must be positive")
    return args

def main() -> int:
    args = parse_args()
    # Never log secrets; log the resolved non-sensitive parameters.
    print(f"Resolved parameters: job={args.job} run_date={args.run_date} "
          f"start={args.start} end={args.end} batch_size={args.batch_size}")
    # extract -> transform -> load
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

`parser.error` exits with code 2, which Kubernetes treats as a failure and retries up to `backoffLimit`.

### 2. Passing per-run values as args

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: etl-daily-2025-01-01
spec:
  backoffLimit: 2
  activeDeadlineSeconds: 3600
  ttlSecondsAfterFinished: 86400
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: etl
          image: registry.example.com/etl:1.4.2
          args:
            - "--job"
            - "daily_orders"
            - "--run-date"
            - "2025-01-01"
            - "--batch-size"
            - "500"
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
```

Args are passed verbatim to `ENTRYPOINT`. No `command` field — the image owns the entrypoint.

### 3. Injecting shared defaults from a ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: etl-config
data:
  LOG_LEVEL: "INFO"
  BATCH_SIZE: "500"
  OUTPUT_BUCKET: "s3://example-etl-output"
```

Reference individual keys explicitly:

```yaml
containers:
  - name: etl
    image: registry.example.com/etl:1.4.2
    args: ["--job", "daily_orders", "--run-date", "2025-01-01"]
    env:
      - name: LOG_LEVEL
        valueFrom:
          configMapKeyRef:
            name: etl-config
            key: LOG_LEVEL
      - name: OUTPUT_BUCKET
        valueFrom:
          configMapKeyRef:
            name: etl-config
            key: OUTPUT_BUCKET
```

Or inject every key at once:

```yaml
    envFrom:
      - configMapRef:
          name: etl-config
```

`envFrom` is shorter but less explicit — a new key added to the ConfigMap silently becomes an env var in every Job that references it.

### 4. Injecting credentials from a Secret

```yaml
containers:
  - name: etl
    image: registry.example.com/etl:1.4.2
    args: ["--job", "daily_orders", "--run-date", "2025-01-01"]
    env:
      - name: DB_PASSWORD
        valueFrom:
          secretKeyRef:
            name: etl-secrets
            key: db-password
      - name: API_TOKEN
        valueFrom:
          secretKeyRef:
            name: etl-secrets
            key: api-token
```

The Secret must exist in the same namespace before the Job starts.

### 5. Mounting a structured config file

For YAML/JSON config larger than a few keys, mount a ConfigMap as a file:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: etl-job-config
data:
  config.yaml: |
    source:
      type: postgres
      schema: orders
    transform:
      dedupe: true
      drop_nulls: ["customer_id"]
    sink:
      format: parquet
      partition_by: ["run_date"]
```

```yaml
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: etl
          image: registry.example.com/etl:1.4.2
          args: ["--job", "daily_orders", "--run-date", "2025-01-01",
                 "--config", "/etc/etl/config.yaml"]
          volumeMounts:
            - name: job-config
              mountPath: /etc/etl
              readOnly: true
      volumes:
        - name: job-config
          configMap:
            name: etl-job-config
```

To mount a single file without replacing the directory contents, use `subPath`:

```yaml
volumeMounts:
  - name: job-config
    mountPath: /etc/etl/config.yaml
    subPath: config.yaml
    readOnly: true
```

### 6. Downward API for Pod metadata

Useful for correlating logs with the Job and for generating a unique run identifier:

```yaml
containers:
  - name: etl
    image: registry.example.com/etl:1.4.2
    args: ["--job", "daily_orders", "--run-date", "2025-01-01"]
    env:
      - name: POD_NAME
        valueFrom:
          fieldRef:
            fieldPath: metadata.name
      - name: POD_NAMESPACE
        valueFrom:
          fieldRef:
            fieldPath: metadata.namespace
      - name: NODE_NAME
        valueFrom:
          fieldRef:
            fieldPath: spec.nodeName
      - name: JOB_NAME
        valueFrom:
          fieldRef:
            fieldPath: metadata.labels['job-name']
```

The `JOB_NAME` field requires the label to exist — it does on Pods created by a Job.

### 7. `$(VAR)` expansion in args

Kubernetes expands `$(VAR)` in `command` and `args` using env vars defined in the same container:

```yaml
containers:
  - name: etl
    image: registry.example.com/etl:1.4.2
    env:
      - name: RUN_DATE
        value: "2025-01-01"
      - name: OUTPUT_PATH
        value: "s3://example-etl-output/daily_orders"
    args:
      - "--job"
      - "daily_orders"
      - "--run-date"
      - "$(RUN_DATE)"
      - "--output"
      - "$(OUTPUT_PATH)/$(RUN_DATE)"
```

This avoids duplicating the date literal in `env` and `args`. Expansion happens before the container starts and only applies to vars defined in the same container.

### 8. CronJob with a derived run date

CronJob manifests cannot template the schedule into args. Derive the date inside the container:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: etl-daily
spec:
  schedule: "0 2 * * *"
  timeZone: "UTC"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 600
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: etl
              image: registry.example.com/etl:1.4.2
              env:
                - name: TZ
                  value: "UTC"
                - name: ETL_JOB
                  value: "daily_orders"
                - name: RUN_MODE
                  value: "yesterday"
              # No --run-date arg: the entrypoint derives it from RUN_MODE and TZ.
              resources:
                requests:
                  cpu: 250m
                  memory: 512Mi
                limits:
                  cpu: "1"
                  memory: 1Gi
```

In the entrypoint, resolve `RUN_MODE=yesterday` to a concrete date:

```python
from datetime import datetime, timedelta, timezone

def resolve_run_date(mode: str | None, explicit: str | None) -> str:
    if explicit:
        return explicit
    now = datetime.now(timezone.utc)
    if mode == "yesterday":
        return (now - timedelta(days=1)).strftime("%Y-%m-%d")
    if mode == "today":
        return now.strftime("%Y-%m-%d")
    raise ValueError(f"Unsupported RUN_MODE: {mode!r}")
```

Set `timeZone` on the CronJob and `TZ` in the container so the schedule and the derived date agree.

### 9. Manual run of a CronJob with a specific date

`kubectl create job --from=cronjob/...` clones the `jobTemplate` but does not let you override args. For backfills, use a separate Job manifest or generate one:

```bash
# Clone the CronJob's template to a file
kubectl get cronjob etl-daily -o yaml \
  | yq '.spec.jobTemplate' - > backfill-job.yaml
```

Then edit `backfill-job.yaml` to supply `--start` and `--end` and a unique name:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: etl-backfill-2024-01-01-to-2024-03-31
spec:
  backoffLimit: 1
  activeDeadlineSeconds: 86400
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: etl
          image: registry.example.com/etl:1.4.2
          args:
            - "--job"
            - "backfill"
            - "--start"
            - "2024-01-01"
            - "--end"
            - "2024-03-31"
            - "--batch-size"
            - "1000"
```

### 10. Inspect what was injected

```bash
# Job and Pod
kubectl get job etl-daily-2025-01-01
kubectl get pods -l job-name=etl-daily-2025-01-01

# Full Pod spec: args, env, valueFrom references, volumes
kubectl get pod <pod-name> -o yaml

# Effective args as Kubernetes resolved them
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[0].args}{"\n"}'

# Effective env as seen inside the running container
kubectl exec <pod-name> -- env | sort

# Effective env excluding values (names only, safe for sharing)
kubectl exec <pod-name> -- env | cut -d= -f1 | sort

# Read a mounted config file
kubectl exec <pod-name> -- cat /etc/etl/config.yaml

# Logs (resolved parameters are logged at startup by the entrypoint)
kubectl logs -l job-name=etl-daily-2025-01-01
```

`kubectl exec` requires the Pod to still be running. For completed Jobs, inspect the Pod spec (`kubectl get pod -o yaml`) — the injected args and env references remain visible.

### 11. Validate configuration with a dry run

```bash
# Client-side validation of the manifest
kubectl apply --dry-run=client -f job.yaml

# Server-side validation: catches missing ConfigMap/Secret references
kubectl apply --dry-run=server -f job.yaml
```

Server-side dry run is the one that flags a missing `configMapKeyRef` or `secretKeyRef` before the Job is created.

### 12. Immutable ConfigMaps for versioned config

Prevent accidental edits to a shared config that running and future Jobs depend on:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: etl-config-v3
immutable: true
data:
  LOG_LEVEL: "INFO"
  BATCH_SIZE: "500"
```

To change config, create `etl-config-v4` and update the Job's `valueFrom` reference. The version in the name makes the change visible in manifests and in `kubectl describe`.

## Common failures & fixes

- **ConfigMap or Secret change does not reach a running Job**
  - Cause: `env` and `envFrom` values are snapshots taken at container start. Editing the source does not update a running container.
  - Fix: Restart the Job (delete and recreate) to pick up new env values. For volume-mounted ConfigMaps, the file eventually syncs, but the process must re-read it.

- **`CreateContainerConfigError`: ConfigMap or Secret not found**
  - Cause: The referenced object does not exist in the same namespace, or the name is misspelled.
  - Fix: `kubectl get configmap,secret -n <namespace>` and compare with the manifest's `name` fields.

- **`CreateContainerConfigError`: key not found**
  - Cause: The `configMapKeyRef.key` or `secretKeyRef.key` does not exist in the referenced object.
  - Fix: Inspect the object with `kubectl describe configmap <name>` or `kubectl get secret <name> -o jsonpath='{.data}' | jq 'keys'` (base64-encoded). Match the key exactly.

- **Args are ignored; the container runs with defaults**
  - Cause: The manifest sets `command`, which overrides the image `ENTRYPOINT` and bypasses the parameter interface. Or `args` are placed under the wrong field.
  - Fix: Remove `command` and use `args`. Confirm the image's `ENTRYPOINT` with `docker inspect --format '{{.Config.Entrypoint}}' <image>`.

- **`$(VAR)` in args expands to the literal string**
  - Cause: The referenced env var is not defined in the same container, or the syntax is wrong (`${VAR}` is not supported; Kubernetes uses `$(VAR)`).
  - Fix: Define the env var in the same container's `env` list. Check for typos in the variable name.

- **Run date is off by one day in a CronJob**
  - Cause: The container's `TZ` does not match the CronJob's `timeZone`, or the date derivation uses local time while the schedule uses UTC.
  - Fix: Set `timeZone` on the CronJob and `TZ` in the container to the same value. Derive the date explicitly in that timezone.

- **Backfill job re-runs the same day's work**
  - Cause: The entrypoint ignores `--start`/`--end` and falls back to "yesterday".
  - Fix: Validate that `--start`/`--end` take precedence over `RUN_MODE`. Log the resolved range at startup. Use a unique Job name (`etl-backfill-<start>-to-<end>`).

- **Secret value appears in `kubectl describe pod` or logs**
  - Cause: The credential was passed as a literal `env` value, an `arg`, or logged by the application.
  - Fix: Move it to `secretKeyRef` or a mounted Secret file. Remove any `print(os.environ)` or request logging that includes headers. Rotate the exposed credential.

- **`envFrom` collides with a reserved variable name**
  - Cause: A ConfigMap key matches a name the runtime or application treats specially (for example `PATH`, `PYTHONPATH`).
  - Fix: Use explicit `env.valueFrom` for critical variables instead of `envFrom`. Rename colliding keys in the ConfigMap.

- **ConfigMap too large to apply**
  - Cause: ConfigMap data exceeds the 1 MiB etcd limit.
  - Fix: Move large configs to object storage, a PVC, or a smaller ConfigMap plus a mounted file. Keep ConfigMaps for small, structured settings.

- **Mounted ConfigMap replaced the whole directory**
  - Cause: A volume mounted at `/app` overwrote the application code that was baked into the image at that path.
  - Fix: Mount config at a dedicated path (for example `/etc/etl`), or use `subPath` to mount a single file.

- **`subPath` mount does not update when the ConfigMap changes**
  - Cause: `subPath` mounts are not updated by the kubelet's ConfigMap sync.
  - Fix: For batch Jobs that read config once at startup, this is fine. For long-running containers, mount the whole directory instead of `subPath`.

- **Downward API `metadata.labels['job-name']` is empty**
  - Cause: The Pod does not carry that label — it is only set on Pods created by a Job controller.
  - Fix: Confirm the Pod is Job-managed (`kubectl get pod <name> --show-labels`). For non-Job Pods, set the label explicitly or use `metadata.name`.

- **Job retries reuse the same `--run-date` and duplicate output**
  - Cause: Retries are intentional — the same parameters are re-run up to `backoffLimit` times. Non-idempotent writes produce duplicates or partial output.
  - Fix: Make writes idempotent: partition output by `run_date`, use atomic rename, or upsert on a natural key. Alternatively, set `backoffLimit: 0` and rely on alerting.

- **Two Jobs run concurrently with the same parameters**
  - Cause: A manual run overlaps with a scheduled CronJob run, or `concurrencyPolicy: Allow` permits overlap.
  - Fix: Set `concurrencyPolicy: Forbid` on the CronJob. Use unique Job names (include the run date and a suffix). Guard writes with a run-date-based lock or existence check.

- **Application reads the wrong config file**
  - Cause: The config path in `args` does not match the `mountPath`, or the volume mounts at a parent directory that shadows the expected path.
  - Fix: Inspect the Pod spec's `volumeMounts` and the entrypoint's `--config` argument. Verify with `kubectl exec <pod> -- cat <path>`.

## References

- [Kubernetes documentation: Define Environment Variables for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/)
- [Kubernetes documentation: Define Command and Arguments](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)
- [Kubernetes documentation: Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
- [Kubernetes documentation: Managing Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes documentation: Expose Pod Information to Containers Through Environment Variables](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)
- [Kubernetes documentation: Downward API](https://kubernetes.io/docs/concepts/workloads/pods/downward-api/)
- [Kubernetes documentation: Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [Kubernetes documentation: CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [The Twelve-Factor App: Config](https://12factor.net/config)
