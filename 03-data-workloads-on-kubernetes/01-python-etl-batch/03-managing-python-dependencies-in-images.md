# Managing Python Dependencies in Images

> Phase 3 — Data workloads on Kubernetes › Python ETL batch

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Managing Python dependencies in images** means making the set of Python packages inside a container image **explicit, reproducible, minimal, and auditable** — so the same image behaves identically on a laptop, in CI, and on a Kubernetes node, and so you can answer "what is actually installed in this image, and is any of it vulnerable?" without guessing.

It is not just "run `pip install` in a Dockerfile." It is four coupled decisions:

- **Base image:** Which Python runtime and C library does the image carry?
- **Resolution and locking:** How are package versions chosen, and are they pinned?
- **Layer and cache design:** Which layers change when dependencies change vs. when code changes?
- **Runtime surface:** What is present in the final image that does *not* need to be there?

For a reusable ETL image, the goal is that a rebuild weeks later produces the *same* dependency set, and that a dependency CVE can be traced to an image tag and patched with a deliberate rebuild.

The relationship looks like this:

```text
pyproject.toml / requirements.in   (declared, human-edited)
            │
            │ lock (uv lock / poetry lock / pip-compile)
            v
lock file (uv.lock / poetry.lock / requirements.txt)   (resolved, committed)
            │
            │ build
            v
Builder stage ── install deps ──► virtualenv / wheels
            │
            │ copy only the venv
            v
Runtime stage (slim base, no compilers, non-root)
            │
            │ scan (pip-audit / Trivy)
            v
Image tag (immutable, pushed to registry)
```

The lock file is the contract. The image is a materialization of that contract on a specific base image.

### How dependency management in images works

1. The project declares direct dependencies in `pyproject.toml` or `requirements.in`; a lock file pins the full resolved graph (direct + transitive) with hashes or exact versions.
2. A **multi-stage Dockerfile** installs dependencies in a builder stage — where compilers and build headers are available — and copies only the resulting virtual environment or wheels into a slim runtime stage.
3. Dependency files are copied **before** application source, so the install layer stays cached when only code changes.
4. The runtime stage uses a **slim** (glibc) base image, a non-root user, and no package manager or compiler.
5. Before the image is pushed, `pip-audit` checks the locked dependency set for known CVEs, and `Trivy` scans the final image for vulnerabilities in Python packages *and* OS packages.
6. On Kubernetes, the **image tag is immutable** and referenced by Job/CronJob manifests; dependency changes require a new tag, not a mutable `latest`.

### Base image choices

| Base image | Approx. size | libc | Best for | Main risk |
|---|---|---|---|---|
| `python:3.12` (full) | ~1 GB | glibc | Builder stage only | Far too large for runtime |
| `python:3.12-slim` | ~150 MB | glibc | **Default runtime choice** | Nothing significant; prebuilt wheels work |
| `python:3.12-alpine` | ~55 MB | musl | Pure-Python, size-critical | Native wheels (numpy, pandas, scipy) break or compile from source |
| `gcr.io/distroless/python3` | ~50 MB | glibc | Minimal production runtime | No shell, no `pip`, harder to debug |

The Alpine trade-off is real but asymmetric: Alpine images are smaller, yet musl libc forces source compilation for many scientific and database packages, and the musl allocator can be slower under multithreaded Python workloads. The size win is often erased by the build tools you then need to install. **Slim with glibc is the safe default for data engineering images**; distroless is the next step when you want to remove the shell and package manager from runtime entirely.

### Dependency tools compared

| Tool | Lock file | Reproducibility | Speed | Notes |
|---|---|---|---|---|
| `pip` + `requirements.txt` | None (unless you freeze) | Weak — transitive versions float | Baseline | `pip freeze` is a snapshot, not a resolver |
| `pip-tools` | `requirements.txt` generated from `.in` | Good | Moderate | Familiar; requires managing multiple `.in` files |
| `poetry` | `poetry.lock` | Good — cross-platform | Slower resolver | Mature; non-standard lock format |
| `uv` | `uv.lock` | Good — cross-platform | Fastest (Rust) | Replaces pip/venv/pip-tools; `uv sync --frozen` in Docker |

