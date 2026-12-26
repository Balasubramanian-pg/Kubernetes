# Service Account for the Driver

> Phase 3 — Data workloads on Kubernetes › Apache Spark on Kubernetes

- [ ] Understood
- [ ] Practiced hands-on
- [ ] Can explain it without notes

## What it is

**Service Account for the Driver** is the Kubernetes ServiceAccount identity that the Spark driver Pod uses to **talk to the Kubernetes API server** — primarily to create, list, watch, and delete its **executor Pods** and the **headless Service** used for driver-executor networking.

It is **not** the same thing as the identity the application uses to read and write data in object storage (that is IRSA, Workload Identity, or a Secret). The driver ServiceAccount is about **Kubernetes API permissions**, not cloud storage permissions. Confusing the two is the most common source of “driver starts but zero executors” failures.

Think of it this way:

- **Driver ServiceAccount:** “May this driver Pod create and manage executor Pods, Services, and ConfigMaps in this namespace?”
- **Cloud identity (IRSA / Workload Identity):** “May this Pod read from S3 / BigQuery / ADLS?”
- **Executor ServiceAccount:** Usually the same as the driver or a separate one with only data-access permissions — executors do **not** need Kubernetes API permissions.

For example, a Spark job submitted without specifying a ServiceAccount falls back to the namespace's `default` account. That account often lacks permission to create Pods. The driver starts, tries to create executors, gets `Forbidden`, and the application fails with **zero executors created** — even though the code and the image are fine.

The relationship looks like this:

```text
spark-submit
   │
   │ creates driver Pod with serviceAccountName = spark-driver
   ▼
Driver Pod (runs as ServiceAccount: spark-driver)
   │
   │ uses its projected token to call the Kubernetes API
   ├──► creates Executor Pod 1
   ├──► creates Executor Pod 2
   └──► creates headless Service for driver
   │
   ▼
RBAC check: does spark-driver have permission
            to create pods/services/configmaps
            in this namespace?
```

### How the driver ServiceAccount works

1. `spark-submit` or a `SparkApplication` specifies a ServiceAccount for the driver Pod via `spark.kubernetes.authenticate.driver.serviceAccountName` (cluster mode) or `spark.kubernetes.authenticate.serviceAccountName` (client mode).
2. If no ServiceAccount is specified, the driver Pod is automatically assigned the **`default` ServiceAccount** in `spark.kubernetes.namespace`.
3. The driver Pod receives a **projected ServiceAccount token** mounted into the container. The Spark Kubernetes client uses this token to authenticate to the API server.
4. The driver's `KubernetesClusterSchedulerBackend` calls the API server to **create executor Pods**. If the ServiceAccount lacks permission, the API returns `Forbidden` and the driver cannot launch any executors.
5. The driver also creates a **headless Service** for driver-executor networking and may create **ConfigMaps** for Spark configuration; both require permissions on those resource types.
6. Kubernetes RBAC evaluates the request against the **RoleBinding** (or ClusterRoleBinding) attached to the ServiceAccount. A namespaced `Role` is sufficient because the driver always creates executor Pods in the **same namespace** .

### RBAC permissions the driver needs

The driver ServiceAccount must be able to manage **three resource types** in its namespace: **Pods, Services, and ConfigMaps**. Some deployments also grant **PersistentVolumeClaims** for jobs that use PVCs.

| Resource | Verbs | Why the driver needs it |
|---|---|---|
| `pods` | `create`, `get`, `list`, `watch`, `delete`, `update`, `patch` | Create executor Pods; watch their status; delete them on completion or failure |
| `services` | `create`, `get`, `list`, `watch`, `delete`, `update`, `patch` | Create the headless Service that gives executors a stable driver hostname |
| `configmaps` | `create`, `get`, `list`, `watch`, `delete`, `update`, `patch` | Store Spark configuration and, in client mode, service information for executors |
| `persistentvolumeclaims` (optional) | `create`, `get`, `list`, `delete` | Only if the application mounts PVCs into executor Pods |

A tighter, least-privilege Role grants **only** the verbs actually used. The handbook example uses `create, get, list, watch, delete, update` for `pods`, `services`, and `configmaps`. The AWS EMR-on-EKS guidance uses wildcard verbs (`*`) on the same resources, which is broader but simpler.

