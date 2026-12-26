# Cluster Mode vs Client Mode

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Cluster mode vs client mode** describes **where the Spark driver runs** relative to the Kubernetes cluster. It is the single most consequential deployment decision for a Spark job on Kubernetes, because it determines the job's failure domain, networking requirements, and operational model.

The executor side is identical in both modes: executors always run as Pods in the cluster. What changes is whether the **driver** — the process that holds the SparkContext, plans the DAG, and requests executor Pods — lives **inside** the cluster as a Pod (cluster mode) or **outside** it on the submission host (client mode).

Think of it this way:

- **Cluster mode:** `spark-submit` creates a **driver Pod**; the driver Pod creates executor Pods. The submission host's job ends after submission.
- **Client mode:** The driver runs **on the machine where you typed `spark-submit`** — a laptop, a CI runner, or a long-lived service Pod. That process creates executor Pods directly.
- **Failure domain:** In cluster mode, the driver's node is a failure domain. In client mode, the **submission host** is the failure domain.
- **Networking:** In client mode, executors must be able to dial **back** to the driver, which requires a routable hostname and port.

For example, the same job submitted two ways:

```text
Cluster mode:
  spark-submit (CI runner) ──creates──► Driver Pod ──creates──► Executor Pods
  CI runner exits after submission. Driver lives in the cluster.

Client mode:
  spark-submit (laptop) ──IS──► Driver process ──creates──► Executor Pods
  Laptop must stay alive and reachable for the job's entire duration.
```

### How the two modes work

**Cluster mode (default production pattern):**

1. `spark-submit` contacts the Kubernetes API and creates a **driver Pod**.
2. The driver Pod starts the SparkContext and, through the Kubernetes scheduler backend, creates **executor Pods**.
3. Executors connect to the driver **inside the cluster**; no external host is involved in the data path.
4. When the application completes, executor Pods terminate and are cleaned up; the driver Pod persists in `Completed` state with its logs until garbage collected or deleted.
5. The submission is **asynchronous** — the submitter gets a submission ID and can exit. Logs and status live in the cluster.

**Client mode (development / interactive pattern):**

1. `spark-submit` starts the **driver in the submitting process**. The SparkContext is bootstrapped locally with properties that cluster mode would otherwise set up automatically.
2. The driver process creates executor Pods via the Kubernetes API.
3. Executors must be able to **reach the driver over a hostname and port that is routable from the executors**. If the driver runs in a Pod, a **headless Service** provides that stable hostname.
4. Executor processes are expected to **exit when they cannot reach the driver**, so they do not consume cluster resources after the application ends.
5. If the submission host dies, the job fails — the driver's state is lost.

### Comparison table

| Dimension | Cluster mode | Client mode |
|---|---|---|
| **Driver location** | A Pod inside the cluster | Submission host (laptop, CI runner, or long-lived service Pod) |
| **Executor location** | Pods in the cluster | Pods in the cluster |
| **Failure domain** | Driver Pod's node | **Submission host** — if it dies, the job fails |
| **Driver networking** | Cluster-internal; executors reach it via Pod IP / service | Must be routable from executors; headless Service if driver is in a Pod |
| **Submission behavior** | Asynchronous; submitter can exit | Blocking — the submitter process **is** the driver and must stay alive |
| **Logs and status** | In the cluster (`kubectl logs`, driver Pod) | On the submission host's console, plus cluster-side executor logs |
| **Driver resource management** | Kubernetes schedules the driver Pod with requests/limits | Driver resources come from the submission host, not Kubernetes |
| **Driver cleanup / GC** | Driver Pod persists in `Completed` state | Executors may linger unless `spark.kubernetes.driver.pod.name` is set |
| **Authentication config prefix** | `spark.kubernetes.authenticate.driver.*` | `spark.kubernetes.authenticate.*` |
| **Typical use** | Production batch jobs; CI/CD pipelines; driver managed by Kubernetes | Development, debugging, `spark-shell`, interactive notebooks, long-lived submission services |

### When to use which

**Use cluster mode when:**

- The job is a **production batch ETL** that must survive the submitter disappearing.
- You want Kubernetes to **manage the driver's lifecycle** (scheduling, resource limits, node placement).
- The job runs from **CI/CD** or a scheduler that should not stay connected for hours.
- You want driver logs and status to live **in the cluster** for audit and debugging.

