# Spark Submit on Kubernetes

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**`spark-submit` on Kubernetes** is the CLI mechanism for launching a Spark application against a Kubernetes cluster. In the standard **cluster mode** flow, `spark-submit` creates a **driver Pod** through the Kubernetes API; the driver Pod then creates **executor Pods**, connects to them, and executes the application. When the application finishes, executor Pods terminate and are cleaned up, while the driver Pod persists in a `Completed` state with its logs until garbage collected or deleted.

Think of it this way:

- **`--master k8s://…`** — tells `spark-submit` to use the Kubernetes API server as the cluster manager.
- **`--deploy-mode cluster`** — the driver runs inside a Pod in the cluster (production default).
- **`--deploy-mode client`** — the driver runs outside the cluster, on the submission host or a separate Pod (development / interactive).
- **`--class` / application resource** — what code to run.
- **`--conf spark.kubernetes.*`** — how the driver and executor Pods should be created.

For example, a minimal cluster-mode submission looks like:

```text
spark-submit
  --master k8s://https://<apiserver>:<port>
  --deploy-mode cluster
  --name etl-daily-2025-01-01
  --class com.example.etl.Main
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark
  local:///opt/spark/jobs/etl.jar
```

The relationship looks like this:

```text
spark-submit (submission host)
      │
      │ creates via Kubernetes API
      ▼
Driver Pod  (runs SparkContext, plans DAG, requests executors)
      │
      │ creates via Kubernetes API
      ├──► Executor Pod 1
      ├──► Executor Pod 2
      └──► Executor Pod N
```

`spark-submit` is **not** a long-running cluster component. It is a client that translates Spark configuration into Kubernetes API calls, creates the driver Pod, and then either waits (client mode) or exits after submission (cluster mode).

### How `spark-submit` on Kubernetes works

1. `spark-submit` parses the master URL, deploy mode, application resource, and Spark configuration.
2. It contacts the Kubernetes API server specified in `--master k8s://…` and creates a **driver Pod** using the configured image, ServiceAccount, and resource settings.
3. The driver Pod starts the `SparkContext` and, through the Kubernetes scheduler backend, creates **executor Pods** and connects to them.
4. Executors run tasks, cache data, and perform shuffle operations; the driver schedules and coordinates the work.
5. When the application completes, executor Pods terminate and are cleaned up. The driver Pod remains in `Completed` state with logs and does not consume compute or memory resources.
6. The submission ID follows the format `namespace:driver-pod-name` and can be used with `spark-submit --kill` or `spark-submit --status` for application management.

### Cluster mode vs client mode

| Feature | Cluster mode | Client mode |
|---|---|---|
| **Driver location** | Inside a Pod in the cluster | On the submission host (or a separate Pod) |
| **Driver lifecycle** | Managed as a Kubernetes Pod | Tied to the `spark-submit` process / host |
| **Executor location** | Kubernetes Pods | Kubernetes Pods |
| **Networking** | Driver and executors communicate inside the cluster | Executors must reach the driver over a routable hostname and port |
| **Garbage collection** | Driver Pod persists; executors are cleaned up | If driver runs in a Pod, set `spark.kubernetes.driver.pod.name` for owner references |
| **Failure impact** | Driver Pod loss fails the application | Submission host loss fails the application |
| **Typical use** | Production jobs, CI/CD pipelines | Development, `spark-shell`, interactive debugging |
| **Supported since** | Spark 2.3+ on Kubernetes | Spark 2.4.0+ |

In **client mode**, the driver can run on a physical host or inside a Pod. If it runs in a Pod, you should use a **headless Service** so executors can reach the driver by a stable hostname, and set `spark.driver.host` and `spark.driver.port` accordingly. Setting `spark.kubernetes.driver.pod.name` to the driver Pod's name makes Spark add an `OwnerReference` to executor Pods, so they are deleted when the driver Pod is deleted. Client-mode authentication uses the `spark.kubernetes.authenticate.*` prefix rather than the `spark.kubernetes.authenticate.driver.*` prefix used in cluster mode.

### Submission prerequisites

Before `spark-submit` can create a driver Pod, the following must be in place:

