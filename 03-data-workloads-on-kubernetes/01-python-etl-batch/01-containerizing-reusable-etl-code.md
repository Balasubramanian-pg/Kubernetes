# Containerizing Reusable ETL Code

> Phase 3 — Data workloads on Kubernetes › Python ETL batch

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Containerizing reusable ETL code** means packaging an ETL application — its Python code, dependencies, and runtime configuration — into a container image so that the *same* artifact can run locally, in CI, and on Kubernetes without modification.

The goal is not just "put Python in Docker." It is to separate **code** from **run-specific configuration**, so one image can execute many different batch runs: different dates, different source tables, different output paths, different batch sizes.

Think of it this way:

- **Image:** What code and dependencies are needed?
- **Entrypoint:** What command runs when the container starts?
- **Config:** What differs between runs (args, env vars, mounted files)?
- **Job / CronJob:** When and where does this run happen?

For example, a daily ETL job that extracts from an API, transforms records, and loads them into a warehouse should not require a rebuild for each run date. The image stays fixed; the run date is passed as an argument or environment variable.

The relationship looks like this:

```text
       Container Image (immutable)
   ┌──────────────────────────────────┐
   │  Python code + pinned deps       │
   │  ENTRYPOINT: python -m etl.main  │
   └──────────────────────────────────┘
                  │
      run with different config
                  │
    ┌─────────────┼─────────────┐
    v             v             v
 local docker   CI smoke test   Kubernetes Job
 (dev machine)  (same image)    (same image + args/env)
```

The same image should behave identically in all three places; only the configuration supplied at run time changes.

### How containerizing reusable ETL code works

1. The ETL project is structured with a clear entrypoint (for example `python -m etl.main`) and dependencies declared in a lockfile.
2. A `Dockerfile` builds the image in stages: install dependencies in a builder stage, copy only the virtual environment and application code into a slim runtime stage.
3. The image is built, tagged immutably (for example with the git commit SHA), and pushed to a registry.
4. Locally, the image is run with `docker run` and environment variables or arguments that select the run configuration.
5. In CI, the same image is built, tested, and scanned; tests run against the image, not just the source tree.
6. On Kubernetes, a `Job` or `CronJob` references the image and supplies per-run arguments and environment variables from ConfigMaps and Secrets.
7. The container writes logs to stdout/stderr and exits with a non-zero code on failure, so Kubernetes can retry or alert.

### Image vs Job vs Config

| Feature | Container image | Kubernetes Job | Config (args / env / ConfigMap) |
|---|---|---|---|
| Purpose | Packages code and dependencies | Runs the container to completion | Supplies per-run differences |
| Created by | Developer / CI pipeline | Developer, operator, or CronJob | Developer / operator |
| Scope | Registry artifact | Namespaced | Namespaced |
| Changes per run | No — immutable tag | Yes — new Job name | Yes — run date, batch size, credentials |
| Lifecycle | Built once, pulled many times | Created, runs, completes or fails | Updated independently |
| Failure handling | N/A | Retries via `backoffLimit` | N/A |
| Secrets | Must never be baked in | References Secrets | Mounted or injected at run time |

An image should be **immutable**: the same tag always resolves to the same bytes. If you need to change behavior, build a new image with a new tag.

### Reusable patterns

**One image, many jobs**

A single image can serve multiple ETL jobs if the entrypoint is parameterized:

```text
etl:1.4.2  --job daily_orders   --run-date 2025-01-01
etl:1.4.2  --job hourly_events  --run-date 2025-01-01T14:00
etl:1.4.2  --job backfill       --start 2024-01-01 --end 2024-12-31
```

**Configuration precedence**

A predictable order makes debugging easier:

```text
CLI args  >  environment variables  >  config file  >  code defaults
```

Document this order in the project README so operators know where to set values.

**Idempotent and resumable runs**

Batch jobs get retried. Writes should be safe to repeat — for example, write to a date-partitioned output path, use atomic rename, or upsert on a natural key.

**Ephemeral container filesystem**

Anything written outside a mounted volume disappears when the Pod exits. Intermediate data that must survive retries belongs on a PVC or in object storage.