**Use client mode when:**

- You are **developing or debugging** interactively and want console output immediately.
- You run a **long-lived service** (a notebook server, a submission gateway, a Spark Connect server) that is itself the driver host.
- You need a **persistent driver process** that submits multiple jobs or serves interactive queries.
- You accept that the submission host is a **hard dependency** for the job's lifetime.

A common production anti-pattern is using client mode from a **CI runner or a developer laptop** for batch jobs. It works until the runner is preempted, the laptop sleeps, or the network drops — then the job fails mid-write.

### Client mode is not "unsupported" — but it has sharper edges

Client mode has been supported on Kubernetes since **Spark 2.4.0**. The edges are:

- **Connectivity is your responsibility.** The official docs state that in client mode "the user is responsible for setting up their own connectivity" — cluster mode sets this up for you.
- **Executor GC depends on `spark.kubernetes.driver.pod.name`.** If the driver runs in a Pod in client mode and this property is not set, executor Pods are not owned by the driver Pod and may remain in the cluster after the application exits.
- **Known driver-address bugs.** Wildcard bind addresses (`0.0.0.0`) combined with `spark.kubernetes.executor.useDriverPodIP=true` can produce executor URLs like `spark://CoarseGrainedScheduler@0.0.0.0:7078`, so executors fail to register. `spark.driver.host` must advertise a concrete, routable address.
- **Silent client-mode fallback.** Some submission layers default to client mode when `spark.submit.deployMode` is unset or misconfigured, producing misleading failures. Always set `--deploy-mode cluster` explicitly for batch jobs.
- **Missing ConfigMap permissions fail quietly in client mode.** If the driver ServiceAccount cannot create ConfigMaps, the driver may start but executor Pods terminate on creation and the driver does not create replacements.

### The driver Pod is not rescheduled like a Deployment

In cluster mode, the driver is a **Pod created directly**, not a Pod managed by a Deployment or ReplicaSet. Kubernetes does not automatically replace it if its node fails or it is evicted. This is true in **both** modes — client mode simply moves the single point of failure from a cluster node to the submission host.

The practical consequence: **cluster mode is more robust than client mode, but it is not "highly available."** If driver resilience matters, pair cluster mode with an operator or controller that recreates the driver, or accept the rerun cost and make writes idempotent.

## Key points

- **Cluster mode runs the driver as a Pod; client mode runs it on the submitter.** Executors always run as Pods in the cluster.
- **The default for `spark-submit` is `client`.** Always pass `--deploy-mode cluster` explicitly for production batch jobs to avoid an accidental client-mode submission.
- **Cluster mode is the production default.** It decouples the job from the submission host and lets Kubernetes manage the driver.
- **Client mode ties the job's lifetime to the submission host.** If the laptop sleeps, the CI runner is preempted, or the network drops, the job fails.
- **Executor networking is identical in both modes; driver networking is not.** In client mode, executors must be able to reach the driver by a routable hostname and port.
- **Client mode with a driver Pod requires a headless Service.** The Service's label selector must match **only** the driver Pod, and the driver should carry a sufficiently unique label.
- **`spark.driver.host` must be a routable, concrete address.** A wildcard bind address (`0.0.0.0`) or an unset host makes executors unable to register in client mode.
- **Set `spark.kubernetes.driver.pod.name` in client mode** when the driver runs in a Pod. This makes the driver the owner of executor Pods so Kubernetes garbage-collects them when the driver is deleted.
- **Authentication prefixes differ by mode.** Cluster mode uses `spark.kubernetes.authenticate.driver.*`; client mode uses `spark.kubernetes.authenticate.*`.
- **Cluster-mode submission is asynchronous.** The submitter gets a submission ID and exits; logs and status are in the cluster, not on the submitter's console.
- **Client-mode submission is blocking.** The submitter process is the driver and stays alive for the job's duration.
- **Cluster mode still has a single point of failure: the driver Pod.** Kubernetes does not reschedule a bare driver Pod the way it reschedules a Deployment replica.
- **Driver logs persist in cluster mode.** The completed driver Pod keeps its logs and remains in `Completed` state without consuming compute resources.
- **Client mode is appropriate for long-lived driver services.** A notebook server or submission gateway that is itself a Pod can use client mode intentionally; that is different from a CI runner accidentally acting as a driver.
- **`spark-submit` in cluster mode creates the driver Pod, not a Deployment.** Driver failure semantics are Pod failure semantics.
- **In client mode, executor Pods should exit when they cannot reach the driver.** This is the expected behavior and prevents resource leaks after the application ends.
- **Cluster mode is not automatically resilient to node failure.** Driver placement on stable (non-spot) capacity matters in both modes.
- **The driver's ServiceAccount must be able to create Pods, Services, and ConfigMaps** in both modes — cluster mode creates the driver Pod, and the driver (in either mode) creates executor Pods.

