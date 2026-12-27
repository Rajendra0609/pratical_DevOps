# Kubernetes Production Operations Lab: 2-Hour Hands-On Practicum

> **Built for:** a bare-metal **kubeadm** cluster with **1 master (control plane) + 2 worker nodes**, **Calico** networking, and internet access.
> **Companion to:** [Kube.md](./Kube.md). Every topic in the guide is practiced in one of the six tasks below.
> **Format:** six timed tasks (20 minutes each) on one application called **"shop"**. Each task builds on the previous one, and in each task you **build → verify → break → recover**.

---

## Table of Contents

- [0. How to Read This Lab](#0-how-to-read-this-lab)
- [1. Lab at a Glance](#1-lab-at-a-glance)
- [2. Your Cluster and the Lab Architecture](#2-your-cluster-and-the-lab-architecture)
- [3. Pre-Lab Setup (not timed)](#3-pre-lab-setup-not-timed)
- [Task 1: Ship the Shop (Golden-Path Release)](#task-1-ship-the-shop-golden-path-release)
- [Task 2: Survive Disruption (Node Maintenance and Autoscaling)](#task-2-survive-disruption-node-maintenance-and-autoscaling)
- [Task 3: Lock It Down (Security and Multi-Tenancy)](#task-3-lock-it-down-security-and-multi-tenancy)
- [Task 4: Measure and Release Safely (Observability, SLOs and Canary)](#task-4-measure-and-release-safely-observability-slos-and-canary)
- [Task 5: Day-2 Operations (Upgrades, etcd Backup and Restore, API Machinery)](#task-5-day-2-operations-upgrades-etcd-backup-and-restore-api-machinery)
- [Task 6: Game Day (Chaos, Incident Response and Readiness Review)](#task-6-game-day-chaos-incident-response-and-readiness-review)
- [7. Scoring Rubric](#7-scoring-rubric)
- [8. Cleanup](#8-cleanup)
- [9. Troubleshooting Quick Reference](#9-troubleshooting-quick-reference)
- [10. Mini Glossary](#10-mini-glossary)
- [11. Version Notes](#11-version-notes)

---

## 0. How to Read This Lab

Every task has the same layout, so you always know where you are:

| Part | What it tells you |
|---|---|
| **In plain words** | The whole task in three sentences. Read this first. |
| **Scenario** | The real-world story: why you are doing this. |
| **Learning objectives** | What you should be able to do afterwards. |
| **Time limit / Prerequisites** | How long you have, and what must already work. |
| **Key concepts** | The 4–6 ideas you need, in simple words. |
| **Implementation steps** | What you build. Every step has a 🎯 goal, the commands, and ✅ the expected result. |
| **Validation criteria** | A checklist proving you finished the task. |
| **Failure-injection exercise** | You break something on purpose, then watch and diagnose it. |
| **Rollback / recovery** | How to fix it the right way. |
| **Production best practices** | What a senior engineer does differently in a real company. |

**Symbols used everywhere**

| Symbol | Meaning |
|---|---|
| 🎯 | Goal of the step |
| `# ...` inside a code block | What the next command does |
| ✅ | What you should see. If you see something different, stop and read the 💡 hint or [Troubleshooting Quick Reference](#9-troubleshooting-quick-reference). |
| 💡 | Explanation or hint |
| ⚠️ | Danger or a common mistake |
| ⭐ | Optional extra. Do it only if you are ahead of time. |

**Where do I type the commands?**
- Run **everything on the master node** as your normal user. `kubectl` and `helm` must work there (kubeadm's `admin.conf` copied to `~/.kube/config`).
- Lines starting with `sudo` need root on the master.
- Lines starting with `ssh $W1` / `ssh $W2` run on a worker node. You need passwordless SSH from the master to both workers, with `sudo` rights.
- Files are created with copy-paste blocks like `cat > file.yaml <<'EOF' … EOF`. Copy the **whole** block, including the final `EOF` line.

**Rules of engagement**
1. **Time boxes are hard.** When the time runs out, jump to the task's *Rollback / recovery* section, restore a working state, and move on.
2. **Read Events first.** When something is wrong: `kubectl describe <thing>`, then scroll to **Events** at the bottom. That tells you *why* in about 80% of cases.
3. **Fix the service first, find the root cause second.** Users care that it works again; the investigation can wait 5 minutes.
4. **Keep notes.** The `note` helper (set up below) writes a timestamped line to `notes.md`. You will use these notes in Task 6.

---

## 1. Lab at a Glance

| # | Task | Time | What you practice |
|---|---|---|---|
| — | Pre-lab setup | ~45 min (not timed) | Storage, ingress, TLS, monitoring and policy add-ons, traffic generator |
| 1 | Ship the Shop | **20 min** | Deployments, StatefulSet with storage, ConfigMaps and Secrets, Services, HTTPS Ingress, Kustomize, backups, rolling back a bad release |
| 2 | Survive Disruption | **20 min** | Spreading pods across nodes and zones, PodDisruptionBudgets, priority, graceful shutdown, HPA autoscaling, draining a node for maintenance |
| 3 | Lock It Down | **20 min** | Pod Security, NetworkPolicies (Calico), RBAC, ServiceAccounts, quotas, Kyverno policies, Sealed Secrets, etcd plaintext risk |
| 4 | Measure and Release Safely | **20 min** | Prometheus, PromQL, SLOs and error budgets, alert rules, Argo Rollouts canary with automatic rollback |
| 5 | Day-2 Operations | **20 min** | Upgrade readiness, certificates, **etcd backup and restore**, CRDs and finalizers, server-side apply conflicts, Helm rollback |
| 6 | Game Day | **20 min** | Chaos testing, multi-fault incident response, postmortem, production readiness review, cost (FinOps) review |
| | **Total** | **120 min** | |

---

## 2. Your Cluster and the Lab Architecture

```mermaid
flowchart TB
  user([You on the master: curl https://shop.local:30443]) --> np
  subgraph M[master: control plane]
    api[kube-apiserver] --- etcd[(etcd)]
    sch[scheduler] --- cm[controller-manager]
  end
  subgraph A[worker1: label zone-a]
    np[NodePort 30443 on every node] --> ing1[ingress-nginx pod]
    fe1[frontend]
    be1[backend]
    co1[checkout]
  end
  subgraph B[worker2: label zone-b]
    ing2[ingress-nginx pod]
    fe2[frontend]
    be2[backend]
    co2[checkout]
    pg[(postgres-0 + local disk)]
    bk[backup CronJob]
  end
  ing1 & ing2 --> fe1 & fe2 & be1 & be2 & co1 & co2
  be1 & be2 --> pg
  bk --> pg
  lg[loadgen: synthetic users] --> ing1 & ing2
  prom[Prometheus + Alertmanager] -. scrapes .-> ing1 & ing2
```

**How the pieces fit together**
- **Two "zones" on two workers.** Real clouds have availability zones. We simulate them by labelling `worker1 = zone-a` and `worker2 = zone-b`. The master keeps its default taint, so **application pods only run on the two workers**.
- **Getting in from outside.** On bare metal there is no cloud load balancer, so the ingress controller is exposed as a **NodePort** (`30443` for HTTPS) on **every** node. The `shop` helper always calls the master's IP, which is never drained.
- **Storage.** The `local-path` provisioner stores volumes on a node's local disk. A local disk cannot move to another node, so **Postgres is pinned to worker2**. Task 2 drains worker1 and never loses the database. (With NFS or Ceph you could remove the pin; see [Step 3.6](#36-storage-for-persistentvolumes).)
- **`loadgen`** is a small pod that sends a request every ~0.2 s and logs the HTTP status code. It acts as your "users", and the `errs` helper turns its logs into an error rate.

---

## 3. Pre-Lab Setup (not timed)

> ⏱️ About 45 minutes, mostly image downloads. Finish everything here and pass the **readiness gate** ([Step 3.11](#311-readiness-gate)) before you start the clock.

### 3.1 Requirements

| Node | Role | Minimum | Why |
|---|---|---|---|
| master | control plane, etcd, where you type | 2 vCPU / 4 GB | API server, etcd, your shell |
| worker1 | app node, `zone-a` | **4 vCPU / 8 GB** | Must hold *all* workloads alone while worker2 is busy |
| worker2 | app node, `zone-b`, hosts Postgres | **4 vCPU / 8 GB** | Must hold *all* workloads alone while worker1 is drained |

- Linux (Ubuntu or similar) with **containerd**, a **kubeadm** cluster running a recent Kubernetes release (**1.33 or newer**), and **Calico** (it enforces NetworkPolicies).
- 20 GB free disk on each worker. SSH from the master to both workers, with `sudo`.
- Internet access from all nodes (Helm charts and images).

### 3.2 Check that the cluster is healthy

```bash
# List the nodes with role, version and internal IP
kubectl get nodes -o wide
```
✅ Expected: three nodes, all `Ready`, and the same `VERSION` on each:
```
NAME      STATUS   ROLES           AGE   VERSION   INTERNAL-IP
master    Ready    control-plane   10d   v1.34.x   192.168.1.10
worker1   Ready    <none>          10d   v1.34.x   192.168.1.11
worker2   Ready    <none>          10d   v1.34.x   192.168.1.12
```

```bash
# Calico pods (installed in calico-system by the operator, or kube-system by the manifest)
kubectl get pods -A -o wide | grep -E 'calico|coredns'
# The master's taint, which keeps app pods off the control plane
kubectl describe node $(kubectl get nodes -l node-role.kubernetes.io/control-plane -o name | head -1) | grep -A1 Taints
```
✅ Expected: one `calico-node-xxxxx` pod per node (3 in total), all `Running`; 2 `coredns` pods `Running`; taint `node-role.kubernetes.io/control-plane:NoSchedule`.

### 3.3 Name the nodes and simulate zones

🎯 Save the node names and the master's IP in variables, and label each worker with a zone.

```bash
mkdir -p ~/k8s-lab && cd ~/k8s-lab
# Find the master and the two workers automatically
CP=$(kubectl get nodes -l node-role.kubernetes.io/control-plane -o jsonpath='{.items[0].metadata.name}')
W1=$(kubectl get nodes -l '!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[0].metadata.name}')
W2=$(kubectl get nodes -l '!node-role.kubernetes.io/control-plane' -o jsonpath='{.items[1].metadata.name}')
NODE_IP=$(kubectl get node "$CP" -o jsonpath='{.status.addresses[?(@.type=="InternalIP")].address}')
echo "master=$CP worker1=$W1 worker2=$W2 master-ip=$NODE_IP"

# Add the standard zone label. The scheduler, PDBs and spread rules all understand this label.
kubectl label node "$W1" topology.kubernetes.io/zone=zone-a --overwrite
kubectl label node "$W2" topology.kubernetes.io/zone=zone-b --overwrite
kubectl get nodes -L topology.kubernetes.io/zone
```
✅ Expected: the echo prints your three names and the master IP; the last command shows a `ZONE` column with `zone-a` and `zone-b` on the workers (empty on the master).

### 3.4 Lab environment file (variables and helper commands)

🎯 Create a file that defines the variables and short helper commands used in every task, and load it automatically in every new terminal.

```bash
cat > ~/k8s-lab/lab-env.sh <<EOF
export LAB=~/k8s-lab
export CP=$CP W1=$W1 W2=$W2 NODE_IP=$NODE_IP
EOF
cat >> ~/k8s-lab/lab-env.sh <<'EOF'
export HTTPS_PORT=30443
alias k=kubectl
export do="--dry-run=client -o yaml"                       # exam habit: kubectl create ... $do > file.yaml
CRI="sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock"

# shop /path   → call the shop over real HTTPS, verifying the certificate with the lab CA
shop() { curl -s --max-time 5 --cacert "$LAB/ca.crt" \
           --resolve "shop.local:$HTTPS_PORT:$NODE_IP" "https://shop.local:$HTTPS_PORT${1:-/}"; }

# errs 60s     → how many loadgen requests failed (5xx or no answer) in the last N seconds
errs() { kubectl logs -n loadgen -l app=loadgen --since="${1:-60s}" --max-log-requests=10 2>/dev/null |
         awk '{n++} $3 ~ /^(5|000)/ {e++} END {printf "requests=%d errors=%d error_ratio=%.4f\n", n, e, (n? e/n : 0)}'; }

# note "text"  → timestamped line in your incident notebook
note() { echo "$(date +%T) $*" | tee -a "$LAB/notes.md"; }

# apply_shop   → the ONLY way the shop is deployed: Git files → server-side apply as "shop-pipeline"
apply_shop() { kubectl apply -k "$LAB/shop/overlays/prod" --server-side --field-manager=shop-pipeline "$@"; }
# diff_shop    → preview what apply_shop WOULD change (exit code 0 = nothing, 1 = differences)
diff_shop()  { kubectl diff  -k "$LAB/shop/overlays/prod" --server-side --field-manager=shop-pipeline "$@"; }

# pq 'promql'  → run a Prometheus query (needs the port-forward started in Task 4)
pq() { curl -s localhost:9090/api/v1/query --data-urlencode "query=$1" |
       jq -r '.data.result[] | "\(.metric | del(.__name__) | tostring)  \(.value[1])"'; }

# etcd_ctl ... → etcdctl with the kubeadm certificates (run on the master)
etcd_ctl() { sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key "$@"; }
EOF
grep -q k8s-lab/lab-env.sh ~/.bashrc || echo 'source ~/k8s-lab/lab-env.sh' >> ~/.bashrc
source ~/k8s-lab/lab-env.sh && echo "LAB=$LAB NODE_IP=$NODE_IP"
```
✅ Expected: `LAB=/home/<you>/k8s-lab NODE_IP=<master ip>`.

| Helper | Use it when |
|---|---|
| `shop /api/healthz` | You want to see what a real user sees |
| `errs 60s` | You want to know whether users are hurting right now (target: `error_ratio=0.0000`) |
| `note "drained worker1"` | Something happened that you want in the incident timeline |
| `apply_shop` | You deploy the shop. Never use `kubectl edit` on the shop. |
| `diff_shop` | You want to review a change before deploying it (like a pull-request review) |
| `pq '<query>'` | You ask Prometheus a question (Task 4 onward) |
| `etcd_ctl ...` | You talk to etcd directly (Tasks 3 and 5) |

### 3.5 Install the command-line tools (on the master)

```bash
# jq (JSON parsing) and curl
sudo apt-get update && sudo apt-get install -y jq curl
# Helm (package manager for Kubernetes)
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
# Argo Rollouts kubectl plugin (canary releases, Task 4)
curl -fsSLo /tmp/kubectl-argo-rollouts https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
sudo install -m 755 /tmp/kubectl-argo-rollouts /usr/local/bin/kubectl-argo-rollouts
# kubeseal (Sealed Secrets CLI, Task 3). Pick the newest "vX.Y.Z" release (not a "helm-" release).
KS=$(curl -s https://api.github.com/repos/bitnami-labs/sealed-secrets/releases | jq -r '[.[]|select(.tag_name|test("^v"))][0].tag_name' | tr -d v)
curl -fsSL "https://github.com/bitnami-labs/sealed-secrets/releases/download/v${KS}/kubeseal-${KS}-linux-amd64.tar.gz" | tar -xz -C /tmp kubeseal
sudo install -m 755 /tmp/kubeseal /usr/local/bin/kubeseal
# etcdctl + etcdutl in the SAME version as your cluster's etcd (Tasks 3 and 5)
ETCD_VER=$(kubectl -n kube-system get pod -l component=etcd -o jsonpath='{.items[0].spec.containers[0].image}' | sed -E 's/.*:v?([0-9]+\.[0-9]+\.[0-9]+).*/\1/')
curl -fsSL "https://github.com/etcd-io/etcd/releases/download/v${ETCD_VER}/etcd-v${ETCD_VER}-linux-amd64.tar.gz" | tar -xz -C /tmp
sudo install -m 755 /tmp/etcd-v${ETCD_VER}-linux-amd64/etcdctl /tmp/etcd-v${ETCD_VER}-linux-amd64/etcdutl /usr/local/bin/
# Confirm every tool answers
helm version --short; kubectl argo rollouts version --short; kubeseal --version; etcdctl version | head -1; etcd_ctl endpoint health
```
✅ Expected: four version lines, then `https://127.0.0.1:2379 is healthy: successfully committed proposal`.
💡 On ARM servers, replace `amd64` with `arm64` in the download URLs.

### 3.6 Storage for PersistentVolumes

🎯 Give the cluster a **default StorageClass** so a PersistentVolumeClaim (PVC) automatically gets a disk.

```bash
# Install Rancher's local-path provisioner: each volume is a folder on the node's disk (/opt/local-path-provisioner)
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.31/deploy/local-path-storage.yaml
# Mark it as the default StorageClass (used when a PVC names no class)
kubectl patch storageclass local-path -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
kubectl get storageclass
```
✅ Expected: `local-path (default)   rancher.io/local-path   Delete   WaitForFirstConsumer`.
💡 `WaitForFirstConsumer` means the disk is created only when a pod using it is scheduled, on **that pod's node**. From then on the pod is tied to that node.

> **Have NFS instead?** Install `nfs-subdir-external-provisioner` (Helm chart `nfs-subdir-external-provisioner/nfs-subdir-external-provisioner`, `--set nfs.server=<ip> --set nfs.path=<export> --set storageClass.defaultClass=true`). NFS volumes can follow a pod to any node, so you could remove the "pin Postgres to worker2" rule in Task 1. Keep the pin anyway the first time, so your results match this guide.

### 3.7 Metrics and monitoring

```bash
helm repo add metrics-server       https://kubernetes-sigs.github.io/metrics-server/
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add ingress-nginx        https://kubernetes.github.io/ingress-nginx
helm repo add jetstack             https://charts.jetstack.io
helm repo add argo                 https://argoproj.github.io/argo-helm
helm repo add kyverno              https://kyverno.github.io/kyverno/
helm repo add sealed-secrets       https://bitnami-labs.github.io/sealed-secrets
helm repo add kedacore             https://kedacore.github.io/charts
helm repo update

# metrics-server: CPU/memory numbers for "kubectl top" and the HPA.
# kubeadm kubelets use self-signed serving certificates, so the lab skips verification (see the 💡 below).
helm upgrade --install metrics-server metrics-server/metrics-server -n kube-system --set 'args={--kubelet-insecure-tls}'

# kube-prometheus-stack: Prometheus + Alertmanager + Grafana + node and kube-state metrics.
# The "...NilUsesHelmValues=false" flags let Prometheus pick up rules and monitors from ANY namespace.
# kubeadm binds controller-manager, scheduler, etcd and kube-proxy metrics to 127.0.0.1, so we skip them
# (otherwise you get permanent, confusing "TargetDown" alerts).
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.podMonitorSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.ruleSelectorNilUsesHelmValues=false \
  --set prometheus.prometheusSpec.retention=12h \
  --set kubeControllerManager.enabled=false --set kubeScheduler.enabled=false \
  --set kubeEtcd.enabled=false --set kubeProxy.enabled=false \
  --set grafana.adminPassword='lab-only-change-me'
kubectl -n monitoring get pods
```
✅ Expected after 2–4 minutes: all `monitoring` pods `Running`, including `prometheus-monitoring-kube-prometheus-prometheus-0` (2/2) and `alertmanager-...-0`.
💡 **Production:** instead of `--kubelet-insecure-tls`, set `serverTLSBootstrap: true` in the kubelet config and approve the kubelet CSRs, so metrics-server can verify every kubelet.

### 3.8 Ingress controller (the front door)

```bash
mkdir -p $LAB/platform && cd $LAB
cat > platform/ingress-nginx-values.yaml <<'EOF'
controller:
  replicaCount: 2                        # one per worker: losing a node does not close the front door
  service:
    type: NodePort                       # bare metal: no cloud load balancer
    nodePorts: { http: 30080, https: 30443 }
  ingressClassResource: { default: true }
  affinity:
    podAntiAffinity:                     # prefer to put the two replicas on different nodes
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels: { app.kubernetes.io/name: ingress-nginx, app.kubernetes.io/component: controller }
  metrics:
    enabled: true
    serviceMonitor: { enabled: true }    # Prometheus scrapes request counts and status codes (Task 4)
EOF
# Install AFTER kube-prometheus-stack, so the ServiceMonitor type already exists
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace \
  -f platform/ingress-nginx-values.yaml
kubectl -n ingress-nginx rollout status deploy/ingress-nginx-controller --timeout=180s
kubectl -n ingress-nginx get pods -o wide; kubectl -n ingress-nginx get svc ingress-nginx-controller
```
✅ Expected: two controller pods, one on each worker; the Service shows `443:30443/TCP`.
💡 `curl -k https://$NODE_IP:30443` now returns `404 Not Found` from nginx. That is correct: no Ingress rules exist yet.
⚠️ The ingress-nginx project is **retired upstream** (no new features or fixes since March 2026). The lab uses it because Kube.md teaches it; plan Gateway API for real production.

### 3.9 Other platform add-ons and the lab certificate authority

```bash
# cert-manager: issues and renews TLS certificates
helm upgrade --install cert-manager jetstack/cert-manager -n cert-manager --create-namespace --set crds.enabled=true
# Argo Rollouts: canary releases (Task 4)
helm upgrade --install argo-rollouts argo/argo-rollouts -n argo-rollouts --create-namespace
# Kyverno: policy engine that accepts or rejects objects (Task 3)
helm upgrade --install kyverno kyverno/kyverno -n kyverno --create-namespace
# Sealed Secrets: encrypts secrets so they are safe to store in Git (Task 3)
helm upgrade --install sealed-secrets sealed-secrets/sealed-secrets -n kube-system
# ⭐ optional: KEDA, event-driven autoscaling (Task 2 extra)
helm upgrade --install keda kedacore/keda -n keda --create-namespace
helm list -A
```
✅ Expected: every release `STATUS: deployed`.

🎯 Create a **private certificate authority (CA)** for the lab. Let's Encrypt cannot reach `shop.local`, so the platform signs its own certificates, like an internal company CA.

```bash
cat > platform/issuers.yaml <<'EOF'
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: selfsigned-bootstrap }        # step 1: an issuer that can sign itself
spec: { selfSigned: {} }
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata: { name: shop-root-ca, namespace: cert-manager }
spec:                                            # step 2: use it to create our root CA certificate
  isCA: true
  commonName: shop-lab-root-ca
  secretName: shop-root-ca
  duration: 8760h
  privateKey: { algorithm: ECDSA, size: 256 }
  issuerRef: { name: selfsigned-bootstrap, kind: ClusterIssuer }
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata: { name: shop-ca-issuer }               # step 3: the issuer apps will use, signing with our CA
spec:
  ca: { secretName: shop-root-ca }
EOF
kubectl apply -f platform/issuers.yaml
kubectl wait --for=condition=Ready certificate/shop-root-ca -n cert-manager --timeout=120s
# Save the CA's public certificate: curl uses it to trust the shop's HTTPS certificate
kubectl get secret shop-root-ca -n cert-manager -o jsonpath='{.data.ca\.crt}' | base64 -d > $LAB/ca.crt
kubectl get clusterissuer
```
✅ Expected: `certificate.cert-manager.io/shop-root-ca condition met`; both ClusterIssuers `READY True`.

### 3.10 Synthetic users (loadgen) and a Git repository

🎯 Start a pod that pretends to be users, and turn `$LAB` into a Git repository so "revert the change" is a real `git` command.

```bash
cat > platform/loadgen.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata: { name: loadgen }
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: loadgen, namespace: loadgen }
spec:
  replicas: 1
  selector: { matchLabels: { app: loadgen } }
  template:
    metadata: { labels: { app: loadgen } }
    spec:
      securityContext: { runAsNonRoot: true, runAsUser: 100, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: curl
          image: curlimages/curl:8.11.1
          env:
            - { name: TARGET_PATHS,  value: "/ /api/" }     # Task 4 adds /checkout
            - { name: SLEEP_SECONDS, value: "0.2" }
          command: ["/bin/sh", "-c"]
          args:                                            # every request → one log line: "time path status"
            - |
              while true; do
                for p in $TARGET_PATHS; do
                  code=$(curl -sk -o /dev/null -w '%{http_code}' --max-time 2 \
                    --connect-to shop.local:443:ingress-nginx-controller.ingress-nginx.svc.cluster.local:443 \
                    "https://shop.local$p")
                  echo "$(date +%H:%M:%S) $p $code"
                done
                sleep "$SLEEP_SECONDS"
              done
          resources: { requests: { cpu: 20m, memory: 16Mi }, limits: { memory: 64Mi } }
          securityContext: { allowPrivilegeEscalation: false, capabilities: { drop: ["ALL"] } }
EOF
kubectl apply -f platform/loadgen.yaml
sleep 20; kubectl logs -n loadgen deploy/loadgen --tail=3

cd $LAB && git init -q && git config user.name "lab" && git config user.email "lab@example.com"
git add -A && git commit -qm "platform add-ons" && git log --oneline
```
✅ Expected: log lines like `10:02:11 / 404`. **404 is correct for now**: the shop is not deployed yet. Then one Git commit.

### 3.11 Readiness gate

All of these must pass before you start the clock:

```bash
kubectl get nodes                                                          # 1) 3 × Ready
kubectl get pods -A --no-headers | grep -vE 'Running|Completed' || echo "ALL PODS HEALTHY"   # 2)
kubectl top nodes                                                          # 3) CPU/memory numbers appear
kubectl get crd | grep -cE 'rollouts|clusterpolicies|sealedsecrets|certificates|prometheusrules'   # 4) ≥ 5
kubectl get storageclass                                                   # 5) local-path (default)
curl -sk -o /dev/null -w '%{http_code}\n' https://$NODE_IP:30443           # 6) 404 (front door works)
etcd_ctl endpoint health                                                   # 7) healthy
```
✅ Expected: 3 Ready nodes; `ALL PODS HEALTHY`; numbers from `top`; a count of at least 5; the default StorageClass; `404`; `healthy`.
💡 `kubectl top` says "metrics not available yet"? Wait one minute; metrics-server needs one scrape cycle.

---

## Task 1: Ship the Shop (Golden-Path Release)

| ⏱️ Time limit | 📈 Difficulty |
|---|---|
| **20 minutes** | ★★★☆☆ |

### In plain words
You deploy a 3-part web shop (website, API, database) from YAML files kept in Git, reachable over real HTTPS. You prove the database keeps its data when its pod dies, and you take a backup. Then a bad release goes out, and you roll it back without users noticing.

### Scenario
It is release day. The team has handed over **shop v1**: a static frontend, an API (backend), a Postgres database, and a nightly backup job. Management wants it live **today**, behind HTTPS, and with **no manual `kubectl edit`**: everything must come from files in Git so it can be reviewed and rebuilt. An hour after go-live, a developer pushes an image tag that does not exist. Users must not notice.

### Learning objectives
- Deploy a multi-tier app with a **Kustomize base + prod overlay** using **server-side apply**, after reviewing a `kubectl diff`.
- Explain the path from `kubectl apply` to a running container (API server → etcd → controllers → scheduler → kubelet).
- Run Postgres as a **StatefulSet with a persistent volume**, and prove the data survives pod loss.
- Serve the app over **HTTPS** with a certificate issued by cert-manager.
- Take a **CronJob backup** (with a native sidecar container).
- Contain a bad release with `maxUnavailable: 0`, then roll back **and** fix Git.

### Prerequisites
- [Pre-lab readiness gate](#311-readiness-gate) passed; `source ~/k8s-lab/lab-env.sh` done in your terminal.

### Key concepts (60-second refresher)

| Concept | In simple words |
|---|---|
| **Deployment → ReplicaSet → Pod** | You declare "3 copies of version X". The Deployment creates a ReplicaSet per version, and the ReplicaSet keeps that many Pods alive. |
| **Service** | A stable name and IP (`backend`) in front of changing pods. It only sends traffic to pods that are **Ready**. |
| **Ingress** | HTTP(S) routing rules: `shop.local/` → frontend, `shop.local/api` → backend. The ingress controller (nginx) executes them. |
| **StatefulSet + PVC** | For databases: a stable pod name (`postgres-0`) plus its own disk (PVC) that is re-attached when the pod restarts. |
| **ConfigMap / Secret** | Configuration and passwords, injected as environment variables or files. |
| **Kustomize base / overlay** | `base` = shared YAML. `overlays/prod` = only what differs in production (image tag, replica count). |
| **Server-side apply (SSA)** | The API server remembers *who* set each field (e.g. `shop-pipeline`). That protects you from tools overwriting each other (Task 5). |

### Implementation steps

#### Step 1.1: Look at the control plane you are deploying to (2 min)

🎯 Know which components will handle your `kubectl apply`.

```bash
# The control-plane components on a kubeadm master are "static pods": plain YAML files the kubelet runs
sudo ls /etc/kubernetes/manifests
# See them running (plus CoreDNS, kube-proxy, Calico on every node)
kubectl get pods -n kube-system -o wide | grep -E 'etcd|apiserver|scheduler|controller-manager|proxy|coredns'
# Ask the API server for its own health checks
kubectl get --raw='/readyz?verbose' | tail -3
```
✅ Expected: `etcd.yaml kube-apiserver.yaml kube-controller-manager.yaml kube-scheduler.yaml`; these 4 pods run on the master; 3 `kube-proxy` pods (one per node); the health output ends with `readyz check passed`.

> 🧠 **Say it out loud:** *"`kubectl apply` → API server (login, permissions, admission checks) → stored in **etcd** → the **Deployment controller** creates a ReplicaSet → the **ReplicaSet controller** creates Pods → the **scheduler** picks a node → that node's **kubelet** starts the containers → Ready pods are added to the **Service**."*

#### Step 1.2: Create the shop's files (6 min)

🎯 Build the Git layout below. Copy each block **as a whole** into your terminal; each one creates one file. Read the comments: they explain why each setting exists.

```
~/k8s-lab/shop/
├── base/                       shared by every environment
│   ├── kustomization.yaml      the list of files + shared labels
│   ├── namespace.yaml
│   ├── db-credentials.yaml     ⚠️ plaintext password (fixed in Task 3)
│   ├── postgres.yaml           database (StatefulSet + headless Service)
│   ├── backend.yaml            API (Deployment + Service + HPA)
│   ├── frontend.yaml           website (Deployment + Service)
│   ├── ingress.yaml            HTTPS routing
│   └── backup-cronjob.yaml     nightly pg_dump
└── overlays/prod/
    └── kustomization.yaml      production differences
```

**File 1: the list of files and shared labels.** `configMapGenerator` adds a hash to the ConfigMap name, so changing a setting automatically restarts the pods that use it.

```bash
mkdir -p $LAB/shop/base $LAB/shop/overlays/prod && cd $LAB
cat > shop/base/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop
resources:
  - namespace.yaml
  - db-credentials.yaml
  - postgres.yaml
  - backend.yaml
  - frontend.yaml
  - ingress.yaml
  - backup-cronjob.yaml
configMapGenerator:
  - name: backend-config                    # becomes backend-config-<hash>
    literals:
      - DB_HOST=postgres
      - DB_PORT=5432
      - PODINFO_UI_MESSAGE=shop-api base
labels:
  - pairs:                                  # added to every object: who owns it, who pays for it
      app.kubernetes.io/part-of: shop
      team: checkout
      cost-center: cc-1234
    includeSelectors: false                 # never touch selectors (they cannot be changed later)
    includeTemplates: true                  # also label the pods
EOF
```

**File 2: the namespace.** Pod Security is in *warn* mode for now. Task 3 switches it to *enforce*.

```bash
cat > shop/base/namespace.yaml <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    env: prod
    policy.platform/enforce: "true"                   # Task 3: Kyverno policies apply here
    pod-security.kubernetes.io/warn: restricted       # print a warning for insecure pods
    pod-security.kubernetes.io/audit: restricted      # and record it in the audit log
EOF
```

**File 3: database credentials.** ⚠️ A plaintext password in Git is a security finding. We fix it in Task 3.

```bash
cat > shop/base/db-credentials.yaml <<'EOF'
apiVersion: v1
kind: Secret
metadata: { name: db-credentials }
type: Opaque
stringData:
  POSTGRES_USER: appuser
  POSTGRES_PASSWORD: change-me-lab-only
  POSTGRES_DB: shopdb
EOF
```

**File 4: Postgres.** A StatefulSet gives a stable name (`postgres-0`) and its own disk. It is **pinned to zone-b (worker2)** because its local disk cannot move.

```bash
cat > shop/base/postgres.yaml <<'EOF'
apiVersion: v1
kind: Service
metadata: { name: postgres }
spec:
  clusterIP: None                          # "headless": DNS points straight at postgres-0
  selector: { app.kubernetes.io/name: postgres }
  ports: [{ name: pg, port: 5432, targetPort: 5432 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: postgres }
spec:
  serviceName: postgres
  replicas: 1
  selector: { matchLabels: { app.kubernetes.io/name: postgres } }
  persistentVolumeClaimRetentionPolicy: { whenDeleted: Retain, whenScaled: Retain }   # never auto-delete data
  template:
    metadata:
      labels: { app.kubernetes.io/name: postgres, app.kubernetes.io/component: database }
    spec:
      automountServiceAccountToken: false  # the database never talks to the Kubernetes API
      terminationGracePeriodSeconds: 60    # time to shut down cleanly
      securityContext:
        runAsNonRoot: true
        runAsUser: 999                     # the "postgres" user inside the image
        runAsGroup: 999
        fsGroup: 999
        seccompProfile: { type: RuntimeDefault }
      affinity:
        nodeAffinity:                      # local disk = node-bound → keep the DB on worker2 (zone-b)
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - { key: topology.kubernetes.io/zone, operator: In, values: ["zone-b"] }
      containers:
        - name: postgres
          image: postgres:16
          ports: [{ name: pg, containerPort: 5432 }]
          envFrom: [{ secretRef: { name: db-credentials } }]
          env:
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
          resources:
            requests: { cpu: 100m, memory: 256Mi }   # what the scheduler reserves
            limits:   { memory: 512Mi }              # above this the container is OOM-killed
          startupProbe:                    # allow up to 150 s for first start
            exec: { command: ["sh", "-c", "pg_isready -h 127.0.0.1 -U \"$POSTGRES_USER\""] }
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:                  # only "Ready" pods get traffic
            exec: { command: ["sh", "-c", "pg_isready -h 127.0.0.1 -U \"$POSTGRES_USER\""] }
            periodSeconds: 5
          livenessProbe:                   # restart the container if it hangs
            exec: { command: ["sh", "-c", "pg_isready -h 127.0.0.1 -U \"$POSTGRES_USER\""] }
            periodSeconds: 15
            failureThreshold: 4
          securityContext: { allowPrivilegeEscalation: false, capabilities: { drop: ["ALL"] } }
          volumeMounts:
            - { name: data, mountPath: /var/lib/postgresql/data }
            - { name: run,  mountPath: /var/run/postgresql }
      volumes:
        - { name: run, emptyDir: {} }
  volumeClaimTemplates:                    # one PVC per pod: data-postgres-0
    - metadata: { name: data }
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: local-path
        resources: { requests: { storage: 1Gi } }
EOF
```

**File 5: backend API (the "golden template").** It has zero-downtime rolling updates, three kinds of probes, a graceful shutdown, a security context, and an **HPA that owns the replica count**. That is why there is **no `replicas:` field**.

```bash
cat > shop/base/backend.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata: { name: backend }
automountServiceAccountToken: false
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: backend }
spec:
  # no "replicas:" here — the HorizontalPodAutoscaler below decides (see Task 5 for why this matters)
  revisionHistoryLimit: 5                # keep 5 old ReplicaSets → "rollout undo" works
  progressDeadlineSeconds: 120           # a stuck rollout is reported after 2 minutes
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }   # add 1 new pod before removing an old one
  selector: { matchLabels: { app.kubernetes.io/name: backend } }
  template:
    metadata:
      labels:
        app.kubernetes.io/name: backend
        app.kubernetes.io/component: api
        exposure: public                 # Task 3: the ingress controller may reach pods with this label
    spec:
      serviceAccountName: backend
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 30
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        seccompProfile: { type: RuntimeDefault }
      initContainers:
        - name: wait-for-postgres        # runs first: do not start the API before the DB answers
          image: busybox:1.36
          command: ["sh", "-c", "until nc -z -w 2 postgres 5432; do echo waiting for postgres; sleep 2; done"]
          resources: { requests: { cpu: 10m, memory: 16Mi }, limits: { memory: 32Mi } }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
      containers:
        - name: backend
          image: ghcr.io/stefanprodan/podinfo:6.7.0     # the overlay decides the real tag
          ports: [{ name: http, containerPort: 9898 }]
          envFrom: [{ configMapRef: { name: backend-config } }]
          env:
            - name: DB_PASSWORD
              valueFrom: { secretKeyRef: { name: db-credentials, key: POSTGRES_PASSWORD } }
          resources:
            requests: { cpu: 100m, memory: 64Mi }
            limits:   { memory: 128Mi }  # memory limit yes, CPU limit no (avoids CPU throttling)
          startupProbe:   { httpGet: { path: /healthz, port: http }, periodSeconds: 2, failureThreshold: 30 }
          livenessProbe:  { httpGet: { path: /healthz, port: http }, periodSeconds: 10, timeoutSeconds: 2 }
          readinessProbe: { httpGet: { path: /readyz,  port: http }, periodSeconds: 5,  timeoutSeconds: 2 }
          lifecycle:
            preStop: { sleep: { seconds: 5 } }   # wait 5 s before shutdown so the Service stops sending traffic first
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts: [{ name: tmp, mountPath: /tmp }]
      volumes: [{ name: tmp, emptyDir: {} }]
---
apiVersion: v1
kind: Service
metadata: { name: backend }
spec:
  selector: { app.kubernetes.io/name: backend }
  ports: [{ name: http, port: 80, targetPort: http }]   # clients call port 80 → container port "http" (9898)
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: backend }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: backend }
  minReplicas: 3
  maxReplicas: 6
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }   # 70% of the CPU *request*
  behavior:
    scaleDown: { stabilizationWindowSeconds: 120 }      # wait 2 min before scaling down (avoids flapping)
EOF
```

**File 6: frontend website.** This is a "legacy" service. Compare it with the backend: it is **missing** a preStop delay, `maxUnavailable: 0` and spreading. Task 2 shows what that costs.

```bash
cat > shop/base/frontend.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata: { name: frontend }
automountServiceAccountToken: false
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: frontend }
spec:
  replicas: 2
  selector: { matchLabels: { app.kubernetes.io/name: frontend } }
  template:
    metadata:
      labels: { app.kubernetes.io/name: frontend, app.kubernetes.io/component: web, exposure: public }
    spec:
      serviceAccountName: frontend
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true, runAsUser: 101, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: frontend
          image: nginxinc/nginx-unprivileged:1.27-alpine
          ports: [{ name: http, containerPort: 8080 }]
          resources: { requests: { cpu: 50m, memory: 32Mi }, limits: { memory: 64Mi } }
          readinessProbe: { httpGet: { path: /, port: http }, periodSeconds: 5 }
          livenessProbe:  { httpGet: { path: /, port: http }, periodSeconds: 10 }
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts: [{ name: tmp, mountPath: /tmp }]
      volumes: [{ name: tmp, emptyDir: {} }]
---
apiVersion: v1
kind: Service
metadata: { name: frontend }
spec:
  selector: { app.kubernetes.io/name: frontend }
  ports: [{ name: http, port: 80, targetPort: http }]
EOF
```

**File 7: HTTPS routing.** There are two Ingress objects for the same host: `/` goes to the frontend, and `/api/...` goes to the backend with the `/api` prefix removed. The annotation asks cert-manager to issue the `shop-tls` certificate.

```bash
cat > shop/base/ingress.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-api
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2       # /api/healthz → /healthz
spec:
  ingressClassName: nginx
  tls: [{ hosts: [shop.local], secretName: shop-tls }]
  rules:
    - host: shop.local
      http:
        paths:
          - path: /api(/|$)(.*)
            pathType: ImplementationSpecific
            backend: { service: { name: backend, port: { name: http } } }
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-web
  annotations:
    cert-manager.io/cluster-issuer: shop-ca-issuer         # cert-manager creates Secret "shop-tls"
spec:
  ingressClassName: nginx
  tls: [{ hosts: [shop.local], secretName: shop-tls }]
  rules:
    - host: shop.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: frontend, port: { name: http } } }
EOF
```

**File 8: backups.** A CronJob runs `pg_dump` every 30 minutes into its own volume. The `audit-sidecar` is a **native sidecar** (an init container with `restartPolicy: Always`): it runs next to the main container but does **not** keep the Job alive after the backup finishes.

```bash
cat > shop/base/backup-cronjob.yaml <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: pg-backups }
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: local-path
  resources: { requests: { storage: 1Gi } }
---
apiVersion: batch/v1
kind: CronJob
metadata: { name: pg-backup }
spec:
  schedule: "*/30 * * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid                 # never run two backups at the same time
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
  jobTemplate:
    spec:
      backoffLimit: 2                       # retry a failed backup twice
      activeDeadlineSeconds: 600            # kill a backup that hangs for 10 min
      ttlSecondsAfterFinished: 3600
      template:
        metadata: { labels: { app.kubernetes.io/name: pg-backup } }
        spec:
          restartPolicy: Never
          automountServiceAccountToken: false
          securityContext:
            runAsNonRoot: true
            runAsUser: 999
            runAsGroup: 999
            fsGroup: 999
            seccompProfile: { type: RuntimeDefault }
          affinity:
            nodeAffinity:                   # same node as the database and the backup disk
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                  - matchExpressions:
                      - { key: topology.kubernetes.io/zone, operator: In, values: ["zone-b"] }
          initContainers:
            - name: audit-sidecar           # native sidecar: starts first, stops last, never blocks completion
              image: busybox:1.36
              restartPolicy: Always
              command: ["sh", "-c", "echo backup-audit: started; while true; do sleep 5; done"]
              resources: { requests: { cpu: 5m, memory: 8Mi }, limits: { memory: 16Mi } }
              securityContext:
                allowPrivilegeEscalation: false
                readOnlyRootFilesystem: true
                capabilities: { drop: ["ALL"] }
          containers:
            - name: pg-dump
              image: postgres:16
              command: ["sh", "-c"]
              args:
                - |
                  set -eu
                  f=/backups/shopdb-$(date +%Y%m%d-%H%M%S).sql
                  pg_dump -h postgres -U "$POSTGRES_USER" -f "$f" "$POSTGRES_DB"
                  gzip "$f"
                  ls -lh /backups | tail -5
              env:
                - name: POSTGRES_USER
                  valueFrom: { secretKeyRef: { name: db-credentials, key: POSTGRES_USER } }
                - name: POSTGRES_DB
                  valueFrom: { secretKeyRef: { name: db-credentials, key: POSTGRES_DB } }
                - name: PGPASSWORD
                  valueFrom: { secretKeyRef: { name: db-credentials, key: POSTGRES_PASSWORD } }
              resources: { requests: { cpu: 50m, memory: 64Mi }, limits: { memory: 256Mi } }
              securityContext:
                allowPrivilegeEscalation: false
                readOnlyRootFilesystem: true
                capabilities: { drop: ["ALL"] }
              volumeMounts: [{ name: backups, mountPath: /backups }]
          volumes:
            - name: backups
              persistentVolumeClaim: { claimName: pg-backups }
EOF
```

**File 9: the production overlay.** This is the only place where a release changes: the image tag, the replica counts, and the prod message.

```bash
cat > shop/overlays/prod/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
images:
  - name: ghcr.io/stefanprodan/podinfo
    newTag: "6.7.0"                          # ← a release = changing this one line
replicas:
  - { name: frontend, count: 3 }
configMapGenerator:
  - name: backend-config
    behavior: merge
    literals:
      - PODINFO_UI_MESSAGE=shop-api prod v1
EOF
git add -A && git commit -qm "shop v1" && echo committed
```
✅ Expected: `committed`.

#### Step 1.3: Preview, then deploy (2 min)

🎯 Review exactly what will change **before** it changes, as a pull-request review would.

```bash
cd $LAB
# Render the final YAML (base + overlay) and count the objects by kind
kubectl kustomize shop/overlays/prod | grep -E '^kind:' | sort | uniq -c
# Preview the change against the live cluster (first time: everything is new, so all lines start with "+")
diff_shop | head -20
# Deploy
apply_shop
```
✅ Expected: 16 objects (CronJob, Deployment ×2, HPA, Ingress ×2, Namespace, PVC, Secret, ConfigMap, Service ×3, ServiceAccount ×2, StatefulSet), then one line per object ending in `serverside-applied`.
💡 A `Warning: would violate PodSecurity "restricted"` line means a manifest is insecure. There should be none. If you see one, fix it now: in Task 3 that warning becomes a rejection.

#### Step 1.4: Prove that it works (3 min)

```bash
# Watch the pods start (Ctrl-C when everything is Running). NODE shows where each landed.
kubectl -n shop get pods -o wide -w
# Has every controller processed the latest spec? GEN must equal OBSERVED.
kubectl -n shop get deploy,sts -o custom-columns=NAME:.metadata.name,GEN:.metadata.generation,OBSERVED:.status.observedGeneration,READY:.status.readyReplicas
# The HPA has taken the backend to its minimum of 3
kubectl -n shop get hpa backend
# Storage: the DB disk exists; the backup disk waits for its first backup
kubectl -n shop get pvc
# TLS: cert-manager issued the certificate requested by the Ingress annotation
kubectl -n shop get certificate
# What a real user sees, over verified HTTPS (no -k!)
shop / | grep -o '<title>.*</title>'
shop /api/ | jq '{hostname, version, message}'
# Are users hurting? (target: error_ratio 0)
errs 60s
```
✅ Expected:
- `postgres-0` on **worker2**; backend and frontend pods on both workers; all `Running` and `READY 1/1` (backend may show `Init:0/1` for a few seconds while it waits for Postgres).
- GEN = OBSERVED for every row.
- HPA `REPLICAS 3`, `TARGETS cpu: 2%/70%` (or `<unknown>` during the first minute).
- `data-postgres-0` **Bound**; `pg-backups` **Pending**. This is normal: `WaitForFirstConsumer`.
- `shop-tls   True`.
- `<title>Welcome to nginx!</title>` and JSON with `"version": "6.7.0"`, `"message": "shop-api prod v1"`.
- `error_ratio=0.0000` (loadgen switched from 404 to 200 by itself).

**Understand what you see.** Run these and answer the questions in your notes:

```bash
# Who created this pod? (ownership chain: Deployment → ReplicaSet → Pod)
kubectl -n shop get pod -l app.kubernetes.io/name=backend -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name}{"\n"}'
# Quality-of-Service class: requests ≠ limits → "Burstable"
kubectl -n shop get pods -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass,NODE:.spec.nodeName
# Which IPs does the backend Service send traffic to? (only Ready pods are listed)
kubectl -n shop get endpointslices -l kubernetes.io/service-name=backend
```
✅ Expected: `ReplicaSet/backend-<hash>`; QOS `Burstable` for all; 3 pod IPs on port 9898.

#### Step 1.5: Prove the data survives, and take a backup (4 min)

```bash
# Write business data into the database
kubectl -n shop exec postgres-0 -- psql -U appuser -d shopdb -c \
  "CREATE TABLE orders(id serial PRIMARY KEY, item text); INSERT INTO orders(item) VALUES ('book'),('pen'),('lamp');"
# Kill the database pod. The StatefulSet recreates it with the SAME name and the SAME disk.
kubectl -n shop delete pod postgres-0
kubectl -n shop wait --for=condition=Ready pod/postgres-0 --timeout=120s
kubectl -n shop exec postgres-0 -- psql -U appuser -d shopdb -tc "SELECT count(*) FROM orders;"
# Where does the data physically live? (node + folder on that node)
kubectl get pv -o custom-columns=CLAIM:.spec.claimRef.name,NODE:.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values[0],PATH:.spec.hostPath.path
```
✅ Expected: `INSERT 0 3`; `pod/postgres-0 condition met`; count `3`; the PV for `data-postgres-0` is on **worker2** under `/opt/local-path-provisioner/...`.

```bash
# Run the backup now instead of waiting for the schedule
kubectl -n shop create job backup-now --from=cronjob/pg-backup
kubectl -n shop wait --for=condition=complete job/backup-now --timeout=180s
kubectl -n shop logs job/backup-now -c pg-dump
# The native sidecar was stopped automatically after pg-dump finished
kubectl -n shop get pod -l job-name=backup-now -o jsonpath='{range .items[0].status.initContainerStatuses[*]}{.name}: {.state}{"\n"}{end}'
```
✅ Expected: `job.batch/backup-now condition met`; a listing with `shopdb-<date>.sql.gz`; `audit-sidecar: {"terminated":{...}}`.

#### Step 1.6: A normal release, done properly (3 min)

```bash
# 1) Change ONE line in Git: the image tag
sed -i 's/newTag: "6.7.0"/newTag: "6.7.1"/' shop/overlays/prod/kustomization.yaml
# 2) Review: only the image line should change
diff_shop | grep -E '^[-+] .*image:'
# 3) Deploy and watch the rolling update (new pod Ready → old pod removed, one at a time)
apply_shop && kubectl -n shop rollout status deploy/backend
# 4) Verify from the user's side, and confirm nobody noticed
shop /api/ | jq -r .version; errs 60s
# 5) Record the release
kubectl -n shop rollout history deploy/backend
git commit -qam "release podinfo 6.7.1" && echo committed
```
✅ Expected: one `-` line with `6.7.0` and one `+` line with `6.7.1`; `deployment "backend" successfully rolled out`; version `6.7.1`; error_ratio ≈ 0; history shows 2 revisions.

### Validation criteria

| # | Check | Command | Pass when |
|---|---|---|---|
| V1.1 | Everything runs | `kubectl -n shop get pods` | all `Running`/`Completed`, nothing restarting |
| V1.2 | Controllers caught up | GEN/OBSERVED command (1.4) | equal for every row |
| V1.3 | HTTPS with a trusted cert | `shop /api/healthz` | `{"status":"OK"}`, no `-k` needed |
| V1.4 | Data survives pod loss | 1.5 count | `3` after deleting `postgres-0` |
| V1.5 | Backup works | `kubectl -n shop get job backup-now` | `Complete 1/1` |
| V1.6 | Git = cluster | `diff_shop; echo $?` | prints `0` |
| V1.7 | Users unaffected | `errs 120s` | error_ratio < 0.01 |

### Failure-injection exercise: "the tag that doesn't exist"

A developer releases image tag `6.7.99`, which was never built.

```bash
note "release 6.7.99 started"
sed -i 's/newTag: "6.7.1"/newTag: "6.7.99"/' shop/overlays/prod/kustomization.yaml
git commit -qam "release podinfo 6.7.99" && apply_shop
# Watch: ONE new pod is created and fails; the 3 old pods keep running
kubectl -n shop get pods -l app.kubernetes.io/name=backend
```
✅ Expected: 3 pods `Running` (old version) + 1 pod `ErrImagePull` / `ImagePullBackOff`.

**Diagnose it like a professional (Events first):**

```bash
BAD=$(kubectl -n shop get pods -l app.kubernetes.io/name=backend --field-selector=status.phase=Pending -o name | head -1)
kubectl -n shop describe $BAD | tail -8           # Events: "Failed to pull image ... 6.7.99: not found"
errs 60s                                          # users: still fine. Why?
# After 2 minutes the Deployment officially reports the failure
kubectl -n shop rollout status deploy/backend --timeout=150s
kubectl -n shop get deploy backend -o jsonpath='{.status.conditions[?(@.type=="Progressing")].reason}{"\n"}'
```
✅ Expected: an event like `Failed to pull image "ghcr.io/stefanprodan/podinfo:6.7.99": ... not found`; error_ratio ≈ 0; `error: deployment "backend" exceeded its progress deadline`; `ProgressDeadlineExceeded`.

> 💡 **Why users did not notice:** `maxUnavailable: 0` means "never remove an old pod until a new one is Ready". The new pod never became Ready, so all old pods stayed. Without that setting, Kubernetes would have removed an old pod immediately and reduced capacity.

### Rollback / recovery procedure

**A) Fix the service (seconds), then fix Git (minutes):**

```bash
# 1) MITIGATE: go back to the previous working ReplicaSet (6.7.1)
kubectl -n shop rollout undo deploy/backend
kubectl -n shop rollout status deploy/backend
# 2) RECONCILE GIT: otherwise the next deploy re-breaks production
git revert --no-edit HEAD
apply_shop
diff_shop; echo "diff exit code: $?"        # 0 = Git and cluster agree
note "6.7.99 rolled back, Git reverted"
```
✅ Expected: `rolled back`; all backend pods on 6.7.1 and Running; a new revert commit; `diff exit code: 0`.

**B) Prove the backup can actually be restored.** A backup that was never restored is only a hope.

```bash
mkdir -p $LAB/ops && cat > $LAB/ops/restore-check.yaml <<'EOF'
apiVersion: batch/v1
kind: Job
metadata: { name: restore-check, namespace: shop }
spec:
  backoffLimit: 0
  ttlSecondsAfterFinished: 600
  template:
    metadata: { labels: { app.kubernetes.io/name: pg-backup } }      # same network permissions as backups (Task 3)
    spec:
      restartPolicy: Never
      automountServiceAccountToken: false
      securityContext: { runAsNonRoot: true, runAsUser: 999, runAsGroup: 999, seccompProfile: { type: RuntimeDefault } }
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms: [{ matchExpressions: [{ key: topology.kubernetes.io/zone, operator: In, values: ["zone-b"] }] }]
      containers:
        - name: restore
          image: postgres:16
          command: ["sh", "-c"]
          args:                          # restore the newest dump into a SEPARATE database and count the rows
            - |
              set -eu
              latest=$(ls -t /backups/*.sql.gz | head -1); echo "restoring $latest"
              dropdb   -h postgres -U "$POSTGRES_USER" --if-exists restore_check
              createdb -h postgres -U "$POSTGRES_USER" restore_check
              gunzip -c "$latest" | psql -q -h postgres -U "$POSTGRES_USER" -d restore_check
              psql -h postgres -U "$POSTGRES_USER" -d restore_check -tc "SELECT 'orders restored: ' || count(*) FROM orders;"
          env:
            - name: POSTGRES_USER
              valueFrom: { secretKeyRef: { name: db-credentials, key: POSTGRES_USER } }
            - name: PGPASSWORD
              valueFrom: { secretKeyRef: { name: db-credentials, key: POSTGRES_PASSWORD } }
          resources: { requests: { cpu: 50m, memory: 64Mi }, limits: { memory: 256Mi } }
          securityContext: { allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: { drop: ["ALL"] } }
          volumeMounts: [{ name: backups, mountPath: /backups, readOnly: true }]
      volumes:
        - name: backups
          persistentVolumeClaim: { claimName: pg-backups }
EOF
kubectl apply -f $LAB/ops/restore-check.yaml
kubectl -n shop wait --for=condition=complete job/restore-check --timeout=180s && kubectl -n shop logs job/restore-check
git add -A && git commit -qm "restore drill job" && echo committed
```
✅ Expected: `restoring /backups/shopdb-....sql.gz` and `orders restored: 3`.

### Production best practices
- **Git is the only way in.** Every change is a reviewed commit plus a `diff` before applying. In production, **Argo CD or Flux** runs `apply_shop` for you and also undoes manual changes.
- **Roll back the code, *then* revert Git.** A `rollout undo` without a Git revert is undone by the next pipeline run.
- **Pin images to a version, ideally a digest** (`image@sha256:…`). Never deploy `:latest`.
- **Every long-running container needs** requests, a memory limit, readiness and liveness probes, a non-root security context, and a graceful-shutdown delay. The backend file is your template.
- **`maxUnavailable: 0` + `progressDeadlineSeconds`** make bad releases harmless and visible. Alert on `ProgressDeadlineExceeded`.
- **Databases:** a single Postgres pod on a local disk is a lab shortcut. In production use a database operator (e.g. CloudNativePG) with replicas and point-in-time recovery, or a managed database. **Test restores on a schedule.**

**Debrief:** *Why did the HPA, not the Deployment file, decide how many backend pods run? What would happen to users if `maxUnavailable` were 1 during the bad release?*

---

## Task 2: Survive Disruption (Node Maintenance and Autoscaling)

| ⏱️ Time limit | 📈 Difficulty |
|---|---|
| **20 minutes** | ★★★★☆ |

### In plain words
You add the settings that keep the shop online when a node goes away or traffic spikes: spreading pods over both workers, disruption budgets, priority, graceful shutdown, and autoscaling. Then you take worker1 down for "maintenance" and discover a hidden scheduling problem. You fix it in Git and repeat the maintenance cleanly.

### Scenario
The infrastructure team must patch the kernel on **worker1 (zone-a)** tonight. Marketing is also running a flash sale. Your job: make sure the shop survives both, then perform the maintenance yourself. Rule: **no customer-visible errors**, and the procedure must be repeatable for worker2 next week.

### Learning objectives
- Spread replicas across zones and nodes with **topology spread constraints**, and explain `maxSkew`.
- Protect capacity during voluntary disruptions with **PodDisruptionBudgets** (PDBs).
- Use **PriorityClasses** so critical pods win when the cluster is full.
- Explain and apply **graceful shutdown** (`preStop` + rolling update settings).
- Watch the **HPA** scale out under load and explain its math.
- Perform a safe **cordon → drain → uncordon**, and diagnose a pod stuck in `Pending`.

### Prerequisites
- Task 1 complete: `diff_shop` returns 0 and `errs 60s` ≈ 0.

### Key concepts

| Concept | In simple words |
|---|---|
| **Cordon / drain** | *Cordon* = "no new pods on this node". *Drain* = cordon + politely evict the pods already there, so they restart elsewhere. |
| **PodDisruptionBudget** | "At least N copies must stay up during voluntary disruptions (drains)." Evictions that would break it are refused, and `drain` waits. |
| **Topology spread, `maxSkew: 1`** | "The difference in pod count between the fullest and emptiest zone may be at most 1." 2+1 is OK; 3+0 is not. |
| **`DoNotSchedule` vs `ScheduleAnyway`** | Hard rule (the pod stays Pending if it cannot comply) vs soft preference. |
| **PriorityClass** | A number. When the cluster is full, higher-priority pods can push out (preempt) lower ones. |
| **Graceful shutdown** | When a pod is removed, the Service must stop sending it traffic *before* the app exits. `preStop: sleep 5` buys that time. |
| **HPA math** | `desired = ceil(current × currentCPU% / targetCPU%)`, capped between min and max. |

### Implementation steps

#### Step 2.1: Baseline: where are the pods, and is the frontend graceful? (3 min)

```bash
cd $LAB
# Small helper: count a component's pods per node
spread() { kubectl -n shop get pods -l app.kubernetes.io/name=$1 --field-selector=status.phase=Running \
             -o jsonpath='{range .items[*]}{.spec.nodeName}{"\n"}{end}' | sort | uniq -c; }
spread backend; spread frontend
# How does the "legacy" frontend behave during a restart? (no preStop, default rolling update)
note "frontend restart WITHOUT graceful settings"
kubectl -n shop rollout restart deploy/frontend && kubectl -n shop rollout status deploy/frontend
sleep 5; errs 45s
```
✅ Expected: pods counted per node (possibly uneven, e.g. `2 worker1 / 1 worker2`); `successfully rolled out`; an error ratio that may be **small but non-zero** (a few `502`s).
💡 **You may see 0 errors.** nginx shuts down gracefully and ingress-nginx retries failed connections on another pod. Many real applications are not that polite: they exit immediately while the Service is still sending them traffic. Either way, write down your number.

#### Step 2.2: Add the resilience settings (5 min)

🎯 Create four files, then update the prod overlay to use them.

**Priority classes (platform-wide).** The shop beats batch jobs when the cluster is full:

```bash
cat > platform/priorityclasses.yaml <<'EOF'
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: shop-critical }
value: 100000
description: "Customer-facing shop workloads"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: batch-low }
value: 100
preemptionPolicy: Never                     # batch pods never push other pods out
description: "Reports and batch jobs: first to wait when the cluster is full"
EOF
kubectl apply -f platform/priorityclasses.yaml
```

**Disruption budgets.** A drain may never take the backend below 2 healthy pods, or remove more than 1 frontend pod at a time:

```bash
mkdir -p shop/overlays/prod/patches
cat > shop/overlays/prod/resilience.yaml <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: backend }
spec:
  minAvailable: 2
  unhealthyPodEvictionPolicy: AlwaysAllow    # a crashing pod must not block node maintenance
  selector: { matchLabels: { app.kubernetes.io/name: backend } }
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: frontend }
spec:
  maxUnavailable: 1
  unhealthyPodEvictionPolicy: AlwaysAllow
  selector: { matchLabels: { app.kubernetes.io/name: frontend } }
EOF
```

**Backend placement.** It is critical and spread across zones (hard rule) and nodes (soft rule):

```bash
cat > shop/overlays/prod/patches/backend-resilience.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: { name: backend }
spec:
  template:
    spec:
      priorityClassName: shop-critical
      topologySpreadConstraints:
        - maxSkew: 1                                   # zones may differ by at most 1 pod
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule             # HARD rule
          labelSelector: { matchLabels: { app.kubernetes.io/name: backend } }
          matchLabelKeys: [pod-template-hash]          # count only pods of the same version
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway            # soft rule
          labelSelector: { matchLabels: { app.kubernetes.io/name: backend } }
EOF
```

**Frontend graceful shutdown.** Keep full capacity during updates, and give endpoint removal 5 seconds before nginx stops:

```bash
cat > shop/overlays/prod/patches/frontend-graceful.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: { name: frontend }
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  template:
    spec:
      priorityClassName: shop-critical
      terminationGracePeriodSeconds: 30
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: { matchLabels: { app.kubernetes.io/name: frontend } }
      containers:
        - name: frontend
          lifecycle:
            preStop: { sleep: { seconds: 5 } }
EOF
```

**Wire them into the overlay** (this replaces the whole file; the `images` tag stays at 6.7.1):

```bash
cat > shop/overlays/prod/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
  - resilience.yaml
images:
  - name: ghcr.io/stefanprodan/podinfo
    newTag: "6.7.1"
replicas:
  - { name: frontend, count: 3 }
configMapGenerator:
  - name: backend-config
    behavior: merge
    literals:
      - PODINFO_UI_MESSAGE=shop-api prod v1
patches:
  - path: patches/backend-resilience.yaml
  - path: patches/frontend-graceful.yaml
EOF
diff_shop | grep -E '^\+.*(priorityClassName|maxSkew|preStop|kind: PodDisruptionBudget)' ; apply_shop
kubectl -n shop rollout status deploy/backend && kubectl -n shop rollout status deploy/frontend
kubectl -n shop get pdb
spread backend; spread frontend
git add -A && git commit -qm "resilience: PDBs, spread, priority, graceful frontend" && echo committed
```
✅ Expected:
- Only new lines (priority, spread, preStop, the PDBs) in the diff.
- Both rollouts succeed.
- PDBs: `backend MIN AVAILABLE 2, ALLOWED DISRUPTIONS 1`; `frontend MAX UNAVAILABLE 1, ALLOWED DISRUPTIONS 1`.
- Backend now split across both workers (2+1).

#### Step 2.3: Repeat the restart experiment (2 min)

```bash
note "frontend restart WITH graceful settings"
kubectl -n shop rollout restart deploy/frontend && kubectl -n shop rollout status deploy/frontend
sleep 5; errs 45s
```
✅ Expected: error ratio `0.0000`. Compare with Step 2.1.
💡 **Why it works:** when a pod is deleted, two things happen *in parallel*: (1) the kubelet starts shutting the container down, and (2) the endpoint controller removes the pod from the Service, and the ingress learns about it a moment later. `preStop: sleep 5` delays (1), so (2) finishes first and no request reaches a dying pod.

#### Step 2.4: Flash sale: watch the HPA scale out (5 min)

```bash
# Burn 1 full CPU core inside ONE backend pod for 3 minutes (simulates heavy traffic)
POD=$(kubectl -n shop get pod -l app.kubernetes.io/name=backend -o name | head -1)
kubectl -n shop exec $POD -c backend -- sh -c 'timeout 180 sh -c "while :; do :; done"' &
# Watch the HPA react (Ctrl-C once REPLICAS reaches 6, after about 1 minute)
kubectl -n shop get hpa backend -w
# Why did it scale? The HPA explains itself in its events
kubectl -n shop describe hpa backend | grep -A6 Events
# New pods follow the spread rule: 3 per zone
spread backend
kubectl top pods -n shop -l app.kubernetes.io/name=backend
```
✅ Expected: `TARGETS` jumps to about `cpu: 330%/70%` and `REPLICAS` goes 3 → 6; an event `New size: 6; reason: cpu resource utilization (percentage of request) above target`; 3 pods on each worker; `kubectl top` shows one pod at about `1000m`.
💡 **The math:** one pod uses ~1000m of its 100m request (1000%), and the others ~2%. The average is ~335%. `ceil(3 × 335 / 70) = 15`, capped at `maxReplicas: 6`. After the burn ends, the HPA waits for the 2-minute `stabilizationWindowSeconds` before scaling back to 3. You don't need to wait.

⭐ **Optional, event-driven scaling with KEDA.** Scale a batch worker from **0** to 2 on a schedule (every other minute):

```bash
kubectl create namespace batch --dry-run=client -o yaml | kubectl apply -f -
cat > platform/keda-report-worker.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: { name: report-worker, namespace: batch }
spec:
  replicas: 0
  selector: { matchLabels: { app: report-worker } }
  template:
    metadata: { labels: { app: report-worker } }
    spec:
      priorityClassName: batch-low
      containers:
        - name: worker
          image: busybox:1.36
          command: ["sh", "-c", "echo generating reports; sleep 3600"]
          resources: { requests: { cpu: 10m, memory: 16Mi }, limits: { memory: 32Mi } }
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: report-worker, namespace: batch }
spec:
  scaleTargetRef: { name: report-worker }
  minReplicaCount: 0                             # scale to ZERO when idle: pay nothing
  maxReplicaCount: 2
  triggers:
    - type: cron
      metadata: { timezone: Etc/UTC, start: "*/2 * * * *", end: "1-59/2 * * * *", desiredReplicas: "2" }
EOF
kubectl apply -f platform/keda-report-worker.yaml
kubectl -n batch get pods -w        # pods appear on even minutes and disappear on odd minutes (Ctrl-C)
```
💡 In real life the trigger would be a queue length (Kafka, RabbitMQ, SQS), not a clock.

### Validation criteria

| # | Check | Command | Pass when |
|---|---|---|---|
| V2.1 | Budgets exist | `kubectl -n shop get pdb` | both PDBs with `ALLOWED DISRUPTIONS` ≥ 1 |
| V2.2 | Spread | `spread backend` | pods on **both** workers |
| V2.3 | Priority | `kubectl -n shop get pods -o custom-columns=NAME:.metadata.name,PRIO:.spec.priority` | backend and frontend `100000` |
| V2.4 | Graceful restart | Step 2.3 | error_ratio = 0 |
| V2.5 | Autoscaling | HPA events | scaled to 6, reason "cpu … above target" |
| V2.6 | Git = cluster | `diff_shop; echo $?` | `0` |

### Failure-injection exercise: "the maintenance that silently lost capacity"

🎯 Perform the planned maintenance on worker1 (zone-a), exactly as the infrastructure team asked.

```bash
note "maintenance: draining $W1 (zone-a)"
# Cordon worker1, then evict every pod (DaemonSet pods stay; emptyDir data is discarded)
kubectl drain $W1 --ignore-daemonsets --delete-emptydir-data --timeout=180s
```
✅ Expected: `node/<worker1> cordoned`, a list of `evicting pod ...`, maybe some `Cannot evict pod as it would violate the pod's disruption budget` retries (the PDB working), and finally `node/<worker1> drained`. **It looks successful.** Now check:

```bash
kubectl -n shop get pods -l app.kubernetes.io/name=backend -o wide
kubectl -n shop get pdb backend
errs 60s
```
✅ Expected: 2 backend pods `Running` on worker2 and **1 pod `Pending`**; PDB `ALLOWED DISRUPTIONS 0`; error_ratio ≈ 0. Users are fine *for now*, but you have lost a third of your capacity, the HPA cannot add pods, and the next drain will be blocked.

**Diagnose (Events first):**

```bash
PENDING=$(kubectl -n shop get pods -l app.kubernetes.io/name=backend --field-selector=status.phase=Pending -o name | head -1)
kubectl -n shop describe $PENDING | grep -A4 Events
```
✅ Expected event, read it slowly:
```
Warning  FailedScheduling  0/3 nodes are available: 1 node(s) didn't match pod topology spread constraints,
1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: }, 1 node(s) were unschedulable.
```

**What is happening, in plain words:**

| | zone-a (worker1, cordoned) | zone-b (worker2) | Skew if the new pod goes to zone-b |
|---|:-:|:-:|:-:|
| Backend pods | 0 | 2 | 3 − 0 = **3** > maxSkew 1 → refused |

By default the spread rule still **counts zone-a**, even though its only node is cordoned (it *ignores node taints*, including the "unschedulable" one). The scheduler sees "zone-a: 0 pods" and refuses to add a third pod to zone-b, but it cannot use zone-a either. So the pod waits forever. In a real cloud with 3+ zones you would hit the same trap when a whole zone goes into maintenance.

### Rollback / recovery procedure

```bash
# 1) MITIGATE: end the maintenance window early. The Pending pod schedules on worker1 again.
kubectl uncordon $W1
kubectl -n shop get pods -l app.kubernetes.io/name=backend -o wide       # 3 × Running
# 2) FIX IN GIT: tell the spread rule to ignore nodes that pods cannot use (tainted/cordoned)
sed -i '/matchLabelKeys: \[pod-template-hash\]/a\          nodeTaintsPolicy: Honor                       # skip cordoned/tainted nodes when counting' \
  shop/overlays/prod/patches/backend-resilience.yaml
grep -n nodeTaintsPolicy shop/overlays/prod/patches/backend-resilience.yaml
diff_shop | grep '^[-+] ' ; apply_shop && kubectl -n shop rollout status deploy/backend
git commit -qam "backend spread: nodeTaintsPolicy Honor" && echo committed
# 3) REPEAT THE MAINTENANCE: now it works
kubectl drain $W1 --ignore-daemonsets --delete-emptydir-data --timeout=180s
kubectl -n shop get pods -l app.kubernetes.io/name=backend -o wide      # 3 × Running, all on worker2
errs 60s; note "worker1 drained cleanly"
# 4) "Kernel patched": bring worker1 back
kubectl uncordon $W1
# 5) Pods do NOT move back by themselves. Rebalance with a rolling restart (zero downtime):
kubectl -n shop rollout restart deploy/backend && kubectl -n shop rollout status deploy/backend
spread backend; note "maintenance complete"
```
✅ Expected: after step 1, 3 Running; `grep` shows the new line, indented at the same level as `matchLabelKeys`; after step 3, all 3 backend pods Running on worker2 and errors ≈ 0; after step 5, pods are on both workers again.

💡 **Alternatives you could argue for:** `whenUnsatisfiable: ScheduleAnyway` (never Pending, but zones can become unbalanced), or more zones and nodes (with 3 zones, losing one still leaves a balanced 2-zone layout). There is no free lunch: decide and document it.

### Production best practices
- **Every multi-replica workload gets a PDB.** Use `unhealthyPodEvictionPolicy: AlwaysAllow` so broken pods never block maintenance. Never create a PDB that allows 0 disruptions (e.g. `minAvailable` = replicas): it blocks every drain forever.
- **Spread across zones *and* nodes**, with `nodeTaintsPolicy: Honor` and `matchLabelKeys: [pod-template-hash]` on hard zone constraints.
- **Run N+1 capacity:** each worker must be able to carry the full load of the other. Check with `kubectl describe node | grep -A8 "Allocated resources"`.
- **Graceful shutdown everywhere:** `preStop` delay → app handles SIGTERM → `terminationGracePeriodSeconds` larger than both. Also set `maxUnavailable: 0` on small deployments.
- **Maintenance runbook:** check PDB headroom → drain one node at a time → watch the error rate → uncordon → rebalance. In the cloud, the **Cluster Autoscaler or Karpenter** adds nodes during a drain, and the **descheduler** rebalances automatically.
- **HPA:** set requests from real usage (the HPA scales on % *of the request*), keep `minReplicas` ≥ 2 (≥ 3 across zones), add a scale-down stabilization window, and remember the HPA is blind if metrics-server is down (Task 5).

**Debrief:** *Why did `kubectl drain` report success while capacity was lost? Which signal would have caught it automatically?* (Hint: `kube_deployment_status_replicas_unavailable`.)

---

## Task 3: Lock It Down (Security and Multi-Tenancy)

| ⏱️ Time limit | 📈 Difficulty |
|---|---|
| **20 minutes** | ★★★★☆ |

### In plain words
Right now any pod in the cluster can talk to your database, anyone with cluster access can read the password, and nothing stops someone from deploying an insecure container. You add layers of defense, one at a time, and **prove** each layer works by trying to break it.

### Scenario
The security team ran an audit and found:

1. Pods could run as root.
2. Any pod in any namespace could reach Postgres.
3. The CI pipeline uses the cluster-admin credentials.
4. A plaintext database password is in Git.
5. Nothing stops a team from deploying `:latest` images without limits or health checks.

You have one sprint (20 minutes) to close all five findings **without causing downtime**.

### Learning objectives
- Enforce **Pod Security Standards** (`restricted`) on a namespace, and check the impact *before* enforcing.
- Build **NetworkPolicies** as default-deny plus explicit allows (enforced by **Calico**), and test them.
- Create a least-privilege **ServiceAccount + Role** for CI, and check it with `kubectl auth can-i`.
- Cap a team's resource usage with **ResourceQuota** and **LimitRange**.
- Write **Kyverno** admission policies: Audit first, then Enforce.
- Show why Secrets are **not encrypted** by default (read them straight from etcd), and store them safely in Git with **Sealed Secrets**.

### Prerequisites
- Tasks 1–2 complete; `diff_shop` returns 0.
- Kyverno and Sealed Secrets installed (Section 3.9): `kubectl -n kyverno get pods` and `kubectl -n kube-system get pods -l app.kubernetes.io/name=sealed-secrets` are all Running.

### Key concepts

| Concept | In simple words |
|---|---|
| **Pod Security Admission (PSA)** | Built into Kubernetes. A namespace label says which security level pods must meet; `enforce` rejects pods that don't. |
| **NetworkPolicy** | A firewall rule for pods. Once *any* policy selects a pod, everything not explicitly allowed is blocked for that pod. Kubernetes only stores policies: **Calico enforces them**. |
| **RBAC** | *Role* = a list of allowed actions; *RoleBinding* = who gets that role. Nothing is allowed unless a rule allows it. |
| **ServiceAccount** | An identity for programs (CI, pods), as opposed to humans. |
| **ResourceQuota / LimitRange** | Quota = a budget for the whole namespace. LimitRange = default sizes for containers that don't specify any. |
| **Admission controller (Kyverno)** | A gatekeeper that checks every object *before* it is saved, and can reject it with a helpful message. |
| **Sealed Secret** | A Secret encrypted with the cluster's public key. Safe in Git; only the controller inside the cluster can decrypt it. |

### Implementation steps

#### Step 3.1: Enforce Pod Security, safely (2 min)

```bash
cd $LAB
# DRY RUN: "if I enforced 'restricted' now, which running pods would violate it?"
kubectl label --dry-run=server --overwrite ns shop pod-security.kubernetes.io/enforce=restricted
```
✅ Expected: `namespace/shop labeled (server dry run)` with **no** `Warning:` lines. Every pod is already compliant, because Task 1 was written that way.

```bash
# Make it permanent in Git: add an "enforce" label above the "warn" label
sed -i '/pod-security.kubernetes.io\/warn/i\    pod-security.kubernetes.io/enforce: restricted    # REJECT insecure pods' shop/base/namespace.yaml
grep pod-security shop/base/namespace.yaml
apply_shop | grep namespace
kubectl get ns shop --show-labels | tr ',' '\n' | grep pod-security
```
✅ Expected: three `pod-security...` lines (enforce, warn, audit), all `restricted`.

#### Step 3.2: Network firewall for pods (5 min)

🎯 First prove the problem: a random pod in another namespace can reach the backend.

```bash
kubectl run np-probe -n default --rm -i --restart=Never --image=busybox:1.36 -- \
  wget -qO- -T 3 http://backend.shop/healthz
```
✅ Expected: `{"status":"OK"}` and `pod "np-probe" deleted`. **This is the finding:** anything can talk to anything.

Now write the rules. Read them as sentences:

| Policy | Means |
|---|---|
| `default-deny-all` | Block everything in and out of every pod in `shop`… |
| `allow-dns-egress` | …except name lookups (DNS) to CoreDNS… |
| `allow-from-ingress-controller` | …and traffic **from the ingress controller** into pods labelled `exposure: public`… |
| `allow-db-clients-*` | …and backend/backup pods → Postgres on port 5432 (both directions must be allowed). |

```bash
cat > shop/base/networkpolicies.yaml <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: default-deny-all }
spec:
  podSelector: {}                         # {} = every pod in the namespace
  policyTypes: [Ingress, Egress]          # no rules listed → nothing allowed
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-dns-egress }
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: kube-system } }
          podSelector: { matchLabels: { k8s-app: kube-dns } }        # same item = AND (CoreDNS pods in kube-system)
      ports: [{ protocol: UDP, port: 53 }, { protocol: TCP, port: 53 }]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-from-ingress-controller }
spec:
  podSelector: { matchLabels: { exposure: public } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector: { matchLabels: { kubernetes.io/metadata.name: ingress-nginx } }
          podSelector: { matchLabels: { app.kubernetes.io/name: ingress-nginx } }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-db-clients-egress }
spec:
  podSelector:
    matchExpressions: [{ key: app.kubernetes.io/name, operator: In, values: [backend, pg-backup] }]
  policyTypes: [Egress]
  egress:
    - to: [{ podSelector: { matchLabels: { app.kubernetes.io/name: postgres } } }]
      ports: [{ protocol: TCP, port: 5432 }]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: allow-db-clients-ingress }
spec:
  podSelector: { matchLabels: { app.kubernetes.io/name: postgres } }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchExpressions: [{ key: app.kubernetes.io/name, operator: In, values: [backend, pg-backup] }]
      ports: [{ protocol: TCP, port: 5432 }]
EOF
```

**RBAC for the CI pipeline and the on-call team, plus the namespace budget:**

```bash
cat > shop/base/rbac.yaml <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata: { name: ci-deployer }
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: ci-deployer }
rules:
  - apiGroups: ["apps"]                                   # rule 0: roll out workloads
    resources: ["deployments", "statefulsets"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: ["argoproj.io"]                            # canary releases (Task 4)
    resources: ["rollouts"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["configmaps", "services"]
    verbs: ["get", "list", "watch", "create", "update", "patch"]
  - apiGroups: ["", "apps"]                               # read-only: check how the rollout is going
    resources: ["pods", "pods/log", "events", "replicasets"]
    verbs: ["get", "list", "watch"]
  # deliberately missing: secrets, delete, roles/rolebindings (no privilege escalation)
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: ci-deployer }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: Role, name: ci-deployer }
subjects: [{ kind: ServiceAccount, name: ci-deployer, namespace: shop }]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: oncall-view }
roleRef: { apiGroup: rbac.authorization.k8s.io, kind: ClusterRole, name: view }   # built-in read-only role (no secrets)
subjects: [{ apiGroup: rbac.authorization.k8s.io, kind: Group, name: oncall }]
EOF

cat > shop/base/quota.yaml <<'EOF'
apiVersion: v1
kind: ResourceQuota
metadata: { name: shop-quota }
spec:
  hard:
    requests.cpu: "4"                 # total CPU the team may reserve
    requests.memory: 4Gi
    limits.memory: 8Gi
    pods: "40"
    persistentvolumeclaims: "5"
    requests.storage: 20Gi
    services.nodeports: "0"           # only the platform's ingress may open node ports
    services.loadbalancers: "0"
---
apiVersion: v1
kind: LimitRange
metadata: { name: shop-defaults }
spec:
  limits:
    - type: Container
      defaultRequest: { cpu: 50m, memory: 64Mi }   # used when a container specifies nothing
      default:        { memory: 128Mi }            # default memory limit
      max:            { memory: 1Gi }              # no single container may ask for more
EOF

# Register the three new files in the base kustomization (inserted after backup-cronjob.yaml)
sed -i '/  - backup-cronjob.yaml/a\  - networkpolicies.yaml\n  - rbac.yaml\n  - quota.yaml' shop/base/kustomization.yaml
grep -A4 backup-cronjob.yaml shop/base/kustomization.yaml
diff_shop | grep -E '^\+kind:' ; apply_shop
git add -A && git commit -qm "security: PSA enforce, netpols, RBAC, quota" && echo committed
```
✅ Expected: the `grep` shows the three new lines; the diff lists `+kind: NetworkPolicy` (×5), `ServiceAccount`, `Role`, `RoleBinding` (×2), `ResourceQuota`, `LimitRange`; `apply_shop` succeeds.

#### Step 3.3: Prove each layer works (4 min)

```bash
# 1) Users still fine? (the ingress controller is allowed in)
shop /api/healthz; errs 60s
# 2) Outsider → backend: now BLOCKED (times out)
kubectl run np-probe -n default --rm -i --restart=Never --image=busybox:1.36 -- \
  wget -qO- -T 3 http://backend.shop/healthz
# 3) Frontend → database: BLOCKED (the frontend has no business talking to Postgres)
kubectl -n shop exec deploy/frontend -- sh -c 'nc -z -w 3 postgres 5432 && echo OPEN || echo BLOCKED'
# 4) Backend → internet: BLOCKED (stops data exfiltration); DNS still works
kubectl -n shop exec deploy/backend -c backend -- sh -c 'wget -qO- -T 3 http://example.com >/dev/null && echo OPEN || echo BLOCKED'
# 5) Backend → database: ALLOWED
kubectl -n shop exec deploy/backend -c backend -- sh -c 'nc -z -w 3 postgres 5432 && echo OPEN || echo BLOCKED'
```
✅ Expected: (1) `{"status":"OK"}`, error_ratio ≈ 0; (2) `wget: download timed out`, then the pod exits with an error; (3) `BLOCKED`; (4) `BLOCKED`; (5) `OPEN`.
💡 If `nc` is missing in an image, use `wget -T 3 -qO- http://postgres:5432`. *Timed out* = blocked; *connection refused* or a protocol error = the network path is open.

```bash
# RBAC: ask the API server "would this identity be allowed?"
SA=system:serviceaccount:shop:ci-deployer
for check in "patch deployments" "get pods" "get secrets" "delete deployments" "create rolebindings"; do
  printf '%-22s %s\n' "$check" "$(kubectl auth can-i $check -n shop --as=$SA)"
done
kubectl auth can-i get pods    -n shop --as=alice --as-group=oncall     # on-call engineer
kubectl auth can-i get secrets -n shop --as=alice --as-group=oncall
# Use a REAL short-lived token (10 minutes), as a CI job would. Only the token is used, not your admin certificate.
TOKEN=$(kubectl -n shop create token ci-deployer --duration=10m)
kubectl --kubeconfig=/dev/null --server=https://$NODE_IP:6443 --certificate-authority=/etc/kubernetes/pki/ca.crt \
  --token="$TOKEN" -n shop get deploy
kubectl --kubeconfig=/dev/null --server=https://$NODE_IP:6443 --certificate-authority=/etc/kubernetes/pki/ca.crt \
  --token="$TOKEN" -n shop get secrets
# Quota: the budget in use, and a forbidden NodePort
kubectl -n shop describe quota shop-quota | head -14
kubectl -n shop create service nodeport sneaky --tcp=80 --dry-run=server
```
✅ Expected:
- `patch deployments yes`, `get pods yes`, `get secrets no`, `delete deployments no`, `create rolebindings no`.
- on-call: `yes` for pods, `no` for secrets.
- With the token: the deployment list works; secrets → `Error from server (Forbidden): ... "system:serviceaccount:shop:ci-deployer" cannot list resource "secrets"`.
- The quota table shows `Used` vs `Hard`.
- `sneaky` → `exceeded quota: shop-quota, requested: services.nodeports=1, used: services.nodeports=0, limited: services.nodeports=0`.

#### Step 3.4: Guardrails with Kyverno: Audit first, then Enforce (4 min)

🎯 Kyverno checks every object **before** it is stored. You start in **Audit** mode (only report) to find out who would be blocked, then switch to **Enforce**. That is how you roll out policies in a real company without breaking other teams.

```bash
cat > platform/kyverno-shop-guardrails.yaml <<'EOF'
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: shop-guardrails
  annotations:
    policies.kyverno.io/description: Minimum production standards for namespaces labelled policy.platform/enforce=true
spec:
  background: true                         # also scan objects that already exist → policy reports
  rules:
    - name: require-image-tag
      match:
        any:
          - resources:
              kinds: [Pod]                 # Kyverno also applies Pod rules to Deployments, Jobs, ... ("autogen")
              namespaceSelector: { matchLabels: { policy.platform/enforce: "true" } }
      validate:
        failureAction: Audit
        message: "Every image needs an explicit version tag, e.g. nginx:1.27"
        pattern:
          spec:
            =(initContainers):             # "=( )" = only check if the field exists
              - image: "*:*"
            containers:
              - image: "*:*"
    - name: disallow-latest-tag
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaceSelector: { matchLabels: { policy.platform/enforce: "true" } }
      validate:
        failureAction: Audit
        message: "The ':latest' tag is not allowed: it is not reproducible and cannot be rolled back"
        pattern:
          spec:
            =(initContainers):
              - image: "!*:latest"
            containers:
              - image: "!*:latest"
    - name: require-requests-and-memory-limit
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaceSelector: { matchLabels: { policy.platform/enforce: "true" } }
      validate:
        failureAction: Audit
        message: "Every container needs CPU/memory requests and a memory limit"
        pattern:
          spec:
            containers:
              - resources:
                  requests: { cpu: "?*", memory: "?*" }    # "?*" = must exist and be non-empty
                  limits:   { memory: "?*" }
    - name: require-probes
      match:
        any:
          - resources:
              kinds: [Deployment, StatefulSet, argoproj.io/v1alpha1/Rollout]   # long-running workloads only (not Jobs)
              namespaceSelector: { matchLabels: { policy.platform/enforce: "true" } }
      validate:
        failureAction: Audit
        message: "Long-running containers need readiness and liveness probes"
        pattern:
          spec:
            template:
              spec:
                containers:
                  - readinessProbe: { periodSeconds: ">0" }
                    livenessProbe:  { periodSeconds: ">0" }
EOF
kubectl apply -f platform/kyverno-shop-guardrails.yaml
kubectl get clusterpolicy shop-guardrails          # wait until READY = True
sleep 20; kubectl -n shop get policyreport          # results of the background scan
```
✅ Expected: `clusterpolicy.kyverno.io/shop-guardrails created`; `READY True`; one report per object with `PASS` > 0 and **`FAIL 0`**. Nothing existing would break, so it is safe to enforce.

```bash
sed -i 's/failureAction: Audit/failureAction: Enforce/' platform/kyverno-shop-guardrails.yaml
kubectl apply -f platform/kyverno-shop-guardrails.yaml
grep -c 'failureAction: Enforce' platform/kyverno-shop-guardrails.yaml
git add -A && git commit -qm "kyverno guardrails: enforce" && echo committed
```
✅ Expected: `configured`; count `4`.

#### Step 3.5: Secrets: see the problem, then fix it with Sealed Secrets (5 min)

```bash
# 1) Anyone who can read etcd (or its backups!) can read your password
etcd_ctl get /registry/secrets/shop/db-credentials --print-value-only | grep -a -o 'change-me-lab-only'
# 2) And it is in Git, in plain text
grep -rn POSTGRES_PASSWORD shop/base/db-credentials.yaml
```
✅ Expected: `change-me-lab-only` printed **from etcd**: kubeadm does not encrypt Secrets at rest by default. Base64 is *encoding*, not encryption. Then the same password from Git.

```bash
# 3) Download the controller's PUBLIC key (safe to share, safe to commit)
kubeseal --fetch-cert --controller-name=sealed-secrets --controller-namespace=kube-system > platform/sealed-secrets.pem
head -1 platform/sealed-secrets.pem
# 4) Encrypt the CURRENT values. Postgres only reads the password when the database is first created,
#    so we must keep the same password here (changing it = a separate, planned rotation).
PW=$(kubectl -n shop get secret db-credentials -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d)
kubectl -n shop create secret generic db-credentials --dry-run=client -o yaml \
  --from-literal=POSTGRES_USER=appuser --from-literal=POSTGRES_PASSWORD="$PW" --from-literal=POSTGRES_DB=shopdb \
  | kubeseal --cert platform/sealed-secrets.pem -o yaml > shop/base/db-credentials-sealed.yaml
unset PW
grep -A3 encryptedData shop/base/db-credentials-sealed.yaml
# 5) Allow the controller to take over the existing Secret (otherwise it refuses to overwrite it)
kubectl -n shop annotate secret db-credentials sealedsecrets.bitnami.com/managed=true
# 6) Swap the files in Git: plaintext out, sealed in
sed -i 's/  - db-credentials.yaml/  - db-credentials-sealed.yaml/' shop/base/kustomization.yaml
git rm -q shop/base/db-credentials.yaml
grep -rn 'change-me' shop/ || echo "no plaintext password in shop/"
apply_shop | grep -i sealed
kubectl -n shop get sealedsecret db-credentials
kubectl -n shop get secret db-credentials -o jsonpath='{.metadata.ownerReferences[0].kind}{"\n"}'
```
✅ Expected:
- `-----BEGIN CERTIFICATE-----`.
- `encryptedData:` followed by long `Ag...` strings.
- `secret/db-credentials annotated`; `no plaintext password in shop/`.
- `sealedsecret.bitnami.com/db-credentials serverside-applied`; `SYNCED True`.
- Owner `SealedSecret`: the controller now manages the Secret.

```bash
# 7) Prove the app and the backups still authenticate with the managed secret
kubectl -n shop rollout restart deploy/backend && kubectl -n shop rollout status deploy/backend
kubectl -n shop create job backup-sealed --from=cronjob/pg-backup
kubectl -n shop wait --for=condition=complete job/backup-sealed --timeout=180s
git commit -qam "secrets: sealed db-credentials, plaintext removed" && echo committed
```
✅ Expected: rollout successful; `job.batch/backup-sealed condition met`.
⚠️ **The old password is still in Git history** (`git log -p`). In real life: **rotate it now**. Deleting the file is not enough.

### Validation criteria

| # | Check | Command | Pass when |
|---|---|---|---|
| V3.1 | PSA enforced | `kubectl get ns shop --show-labels` | `enforce=restricted` |
| V3.2 | Default deny | np-probe from `default` (3.3) | times out |
| V3.3 | Legitimate paths work | `shop /api/healthz; errs 60s` | OK; error_ratio ≈ 0 |
| V3.4 | Least privilege | `kubectl auth can-i get secrets -n shop --as=system:serviceaccount:shop:ci-deployer` | `no` |
| V3.5 | Policies enforced | `kubectl get clusterpolicy shop-guardrails -o yaml \| grep -c 'failureAction: Enforce'` | `4` |
| V3.6 | No plaintext in Git | `grep -rn change-me $LAB/shop` | no output |
| V3.7 | Git = cluster | `diff_shop; echo $?` | `0` |

### Failure-injection exercise: three attacks on your controls

**3-F1: "someone deleted a firewall rule" (connectivity outage that only hits new pods)**

```bash
note "3-F1: DNS egress policy deleted"
kubectl -n shop delete networkpolicy allow-dns-egress
kubectl -n shop rollout restart deploy/backend
sleep 20; kubectl -n shop get pods -l app.kubernetes.io/name=backend
NEW=$(kubectl -n shop get pods -l app.kubernetes.io/name=backend --sort-by=.metadata.creationTimestamp -o name | tail -1)
kubectl -n shop logs $NEW -c wait-for-postgres --tail=3
errs 60s
```
✅ Expected: one new pod stuck in `Init:0/1`; logs `nc: bad address 'postgres'` (the name cannot be looked up: DNS is blocked); error_ratio ≈ 0 (old pods keep serving, thanks to `maxUnavailable: 0`).

**3-F2: "a developer pushes `:latest` and a workload without probes"**

```bash
kubectl -n shop set image deploy/frontend frontend=nginxinc/nginx-unprivileged:latest
kubectl -n shop create deployment quick-test --image=nginxinc/nginx-unprivileged:1.27-alpine
```
✅ Expected: both **rejected**, e.g. `admission webhook "validate.kyverno.svc-fail" denied the request: ... disallow-latest-tag: The ':latest' tag is not allowed...`. The second fails on `require-requests-and-memory-limit` and `require-probes`. Nothing changed: `kubectl -n shop get deploy` still shows 2 deployments.

**3-F3: "I just need a quick debug pod"**

```bash
kubectl -n shop run debug --image=busybox:1.36 -- sleep 3600
```
✅ Expected: `Error from server (Forbidden): pods "debug" is forbidden: violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false ... runAsNonRoot != true ... seccompProfile ...`.

### Rollback / recovery procedure

**3-F1: Git tells you what drifted, and Git fixes it:**

```bash
diff_shop | grep -E '^[-+](kind|  name):'      # shows the missing NetworkPolicy
apply_shop
kubectl -n shop rollout status deploy/backend   # the init container retries every 2 s, so it recovers by itself
diff_shop; echo "drift: $?"; note "3-F1 fixed by re-applying Git"
```
✅ Expected: the diff shows `allow-dns-egress`; rollout completes without a manual restart; `drift: 0`.

**3-F3: debug the compliant way.** Attach a temporary debug container to an existing pod, using a security profile that passes `restricted`:

```bash
POD=$(kubectl -n shop get pod -l app.kubernetes.io/name=backend -o name | head -1)
kubectl -n shop debug -it $POD --image=busybox:1.36 --profile=restricted --target=backend -- sh
# inside the debug shell (it shares the pod's network):
#   wget -qO- localhost:9898/healthz ; nslookup postgres ; exit
```
✅ Expected: `{"status":"OK"}` and the address of `postgres`. The debug container runs as the pod's non-root user, and the pod is not restarted.

**3-F2: controlled break-glass.** Sometimes an incident really needs an exception. Do it **visibly, narrowly and temporarily** with a Kyverno `PolicyException`, never by disabling the policy:

```bash
cat > $LAB/ops/break-glass-frontend.yaml <<'EOF'
apiVersion: kyverno.io/v2
kind: PolicyException
metadata:
  name: inc-4711-frontend-hotfix
  namespace: shop
  annotations:
    incident: INC-4711
    approved-by: security-oncall
    expires: "remove after the incident review"
spec:
  exceptions:
    - policyName: shop-guardrails
      ruleNames: [disallow-latest-tag, autogen-disallow-latest-tag]     # only this rule; "autogen-" = the Deployment version
  match:
    any:
      - resources:
          kinds: [Pod, Deployment, ReplicaSet]
          namespaces: [shop]
          names: ["frontend*"]                                           # only the frontend
EOF
kubectl apply -f $LAB/ops/break-glass-frontend.yaml
# Would the hotfix be admitted now? Server-side dry run: checked by every admission controller, NOT saved.
kubectl -n shop set image deploy/frontend frontend=nginxinc/nginx-unprivileged:latest --dry-run=server -o name
# Incident over: remove the exception and confirm the guardrail is back
kubectl delete -f $LAB/ops/break-glass-frontend.yaml
kubectl -n shop set image deploy/frontend frontend=nginxinc/nginx-unprivileged:latest --dry-run=server -o name
```
✅ Expected: with the exception, `deployment.apps/frontend` (admitted, dry run); after deleting it, `denied the request` again.
💡 If the exception is ignored, your Kyverno install may restrict where exceptions may live. Check `helm get values kyverno -n kyverno -a | grep -A3 policyExceptions`.

### Production best practices
- **Defense in depth:** PSA `restricted` + default-deny NetworkPolicies + least-privilege RBAC + admission policies + quotas in **every** application namespace. Create them automatically with every new namespace (a namespace template or Kyverno `generate` rule).
- **Roll out policies Audit → reports → Enforce**, and always give teams a clear error message. Run Kyverno with 3 replicas: if a `Fail`-mode webhook is down, nobody can deploy.
- **Secrets:** enable **encryption at rest** (`EncryptionConfiguration`, ideally with a KMS provider) on the API server, protect etcd backups like the passwords they contain, and prefer an external secret store (Vault or a cloud secret manager via External Secrets Operator). Rotate any secret that ever touched Git.
- **CI never uses cluster-admin:** use a namespaced ServiceAccount with short-lived tokens (`kubectl create token`, or OIDC/workload identity), with no `secrets`, `delete` or RBAC verbs.
- **Restrict egress** (no general internet access from app pods) and log policy denies. Calico can log denied flows.
- **Supply chain:** pin images by digest and verify signatures (Kyverno `verifyImages` + cosign).
- ⭐ Kubernetes' built-in **ValidatingAdmissionPolicy** (CEL) can replace simple Kyverno rules with no extra webhook to operate.

**Debrief:** *Why did deleting one NetworkPolicy only break **new** pods? Why must the policy rollout start in Audit mode?*

---

## Task 4: Measure and Release Safely (Observability, SLOs and Canary)

| ⏱️ Time limit | 📈 Difficulty |
|---|---|
| **20 minutes** | ★★★★★ |

### In plain words
You stop guessing whether the shop is healthy and start **measuring** it the way users experience it: what share of requests succeed. You turn that into a target (an SLO) and alerts. Then you release a new **checkout** service as a **canary**: a small slice of users gets the new version first, and an automatic check promotes it or rolls it back based on those measurements.

### Scenario
Last quarter a release passed every health check but returned errors to 30% of checkout customers for 40 minutes, and nobody was paged. Management wants two things: **(1)** an availability target with alerts that fire on real user pain, and **(2)** releases that limit the damage of a bad version and **roll back by themselves**.

### Learning objectives
- Query the **RED** signals (Rate, Errors, Duration) from ingress metrics with **PromQL**.
- Define an **SLO** and **error budget**, and write **recording rules** and **burn-rate alerts** as a `PrometheusRule`.
- Deploy an **Argo Rollouts canary** with an **AnalysisTemplate** that queries Prometheus.
- Watch a good release promote itself, and a bad one (healthy pods, failing users) **abort automatically**.

### Prerequisites
- Tasks 1–3 complete; `errs 60s` ≈ 0.
- kube-prometheus-stack, ingress-nginx metrics and Argo Rollouts installed (Section 3); `kubectl argo rollouts version` works.

### Key concepts

| Concept | In simple words |
|---|---|
| **SLI** | A measurement of user happiness. Here: successful (non-5xx) requests ÷ all requests at the ingress. |
| **SLO** | The target for the SLI, e.g. **99.9%** over 30 days. |
| **Error budget** | What you may fail: 0.1% of requests (≈ 43 minutes of full outage per 30 days). Spend it on releases and experiments, not on avoidable incidents. |
| **Burn rate** | How fast you spend the budget. Burn rate 1 = exactly on budget; **14.4 = the monthly budget is gone in about 2 days** → page someone now. |
| **Recording rule** | A query that Prometheus pre-computes and stores under a new name, so dashboards and alerts stay fast and consistent. |
| **Canary** | Run the new version next to the old one for a small share of traffic, measure, then continue or abort. |
| **AnalysisTemplate** | The Rollout's "judge": a PromQL query plus a pass condition. |

### Implementation steps

#### Step 4.1: Look at the shop through its metrics (4 min)

```bash
cd $LAB
# Open a tunnel to Prometheus on localhost:9090 (runs in the background; the pq helper uses it)
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 >/dev/null 2>&1 & PF_PID=$!
sleep 3
# Is Prometheus scraping the ingress controller?
curl -s localhost:9090/api/v1/targets | jq -r '.data.activeTargets[] | select(.labels.job|test("ingress")) | "\(.labels.job) \(.labels.instance) \(.health)"'
# RATE + ERRORS: requests per second, by Ingress and HTTP status
pq 'sum by (ingress, status) (rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api"}[2m]))'
# DURATION: the 95th-percentile response time per Ingress (95% of requests are faster than this)
pq 'histogram_quantile(0.95, sum by (le, ingress) (rate(nginx_ingress_controller_request_duration_seconds_bucket{ingress=~"shop-web|shop-api"}[5m])))'
# Logs give the details behind the numbers: client, path, status, upstream pod, time
kubectl -n ingress-nginx logs deploy/ingress-nginx-controller --tail=3
```
✅ Expected: 2 targets `up`; rows like `{"ingress":"shop-api","status":"200"}  2.5`; p95 values like `0.005` (seconds); access-log lines ending with the backend pod IP and response time.
💡 We filter on the `ingress` label, not `namespace`. The ingress-nginx metric already has a `namespace` label, and Prometheus renames it to `exported_namespace` when it clashes with its own target label.

#### Step 4.2: Define the SLO and its alerts (4 min)

**SLO:** *99.9% of shop requests at the edge succeed (are not 5xx) over 30 days.*

```bash
cat > platform/shop-slo-rules.yaml <<'EOF'
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata: { name: shop-slo, namespace: monitoring }
spec:
  groups:
    - name: shop-slo.recording                  # error ratio over 4 time windows
      interval: 30s
      rules:
        - record: shop:error_ratio:rate5m
          expr: |
            (sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout",status=~"5.."}[5m])) or vector(0))
            / sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout"}[5m]))
        - record: shop:error_ratio:rate30m
          expr: |
            (sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout",status=~"5.."}[30m])) or vector(0))
            / sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout"}[30m]))
        - record: shop:error_ratio:rate1h
          expr: |
            (sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout",status=~"5.."}[1h])) or vector(0))
            / sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout"}[1h]))
        - record: shop:error_ratio:rate6h
          expr: |
            (sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout",status=~"5.."}[6h])) or vector(0))
            / sum(rate(nginx_ingress_controller_requests{ingress=~"shop-web|shop-api|checkout"}[6h]))
    - name: shop-slo.alerts
      rules:
        - alert: ShopErrorBudgetFastBurn        # burn 14.4× in the long AND short window → wake someone up
          expr: shop:error_ratio:rate1h > (14.4 * 0.001) and shop:error_ratio:rate5m > (14.4 * 0.001)
          for: 2m
          labels: { severity: page }
          annotations:
            summary: "Shop is burning its monthly error budget 14.4x too fast"
            runbook_url: "https://runbooks.example.internal/shop/slo-burn"
        - alert: ShopErrorBudgetSlowBurn        # burn 6× over hours → create a ticket, no page
          expr: shop:error_ratio:rate6h > (6 * 0.001) and shop:error_ratio:rate30m > (6 * 0.001)
          for: 15m
          labels: { severity: ticket }
          annotations: { summary: "Shop error budget is eroding steadily" }
        - alert: ShopLabErrorSpike              # LAB ONLY: fast feedback so you can see an alert fire within minutes
          expr: shop:error_ratio:rate5m > 0.01
          for: 1m
          labels: { severity: lab }
          annotations: { summary: "Lab: more than 1% of shop requests are failing" }
        - alert: ShopPodCrashLooping
          expr: increase(kube_pod_container_status_restarts_total{namespace="shop"}[10m]) > 3
          for: 5m
          labels: { severity: ticket }
          annotations: { summary: "{{ $labels.pod }} / {{ $labels.container }} keeps restarting" }
EOF
kubectl apply -f platform/shop-slo-rules.yaml
sleep 60
# Did Prometheus load the rules? Are they healthy?
curl -s localhost:9090/api/v1/rules | jq -r '.data.groups[] | select(.name|startswith("shop-slo")) | .rules[] | "\(.type)\t\(.health)\t\(.name)"'
pq 'shop:error_ratio:rate5m'
git add -A && git commit -qm "SLO rules and burn-rate alerts" && echo committed
```
✅ Expected: 4 `recording ok` lines and 4 `alerting ok` lines; the error ratio is `0`.
💡 **Why two windows?** The 1h window proves the problem is *big*; the 5m window proves it is *still happening*. Together they page fast for real outages, stop paging soon after recovery, and ignore a 30-second blip.

#### Step 4.3: Deploy checkout as a canary-ready Rollout (5 min)

🎯 A `Rollout` is a Deployment with release steps. The checkout app is a tiny nginx whose **version** and **HTTP status** come from environment variables, so you can simulate good and bad releases by editing one line.

```bash
mkdir -p shop/checkout
cat > shop/checkout/checkout.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata: { name: checkout-nginx-template }
data:
  # nginx fills in ${...} from environment variables when the container starts
  default.conf.template: |
    server {
      listen 8080;
      location = /healthz { access_log off; default_type text/plain; return 200 'ok'; }
      location / {
        default_type application/json;
        return ${RESPONSE_CODE} '{"service":"checkout","version":"${APP_VERSION}"}';
      }
    }
---
apiVersion: v1
kind: Service
metadata: { name: checkout }
spec:
  selector: { app.kubernetes.io/name: checkout }      # old AND new pods → traffic splits by pod count
  ports: [{ name: http, port: 80, targetPort: http }]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata: { name: checkout }
spec:
  ingressClassName: nginx
  tls: [{ hosts: [shop.local], secretName: shop-tls }]
  rules:
    - host: shop.local
      http:
        paths:
          - path: /checkout
            pathType: Prefix
            backend: { service: { name: checkout, port: { name: http } } }
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: checkout }
spec:
  replicas: 5                       # 5 pods: "20%" = 1 canary pod + 4 stable pods
  revisionHistoryLimit: 3
  selector: { matchLabels: { app.kubernetes.io/name: checkout } }
  template:
    metadata:
      labels: { app.kubernetes.io/name: checkout, app.kubernetes.io/component: api, exposure: public }
    spec:
      automountServiceAccountToken: false
      priorityClassName: shop-critical
      securityContext: { runAsNonRoot: true, runAsUser: 101, runAsGroup: 101, seccompProfile: { type: RuntimeDefault } }
      containers:
        - name: checkout
          image: nginxinc/nginx-unprivileged:1.27-alpine
          ports: [{ name: http, containerPort: 8080 }]
          env:                                        # ← the "release": change these two lines
            - { name: APP_VERSION,   value: "v1" }
            - { name: RESPONSE_CODE, value: "200" }
          resources: { requests: { cpu: 20m, memory: 32Mi }, limits: { memory: 64Mi } }
          readinessProbe: { httpGet: { path: /healthz, port: http }, periodSeconds: 5 }
          livenessProbe:  { httpGet: { path: /healthz, port: http }, periodSeconds: 10 }
          lifecycle: { preStop: { sleep: { seconds: 5 } } }
          securityContext: { allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: { drop: ["ALL"] } }
          volumeMounts:
            - { name: template, mountPath: /etc/nginx/templates, readOnly: true }
            - { name: confd,    mountPath: /etc/nginx/conf.d }      # the rendered config is written here
            - { name: tmp,      mountPath: /tmp }
      volumes:
        - { name: template, configMap: { name: checkout-nginx-template } }
        - { name: confd, emptyDir: {} }
        - { name: tmp,   emptyDir: {} }
  strategy:
    canary:
      steps:
        - setWeight: 20                 # 1 of 5 pods runs the new version → ~20% of requests
        - pause: { duration: 60s }      # collect real traffic
        - analysis:                     # ask Prometheus: is it healthy? (fails → automatic abort)
            templates: [{ templateName: checkout-success-rate }]
        - setWeight: 60
        - pause: { duration: 30s }
        # end of steps → 100% (promoted)
EOF

cat > shop/checkout/analysis.yaml <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: { name: checkout-success-rate }
spec:
  metrics:
    - name: success-rate
      initialDelay: 30s
      interval: 30s
      count: 3                          # 3 measurements, 30 s apart
      failureLimit: 1                   # more than 1 bad measurement → Failed → abort
      successCondition: len(result) > 0 && result[0] >= 0.95
      provider:
        prometheus:
          address: http://monitoring-kube-prometheus-prometheus.monitoring.svc:9090
          # share of checkout requests that are NOT 5xx (no traffic → no data → counts as failure)
          query: |
            sum(rate(nginx_ingress_controller_requests{ingress="checkout",status!~"5.."}[2m]))
            / sum(rate(nginx_ingress_controller_requests{ingress="checkout"}[2m]))
EOF

cat > shop/checkout/kustomization.yaml <<'EOF'
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop
resources: [checkout.yaml, analysis.yaml]
labels:
  - pairs: { app.kubernetes.io/part-of: shop, team: checkout, cost-center: cc-1234 }
    includeSelectors: false
    includeTemplates: true
EOF

# Add checkout to the production overlay, so the normal pipeline (apply_shop) ships it
sed -i 's#  - resilience.yaml#  - resilience.yaml\n  - ../../checkout#' shop/overlays/prod/kustomization.yaml
grep -A2 'resources:' shop/overlays/prod/kustomization.yaml
apply_shop | grep -E 'checkout'
kubectl argo rollouts get rollout checkout -n shop
# Make the "users" call checkout too
kubectl -n loadgen set env deploy/loadgen TARGET_PATHS="/ /api/ /checkout"
sleep 15; shop /checkout; echo
git add -A && git commit -qm "checkout v1 as canary Rollout" && echo committed
```
✅ Expected:
- `resources:` lists base, resilience and checkout.
- ConfigMap, Service, Ingress, Rollout and AnalysisTemplate are `serverside-applied`. No Kyverno or PSA rejections: the manifest already follows every rule from Task 3.
- The Rollout shows `Status: ✔ Healthy` with 5 pods. **The first version goes straight to 100%**, because there is nothing to compare it with.
- `{"service":"checkout","version":"v1"}`.

#### Step 4.4: A good release promotes itself (4 min)

```bash
sed -i 's/value: "v1"/value: "v2"/' shop/checkout/checkout.yaml
git commit -qam "checkout v2" && apply_shop | grep rollout
# Live view: steps, weights, pods, analysis (Ctrl-C when "Healthy", about 3 minutes)
kubectl argo rollouts get rollout checkout -n shop --watch
```

While it is paused at 20%, run this **in a second terminal**:

```bash
for i in $(seq 40); do shop /checkout; echo; done | sort | uniq -c     # ~32 × v1, ~8 × v2
kubectl -n shop get analysisrun                                         # Running → Successful
```
✅ Expected: the watch shows `Step: 1/5 … SetWeight: 20`, then the `analysis` step `✔ Successful`, then `60`, then `Healthy` with all 5 pods on the new revision. `uniq -c` shows a mix of v1 and v2 at roughly 80/20.

### Validation criteria

| # | Check | Command | Pass when |
|---|---|---|---|
| V4.1 | Metrics flowing | RED queries (4.1) | return numbers for shop-web and shop-api |
| V4.2 | SLO rules healthy | rules query (4.2) | 4 recording + 4 alerting, all `ok` |
| V4.3 | Traffic split seen | `uniq -c` loop | both v1 and v2 answered during the canary |
| V4.4 | Auto-promotion | `kubectl argo rollouts status checkout -n shop` | `Healthy`, AnalysisRun `Successful`, `shop /checkout` → v2 |
| V4.5 | Auto-abort | failure exercise below | the bad version never passes 20%; stable stays v2 |
| V4.6 | Alerting | alerts query below | `ShopLabErrorSpike` seen `pending`/`firing`; **no** `ShopErrorBudgetFastBurn` |

### Failure-injection exercise: "healthy pods, unhappy customers"

Version v3 passes every health check (`/healthz` returns 200) but returns **503 to customers**. Kubernetes alone would roll it out completely.

```bash
note "4-F: checkout v3 (returns 503) released"
sed -i -e 's/value: "v2"/value: "v3"/' -e 's/value: "200"/value: "503"/' shop/checkout/checkout.yaml
git commit -qam "checkout v3" && apply_shop | grep rollout
kubectl argo rollouts get rollout checkout -n shop --watch      # 20% → analysis ✖ → Degraded (Ctrl-C)
```

In a second terminal, watch the impact from three angles:

```bash
errs 60s                                            # what loadgen users saw
pq 'shop:error_ratio:rate5m'                        # what the SLO sees
# Which alerts are pending or firing?
curl -s localhost:9090/api/v1/alerts | jq -r '.data.alerts[] | select(.labels.alertname|startswith("Shop")) | "\(.labels.alertname) \(.state)"'
# The judge's measurements (success ratio per check)
kubectl -n shop get analysisrun -o jsonpath='{range .items[*]}{.metadata.name}{"  "}{.status.phase}{"  "}{.status.metricResults[0].measurements[*].value}{"\n"}{end}'
```
✅ Expected:
- The Rollout reaches `SetWeight: 20` and stays there. The analysis reports values around `0.80`–`0.85` (below 0.95), the AnalysisRun becomes `Failed`, and the Rollout is `✖ Degraded` with message `RolloutAborted`. The canary pod is removed and the 5 v2 pods serve everything.
- `errs` shows some 503s for about 2 minutes, then 0. `ShopLabErrorSpike` goes `pending` → `firing`. No FastBurn page: the 1h window is not burning.

> 💡 **Look at what did *not* happen:** no pod ever failed a probe, so Kubernetes thought everything was fine. Only **measuring user outcomes** caught it, and the canary limited the damage to ~20% of checkout traffic for ~2 minutes instead of 100% for 40 minutes.

### Rollback / recovery procedure

```bash
# Traffic is already back on v2 (automatic). Now make Git match reality, or the next deploy retries v3:
git revert --no-edit HEAD
apply_shop | grep rollout
kubectl argo rollouts get rollout checkout -n shop      # spec == stable version → Healthy at once, no canary steps
diff_shop; echo "drift: $?"; note "4-F: v3 aborted automatically, Git reverted"
```
✅ Expected: `Healthy`, all pods on the v2 revision, `drift: 0`.

If Git is unavailable during an incident, use the manual controls:
- `kubectl argo rollouts abort checkout -n shop`: stop a canary right now.
- `kubectl argo rollouts undo checkout -n shop`: redeploy the previous version.

Both leave Git out of date, so revert the commit afterwards.

⭐ **Optional dashboards:** `kubectl -n monitoring port-forward --address 0.0.0.0 svc/monitoring-grafana 3000:80 &`, then open `http://<master-IP>:3000` (user `admin`, password `lab-only-change-me`) and import dashboard ID **9614** (NGINX Ingress controller).

> Keep the Prometheus port-forward (`$PF_PID`) running: Task 6 uses `pq` again. If you closed the terminal, restart it with the command from Step 4.1.

### Production best practices
- **Page on symptoms, not causes:** alert on SLO burn rate (users hurting), not on CPU. Every alert needs a runbook link and an owner.
- **The analysis must measure what users get:** success rate *and* latency, with enough traffic to be meaningful. "No data" must count as failure, not success.
- **Probes check that the process is alive; they don't check correctness.** Combine them with progressive delivery.
- **Production canaries are longer** (cover real traffic patterns) and use precise traffic splitting: Argo Rollouts with an ingress, **Gateway API** or a service mesh, so 5% means exactly 5% even with few pods. Add a manual gate (`pause: {}`) before risky steps such as schema changes.
- **Keep observability itself reliable:** Prometheus with persistent storage and retention, long-term storage (Thanos/Mimir) for 30-day SLOs, Alertmanager routing to on-call, and logs/traces (Loki, OpenTelemetry) for the *why*.
- ingress-nginx is retired upstream: plan new edge work on **Gateway API**.

**Debrief:** *Why didn't the FastBurn alert page anyone, and is that the right outcome? What would happen to the analysis at night with only 1 request per minute?*

---

## Task 5: Day-2 Operations (Upgrades, etcd Backup and Restore, API Machinery)

| ⏱️ Time limit | 📈 Difficulty |
|---|---|
| **20 minutes** | ★★★★★ |

### In plain words
This task covers the "boring" work that keeps a cluster alive for years:
- checking that the cluster is ready for an upgrade;
- backing up **etcd** (the cluster's database, where every Kubernetes object lives) and **restoring** it after a disaster;
- understanding how the API server stores custom objects, why deletes can hang, and who "owns" each field;
- rolling back a broken Helm release.

⚠️ **The etcd restore rewinds the whole cluster in time.** Only do it on a lab cluster.

### Scenario
You are the on-call platform engineer this week. The tasks on your list:
1. Prepare the quarterly upgrade report.
2. Prove that the etcd backups can be restored. The audit asks for a measured **RTO** (recovery time).
3. Help a developer whose custom object "won't delete".
4. Explain why the pipeline suddenly fails with a "conflict".

During the week, someone **deletes the `ledger` namespace** by accident, and a bad metrics-server upgrade blinds the autoscaler.

### Learning objectives
- Assess upgrade readiness: versions, version skew, certificate expiry, deprecated APIs, drain blockers.
- Take, verify and copy off-node an **etcd snapshot**; **restore** it on a kubeadm control plane and measure the RTO.
- Create a **CRD** with schema and **CEL validation**; explain and safely clear a stuck **finalizer**.
- Read **managedFields**, cause and resolve a **server-side apply conflict**.
- Recover a failed **Helm** release with `helm rollback`.

### Prerequisites
- Tasks 1–4 complete; `diff_shop` returns 0.
- `etcdctl` and `etcdutl` installed (Section 3.5): `etcd_ctl endpoint health` is healthy.
- SSH from the master to both workers works: `ssh $W1 hostname`.

### Key concepts

| Concept | In simple words |
|---|---|
| **etcd** | The key-value database behind the API server. Lose it without a backup = lose the cluster's entire configuration. |
| **Snapshot / restore** | A point-in-time copy of etcd. A restore brings back **everything** as it was at that moment, and loses everything created afterwards. |
| **Static pod** | A pod the kubelet runs straight from a file in `/etc/kubernetes/manifests`. On kubeadm, etcd and the API server are static pods: move the file away and the pod stops. |
| **RTO / RPO** | RTO = how long the recovery took. RPO = how much recent data was lost (the time since the last snapshot). |
| **CRD** | Teaches the API server a new object type (here `Backup`), including validation rules. |
| **Finalizer** | A "do not delete yet" flag. A controller must do its cleanup and then remove the flag. No controller → stuck in `Terminating`. |
| **managedFields** | The API server remembers which tool (*field manager*) last set each field. Two tools setting the same field differently = **conflict**. |
| **Version skew** | The control plane is upgraded first, one minor version at a time. Kubelets may lag behind (up to 3 minor versions) but may never be newer. |

### Implementation steps

#### Step 5.1: Upgrade readiness report (4 min)

```bash
cd $LAB
# Versions of every component
kubectl version
kubectl get nodes -o custom-columns=NODE:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion,OS:.status.nodeInfo.osImage
# Which upgrades are available? (read-only: changes nothing)
sudo kubeadm upgrade plan 2>&1 | tail -20
# Certificates: kubeadm certificates expire after 1 year
sudo kubeadm certs check-expiration
# Is anything still calling APIs that a future version removes? (no output = good)
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis
# Drain blockers: a PDB with ALLOWED DISRUPTIONS 0 makes "kubectl drain" hang
kubectl get pdb -A
# Add-ons that must support the target version
helm list -A
```
✅ Expected:
- All nodes on the same kubelet version.
- `kubeadm upgrade plan` either lists a newer version with the exact `kubeadm upgrade apply vX.Y.Z` command, or says you are already up to date.
- Certificates show `RESIDUAL TIME` ~ 364d; the CAs show ~ 9y.
- No deprecated-API lines.
- Every PDB has `ALLOWED DISRUPTIONS` ≥ 1.

Record your findings with `note`. This is the **upgrade runbook** you would follow (do **not** run it now):

| Order | Where | What |
|:-:|---|---|
| 1 | — | Read the release notes; confirm Calico, ingress, cert-manager, Kyverno and Argo support the target version |
| 2 | master | etcd snapshot + `/etc/kubernetes/pki` backup (Step 5.2) |
| 3 | master | Upgrade the `kubeadm` package → `sudo kubeadm upgrade apply vX.Y.Z` (one minor version at a time) |
| 4 | master | `kubectl drain` master → upgrade `kubelet` + `kubectl` packages → `sudo systemctl restart kubelet` → `kubectl uncordon` |
| 5 | each worker, **one at a time** | drain → upgrade `kubeadm` → `sudo kubeadm upgrade node` → upgrade `kubelet` → restart → uncordon → check `errs` |
| 6 | — | Upgrade add-ons; re-run the checks above |

💡 `kubeadm upgrade apply` also **renews the certificates**. Clusters that are never upgraded must run `sudo kubeadm certs renew all` before the year is over, or the API server stops working.

#### Step 5.2: Back up etcd, before something goes wrong (4 min)

🎯 First create the data you will "lose" later: a small `ledger` application.

```bash
kubectl create namespace ledger
kubectl -n ledger create configmap accounts --from-literal=alice=100 --from-literal=bob=250
kubectl -n ledger create deployment ledger-api --image=nginxinc/nginx-unprivileged:1.27-alpine --replicas=2
kubectl -n ledger rollout status deploy/ledger-api
```
✅ Expected: `configmap/accounts created`; `deployment "ledger-api" successfully rolled out`.

```bash
# 1) Take the snapshot (a consistent copy of the whole database)
sudo mkdir -p /var/backups/etcd
etcd_ctl snapshot save /var/backups/etcd/lab-snap.db
# 2) Verify it: is it readable, and how big is it?
sudo etcdutl snapshot status /var/backups/etcd/lab-snap.db -w table
sudo sha256sum /var/backups/etcd/lab-snap.db | sudo tee /var/backups/etcd/lab-snap.db.sha256
# 3) Back up the certificates too. Without them, a new master cannot use the snapshot.
sudo tar czf /var/backups/etcd/pki.tgz -C /etc/kubernetes pki
# 4) Copy both OFF the master (a backup on the same disk dies with the disk)
sudo cat /var/backups/etcd/lab-snap.db | ssh $W2 'cat > ~/lab-snap.db' && ssh $W2 'ls -lh ~/lab-snap.db'
note "etcd snapshot taken (ledger exists, no CRD yet)"
```
✅ Expected: `Snapshot saved at /var/backups/etcd/lab-snap.db`; a table with `HASH`, `REVISION`, `TOTAL KEYS`, `TOTAL SIZE` (a few MB to tens of MB); the sha256 line; the copy listed on worker2.
⚠️ The snapshot contains **every Secret** (Task 3 showed they are not encrypted). Store backups encrypted and access-controlled.

#### Step 5.3: Custom resources, validation and finalizers (4 min)

```bash
cat > platform/backup-crd.yaml <<'EOF'
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata: { name: backups.demo.io }
spec:
  group: demo.io
  scope: Namespaced
  names: { plural: backups, singular: backup, kind: Backup, shortNames: [bkp] }
  versions:
    - name: v1
      served: true
      storage: true
      additionalPrinterColumns:                       # extra columns in "kubectl get"
        - { name: Target,    type: string,  jsonPath: .spec.target }
        - { name: Retention, type: integer, jsonPath: .spec.retentionDays }
        - { name: Age,       type: date,    jsonPath: .metadata.creationTimestamp }
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [target, schedule, retentionDays]
              properties:
                target:        { type: string }
                schedule:      { type: string }
                retentionDays: { type: integer, minimum: 1, maximum: 365 }
              x-kubernetes-validations:               # CEL rule: business logic checked by the API server itself
                - rule: "!self.target.startsWith('prod-') || self.retentionDays >= 7"
                  message: "production backups must be kept at least 7 days"
EOF
kubectl apply -f platform/backup-crd.yaml
kubectl wait --for=condition=Established crd/backups.demo.io

# A valid object, with a finalizer ("a controller must clean up before deletion")
cat <<'EOF' | kubectl apply -f -
apiVersion: demo.io/v1
kind: Backup
metadata: { name: prod-orders, namespace: shop, finalizers: [demo.io/delete-remote-copies] }
spec: { target: prod-orders, schedule: "0 * * * *", retentionDays: 14 }
EOF
kubectl -n shop get bkp
# An INVALID object: the API server itself rejects it
cat <<'EOF' | kubectl apply -f -
apiVersion: demo.io/v1
kind: Backup
metadata: { name: prod-bad, namespace: shop }
spec: { target: prod-payments, schedule: "0 * * * *", retentionDays: 1 }
EOF
```
✅ Expected: `established`; a table `NAME prod-orders TARGET prod-orders RETENTION 14 AGE ...`; for `prod-bad`: `The Backup "prod-bad" is invalid: spec: Invalid value: "object": production backups must be kept at least 7 days`.

```bash
# The developer's problem: "delete hangs forever"
kubectl -n shop delete bkp prod-orders --wait=false
kubectl -n shop get bkp prod-orders -o jsonpath='deletionTimestamp={.metadata.deletionTimestamp} finalizers={.metadata.finalizers}{"\n"}'
```
✅ Expected: the object still exists, with a `deletionTimestamp` **and** the finalizer. It waits for a controller that does not exist.

```bash
# The fix: ONLY after confirming the cleanup is done or not needed, remove the finalizer by hand
kubectl -n shop patch bkp prod-orders --type=merge -p '{"metadata":{"finalizers":null}}'
kubectl -n shop get bkp
```
✅ Expected: `patched`, then `No resources found in shop namespace.`
⚠️ Removing finalizers blindly can leave orphaned resources (cloud disks, DNS records, load balancers) that you keep paying for. First find out *which controller* should have removed it, and why it didn't.

#### Step 5.4: "The pipeline says conflict": field ownership (3 min)

```bash
# Someone scales the frontend by hand during an incident...
kubectl -n shop scale deploy frontend --replicas=5
# ...and later the normal pipeline runs
apply_shop 2>&1 | grep -iA3 conflict
```
✅ Expected: `Apply failed with 1 conflict: conflict with "kubectl-scale" ...: .spec.replicas`. The manager name may be `kubectl` on older versions. The API server refuses to silently overwrite another manager's change.

```bash
# Who owns which part of the object?
kubectl -n shop get deploy frontend --show-managed-fields \
  -o jsonpath='{range .metadata.managedFields[*]}{.manager}{"\t"}{.operation}{"\t"}{.subresource}{"\n"}{end}'
```
✅ Expected: lines like `shop-pipeline Apply`, `kubectl-scale Update scale`, `kube-controller-manager Update status`.

You must **decide** who is right:
- **Git wins** (the manual scale was temporary): take ownership back with `--force-conflicts`.
- **The other manager wins** (e.g. an HPA owns replicas): **remove the field from Git**. This is exactly why the backend has no `replicas:` line.

```bash
apply_shop --force-conflicts | grep frontend
kubectl -n shop get deploy frontend      # back to 3/3
diff_shop; echo "drift: $?"
```
✅ Expected: `deployment.apps/frontend serverside-applied`; `READY 3/3`; `drift: 0`.

### Validation criteria

| # | Check | Command | Pass when |
|---|---|---|---|
| V5.1 | Upgrade report | your `notes.md` | versions, cert expiry, deprecated APIs, PDB blockers recorded |
| V5.2 | Snapshot valid | `sudo etcdutl snapshot status /var/backups/etcd/lab-snap.db -w table` | table printed; copy exists on worker2 |
| V5.3 | CEL validation | `prod-bad` apply (5.3) | rejected with the 7-days message |
| V5.4 | Finalizer handled | `kubectl -n shop get bkp` | no objects left |
| V5.5 | SSA conflict resolved | `diff_shop; echo $?` | `0`, frontend 3/3 |
| V5.6 | Restore drill (below) | `kubectl -n ledger get cm accounts -o jsonpath='{.data}'` | `{"alice":"100","bob":"250"}`; RTO written in notes |
| V5.7 | Helm recovered (below) | `helm status metrics-server -n kube-system`; `kubectl top nodes` | `deployed`; node numbers shown |

### Failure-injection exercise

**5-F1: "someone deleted the ledger namespace"**

```bash
note "5-F1 START: ledger namespace deleted"
kubectl delete namespace ledger
kubectl get ns ledger
```
✅ Expected: `namespace "ledger" deleted`, then `Error from server (NotFound)`. The app, its data and its config are gone, and **ledger is not in Git**, so there is nothing to re-apply. The etcd snapshot is your only copy.

**5-F2: "a typo in a Helm upgrade, followed by a panicked 'fix'"**

```bash
note "5-F2: metrics-server upgrade with a bad flag"
# A typo: "banana" is not a valid duration → the new pod crashes
helm upgrade metrics-server metrics-server/metrics-server -n kube-system --reuse-values \
  --set 'args={--kubelet-insecure-tls,--metric-resolution=banana}' --wait --timeout 90s
helm history metrics-server -n kube-system | tail -3
kubectl -n kube-system get pods -l app.kubernetes.io/name=metrics-server
# A second responder "fixes" the crash loop by scaling metrics-server to zero...
kubectl -n kube-system scale deploy metrics-server --replicas=0
sleep 30
kubectl top nodes
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl -n shop get hpa backend
```
✅ Expected:
- Helm fails after 90 s (`UPGRADE FAILED` … `context deadline exceeded` or `not ready`); history shows the newest revision `failed`.
- One pod in `CrashLoopBackOff` and the old one still Running, until the scale to zero.
- Then: `error: Metrics API not available`; APIService `AVAILABLE False (MissingEndpoints)`; HPA `TARGETS cpu: <unknown>/70%`. **The autoscaler is now blind**: the next traffic spike will not add pods.

### Rollback / recovery procedure

**5-F1: restore etcd from the snapshot (run every command on the master)**

> ⚠️ While etcd and the API server are stopped, **kubectl does not work**. Your apps keep serving users (the data plane does not need the control plane), but nothing can be changed. Read all ten steps before you start.

```bash
note "5-F1: restore started"
# 1) Stop the API server and etcd: move their static-pod files OUT of the kubelet's folder
sudo mkdir -p /etc/kubernetes/manifests-off
sudo mv /etc/kubernetes/manifests/etcd.yaml /etc/kubernetes/manifests/kube-apiserver.yaml /etc/kubernetes/manifests-off/
# 2) Wait until both containers are really gone
until [ -z "$($CRI ps --name '^(etcd|kube-apiserver)$' -q)" ]; do echo "waiting for etcd/apiserver to stop"; sleep 3; done
# 3) Read this member's name and peer URL from its manifest (the restore needs them)
M=/etc/kubernetes/manifests-off/etcd.yaml
NAME=$(sudo grep -- '--name=' $M | sed 's/.*--name=//')
PEER=$(sudo grep -- '--initial-advertise-peer-urls=' $M | sed 's/.*=//')
echo "name=$NAME peer=$PEER"
# 4) Restore the snapshot into a NEW folder. The old /var/lib/etcd stays untouched, so you can go back.
sudo etcdutl snapshot restore /var/backups/etcd/lab-snap.db --data-dir /var/lib/etcd-restored \
  --name "$NAME" --initial-cluster "$NAME=$PEER" --initial-advertise-peer-urls "$PEER"
# 5) Point etcd's data volume at the restored folder
sudo sed -i 's#path: /var/lib/etcd$#path: /var/lib/etcd-restored#' $M
sudo grep -n 'etcd-restored' $M
# 6) Start etcd and the API server again
sudo mv /etc/kubernetes/manifests-off/etcd.yaml /etc/kubernetes/manifests-off/kube-apiserver.yaml /etc/kubernetes/manifests/
until kubectl get --raw=/readyz >/dev/null 2>&1; do echo "waiting for API server"; sleep 5; done; echo "API server ready"
# 7) Restart the controller-manager and scheduler so they drop their (now wrong) in-memory caches
$CRI ps --name '^(kube-controller-manager|kube-scheduler)$' -q | xargs -r $CRI stop
# 8) Restart the kubelet on every node so it re-syncs its pods with the restored state
sudo systemctl restart kubelet
for n in $W1 $W2; do ssh -t $n sudo systemctl restart kubelet; done
# 9) Verify
kubectl get nodes
kubectl -n ledger get cm accounts -o jsonpath='{.data}{"\n"}'
kubectl -n ledger get pods
kubectl get crd backups.demo.io
note "5-F1: ledger restored (RTO = time since 'restore started')"
```
✅ Expected:
- Step 2 ends without output; step 3 prints e.g. `name=master peer=https://10.0.0.10:2380`.
- Step 4 logs `restored snapshot`; step 5 shows one `path: /var/lib/etcd-restored` line.
- `API server ready` after ~30–90 s; all nodes `Ready`.
- `{"alice":"100","bob":"250"}`; 2 `ledger-api` pods Running.
- `crd "backups.demo.io" not found`. **This is expected:** the restore rewound the *whole cluster* to the snapshot time, and the CRD was created after it.

```bash
# 10) Bring everything created after the snapshot back from Git, and check for damage
kubectl apply -f platform/backup-crd.yaml
apply_shop >/dev/null && diff_shop; echo "drift: $?"
kubectl get pods -A --field-selector=status.phase!=Running,status.phase!=Succeeded
errs 600s                        # did USERS notice the control-plane outage?
```
✅ Expected: `drift: 0`; no (or only briefly restarting) problem pods; error ratio ≈ 0 for the last 10 minutes. Users never noticed, because running pods and Services work without the API server.
💡 If an operator (Calico, Kyverno, cert-manager, Argo) misbehaves after the restore, restart it: `kubectl -n <ns> rollout restart deploy`. The Prometheus port-forward also died with the API server. Restart it if you need `pq`.

**If the restore itself fails:** go back to the original data. It was never modified.

```bash
sudo mv /etc/kubernetes/manifests/etcd.yaml /etc/kubernetes/manifests-off/
until [ -z "$($CRI ps --name '^etcd$' -q)" ]; do sleep 3; done
sudo sed -i 's#path: /var/lib/etcd-restored$#path: /var/lib/etcd#' /etc/kubernetes/manifests-off/etcd.yaml
sudo mv /etc/kubernetes/manifests-off/etcd.yaml /etc/kubernetes/manifests/
```

**5-F2: roll back the Helm release (it also undoes the manual scale to 0):**

```bash
helm history metrics-server -n kube-system | tail -3
helm rollback metrics-server -n kube-system --wait --timeout 120s       # no revision = the previous one
kubectl -n kube-system get deploy metrics-server
sleep 60; kubectl top nodes; kubectl -n shop get hpa backend
note "5-F2: metrics-server rolled back"
```
✅ Expected: `Rollback was a success!`; deployment `1/1`; node CPU/memory numbers; HPA shows `cpu: 2%/70%` again. Helm 3 compares the old manifest, the new one **and the live object**, so it also undoes the manual scale to 0. If it still shows `0/0`, run `kubectl -n kube-system scale deploy metrics-server --replicas=1`.

### Production best practices
- **Back up etcd automatically** (e.g. every hour with a systemd timer on the control plane), **encrypt** the backups, store them **off-site**, and **test a restore every quarter** with a measured RTO. Back up `/etc/kubernetes/pki` too.
- **Use a 3-node control plane** (stacked or external etcd) in production: losing one master is then a non-event. Restoring a multi-member etcd means restoring *every* member from the same snapshot.
- **An etcd restore is the last resort:** it rewinds the whole cluster. For "someone deleted a namespace", the better tools are **GitOps** (re-apply) plus **Velero** (namespace-level backup and restore, including volumes). Also protect important namespaces from deletion, e.g. with a Kyverno policy.
- **Upgrade regularly** (Kubernetes supports roughly the 3 newest minor versions): control plane first, one minor version at a time, then workers one by one with drains. Watch for **deprecated APIs** and **certificate expiry**, and alert on both.
- **Finalizers:** find out why the owning controller didn't remove one before you remove it by hand.
- **Field ownership:** decide one owner per field (Git, HPA, or operator). Use `--force-conflicts` only when Git is meant to win.
- **Helm:** use `--atomic` (`--rollback-on-failure` in Helm 4) or `--wait` with automated rollback; preview with the `helm diff` plugin; never "fix" a release with `kubectl` edits: they create drift.

**Debrief:** *Why didn't users notice while the API server was down? What would you lose with a restore if the snapshot were 6 hours old (RPO)? Which tool would have restored only the `ledger` namespace?*

---

## Task 6: Game Day (Chaos, Incident Response and Readiness Review)

| ⏱️ Time limit | 📈 Difficulty |
|---|---|
| **20 minutes** | ★★★★★ |

### In plain words
You test everything you built. First, a **controlled chaos experiment** checks one claim ("we survive losing pods"). Then a teammate (or a script) **secretly breaks 2–3 things at once**, and you handle it like a real incident: roles, triage, mitigation, timeline. You finish with a **blameless postmortem**, a **production-readiness scorecard** and a quick **cost review**.

### Scenario
Friday, 16:00. Before the shop goes live for the holiday season, leadership wants proof that the team can detect, diagnose and fix production problems under pressure. The facilitator will inject hidden faults. Customers will "report" problems. Your on-call team has **10 minutes** to restore service.

### Learning objectives
- Run a **chaos experiment** properly: hypothesis, steady state, blast radius, abort condition.
- Run an incident with **roles** (Incident Commander, Ops, Comms), **severity levels** and a timeline.
- Triage **outside-in** (user → ingress → Service → pods → nodes → cluster add-ons) and **mitigate before root-causing**.
- Use **Git reconciliation** as the fastest broad fix for drift.
- Write a **blameless postmortem**, score a **Production Readiness Review**, and find wasted resources with **FinOps** queries.

### Prerequisites
- Tasks 1–5 complete; `diff_shop` returns 0 and `errs 60s` ≈ 0.
- Prometheus port-forward running again (the etcd restore in Task 5 stopped it):
  ```bash
  kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 >/dev/null 2>&1 & PF_PID=$!
  ```
- Ideally a second person as facilitator. Alone? Run the break script without reading it.

### Key concepts

| Concept | In simple words |
|---|---|
| **Chaos experiment** | A planned, small, reversible failure that tests a specific claim. Not random breakage. |
| **Steady state** | The "normal" number you watch (here: `errs` error ratio ≈ 0). |
| **Blast radius** | How much can be hurt. Start small (one pod), grow only with confidence. |
| **Mitigate vs fix** | Mitigate = stop customer pain now (rollback, scale, revert). Fix = remove the root cause later. |
| **MTTD / MTTR** | Mean time to **detect** (page → correct diagnosis) / to **recover** (page → users OK). |
| **Blameless postmortem** | A write-up that asks "how did the *system* allow this?", not "who did it?". |
| **PRR** | Production Readiness Review: a checklist with evidence, ending in a launch / no-launch decision. |

### Implementation steps

#### Step 6.1: Chaos experiment: "we survive losing backend pods" (4 min)

> **Hypothesis:** if one backend pod is killed every 30 seconds, the error ratio stays below 1%, because 2 other replicas are Ready and the ingress retries failed requests.
> **Steady state:** `errs 60s` ≈ 0. **Blast radius:** one pod at a time, backend only. **Abort:** error ratio > 2% → press Ctrl-C.

```bash
mkdir -p $LAB/gameday && cd $LAB
errs 60s                                                          # record the steady state first
for i in 1 2 3 4 5 6; do
  VICTIM=$(kubectl -n shop get pod -l app.kubernetes.io/name=backend -o name | shuf -n1)
  kubectl -n shop delete $VICTIM --grace-period=0 --force >/dev/null 2>&1   # hard kill: no preStop, no PDB
  sleep 30; echo "t+$((i*30))s killed=${VICTIM#pod/} $(errs 30s)"
done | tee -a notes.md
kubectl -n shop get pods -l app.kubernetes.io/name=backend
```
✅ Expected: six lines, each with an `error_ratio` close to `0.0000` (maybe a few errors); afterwards 3 backend pods Running (young `AGE`). Write in your notes: **hypothesis confirmed or refuted, and why?**
💡 A force delete skips the PodDisruptionBudget and the graceful shutdown, like a crashed node would. Retries in ingress-nginx (`proxy_next_upstream`) hide most of the impact. Applications without such retries would show more errors.

⭐ **Optional, a real node failure (bare metal only):** `ssh -t $W1 sudo systemctl stop kubelet`. Watch `kubectl get nodes -w`: `NotReady` after ~40 s. Pods on it are only replaced after **5 minutes** (the default `tolerationSeconds: 300`). Restore with `ssh -t $W1 sudo systemctl start kubelet`. Discuss: is 5 minutes right for your app?

#### Step 6.2: Set up the incident team and the triage tool (3 min)

| Role | Does | Must NOT |
|---|---|---|
| **Incident Commander (IC)** | Decides severity, priorities, keeps the timeline | Type commands |
| **Ops** | Diagnoses and fixes; says each command out loud before running it | Change two things at once |
| **Comms** | Status update every 3 minutes (real life: 15–30) | Guess the root cause publicly |

Alone? Play all three roles, but still write the timeline.

| Severity | Meaning for the shop |
|---|---|
| **SEV1** | Shop down, or more than 5% of requests failing |
| **SEV2** | Degraded: one feature down, errors raised, or unable to deploy fixes during an incident |
| **SEV3** | No customer impact yet, but safety is reduced (cannot scale, cannot deploy) |

Status template: *"[SEV-x] [time] Impact: … / What we think: … / Doing now: … / Next update: …"*

🎯 Add a **triage** command that checks every layer in 5 seconds. Save it in `lab-env.sh` so it survives new terminals:

```bash
cat >> $LAB/lab-env.sh <<'EOF'

# triage → one-screen health check of every layer, from the user inwards
triage() {
  echo "== 1. Users (loadgen)";   errs 60s
  echo "== 2. Edge (HTTPS)";      for p in / /api/healthz /checkout; do
      printf '%-12s %s\n' "$p" "$(curl -s -o /dev/null -w '%{http_code}' --max-time 3 --cacert $LAB/ca.crt \
        --resolve shop.local:$HTTPS_PORT:$NODE_IP https://shop.local:$HTTPS_PORT$p)"; done
  echo "== 3. Shop workloads";    kubectl -n shop get deploy,sts,rollout 2>/dev/null
  echo "== 4. Service endpoints"; kubectl -n shop get endpointslices -o custom-columns='SLICE:.metadata.name,ADDRESSES:.endpoints[*].addresses[0]' --no-headers
  echo "== 5. Pods not healthy";  kubectl get pods -A --no-headers | grep -vE 'Running|Completed' | head -10
  echo "== 6. NetworkPolicies";   kubectl -n shop get netpol --no-headers | awk '{print $1}' | xargs
  echo "== 7. CoreDNS";           kubectl -n kube-system get deploy coredns --no-headers
  echo "== 8. Node taints";       kubectl get nodes -o custom-columns='NODE:.metadata.name,TAINTS:.spec.taints[*].key' --no-headers
  echo "== 9. CI can deploy?";    kubectl auth can-i patch deployments -n shop --as=system:serviceaccount:shop:ci-deployer
  echo "== 10. Recent warnings";  kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp 2>/dev/null | tail -8
}
EOF
source $LAB/lab-env.sh
triage | tee gameday/baseline.txt          # the "known good" picture: "what changed?" is the fastest question
```
✅ Expected: `error_ratio≈0`; three `200`s; all workloads fully ready; addresses in every slice; no unhealthy pods; 5 policy names; `coredns 2/2`; only the master shows a taint (`node-role.kubernetes.io/control-plane`); `yes`; few or no warnings.

### Failure-injection exercise: the game day (10 min)

**Facilitator:** create and run the break script. **Responders:** don't read it. Wait for the page.

<details><summary>🔒 Facilitator only: <code>gameday-break.sh</code> (click to open)</summary>

```bash
cat > $LAB/gameday/gameday-break.sh <<'EOF'
#!/usr/bin/env bash
# Injects 2 random faults (3 with "hard"), 10–30 s apart, and hides which ones in .gameday-key
set -uo pipefail
N=2; [ "${1:-}" = "hard" ] && N=3
f1() { kubectl -n shop patch svc backend --type=merge -p '{"spec":{"selector":{"app.kubernetes.io/name":"backend-v2"}}}'; }
f2() { kubectl -n kube-system scale deploy coredns --replicas=0; kubectl -n shop rollout restart deploy/backend; }
f3() { kubectl taint nodes -l topology.kubernetes.io/zone gameday=freeze:NoSchedule --overwrite; kubectl -n shop rollout restart deploy/frontend; }
f4() { kubectl -n shop delete networkpolicy allow-from-ingress-controller; }
f5() { kubectl -n shop patch deploy backend --type=json -p '[{"op":"replace","path":"/spec/template/spec/containers/0/resources/limits/memory","value":"8Mi"}]'; }
f6() { kubectl -n shop patch role ci-deployer --type=json -p '[{"op":"remove","path":"/rules/0"}]'; }
picks=$(printf '%s\n' f1 f2 f3 f4 f5 f6 | shuf -n "$N")
echo "$picks" | base64 > "$(dirname "$0")/.gameday-key"
for f in $picks; do "$f" >/dev/null 2>&1; sleep $((RANDOM % 20 + 10)); done
echo "Game day started $(date +%T). Page the on-call: 'Customers report problems with the shop.'"
EOF
chmod +x $LAB/gameday/gameday-break.sh
$LAB/gameday/gameday-break.sh          # or: ... hard
```

| Fault | What it breaks | What customers / responders see |
|---|---|---|
| F1 | backend Service selector → `backend-v2` (no such pods) | `/api` → **503** (Service has no endpoints) |
| F2 | CoreDNS scaled to 0 + backend restart | New backend pod stuck `Init` (`bad address 'postgres'`); **loadgen shows 100% errors (000) while real users are fine**: loadgen needs DNS, users don't |
| F3 | Both workers tainted + frontend restart | New frontend pod `Pending`; rollout stuck; autoscaling impossible |
| F4 | NetworkPolicy ingress → pods deleted | **All** paths time out (504 / 000): SEV1 |
| F5 | Backend memory limit 8Mi | New pods `OOMKilled` / `CrashLoopBackOff`; old pods still serve |
| F6 | CI Role loses its deploy rule | CI gets `403 Forbidden`: no fix can ship through the pipeline |
</details>

**Responder protocol:**
1. When paged: `note "PAGED"`. The **IC declares a severity** within 2 minutes.
2. Run `triage`, then compare: `triage | diff gameday/baseline.txt - | head -40`. Lines with `>` are new and show what changed.
3. Work **outside-in**: users → edge → endpoints → pods → nodes → add-ons. Read **Events** and **logs** before changing anything.
4. **Mitigate first.** Prefer returning to the known-good state (Git) over clever hand fixes.
5. Comms posts a status update every 3 minutes (`note "STATUS: ..."`).
6. For each fault write: *symptom → evidence → mitigation → time*.

### Rollback / recovery procedure

<details><summary>Answer key (open after mitigating, or when the 10 minutes are over)</summary>

| Fault | Key evidence | Targeted fix |
|---|---|---|
| F1 | triage 4: `backend` slice has no addresses; `kubectl -n shop get svc backend -o jsonpath='{.spec.selector}'` ≠ pod labels | re-apply Git |
| F2 | `coredns 0/0`; init log `bad address`; edge checks `200` but loadgen `000` | `kubectl -n kube-system scale deploy coredns --replicas=2` |
| F3 | `FailedScheduling ... untolerated taint {gameday: freeze}`; triage 8 shows `gameday` | `kubectl taint nodes -l topology.kubernetes.io/zone gameday-` |
| F4 | ingress logs `upstream timed out`; triage 6 has only 4 policies | re-apply Git |
| F5 | `kubectl -n shop describe pod <new>` → `Last State: Terminated, Reason: OOMKilled` | `kubectl -n shop rollout undo deploy/backend`, then re-apply Git |
| F6 | triage 9: `no` | re-apply Git |

Check your guesses with `base64 -d $LAB/gameday/.gameday-key`.
</details>

**The "big red button": put everything back to the known-good state.** This is what Argo CD or Flux "self-heal" would do automatically.

```bash
kubectl -n kube-system scale deploy coredns --replicas=2                       # add-on, not part of the shop's Git
kubectl taint nodes -l topology.kubernetes.io/zone gameday- 2>/dev/null || true
apply_shop --force-conflicts >/dev/null                                        # Git wins over every hand patch (F1, F4, F5, F6)
kubectl -n shop rollout status deploy/backend && kubectl -n shop rollout status deploy/frontend
diff_shop; echo "drift: $?"
triage | diff gameday/baseline.txt - | head -20                               # only timing/age lines should differ
note "RESOLVED"
```
✅ Expected: rollouts succeed; `drift: 0`; the triage diff shows no structural differences; `errs 60s` back to ≈ 0.

#### Step 6.3: Postmortem, readiness review and cost check (5 min, after the incident)

**Blameless postmortem.** Copy this into `notes.md` and fill it in from your timeline:

```markdown
## Postmortem: Shop game day <date>          Severity: SEV-?
**Summary:** (2 sentences: what customers experienced, and for how long)
**Impact:** peak error ratio __%, duration __ min, error budget used __% (budget = 43 min per 30 days)
**Detection:** how did we find out (alert / loadgen / "customer")? MTTD = __ min. Did an alert fire?
**Timeline:** hh:mm paged → hh:mm SEV declared → hh:mm mitigated → hh:mm resolved. MTTR = __ min
**Root causes:** (describe the system weakness, never a person)
**Went well / went badly / where we got lucky:**
**Action items:**
| Action | Type | Owner | Due |
| Turn on Argo CD self-heal for the shop | mitigate | platform | next sprint |
| Probe the shop from OUTSIDE the cluster (no dependency on cluster DNS) | detect | SRE | next sprint |
| Kyverno rule: Service selectors and Roles may only change through CI | prevent | security | +2 sprints |
```

**Production Readiness Review.** Score each line 0 or 1, but only with **evidence from today**:

| Area | Criterion | Evidence | Score |
|---|---|---|:-:|
| Reliability | ≥ 3 replicas, spread over nodes and zones, PDBs, graceful shutdown | Task 2 drain and restart test | ☐ |
| Scalability | HPA tested; requests based on real usage | Task 2 HPA events + FinOps below | ☐ |
| Delivery | Everything in Git, diff before apply, canary with analysis, rollback tested | Tasks 1 and 4 | ☐ |
| Security | PSA restricted, default-deny network, least-privilege CI, no plaintext secrets, admission policies | Task 3 | ☐ |
| Observability | SLO defined, burn-rate alerts with runbooks, metrics and logs | Task 4 | ☐ |
| Data | Automated backups **and a tested restore**; etcd restore with measured RTO | Tasks 1 and 5 | ☐ |
| Operations | Upgrade runbook, incident process practiced | Tasks 5 and 6 | ☐ |
| Cost | cost-center labels, CPU efficiency ≥ 50% | query below | ☐ |
| Known gaps | Single Postgres pod on a local disk, single control-plane node, ingress-nginx retired, loadgen depends on cluster DNS | — | list them |

**Decision:** launch / launch with conditions / no launch. Write it down with your reasons.

**FinOps: are we paying for capacity we don't use?**

```bash
kubectl top pods -n shop --containers
# CPU efficiency per container = used ÷ requested (1.0 = perfect, 0.05 = 95% wasted)
pq 'sum by (container) (rate(container_cpu_usage_seconds_total{namespace="shop",container!="",container!="POD"}[10m]))
    / sum by (container) (kube_pod_container_resource_requests{namespace="shop",resource="cpu"})'
# Memory: working set ÷ request
pq 'sum by (container) (container_memory_working_set_bytes{namespace="shop",container!="",container!="POD"})
    / sum by (container) (kube_pod_container_resource_requests{namespace="shop",resource="memory"})'
# Idle cores: requested but unused (reserved on the nodes, so nobody else can use them)
pq 'sum(kube_pod_container_resource_requests{namespace="shop",resource="cpu"}) - sum(rate(container_cpu_usage_seconds_total{namespace="shop",container!=""}[10m]))'
kill $PF_PID
```
✅ Expected: per-container ratios. Most will be far below 1 (e.g. `backend 0.03`), which means over-provisioned. Postgres memory may be close to or above 1 (under-provisioned).
🎯 Propose new requests for one over-provisioned and one under-provisioned container: *new request ≈ p95 usage + 20–30% headroom*. Remember: lowering the backend's CPU request also changes when the HPA scales (it scales on % *of the request*).

### Validation criteria

| # | Check | Pass when |
|---|---|---|
| V6.1 | Chaos experiment | Hypothesis, steady state, abort rule and result written in `notes.md` |
| V6.2 | Faults found | Every injected fault identified (check with `base64 -d $LAB/gameday/.gameday-key`) and mitigated within 10 min |
| V6.3 | Full recovery | `diff_shop; echo $?` → `0`; `errs 120s` ≈ 0; triage matches the baseline |
| V6.4 | Metrics | MTTD and MTTR written per fault |
| V6.5 | Postmortem | Blameless; ≥ 3 action items (prevent / detect / mitigate), each with an owner |
| V6.6 | PRR | Scorecard filled in with evidence and a launch decision |

### Production best practices
- **Chaos is a science experiment, not vandalism:** hypothesis, steady-state metric, smallest blast radius, abort switch. Start in staging, and move to production only with automatic aborts tied to the SLO. Tools: Chaos Mesh, LitmusChaos.
- **Mitigate first, root-cause later.** Rollback, revert, scale out. When the cause is drift, **reconciling to Git is the fastest broad fix**, and GitOps self-heal does it in seconds.
- **Monitor from outside the failure domain:** external probes and a "watchdog" alert that fires when monitoring itself is broken. Fault F2 showed how an in-cluster checker can lie.
- **Every manual change during an incident** goes in the timeline and is reconciled into Git afterwards.
- **Blameless postmortems** with owners and due dates, reviewed weekly. Track repeat incidents.
- **PRR is a gate, not paperwork:** re-run it for every new service and every big change. When the error budget is exhausted, freeze risky launches.
- **FinOps is continuous:** right-size from real usage (VPA recommendations), scale idle workloads to zero (KEDA), enforce cost labels with policy, and use OpenCost for cost per team.

**Debrief:** *Which fault had the largest blast radius, and which control from Tasks 1–5 limited the others? What would have been different with GitOps self-heal turned on?*

---

## 7. Scoring Rubric

Score each task out of **15 points**:

| Part | Points |
|---|:-:|
| Implementation steps completed | 5 |
| All validation criteria pass | 4 |
| Failure diagnosed **within the time limit**, using evidence (events, logs, metrics) | 3 |
| Recovery done **and verified** (Git and cluster match, users OK) | 3 |

- **Penalty:** −1 for every `--force`, `--force-conflicts` or manual change that is **not** written in `notes.md` and reconciled into Git.
- **Bonus (max +10):** each ⭐ optional item completed and explained (+2).

| Total (max 100) | Level | Matching capstone in Kube.md (Appendix B) |
|:-:|---|---|
| **90–100** | 🟣 Production-ready platform engineer | Level 5: "SRE-grade service" |
| **75–89** | 🔴 Strong operator | Level 4: "Hardened multi-tenant platform" |
| **60–74** | 🟠 Solid practitioner | Level 3: "Shop as a chart" |
| **< 60** | 🟡 Keep practicing | Level 2: "Guestbook with memory". Redo the tasks where you lost the most points. |

---

## 8. Cleanup

⚠️ This is a **real cluster**. Read before you delete.

```bash
cd $LAB
# 1) Application namespaces (deleting them also deletes their PVCs, so the local-path data on the workers is removed)
kubectl delete namespace shop loadgen ledger batch --ignore-not-found
kubectl get pv                                   # wait until the shop volumes are gone
# 2) Cluster-wide lab objects
kubectl delete -f platform/kyverno-shop-guardrails.yaml -f platform/priorityclasses.yaml \
  -f platform/backup-crd.yaml -f platform/issuers.yaml -f platform/shop-slo-rules.yaml --ignore-not-found
# 3) Remove the game-day taint, if anything is left, and the zone labels
kubectl taint nodes --all gameday- 2>/dev/null || true
kubectl label node $W1 $W2 topology.kubernetes.io/zone-
# 4) Add-ons: keep the ones you want, uninstall the rest
helm list -A
helm uninstall keda -n keda; helm uninstall kyverno -n kyverno; helm uninstall argo-rollouts -n argo-rollouts
helm uninstall sealed-secrets -n kube-system; helm uninstall cert-manager -n cert-manager
helm uninstall ingress-nginx -n ingress-nginx; helm uninstall monitoring -n monitoring
# helm uninstall metrics-server -n kube-system      # many clusters keep this one
kubectl delete namespace keda kyverno argo-rollouts cert-manager ingress-nginx monitoring --ignore-not-found
# 5) Helm leaves some CRDs behind on purpose (so data isn't lost). List them and delete what you no longer need:
kubectl get crd | grep -E 'cert-manager|kyverno|argoproj|monitoring.coreos|bitnami|keda'
# 6) Storage provisioner (only after all PVs are gone)
kubectl delete -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.31/deploy/local-path-storage.yaml
# 7) etcd backups contain every Secret: delete them
sudo rm -rf /var/backups/etcd; ssh $W2 'rm -f ~/lab-snap.db'
# 8) Shell helpers
sed -i '/k8s-lab\/lab-env.sh/d' ~/.bashrc
```

⚠️ **If you did the etcd restore (Task 5)**, etcd now runs from `/var/lib/etcd-restored`. **Do not delete that folder.** The old `/var/lib/etcd` is outdated and can be removed later, once you are sure (`sudo grep etcd-restored /etc/kubernetes/manifests/etcd.yaml` confirms which one is in use).

---

## 9. Troubleshooting Quick Reference

| Symptom | First command | Usual cause → fix |
|---|---|---|
| Pod `Pending` | `kubectl describe pod <p>` (Events) | Not enough CPU/memory, taint, affinity or spread rule, PVC not bound → read the `FailedScheduling` message word by word |
| `ImagePullBackOff` | `kubectl describe pod <p>` | Wrong tag or name, private registry without `imagePullSecrets`, no internet on the node |
| `CrashLoopBackOff` | `kubectl logs <p> --previous` | App error or bad config/flag. `OOMKilled` in `describe` → memory limit too low |
| `Init:0/1` forever | `kubectl logs <p> -c <init-container>` | Dependency not reachable: DNS (`bad address`), NetworkPolicy, the other service down |
| `503` from the ingress | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` | No Ready pods behind the Service, or wrong selector |
| `504` / timeout from the ingress | `kubectl -n ingress-nginx logs deploy/ingress-nginx-controller --tail=20` | NetworkPolicy blocks the ingress → pod path, or the app hangs |
| Forbidden on create | read the full error message | PSA (`violates PodSecurity`), Kyverno (`denied the request`), quota (`exceeded quota`), RBAC (`cannot ... resource`) |
| HPA shows `<unknown>` | `kubectl get apiservice v1beta1.metrics.k8s.io` | metrics-server down, or the pod has no CPU request |
| `kubectl` hangs / refused | `sudo crictl ps \| grep -E 'etcd\|apiserver'` (on the master) | API server or etcd down; check `/etc/kubernetes/manifests` and `sudo journalctl -u kubelet` |
| Node `NotReady` | `ssh <node> sudo systemctl status kubelet containerd` | kubelet/containerd stopped, disk full, expired certificates, Calico pod broken on that node |
| Drain hangs | `kubectl get pdb -A` | A PDB with `ALLOWED DISRUPTIONS 0` |
| Object stuck `Terminating` | `kubectl get <obj> -o jsonpath='{.metadata.finalizers}'` | Finalizer whose controller is gone or failing; fix the controller first |
| `Apply failed with N conflicts` | `kubectl get <obj> --show-managed-fields -o yaml` | Another manager owns the field: decide who wins (`--force-conflicts` or remove the field from Git) |

---

## 10. Mini Glossary

| Term | Meaning |
|---|---|
| **Control plane / master** | API server, etcd, scheduler and controller-manager: the "brain" of the cluster |
| **kubelet** | The agent on every node that starts and watches pods |
| **Calico** | The network plugin (CNI): gives pods IPs and enforces NetworkPolicies |
| **Kustomize base / overlay** | Base = shared YAML; overlay = per-environment changes on top of it |
| **Server-side apply** | The API server merges your YAML and records which tool owns each field |
| **StatefulSet** | A controller for pods that need a stable name and their own disk (databases) |
| **PVC / PV / StorageClass** | A request for disk / the actual disk / the recipe for creating disks |
| **Readiness / liveness / startup probe** | "Send me traffic?" / "Restart me?" / "Am I still starting?" |
| **HPA** | Horizontal Pod Autoscaler: changes the replica count based on metrics |
| **PDB** | PodDisruptionBudget: the minimum number of copies that must stay up during a drain |
| **PSA** | Pod Security Admission: built-in check of a pod's security settings |
| **NetworkPolicy** | A firewall rule for pods |
| **RBAC** | Role-based access control: who may do what |
| **Kyverno** | Policy engine that accepts or rejects objects at admission time |
| **Sealed Secret** | An encrypted Secret that is safe to keep in Git |
| **SLI / SLO / error budget** | Measurement / target / the failure you are allowed |
| **Canary** | Release to a small share of traffic first, measure, then continue or abort |
| **etcd snapshot** | A point-in-time backup of all cluster objects |
| **CRD / CEL** | A custom object type / a small expression language for validation rules |
| **Finalizer** | A "don't delete yet" marker that a controller must remove |
| **RTO / RPO** | Time to recover / data lost (time since the last backup) |
| **MTTD / MTTR** | Mean time to detect / to recover |

---

## 11. Version Notes

- Written for **Kubernetes 1.33 or newer** on **kubeadm** with **containerd** and **Calico**. Older versions lack some features used here: native sidecar containers, `preStop: sleep`, `nodeTaintsPolicy`, `unhealthyPodEvictionPolicy`.
- **Kyverno ≥ 1.13** is needed for the per-rule `failureAction` and `PolicyException` `kyverno.io/v2`. Older versions use `spec.validationFailureAction` and `v2beta1`.
- **etcd:** use `etcdutl` for `snapshot status` and `snapshot restore`; `etcdctl snapshot restore` was removed in etcd 3.6. Always install the tools in the same version as your etcd image (Section 3.5 does this).
- **local-path-provisioner v0.0.31:** check the project's releases page and use the newest tag. Install and uninstall with the same URL.
- **ingress-nginx** is retired upstream. It still works for this lab, but new production edge work should use **Gateway API** (e.g. Envoy Gateway, NGINX Gateway Fabric, Cilium, Istio).
- **Helm:** the lab installs Helm 3. In Helm 4, `--atomic` was renamed `--rollback-on-failure`.
- **ARM servers:** replace `amd64` with `arm64` in every download URL.
- **Lab-only shortcuts** (never in production): metrics-server `--kubelet-insecure-tls`, a self-signed CA, the Grafana password on the command line, a single Postgres pod on a node-local disk, one control-plane node.
- Exact output text (event messages, column names, manager names such as `kubectl-scale`) can differ slightly between versions. Look for the meaning, not the exact words.