## Key points

- **Image = code + dependencies; config = run-time inputs.** Never bake environment-specific values, credentials, or run dates into the image.
- **Immutable tags:** Use a git SHA or semantic version. Avoid `latest` in production — it makes rollbacks ambiguous and caching unreliable.
- **Deterministic dependencies:** Pin versions in `requirements.txt` or a lockfile (`poetry.lock`, `uv.lock`). Unpinned installs make builds non-reproducible.
- **Multi-stage builds:** Install dependencies in a builder stage, copy only the virtual environment and app code into a slim runtime image. Smaller images pull faster, which matters for short batch jobs.
- **Non-root user:** Create a dedicated user (for example UID `10001`) and set `USER` in the final stage. Match it with `runAsUser`/`fsGroup` on the Pod when mounting volumes.
- **No installs at runtime:** Do not run `pip install` in the entrypoint. The image must work offline once pulled.
- **Entrypoint discipline:** Use `ENTRYPOINT` for the command and let Kubernetes `args` supply parameters. This keeps the image reusable and the manifest declarative.
- **Logs to stdout/stderr:** Do not write log files inside the container. Set `PYTHONUNBUFFERED=1` so log lines appear promptly in `kubectl logs`.
- **Exit codes matter:** A Kubernetes `Job` retries on non-zero exit. Catch exceptions at the top level, log the error, and exit non-zero so the failure is visible.
- **Resource requests and limits:** Batch workloads are bursty. Set requests to what the job needs to be scheduled and limits to prevent a runaway transform from evicting neighbors. Too-low memory limits cause `OOMKilled` mid-shuffle.
- **Termination handling:** Handle `SIGTERM` gracefully and set `terminationGracePeriodSeconds` so in-flight writes can finish.
- **Architecture:** Images built on Apple Silicon (`arm64`) will fail on `amd64` nodes with `exec format error`. Build with `--platform linux/amd64` or a multi-arch builder.
- **Image pull secrets:** Private registries require `imagePullSecrets` on the Pod spec.
- **Local parity:** Running the same image locally with the same env vars is the fastest way to reproduce a cluster failure.
- **Testing:** Unit tests run in CI against the source; a smoke test should run the *built image* with a fixture and assert a successful exit.
- **Secrets:** Inject via `secretKeyRef` or mounted files. Never `COPY` a `.env` file into the image — it persists in image layers.
- **PVC for scratch space:** If the job needs local scratch, mount a PVC (see the PersistentVolumeClaims note) and clean up intermediate files explicitly.

## Commands / manifests

### 1. Recommended project layout

```text
etl-project/
├── Dockerfile
├── .dockerignore
├── requirements.txt          # or pyproject.toml + lockfile
├── src/
│   └── etl/
│       ├── __init__.py
│       ├── main.py           # entrypoint, argument parsing
│       ├── extract.py
│       ├── transform.py
│       └── load.py
├── tests/
└── k8s/
    ├── job.yaml
    ├── cronjob.yaml
    └── configmap.yaml
```

### 2. Multi-stage Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.12-slim AS builder
WORKDIR /build
ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1
COPY requirements.txt .
RUN python -m venv /venv \
    && /venv/bin/pip install --upgrade pip \
    && /venv/bin/pip install -r requirements.txt

FROM python:3.12-slim AS runtime
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PATH="/venv/bin:$PATH"

RUN useradd --create-home --uid 10001 etl
WORKDIR /app

COPY --from=builder /venv /venv
COPY src/ ./src/

USER 10001
ENTRYPOINT ["python", "-m", "etl.main"]
```

Notes:
- The builder stage holds the compiler toolchain; the runtime stage gets only the installed packages.
- `ENTRYPOINT` is the fixed command; parameters are passed via `args` at run time.

### 3. `.dockerignore`

```text
.git
.venv
__pycache__
*.pyc
.pytest_cache
.env
tests/
k8s/
*.md
```

Excluding `.env` and local virtual environments prevents secrets and bloat from entering the build context.

### 4. Make the entrypoint configurable

`src/etl/main.py` (sketch):

```python
import argparse
import os
import sys