## Commands / manifests

### 1. Cluster-mode submission (production default)

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode cluster \
  --name etl-daily-2025-01-01 \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  --conf spark.kubernetes.namespace=spark-jobs \
  local:///opt/spark/jobs/etl.py
```

The submission returns after the driver Pod is created. Find the driver with:

```bash
kubectl get pods -n spark-jobs -l spark-role=driver
kubectl logs -n spark-jobs <driver-pod-name>
```

### 2. Client-mode submission from a workstation

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode client \
  --name etl-dev \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.serviceAccountName=spark \
  --conf spark.driver.host=<workstation-ip-or-dns> \
  --conf spark.driver.port=7077 \
  local:///opt/spark/jobs/etl.py
```

Note the authentication prefix: `spark.kubernetes.authenticate.serviceAccountName` (no `.driver.`) in client mode. `spark.driver.host` must be reachable from executor Pods — not `localhost` and not `0.0.0.0`.

### 3. Client mode with the driver in a Pod and a headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: spark-driver-svc
  namespace: spark-jobs
spec:
  clusterIP: None
  selector:
    role: spark-driver
    spark-app-name: etl-client-mode
  ports:
    - name: driver
      port: 7077
      targetPort: 7077
```

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode client \
  --name etl-client-mode \
  --conf spark.driver.host=spark-driver-svc.spark-jobs.svc.cluster.local \
  --conf spark.driver.port=7077 \
  --conf spark.kubernetes.driver.pod.name=etl-driver-pod \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.serviceAccountName=spark \
  local:///opt/spark/jobs/etl.py
```

The headless Service selector must match **only** the driver Pod; if it matches other Pods, executors may resolve to the wrong address. `spark.kubernetes.driver.pod.name` makes the driver Pod the owner of its executor Pods for garbage collection.

### 4. Check which mode a running application used

```bash
# Driver Pod labels and spark-role
kubectl get pods -n spark-jobs -l spark-role=driver \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName

# Does a driver Pod exist for the application?
kubectl get pods -n spark-jobs -l spark-app-name=etl-daily-2025-01-01
```

If there is **no driver Pod** and executor Pods exist, the application was submitted in client mode (the driver is outside the cluster). A driver Pod in `Completed` state is the normal cluster-mode artifact after a successful run.

### 5. Verify client-mode driver reachability

```bash
# From inside an executor Pod (or a debug Pod in the same namespace),
# confirm the driver hostname and port are reachable.
kubectl exec -n spark-jobs <executor-pod-name> -- \
  sh -c 'getent hosts spark-driver-svc.spark-jobs.svc.cluster.local'

kubectl exec -n spark-jobs <executor-pod-name> -- \
  sh -c 'nc -zv spark-driver-svc.spark-jobs.svc.cluster.local 7077'
```

If the hostname does not resolve or the port is closed, executors cannot register and the job stalls at “zero executors.”

### 6. Spot an accidental client-mode batch submission

```bash
# If the submitter process exits non-zero immediately and no driver Pod exists,
# the job may have been submitted in client mode with an unreachable driver.
kubectl get pods -n spark-jobs -l spark-role=driver --show-labels

# For submitted jobs, check the submission configuration explicitly:
grep -E 'deployMode|deploy-mode' spark-submit-*.log
```

Always set `--deploy-mode cluster` in CI templates and submission scripts. Spark's own default is `client`, so an omitted flag is a client-mode submission.

## Common failures & fixes

