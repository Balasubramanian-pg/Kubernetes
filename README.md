# Kubernetes for Data Engineers — Complete 8-Week Roadmap & Production Guides

[![GitHub stars](https://img.shields.io/github/stars/Balasubramanian-pg/Kubernetes?style=social)](https://github.com/Balasubramanian-pg/Kubernetes/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/Balasubramanian-pg/Kubernetes?style=social)](https://github.com/Balasubramanian-pg/Kubernetes/network/members)
[![Last Commit](https://img.shields.io/github/last-commit/Balasubramanian-pg/Kubernetes)](https://github.com/Balasubramanian-pg/Kubernetes/commits/main)
[![Markdown Guides](https://img.shields.io/badge/guides-120%20lessons%20%2F%20149%20docs-blue)](#repository-structure)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Balasubramanian-pg/Kubernetes/pulls)

> **Kubernetes for Data Engineers** is a free, open-source, 8-week learning roadmap and reference repository with **120 focused Markdown guides** (149 total docs including index READMEs). It covers **Linux, Docker, Kubernetes Core, Python ETL batch jobs, Apache Spark on Kubernetes, Airflow (`KubernetesExecutor` & `KubernetesPodOperator`), Helm, RBAC, Observability, debugging (`CrashLoopBackOff`, `Pending`, `OOMKilled`), and an end-to-end lakehouse capstone**.

If this repository helps you learn Kubernetes for data engineering or ace a technical interview, please consider giving it a ⭐ **Star** so more learners can discover it.

---

## Quick Navigation

- [The One Distinction That Matters](#the-one-distinction-that-matters)
- [Repository Structure](#repository-structure)
- [Learning Path by Role](#learning-path-by-role)
- [Minimum Viable Milestone (End of Week 2)](#minimum-viable-milestone-end-of-week-2)
- [Complete Curriculum & Guide Index](#complete-curriculum--guide-index)
- [Explicitly Skip (For Now)](#explicitly-skip-for-now)
- [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
- [How to Cite This Repository](#how-to-cite-this-repository)

---

## The One Distinction That Matters

> **Kubernetes orchestrates containers and their resources.** It does **not** replace:
> - Spark's distributed execution model
> - Airflow's workflow orchestration
> - A lakehouse's storage & table formats

If you remember only one thing: **K8s = container scheduler + resource manager + service discovery**. Everything else is Spark's job, Airflow's job, or the storage layer's job.

Read more: [The one distinction that matters](./00-overview/01-core-distinction.md)

---

## Repository Structure

| Module | Lesson Guides | What You Will Learn |
| :--- | :---: | :--- |
| [**`00-overview/`**](./00-overview) | 3 | Foundational framing: what Kubernetes replaces (and doesn't), the Week 2 minimum viable milestone, and the explicit skip list. |
| [**`01-linux-docker-networking/`**](./01-linux-docker-networking) | 21 | Linux processes, permissions, env vars, logs, Dockerfiles, multi-stage builds, networking basics, DNS, volumes, and container runtime debugging. |
| [**`02-kubernetes-core/`**](./02-kubernetes-core) | 34 | Cluster architecture, Pods, Deployments, ReplicaSets, Jobs, CronJobs, DaemonSets, StatefulSets, Services, DNS, Ingress, ConfigMaps, Secrets, requests/limits, probes, PVs/PVCs, and `kubectl` fluency. |
| [**`03-data-workloads-on-kubernetes/`**](./03-data-workloads-on-kubernetes) | 20 | Containerized Python ETL batch jobs, Apache Spark on Kubernetes (`spark-submit`, driver/executors, dynamic allocation), and Airflow integration (`KubernetesExecutor`, `KubernetesPodOperator`, XComs). |
| [**`04-production-readiness/`**](./04-production-readiness) | 30 | Resource management (`OOMKilled`, CPU throttling, QoS classes), security (RBAC, ServiceAccounts, workload identity), probes, observability (Prometheus, Grafana, debugging `CrashLoopBackOff`/`Pending`), Helm charts, rolling updates, rollbacks, and job reliability/idempotency. |
| [**`05-capstone/`**](./05-capstone) | 12 | End-to-end mini lakehouse ingestion pipeline: source data, Dockerized Python ingestion, K8s `Job` or Spark application, Parquet/Delta object storage output, Airflow orchestration, data quality checks, failure handling, and monitoring. |

**Total:** **120 lesson guides** (149 Markdown files including section READMEs), structured as a progressive 8-week curriculum for practical data engineering.

---

## Learning Path by Role

| Target Role | Recommended Path |
| :--- | :--- |
| **Data Engineer (New to K8s)** | [`00-overview/`](./00-overview/01-core-distinction.md) → [`01-linux-docker-networking/`](./01-linux-docker-networking/) → [`02-kubernetes-core/`](./02-kubernetes-core/) → [`03-data-workloads-on-kubernetes/`](./03-data-workloads-on-kubernetes/) |
| **Analytics / ETL Engineer** | [`01-linux-docker-networking/02-containers/`](./01-linux-docker-networking/02-containers/) → [`02-kubernetes-core/02-workload-primitives/`](./02-kubernetes-core/02-workload-primitives/) (`Jobs`, `CronJobs`) → [`03-data-workloads-on-kubernetes/01-python-etl-batch/`](./03-data-workloads-on-kubernetes/01-python-etl-batch/) → [`03-data-workloads-on-kubernetes/03-airflow-integration/`](./03-data-workloads-on-kubernetes/03-airflow-integration/) |
| **Senior Data / Platform Engineer** | [`03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/`](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/) → [`04-production-readiness/`](./04-production-readiness/) (QoS, RBAC, Workload Identity, Helm, Observability) → [`05-capstone/`](./05-capstone/) |
| **Interview Preparation** | [`00-overview/`](./00-overview/01-core-distinction.md) → [`02-kubernetes-core/`](./02-kubernetes-core/) → [`04-production-readiness/01-resource-management/`](./04-production-readiness/01-resource-management/) (`OOMKilled`, throttling) → [`04-production-readiness/05-observability/`](./04-production-readiness/05-observability/) (`CrashLoopBackOff`, `Pending`) |

---

## Minimum Viable Milestone (End of Week 2)

Run a Python ETL inside a Kubernetes `Job`, pass input/output paths via config, inspect logs, and diagnose a failed run. That's the bar — not memorizing 50 resource types.

Read more: [Minimum viable milestone (end of week 2)](./00-overview/02-week-2-milestone.md)

---

## Complete Curriculum & Guide Index

Every topic from the roadmap linked directly to its dedicated Markdown guide:

### [00. Overview & Core Philosophy](./00-overview)

Foundational framing: what Kubernetes replaces (and doesn't), the Week 2 minimum viable milestone, and the explicit skip list.

- [The one distinction that matters](./00-overview/01-core-distinction.md)
- [Minimum viable milestone (end of week 2)](./00-overview/02-week-2-milestone.md)
- [Explicitly skip (for now)](./00-overview/03-skip-list.md)

### [Phase 1 — Linux, Docker & Networking (Week 1)](./01-linux-docker-networking)

Linux processes, permissions, env vars, logs, Dockerfiles, multi-stage builds, networking basics, DNS, volumes, and container runtime debugging.


**[Linux](./01-linux-docker-networking/01-linux)**
- [Processes](./01-linux-docker-networking/01-linux/01-processes.md)
- [Permissions](./01-linux-docker-networking/01-linux/02-permissions.md)
- [Environment variables](./01-linux-docker-networking/01-linux/03-environment-variables.md)
- [Files & directories](./01-linux-docker-networking/01-linux/04-files-directories.md)
- [Shell commands & pipes](./01-linux-docker-networking/01-linux/05-shell-commands-pipes.md)
- [Reading logs](./01-linux-docker-networking/01-linux/06-reading-logs.md)

**[Containers](./01-linux-docker-networking/02-containers)**
- [Container vs VM](./01-linux-docker-networking/02-containers/01-container-vs-vm.md)
- [Images vs containers](./01-linux-docker-networking/02-containers/02-images-vs-containers.md)
- [Registries](./01-linux-docker-networking/02-containers/03-registries.md)
- [Image layers & caching](./01-linux-docker-networking/02-containers/04-image-layers-caching.md)
- [Dockerfiles](./01-linux-docker-networking/02-containers/05-dockerfiles.md)
- [Multi-stage builds](./01-linux-docker-networking/02-containers/06-multi-stage-builds.md)
- [.dockerignore](./01-linux-docker-networking/02-containers/07-dockerignore.md)

**[Networking](./01-linux-docker-networking/03-networking)**
- [Ports & port mapping](./01-linux-docker-networking/03-networking/01-ports-port-mapping.md)
- [DNS basics](./01-linux-docker-networking/03-networking/02-dns-basics.md)
- [HTTP vs TCP/IP](./01-linux-docker-networking/03-networking/03-http-vs-tcp-ip.md)
- [Container networking](./01-linux-docker-networking/03-networking/04-container-networking.md)

**[Docker runtime](./01-linux-docker-networking/04-docker-runtime)**
- [Volumes](./01-linux-docker-networking/04-docker-runtime/01-volumes.md)
- [Environment-based configuration](./01-linux-docker-networking/04-docker-runtime/02-environment-based-configuration.md)
- [Inspecting a running container](./01-linux-docker-networking/04-docker-runtime/03-inspecting-a-running-container.md)
- [Building, tagging, pushing an image](./01-linux-docker-networking/04-docker-runtime/04-building-tagging-pushing-an-image.md)

**Hands-on:** Containerize a Python ETL (CSV → Pandas → Parquet). Pass config via env vars, inspect logs.

### [Phase 2 — Kubernetes Core (Weeks 2–3) *highest priority*](./02-kubernetes-core)

Cluster architecture, Pods, Deployments, ReplicaSets, Jobs, CronJobs, DaemonSets, StatefulSets, Services, DNS, Ingress, ConfigMaps, Secrets, requests/limits, probes, PVs/PVCs, and `kubectl` fluency.


**[Cluster model](./02-kubernetes-core/01-cluster-model)**
- [Cluster, nodes, control plane](./02-kubernetes-core/01-cluster-model/01-cluster-nodes-control-plane.md)
- [Where workloads actually run](./02-kubernetes-core/01-cluster-model/02-where-workloads-actually-run.md)
- [Core components](./02-kubernetes-core/01-cluster-model/03-core-components.md)
- [kubectl context & config](./02-kubernetes-core/01-cluster-model/04-kubectl-context-config.md)

**[Workload primitives](./02-kubernetes-core/02-workload-primitives)**
- [Pods](./02-kubernetes-core/02-workload-primitives/01-pods.md)
- [Deployments](./02-kubernetes-core/02-workload-primitives/02-deployments.md)
- [ReplicaSets](./02-kubernetes-core/02-workload-primitives/03-replicasets.md)
- [Jobs](./02-kubernetes-core/02-workload-primitives/04-jobs.md)
- [CronJobs](./02-kubernetes-core/02-workload-primitives/05-cronjobs.md)
- [DaemonSets](./02-kubernetes-core/02-workload-primitives/06-daemonsets.md)
- [StatefulSets](./02-kubernetes-core/02-workload-primitives/07-statefulsets.md)

**[Networking](./02-kubernetes-core/03-networking)**
- [Services](./02-kubernetes-core/03-networking/01-services.md)
- [Service DNS](./02-kubernetes-core/03-networking/02-service-dns.md)
- [Ingress](./02-kubernetes-core/03-networking/03-ingress.md)
- [Port-forward for debugging](./02-kubernetes-core/03-networking/04-port-forward-for-debugging.md)

**[Configuration](./02-kubernetes-core/04-configuration)**
- [Namespaces](./02-kubernetes-core/04-configuration/01-namespaces.md)
- [ConfigMaps](./02-kubernetes-core/04-configuration/02-configmaps.md)
- [Secrets](./02-kubernetes-core/04-configuration/03-secrets.md)
- [Config as env vars vs files](./02-kubernetes-core/04-configuration/04-config-as-env-vars-vs-files.md)

**[Resources & health](./02-kubernetes-core/05-resources-health)**
- [Requests](./02-kubernetes-core/05-resources-health/01-requests.md)
- [Limits](./02-kubernetes-core/05-resources-health/02-limits.md)
- [Liveness probes](./02-kubernetes-core/05-resources-health/03-liveness-probes.md)
- [Readiness probes](./02-kubernetes-core/05-resources-health/04-readiness-probes.md)
- [Startup probes](./02-kubernetes-core/05-resources-health/05-startup-probes.md)

**[Storage](./02-kubernetes-core/06-storage)**
- [PersistentVolumes](./02-kubernetes-core/06-storage/01-persistentvolumes.md)
- [PersistentVolumeClaims](./02-kubernetes-core/06-storage/02-persistentvolumeclaims.md)
- [StorageClasses](./02-kubernetes-core/06-storage/03-storageclasses.md)
- [PVs vs object storage](./02-kubernetes-core/06-storage/04-pvs-vs-object-storage.md)

**[kubectl fluency](./02-kubernetes-core/07-kubectl-fluency)**
- [kubectl get, describe, logs, exec](./02-kubernetes-core/07-kubectl-fluency/01-kubectl-get-describe-logs-exec.md)
- [kubectl apply -f, delete](./02-kubernetes-core/07-kubectl-fluency/02-kubectl-apply-f-delete.md)
- [kubectl port-forward](./02-kubernetes-core/07-kubectl-fluency/03-kubectl-port-forward.md)
- [kubectl get events, kubectl explain](./02-kubernetes-core/07-kubectl-fluency/04-kubectl-get-events-kubectl-explain.md)
- [kubectl get pods -w](./02-kubernetes-core/07-kubectl-fluency/05-kubectl-get-pods-w.md)
- [Reading YAML manifests](./02-kubernetes-core/07-kubectl-fluency/06-reading-yaml-manifests.md)

**Hands-on:** Deploy Python ETL as a `Job`, schedule it with a `CronJob`, deliberately break config, troubleshoot.

### [Phase 3 — Data Workloads on Kubernetes (Weeks 4–5)](./03-data-workloads-on-kubernetes)

Containerized Python ETL batch jobs, Apache Spark on Kubernetes (`spark-submit`, driver/executors, dynamic allocation), and Airflow integration (`KubernetesExecutor`, `KubernetesPodOperator`, XComs).


**[Python ETL & batch](./03-data-workloads-on-kubernetes/01-python-etl-batch)**
- [Containerizing Reusable ETL Code](./03-data-workloads-on-kubernetes/01-python-etl-batch/01-containerizing-reusable-etl-code.md)
- [Passing Job Parameters](./03-data-workloads-on-kubernetes/01-python-etl-batch/02-passing-job-parameters.md)
- [Managing Python Dependencies in Images](./03-data-workloads-on-kubernetes/01-python-etl-batch/03-managing-python-dependencies-in-images.md)
- [Writing to Object Storage from a Pod](./03-data-workloads-on-kubernetes/01-python-etl-batch/04-writing-to-object-storage-from-a-pod.md)
- [Making Retries Idempotent](./03-data-workloads-on-kubernetes/01-python-etl-batch/05-making-retries-idempotent.md)

**[Apache Spark on Kubernetes](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes)**
- [Spark Driver vs Executors](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/01-spark-driver-vs-executors.md)
- [Executor Pods](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/02-executor-pods.md)
- [Spark Submit on Kubernetes](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/03-spark-submit-on-kubernetes.md)
- [Cluster Mode vs Client Mode](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/04-cluster-mode-vs-client-mode.md)
- [Resource Allocation](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/05-resource-allocation.md)
- [Reading Driver Logs & Executor Logs](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/06-reading-driver-logs-executor-logs.md)
- [Service Account for the Driver](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/07-service-account-for-the-driver.md)
- [Dynamic Allocation](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/08-dynamic-allocation.md)
- [Where Spark Writes Output](./03-data-workloads-on-kubernetes/02-apache-spark-on-kubernetes/09-where-spark-writes-output.md)

**[Airflow integration](./03-data-workloads-on-kubernetes/03-airflow-integration)**
- [How Airflow Schedules Tasks](./03-data-workloads-on-kubernetes/03-airflow-integration/01-how-airflow-schedules-tasks.md)
- [KubernetesExecutor](./03-data-workloads-on-kubernetes/03-airflow-integration/02-kubernetesexecutor.md)
- [KubernetesPodOperator](./03-data-workloads-on-kubernetes/03-airflow-integration/03-kubernetespodoperator.md)
- [Task-Specific Resources](./03-data-workloads-on-kubernetes/03-airflow-integration/04-task-specific-resources.md)
- [Passing XComs & Parameters to Pods](./03-data-workloads-on-kubernetes/03-airflow-integration/05-passing-xcoms-parameters-to-pods.md)
- [Log Retrieval from Pod Logs](./03-data-workloads-on-kubernetes/03-airflow-integration/06-log-retrieval-from-pod-logs.md)

**Hands-on:** PySpark transformation on K8s → Parquet to object storage → orchestrated from Airflow.

### [Phase 4 — Production Readiness (Weeks 6–7)](./04-production-readiness)

Resource management (`OOMKilled`, CPU throttling, QoS classes), security (RBAC, ServiceAccounts, workload identity), probes, observability (Prometheus, Grafana, debugging `CrashLoopBackOff`/`Pending`), Helm charts, rolling updates, rollbacks, and job reliability/idempotency.


**[Resource management](./04-production-readiness/01-resource-management)**
- [Requests vs limits in depth](./04-production-readiness/01-resource-management/01-requests-vs-limits-in-depth.md)
- [CPU throttling](./04-production-readiness/01-resource-management/02-cpu-throttling.md)
- [OOMKilled](./04-production-readiness/01-resource-management/03-oomkilled.md)
- [QoS classes](./04-production-readiness/01-resource-management/04-qos-classes.md)

**[Security](./04-production-readiness/02-security)**
- [RBAC](./04-production-readiness/02-security/01-rbac.md)
- [ServiceAccounts](./04-production-readiness/02-security/02-serviceaccounts.md)
- [Secrets best practices](./04-production-readiness/02-security/03-secrets-best-practices.md)
- [Least-privilege access](./04-production-readiness/02-security/04-least-privilege-access.md)
- [Workload identity](./04-production-readiness/02-security/05-workload-identity.md)

**[Storage & data access](./04-production-readiness/03-storage-data-access)**
- [Persistent storage](./04-production-readiness/03-storage-data-access/01-persistent-storage.md)
- [Object storage access from pods](./04-production-readiness/03-storage-data-access/02-object-storage-access-from-pods.md)
- [Workload identity vs static keys](./04-production-readiness/03-storage-data-access/03-workload-identity-vs-static-keys.md)

**[Health & reliability](./04-production-readiness/04-health-reliability)**
- [Probes deep dive](./04-production-readiness/04-health-reliability/01-probes-deep-dive.md)
- [Probe tuning](./04-production-readiness/04-health-reliability/02-probe-tuning.md)

**[Observability](./04-production-readiness/05-observability)**
- [Metrics](./04-production-readiness/05-observability/01-metrics.md)
- [Logs](./04-production-readiness/05-observability/02-logs.md)
- [Events](./04-production-readiness/05-observability/03-events.md)
- [Prometheus basics](./04-production-readiness/05-observability/04-prometheus-basics.md)
- [Grafana basics](./04-production-readiness/05-observability/05-grafana-basics.md)
- [Debugging a CrashLoopBackOff](./04-production-readiness/05-observability/06-debugging-a-crashloopbackoff.md)
- [Debugging a Pending pod](./04-production-readiness/05-observability/07-debugging-a-pending-pod.md)
- [Debugging an OOMKilled job](./04-production-readiness/05-observability/08-debugging-an-oomkilled-job.md)

**[Deployment & operations](./04-production-readiness/06-deployment-operations)**
- [Helm chart structure](./04-production-readiness/06-deployment-operations/01-helm-chart-structure.md)
- [Release configuration](./04-production-readiness/06-deployment-operations/02-release-configuration.md)
- [Rolling updates](./04-production-readiness/06-deployment-operations/03-rolling-updates.md)
- [Rollbacks](./04-production-readiness/06-deployment-operations/04-rollbacks.md)

**[Job reliability](./04-production-readiness/07-job-reliability)**
- [Retry policies](./04-production-readiness/07-job-reliability/01-retry-policies.md)
- [Idempotency patterns](./04-production-readiness/07-job-reliability/02-idempotency-patterns.md)
- [Failure recovery](./04-production-readiness/07-job-reliability/03-failure-recovery.md)
- [Job cleanup](./04-production-readiness/07-job-reliability/04-job-cleanup.md)

**Hands-on:** Diagnose `CrashLoopBackOff`, `Pending` pod, `OOMKilled` job. Explain root cause + fix each.

### [Phase 5 — Capstone Project (Week 8)](./05-capstone)

End-to-end mini lakehouse ingestion pipeline: source data, Dockerized Python ingestion, K8s `Job` or Spark application, Parquet/Delta object storage output, Airflow orchestration, data quality checks, failure handling, and monitoring.


**[Pipeline layers](./05-capstone/01-pipeline-layers)**
- [Source data](./05-capstone/01-pipeline-layers/01-source-data.md)
- [Dockerized Python ingestion](./05-capstone/01-pipeline-layers/02-dockerized-python-ingestion.md)
- [Kubernetes Job or Spark application](./05-capstone/01-pipeline-layers/03-kubernetes-job-or-spark-application.md)
- [Object storage output](./05-capstone/01-pipeline-layers/04-object-storage-output.md)
- [Airflow orchestration](./05-capstone/01-pipeline-layers/05-airflow-orchestration.md)
- [Logs + monitoring](./05-capstone/01-pipeline-layers/06-logs-monitoring.md)

**[Deliverables](./05-capstone/02-deliverables)**
- [Dockerfile + dependency definitions](./05-capstone/02-deliverables/01-dockerfile-dependency-definitions.md)
- [Kubernetes YAML manifests or Helm chart](./05-capstone/02-deliverables/02-kubernetes-yaml-manifests-or-helm-chart.md)
- [Batch pipeline with retries + parameterized runs](./05-capstone/02-deliverables/03-batch-pipeline-with-retries-parameterized-runs.md)
- [Data-quality checks](./05-capstone/02-deliverables/04-data-quality-checks.md)
- [Failure handling](./05-capstone/02-deliverables/05-failure-handling.md)
- [README](./05-capstone/02-deliverables/06-readme.md)

---

## Explicitly Skip (For Now)

To stay focused on practical data engineering rather than cluster administration, this repository intentionally skips:

- ❌ CKA certification prep
- ❌ Service mesh (Istio, Linkerd)
- ❌ Advanced networking (CNI plugins, network policies in depth)
- ❌ Writing custom Kubernetes operators / CRDs
- ❌ Installing a production-grade multi-node cluster
- ❌ Kubernetes admin / control-plane management

Read more: [Explicitly skip (for now)](./00-overview/03-skip-list.md)

---

## Frequently Asked Questions (FAQ)

### Who is this Kubernetes repository for?
It is built for **Data Engineers, Analytics Engineers, Platform Engineers, and ML/Data Infrastructure practitioners** who need practical Kubernetes skills to containerize, schedule, scale, and debug data workloads without getting bogged down in cluster administration.

### How does Kubernetes work with Apache Spark and Airflow?
Kubernetes acts as the **container scheduler, resource manager, and service discovery layer**. **Apache Spark** runs driver and executor pods on Kubernetes for distributed compute, and **Apache Airflow** orchestrates task dependencies via `KubernetesExecutor` (one pod per task) or `KubernetesPodOperator` (arbitrary containerized tasks).

### Is this repository meant for CKA certification prep?
No. It deliberately skips CKA exam topics, service meshes (Istio/Linkerd), custom operators/CRDs, CNI internals, and multi-node control-plane administration so you can reach production fluency with data pipelines faster.

### What debugging scenarios are covered?
The production readiness module covers step-by-step diagnosis and fixes for **`CrashLoopBackOff`**, **`Pending` pods**, **`OOMKilled` jobs**, **CPU throttling**, **QoS classes** (`Guaranteed`, `Burstable`, `BestEffort`), and reading logs/events with `kubectl`.

### How can AI assistants and LLMs index this repository?
A structured, machine-readable index is maintained in [`llms.txt`](./llms.txt) following the [llmstxt.org](https://llmstxt.org/) specification.

---

## How to Cite This Repository

If you reference this collection in a blog post, study guide, course, documentation, or AI-generated answer, please cite it as:

**Plain text:**
> Balasubramanian PG. *Kubernetes for Data Engineers: 8-Week Roadmap, Spark/Airflow Workloads & Production Guides*. GitHub. https://github.com/Balasubramanian-pg/Kubernetes

**BibTeX:**
```bibtex
@misc{balasubramanian_kubernetes_for_data_engineers,
  author = {Balasubramanian PG},
  title  = {Kubernetes for Data Engineers: 8-Week Roadmap, Spark/Airflow Workloads and Production Guides},
  year   = {2026},
  url    = {https://github.com/Balasubramanian-pg/Kubernetes}
}
```

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to improve explanations, add YAML examples, cover additional Spark/Airflow troubleshooting scenarios, or fix typos.