- A running Kubernetes cluster with `kubectl` access.
- The submitting user must be able to **list, create, edit, and delete Pods**; verify with `kubectl auth can-i <list|create|edit|delete> pods`.
- The **driver Pod's ServiceAccount** must be allowed to create **Pods, Services, and ConfigMaps**.
- Kubernetes DNS must be configured in the cluster.
- A Spark container image must be built and published; `spark.kubernetes.container.image` is required unless explicit per-role images are provided.
- The application name (`--name` or `spark.app.name`) must consist of lower-case alphanumeric characters, `-`, and `.`, and must start and end with an alphanumeric character.

By default, the driver Pod uses the `default` ServiceAccount in `spark.kubernetes.namespace` (default namespace: `default`). That account may not have permission to create executor Pods. The usual fix is to create a dedicated ServiceAccount and point Spark at it:

```bash
kubectl create serviceaccount spark
kubectl create rolebinding spark-role \
  --clusterrole=edit \
  --serviceaccount=default:spark \
  --namespace=default
```

A `Role` is sufficient because the driver always creates executor Pods in the same namespace; a `ClusterRole` also works but is broader than necessary.

### Application resource URI schemes

The location of the main application JAR or Python file determines how it reaches the driver and executor Pods.

| Scheme | Meaning | When to use |
|---|---|---|
| `local:///path/in/image` | File already baked into the container image | Custom images with application code included; preferred for immutable images |
| `http://`, `https://`, `hdfs://`, `s3a://` | Remote URI reachable by the cluster | Application code or dependencies hosted in object storage or HDFS |
| `file:///path/on/submitter` or a bare local path | File on the submission host's disk | Cluster mode requires `spark.kubernetes.file.upload.path` to upload it to shared storage |

Using `local://` is the standard approach when the application is built into the image. Remote dependencies are fetched by an **init-container** that downloads them before the driver and executor containers start; this covers `spark.jars`, `spark.files`, and remotely hosted main application resources.

If you pass a local file in cluster mode, Spark must upload it to a location all Pods can access. Set `spark.kubernetes.file.upload.path` to a shared path such as an S3 bucket:

```bash
--conf spark.kubernetes.file.upload.path=s3a://<bucket>/path
--conf spark.hadoop.fs.s3a.impl=org.apache.hadoop.fs.s3a.S3AFileSystem
--conf spark.hadoop.fs.s3a.access.key=...
--conf spark.hadoop.fs.s3a.secret.key=...
```

Spark creates a random subdirectory under the upload path and uploads client-side dependencies with a **flat directory structure**, so file names must be unique or they will overwrite each other.

### Dependency management

| Option | What it distributes | Notes |
|---|---|---|
| `--jars` | JVM JARs | Remote URIs or local files (local files need `spark.kubernetes.file.upload.path`) |
| `--files` | Data/config files | Same upload-path rule for local files |
| `--packages` | Maven coordinates | Uses Ivy resolution; needs a writable Ivy cache in the image |
| `--py-files` | `.py`, `.zip`, or `.egg` files | Python dependencies for PySpark applications |

For Python applications, the main `.py` file can be passed directly in place of `<application-jar>`, and additional Python files can be distributed with `--py-files`. In cluster mode, a local Python script also requires `spark.kubernetes.file.upload.path` so the driver Pod can load it.

A common failure with `--packages` is that Ivy tries to write to `/home/spark/.ivy2/cache` and the container's non-root user lacks permission. The fix is to either pre-create the Ivy cache directory with the right ownership in the image, or point Ivy at a writable location:

```bash
--conf spark.driver.extraJavaOptions="-Divy.cache.dir=/tmp -Divy.home=/tmp"
```

### Application management

`spark-submit` can kill or inspect a running application using the submission ID printed at submission time:

```bash
# Kill an application
spark-submit --kill spark:spark-pi-1547948636094-driver --master k8s://https://<apiserver>:8443

# Check status
spark-submit --status spark:spark-pi-1547948636094-driver --master k8s://https://<apiserver>:8443

# Glob patterns are supported
spark-submit --kill spark:spark-pi* --master k8s://https://<apiserver>:8443
```

The submission ID format is `namespace:driver-pod-name`. If the namespace is omitted, the current context's namespace is used. The grace period for Pod termination can be controlled with `spark.kubernetes.appKillPodDeletionGracePeriod` (default 30 seconds).

For declarative management, Apache Spark also provides a separate **Spark Kubernetes Operator** project with `SparkApp` and `SparkCluster` custom resources. It runs applications on top of the same native Kubernetes scheduler backend, so the two approaches are complementary rather than mutually exclusive.