- **Job fails when the laptop sleeps or the CI runner is preempted**
  - Cause: The job was submitted in client mode; the submission host **is** the driver, and losing it loses the application.
  - Fix: Submit with `--deploy-mode cluster`. Verify no driver Pod exists for the failed job before assuming the cluster was at fault.

- **Executors start but never register with the driver (client mode)**
  - Cause: `spark.driver.host` is `localhost`, `0.0.0.0`, or an address not routable from Pods; or `spark.kubernetes.executor.useDriverPodIP=true` with a wildcard bind address produces `spark://…@0.0.0.0:7078`.
  - Fix: Set `spark.driver.host` to a concrete routable address or the headless Service DNS name. If using `useDriverPodIP`, ensure the advertised host is the concrete Pod IP.

- **Client-mode executor Pods remain after the application exits**
  - Cause: The driver runs in a Pod, but `spark.kubernetes.driver.pod.name` is not set, so executor Pods have no owner reference and are not garbage-collected.
  - Fix: Set `spark.kubernetes.driver.pod.name=<driver-pod-name>`. Executor Pods then carry an `OwnerReference` to the driver Pod and are deleted with it.

- **Client-mode headless Service routes executors to the wrong Pod**
  - Cause: The Service's label selector matches more than the driver Pod.
  - Fix: Give the driver Pod a unique label (for example `role: spark-driver`) and make the Service selector match only that label plus the application name.

- **`spark-submit` “succeeds” but the job fails with misleading errors and no driver Pod**
  - Cause: `spark.submit.deployMode` defaulted to `client` or was set incorrectly by a submission layer; the submission ran in client mode with a driver that could not be reached.
  - Fix: Set `--deploy-mode cluster` explicitly in every batch submission script and CI template.

- **Client mode: driver starts but executor Pods terminate immediately**
  - Cause: The driver's ServiceAccount lacks permission to create ConfigMaps; the driver starts but executor Pods fail to start and the driver does not create replacements.
  - Fix: Grant the driver ServiceAccount `create` on ConfigMaps (and Pods, Services) in the namespace. In client mode, the driver's identity comes from `spark.kubernetes.authenticate.*`, not the `.driver.*` prefix.

- **Cluster mode: driver Pod is lost and the job is not retried**
  - Cause: The driver is a bare Pod, not a Deployment replica; Kubernetes does not reschedule it.
  - Fix: Keep the driver on stable capacity, use an operator/controller that recreates the driver if needed, and make output writes idempotent so a rerun is safe.

- **Confusion about which authentication properties to set**
  - Cause: Cluster mode uses `spark.kubernetes.authenticate.driver.*`; client mode uses `spark.kubernetes.authenticate.*`.
  - Fix: Match the prefix to the deploy mode. A client-mode submission with `.driver.` properties silently ignores them.

## References

- [Apache Spark documentation: Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html) — cluster mode, client mode, client-mode networking and executor GC
- [Spark source: running-on-kubernetes.md (client mode networking)](https://apache.googlesource.com/spark/+show/99ae693b3722db6e01825b8cf2c3f2ef74a65ddb/docs/running-on-kubernetes.md) — headless Service requirement, driver reachability
- [Spark source diff: client-mode connectivity](https://apache.googlesource.com/spark/+/dfdf1bb9be19bd31e398f97310391b391fabfcfd/docs/running-on-kubernetes.md) — user responsible for connectivity in client mode
- [Sempervent: Spark on Kubernetes best practices](https://github.com/sempervent/sempervent.github.io/blob/main/docs/best-practices/data-processing/spark/spark-on-kubernetes.md) — pros/cons of client vs cluster mode, production guidance
- [SPARK-58748: wildcard driver bind address breaks executor registration](https://issues.apache.org/jira/browse/SPARK-58748) — `0.0.0.0` driver URL in client mode
- [Kyuubi issue #7749: batch submission silently runs in client mode](https://github.com/apache/kyuubi/issues/7749) — unset `deployMode` defaults to client
- [SPARK-38794: ConfigMap creation failure in client mode](https://issues.apache.org/jira/browse/SPARK-38794) — driver starts, executors terminate
- [Apache Spark documentation: Running Spark on Kubernetes (authentication parameters)](https://spark.apache.org/docs/4.1.4/running-on-kubernetes.html) — client-mode vs cluster-mode authentication prefixes
