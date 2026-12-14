# Experiment 3 — Multi-Node Kubernetes Cluster on Windows (`kind`)

**Course:** Cloud Computing Laboratory  
**Topic:** Setting up a 3-node Kubernetes cluster (1 control plane + 2 workers) using `kind` on Windows, deploying NGINX, scaling replicas, and verifying self-healing.

---

## Contents

- [Summary](#summary)
- [Environment & Tool Versions](#environment--tool-versions)
- [Cluster Architecture](#cluster-architecture)
- [Procedure & Execution](#procedure--execution)
- [Results & Observations](#results--observations)
- [Visual Analysis](#visual-analysis)
- [Limitations & Troubleshooting](#limitations--troubleshooting)
- [Repository Structure & Reproduction](#repository-structure--reproduction)

---

## Summary

This experiment builds a local three-node Kubernetes cluster (`v1.37.0`) on Windows using **kind** (Kubernetes IN Docker), where each Kubernetes node runs inside a Docker container backed by WSL 2. An NGINX `Deployment` (`web`) is deployed across the cluster and tested for scheduling behavior, horizontal scaling, and controller-driven self-healing:

- **Cluster health:** All 3 nodes (`kind-control-plane`, `kind-worker`, `kind-worker2`) reached `Ready`, and all 12 system Pods in `kube-system` ran with `0` restarts.
- **Initial deployment (3 replicas):** `kube-scheduler` placed 1 Pod on `kind-worker` and 2 Pods on `kind-worker2` (0 on the control plane). First-Pod startup took `97 s`, of which `96.352 s` was pulling the `63,903,938`-byte `nginx` image.
- **Horizontal scaling (3 → 6 replicas):** Scaling via `kubectl scale` evened out worker distribution to `3 + 3`; newly scheduled Pods reached `Running` within `10 s` using the cached image.
- **Self-healing:** Deleting Pod `web-5fc9f4bf66-6bm4p` triggered the ReplicaSet controller to create a replacement (`web-5fc9f4bf66-bkrvs`), restoring `6/6 Running` within `14 s` (new Pod name and IP).

---

## Environment & Tool Versions

Recorded from [`results/processed/tool_versions.csv`](results/processed/tool_versions.csv) and [`results/processed/cluster_nodes.csv`](results/processed/cluster_nodes.csv):

| Component | Version / Details |
| --- | --- |
| Host OS & Shell | Windows · PowerShell |
| Docker Desktop / Engine | `4.97.0` (`244584`) · Engine `29.9.2` (`desktop-linux`, WSL 2 backend) |
| Container Runtime | `containerd v2.4.2` · `runc 1.5.2` |
| `kubectl` | `v1.36.1` (Kustomize `v5.8.1`) |
| `kind` | `v0.33.0` (`go1.26.7`, `windows/amd64`) |
| Kubernetes Nodes | `v1.37.0` (`kindest/node:v1.37.0`) |
| API Server Endpoint | `https://127.0.0.1:7295` (`127.0.0.1:7295->6443/tcp`) |

---

## Cluster Architecture

```text
+-------------------------------------------------------------------+
| Windows Host + Docker Desktop (WSL 2 Linux Engine)                |
|                                                                   |
|  +---------------------------+                                    |
|  | kind-control-plane        |  172.18.0.4 | 127.0.0.1:7295->6443 |
|  | kube-apiserver, etcd,     |                                    |
|  | kube-scheduler,           |                                    |
|  | kube-controller-manager,  |                                    |
|  | CoreDNS (x2),             |                                    |
|  | kube-proxy, kindnet       |                                    |
|  +-------------+-------------+                                    |
|                |                                                  |
|      +---------+---------+                                        |
|      |                   |                                        |
|      v                   v                                        |
|  +---------------+   +---------------+                            |
|  | kind-worker   |   | kind-worker2  |                            |
|  | 172.18.0.2    |   | 172.18.0.3    |                            |
|  | 10.244.2.x    |   | 10.244.1.x    |                            |
|  | kube-proxy    |   | kube-proxy    |                            |
|  | kindnet       |   | kindnet       |                            |
|  | web Pods (3)  |   | web Pods (3)  |                            |
|  +---------------+   +---------------+                            |
+-------------------------------------------------------------------+
```

### Node & System Pod Breakdown

- **Control-plane node (`kind-control-plane`, `172.18.0.4`):** Hosts 8 system Pods (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, 2 `CoreDNS` Pods on `10.244.0.2`–`.3`, plus `kube-proxy` and `kindnet`). Carries the control-plane taint so user workloads do not schedule here.
- **Worker nodes (`kind-worker` `172.18.0.2`, `kind-worker2` `172.18.0.3`):** Each runs 2 DaemonSet system Pods (`kube-proxy` and `kindnet`) and hosts application Pods (`10.244.2.x` on `kind-worker`, `10.244.1.x` on `kind-worker2`).

---

## Procedure & Execution

### 1. Tool & Runtime Verification
Verified Docker daemon connectivity, container execution (`hello-world`), `kubectl`, and `kind`:

```powershell
docker version
docker run hello-world
kubectl version --client
kind version
```

![Tool verification and lab folder](screenshots/01_docker_version_and_hello_world.png)
![kubectl and kind versions](screenshots/02_kubectl_kind_versions_and_lab_folder.png)

### 2. Three-Node Cluster Configuration (`k8s/kind-config.yaml`)

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```

```powershell
kind create cluster --config k8s/kind-config.yaml
kubectl cluster-info --context kind-kind
kubectl get nodes
docker ps
kubectl get pods -n kube-system -o wide
```

![Cluster creation](screenshots/03_kind_config_file_and_create_cluster.png)
![Cluster status and system Pods](screenshots/04_cluster_info_nodes_docker_ps_system_pods.png)

### 3. NGINX Deployment (`replicas=3`)
Created the `web` Deployment (which manages a `ReplicaSet` `web-5fc9f4bf66`) and inspected Pod placement and lifecycle events:

```powershell
kubectl create deployment web --image=nginx --replicas=3
kubectl get deployments
kubectl get pods -o wide
kubectl describe pod web-5fc9f4bf66-6bm4p
```

![NGINX deployment 3 replicas](screenshots/05_nginx_deployment_3_replicas_pod_placement.png)
![Pod description details](screenshots/06_describe_pod_details.png)

### 4. Scaling (`replicas=6`) & Self-Healing
Scaled the Deployment to 6 replicas, then deleted one running Pod to observe ReplicaSet reconciliation:

```powershell
kubectl scale deployment web --replicas=6
kubectl get pods -o wide
kubectl delete pod web-5fc9f4bf66-6bm4p
kubectl get pods
```

![Scaling and self-healing](screenshots/07_pod_events_scale_to_6_and_self_healing.png)

---

## Results & Observations

### Replica Checkpoints

| Stage | Command | Timing | Desired | Running | `kind-worker` | `kind-worker2` | `kind-control-plane` |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Initial create | `kubectl get deployments` | `7 s` after create | 3 | 0 | — | — | 0 |
| Image pulling | `kubectl get pods -o wide` | `20 s` after create | 3 | 0 | 1 | 2 | 0 |
| Steady 3 replicas | `kubectl get pods -o wide` | ~15 min later | 3 | 3 | 1 | 2 | 0 |
| Scaled to 6 | `kubectl get pods -o wide` | `10 s` after scale | 6 | 6 | 3 | 3 | 0 |
| Self-healing | `kubectl get pods` | `14 s` after delete | 6 | 6 | 3 | 3 | 0 |

### First-Pod Startup Breakdown (`web-5fc9f4bf66-6bm4p`)

| Event | Source | Timestamp (IST) | Elapsed | Detail |
| --- | --- | --- | ---: | --- |
| `Scheduled` | `default-scheduler` | `18:45:05` | `0.0 s` | Assigned to `kind-worker` |
| `Pulling` | `kubelet` | `18:45:05` | `0.0 s` | Started pulling `nginx` |
| `Pulled` | `kubelet` | `18:46:41` | `96.352 s` | Downloaded `63,903,938` bytes |
| `Created` / `Started` | `kubelet` | `18:46:42` | `97.0 s` | Container running (QoS: `BestEffort`) |

### Key Takeaways

- **Control loop consistency:** Both `kubectl scale` (increasing desired replicas) and `kubectl delete pod` (reducing actual replicas) are reconciled by the same `ReplicaSet` control loop.
- **Image caching dominates startup latency:** Pulling `nginx` accounted for ~99% of initial startup time (`96.4 s` of `97 s`); subsequent Pods scaled up (`10 s`) or replaced (`14 s`) within seconds once cached on both workers.
- **Pod immutability:** Deleted Pod `web-5fc9f4bf66-6bm4p` was replaced by `web-5fc9f4bf66-bkrvs` with a new Pod IP, illustrating why client access must use a Kubernetes `Service` rather than Pod IPs (covered in Experiment 4).

---

## Visual Analysis

All figures are generated from [`results/processed/`](results/processed) via [`scripts/generate_graphs.py`](scripts/generate_graphs.py).

![Cluster architecture](graphs/01_cluster_architecture.png)
![System Pods per node](graphs/02_system_pods_per_node.png)
![Web Pod placement](graphs/03_web_pod_placement.png)
![Desired vs running replicas](graphs/04_desired_vs_running.png)
![Pod startup breakdown](graphs/05_pod_startup_time.png)
![Pod lifetimes and self-healing](graphs/06_pod_lifetimes_self_healing.png)
![Summary dashboard](graphs/07_summary_dashboard.png)

---

## Limitations & Troubleshooting

- **Single-host simulation:** All 3 `kind` nodes share one Windows host and WSL 2 VM, so hardware-level node failures are not simulated.
- **AGE rounding:** `kubectl` rounds `AGE` above 10 minutes to whole minutes, making long-lived Pod durations approximate while new Pod ages (`10 s`, `14 s`) serve as upper bounds for scale/recovery completion.
- **Common issues:**
  - *Docker daemon error:* Ensure Docker Desktop is running with the WSL 2 Linux backend.
  - *`NotReady` nodes:* Wait 1–2 minutes for CNI (`kindnet`) initialization; recreate with `kind delete cluster` if stuck.
  - *`ImagePullBackOff`:* Verify network access and image spelling via `kubectl describe pod <pod-name>`.

---

## Repository Structure & Reproduction

```text
cc_lab_exp03/
├── k8s/
│   └── kind-config.yaml         # 1 control-plane + 2 worker kind topology
├── scripts/
│   ├── lab_commands.ps1         # Ordered PowerShell command reference
│   └── generate_graphs.py       # Matplotlib visualization generator
├── results/
│   ├── raw/                     # Captured terminal outputs (01–06)
│   └── processed/               # Structured CSV datasets used for charts/tables
├── screenshots/                 # Execution screenshots (01–07)
├── graphs/                      # Generated figures (01–07)
└── README.md
```

To regenerate charts locally:

```powershell
pip install matplotlib pandas
python scripts/generate_graphs.py
```

To clean up the Deployment and cluster when finished (note: Experiment 4 reuses this cluster):

```powershell
kubectl delete deployment web
kind delete cluster
```