## Key points

- **Cluster mode is the production default.** The driver runs as a Pod; executor Pods are created and destroyed by the driver. Client mode is for development and interactive use.
- **The master URL must include the port**, even when it is 443. `k8s://https://host:443` and `k8s://host:443` are equivalent; without an explicit protocol, HTTPS is assumed.
- **`spark-submit` creates the driver Pod, not a Deployment or Job.** The driver is a single Pod; if it fails, Kubernetes does not automatically reschedule it the way it reschedules a Deployment replica.
- **The driver Pod persists after completion; executor Pods do not.** Completed driver Pods keep logs and are useful for debugging; they consume no compute resources in `Completed` state.
- **The driver's ServiceAccount needs RBAC for Pods, Services, and ConfigMaps.** The `default` ServiceAccount often lacks this; create a dedicated ServiceAccount and bind a Role or ClusterRole.
- **`spark.kubernetes.authenticate.driver.serviceAccountName`** selects the driver's ServiceAccount; it defaults to `default`.
- **The application name becomes part of Kubernetes resource names.** It must be lower-case alphanumeric with `-` and `.`, and must start and end with an alphanumeric character.
- **`spark.kubernetes.container.image` is required** unless you provide separate driver and executor images via `spark.kubernetes.driver.container.image` and `spark.kubernetes.executor.container.image`.
- **`spark.kubernetes.namespace` defaults to `default`.** Driver and executor Pods are created in this namespace.
- **For in-cluster submission, `spark.kubernetes.driver.master` defaults to `https://kubernetes.default.svc`.** This is the API server address the driver uses to request executors.
- **`local://` means "the file is already inside the image."** It is the cleanest way to distribute application code with immutable images.
- **Remote dependencies are downloaded by an init-container.** `spark.jars`, `spark.files`, and remotely hosted main application resources are fetched before the driver and executor containers start.
- **Local files in cluster mode require `spark.kubernetes.file.upload.path`.** Without a shared upload path, the driver Pod cannot access files that exist only on the submission host.
- **Client-side uploads use a flat directory structure.** File names must be unique, or later uploads overwrite earlier ones.
- **Client mode needs a routable driver hostname and port.** Executors must be able to reach the driver; a headless Service is the standard way to provide a stable hostname when the driver runs in a Pod.
- **Set `spark.kubernetes.driver.pod.name` in client mode** if the driver runs in a Pod, so executor Pods get an `OwnerReference` and are deleted with the driver Pod.
- **Client mode uses `spark.kubernetes.authenticate.*`; cluster mode uses `spark.kubernetes.authenticate.driver.*`.** Mixing the prefixes is a common authentication misconfiguration.
- **`--packages` needs a writable Ivy cache.** A non-root container user without a writable `/home/spark/.ivy2` produces permission errors; point Ivy at `/tmp` or pre-create the directory with the right ownership.
- **`spark-submit --kill` and `--status` use the submission ID.** The ID is `namespace:driver-pod-name`; glob patterns are supported.
- **The Spark Kubernetes Operator is a declarative alternative**, not a replacement for the native scheduler backend; it uses the same submission mechanism underneath.
- **Driver and executor images can differ.** `spark.kubernetes.driver.container.image` and `spark.kubernetes.executor.container.image` override the common image for each role.
- **Image pull secrets are configured with `spark.kubernetes.container.image.pullSecrets`**, a comma-separated list of Kubernetes Secret names.
- **Executor allocation is batched.** `spark.kubernetes.allocation.batch.size` (default 20) controls how many executor Pods are launched per round, and `spark.kubernetes.allocation.batch.delay` (default 1s) controls the delay between rounds.

## Commands / manifests

### 1. Minimal cluster-mode submission (Scala/Java)

```bash
./bin/spark-submit \
  --master k8s://https://<k8s-apiserver-host>:<k8s-apiserver-port> \
  --deploy-mode cluster \
  --name spark-pi \
  --class org.apache.spark.examples.SparkPi \
  --conf spark.executor.instances=5 \
  --conf spark.kubernetes.container.image=<spark-image> \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  local:///opt/spark/examples/jars/spark-examples_2.12-3.5.1.jar
```

`local://` refers to a JAR already inside the image. `--name` must be a valid Kubernetes resource name fragment.