### Namespaced Role vs ClusterRole

A **namespaced Role** is sufficient and tighter than a ClusterRole. The driver creates executor Pods in `spark.kubernetes.namespace`, so permissions only need to cover that namespace.

| Approach | Scope | When to use |
|---|---|---|
| **Role + RoleBinding** | One namespace | **Default recommendation.** Tighter, sufficient for Spark because the driver only manages executor Pods in its own namespace |
| **ClusterRole + ClusterRoleBinding** | All namespaces | Convenience for shared environments or when a single ServiceAccount is reused across namespaces; broader than necessary |

A common anti-pattern is binding `cluster-admin` or the broad `edit` ClusterRole to the driver ServiceAccount. The official Spark documentation's example uses `edit`, which is convenient for getting started but grants far more than the driver needs. A custom Role listing only `pods`, `services`, and `configmaps` is the production form.

### Driver ServiceAccount vs cloud data-access identity

These are **two independent layers** and both must be configured for a job that writes to object storage.

| Layer | What it controls | How it is configured | What happens if wrong |
|---|---|---|---|
| **Kubernetes RBAC** (driver ServiceAccount) | Creating and managing executor Pods, Services, ConfigMaps | `ServiceAccount` + `Role`/`RoleBinding`; `spark.kubernetes.authenticate.driver.serviceAccountName` | Driver starts but **zero executors**; `Forbidden` on Pod creation |
| **Cloud identity** (IRSA / Workload Identity / Pod Identity) | Reading/writing S3, BigQuery, ADLS, etc. | Annotate the ServiceAccount with an IAM role ARN (IRSA) or bind a GSA (Workload Identity) | Executors start but **data access fails** with `AccessDenied` or `NoCredentialsError` |

A single Kubernetes ServiceAccount can carry **both** roles: RBAC for Kubernetes API access and an annotation for cloud identity. On AWS, the same `driver-account-sa` used for the driver can be annotated with an IAM role for S3 access. On GKE, the `spark-driver` Kubernetes ServiceAccount is mapped to a Google Service Account through Workload Identity.

### Critical interaction: authentication config can silently discard the ServiceAccount

Spark's driver credential configuration has a **precedence rule** that can leave the driver running as the `default` ServiceAccount even when `spark.kubernetes.authenticate.driver.serviceAccountName` is set.

If **any** of the following client-credential properties are provided alongside `driver.serviceAccountName`, Spark skips configuring the driver ServiceAccount and the Pod falls back to the namespace's `default` account:

- `spark.kubernetes.authenticate.caCertFile`
- `spark.kubernetes.authenticate.clientCertFile`
- `spark.kubernetes.authenticate.clientKeyFile`
- `spark.kubernetes.authenticate.oauthToken`

The official documentation has stated since Spark 2.3.0 that the service account **cannot be specified alongside** a CA cert file, client cert file, or OAuth token. Spark added a warning for this in a later fix, but the behavior is **intended precedence**, not a bug. The result is a driver that starts successfully, then fails much later with an authorization error when it tries to create executors — because it is talking to the API server as the `default` ServiceAccount.

The practical rule: **use either the ServiceAccount token OR client credentials, not both.** In cluster mode, the recommended path is the ServiceAccount token; client certs and OAuth tokens are for environments where you are authenticating as a user, not as a Pod identity.

## Key points