For a Kubernetes ETL image, the important property is **a committed lock file and a frozen install in the Dockerfile**. Whether the lock comes from `uv`, `poetry`, or `pip-tools` matters less than the discipline of committing it and using `--frozen` / `--no-dev` in the build.

## Key points

- **Commit the lock file; install from it with `--frozen` or equivalent.** An unpinned `pip install -r requirements.txt` that only lists direct dependencies resolves transitive packages at build time, so two builds of the same commit can differ.
- **Separate "declared" from "resolved".** Edit `pyproject.toml` or `requirements.in`; let the lock tool write the resolved file; never hand-edit the lock.
- **Dependency files before source code.** Copy only the manifest/lock first, install, *then* copy `src/`. This is the single highest-impact cache optimization — a source change should not reinstall dependencies.
- **Use a multi-stage build.** Install in a builder stage that has compilers; copy only the virtualenv or wheels into a `-slim` runtime stage. This typically cuts image size by ~80% and removes the compiler toolchain from the attack surface.
- **Do not use Alpine for data/scientific Python unless you have verified every wheel.** musl libc breaks prebuilt wheels for numpy, pandas, and scipy, forcing source builds and often producing a *larger* final image than slim.
- **Both stages must share the Python version.** Copying a virtualenv built on 3.12 into a 3.13 runtime produces subtle failures (ABI, bytecode). Pin `PYTHON_VERSION` once and use it in both `FROM` lines.
- **Set `PYTHONDONTWRITEBYTECODE=1` and `PYTHONUNBUFFERED=1`.** The first avoids `.pyc` files that add size and can mask bind-mount issues; the second makes `kubectl logs` show output promptly.
- **`pip install --no-cache-dir` in the final image layer.** The pip cache is build-time state and should not be baked into the runtime image.
- **Use BuildKit cache mounts for the *build* cache.** `RUN --mount=type=cache,target=/root/.cache/pip` (or `.../uv`) keeps downloaded packages across builds without putting them in the final image.
- **`uv sync --frozen --no-dev` in the builder stage.** `--frozen` means "fail if the lock file is out of date," which is exactly what you want in CI. `--no-dev` keeps test and lint tools out of the runtime image.
- **Non-root user in the runtime stage.** Create a fixed UID (for example `10001`) and `USER` it. Match with `securityContext.runAsUser`/`fsGroup` on the Pod when mounting volumes.
- **Distroless when you need the smallest surface.** No shell, no package manager — which also means no `kubectl exec` shell for debugging. Keep a debug variant image for troubleshooting.
- **Scan dependencies, not just the image.** `pip-audit` checks the locked Python dependency set for known CVEs; `Trivy` scans the final image for Python *and* OS package vulnerabilities. Run both as CI gates, not as periodic reports.
- **`pip-audit` must run on the same Python version the lock was compiled for.** A version mismatch can make `pip-audit` fail during resolution and be misreported as a vulnerability.
- **Treat `CRITICAL` findings as a CI block, `HIGH` as a warning to fix soon.** The gate should fail the build, not produce a dashboard nobody reads.
- **Rebuild on a schedule even without code changes.** Base images and OS packages accumulate CVEs; a monthly rebuild picks up patched `-slim` layers. Dependency lock refresh is a separate, deliberate act.
- **Image tag = lock file + base image + build.** Use a git SHA or semver tag. `latest` makes it impossible to know which dependency set is running and breaks rollback.
- **`.dockerignore` is part of dependency hygiene.** Exclude `.git`, `.venv`, `__pycache__`, `.env`, `dist/`, `build/`. A stale `.env` copied into the image is a credential leak; a local `.venv` changes the build context checksum and invalidates caches.
- **Do not install packages at container start.** No `pip install` in the entrypoint. The image must work offline once pulled; runtime installs make startup non-deterministic and violate immutable-image practice.
- **Split requirements only when it buys something.** Separating rarely-changing core dependencies from frequently-changing business dependencies can keep the core install layer cached, but adds files to maintain. Worth it for large images with a stable scientific stack and volatile application deps.
- **The lock file and image tag should be correlated in CI output.** Record the resolved `uv.lock`/`poetry.lock` hash and the built image digest together, so a CVE in a package can be traced to which images contain it.