### 2. PySpark submission with a remote main script

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode cluster \
  --name pyspark-etl-2025-01-01 \
  --conf spark.kubernetes.container.image=registry.example.com/pyspark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  --conf spark.executor.instances=10 \
  --conf spark.executor.cores=4 \
  --conf spark.executor.memory=8g \
  --conf spark.kubernetes.file.upload.path=s3a://example-bucket/spark-uploads \
  s3a://example-bucket/jobs/etl.py \
  --run-date 2025-01-01
```

For Python, pass the `.py` file in place of the application JAR; use `--py-files` for additional Python modules or zip/egg archives.

### 3. Client-mode submission with a driver Pod and headless Service

```bash
# Headless Service that selects only the driver Pod
kubectl apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: spark-driver-svc
spec:
  clusterIP: None
  selector:
    spark-role: driver
    spark-app-name: etl-client-mode
  ports:
    - name: driver
      port: 7077
      targetPort: 7077
EOF

./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode client \
  --name etl-client-mode \
  --conf spark.driver.host=spark-driver-svc.default.svc.cluster.local \
  --conf spark.driver.port=7077 \
  --conf spark.kubernetes.driver.pod.name=etl-driver \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  local:///opt/spark/jobs/etl.jar
```

The headless Service's selector must match only the driver Pod, not other Pods. `spark.kubernetes.driver.pod.name` makes executor Pods carry an `OwnerReference` to the driver Pod so they are deleted when the driver Pod is deleted.

### 4. Dedicated ServiceAccount and RBAC

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: spark
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: spark-role
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["create", "list", "get", "delete", "patch", "update"]
  - apiGroups: [""]
    resources: ["pods/log"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: spark-role-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: spark
    namespace: default
roleRef:
  kind: Role
  name: spark-role
  apiGroup: rbac.authorization.k8s.io
```

The driver ServiceAccount needs to create Pods, Services, and ConfigMaps. A `Role` is sufficient because the driver creates executor Pods in the same namespace.

### 5. Submitting local dependencies with an upload path

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode cluster \
  --name etl-with-local-jars \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark \
  --jars ./lib/custom-connector.jar \
  --conf spark.kubernetes.file.upload.path=s3a://example-bucket/spark-uploads \
  --conf spark.hadoop.fs.s3a.impl=org.apache.hadoop.fs.s3a.S3AFileSystem \
  --conf spark.hadoop.fs.s3a.access.key=<access-key> \
  --conf spark.hadoop.fs.s3a.secret.key=<secret-key> \
  local:///opt/spark/jobs/etl.jar
```

Without `spark.kubernetes.file.upload.path`, a local `--jars` file cannot be uploaded to shared storage and the driver Pod cannot access it.

### 6. Application management with `--kill` and `--status`

```bash
# Status using the submission ID (namespace:driver-pod-name)
spark-submit --status spark:spark-pi-1547948636094-driver \
  --master k8s://https://<apiserver>:8443

# Kill a specific application
spark-submit --kill spark:spark-pi-1547948636094-driver \
  --master k8s://https://<apiserver>:8443

# Kill all applications with a prefix
spark-submit --kill spark:spark-pi* \
  --master k8s://https://<apiserver>:8443

# Adjust the Pod deletion grace period
--conf spark.kubernetes.appKillPodDeletionGracePeriod=60
```

The submission ID is printed by `spark-submit` at submission time and follows the format `namespace:driver-pod-name`.

### 7. Build and publish a Spark image

```bash
# Build the default JVM image
./bin/docker-image-tool.sh -r registry.example.com -t 3.5.1 build
./bin/docker-image-tool.sh -r registry.example.com -t 3.5.1 push

# Build the PySpark image
./bin/docker-image-tool.sh -r registry.example.com -t 3.5.1 \
  -p ./kubernetes/dockerfiles/spark/bindings/python/Dockerfile build

# Build the SparkR image
./bin/docker-image-tool.sh -r registry.example.com -t 3.5.1 \
  -R ./kubernetes/dockerfiles/spark/bindings/R/Dockerfile build
```

Alternatively, use the official `apache/spark:<version>` images directly.

### 8. Inspect the driver Pod and submission result

```bash
# Find the driver Pod
kubectl get pods -n default -l spark-role=driver

# Check driver Pod status and node
kubectl get pod <driver-pod-name> \
  -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName

# Driver logs
kubectl logs <driver-pod-name>