def parse_args():
    parser = argparse.ArgumentParser(description="Run an ETL batch job")
    parser.add_argument("--job", default=os.getenv("ETL_JOB", "daily_orders"))
    parser.add_argument("--run-date", default=os.getenv("RUN_DATE"))
    parser.add_argument("--batch-size", type=int, default=int(os.getenv("BATCH_SIZE", "500")))
    return parser.parse_args()

def main() -> int:
    args = parse_args()
    if not args.run_date:
        print("ERROR: --run-date or RUN_DATE is required", file=sys.stderr)
        return 2
    print(f"Starting job={args.job} run_date={args.run_date} batch_size={args.batch_size}")
    # extract -> transform -> load
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

Returning a non-zero code on missing configuration gives Kubernetes a clear failure signal.

### 5. Build, tag, and push

```bash
# Local build for development
docker build -t etl:local .

# Show the entrypoint help to validate the image
docker run --rm etl:local --help

# Immutable tag based on git SHA
TAG=$(git rev-parse --short HEAD)
docker build -t registry.example.com/etl:$TAG .

# Build for cluster architecture explicitly
docker buildx build --platform linux/amd64 \
  -t registry.example.com/etl:$TAG --push .
```

### 6. Run locally with configuration

```bash
docker run --rm \
  -e RUN_DATE=2025-01-01 \
  -e LOG_LEVEL=INFO \
  -e DB_PASSWORD=dev-password \
  etl:local --job daily_orders --batch-size 500
```

Arguments after the image name are passed to `ENTRYPOINT`. Environment variables supply the rest.

### 7. Kubernetes Job manifest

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
          args: ["--job", "daily_orders", "--run-date", "2025-01-01", "--batch-size", "500"]
          env:
            - name: LOG_LEVEL
              value: INFO
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: etl-secrets
                  key: db-password
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
          volumeMounts:
            - name: scratch
              mountPath: /data
      volumes:
        - name: scratch
          persistentVolumeClaim:
            claimName: etl-scratch
```

Key fields:
- `restartPolicy: Never` — a failed Pod is replaced by a new Pod, which is the correct pattern for Jobs.
- `backoffLimit` — number of retries before the Job is marked failed.
- `activeDeadlineSeconds` — hard timeout so a hung job cannot run forever.
- `ttlSecondsAfterFinished` — automatic cleanup of completed Jobs.

### 8. CronJob for scheduled runs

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
              envFrom:
                - configMapRef:
                    name: etl-config
              env:
                - name: RUN_DATE
                  value: ""   # filled by the job logic from the schedule
              resources:
                requests:
                  cpu: 250m
                  memory: 512Mi
                limits:
                  cpu: "1"
                  memory: 1Gi
```

`concurrencyPolicy: Forbid` prevents overlapping runs if a job takes longer than the schedule interval. Pair this with idempotent writes so retries are safe.

### 9. ConfigMap for shared settings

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

Non-sensitive defaults live in the ConfigMap; credentials live in a Secret and are referenced with `secretKeyRef`.

### 10. Verify and debug the run

```bash
# Watch the Job
kubectl get jobs
kubectl describe job etl-daily-2025-01-01

# Find the Pod created by the Job
kubectl get pods -l job-name=etl-daily-2025-01-01

# Stream logs
kubectl logs -l job-name=etl-daily-2025-01-01 --follow

# Check exit status and events
kubectl describe pod <pod-name>

# Run the same image interactively for debugging
kubectl run etl-debug --rm -it --restart=Never \
  --image=registry.example.com/etl:1.4.2 \
  --env=RUN_DATE=2025-01-01 \
  -- --help
```

The debug Pod uses the same image and configuration path, which makes "works locally, fails in cluster" issues easier to isolate.

### 11. Reproduce the cluster run locally

```bash
# Pull the exact image the cluster uses
docker pull registry.example.com/etl:1.4.2

# Run with the same args and env as the Job
docker run --rm \
  -e LOG_LEVEL=INFO \
  -e DB_PASSWORD=dev-password \
  registry.example.com/etl:1.4.2 \
  --job daily_orders --run-date 2025-01-01 --batch-size 500
```