## Commands / manifests

### 1. Project layout for a locked, containerized ETL image

```text
etl-project/
├── pyproject.toml          # declared dependencies
├── uv.lock                 # resolved, committed lock file
├── Dockerfile
├── .dockerignore
├── src/etl/...
└── k8s/job.yaml
```

With `uv`, generate and update the lock locally, then commit it:

```bash
uv lock                    # resolve and write uv.lock
uv sync --frozen --no-dev  # install exactly the lock, runtime deps only
```

### 2. Multi-stage Dockerfile with uv (recommended pattern)

```dockerfile
# syntax=docker/dockerfile:1

ARG PYTHON_VERSION=3.12

# ---------- Builder stage ----------
FROM python:${PYTHON_VERSION}-slim AS builder
WORKDIR /app

# Install uv (fast, lock-aware resolver)
RUN pip install --no-cache-dir uv

# Copy ONLY dependency manifests first — cache boundary
COPY pyproject.toml uv.lock ./

# Install exactly the lock; exclude dev dependencies
RUN uv sync --frozen --no-dev

# Now copy application source — source changes won't bust the dep layer
COPY src/ ./src/

# ---------- Runtime stage ----------
FROM python:${PYTHON_VERSION}-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"

WORKDIR /app

# Runtime OS library only if needed (e.g. libpq for Postgres)
RUN apt-get update && apt-get install -y --no-install-recommends libpq5 \
    && rm -rf /var/lib/apt/lists/*

# Non-root user with fixed UID
RUN addgroup --gid 10001 appgroup \
    && adduser --uid 10001 --gid 10001 --disabled-password appuser

# Copy only the virtualenv and source from the builder
COPY --from=builder --chown=appuser:appgroup /app/.venv /app/.venv
COPY --from=builder --chown=appuser:appgroup /app/src /app/src
COPY --chown=appuser:appgroup pyproject.toml /app/pyproject.toml

USER 10001

ENTRYPOINT ["python", "-m", "etl.main"]
```

Two details that matter:

- `ARG PYTHON_VERSION` is declared **before the first `FROM`** and reused in both stages, so the virtualenv is never copied across a Python-version boundary.
- `COPY pyproject.toml uv.lock ./` before `COPY src/` is the cache boundary. Editing `src/etl/transform.py` reuses the cached `uv sync` layer.