- **The driver ServiceAccount is for Kubernetes API access, not cloud data access.** They are separate layers; both must be configured for a job that reads or writes object storage.
- **The driver needs permission on `pods`, `services`, and `configmaps` in its namespace.** `persistentvolumeclaims` is optional and only needed if the job uses PVCs.
- **A namespaced `Role` is sufficient.** The driver creates executor Pods in `spark.kubernetes.namespace`; a ClusterRole is broader than necessary.
- **If no ServiceAccount is specified, the driver uses the `default` account.** The default account often lacks permission to create Pods — this is the most common cause of “driver running, zero executors”.
- **`spark.kubernetes.authenticate.driver.serviceAccountName` selects the driver's ServiceAccount in cluster mode.** In client mode, the property is `spark.kubernetes.authenticate.serviceAccountName` (no `.driver.`).
- **Client credentials and a ServiceAccount are mutually exclusive in Spark's driver credential setup.** Providing a CA cert, client cert, or OAuth token causes Spark to skip the ServiceAccount and fall back to `default`.
- **The driver also creates a headless Service**, not just executor Pods. Missing `services` permission produces a different failure point than missing `pods` permission.
- **`configmaps` permission matters in client mode** and for Spark configuration propagation; omitting it can cause executors to terminate on creation without a clear application-level error.
- **The driver's ServiceAccount does not need to be the same as the executor's.** Executors do not need Kubernetes API permissions; they can run under a separate ServiceAccount that only carries cloud data-access identity.
- **One ServiceAccount can carry both RBAC and cloud identity.** On AWS, annotate it with an IAM role ARN for IRSA; on GKE, map it to a GSA through Workload Identity.
- **IRSA / Workload Identity on the ServiceAccount is the current mechanism for cloud storage access.** There is no Spark-level mechanism to propagate an OIDC token from the driver to executors; all Pods access cloud storage as their own ServiceAccount.
- **Least privilege means no `cluster-admin` and no broad `edit` ClusterRole.** List only the resources and verbs the driver uses; the handbook's Role is a good template.
- **The `default` ServiceAccount can be patched, but that grants every Pod in the namespace the same permissions.** A dedicated ServiceAccount is safer than modifying `default`.
- **A missing ServiceAccount in the namespace produces a `Forbidden` or ServiceAccount-not-found error at driver Pod creation.** The ServiceAccount object must exist before submission.
- **RBAC misbinding is a common cause of `system:anonymous` errors.** A RoleBinding that points to `default:default` instead of `default:spark` leaves Spark authenticating as an anonymous user.
- **Verify before submitting:** `kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<sa>` is the fastest pre-flight check.
- **The driver ServiceAccount is not the same as the Spark Operator's ServiceAccount.** The operator needs broader permissions (managing `SparkApplication` objects, Pods, Services, etc.); the driver only needs Pods, Services, and ConfigMaps.

## Commands / manifests