If this succeeds locally but fails in the cluster, the difference is in the cluster environment: missing Secret, network policy, service account permissions, resource limits, or volume mounts.

## Common failures & fixes

- **`ImagePullBackOff`**
  - Cause: Wrong tag, wrong registry, private registry without `imagePullSecrets`, or image built for a different architecture.
  - Fix: Check `kubectl describe pod <pod-name>` events. Verify the tag exists in the registry. Add `imagePullSecrets` to the Pod spec. Rebuild with `--platform linux/amd64` if nodes are amd64.

- **`exec format error`**
  - Cause: Image built for `arm64` (for example on Apple Silicon) but scheduled on `amd64` nodes.
  - Fix: Build with `docker buildx build --platform linux/amd64` or publish a multi-arch image.

- **`ModuleNotFoundError` at runtime**
  - Cause: Dependency installed in the builder stage but not copied into the runtime stage, or the virtual environment path is not on `PATH`.
  - Fix: Confirm `COPY --from=builder /venv /venv` and `PATH="/venv/bin:$PATH"`. Validate with `docker run --rm etl:local --help`.

- **Job fails immediately with a configuration error**
  - Cause: Missing required argument or environment variable (for example `RUN_DATE` is unset).
  - Fix: Check the entrypoint's argument and environment handling. Validate that the ConfigMap and Secret keys match the names referenced in the manifest.

- **Job succeeds but no output is visible**
  - Cause: The job wrote to the container filesystem, which is discarded when the Pod exits, or wrote to a path that is not the mounted volume.
  - Fix: Inspect the manifest's `volumeMounts` and the code's output path. Verify writes go to the mounted path (for example `/data`) or to object storage.

- **`OOMKilled` during transform**
  - Cause: Memory limit is below what the batch needs — common when loading a full partition into memory.
  - Fix: Increase `resources.limits.memory`, or refactor to stream/chunk data. Check `kubectl describe pod <pod-name>` for `OOMKilled` in the last state.

- **Job never completes**
  - Cause: No `activeDeadlineSeconds`, a hung network call, or an infinite retry loop inside the code.
  - Fix: Set `activeDeadlineSeconds`. Add timeouts to HTTP and database clients. Inspect logs for the last successful step.

- **`BackoffLimitExceeded`**
  - Cause: The job failed more times than `backoffLimit` allows. The underlying error is in the Pod logs.
  - Fix: Read the logs of the failed Pods (`kubectl logs <pod-name> --previous`). Fix the root cause, then delete and recreate the Job.

- **Duplicate or overlapping runs**
  - Cause: CronJob uses `concurrencyPolicy: Allow`, and a slow run overlaps the next schedule.
  - Fix: Set `concurrencyPolicy: Forbid`, make writes idempotent, and add a run-date-based lock or partition check.

- **Permission denied writing to a mounted volume**
  - Cause: The container runs as a non-root user whose UID/GID does not match the volume's ownership.
  - Fix: Set `securityContext.runAsUser`, `runAsGroup`, and `fsGroup` on the Pod to match the image user and the storage driver's expectations.

- **Secrets leaked in image layers**
  - Cause: A `.env` file or credential was copied into the image during build.
  - Fix: Remove the file, add it to `.dockerignore`, rebuild, and rotate the exposed credential. Inject secrets at run time via `secretKeyRef` or mounted files.

- **Slow job startup**
  - Cause: Large image, unpinned dependencies causing a full reinstall, or pulling from a distant registry.
  - Fix: Use multi-stage builds and slim base images. Pin dependencies. Consider a registry mirror or node image cache.

## References

- [Docker documentation: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker documentation: Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Kubernetes documentation: Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [Kubernetes documentation: CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [Kubernetes documentation: Configure Pods and Containers](https://kubernetes.io/docs/tasks/configure-pod-container/)
- [The Twelve-Factor App: Config](https://12factor.net/config)
- [The Twelve-Factor App: Build, release, run](https://12factor.net/build-release-run)