### 3. Same pattern with pip-tools

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt ./
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir --no-index --find-links=/wheels /wheels/* \
    && rm -rf /wheels
COPY src/ ./src/
RUN useradd --uid 10001 --create-home etl
USER 10001
ENTRYPOINT ["python", "-m", "etl.main"]
```

Building wheels in the builder stage and installing them offline in runtime means the runtime stage never needs a compiler or network access at build time.

### 4. BuildKit cache mounts for faster rebuilds

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS builder
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv \
    pip install --no-cache-dir uv && \
    uv sync --frozen --no-dev
```

The cache mount persists downloaded packages across builds on the same builder **without** adding them to any image layer. It is complementary to layer ordering, not a replacement for it.

### 5. `.dockerignore` for dependency hygiene

```text
.git
.venv
__pycache__
*.pyc
.pytest_cache
.mypy_cache
.env
dist/
build/
*.egg-info/
k8s/
tests/
*.md
```

Excluding `.git` and `.venv` keeps the build context small and prevents cache invalidation from files that have nothing to do with the image.

### 6. Build, tag, and verify the dependency set

```bash
# Build with an immutable tag
TAG=$(git rev-parse --short HEAD)
docker build -t registry.example.com/etl:$TAG .

# Confirm the lock file was used and dev deps are absent
docker run --rm registry.example.com/etl:$TAG python -m pip list

# Check that no compiler toolchain leaked into runtime
docker run --rm registry.example.com/etl:$TAG sh -c 'command -v gcc || echo "no gcc"'
```

If `gcc` is present, the multi-stage boundary is leaking or the runtime stage installed build tools.

### 7. Scan dependencies before the image is published

```bash
# 1) Dependency CVE audit against the locked set
pip-audit -r requirements.txt
# or, for a uv/poetry project:
uv export --frozen --no-dev | pip-audit -r /dev/stdin

# 2) Full image scan: Python packages + OS packages
trivy image --severity CRITICAL,HIGH registry.example.com/etl:$TAG

# 3) Fail the build on CRITICAL
trivy image --severity CRITICAL --exit-code 1 registry.example.com/etl:$TAG
```

`pip-audit` answers "are any pinned Python packages known-vulnerable?"; `Trivy` answers "does the *whole image*, including the base OS, have known-vulnerable components?" Both gates are needed because a clean `pip-audit` says nothing about the `-slim` base image's OS packages.

### 8. CI gate sequence

```text
lock check (uv lock --check)
        │
        ▼
build image (multi-stage, immutable tag)
        │
        ▼
pip-audit (locked dependencies)     Trivy (image: Python + OS)
        │                                   │
        └──────────────┬────────────────────┘
                       ▼
        push only if both pass
```

Running `pip-audit` and `Trivy` in parallel after the build, and pushing only on a clean result, ensures a vulnerable image never reaches the registry.

### 9. Inspect what is actually in the image

```bash
# Installed Python packages with versions
docker run --rm <image> python -m pip list --format=freeze

# Image layers and sizes — find the fat layer
docker history <image>

# Confirm non-root user
docker run --rm <image> id

# Confirm the entrypoint did not get overridden
docker inspect --format '{{.Config.Entrypoint}}' <image>
```

`docker history` is the fastest way to see whether the dependency layer is the large one and whether a builder-stage artifact accidentally landed in runtime.

### 10. Kubernetes Job referencing the scanned image

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: etl-daily-2025-01-01
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: etl
          image: registry.example.com/etl:1.4.2   # immutable tag
          args: ["--job", "daily_orders", "--run-date", "2025-01-01"]
          securityContext:
            runAsUser: 10001
            runAsGroup: 10001
            runAsNonRoot: true
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
```

The `runAsUser` matches the `USER` in the Dockerfile. A mismatch is the usual cause of `Permission denied` when the job writes to a mounted volume.

## Common failures & fixes

- **Two builds of the same commit produce different packages**
  - Cause: The Dockerfile installs from an unpinned `requirements.txt` (only direct deps), so transitive versions resolve differently over time.
  - Fix: Commit the lock file and install with `uv sync --frozen`, `poetry install --no-dev` against `poetry.lock`, or `pip install -r requirements.txt` where `requirements.txt` is generated by `pip-compile`.

- **`uv sync --frozen` fails with "lock file is out of date"**
  - Cause: `pyproject.toml` changed without regenerating `uv.lock`.
  - Fix: Run `uv lock` locally, commit the updated lock, rebuild. This failure is the gate working as intended.

- **Rebuild after a one-line code change takes minutes**
  - Cause: `COPY . .` appears before the dependency install, so every source change invalidates the install layer.
  - Fix: Copy only `pyproject.toml` / lock (or `requirements.txt`) first, install, then `COPY src/`. Confirm in the build log that the install layer shows `CACHED`.

- **Image is ~1 GB despite a slim base**
  - Cause: Build tools (`gcc`, `build-essential`, headers) were installed in the same stage as runtime, or `pip` cache / wheels were left in the final layer.
  - Fix: Use a multi-stage build; install build tools only in the builder; copy only the virtualenv or wheels to runtime; use `--no-cache-dir`.

- **`ModuleNotFoundError` at runtime but the package is in the lock file**
  - Cause: The virtualenv was copied from a builder stage running a different Python minor version than runtime, or `PATH` does not include the venv's `bin`.
  - Fix: Share a single `ARG PYTHON_VERSION` across both `FROM` lines; set `ENV PATH="/app/.venv/bin:$PATH"`.

- **Native package (numpy, pandas, psycopg2) fails to import or build on Alpine**
  - Cause: musl libc is incompatible with glibc-built manylinux wheels; the package compiles from source, often failing or producing a huge image.
  - Fix: Switch the runtime and builder base to `-slim` (glibc). Rebuild and confirm the wheel installs without compilation.

- **`exec format error` on Kubernetes nodes**
  - Cause: Image was built on `arm64` (e.g. Apple Silicon) but scheduled on `amd64` nodes.
  - Fix: `docker buildx build --platform linux/amd64 ...` or publish a multi-arch manifest.

- **`pip-audit` reports a vulnerability that was already upgraded**
  - Cause: `pip-audit` is scanning a stale `requirements.txt` or a different lock than the one used in the build.
  - Fix: Audit the same file the Dockerfile installs from. For `uv`, export from the lock (`uv export --frozen --no-dev`) and audit that output.

- **`pip-audit` fails with a resolution error that looks like a vulnerability report**
  - Cause: `pip-audit` is running under a Python version incompatible with the lock (e.g. lock compiled for 3.13, audited on 3.12).
  - Fix: Run `pip-audit` with the same Python version as the build stage; align CI's Python version with the image's `ARG PYTHON_VERSION`.

- **`Trivy` finds `CRITICAL` OS-package CVEs but Python dependencies are clean**
  - Cause: The `-slim` base image has unpatched OS packages; Python-level scanning alone will not catch this.
  - Fix: Rebuild on a newer `python:3.12-slim` digest (base images receive security updates); add a scheduled rebuild. If the CVE is unfixable in the base, consider distroless or a minimal alternative.

- **Secret or `.env` file ends up in the image**
  - Cause: `.env` was not in `.dockerignore` and `COPY . .` brought it in; or a credential was passed as a build `ARG`.
  - Fix: Add `.env` and credential files to `.dockerignore`; never pass secrets as build args (they are recorded in image history). Inject at runtime via `secretKeyRef`.

- **Image works locally but `kubectl exec` shows different packages**
  - Cause: A different tag was deployed, or the Job manifest references `:latest` and a newer push changed what that resolves to.
  - Fix: Pin immutable tags in manifests; compare the image digest in the Pod spec (`kubectl get pod -o jsonpath='{..imageID}'`) with the CI build record.

- **Non-root user gets `Permission denied` writing to a mounted PVC**
  - Cause: The container's `UID` does not match the volume's ownership, or the storage driver requires `fsGroup`.
  - Fix: Set `securityContext.runAsUser`/`runAsGroup` to the Dockerfile's `USER` UID, and `fsGroup` to the volume's group where the driver supports it.

- **Build cache is invalidated on every CI run**
  - Cause: CI uses an ephemeral builder with no cache export, or a `RUN` step embeds a timestamp (`date`, `uuidgen`) or fetches `latest` from the network.
  - Fix: Use BuildKit registry cache (`--cache-from type=registry` / `--cache-to`) in CI; move timestamp-dependent commands to the final layer or pass them as build args.

## References

- [Docker documentation: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker documentation: Optimize build cache](https://docs.docker.com/build/cache/optimize/)
- [Docker documentation: BuildKit cache mounts](https://docs.docker.com/build/cache/backends/)
- [uv documentation: Using uv in Docker](https://docs.astral.sh/uv/guides/integration/docker/)
- [pip-tools documentation](https://pip-tools.readthedocs.io/)
- [Poetry documentation: Basic usage](https://python-poetry.org/docs/basic-usage/)
- [pip-audit documentation](https://pypi.org/project/pip-audit/)
- [Trivy documentation: Image scanning](https://aquasecurity.github.io/trivy/latest/docs/scanner/vulnerability/)
- [Docker documentation: .dockerignore file](https://docs.docker.com/build/concepts/context/#dockerignore-files)