# Describe the driver Pod for events (RBAC, image pull, scheduling failures)
kubectl describe pod <driver-pod-name>
```

The driver Pod remains in `Completed` state after a successful run, so `kubectl logs` still works after the application finishes.

### 9. Verify RBAC before submitting

```bash
# Can the submitting user manage Pods?
kubectl auth can-i list pods
kubectl auth can-i create pods
kubectl auth can-i delete pods

# Does the driver ServiceAccount have the needed permissions?
kubectl auth can-i create pods \
  --as=system:serviceaccount:default:spark \
  -n default
kubectl auth can-i create services \
  --as=system:serviceaccount:default:spark \
  -n default
kubectl auth can-i create configmaps \
  --as=system:serviceaccount:default:spark \
  -n default
```

The driver ServiceAccount must be able to create Pods, Services, and ConfigMaps.

### 10. SparkApplication manifest (Spark Operator) for comparison

```yaml
apiVersion: sparkoperator.k8s.io/v1beta2
kind: SparkApplication
metadata:
  name: etl-daily-2025-01-01
  namespace: spark-jobs
spec:
  type: Scala
  mode: cluster
  image: registry.example.com/spark:3.5.1
  mainClass: com.example.etl.Main
  mainApplicationFile: local:///opt/spark/jobs/etl.jar
  sparkVersion: "3.5.1"
  driver:
    cores: 2
    memory: "4g"
    serviceAccount: spark
  executor:
    cores: 4
    instances: 10
    memory: "8g"
```

The operator provides a declarative alternative to `spark-submit`; it uses the same Kubernetes scheduler backend underneath.

### 11. Useful Kubernetes-specific configuration properties

```bash
--conf spark.kubernetes.namespace=spark-jobs
--conf spark.kubernetes.authenticate.driver.serviceAccountName=spark
--conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1
--conf spark.kubernetes.container.image.pullPolicy=IfNotPresent
--conf spark.kubernetes.container.image.pullSecrets=reg-secret
--conf spark.kubernetes.allocation.batch.size=20
--conf spark.kubernetes.allocation.batch.delay=1s
--conf spark.kubernetes.driver.master=https://kubernetes.default.svc
--conf spark.kubernetes.file.upload.path=s3a://example-bucket/spark-uploads
```

`spark.kubernetes.namespace` defaults to `default`; `spark.kubernetes.authenticate.driver.serviceAccountName` defaults to `default`; `spark.kubernetes.driver.master` defaults to `https://kubernetes.default.svc` for in-cluster driver submission.

## Common failures & fixes

- **Driver Pod cannot be created: `Forbidden` / RBAC error**
  - Cause: The submitting user lacks permission to create Pods, or the driver ServiceAccount lacks permission to create executor Pods, Services, or ConfigMaps.
  - Fix: Run `kubectl auth can-i create pods` for the submitting user and `kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<sa>` for the driver ServiceAccount. Bind a Role or ClusterRole covering Pods, Services, and ConfigMaps.

- **Driver Pod starts but no executors are created**
  - Cause: The driver ServiceAccount cannot create Pods, or the executor image cannot be pulled, or the executor Pod spec is invalid.
  - Fix: Check driver logs for scheduler-backend errors; verify the ServiceAccount RBAC; check `kubectl describe pod` events for any executor Pods that do start.

- **`Forbidden` when the driver tries to create executor Pods**
  - Cause: The driver is using the `default` ServiceAccount, which lacks permission.
  - Fix: Create a ServiceAccount with the required Role/RoleBinding and set `--conf spark.kubernetes.authenticate.driver.serviceAccountName=<sa>`.

- **`spark-submit` fails: application name is invalid**
  - Cause: `--name` or `spark.app.name` contains uppercase letters, underscores, or starts/ends with a non-alphanumeric character.
  - Fix: Use only lower-case alphanumeric characters, `-`, and `.`, and start/end with an alphanumeric character.

- **`Please specify spark.kubernetes.file.upload.path`**
  - Cause: A local `--jars`, `--files`, or local main application file was passed in cluster mode without a shared upload path.
  - Fix: Add `--conf spark.kubernetes.file.upload.path=s3a://<bucket>/<path>` (or another shared filesystem) so Spark can upload client-side files for the driver and executors to access.