### 1. Least-privilege ServiceAccount, Role, and RoleBinding

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: spark-driver
  namespace: spark-jobs
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: spark-driver-role
  namespace: spark-jobs
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["create", "get", "list", "watch", "delete", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: spark-driver-binding
  namespace: spark-jobs
subjects:
  - kind: ServiceAccount
    name: spark-driver
    namespace: spark-jobs
roleRef:
  kind: Role
  name: spark-driver-role
  apiGroup: rbac.authorization.k8s.io
```

This grants only what the driver needs in `spark-jobs`: managing Pods, Services, and ConfigMaps. Add `persistentvolumeclaims` only if the job mounts PVCs into executor Pods.

### 2. Submit a job with the driver ServiceAccount

```bash
./bin/spark-submit \
  --master k8s://https://<apiserver>:443 \
  --deploy-mode cluster \
  --conf spark.kubernetes.namespace=spark-jobs \
  --conf spark.kubernetes.authenticate.driver.serviceAccountName=spark-driver \
  --conf spark.kubernetes.container.image=registry.example.com/spark:3.5.1 \
  local:///opt/spark/jobs/etl.py
```

The ServiceAccount must exist in `spark-jobs` before submission. If omitted, the driver Pod is assigned the namespace's `default` account.

### 3. SparkApplication with driver ServiceAccount

```yaml
apiVersion: sparkoperator.k8s.io/v1beta2
kind: SparkApplication
metadata:
  name: etl-daily-2025-01-01
  namespace: spark-jobs
spec:
  type: Python
  mode: cluster
  image: registry.example.com/spark:3.5.1
  mainApplicationFile: local:///opt/spark/jobs/etl.py
  driver:
    serviceAccount: spark-driver
  executor:
    instances: 10
```

The operator field `driver.serviceAccount` maps to the same driver Pod `serviceAccountName`.

### 4. Add cloud data-access identity to the same ServiceAccount (AWS IRSA)

```bash
eksctl create iamserviceaccount \
  --name spark-driver \
  --namespace spark-jobs \
  --cluster my-cluster \
  --role-name spark-driver-role \
  --attach-policy-arn arn:aws:iam::111122223333:policy/spark-s3-access \
  --approve
```

This creates the Kubernetes ServiceAccount with the IRSA annotation and the IAM role. The same ServiceAccount now carries **both** RBAC for Kubernetes API access and the IAM role for S3 access. On GKE, the equivalent is mapping a Kubernetes ServiceAccount to a Google ServiceAccount through Workload Identity.

### 5. Verify RBAC before submitting

```bash
# Can the driver ServiceAccount create executor Pods?
kubectl auth can-i create pods \
  --as=system:serviceaccount:spark-jobs:spark-driver \
  -n spark-jobs

# Can it create the headless Service and ConfigMaps?
kubectl auth can-i create services \
  --as=system:serviceaccount:spark-jobs:spark-driver \
  -n spark-jobs
kubectl auth can-i create configmaps \
  --as=system:serviceaccount:spark-jobs:spark-driver \
  -n spark-jobs
```

All three should return `yes`. A `no` on `create pods` explains “zero executors” immediately.

### 6. Diagnose “driver running, zero executors”

```bash
# Check the driver Pod's ServiceAccount
kubectl get pod <driver-pod> -n spark-jobs \
  -o jsonpath='{.spec.serviceAccountName}{"\n"}'

# Driver logs: look for Forbidden, RBAC, or executor allocation errors
kubectl logs <driver-pod> -n spark-jobs | grep -iE 'forbidden|rbac|executor.*error|failed to create pod'

# Check whether any executor Pods exist at all
kubectl get pods -n spark-jobs -l spark-role=executor
```

If the driver Pod's `serviceAccountName` is `default` even though you set `spark.kubernetes.authenticate.driver.serviceAccountName`, check whether a client-credential property (CA cert, client cert, OAuth token) was also set — Spark may have discarded the ServiceAccount.

### 7. Confirm the RoleBinding points at the right ServiceAccount

```bash
kubectl describe rolebinding spark-driver-binding -n spark-jobs
```

Look for `Subjects: ServiceAccount spark-jobs/spark-driver`. A binding to `default/default` while Spark submits as `spark-driver` is a common misconfiguration.

### 8. Check for the `system:anonymous` symptom

```bash
# Typical error in driver logs when authentication is misconfigured
kubectl logs <driver-pod> -n spark-jobs | grep -i 'system:anonymous'
```

`User "system:anonymous" cannot watch resource "pods"` means the driver is not presenting a valid ServiceAccount token — usually because the ServiceAccount was never created, the RoleBinding is wrong, or the token secret is not associated with the ServiceAccount.

## Common failures & fixes

- **Driver starts but zero executors are created; driver log shows `Forbidden` on Pod creation**
  - Cause: The driver Pod is using the `default` ServiceAccount, which lacks `create pods` permission, or the named ServiceAccount has no RoleBinding.
  - Fix: Set `spark.kubernetes.authenticate.driver.serviceAccountName` to a ServiceAccount with the Role from section 1. Verify with `kubectl auth can-i create pods --as=system:serviceaccount:<ns>:<sa>`.

- **`User "system:anonymous" cannot watch resource "pods"`**
  - Cause: The driver is not presenting a valid ServiceAccount token — the ServiceAccount may not exist, the RoleBinding subject is wrong, or the token secret does not belong to the ServiceAccount.
  - Fix: Confirm the ServiceAccount exists, the RoleBinding subject is `ServiceAccount <ns>/<sa>`, and the driver Pod's `serviceAccountName` matches.

- **Driver Pod's `serviceAccountName` is `default` despite setting it in `spark-submit`**
  - Cause: A client-credential property (`caCertFile`, `clientCertFile`, `clientKeyFile`, or `oauthToken`) was also set. Spark's intended precedence skips the ServiceAccount when client credentials are present, and the Pod falls back to `default`.
  - Fix: Remove the client-credential properties and use the ServiceAccount token path. If client credentials are required, explicitly bind the needed permissions to the `default` ServiceAccount (less secure) or use a different authentication flow.

- **RBAC is granted but executors still fail to start**
  - Cause: The RoleBinding points at the wrong ServiceAccount (for example `default:default` instead of `default:spark`), or the Role is in a different namespace from the driver.
  - Fix: Inspect `kubectl describe rolebinding` and confirm the subject namespace and name. Remember that a namespaced `Role` only applies in its own namespace.

- **Driver creates executor Pods but the headless Service creation fails**
  - Cause: The Role covers `pods` but not `services`.
  - Fix: Add `services` to the Role's resource list with `create, get, list, watch, delete, update, patch`.

- **Executors start but data access fails with `AccessDenied` or `NoCredentialsError`**
  - Cause: The ServiceAccount has Kubernetes RBAC but no cloud identity (IRSA role annotation or Workload Identity mapping). RBAC and cloud identity are separate layers.
  - Fix: Annotate the ServiceAccount with the IAM role ARN (AWS IRSA) or map it to a Google ServiceAccount (GKE Workload Identity). Confirm the executors also use a ServiceAccount with the same cloud identity if they read data.

- **A broad `edit` or `cluster-admin` binding is used because “it works”**
  - Cause: The official documentation example uses the `edit` ClusterRole, which grants more than the driver needs.
  - Fix: Replace it with a namespaced Role listing only `pods`, `services`, and `configmaps` and the verbs the driver actually uses.

- **Multiple Spark jobs share one ServiceAccount and one job's permissions break another**
  - Cause: All jobs use the same ServiceAccount and Role; a change for one job affects all.
  - Fix: Give each job or team its own ServiceAccount and RoleBinding, following the “one ServiceAccount per task” pattern. This also isolates cloud-identity permissions if different jobs need different S3 prefixes.

- **The driver ServiceAccount is confused with the Spark Operator's ServiceAccount**
  - Cause: The operator (for example EMR on EKS or the Spark Operator) has a separate ServiceAccount with broader permissions to manage `SparkApplication` resources and Pods.
  - Fix: Treat them as two identities: the **operator** ServiceAccount manages job resources; the **driver** ServiceAccount manages executor Pods and Services. Only the driver ServiceAccount needs to be passed via `driver.serviceAccountName` or `spark.kubernetes.authenticate.driver.serviceAccountName`.

## References

- [Spark on Kubernetes RBAC: driver permissions and namespaced Role](https://github.com/sarangambekar1997/data-engineering-handbook/blob/main/docs/06-infrastructure/kubernetes-for-de.md#2) — driver needs `pods`, `services`, `configmaps` with create/get/list/watch/delete/update; Role is sufficient
- [Apache Spark documentation: Running on Kubernetes — RBAC](https://spark.apache.org/docs/latest/running-on-kubernetes.html) — driver ServiceAccount, default account fallback, `spark.kubernetes.authenticate.driver.serviceAccountName`
- [SPARK-58872: driver credentials precedence drops the driver ServiceAccount](https://issues.apache.org/jira/browse/SPARK-58872) — ServiceAccount skipped when client credentials are present; fallback to `default`
- [SPARK-26295: serviceAccountName not set in client mode](https://issues.apache.org/jira/browse/SPARK-26295) — client mode uses `spark.kubernetes.authenticate.serviceAccountName`
- [Volcengine: anonymous user Pod permission error](https://www.volcengine.com/article/2508892#1) — `system:anonymous` symptom, RoleBinding subject mismatch, fix steps
- [AWS EMR on EKS: Spark service account and role](https://docs.aws.amazon.com/ja_jp/emr/latest/EMR-on-EKS-DevelopmentGuide/emr-on-eks-dev-guide.pdf#getting-started#20) — driver needs create/get/list/patch/delete on executor Pods and headless Service; wildcard verbs on pods/services/configmaps/PVCs
- [AWS EMR on EKS: IRSA for Spark driver ServiceAccount](https://docs.aws.amazon.com/id_id/emr/latest/EMR-on-EKS-DevelopmentGuide/emr-on-eks-dev-guide.pdf#20) — `eksctl create iamserviceaccount` binds an IAM role to the driver ServiceAccount
- [GKE Managed Service for Apache Spark: Workload Identity and spark-driver KSA](https://docs.cloud.google.com/managed-spark/docs/guides/dpgke/gke-iam) — `spark-driver` Kubernetes ServiceAccount mapped to a GSA
- [Spark OIDC credential propagation SPIP (SPARK-57703)](https://issues.apache.org/jira/browse/SPARK-57703) — no Spark-level OIDC propagation from driver to executors; Pods access cloud storage as their ServiceAccount
- [Kubernetes RBAC: Role vs ClusterRole for Spark driver](https://apache.googlesource.com/spark/+/7ab165b7061d9acc26523227076056e94354d204%5E%21/) — namespaced Role is sufficient because the driver creates executor Pods in the same namespace