- **Driver cannot find the main application file**
  - Cause: The `local://` path does not exist inside the image, or a local path was not uploaded because `spark.kubernetes.file.upload.path` was missing.
  - Fix: Verify the file exists inside the image (`docker run --rm <image> ls <path>`). For remote files, confirm the URI is reachable from the cluster.

- **Ivy cache permission error with `--packages`**
  - Cause: The container runs as a non-root user that cannot write to `/home/spark/.ivy2/cache`.
  - Fix: Point Ivy at a writable directory with `-Divy.cache.dir=/tmp -Divy.home=/tmp`, or pre-create the cache directory with the correct ownership in the image.

- **Image pull failure: `ImagePullBackOff`**
  - Cause: The image tag does not exist, the registry is private and no pull secret is configured, or the image is for the wrong architecture.
  - Fix: Verify the image and tag exist. For private registries, create a Secret and set `--conf spark.kubernetes.container.image.pullSecrets=<secret-name>`.

- **Client mode: executors cannot connect to the driver**
  - Cause: The driver's hostname or port is not routable from executor Pods.
  - Fix: Run the driver in a Pod behind a headless Service, set `spark.driver.host` to the Service's DNS name and `spark.driver.port` to the driver port, and ensure the Service selector matches only the driver Pod.

- **Client mode: executor Pods are not deleted when the driver exits**
  - Cause: `spark.kubernetes.driver.pod.name` was not set, or the driver is not running in a Pod.
  - Fix: Set `spark.kubernetes.driver.pod.name` to the driver Pod's name so executor Pods receive an `OwnerReference`.

- **Intermittent executor startup failures during `spark-submit`**
  - Cause: Insufficient cluster resources, flaky image pulls, network policies blocking driver-executor communication, or too-short executor startup timeouts.
  - Fix: Check node capacity with `kubectl top nodes`; use fixed image tags and image pull secrets; verify NetworkPolicies allow traffic between driver and executor Pods; increase executor startup timeouts where applicable.

- **`spark-submit --kill` does not remove the application**
  - Cause: Wrong submission ID, wrong namespace, or the driver Pod is in a different namespace than the one used by the command.
  - Fix: Use the exact `namespace:driver-pod-name` printed at submission, or a glob pattern. If the namespace is omitted, the current context's namespace is used.

## References

- [Apache Spark documentation: Running Spark on Kubernetes](https://spark.apache.org/docs/latest/running-on-kubernetes.html) — cluster mode, client mode, RBAC, dependency management, configuration properties
- [Apache Spark documentation: Submitting Applications](https://spark.apache.org/docs/latest/submitting-applications.html) — `spark-submit` options, master URLs, deploy modes
- [Spark source: running-on-kubernetes.md (prerequisites, how it works)](https://apache.googlesource.com/spark/+/dfdf1bb9be19bd31e398f97310391b391fabfcfd/docs/running-on-kubernetes.md) — prerequisites, driver/executor lifecycle
- [Spark source: running-on-kubernetes.md (dependency management, client mode)](https://spark.apache.org/docs/4.1.4/running-on-kubernetes.html) — `local://`, remote URIs, `spark.kubernetes.file.upload.path`, client-mode networking
- [Volcengine: Submitting Spark jobs without an external spark-submit client](https://www.volcengine.com/article/3408343) — in-cluster `spark-submit` Job pattern, RBAC, ServiceAccount reuse
- [Volcengine: spark.kubernetes.file.upload.path configuration errors](https://www.volcengine.com/article/555525) — upload path cause and fix, PySpark main-script case
- [Volcengine: Troubleshooting spark-submit on Kubernetes](https://www.volcengine.com/article/555525) — executor startup failures, network policies, image pulls, timeouts
- [Spark Operator documentation: Writing a SparkApplication](https://spark.kubeflow.org/user-guide/writing-sparkapplication.html) — `SparkApplication` spec, `.spec.deps.jars` / `.spec.deps.files` mapping to `--jars` / `--files`
- [SPARK-27258: invalid resource name when `spark.app.name` starts with a number](https://issues.apache.org/jira/browse/SPARK-27258) — application name validation
- [Kubeflow Spark Operator PR #2223: Ivy cache permission failure for user `spark`](https://github.com/kubeflow/spark-operator/pull/2223) — `--packages` Ivy cache ownership issue
- [Volcengine: Running Spark jobs as non-root on Kubernetes](https://www.volcengine.com/article/3408343) — ServiceAccount permissions and security context for driver/executor Pods
