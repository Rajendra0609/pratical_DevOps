# ☸️ Kubernetes Mastery — The Advanced Hands-On Task Book

> **34 deep, real-world tasks — exactly one per topic (Topics 6–18 and 24–44).**
> Every task makes you **build it → break it → prove it → explain it** — the four things interviewers and production incidents actually test.

---

## 👋 A Note From Your Tutor

You already have the theory from your guide. This book turns that theory into **muscle memory and engineering judgment**.

My five rules for you:

1. **Write every manifest yourself.** Scaffold with `kubectl explain <kind>.spec --recursive` and `kubectl create ... --dry-run=client -o yaml`. Open the hints only after a real attempt (15+ minutes stuck).
2. **Predict before you run.** Before every important command, write one line: *"I expect X because Y."* Being wrong is where the learning happens.
3. **Break it on purpose.** Every task has a failure drill. Engineers are hired for how they *fix* things, not how they install them.
4. **Prove it with evidence.** "It works" is not done. A command output that satisfies the acceptance criteria is done.
5. **Explain it in 60 seconds.** Answer the interview drill **out loud** before opening the answer key. If you can't explain it simply, repeat the experiment.

> 📓 Keep a `k8s-journal/` folder with one file per task: predictions, surprises, errors, final evidence. This becomes your **interview story bank** ("Tell me about a time you debugged…").

---

## 📋 How Every Task Is Structured

| Section | What it gives you |
|---|---|
| 🎯 **Scenario** | The real-world situation that makes this skill matter. |
| 🧠 **You will master** | The concepts this task forces you to understand deeply. |
| 🛠️ **Mission** | Requirements to build — not copy-paste YAML. |
| 💥 **Break it** | Faults you inject deliberately and diagnose. |
| ✅ **Prove it** | Acceptance criteria + validation commands. |
| 🎤 **Interview drill** | Questions to answer out loud. The answer key is collapsed. |
| 💡 **Hints** | Collapsed. Open only when stuck. |
| 🚀 **Stretch** | Senior-level extension if you want more depth. |

**Levels:** 🟡 Intermediate · 🟠 Advanced · 🔴 Expert  **⏱️** = realistic time including debugging.

---

## 🧪 Lab Setup (do this once)

### Option A — `kind` multi-node cluster (recommended for almost every task)

**Needs:** Docker (Docker Desktop + WSL2 on Windows, or Docker on a Linux VM), 8 GB+ free RAM (16 GB ideal), and the CLIs `kubectl`, `kind`, `helm`, `jq`, `openssl`. Run all commands from a Linux shell (WSL2 or VM).

```yaml
# kind-lab.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: lab
networking:
  disableDefaultCNI: true        # we install Calico so NetworkPolicy is really enforced
  podSubnet: 192.168.0.0/16
nodes:
- role: control-plane
  extraPortMappings:             # lets the ingress controller receive traffic on localhost:80/443
  - containerPort: 80
    hostPort: 80
  - containerPort: 443
    hostPort: 443
- role: worker
- role: worker
- role: worker
```

```bash
kind create cluster --config kind-lab.yaml
# Calico CNI (check the Calico docs for the newest v3.x release and use that version)
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml
kubectl -n kube-system rollout status ds/calico-node --timeout=5m
kubectl label node lab-control-plane ingress-ready=true   # used by the kind ingress controller in Task 09
kubectl get nodes -o wide                                  # expect 4 nodes, all Ready
```

Node names: `lab-control-plane`, `lab-worker`, `lab-worker2`, `lab-worker3`. A "node shell" is `docker exec -it lab-worker bash`.

### Option B — kubeadm on VMs (1 control plane + 2–3 workers)

Needed for **Task 31** (a real version upgrade) and the most realistic node-level work. Use a CNI that enforces NetworkPolicy (Calico or Cilium). Wherever a task says `docker exec -it <node> bash`, just `ssh` to that VM.

### Conventions used in this book

- **One namespace per task:** `kubectl create ns t06 && kubectl config set-context --current --namespace=t06`. Cleanup is `kubectl delete ns t06` (plus any cluster-scoped objects the task names).
- **Target version:** Kubernetes **v1.33+**. Where a feature needs a newer version, the task says so — check yours with `kubectl version`.
- **Standard images:** `busybox:1.36`, `nginx:1.27-alpine`, `curlimages/curl:8.8.0`, `ghcr.io/stefanprodan/podinfo:6.7.0` (a demo app with `/healthz`, `/readyz`, `/version`, `/delay/{s}`, `/status/{code}`, `/metrics`), `registry.k8s.io/e2e-test-images/agnhost:2.40` (a test server with `/hostname`, `/clientip`).

### 🔁 Reusable tool: the traffic probe

Many tasks ask you to prove **zero failed requests** during a disruption. Save this file as `probe.yaml`, set `TARGET`, then apply it in the task namespace:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probe
  labels: {app: probe}
spec:
  containers:
  - name: probe
    image: curlimages/curl:8.8.0
    env:
    - name: TARGET
      value: "http://web/"            # change per task
    command: ["/bin/sh", "-c"]
    args:
    - |
      while true; do
        out=$(curl -s -o /dev/null -w '%{http_code} %{time_total}' --max-time 2 "$TARGET")
        echo "$(date +%H:%M:%S) $out"
        sleep 0.2
      done
```

```bash
kubectl logs probe | awk '$2 != "200"' | wc -l     # number of failed requests (000 = connection failure)
kubectl logs probe | awk '$2 != "200"'             # when and what failed
```

### Add-ons you will install along the way (install only when a task needs them)

| Add-on | First used | Where to get it |
|---|---|---|
| ingress-nginx (lab only — see the Task 09 note) | 09 | `deploy/static/provider/kind/deploy.yaml` in the `kubernetes/ingress-nginx` repo |
| Gateway API + Envoy Gateway | 09 | Envoy Gateway quickstart (Helm OCI chart `oci://docker.io/envoyproxy/gateway-helm`) |
| metrics-server | 13 | Helm repo `https://kubernetes-sigs.github.io/metrics-server/` (on kind add `--kubelet-insecure-tls`) |
| Vertical Pod Autoscaler | 13 | `kubernetes/autoscaler` repo → `vertical-pod-autoscaler/hack/vpa-up.sh` |
| kube-prometheus-stack, Loki, Grafana Alloy or Fluent Bit | 36 | Helm repos `prometheus-community`, `grafana-community` (Loki's chart moved here in 2026), `grafana` (Alloy), `fluent` |
| Argo CD, Argo Rollouts | 35, 39 | Official install manifests + the `kubectl-argo-rollouts` plugin |
| Kyverno; Trivy, Syft, Cosign CLIs | 42 | Helm repo `https://kyverno.github.io/kyverno/`; CLI release binaries |
| Velero + S3-compatible store (SeaweedFS) | 40 | `velero` CLI + `velero-plugin-for-aws`; the `chrislusf/seaweedfs` image |
| Chaos Mesh | 43 | Helm repo `https://charts.chaos-mesh.org` |
| k6 (load testing) | 41 | Container image `grafana/k6` — nothing to install |

---

## 🗺️ Task Map & Progress Tracker

| # | Topic | Task | Level | ⏱️ | Done |
|---|---|---|---|---|---|
| 06 | Pods | Pod Forensics & the Graceful-Shutdown Challenge | 🟠 | 120m | ☐ |
| 07 | ReplicaSets & Deployments | Zero-Downtime Releases Under Fire | 🟠 | 90m | ☐ |
| 08 | Services | Trace a Packet Through Every Service Type | 🟠 | 100m | ☐ |
| 09 | Ingress | Edge Routing Today, Gateway API Tomorrow | 🔴 | 150m | ☐ |
| 10 | ConfigMaps & Secrets | Config That Changes Safely, Secrets That Stay Secret | 🟠 | 120m | ☐ |
| 11 | Storage | Data That Survives Everything | 🟠 | 100m | ☐ |
| 12 | Namespaces, Labels, Selectors & Annotations | Metadata Strategy for a 50-Team Platform | 🟡 | 75m | ☐ |
| 13 | Autoscaling | Survive the Flash Sale | 🔴 | 120m | ☐ |
| 14 | Probes | The Probe That Took Down Production | 🟠 | 90m | ☐ |
| 15 | Requests, Limits & QoS | Who Gets Killed First? | 🟠 | 90m | ☐ |
| 16 | StatefulSets, DaemonSets, Jobs & CronJobs | Build the Data & Batch Tier | 🔴 | 150m | ☐ |
| 17 | RBAC & Security | Least Privilege for Humans and Robots | 🔴 | 120m | ☐ |
| 18 | Monitoring & Logging | Debug Without SSH | 🟠 | 90m | ☐ |
| 24 | Pod Scheduling | Placement Design for a Payments Platform | 🔴 | 100m | ☐ |
| 25 | Init & Multi-Container Patterns | Sidecars Done Right | 🟠 | 90m | ☐ |
| 26 | Network Policies | Zero-Trust Namespace | 🔴 | 120m | ☐ |
| 27 | Pod Security | Harden a Workload to `restricted` | 🟠 | 90m | ☐ |
| 28 | Service Accounts & Workload Identity | Tokens, Audiences & Identity Without Passwords | 🔴 | 100m | ☐ |
| 29 | ResourceQuota, LimitRange & Multi-Tenancy | Tenant Onboarding Kit | 🟠 | 90m | ☐ |
| 30 | PDBs & Node Maintenance | Patch Tuesday Without an Outage | 🟠 | 90m | ☐ |
| 31 | Cluster Administration | Upgrade, Renew, Back Up, Restore | 🔴 | 180m | ☐ |
| 32 | Cluster Networking & CoreDNS | Follow the Packet, Fix the DNS | 🔴 | 120m | ☐ |
| 33 | CRDs & Operators | Build Your Own Operator | 🔴 | 180m | ☐ |
| 34 | Kustomize | One Base, Three Environments, Zero Copy-Paste | 🟠 | 90m | ☐ |
| 35 | GitOps, CI/CD & Deployment Strategies | Git Is the Only Way to Prod | 🔴 | 180m | ☐ |
| 36 | Observability Stack | Metrics, Logs & Alerts That Tell a Story | 🔴 | 180m | ☐ |
| 37 | Microservices Troubleshooting | The Broken Boutique Challenge | 🔴 | 150m | ☐ |
| 38 | SRE Fundamentals | SLOs & Error Budgets for Checkout | 🔴 | 120m | ☐ |
| 39 | Progressive Delivery | Canary With an Automatic Brain | 🔴 | 150m | ☐ |
| 40 | HA, Multi-Cluster & DR | Lose a Control Plane, Restore a Region | 🔴 | 180m | ☐ |
| 41 | Capacity, Performance & FinOps | Find the Knee, Cut the Bill | 🔴 | 150m | ☐ |
| 42 | Supply Chain & Policy-as-Code | Only Trusted Code Runs Here | 🔴 | 180m | ☐ |
| 43 | Chaos Engineering | Hypothesis-Driven Game Day | 🔴 | 150m | ☐ |
| 44 | Incident Management | Run the Incident, Write the Postmortem | 🔴 | 150m | ☐ |

---

# Part I — Core Workloads, Networking & Configuration

---

## Task 06 — Pods: Pod Forensics & the Graceful-Shutdown Challenge

**Level:** 🟠 Advanced · **⏱️** 120 min · **Namespace:** `t06`

### 🎯 Scenario
NovaCart's checkout pods drop in-flight requests whenever they're deleted. Some pods take *exactly* 30 seconds to die. Last week the on-call engineer couldn't debug a crashing distroless container because "there's no shell". You're going to become the team's **pod-internals expert**.

### 🧠 You will master
The termination sequence (preStop → SIGTERM → grace period → SIGKILL) · PID 1 signal semantics · exit-code forensics (`state` vs `lastState`) · CrashLoopBackOff timing · ephemeral debug containers · `kubectl debug --copy-to` · static and mirror pods · pod phases and conditions · `restartPolicy` · `imagePullPolicy` and `ImagePullBackOff` · `port-forward` and `kubectl cp`.

### 🛠️ Mission

**Part A — Graceful shutdown**
1. Create pod `graceful` (`busybox:1.36`). Its PID 1 is a shell script that prints `started`, **traps SIGTERM** (prints `SIGTERM received - draining`, sleeps 15s, prints `bye`, exits 0), and otherwise loops forever. Add a `preStop` hook that writes `preStop running` **into the container log** and sleeps 5s. Use `terminationGracePeriodSeconds: 30`.
2. Terminal 1: `kubectl logs -f graceful`. Terminal 2: `time kubectl delete pod graceful`. **Predict** the message order and total time first.
3. Repeat with `terminationGracePeriodSeconds: 12`. Which messages disappear, and why?

**Part B — The 30-second zombie**

4. Run `kubectl run sleeper --image=busybox:1.36 -- sleep 3600`, then `time kubectl delete pod sleeper`. Nothing is draining, so why does it take about 30 seconds?
5. Fix it **without changing the image or the command** (one pod-level field changes which process is PID 1). Prove that deletion is now almost instant.

**Part C — Exit-code forensics**

6. Create pods that each end in a different way, then record `reason` and `exitCode` for each one:
   - (a) The app exits with code 1.
   - (b) `sh -c "notarealcmd"`.
   - (c) An **OOMKill**: use `polinux/stress` to allocate 250M under a 100Mi limit.
   - (d) A **liveness-probe kill**: run `sleep 3600` with an always-failing exec probe and `terminationGracePeriodSeconds: 5`.
   - (e) The entrypoint binary doesn't exist: `command: ["/not-here"]`.

**Part D — Debugging the undebuggable**

7. Run a distroless container, for example `cgr.dev/chainguard/nginx:latest` (fallback: `registry.k8s.io/pause:3.9`). Show that `kubectl exec ... -- sh` fails. Then attach an **ephemeral container** that shares the target's process namespace. List its processes and browse its filesystem through `/proc/<pid>/root`.
8. Make pod `crasher` crash-loop: its command is `cat /config/app.conf`, and that file doesn't exist. Get a shell in a **copy** of the pod that uses a different command. Also time the CrashLoopBackOff delays between restarts.

**Part E — Static pods**

9. On `lab-worker`, find the kubelet's `staticPodPath` and drop a pod manifest `static-web` there. Find its **mirror pod** in the API, try `kubectl delete` on it, and explain what happens. Remove it properly.

**Part F — Phases, conditions and restart policy**

10. Predict, then check, the `status.phase` and `restartCount` of three pods that run `sh -c "exit 1"`: one with `restartPolicy: Never`, one with `OnFailure` and one with `Always`. Record both values for each pod after two minutes.
11. Run one pod that exits with code 0 under `restartPolicy: Never`. Confirm that its phase is `Succeeded`, then explain why its `Ready` condition is `False` even though nothing is wrong with it.
12. Read `status.conditions` (`PodScheduled`, `Initialized`, `ContainersReady`, `Ready`) on a Running pod, and write one sentence per condition. Then explain how a `Pending` pod differs from one whose STATUS column says `ContainerCreating`.
13. Use an image tag that doesn't exist (`busybox:no-such-tag`). Capture the container's waiting reason as it moves from `ErrImagePull` to `ImagePullBackOff`, and explain the back-off. Then look up the default `imagePullPolicy` for a `:latest` tag and for a pinned tag. Finally, create a `docker-registry` Secret (as in Task 10), reference it from the pod with `imagePullSecrets`, and explain why that field sits at the pod level rather than inside each container.
14. Get data in and out without `exec`: reach a running pod from this task with `kubectl port-forward`, and copy a file out of it with `kubectl cp`. Name one case where each tool is the right one.

### 💥 Break it
- Run `kubectl delete pod graceful --grace-period=0 --force` and read the warning carefully. Write down why force-deleting a **StatefulSet** pod can corrupt data. Hint: the kubelet may still be running the old container while a replacement with the same identity starts elsewhere.

### ✅ Prove it
- [ ] A timing table for grace 30 vs 12: total deletion time and which log lines appeared.
- [ ] `sleeper` deletion time before the fix (~30s) and after the fix (<3s).
- [ ] An exit-code table with 5 rows (pod, reason, exitCode, how you'd recognise it in production).
- [ ] `ps` output from an ephemeral container showing the distroless app's process.
- [ ] Proof that the mirror pod comes back after `kubectl delete` and disappears only after you remove the file.
- [ ] A restart-policy table (Never / OnFailure / Always): phase, restartCount, and whether the pod was replaced or restarted in place.
- [ ] The `Succeeded` pod with its `Ready=False` condition, and your explanation.
- [ ] The `ErrImagePull` → `ImagePullBackOff` transition, with timestamps.

```bash
kubectl get pod <p> -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\n  state: "}{.state}{"\n  last:  "}{.lastState}{"\n"}{end}'
kubectl get events --field-selector involvedObject.name=<p> --sort-by=.lastTimestamp
kubectl get pod <p> -o jsonpath='{.status.conditions}' | jq
```

### 🎤 Interview drill
1. Walk me through, in order, what happens when you run `kubectl delete pod`.
2. A pod always takes 30s to terminate. Why, and how do you fix it?
3. Is exit code 137 always an OOM? How do you tell?
4. How do you debug a running distroless container? And a crash-looping one?
5. What is a static pod, and how does kubeadm use it?
6. Why does a Job need `restartPolicy: Never` or `OnFailure`, and why can't it use `Always`?

<details><summary><b>Answer key</b></summary>

1. The API server sets `deletionTimestamp` plus the grace period, and the pod shows `Terminating`. **Two things then happen in parallel:**
   - EndpointSlices mark the pod as terminating/not-ready, so Services stop routing to it. This is **asynchronous** because kube-proxy and ingress controllers need time to catch up.
   - The kubelet runs `preStop`, then sends **SIGTERM** to PID 1 of each container. The grace countdown **includes** the preStop time. When it expires the kubelet sends **SIGKILL**; there is a one-time 2s extension if preStop is still running.

   The race between endpoint removal and SIGTERM is why apps drop requests. The fix is a short `preStop` sleep plus an app that drains in-flight requests on SIGTERM.
2. PID 1 in a PID namespace gets no default signal actions. If it installed no SIGTERM handler, SIGTERM is ignored, so the kubelet waits out the full grace period and then SIGKILLs it. Fixes:
   - Handle signals in the app.
   - Use `exec` in entrypoint scripts so the app itself becomes PID 1.
   - Run under an init such as `tini` or `dumb-init`.
   - Set `shareProcessNamespace: true`, which makes the pause container PID 1.
3. No. 137 = 128 + 9 (SIGKILL). An OOM shows `reason: OOMKilled`. A SIGKILL after an expired grace period (liveness failure, deletion) shows `reason: Error` with 137, plus probe or kill events. 143 = SIGTERM. 127 = command not found. Always read `lastState.terminated.reason` together with the events.
4. **Running distroless container:** `kubectl debug -it <pod> --image=busybox:1.36 --target=<container>` adds an ephemeral container in the target's process namespace. You can see its processes and its filesystem at `/proc/<pid>/root`.

   **Crash loop:** `kubectl logs --previous`, or `kubectl debug <pod> -it --copy-to=<new> --container=<c> -- sh` to get a copy with an overridden command.
5. The kubelet runs a static pod directly from a file in `staticPodPath` (kubeadm uses `/etc/kubernetes/manifests`). The kubelet also creates a read-only **mirror pod** in the API. Deleting the mirror pod does nothing lasting because the kubelet recreates it. kubeadm runs the API server, controller-manager, scheduler and etcd as static pods.

6. Jobs reject `Always` in validation. A container that exits successfully would be restarted forever, so the Job could never complete. `Never` leaves each failed attempt as its own Pod that you can inspect. `OnFailure` restarts the container inside the same Pod.
</details>

<details><summary><b>💡 Hints</b></summary>

- Trap script (loop on `sleep 1`, not one long sleep, because a shell only runs traps *between* foreground commands):
  ```sh
  trap 'echo "SIGTERM received - draining"; sleep 15; echo bye; exit 0' TERM
  echo started
  while true; do sleep 1; done
  ```
- preStop that shows up in the logs: `command: ["/bin/sh","-c","echo 'preStop running' > /proc/1/fd/1; sleep 5"]`
- Part B fix: `spec.shareProcessNamespace: true`.
- OOM pod (as in the official docs): `image: polinux/stress`, `command: ["stress"]`, `args: ["--vm","1","--vm-bytes","250M","--vm-hang","1"]`.
- Ephemeral container: `kubectl debug -it <pod> --image=busybox:1.36 --target=<container-name> -- sh` → `ps`, `ls /proc/1/root/`.
- Static pod path: `docker exec -it lab-worker grep staticPodPath /var/lib/kubelet/config.yaml`.
</details>

### 🚀 Stretch
Measure the **endpoint-removal race**:
1. Run the traffic probe against a 2-replica Deployment.
2. Delete one pod 10 times **without** a preStop sleep and count the failed requests.
3. Repeat **with** `preStop` sleeping 5s and compare.

---

## Task 07 — ReplicaSets & Deployments: Zero-Downtime Releases Under Fire

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespace:** `t07`

### 🎯 Scenario
NovaCart's `catalog` API runs 6 replicas. Every release causes a small 5xx spike. Last month a typo in an image tag sat "deploying" for an hour before anyone noticed. Your job: **make releases boring**.

### 🧠 You will master
ReplicaSet ownership and adoption · `pod-template-hash` · rolling-update math (`maxSurge`/`maxUnavailable` rounding) · `minReadySeconds` · `progressDeadlineSeconds` · revision history and change-cause · pause/resume · what `rollout undo` really does · the `Recreate` strategy and when it's right · `rollout restart`, `set image` and `scale` · `rollout undo --to-revision` · zero-downtime patterns.

### 🛠️ Mission
1. **Adoption warm-up:**
   - Create 2 bare pods labelled `app=adopt-me`. Then create a ReplicaSet with `replicas: 3` and selector `app=adopt-me`. **Predict** how many pods it creates, then check the `ownerReferences` of the bare pods.
   - Relabel one adopted pod to `app=quarantine`. What does the ReplicaSet do, and what happens to that pod's owner?
2. Deploy `catalog` (podinfo **6.6.0**, 6 replicas, port 9898) with a Service. Use this strategy:
   - `maxSurge: 1`
   - `maxUnavailable: 0`
   - `minReadySeconds: 10`
   - `progressDeadlineSeconds: 90`
   - `revisionHistoryLimit: 5`
   - A readiness probe on `/readyz`

   Record every release reason in the `kubernetes.io/change-cause` annotation.
3. Start the traffic probe (`TARGET=http://catalog:9898/`) and upgrade to **6.7.0**. Before you start, predict the maximum total pods, the minimum available pods and the approximate duration.
4. If you saw failures, explain the root cause and fix it (readiness, `preStop` sleep, grace period). Repeat until you get **0 failed requests across 3 consecutive rollouts**. Toggle between 6.6.0 and 6.7.0.
5. Batch three changes into **one** rollout: `kubectl rollout pause`, then change the image, an env var and the resources, then `resume`. Prove that only one new revision was created.
6. **Orphan and adopt:**
   - Run `kubectl delete deploy catalog --cascade=orphan` and confirm traffic keeps flowing.
   - Re-apply the same Deployment manifest. Prove that **no pod restarted**.
7. Write `safe-deploy.sh`. It must apply the manifest, wait with `kubectl rollout status --timeout`, run `rollout undo` automatically on failure, and exit non-zero.

8. **Other ways to change a Deployment:**
   - Run `kubectl set image` for a one-off image change. Then run `kubectl rollout restart deploy/catalog` with **no** image change. Predict whether it creates a new revision, then confirm with `rollout history`. Why does it?
   - Run `kubectl scale deploy catalog --replicas=8`, then back to 6. Explain why a HorizontalPodAutoscaler would later undo a manual scale.
   - Run `kubectl diff -f` on your manifest before every `apply` in this task, and read the diff line by line.
9. **Recreate:** switch `catalog` to `strategy: {type: Recreate}` for one release. Run the traffic probe and count the failed requests and the time window they cover. Switch back to `RollingUpdate`, and write one sentence on when Recreate is the right choice (for example, a single-writer app that can't run two versions at once).
10. **Roll back to a chosen revision:** pick a revision from `rollout history` that is not the previous one, then run `kubectl rollout undo deploy/catalog --to-revision=<n>` and check the image. Look at `rollout history` again. Which revision number did the restored template receive, and why?

### 💥 Break it
- Deploy a non-existent tag (`6.7.0-oops`).
  - Are users affected? (Check the probe.)
  - Watch `rollout status` fail after the deadline and read the `Progressing` condition.
  - Does Kubernetes roll back by itself? Run your script.
- Change the strategy to `maxUnavailable: 50%` and `maxSurge: 0`, then deploy the bad tag again. What happens to your capacity?

### ✅ Prove it
- [ ] Adoption: 3 pods total, only 1 created by the ReplicaSet. The relabelled pod is released (its ownerReference is removed) and replaced.
- [ ] Three consecutive rollouts with **0** non-200 lines in the probe log.
- [ ] `rollout history` shows meaningful change-causes. Pause/resume produced exactly one revision.
- [ ] The bad rollout shows `ProgressDeadlineExceeded`, users were unaffected, and service was restored by undo.
- [ ] Orphan/adopt: pod names and creation timestamps are unchanged.
- [ ] `rollout restart` produced a new revision with no image change (proof: `rollout history`).
- [ ] The Recreate experiment: failed-request count and the time window, compared with the RollingUpdate result.
- [ ] `rollout undo --to-revision` restored the chosen image, with the revision numbers before and after.

```bash
kubectl get rs -l app=catalog -o wide
kubectl get deploy catalog -o jsonpath='{range .status.conditions[*]}{.type}={.status} ({.reason}){"\n"}{end}'
kubectl rollout history deploy/catalog
kubectl get pods -l app=catalog -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].name,CREATED:.metadata.creationTimestamp
```

### 🎤 Interview drill
1. 10 replicas, `maxSurge: 25%`, `maxUnavailable: 25%`: what are the maximum total pods and the minimum available pods?
2. A rollout is stuck. List the possible causes and how you'd pinpoint which one it is.
3. Does Kubernetes roll back automatically on failure?
4. What does `kubectl rollout undo` actually do to the revision numbers?
5. How do you achieve *true* zero-downtime deployments?
6. When would you choose `Recreate` over `RollingUpdate`, and what does it cost?

<details><summary><b>Answer key</b></summary>

1. `maxSurge` rounds **up** (2.5 → 3), so there can be up to 13 pods. `maxUnavailable` rounds **down** (2.5 → 2), so at least 8 must be available.
2. The new pods never become Ready. Typical reasons: image pull errors, crash loops, failing readiness, Pending (not enough resources or no node fits the affinity rules), quota (the ReplicaSet gets `FailedCreate`), or admission webhooks or Pod Security rejecting the pods.

   Investigate in this order: `rollout status` → `describe deploy` (conditions) → `describe rs` (events) → the new pods' events and logs. PDBs do **not** block rollouts, because rollouts don't use the eviction API.
3. No. `ProgressDeadlineExceeded` only sets a condition. Your pipeline (or Argo Rollouts/Flagger) has to act on it.
4. It copies the previous ReplicaSet's pod template back into the Deployment. That template becomes the **newest** revision number, and its old number disappears from history.
5. You need all of these together:
   - Readiness probes that gate traffic.
   - `maxUnavailable: 0` with surge capacity.
   - `minReadySeconds`.
   - A `preStop` sleep that covers endpoint propagation.
   - SIGTERM handling that drains in-flight requests.
   - A grace period ≥ preStop + drain time.
   - PDBs for voluntary disruptions.
   - Backward-compatible database/schema changes.

6. Choose `Recreate` when two versions must never run at the same time: a single-writer app, a schema change that can't be made backward compatible, or a lock on a shared resource. The cost is downtime, because every old pod stops before any new pod starts.
</details>

<details><summary><b>💡 Hints</b></summary>

- `kubectl annotate deploy catalog kubernetes.io/change-cause="upgrade to 6.7.0" --overwrite` (`--record` is deprecated).
- Native sleep hook (no shell needed, available since v1.30): `lifecycle: {preStop: {sleep: {seconds: 10}}}`.
- Core of `safe-deploy.sh`:
  ```bash
  set -euo pipefail
  kubectl apply -f catalog.yaml
  if ! kubectl rollout status deploy/catalog --timeout=120s; then
    echo "Rollout failed - rolling back"; kubectl rollout undo deploy/catalog
    kubectl rollout status deploy/catalog --timeout=120s; exit 1
  fi
  ```
</details>

### 🚀 Stretch
Simulate a release that **passes readiness but crashes 20 seconds later**. Use `nginx:1.27-alpine` with the command `sh -c "nginx; sleep 20; exit 1"` and a readiness probe on `/`. Tune `minReadySeconds` so that only **one** pod is ever affected. Explain why `minReadySeconds` is the cheapest canary you have.

---

## Task 08 — Services: Trace a Packet Through Every Service Type

**Level:** 🟠 Advanced · **⏱️** 100 min · **Namespace:** `t08`

### 🎯 Scenario
Developers keep asking three questions: *"Why can't I ping my Service?"*, *"Why do we lose the client IP?"* and *"How do pods reach the legacy database VM by name?"* You will answer each one **with proof from the node's own packet rules**.

### 🧠 You will master
Virtual IPs and kube-proxy DNAT · EndpointSlices · headless Services · selector-less Services with manual EndpointSlices · the four Service types (ClusterIP, NodePort, LoadBalancer, ExternalName) · `internalTrafficPolicy` and `externalTrafficPolicy` · SRV records for named ports · `sessionAffinity` · diagnosing **"refused" vs "timeout"**.

### 🛠️ Mission

**Step 0 — The four Service types.** Before you build anything, fill in this table from `kubectl explain service.spec.type` and the docs. Then check each row against what you see in steps 1–11.

| Type | Gets a cluster IP? | Opens a port on every node? | Gets an external IP? | What it really is |
|---|---|---|---|---|
| ClusterIP | | | | |
| NodePort | | | | |
| LoadBalancer | | | | |
| ExternalName | | | | |

1. Deploy `echo`: 3 replicas of agnhost (`args: ["netexec","--http-port=8080"]`, container port named `http`). Add a ClusterIP Service on port 80 → `targetPort: http`.
2. From a client pod, `curl echo/hostname` 10 times and observe the load balancing. Then `ping` the ClusterIP and explain the result.
3. On `lab-worker`, trace the DNAT:
   - Find the `KUBE-SVC-…` chain for `t08/echo` and its `KUBE-SEP-…` endpoint chains.
   - Explain the `probability` values (0.333 → 0.5 → 1.0). Why do they produce an even split?
4. Create the headless Service `echo-headless` (`clusterIP: None`). Compare `nslookup echo` with `nslookup echo-headless`.
5. **Legacy DB integration:**
   - Start a server **outside** Kubernetes: `docker run -d --name legacy-db --network kind nginx:1.27-alpine` (on VMs, use another VM's IP).
   - Create a **selector-less** Service `legacy-db` plus a **manual EndpointSlice** that points to that IP.
   - `curl legacy-db` from a pod must work.
6. In a second namespace `t08-alias`, create an **ExternalName** Service `catalog` that points to `echo.t08.svc.cluster.local`. Curl it, and explain what happens at the DNS level. Also explain why ExternalName pointing at an external HTTPS site often breaks (Host header and TLS SNI).
7. Create the NodePort Service `echo-np` and scale `echo` to **1 replica**. From a container **outside** the cluster (`docker run --rm --network kind curlimages/curl:8.8.0 …`), call `/clientip` on **every** node IP. Do this with `externalTrafficPolicy: Cluster` and again with `Local`. Which nodes answer, and which client IP does the app see?
8. Set `sessionAffinity: ClientIP` and prove stickiness: run 20 calls to `/hostname` from one client.

9. **LoadBalancer, the fourth type:**
   - Create `echo-lb` as `type: LoadBalancer` on port 80 → `http` (for example with `kubectl expose deploy echo --type=LoadBalancer --name=echo-lb --port=80 --target-port=http`). Watch it with `kubectl get svc echo-lb -w`. Record what `EXTERNAL-IP` shows on a bare kind cluster, and explain why Kubernetes can create the Service but can't fill in the address itself.
   - Install **MetalLB** in layer-2 mode (see Hints). Give it a pool of free addresses inside the `kind` Docker network, wait for an `EXTERNAL-IP`, then call it from a container on the `kind` network, as in step 7.
   - A LoadBalancer also gets a NodePort by default. Show it with `kubectl get svc echo-lb`, then set `allocateLoadBalancerNodePorts: false` and explain what changes and when you'd do that.
   - Compare a LoadBalancer Service with an Ingress for HTTP routing. Which one would you use for 40 HTTP services, and why? (You'll test the Ingress side in Task 09.)
10. **Internal traffic policy:** pin `echo` to `lab-worker` with `nodeName` so you know where its pods run. Set `internalTrafficPolicy: Local` on the Service. From clients pinned to `lab-worker` and to `lab-worker2`, call `/hostname`. Record the result and the exact error (refused or timeout) for each client, and explain which kube-proxy rule produced it.
11. **Named ports and SRV records:** make sure the Service port is named `http`, then query `_http._tcp.echo.t08.svc.cluster.local` with `nslookup -type=SRV`. Repeat for `echo-headless`. Explain what a client gets from an SRV record that it doesn't get from an A record, and which kind of client uses it.

### 💥 Break it — "refused vs timeout"
Inject each fault separately and record the **exact** curl error and how long it takes:
1. A typo in the Service selector.
2. A wrong `targetPort` (8081).
3. A readiness probe that always fails.
4. A deny-all ingress NetworkPolicy.

Build your own **symptom → cause** table from the results.

### ✅ Prove it
- [ ] An annotated copy of the real iptables chains from your node.
- [ ] `nslookup` output showing 1 virtual IP vs 3 pod IPs.
- [ ] `curl legacy-db` returns the nginx page, using an EndpointSlice you wrote.
- [ ] An `externalTrafficPolicy` table: policy × node-with-pod / node-without-pod → result + client IP seen.
- [ ] The refused-vs-timeout table with 4 rows.
- [ ] The completed four-type table, checked against your results.
- [ ] `echo-lb` before and after MetalLB (`<pending>` vs an address), and a successful call from the `kind` network.
- [ ] The `internalTrafficPolicy: Local` results: outcome, exact error and timing for each client.
- [ ] `nslookup -type=SRV` output for the named port.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=echo -o wide
kubectl apply -f https://k8s.io/examples/admin/dns/dnsutils.yaml     # DNS toolbox pod (namespace: default)
kubectl exec -it dnsutils -- nslookup echo-headless.t08.svc.cluster.local
docker exec lab-worker iptables-save -t nat | grep 't08/echo'
docker inspect -f '{{.NetworkSettings.Networks.kind.IPAddress}}' legacy-db
```

### 🎤 Interview drill
1. How does a ClusterIP actually work, and why can't you ping it?
2. `externalTrafficPolicy: Local` vs `Cluster`: what are the trade-offs?
3. When would you choose a headless Service?
4. Why is gRPC traffic unevenly balanced behind a ClusterIP, and how do you fix it?
5. How do pods reach an external database by a stable in-cluster name?
6. What does a LoadBalancer Service need from the cluster that a NodePort Service doesn't?

<details><summary><b>Answer key</b></summary>

1. The ClusterIP is **virtual**: in iptables/nftables mode no network interface owns it. kube-proxy watches Services and EndpointSlices and programs DNAT rules on every node. Each **new connection** goes to one endpoint chosen at random (probabilities 1/n, 1/(n-1), … give an even split).

   Only the Service's ports and protocols match those rules, so ICMP gets no answer. Nuance: in IPVS mode the IP is bound to the `kube-ipvs0` interface, so ping can actually answer.
2. **Cluster:** any node accepts the traffic and forwards it, possibly to another node. Spread is even, but SNAT hides the client IP and adds a hop.

   **Local:** only nodes with a ready local endpoint accept traffic. Load balancers health-check `healthCheckNodePort` to skip the others. You keep the client IP and avoid the extra hop, but load can be uneven if pods are unevenly spread.
3. Use a headless Service when you need:
   - Stable per-pod DNS names (StatefulSets).
   - Client-side load balancing (gRPC).
   - Peer discovery for clustered systems (Kafka, Cassandra, etcd).
   - To keep kube-proxy out of the data path.
4. HTTP/2 multiplexes many requests over one long-lived TCP connection. kube-proxy balances **connections**, not requests, so one pod can receive everything. Fixes:
   - A headless Service plus client-side `round_robin`.
   - An L7 proxy or service mesh.
   - Server-side `MaxConnectionAge` so clients reconnect regularly.
5. Two options:
   - **Selector-less Service + EndpointSlice:** you keep a ClusterIP and can remap ports.
   - **ExternalName:** a pure DNS CNAME with no port mapping. HTTP Host and TLS SNI still carry the alias name, which can break virtual hosting and certificates.

   (The legacy `Endpoints` API is deprecated since v1.33; use EndpointSlice.)

6. A LoadBalancer Service is a NodePort Service with an external load balancer in front of its node ports. Kubernetes doesn't create that load balancer or its address itself. A cloud controller does it on managed clusters, and MetalLB does it on bare metal and kind. Without one of them, `EXTERNAL-IP` stays `<pending>`.

**Refused vs timeout:**
- **Refused** means something actively rejected the connection. Either kube-proxy has a REJECT rule because there are no ready endpoints, or the packet reached a pod port where nothing listens.
- **Timeout** means a silent drop: a NetworkPolicy, a firewall, broken routing, or an overloaded backend.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
apiVersion: v1
kind: Service
metadata: {name: legacy-db}
spec:
  ports: [{name: http, port: 80, protocol: TCP}]     # no selector!
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: legacy-db-1
  labels: {kubernetes.io/service-name: legacy-db}    # this label links it to the Service
addressType: IPv4
ports: [{name: http, port: 80, protocol: TCP}]       # name must match the Service port name
endpoints:
- addresses: ["172.18.0.10"]                          # your legacy-db container IP
```
- agnhost netexec endpoints used here: `/hostname` and `/clientip`.
- Get node IPs with `kubectl get nodes -o wide`.

**LoadBalancer on kind (MetalLB, layer 2):**
```bash
docker network inspect kind -f '{{(index .IPAM.Config 0).Subnet}}'   # e.g. 172.18.0.0/16: pick addresses from the top of this range
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.8/config/manifests/metallb-native.yaml
kubectl -n metallb-system rollout status deploy/controller --timeout=3m
```
```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata: {name: lab-pool, namespace: metallb-system}
spec:
  addresses: [172.18.255.200-172.18.255.250]   # inside the kind subnet, outside Docker's own container addresses
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata: {name: lab-l2, namespace: metallb-system}
spec:
  ipAddressPools: [lab-pool]
```
- Check the MetalLB releases page for the newest v0.14.x manifest before you install.
</details>

### 🚀 Stretch
Create a second kind cluster with `networking.kubeProxyMode: nftables` (needs a recent kind release). Compare its rules (`nft list ruleset`) with iptables mode. Explain why nftables mode scales better for clusters with thousands of Services.

---

## Task 09 — Ingress: Edge Routing Today, Gateway API Tomorrow

**Level:** 🔴 Expert · **⏱️** 150 min · **Namespace:** `t09`

### 🎯 Scenario
NovaCart exposes two hosts:
- `shop.novacart.local` → the frontend.
- `api.novacart.local` → API v1, with v2 served under `/v2`.

Security wants HTTPS everywhere. The platform team has also just learned that the community **ingress-nginx controller has been retired**: best-effort maintenance ended in March 2026 and it gets no further fixes. You must run edge routing **today** and deliver a working **migration to Gateway API**.

> ⚠️ Using ingress-nginx in a throwaway lab to learn the Ingress API is fine. For production in 2026+, choose a maintained controller or a Gateway API implementation. The **Ingress API itself** is still GA, but it's frozen: new features land only in Gateway API.

### 🧠 You will master
IngressClass · host and path routing (`Prefix`/`Exact`/`ImplementationSpecific`) · rewrites · TLS termination with SANs · HTTP→HTTPS redirect · canary by weight and by header · edge timeouts · **404/502/503/504 root-cause mapping** · Gateway API (GatewayClass/Gateway/HTTPRoute, filters, weights, ReferenceGrant) · migration planning.

### 🛠️ Mission

**Part A — Ingress**
1. Install ingress-nginx for kind. Prove that the controller runs on the `ingress-ready` node and that `curl http://localhost/` returns **404 from the default backend**.
2. Deploy 3 backends using podinfo: `frontend`, `api-v1` and `api-v2`. Set `PODINFO_UI_MESSAGE` to each name so responses identify themselves (`curl … | jq -r .message`).
3. Create Ingress routing:
   - `shop.novacart.local/` → `frontend`.
   - `api.novacart.local/v2/*` → `api-v2`, **with the `/v2` prefix stripped** (so `/v2/version` arrives as `/version`).
   - `api.novacart.local/` → `api-v1`.
4. **TLS:** create one self-signed certificate whose SANs cover both hosts, store it as a `kubernetes.io/tls` Secret, enable TLS and force the HTTP→HTTPS redirect.
5. **Canary:** send ~20% of `api.novacart.local/` traffic to `api-v2`, and send **100%** of it there when the header `X-Canary: always` is present.
6. **Timeouts:** `curl` the path `/delay/70` through the Ingress and record the status code. Fix it for this one Ingress only.

**Part B — Gateway API migration**

7. Install the Gateway API CRDs and **Envoy Gateway** (or another conformant implementation).
8. Create a `GatewayClass`, then a `Gateway` with an HTTP listener and an HTTPS listener. The HTTPS listener uses your TLS Secret.
9. Re-create everything from Part A with `HTTPRoute`s: hosts, the prefix rewrite (`URLRewrite` filter), the 80/20 **weighted backendRefs**, and the `X-Canary` header match.
10. Run **`ingress2gateway`** (kubernetes-sigs) on your Ingress objects and diff the result against your hand-written routes. What didn't translate, and why? (Think about annotations.)
11. Write a **one-page migration plan** covering:
    - An annotation inventory.
    - A feature mapping (annotation → Gateway API feature or implementation policy).
    - A parallel-run and DNS cutover strategy.
    - A rollback plan.

**Part C — Edge hardening and certificates**

12. **Default IngressClass:** mark the ingress-nginx class as the cluster default (`ingressclass.kubernetes.io/is-default-class: "true"`). Create an Ingress **without** `ingressClassName` and prove it's picked up. Then explain why two default IngressClasses cause trouble.
13. **Redirects and headers at the Gateway:** replace the Gateway's HTTP→HTTPS behaviour with an `HTTPRoute` that uses a `RequestRedirect` filter (`scheme: https`, `statusCode: 301`). Add a `Strict-Transport-Security` header to HTTPS responses: use the ingress-nginx HSTS annotations on the Ingress, and a response header filter on the Gateway. Compare the two approaches.
14. **Certificates the production way:** replace your self-signed Secret with cert-manager (the `cert-manager.io/cluster-issuer` annotation on the Ingress), or write down how you'd do it. What breaks if the Ingress and its TLS Secret live in different namespaces? How does Gateway API's `ReferenceGrant` handle that case?
15. **Route kinds:** Gateway API also defines `GRPCRoute`, `TLSRoute` and `TCPRoute`. Check which of them your implementation supports, say which of your services would need a `GRPCRoute`, and describe what you would have to configure on an Ingress to route the same gRPC traffic.

### 💥 Break it
- Set a wrong `ingressClassName`. What happens to the ADDRESS column and the controller logs?
- Put the TLS Secret in a **different namespace** from the Ingress. Which certificate does the browser receive?
- Produce each of these errors and **explain each**:
  - **503:** scale `api-v1` to 0.
  - **502:** point the Service `targetPort` at a port where nothing listens.
  - **504:** `/delay/70`.
  - **404:** an unknown host.
- **Gateway API:** attach an HTTPRoute from another namespace to a listener whose `allowedRoutes` is `Same`. Read the route's `status.parents[].conditions`.

### ✅ Prove it
- [ ] `curl -k --resolve shop.novacart.local:443:127.0.0.1 https://shop.novacart.local/` returns the frontend over TLS, and HTTP gets a 308 redirect.
- [ ] Out of 100 API calls, about 20% hit v2. With `X-Canary: always`, 100% hit v2.
- [ ] `/v2/version` reaches api-v2 as `/version`.
- [ ] An edge status-code cheat sheet (404/502/503/504 → cause → first command to run).
- [ ] The same behaviours work through Gateway API, and the HTTPRoute status shows `Accepted=True` and `ResolvedRefs=True`.
- [ ] The migration plan is written.
- [ ] An Ingress without `ingressClassName` routed by the default class.
- [ ] `curl -sI` output showing the 301 redirect and the HSTS header.

```bash
for i in $(seq 1 100); do
  curl -sk --resolve api.novacart.local:443:127.0.0.1 https://api.novacart.local/ | jq -r .message
done | sort | uniq -c
kubectl -n ingress-nginx logs deploy/ingress-nginx-controller --tail=50
kubectl get httproute -o yaml | yq '.items[].status'      # or: kubectl describe httproute
```

### 🎤 Interview drill
1. Compare a LoadBalancer Service, an Ingress and Gateway API. When do you use each?
2. How does TLS termination work at the edge, and where does the certificate live?
3. What does each of 502, 503 and 504 at the ingress tell you?
4. ingress-nginx is retired. Walk me through your migration plan.
5. Why was Gateway API created?

<details><summary><b>Answer key</b></summary>

1. **LoadBalancer Service:** L4, one external IP per Service. Simple, but costly at scale.

   **Ingress:** L7 HTTP routing for many Services behind one entry point. Advanced features depend on controller-specific annotations, which are not portable.

   **Gateway API:** the successor to Ingress. It is role-oriented, portable and expressive: weights, header matching, rewrites, and TCP/UDP/gRPC/TLS routes.
2. The controller terminates TLS using a `kubernetes.io/tls` Secret in the **same namespace as the Ingress**, choosing the certificate by SNI. If the Secret is missing or mismatched, the controller serves its fallback/fake certificate.

   With Gateway API, the certificate is referenced from the Gateway listener. Cross-namespace references need a `ReferenceGrant`.
3. - **503:** no ready endpoints behind the Service.
   - **502:** the proxy reached a pod IP, but the connection was refused or reset, or the upstream sent an invalid response (wrong targetPort, app crash).
   - **504:** the upstream didn't respond within the proxy timeout (slow app or a dependency).
   - **404:** no rule matched the host/path, so the default backend answered.
4. 1. Inventory every Ingress and its annotations.
   2. Pick an implementation and map each feature (rewrites, auth, rate-limits, canary) to Gateway API core features or implementation policies.
   3. Convert with `ingress2gateway`, then review the output by hand.
   4. Deploy the Gateway in parallel with its own IP, test it with `--resolve`/synthetic checks, and shift DNS gradually (low TTL).
   5. Keep the old path as the rollback until the new one is proven.
   6. Add CI policy so no new Ingress objects are created.
5. To fix Ingress's limits: annotation sprawl, no role separation (infra provider vs cluster operator vs app developer), HTTP-only, and poor portability. Gateway API adds:
   - GatewayClass/Gateway/Route separation of roles.
   - Typed features.
   - Safe cross-namespace attachment.
   - A conformance test suite.
</details>

<details><summary><b>💡 Hints</b></summary>

- Install the controller for kind:
  `kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml`
  `kubectl wait -n ingress-nginx --for=condition=ready pod -l app.kubernetes.io/component=controller --timeout=180s`
- Prefix strip with ingress-nginx:
  ```yaml
  metadata:
    annotations:
      nginx.ingress.kubernetes.io/use-regex: "true"
      nginx.ingress.kubernetes.io/rewrite-target: /$2
  spec:
    rules:
    - host: api.novacart.local
      http:
        paths:
        - path: /v2(/|$)(.*)
          pathType: ImplementationSpecific
          backend: {service: {name: api-v2, port: {number: 9898}}}
  ```
- Canary = a **second** Ingress with the same host/path plus `nginx.ingress.kubernetes.io/canary: "true"`, `canary-weight: "20"`, `canary-by-header: "X-Canary"`.
- Timeout fix: `nginx.ingress.kubernetes.io/proxy-read-timeout: "120"`.
- Certificate: `openssl req -x509 -nodes -newkey rsa:2048 -days 30 -keyout tls.key -out tls.crt -subj "/CN=novacart.local" -addext "subjectAltName=DNS:shop.novacart.local,DNS:api.novacart.local"`
- HTTPRoute skeleton:
  ```yaml
  apiVersion: gateway.networking.k8s.io/v1
  kind: HTTPRoute
  metadata: {name: api}
  spec:
    parentRefs: [{name: novacart-gw}]
    hostnames: ["api.novacart.local"]
    rules:
    - matches: [{headers: [{name: X-Canary, value: always}]}]
      backendRefs: [{name: api-v2, port: 9898}]
    - matches: [{path: {type: PathPrefix, value: /v2}}]
      filters:
      - type: URLRewrite
        urlRewrite: {path: {type: ReplacePrefixMatch, replacePrefixMatch: /}}
      backendRefs: [{name: api-v2, port: 9898}]
    - backendRefs:
      - {name: api-v1, port: 9898, weight: 80}
      - {name: api-v2, port: 9898, weight: 20}
  ```
- Envoy Gateway tests: port-forward to the Envoy Service it creates in `envoy-gateway-system` (see its quickstart), then `curl --resolve api.novacart.local:8888:127.0.0.1 http://api.novacart.local:8888/`.
</details>

### 🚀 Stretch
Rate-limit `api` to 10 requests per second per client:
1. Do it with the ingress-nginx annotation `limit-rps`.
2. Do it again with an Envoy Gateway `BackendTrafficPolicy`.

Fire a burst of 50 requests at each. Note that they return **different status codes** (503 vs 429) and explain why that matters to API clients.

---

## Task 10 — ConfigMaps & Secrets: Config That Changes Safely, Secrets That Stay Secret

**Level:** 🟠 Advanced · **⏱️** 120 min · **Namespace:** `t10`

### 🎯 Scenario
A config change at NovaCart "didn't apply" for half the pods. A rollback restored the code but **not** the config. And an auditor asked: *"Who can read your database password, and is it encrypted on disk?"* Nobody could answer. You will.

### 🧠 You will master
Every way a pod can consume config (single keys, bulk `envFrom` with prefixes, `optional` sources, `$(VAR)` expansion, the downward API, projected volumes) · **live-update behaviour** (env vs volume vs subPath) · the `..data` atomic-symlink mechanism · immutable ConfigMaps · triggering rollouts on config change · **config rollback** · the RBAC paths that leak secrets · Secret types and registry credentials · encryption at rest verified in etcd.

### 🛠️ Mission

**Part A — Consumption and live updates**
1. Create ConfigMap `app-config` with three keys, one from each generator: `--from-literal=LOG_LEVEL=info`, `--from-file=app.properties` (a 3-line file), and `--from-env-file=app.env` (a `.env` file containing `FEATURE_X=on` and `REGION=us-east-1`). Compare `kubectl get cm app-config -o yaml` with what each flag produced. Create Secret `db-creds` imperatively, with keys `username` and `password`.
2. Create Deployment `reader` (`busybox:1.36`, 1 replica). It consumes the config in five ways:
   - `LOG_LEVEL` as an **env var**.
   - `app.properties` through a **volume** at `/etc/app/`.
   - The same file through a **subPath** mount at `/etc/app-subpath/app.properties`.
   - The Secret as **files** in `/etc/secrets` with mode `0400`.
   - The password as an **env var** `DB_PASSWORD`.

   Every 5 seconds the container prints the timestamp, `$LOG_LEVEL` and the first line of each file.
3. **Predict, then test:** change `LOG_LEVEL` to `debug` and edit `app.properties`.
   - Measure how long each location takes to change, if it changes at all.
   - Run `kubectl exec … -- ls -la /etc/app` and explain the `..data` symlink.
4. Create `app-config-v2` with `immutable: true` and try to edit it. Why do large clusters use immutability?

**Part B — Rollouts on config change, and config rollback**

5. Implement **two** strategies:
   - (i) A pod-template annotation `checksum/config` that holds a hash of the ConfigMap data.
   - (ii) Kustomize `configMapGenerator`, which produces hash-suffixed names.

   For each strategy:
   - Change the config. Does a rollout happen automatically?
   - Run `kubectl rollout undo`. Does the **config** roll back too, or only the pods? Explain the difference.

**Part C — Secrets aren't secret until you make them so**

6. As ServiceAccount `snoop`, demonstrate three leak paths using `--as=system:serviceaccount:t10:snoop`:
   - (a) A role with **only `list`** on secrets.
   - (b) A role with only `create` on pods plus `get` on `pods/log`: mount the secret into a pod and print it.
   - (c) `exec` access: read `/proc/1/environ` of `reader`.
7. Enable **encryption at rest**:
   - Write an `EncryptionConfiguration` with `aescbc` (or `secretbox`) followed by `identity`, and configure kube-apiserver to use it.
   - Create a new Secret, read it **raw from etcd**, and prove it's encrypted.
   - Prove an older secret is still plaintext, then re-encrypt every secret.

**Part D — Environment variables and projections**

8. **Bulk import:** start a container that imports every key of `app-config` with `envFrom`, using the prefix `APP_`. Also expose `metadata.name` and `spec.nodeName` as environment variables with `fieldRef`. Print `env` and explain the difference between `valueFrom.configMapKeyRef` (one key, renamed) and `envFrom.configMapRef` (every key, with an optional prefix).
9. **Keys that don't make it:** add two keys to `app-config`: `2fa-code` (starts with a digit) and `db/password` (contains a slash). Restart the container. Find the warning event, list which keys were skipped and why, and explain why the pod still started.
10. **Optional sources:** reference a ConfigMap `app-extras` that doesn't exist, first with `envFrom` and then with `optional: true`. Record the state of each pod, and the message that `kubectl describe pod` shows for the first one.
11. **Interpolation and one projected volume:** set an `args` value to `--level=$(LOG_LEVEL)`, with `LOG_LEVEL` defined earlier in `env`, and prove that it's substituted. Show that `$$(LOG_LEVEL)` gives the literal text. Then build one projected volume that combines `app-config`, `db-creds` and the pod's labels (downward API) in one directory. Explain why a projected volume beats three separate mounts.
12. **Shape the files:** mount `app-config` with `items` so `app.properties` appears at `conf/app.properties` with mode `0440`. Set `defaultMode` on the same volume, read the file modes with `ls -l`, and explain how an item-level `mode` and `defaultMode` interact.
13. **Binary data:** store a small PNG in a ConfigMap. Show that it belongs under `binaryData`, explain what base64 adds in size, and explain why the 1 MiB limit applies to the whole object, not to a single key.

**Part E — Secret types and registry credentials**

14. Create a `kubernetes.io/tls` Secret from a certificate and key, and a `docker-registry` Secret for a private image. Explain what each Secret type requires, and why `stringData` is a write-time convenience while `data` is what the API stores (base64).

### 💥 Break it
- Reference a **non-existent key** with `configMapKeyRef`. What is the pod status? Fix it in two different ways and explain when each fix is right.
- Delete `app-config` while `reader` is running. Does the running pod break? What happens on its next restart?

### ✅ Prove it
- [ ] An update table: env / volume / subPath / secret-env → did it update, and after how many seconds?
- [ ] Your `ls -la` output with an explanation of the atomic swap.
- [ ] Rollback result: the checksum approach rolls back pods but **not** config; the generator approach rolls back both.
- [ ] Evidence for all three leak paths, and a one-line mitigation for each.
- [ ] The raw etcd value starts with `k8s:enc:aescbc:v1:` (or `secretbox`), and an old secret is plaintext before re-encryption.
- [ ] The `envFrom` output with the prefix, and your explanation of `configMapKeyRef` versus `configMapRef`.
- [ ] The warning event for the skipped keys, and the pod state with and without `optional: true`.
- [ ] The projected-volume listing and the file modes from `ls -l`.

```bash
kubectl -n kube-system exec etcd-lab-control-plane -- etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key get /registry/secrets/t10/db-creds | hexdump -C | head -20
kubectl auth can-i list secrets -n t10 --as=system:serviceaccount:t10:snoop
```

### 🎤 Interview drill
1. Will a running pod see an updated ConfigMap?
2. Are Kubernetes Secrets secure? How would you harden them?
3. How do you trigger a rollout on config change, and how do you make config roll back with the code?
4. Should secrets be mounted as env vars or as files?
5. Why is a ConfigMap limited to 1 MiB?
6. A teammate says `envFrom` is the simplest way to pass configuration. What's the risk with a large ConfigMap?

<details><summary><b>Answer key</b></summary>

1. **Volume mounts:** yes, eventually. The delay is the kubelet sync period plus the cache TTL, typically under 1–2 minutes. The kubelet writes a new timestamped directory and atomically swaps the `..data` symlink.

   **Env vars:** never; they are read only when the container starts.

   **subPath mounts:** never; the file is bind-mounted when the container starts.

   In every case **the app must re-read the file**; Kubernetes does not signal it.
2. Not by default. Secret values are only base64-encoded, and etcd stores them in plaintext unless you enable encryption at rest. Anyone who can `list`/`watch` secrets, or **create pods** in the namespace, can read them. etcd backups contain them too.

   Hardening:
   - Encryption at rest (KMS v2 in production).
   - Tight RBAC: no `list` or `watch` on secrets for humans.
   - Separate namespaces for sensitive workloads.
   - External secret managers (Vault, External Secrets Operator, the Secrets Store CSI driver).
   - Short-lived credentials.
   - Audit logging.
3. Use a checksum annotation (the Helm pattern) or hash-suffixed generated names (Kustomize). With the **same name plus a checksum**, an undo restarts the pods but they read the **current, new** config. With **hashed names**, each old ReplicaSet references its own ConfigMap, so undo restores the old config too, as long as the old ConfigMap hasn't been pruned.
4. Prefer files. Env vars leak through `/proc/<pid>/environ`, crash dumps, debug endpoints and child processes, and they can't rotate without a restart. Mounted files update in place, and you can restrict their permissions.
5. Objects are stored in etcd, which has a per-value size limit around 1.5 MiB. Large objects also hurt watch and memory performance across the cluster.

6. `envFrom` imports every key, including ones the app never reads, so a new key quietly becomes an environment variable in every container that uses it, and it can clash with variables the image expects. Keys that aren't valid variable names are skipped without failing the pod, so a typo is easy to miss. Explicit `configMapKeyRef` entries document exactly what the app depends on.
</details>

<details><summary><b>💡 Hints</b></summary>

- Encryption config. Generate the key with `head -c 32 /dev/urandom | base64`:
  ```yaml
  apiVersion: apiserver.config.k8s.io/v1
  kind: EncryptionConfiguration
  resources:
  - resources: ["secrets"]
    providers:
    - aescbc:
        keys:
        - name: key1
          secret: <BASE64_32_BYTES>
    - identity: {}
  ```
- **Lab shortcut on kind:** kube-apiserver already mounts `/etc/kubernetes/pki`. Copy the file there, then add the flag:
  ```bash
  docker cp encryption-config.yaml lab-control-plane:/etc/kubernetes/pki/encryption-config.yaml
  docker exec lab-control-plane cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak
  docker exec lab-control-plane sed -i 's|^    - kube-apiserver$|    - kube-apiserver\n    - --encryption-provider-config=/etc/kubernetes/pki/encryption-config.yaml|' /etc/kubernetes/manifests/kube-apiserver.yaml
  until kubectl get --raw /readyz >/dev/null 2>&1; do sleep 3; done
  ```
  ⚠️ Never keep backup copies **inside** `/etc/kubernetes/manifests`. The kubelet runs every file in that directory as a static pod.
- Re-encrypt everything: `kubectl get secrets -A -o json | kubectl replace -f -`
- Checksum of the data only (exclude `resourceVersion`): `kubectl get cm app-config -o jsonpath='{.data}' | sha256sum | cut -c1-16`
- `list` leak: `kubectl get secrets -o yaml --as=system:serviceaccount:t10:snoop`

- Bulk import with a prefix, and an optional source:
  ```yaml
  envFrom:
  - configMapRef: {name: app-config}
    prefix: APP_
  - configMapRef: {name: app-extras, optional: true}
  ```
- One key, renamed:
  ```yaml
  env:
  - name: LEVEL
    valueFrom: {configMapKeyRef: {name: app-config, key: LOG_LEVEL}}
  ```
- Projected volume (config, a secret and labels in one directory):
  ```yaml
  volumes:
  - name: bundle
    projected:
      defaultMode: 0440
      sources:
      - configMap: {name: app-config, items: [{key: app.properties, path: conf/app.properties, mode: 0440}]}
      - secret: {name: db-creds}
      - downwardAPI: {items: [{path: labels, fieldRef: {fieldPath: metadata.labels}}]}
  ```
- Secret as environment variables, one key or all keys:
  ```yaml
  env:
  - name: DB_PASSWORD
    valueFrom: {secretKeyRef: {name: db-creds, key: password}}
  envFrom:
  - secretRef: {name: db-creds}
  ```
</details>

### 🚀 Stretch
1. Perform a **zero-downtime key rotation**: add `key2` as the second key → restart the API server → move `key2` to first → restart → re-encrypt everything → remove `key1`.
2. Then make your secrets GitOps-safe with **Sealed Secrets**: commit an encrypted `SealedSecret` and prove the controller decrypts it in-cluster.

---

## Task 11 — Storage: Data That Survives Everything

**Level:** 🟠 Advanced · **⏱️** 100 min · **Namespace:** `t11`

### 🎯 Scenario
NovaCart lost a day of uploads because someone deleted a PVC whose reclaim policy was `Delete`. A pod also sat in `Pending` for hours after a node went down, because its volume was tied to that node. You'll learn storage by causing and fixing these exact problems.

### 🧠 You will master
The PV lifecycle (Available → Bound → Released) · reclaim policies · static vs dynamic provisioning · `WaitForFirstConsumer` and volume topology · what RWO really means (per node) vs RWOP · PVC protection finalizers · emptyDir size and memory accounting · access modes (RWO, ROX, RWX, RWOP) · `fsGroup` and volume ownership · hostPath and why it's restricted · ephemeral-storage eviction.

### 🛠️ Mission

**Part A — Static provisioning and the "Released" trap**
1. Run `docker exec lab-worker mkdir -p /mnt/disks/vol1`.
2. Create a **`local` PV** called `pv-manual`:
   - Capacity 1Gi, RWO.
   - `storageClassName: manual`.
   - Reclaim policy **Retain**.
   - `nodeAffinity` pinning it to `lab-worker`.
3. Bind PVC `data-claim` to it, then run a pod that writes `important.txt`.
4. Delete the pod **and** the PVC. What is the PV status now? Create a new PVC: does it bind? Recover the PV **without losing data** and prove the file is still there.

**Part B — Dynamic provisioning and topology**

5. Inspect the default StorageClass (`kubectl get sc -o yaml`): note its provisioner, reclaim policy and binding mode. Find the annotation that makes it the default (`storageclass.kubernetes.io/is-default-class`). Then mark a second class as the default and check which class a PVC without `storageClassName` receives.
6. Create PVC `dyn-claim`. Why is it `Pending`? Attach it to a 1-replica Deployment, then find the node its PV is tied to (`kubectl get pv <name> -o jsonpath='{.spec.nodeAffinity}'`).
7. **Cordon** that node and delete the pod. What happens to the replacement pod? Read the scheduler message carefully. Explain what a networked/CSI block volume would change, and what it wouldn't.

**Part C — Access modes and protection**

8. Run a second pod on the same RWO claim. Pin it once to the **same** node and once to a **different** node. Explain both outcomes. What would `ReadWriteOncePod` change?
9. Delete a PVC that a running pod is still using. What status does it show, which finalizer holds it, and when does it really go away?

**Part D — Ephemeral storage**

10. Create a pod with `emptyDir.sizeLimit: 50Mi` and write 100Mi into it with `dd`. Is the pod evicted or OOM-killed? Note the exact reason.
11. Repeat with `emptyDir.medium: Memory` and a 64Mi **memory** limit. Do you see `No space left on device` or `OOMKilled`? Explain why.

**Part E — Access modes, ownership and host paths**

12. **Access modes:** for RWO, ROX, RWX and RWOP, write down which nodes or pods can mount the volume and which storage systems can provide it (block disks, NFS, CephFS, cloud file stores). Create an RWX claim on your kind StorageClass and record what happens. Explain why a node's local disk can't provide RWX.
13. **Permissions:** run a pod as a non-root user (`runAsUser: 1000`) that writes to a freshly provisioned PVC. Capture the failure. Fix it with `fsGroup`, and explain what `fsGroup` does to the volume's group ownership. Then read what `fsGroupChangePolicy: OnRootMismatch` changes about how long a large volume takes to mount.
14. **hostPath:** mount a directory from `lab-worker` into a pod twice: once with `type: DirectoryOrCreate`, and once with `type: Directory` on a path that doesn't exist. Record the exact error for the second. Explain why Pod Security Admission (Task 27) rejects hostPath volumes at the `baseline` level, and why most multi-tenant platforms ban them.

### 💥 Break it
- Create a PVC that requests `storageClassName: fast-ssd`, a class that doesn't exist. Which event appears?
- Create a PVC that requests 5Gi when only your 1Gi manual PV matches its class. Why doesn't it bind?
- Set a PV's reclaim policy to `Delete` on a dynamically provisioned volume and delete its PVC. Is the data recoverable? Use this to write the **one rule** you'd enforce for production databases.

### ✅ Prove it
- [ ] `important.txt` survives the PVC deletion and is mounted again through a brand-new PVC.
- [ ] Scheduler message for the cordoned-node case, with your explanation.
- [ ] An RWO results table (same node vs different node).
- [ ] PVC stuck `Terminating` with the `kubernetes.io/pvc-protection` finalizer, cleared once the pod is gone.
- [ ] Two different failure reasons from Part D, with explanations.
- [ ] The access-mode table, with your RWX experiment and its outcome.
- [ ] `ls -ln` ownership before and after `fsGroup`, and the permission error you fixed.
- [ ] The hostPath results for `DirectoryOrCreate` and for `Directory` on a missing path.

```bash
kubectl get pv,pvc -o wide
kubectl describe pvc dyn-claim | sed -n '/Events/,$p'
kubectl get pv pv-manual -o jsonpath='{.status.phase}{"  claimRef="}{.spec.claimRef.name}{"\n"}'
kubectl get pod <p> -o jsonpath='{.status.reason}{" "}{.status.message}{"\n"}'
```

### 🎤 Interview drill
1. PV, PVC and StorageClass: who creates what, and when?
2. Retain vs Delete: what happens after the PVC is deleted, and how do you reuse a Released PV?
3. Why does `WaitForFirstConsumer` exist?
4. Can two pods share an RWO volume? What is RWOP for?
5. After a node died, a pod is stuck in `ContainerCreating` with a "Multi-Attach error". Why, and what do you do?

<details><summary><b>Answer key</b></summary>

1. **StorageClass:** created by an admin; it describes a type of storage and its provisioner.

   **PVC:** created by a developer; it requests a size, access mode and class.

   **PV:** the actual storage. An admin creates it for static provisioning, or the provisioner creates it on demand for dynamic provisioning. The PV controller then binds the PVC to a matching PV.
2. **Delete:** the backing storage is destroyed.

   **Retain:** the PV moves to `Released` and keeps its data, but it still holds the old `claimRef`. An admin must clean the data or deliberately reuse it by removing `spec.claimRef`, which makes the PV `Available` again.
3. Binding is delayed until a pod is scheduled, so the volume is provisioned in the **same topology** (zone or node) as the pod. Otherwise a volume created in zone A could strand a pod that can only run in zone B.
4. RWO means **one node**, so pods on the same node can share the volume. `ReadWriteOncePod` (CSI only) means exactly one pod in the whole cluster, which is useful for single-writer guarantees.
5. The volume is still attached to the dead node. The attach/detach controller won't force-detach while it can't prove the node is down, because two writers would corrupt data.

   **Fix:** confirm the node is really off, then apply the taint `node.kubernetes.io/out-of-service=nodeshutdown:NoExecute` (non-graceful node shutdown, GA since v1.28). The pods are force-deleted and the volumes detached, so the replacement can attach.

   Note: StatefulSet pods on an unreachable node are deliberately **not** replaced automatically.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
apiVersion: v1
kind: PersistentVolume
metadata: {name: pv-manual}
spec:
  capacity: {storage: 1Gi}
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  local: {path: /mnt/disks/vol1}
  nodeAffinity:
    required:
      nodeSelectorTerms:
      - matchExpressions:
        - {key: kubernetes.io/hostname, operator: In, values: [lab-worker]}
```
- Re-open a Released PV: `kubectl patch pv pv-manual --type json -p '[{"op":"remove","path":"/spec/claimRef"}]'`
- Best practice for local PVs: create a StorageClass with `provisioner: kubernetes.io/no-provisioner` and `volumeBindingMode: WaitForFirstConsumer`.
- Write data: `dd if=/dev/zero of=/cache/fill bs=1M count=100`
</details>

### 🚀 Stretch
Install the **CSI hostpath driver** and the **external-snapshotter** by following their READMEs. Then:
1. Create a StorageClass with `allowVolumeExpansion: true` and expand a live PVC from 1Gi to 2Gi.
2. Take a `VolumeSnapshot` and delete the data.
3. Restore it into a **new** PVC using `dataSource: {kind: VolumeSnapshot}`.

Time each step; this is your volume-level RPO/RTO.

---

## Task 12 — Namespaces, Labels, Selectors & Annotations: Metadata Strategy for a 50-Team Platform

**Level:** 🟡 Intermediate→🟠 · **⏱️** 75 min · **Namespaces:** `t12-*`

### 🎯 Scenario
NovaCart is growing to 50 teams. Nobody can answer *"which team owns this pod?"* or *"what does prod cost per team?"*. Last week a Service selected on a `version` label and went **dark** during an upgrade. You'll design the metadata standard and prove it works.

### 🧠 You will master
The recommended `app.kubernetes.io/*` labels · label vs annotation decisions · equality vs set-based selectors · field selectors · **immutable Deployment selectors** · the quarantine-a-pod technique · namespace scope (what it isolates and what it doesn't) · stuck-`Terminating` namespaces · the `kubectl.kubernetes.io/default-container` annotation.

### 🛠️ Mission
1. **Write the standard** as a table in your journal:
   - **Required labels:** `app.kubernetes.io/name`, `instance`, `version`, `component`, `part-of`, `managed-by`, plus org labels `team`, `env`, `cost-center`.
   - **Annotations:** decide which metadata belongs in annotations instead, for example `novacart.io/owner-email`, `novacart.io/runbook`, `novacart.io/git-commit`. Justify each choice.
2. Create namespaces `t12-team-a-dev`, `t12-team-a-prod` and `t12-team-b-prod`, labelled with `team` and `env`. Deploy 2–3 small workloads per namespace that follow the standard, but deliberately leave **one workload without `team`**.
3. Write a one-liner for each query:
   - (a) All team-a prod pods cluster-wide.
   - (b) Pods whose component is `frontend` **or** `api`.
   - (c) Workloads **missing** `team`.
   - (d) Prod namespaces.
   - (e) Running pods on `lab-worker` (field selector).
   - (f) A pod list that shows `team` and `env` as columns.
4. **Quarantine drill:** one pod of a 3-replica Deployment is "misbehaving". Take it out of load balancing **without killing it**, so you can investigate it. Then prove four things:
   - The Deployment is back to 3 healthy pods.
   - The Service endpoints no longer include the quarantined pod.
   - The quarantined pod is still running.
   - Its `ownerReferences` is gone.
5. Try to change a Deployment's `spec.selector` and read the error. Write the **safe migration procedure** for changing selectors in production.
6. Add the `kubectl.kubernetes.io/default-container` annotation to a 2-container pod and show that `kubectl logs` and `kubectl exec` now pick that container without `-c`.
7. **Stuck namespace:**
   - Create `t12-stuck` containing a ConfigMap with the custom finalizer `novacart.io/cleanup`, then delete the namespace.
   - Diagnose it from the namespace's `status.conditions`.
   - Fix it the **right** way: remove the finalizer from the ConfigMap, not from the namespace.

8. **Built-in namespace label:** every namespace gets a `kubernetes.io/metadata.name` label automatically. Write a `namespaceSelector` that matches only `t12-team-a-prod` using that label, and explain why you can rely on it even in a namespace with no custom labels.
9. **Label propagation:** add a label to a Deployment's own metadata and a different label to its pod template. Check which one the pods carry. Explain why changing only the template's labels rolls the pods, and why changing only the Deployment's metadata doesn't.

### 💥 Break it
- Make a Service select `app.kubernetes.io/version: "1.0"`. Upgrade the Deployment so its pods carry version `2.0`. What happens to the endpoints and to users? Write the rule this teaches you.

### ✅ Prove it
- [ ] The standard table, plus queries (a)–(f) with their outputs.
- [ ] Quarantine evidence: ReplicaSet back at 3/3, EndpointSlice without the quarantined pod IP, quarantined pod Running without an owner.
- [ ] The immutable-selector error message, and your migration procedure.
- [ ] Stuck namespace: the condition (`NamespaceFinalizersRemaining`/`NamespaceContentRemaining`) and the clean fix.
- [ ] The namespace-label selector, and the label-propagation test: Deployment metadata label vs pod-template label.

```bash
kubectl get pods -A -l 'team=team-a,env=prod' -L team,env
kubectl get pods -A -l '!team'
kubectl get ns t12-stuck -o jsonpath='{range .status.conditions[*]}{.type}: {.message}{"\n"}{end}'
kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n t12-stuck --ignore-not-found --show-kind
```

### 🎤 Interview drill
1. What's the difference between labels and annotations? Give two real examples of each.
2. Why are Deployment selectors immutable? Which labels should a Service select on?
3. What does a namespace isolate, and what does it **not** isolate?
4. A namespace is stuck in `Terminating`. How do you fix it safely?
5. Which objects support set-based selectors?

<details><summary><b>Answer key</b></summary>

1. **Labels** are identifying metadata used by selectors and queries: `app.kubernetes.io/name`, `team`. **Annotations** are non-identifying, possibly large metadata for tools and humans: `kubernetes.io/change-cause`, a runbook URL, a git SHA.
2. The selector defines which pods a controller owns. Changing it would orphan or steal pods, so it's immutable. Services should select **stable identity labels** (`app.kubernetes.io/name`, `instance`) and never volatile ones such as version or git SHA.
3. A namespace scopes names, RBAC, quotas, LimitRanges, policies and service DNS. It does **not** isolate the network (pods can talk across namespaces unless NetworkPolicies say otherwise), nodes or the kernel. It also doesn't contain cluster-scoped objects (nodes, PVs, ClusterRoles, CRDs).
4. Read `status.conditions` to see what's blocking deletion: leftover resources with finalizers, or an unavailable aggregated API (a broken `APIService`, for example). Fix the **cause**: let the controller finish, remove the stale finalizer from the specific resource, or repair or delete the broken APIService. Force-removing the namespace finalizer through the `/finalize` API is a last resort, because it can orphan resources in etcd.
5. Deployments, ReplicaSets, StatefulSets, DaemonSets, Jobs, NetworkPolicies, PDBs and affinity rules use `matchLabels`/`matchExpressions`. Services (and the legacy ReplicationController) support **only equality-based** selectors.
</details>

<details><summary><b>💡 Hints</b></summary>

- Quarantine: `kubectl label pod <pod> app=catalog-quarantine --overwrite`. Use whichever label key your selector uses.
- Remove a finalizer: `kubectl patch cm <name> -n t12-stuck --type=merge -p '{"metadata":{"finalizers":null}}'`
- Set-based selector: `-l 'app.kubernetes.io/component in (frontend,api)'`
</details>

### 🚀 Stretch
Write a script that prints a **requests-per-team report**: total CPU and memory requests grouped by the `team` label across all namespaces, plus an `UNLABELED` row. Hint: use `kubectl get pods -A -o json` with `jq`, and normalise units such as `m`, `Mi` and `Gi`. This is the first step of FinOps showback (Task 41).

---

## Task 13 — Autoscaling (HPA, VPA, Cluster Autoscaler): Survive the Flash Sale

**Level:** 🔴 Expert · **⏱️** 120 min · **Namespace:** `t13`

### 🎯 Scenario
A flash sale starts at 20:00 IST. Last year the app scaled too late, then **flapped** between 3 and 9 replicas, and new nodes took 4 minutes to arrive. Your goals: scale fast, scale calmly, and keep **headroom ready** before it's needed.

### 🧠 You will master
The HPA v2 algorithm and its 10% tolerance · why requests are mandatory · `behavior` policies and stabilization windows · VPA recommendations and the HPA+VPA conflict · what *really* triggers the Cluster Autoscaler · **overprovisioning with low-priority placeholder pods** · scheduled and event-driven scaling.

### 🛠️ Mission
1. Install **metrics-server** (with `--kubelet-insecure-tls` on kind). Verify `kubectl top nodes` and `kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes | jq`.
2. Deploy `php-apache` (`registry.k8s.io/hpa-example`, CPU request `200m`, limit `500m`) and a Service. Then create an **`autoscaling/v2` HPA** with this spec:
   - Target 50% CPU, min 2, max 10.
   - `behavior.scaleUp`: allow the **larger** of +100% or +4 pods every 15s.
   - `behavior.scaleDown`: `stabilizationWindowSeconds: 60`, removing at most 1 pod every 30s.
3. **Predict, then load-test.** Run 3 parallel load generators (a busybox `wget` loop). Every 30s, record the time, the CPU %, and the current and desired replicas. Use the formula to check your prediction against each data point.
4. Stop the load and record the scale-down timeline. Then **delete** the `behavior` block, repeat the test, and compare the timelines. Explain the 300s default.
5. Install **VPA** (`hack/vpa-up.sh`) and create a VPA in `updateMode: "Off"` for `php-apache`. After load, read the Target, Lower Bound and Upper Bound recommendations. Explain why you must **not** let VPA act on CPU while the HPA scales on CPU. Then list the `updateMode` values (`Off`, `Initial`, `Recreate`, `Auto`, and `InPlaceOrRecreate` on newer VPA versions). Set `minAllowed` and `maxAllowed` on the VPA so its recommendations stay inside a range you choose.
6. **Cluster Autoscaler headroom pattern (works on any cluster):**
   - Create a PriorityClass `overprovisioning` with `value: -10`.
   - Create a Deployment `balloon` of `registry.k8s.io/pause:3.9` pods with large CPU requests, sized until the cluster is effectively full.
   - Deploy `important-app`, whose requests only fit if balloons give way.
   - Observe the **preemption**. Explain how this, combined with a real Cluster Autoscaler, gives you near-instant scale-up.

7. **Know the metric sources:** the HPA can read five kinds of metric: `Resource` (a pod's CPU or memory, averaged over its pods), `ContainerResource` (one container's CPU or memory), `Pods` (a per-pod metric from a custom metrics adapter), `Object` (a metric about another object, such as an Ingress) and `External` (a metric from outside the cluster, such as a queue length). For each kind, name the component that serves it (metrics-server, Prometheus Adapter or KEDA) and one real metric you would use.
8. **Read the HPA's own explanation:** set `maxReplicas: 2` and keep the load running. Find the `ScalingLimited` condition in `kubectl describe hpa`. Then point a `ContainerResource` metric at a container name that doesn't exist and read the `ScalingActive` condition. Explain the difference between "the HPA wants more pods" and "the HPA is allowed to create more pods".

### 💥 Break it
- Remove the CPU **requests** from `php-apache`. What does `kubectl describe hpa` say? Why?
- Set `minReplicas: 1` and send a 20-second burst. Does the HPA react in time? What does that teach you about the HPA's reaction time?

### ✅ Prove it
- [ ] A scale-up and scale-down timeline table, with at least one data point where you computed `desiredReplicas` by hand and it matched.
- [ ] A comparison of scale-down with the custom `behavior` vs the default.
- [ ] VPA recommendations (`kubectl describe vpa`) and your explanation of the conflict.
- [ ] Preemption events for the balloon pods (`Preempted by …`), and `important-app` Running.
- [ ] The `FailedGetResourceMetric` message from the missing-requests break.
- [ ] The five metric-source kinds, each with its serving component and an example metric.
- [ ] The `ScalingLimited` condition, and the `ScalingActive` condition for the broken metric.

```bash
kubectl get hpa php-apache -w
kubectl describe hpa php-apache | sed -n '/Conditions/,$p'
kubectl get events --field-selector reason=Preempted -A
kubectl run load-1 --image=busybox:1.36 --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://php-apache >/dev/null; done"
```

### 🎤 Interview drill
1. Explain the HPA algorithm. Why must pods have requests?
2. The HPA flaps between 3 and 9 replicas. How do you fix it?
3. What makes the Cluster Autoscaler add a node? Why might it refuse to remove one?
4. Can you use HPA and VPA together?
5. How do you prepare for a *known* traffic spike, and how do you scale to zero?

<details><summary><b>Answer key</b></summary>

1. `desired = ceil(current × currentMetric / target)`. CPU utilization is average usage as a **percentage of requests**, so without requests there's nothing to compute. There's a ~10% tolerance band with no action. The HPA evaluates every ~15s. Not-ready pods and missing metrics are treated conservatively, so it never over-scales on bad data.
2. Tune `behavior`: a longer scale-down `stabilizationWindowSeconds` (default 300s) and rate-limit policies. Also check for metric noise: CPU spikes at startup (use startup probes; the HPA ignores CPU from pods that just started) and a target set too tight.
3. **Scale-up:** pods are **Pending as unschedulable**, and a simulation shows they'd fit on a new node from some node group. CPU usage alone never triggers it.

   **Scale-down:** a node's *requested* utilization stays below the threshold (default 50%) for about 10 minutes **and** all its pods can move elsewhere. Things that block it:
   - PDBs.
   - Pods without a controller.
   - Local storage.
   - kube-system pods without a PDB.
   - `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`.
   - Affinity constraints.
   - The node group's minimum size.
4. Not on the same CPU/memory metric, because they fight: VPA raises requests, the HPA's utilization drops, it scales in, and so on. Safe combinations: the HPA on custom or external metrics (RPS, queue depth) with VPA on resources, or VPA in `Off` mode only for recommendations.
5. **Known spike:** scheduled pre-scaling (KEDA cron, or a CronJob that raises `minReplicas`), overprovisioning balloons, and pre-pulled images.

   **Scale to zero:** KEDA. A plain HPA can't go to zero without an alpha feature gate.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: php-apache}
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource: {name: cpu, target: {type: Utilization, averageUtilization: 50}}
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      selectPolicy: Max
      policies:
      - {type: Percent, value: 100, periodSeconds: 15}
      - {type: Pods, value: 4, periodSeconds: 15}
    scaleDown:
      stabilizationWindowSeconds: 60
      policies:
      - {type: Pods, value: 1, periodSeconds: 30}
```
- metrics-server: `helm install metrics-server metrics-server/metrics-server -n kube-system --set 'args={--kubelet-insecure-tls}'`
- Size the balloons from `kubectl describe node | grep -A8 "Allocated resources"`. On kind, every node reports the host's full CPU count.
</details>

### 🚀 Stretch
Install **KEDA**. Add a `cron` trigger with `timezone: Asia/Kolkata` that pre-scales to 8 replicas from 19:50 to 22:00, and allow scaling to **zero** outside business hours. Explain how KEDA works with the HPA: it creates and drives an HPA for you.

---

## Task 14 — Probes: The Probe That Took Down Production

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespace:** `t14`

### 🎯 Scenario
NovaCart's database had a 2-minute hiccup. Instead of a few failed checkouts, **the entire site went down for 20 minutes**. Every pod's readiness probe checked the database, so all pods left the Service at once. The liveness probes checked it too, so every pod restarted in a storm. Your job: understand probes well enough that this never happens again.

### 🧠 You will master
Startup vs liveness vs readiness semantics · probe timing math · why `startupProbe` beats a large `initialDelaySeconds` · what happens to traffic on each kind of failure · the **shared-dependency anti-pattern** · probe timeouts under load · exec, `tcpSocket` and gRPC probes · `successThreshold` · reading probe events and kubelet probe metrics.

### 🛠️ Mission

**Part A — The slow starter**
1. Deploy `web` (3 replicas) from `nginx:1.27-alpine`. The container simulates a slow-starting app:
   - Command: `sh -c "sleep 30; echo ok > /usr/share/nginx/html/ready.html; echo ok > /usr/share/nginx/html/healthz.html; exec nginx -g 'daemon off;'"`.
   - Add **only** a liveness probe: `GET /healthz.html` with `periodSeconds: 5` and `failureThreshold: 3`.
2. Watch it for 3 minutes. Then:
   - Explain the restart loop using the formula `initialDelaySeconds + periodSeconds × failureThreshold`.
   - Find the `Unhealthy` and `Killing` events.
3. Fix it **without** touching `initialDelaySeconds`. Add a `startupProbe` with a 60s budget. Explain why that's better than `initialDelaySeconds: 60`.

**Part B — Readiness vs liveness under live traffic**

4. Add a readiness probe (`GET /ready.html`, `periodSeconds: 2`, `failureThreshold: 2`) and a Service `web`. Start the `probe` pod from Lab Setup with `TARGET=http://web/`.
5. In one pod, run `rm /usr/share/nginx/html/ready.html`. Record four things:
   - Pod status and `READY` column.
   - Restart count.
   - The EndpointSlice `ready` condition.
   - Failed requests in the probe log.

   Then restore the file.
6. In another pod, run `rm /usr/share/nginx/html/healthz.html`. Record the same four things. Did any requests fail **during the liveness restart**? Explain why a liveness restart is *not* graceful from the traffic's point of view.

**Part C — Reproduce the outage**

7. Deploy `db` (`nginx:1.27-alpine` + Service `db`). Deploy `api` (3 replicas, `nginx:1.27-alpine`) with this readiness probe:
   - `exec`: `wget -q -T 2 -O /dev/null http://db`
   - `timeoutSeconds: 3`
8. Scale `db` to 0. Count the ready `api` endpoints. Note that `api`'s `/` page doesn't even need the DB, yet it's unreachable.
9. Move the same check into the **liveness** probe, scale `db` to 0 again, and watch the restart storm. Then scale `db` back up and observe the recovery.
10. Write NovaCart's **probe policy**: what each probe type may and may not check, and the default thresholds.

**Part D — Observe probes like an SRE**

11. Read the kubelet's probe metrics for your pods and find `prober_probe_total` with `result="failed"`.

**Part E — Probe types and thresholds**

Use `kubectl explain pod.spec.containers.readinessProbe` for the exact field names.

12. **Same broken file, two probe types:** in one `web` pod the `ready.html` file is missing. Compare a readiness `httpGet` probe with a `tcpSocket` probe on port 80. Which probe keeps the pod Ready, and why? Explain what a TCP check can prove about an application and what it can't.
13. **exec probe:** replace the readiness probe on one Deployment with an `exec` probe that checks for the file (for example, `test -f` on `ready.html`). Measure one failure-and-recovery cycle. Then compare the cost of an exec probe with an HTTP probe, which doesn't start a process inside the container.
14. **gRPC and thresholds:** run a gRPC server that implements the standard `grpc.health.v1` health service (check your image's documentation for a ready-made one). Configure a `grpc` probe, then make the server report `NOT_SERVING` and watch the pod. Also set `successThreshold: 3` on a readiness probe, and measure how long the pod takes to become Ready again after the fix. Explain why liveness and startup probes must keep `successThreshold: 1`.

### 💥 Break it
- Deploy `ghcr.io/stefanprodan/podinfo:6.6.0` with a readiness probe on `GET /delay/2` (port 9898) and `timeoutSeconds: 1`. This simulates a health endpoint that gets slow under load. What do you see? Explain how this turns a load spike into a **full** outage.
- Give liveness and readiness the **identical** endpoint and thresholds. Explain why liveness should usually be *more tolerant* (a higher `failureThreshold`) than readiness.

### ✅ Prove it
- [ ] CrashLoop evidence (restart count + events) and your timing formula. After the fix: 0 restarts.
- [ ] A table for Part B: action → Ready? → restarted? → in endpoints? → failed requests.
- [ ] Zero ready `api` endpoints while `db=0`, plus the restart storm evidence.
- [ ] Your written probe policy (½ page).
- [ ] `prober_probe_total` output for `t14`.
- [ ] The `tcpSocket` vs `httpGet` result with the missing file: which probe kept the pod Ready, and why.
- [ ] An exec-probe failure and recovery timeline.
- [ ] The `successThreshold` timing: expected vs measured.

```bash
kubectl get endpointslices -n t14 -l kubernetes.io/service-name=web \
  -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name}{" ready="}{.conditions.ready}{"\n"}{end}'
kubectl events -n t14 --types=Warning
kubectl get --raw "/api/v1/nodes/lab-worker/proxy/metrics/probes" | grep 'namespace="t14"' | grep failed
kubectl logs probe -n t14 | awk '$2 != "200"' | wc -l
```

### 🎤 Interview drill
1. What happens when each probe type fails?
2. An app usually starts in 10s but sometimes takes 90s. How do you configure its probes?
3. Should a readiness probe check the database? Should a liveness probe?
4. A pod is `Running` but gets no traffic. How do you debug it?
5. How do probes interact with rolling updates?
6. Which probe would you use for a PostgreSQL pod, and why isn't a TCP check enough on its own?

<details><summary><b>Answer key</b></summary>

1. **startupProbe:** gates the other probes. When it runs out of failures, the container is killed and restarted.

   **livenessProbe:** the container is killed and restarted according to `restartPolicy`.

   **readinessProbe:** the pod is marked NotReady, its EndpointSlice condition becomes `ready=false`, and it's removed from Service load balancing. There's **no restart**. Readiness runs for the container's whole life, not just at startup.
2. Use a `startupProbe` whose `failureThreshold × periodSeconds` covers the worst case, e.g. `periodSeconds: 10, failureThreshold: 12` for 120s. Add a modest liveness probe, which only starts after the startup probe succeeds, and a fast readiness probe.

   A big `initialDelaySeconds` is worse. It delays failure detection on every restart, and it's still just a guess.
3. **Readiness:** not for *shared* dependencies. If the DB blips, every pod leaves the Service and you get a total outage instead of degraded service. You also lose the ability to return friendly errors or serve cached data. Check only what is specific to *this* pod, like a warmed cache or a loaded model.

   **Liveness:** never. Restarting can't fix a remote DB; it causes restart storms and a thundering herd on recovery. Liveness answers one question: *"Is this process wedged, and would a restart fix it?"*
4. Work through these in order:
   1. The READY column and `kubectl describe` for readiness events.
   2. The Service selector vs the pod labels.
   3. The EndpointSlices.
   4. `targetPort` vs the port the container actually listens on.
   5. Whether the app binds to `127.0.0.1` instead of `0.0.0.0`.
   6. NetworkPolicies.
   7. Curl the pod IP directly, then the Service, from inside the cluster.
5. A new pod counts as *available* only after it's Ready for `minReadySeconds`. `maxUnavailable` and `maxSurge` are computed from availability.

   Without a readiness probe, a pod counts as Ready as soon as its containers start, so traffic hits it too early and every rollout produces errors. If there's no progress, `progressDeadlineSeconds` marks the rollout as failed.

6. A TCP check shows that the port accepts connections. It doesn't show that the database can serve queries, for example while it's still in recovery. An exec probe running `pg_isready` checks the server's own readiness, at the cost of starting a process on each check. Pick a probe that tests what users need, and keep it cheap.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
        startupProbe:
          httpGet: {path: /healthz.html, port: 80}
          periodSeconds: 5
          failureThreshold: 12        # 60s budget
        livenessProbe:
          httpGet: {path: /healthz.html, port: 80}
          periodSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet: {path: /ready.html, port: 80}
          periodSeconds: 2
          failureThreshold: 2
```
- Exec probes honor `timeoutSeconds`, which defaults to **1s**. Always set it explicitly.
- Toggle files with `kubectl exec -n t14 <pod> -- rm /usr/share/nginx/html/ready.html` and restore them with `-- sh -c 'echo ok > /usr/share/nginx/html/ready.html'`.
</details>

### 🚀 Stretch
**Probe-level `terminationGracePeriodSeconds`.**
1. Create a pod with `terminationGracePeriodSeconds: 120` whose main process ignores SIGTERM: `sh -c 'trap "" TERM; touch /tmp/healthy; while true; do sleep 1; done'`.
2. Add an exec liveness probe `cat /tmp/healthy`, then delete the file. Measure how long the liveness restart takes.
3. Set `livenessProbe.terminationGracePeriodSeconds: 5` and measure again.

Explain why this setting lets you kill wedged containers fast and still give *normal* deletions a long, graceful drain.

---

## Task 15 — Requests, Limits & QoS: Who Gets Killed First?

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespace:** `t15`

### 🎯 Scenario
NovaCart's checkout pods are **Pending** with "Insufficient cpu" while Grafana shows the nodes at 12% CPU. The search pods have p99 latency spikes even though their average CPU is low. And a memory spike on one node evicted the payments pod instead of the batch job. Today you learn exactly how the scheduler, the cgroups, the kubelet and the kernel treat your resource settings.

### 🧠 You will master
Capacity vs allocatable · how the **scheduler** uses requests · how **cgroups** enforce limits (CPU throttling vs memory OOM) · how QoS classes are derived · `oom_score_adj` · the kubelet's real eviction ranking (it's *not* simply by QoS class) · the CPU-limits debate · ephemeral-storage requests and eviction · extended resources such as GPUs · `kube-reserved` and `system-reserved` · in-place pod resize.

### 🛠️ Mission

**Part A — Node math**
1. For `lab-worker`, compare `.status.capacity` with `.status.allocatable`. Read the "Allocated resources" section of `kubectl describe node`. Write down the allocatable formula, including `kube-reserved`, `system-reserved` and the eviction threshold.

   Then explain this kind-specific trap: every kind node reports the **host's full** CPU and RAM. Why does that make the scheduler oversubscribe your laptop?

**Part B — QoS classes, including the surprises**

2. **Predict** the QoS class of each of these 5 pods, then verify with `.status.qosClass`:
   - (a) requests = limits for CPU and memory.
   - (b) requests < limits.
   - (c) no resources at all.
   - (d) **limits only**, no requests.
   - (e) two containers, where one is like (a) and the other has no resources.
3. In each pod, run `cat /proc/1/oom_score_adj`. For pod (b), work out the expected value by hand (see Hints) and compare it with what you see.

**Part C — Compressible vs incompressible**

4. Create `cpu-hog` with CPU `requests: 200m` and `limits: 200m`, running two busy loops. Then collect four pieces of evidence:
   - `kubectl top pod`.
   - `cat /sys/fs/cgroup/cpu.max`.
   - `cat /sys/fs/cgroup/cpu.stat`, twice, 10s apart.
   - The growth of `nr_throttled` between the two reads.

   Explain CFS quota and period in one paragraph.
5. Create `mem-hog`: `polinux/stress` allocating 250M under a 128Mi memory limit. Capture `lastState.terminated` (reason and exit code), and explain why memory is killed while CPU is only throttled.

**Part D — The scheduler only sees requests**

6. Create Deployment `greedy`. Set its CPU request to about **60% of one worker's allocatable CPU**, then scale it to 4. One pod stays Pending with "Insufficient cpu", yet `kubectl top nodes` shows idle nodes. Explain why, and give 3 fixes.

**Part E — Eviction ranking (paper exercise, then verify with the docs)**

The kubelet evicts on signals such as `memory.available`, `nodefs.available`, `imagefs.available` and `pid.available`. Before you rank, look up the default hard thresholds for your version in the docs (they include `memory.available<100Mi`).

7. A node hits its memory eviction threshold. Rank these pods in kubelet eviction order and justify each position:

   | Pod | QoS | PriorityClass value | Memory request | Memory usage |
   |---|---|---|---|---|
   | A | BestEffort | 0 | — | 150Mi |
   | B | Burstable | 0 | 100Mi | 600Mi |
   | C | Burstable | 0 | 500Mi | 300Mi |
   | D | Guaranteed | 0 | 1Gi | 600Mi |
   | E | Burstable | 1000 | 100Mi | 400Mi |

   Then answer: if the **kernel OOM killer** fires before the kubelet reacts, who dies first, and why can the order be different?

**Part F — The CPU-limits debate**

8. Write 4 arguments **for** CPU limits and 4 **against**. Then decide NovaCart's policy separately for latency-critical services, batch jobs and multi-tenant namespaces, covering both CPU and memory.

**Part G — Ephemeral storage, GPUs and reserved capacity**

9. **Ephemeral storage:** give a pod `requests.ephemeral-storage: 100Mi` and `limits.ephemeral-storage: 200Mi`, then write 300Mi into its writable layer (for example under `/tmp`). Record the eviction reason and message. Explain why this is an eviction rather than an OOMKill, and list what else counts toward ephemeral storage (for example `emptyDir` volumes without a medium, container logs and image layers).
10. **Extended resources:** advertise a fake resource on `lab-worker`: `kubectl patch node lab-worker --subresource=status --type=json -p='[{"op":"add","path":"/status/capacity/example.com~1dongle","value":"2"}]'`. Request `example.com/dongle` in a pod before and after the patch, and record what happens to the pod. Explain why extended resources can't be overcommitted, so requests must equal limits when both are set.
11. **Reserved capacity:** on a kubeadm VM, set `kubeReserved` and `systemReserved` in the kubelet configuration, then check that `allocatable` drops by exactly those amounts. On kind, do the same arithmetic on paper using the numbers from `kubectl describe node`, and explain why the scheduler's view of your laptop is still misleading.

### 💥 Break it
- Request 1000 CPUs. Read the scheduler message. Would a Cluster Autoscaler help? Find the event that would tell you.
- Give nginx a 4Mi memory limit. It may not even start. Record the **exact** status reason; it isn't always a plain `OOMKilled`.
- Set a memory request **greater** than its limit. Who rejects it, and at which stage?

### ✅ Prove it
- [ ] The allocatable formula, and the kind "capacity lie" explained.
- [ ] Predicted vs actual QoS for (a)–(e), including the two surprises (d) and (e).
- [ ] `oom_score_adj` values: −997 / 1000 / your computed Burstable value.
- [ ] `nr_throttled` increasing, and `OOMKilled` with exit code 137.
- [ ] A Pending `greedy` pod next to an idle `kubectl top nodes`.
- [ ] Eviction ranking with justification, and your CPU-limit policy.
- [ ] An ephemeral-storage eviction: the pod's reason, its message and the limit it exceeded.
- [ ] The extended-resource pod: `Pending` before the patch and `Running` after it.
- [ ] Your allocatable arithmetic for your node, with the reserved amounts.

```bash
kubectl get pods -n t15 -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
kubectl exec -n t15 cpu-hog -- sh -c 'cat /sys/fs/cgroup/cpu.max; cat /sys/fs/cgroup/cpu.stat'
kubectl get pod mem-hog -n t15 -o jsonpath='{.status.containerStatuses[0].lastState.terminated}{"\n"}'
kubectl describe node lab-worker | sed -n '/Allocated resources/,/Events/p'
```

### 🎤 Interview drill
1. Requests vs limits: which component uses each, and how?
2. What do QoS classes actually affect?
3. Pods are Pending with "Insufficient cpu" but the nodes sit at 10% CPU. Why, and how do you fix it?
4. Should you set CPU limits?
5. A container was OOMKilled, but `kubectl top` showed it at 60% of its limit. How is that possible?

<details><summary><b>Answer key</b></summary>

1. **Requests** are used by the **scheduler** for bin-packing: the sum of requests must be ≤ allocatable. The kubelet also turns CPU requests into cgroup CPU weight, which is the relative share under contention.

   **Limits** are enforced by the kernel. CPU limits become a CFS quota (throttling); memory limits become a cgroup memory max (OOM kill). If you set only a limit, the request defaults to it.
2. QoS is derived from requests and limits and drives three things:
   - **`oom_score_adj`:** Guaranteed −997, BestEffort 1000, Burstable in between.
   - **Kubelet eviction:** pods using *more than their requests* go first, which by definition includes every BestEffort pod. Then PriorityClass decides, then the amount over requests.
   - **The cgroup hierarchy.**

   QoS isn't stored in the spec, and you can't change it on a running pod.
3. The scheduler counts **requests, not usage**. Inflated requests reserve capacity that nobody uses. Fixes:
   - Right-size requests from real usage, for example from p95 or VPA recommendations.
   - Find and fix the over-requesting workloads (use a namespace report).
   - Add nodes, or let the Cluster Autoscaler do it.
   - Use LimitRange defaults so teams don't guess.
4. **For limits:** they protect neighbours from noisy pods, give predictable performance and fair multi-tenancy, and make capacity planning honest.

   **Against limits:** CFS throttling causes p99 latency spikes even when the node has idle CPU, and the throttling is per 100ms period, so bursty apps suffer.

   A common policy:
   - Always set CPU requests.
   - Set memory limit = memory request.
   - Skip CPU limits for latency-critical services; set them for batch jobs and untrusted tenants.
   - Make runtimes container-aware (`GOMAXPROCS`, JVM `-XX:ActiveProcessorCount`).
5. Possible causes:
   - `kubectl top` samples a window of roughly 15s or more, so short spikes are invisible.
   - It shows the **working set**. The limit applies to total cgroup memory, including tmpfs/`emptyDir: Memory`, kernel memory and child processes.
   - Allocation bursts, such as a GC heap expansion or loading a large file, can happen in milliseconds.

   Look at the `container_memory_working_set_bytes` max over time and at `lastState`, not just the average.

**Eviction order in Part E:** **B → A → E → C → D**. A, B and E exceed their requests. Among those, the lower priority goes first (A, B), and between A and B the larger overage goes first (B is 500Mi over, A is 150Mi over). E is high priority, so it comes after them. C and D are *under* their requests, so they go last; C is ranked before D because it's less far below its request (−200Mi vs −424Mi).

The **kernel OOM killer**, by contrast, picks by `oom_score`, which is usage adjusted by QoS-based `oom_score_adj`. The BestEffort pod A would likely die first there.
</details>

<details><summary><b>💡 Hints</b></summary>

- Burstable `oom_score_adj` is roughly `1000 − (1000 × memoryRequest ÷ nodeMemoryCapacity)`. It's clamped to stay above Guaranteed and below BestEffort.
- cgroup v1 nodes use `/sys/fs/cgroup/cpu/cpu.cfs_quota_us` and `/sys/fs/cgroup/cpu/cpu.stat` instead. Check with `stat -fc %T /sys/fs/cgroup`, which prints `cgroup2fs` on v2.
- `cpu-hog` command: `sh -c 'for i in 1 2; do (while :; do :; done) & done; wait'`
- `mem-hog`:
  ```yaml
  containers:
  - name: stress
    image: polinux/stress
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "250M", "--vm-hang", "1"]
    resources: {requests: {memory: 64Mi}, limits: {memory: 128Mi}}
  ```
</details>

### 🚀 Stretch
**In-place pod resize** (beta and on by default since v1.33; `kubectl` must be v1.32 or newer):
1. Raise pod (a)'s CPU from 200m to 400m **without a restart**. The command assumes pod (a) is named `qos-a` with a container named `app`:
   `kubectl patch pod qos-a -n t15 --subresource resize --patch '{"spec":{"containers":[{"name":"app","resources":{"requests":{"cpu":"400m"},"limits":{"cpu":"400m"}}}]}}'`
2. Verify that `restartCount` is unchanged and `/sys/fs/cgroup/cpu.max` changed.
3. Try a resize that would change the **QoS class** and record the error.
4. Explore `resizePolicy` (`NotRequired` vs `RestartContainer`) for memory.

---

## Task 16 — StatefulSets, DaemonSets, Jobs & CronJobs: Build the Data & Batch Tier

**Level:** 🔴 Expert · **⏱️** 150 min · **Namespace:** `t16`

### 🎯 Scenario
In one bad month at NovaCart:
- Someone ran Redis as a Deployment and lost the session cache on every rollout.
- The log agent didn't run on new nodes.
- A nightly billing job ran **twice concurrently** and double-charged customers.
- A batch job retried a deterministic bug six times, wasting compute.

You will now build the data and batch tier properly, and break each controller on purpose.

### 🧠 You will master
**StatefulSet** identity (name, DNS, storage), ordered operations, partitioned rollouts, forced rollback, PVC retention · **DaemonSet** placement and its automatic tolerations · **Job** indexed completion, `podFailurePolicy`, deadlines, TTL · **CronJob** concurrency, time zones, missed schedules and restore drills.

### 🛠️ Mission

**Part A — StatefulSet: replicated Redis**
1. Create a headless Service `redis-hl` and a 3-replica StatefulSet `redis` (`redis:7.2-alpine`) with a 1Gi `volumeClaimTemplate`. An init container writes the config based on the pod's **ordinal**: ordinal 0 is the primary, and the others add `replicaof redis-0.redis-hl 6379`. The full YAML is in Hints, but try writing it yourself first.
2. **Prove stable identity:**
   - Resolve `redis-0.redis-hl.t16.svc.cluster.local`.
   - `SET` a key on `redis-0` and `GET` it on `redis-2`.
   - `INFO replication` shows 2 connected replicas.
   - Delete `redis-1`. It returns with the same name, PVC and DNS name. Did its IP change?
3. **Scale 3 → 1 → 3.**
   - Which pods are removed first?
   - Are the PVCs kept?
   - Is the data still there after scaling back up?

   Then set `persistentVolumeClaimRetentionPolicy: {whenScaled: Delete, whenDeleted: Retain}` and repeat. What changed?
4. **Partitioned (canary) rollout.** Set `updateStrategy.rollingUpdate.partition: 2` and change the image to `redis:7.4-alpine`.
   - Prove that only `redis-2` was updated.
   - Lower the partition to 0 and note the update order.
5. **Forced rollback:**
   - Push a broken template by appending `--bogus-flag yes` to the `redis-server` command.
   - Once the rollout is stuck, run `kubectl rollout undo statefulset/redis`. Does the broken pod recover by itself?
   - Record what you had to do. The docs call this *forced rollback*.

**Part B — DaemonSet: the node agent**

6. Create DaemonSet `node-agent` (busybox). It prints its node name from the downward API every 30s and mounts `/var/log` read-only. How many pods do you get, and on which nodes? Add a toleration so it also runs on the control plane.
7. Cordon `lab-worker2` and delete its agent pod. It comes back. List the **automatically added tolerations** and explain why a node agent needs each one. Uncordon the node afterwards.
8. Switch the DaemonSet to `nodeSelector: {novacart.io/agent: "true"}`. Then:
   - Label 2 nodes and watch the pods appear only on them.
   - Unlabel one node and watch its pod disappear.
9. Use `rollingUpdate: {maxUnavailable: 0, maxSurge: 1}`, change an env var and watch the surge update.

**Part C — Indexed Job with a failure policy**

10. Create Job `shard-processor` with these settings:
    - `completionMode: Indexed`, `completions: 6`, `parallelism: 3`.
    - Each pod processes shard `$JOB_COMPLETION_INDEX`.
    - `restartPolicy: Never`, `backoffLimit: 3`.
    - `activeDeadlineSeconds: 300`, `ttlSecondsAfterFinished: 600`.

    Run three variants. Delete the Job between runs, because its template is immutable.

    | Variant | Setup | Expected learning |
    |---|---|---|
    | V1 | Index 4 exits `1` (transient error) | Retries until `BackoffLimitExceeded` |
    | V2 | Index 4 exits `42` (fatal), rule `FailJob` on exit code 42 | Fails immediately, reason `PodFailurePolicy` |
    | V3 | No failures, `backoffLimit: 0`, rule `Ignore` on `DisruptionTarget`; drain one pod's node mid-run | The Job **still succeeds** |

    For each variant, record the number of pods created, the final condition and reason, and the duration.

**Part D — CronJob: backups that never overlap, and a real restore**

11. Create PVC `backups` and CronJob `redis-backup` with these settings:
    - Schedule `*/2 * * * *`, `timeZone: "Asia/Kolkata"`.
    - `concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 60`.
    - History limits: `successfulJobsHistoryLimit: 3` and `failedJobsHistoryLimit: 1`.

    The job runs `redis-cli --rdb` against `redis-0` and writes a timestamped dump.
12. **Concurrency experiment.** Set `EXTRA_SLEEP=150` so the runs overlap. Watch the Job list for 8 minutes with each of `Forbid`, `Replace` and `Allow`. With Forbid, was a run **skipped** or did it **start late**? Explain the role of `startingDeadlineSeconds`.
13. Run a backup immediately with `kubectl create job backup-now --from=cronjob/redis-backup`. Then suspend the CronJob for a "maintenance window" and resume it.
14. **Restore drill:** start a fresh Redis pod from the newest dump and prove its `DBSIZE` matches the primary. A backup you haven't restored isn't a backup.

**Part E — Update strategies and creation order**

15. **OnDelete:** change `redis` to `updateStrategy: {type: OnDelete}`, then change the image. Prove that nothing updates until you delete each pod yourself. Explain when OnDelete is safer than a partition for a database.
16. **Parallel vs OrderedReady:** create a second StatefulSet, `cache` (3 replicas, no data), with `podManagementPolicy: Parallel`. Compare its creation order and time to Ready with `redis`. Explain why ordered creation matters when a primary has to be ready before its replicas start.
17. **Job restart policies:** repeat variant V1 with `restartPolicy: OnFailure` instead of `Never`. Record whether the failing pod is restarted in place (same name, rising `restartCount`) or replaced by a new Pod for each attempt. Explain the trade-off for debugging.

### 💥 Break it
- Try changing the StatefulSet's `volumeClaimTemplates` size from 1Gi to 2Gi. Read the error, then write the **real-world procedure** for growing StatefulSet volumes.
- Delete the headless Service while Redis runs, then delete `redis-2`. Can the new `redis-2` find its primary? Restore the Service.
- Paper exercise: a CronJob `0 9 * * *` without `timeZone` runs at 14:30 IST. Why?

### ✅ Prove it
- [ ] `INFO replication` showing `role:master` and `connected_slaves:2`; a key written on `redis-0` and read on `redis-2`.
- [ ] Scale-down and scale-up evidence under both retention policies.
- [ ] Partition evidence: only `redis-2` on 7.4 (`-L controller-revision-hash`).
- [ ] Forced-rollback observation and fix.
- [ ] DaemonSet: control-plane coverage, the auto-tolerations table, label-driven placement.
- [ ] The Job variants table (V1–V3).
- [ ] CronJob observations for Forbid, Replace and Allow, a manual run, and a restore with matching `DBSIZE`.
- [ ] OnDelete: the old image stayed in place until you deleted each pod, in the order you chose.
- [ ] `Parallel` vs `OrderedReady`: the creation timeline for `cache` and `redis`.
- [ ] The `OnFailure` run: whether the pod restarted in place or was replaced.

```bash
kubectl exec -n t16 redis-0 -- redis-cli INFO replication | head -4
kubectl get pods -n t16 -l app=redis -L controller-revision-hash
kubectl get job shard-processor -n t16 -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
kubectl get pods -n t16 -l job-name=shard-processor -L batch.kubernetes.io/job-completion-index
kubectl get jobs -n t16 --sort-by=.metadata.creationTimestamp -w
```

### 🎤 Interview drill
1. When do you choose a StatefulSet over a Deployment? What exactly is "stable"?
2. Why does a StatefulSet need a headless Service?
3. How do you grow the volumes of a running StatefulSet?
4. How do you run a DaemonSet on control-plane nodes? Why do DaemonSet pods survive a cordon?
5. A Job retries a deterministic failure 6 times. How do you stop the waste?
6. A CronJob ran twice, or didn't run at all. What are the possible causes?
7. What does `podManagementPolicy: Parallel` change, and what doesn't it change?

<details><summary><b>Answer key</b></summary>

1. Choose a StatefulSet when each pod needs a **stable identity**:
   - A stable name (`redis-0`).
   - A stable DNS record (`redis-0.redis-hl.<ns>.svc`).
   - **Its own PVC** (`data-redis-0`) that follows it across reschedules.
   - Ordered deploy, scale and update.

   The **IP is not stable**. Deployment pods are interchangeable, and all replicas would fight over a single RWO claim.
2. A headless Service (`clusterIP: None`) is the "governing service" named in `spec.serviceName`. It creates per-pod DNS records and lets members discover each other, which replication and quorum depend on. You must create it yourself; the StatefulSet controller won't. By default, only Ready pods get DNS records; for peer bootstrapping, use `publishNotReadyAddresses: true`.
3. `volumeClaimTemplates` is effectively immutable. The procedure:
   1. Confirm the StorageClass has `allowVolumeExpansion: true`.
   2. Patch **each PVC**'s size and wait for the resize to finish.
   3. Run `kubectl delete sts redis --cascade=orphan`; the pods keep running.
   4. Re-apply the StatefulSet with the new template size.
4. Add a toleration for `node-role.kubernetes.io/control-plane:NoSchedule`. The DaemonSet controller automatically adds tolerations for `not-ready`/`unreachable` (NoExecute, kept forever), `disk-`/`memory-`/`pid-pressure`, `unschedulable` and, for hostNetwork pods, `network-unavailable`. Node agents must keep running exactly when a node is sick or being drained. That's also why `kubectl drain` needs `--ignore-daemonsets`.
5. Use `podFailurePolicy`:
   - `FailJob` for known-fatal exit codes.
   - `Ignore` for `DisruptionTarget`, so infrastructure evictions don't burn retries.
   - `backoffLimitPerIndex` for Indexed Jobs.
   - `activeDeadlineSeconds` as a hard cap.

   Teach the app to use distinct exit codes for retryable and fatal errors.
6. **Ran twice:**
   - `Allow` with runs longer than the interval.
   - A manual and a scheduled run overlapping.
   - Job-level retries after partial work.
   - The controller guarantees only "approximately once".

   So **make jobs idempotent**.

   **Didn't run:**
   - The CronJob is suspended.
   - `Forbid` with a previous run still going.
   - The controller was down or slow, and `startingDeadlineSeconds` expired.
   - More than 100 missed schedules, after which the controller stops and logs an error.
   - A time-zone mistake: without `timeZone`, the schedule follows kube-controller-manager's zone, usually UTC.
   - History limits hid the failed jobs.

7. It changes how pods are created and removed when you scale: they start or stop together, without waiting for each one to be Ready. It doesn't speed up rolling updates, which still happen one pod at a time by default. `OnDelete` is a different knob: it switches off automatic updates, so each pod is replaced only when you delete it.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
apiVersion: v1
kind: Service
metadata: {name: redis-hl, namespace: t16}
spec:
  clusterIP: None
  selector: {app: redis}
  ports: [{name: redis, port: 6379}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: redis, namespace: t16}
spec:
  serviceName: redis-hl
  replicas: 3
  selector: {matchLabels: {app: redis}}
  template:
    metadata: {labels: {app: redis}}
    spec:
      initContainers:
      - name: config
        image: redis:7.2-alpine
        command: ["sh", "-c"]
        args:
        - |
          ORD=${HOSTNAME##*-}
          printf 'dir /data\nappendonly yes\n' > /conf/redis.conf
          [ "$ORD" != "0" ] && echo "replicaof redis-0.redis-hl 6379" >> /conf/redis.conf
          cat /conf/redis.conf
        volumeMounts: [{name: conf, mountPath: /conf}]
      containers:
      - name: redis
        image: redis:7.2-alpine
        command: ["redis-server", "/conf/redis.conf"]
        ports: [{containerPort: 6379, name: redis}]
        readinessProbe:
          exec: {command: ["redis-cli", "ping"]}
          periodSeconds: 5
        volumeMounts:
        - {name: data, mountPath: /data}
        - {name: conf, mountPath: /conf}
      volumes:
      - {name: conf, emptyDir: {}}
  volumeClaimTemplates:
  - metadata: {name: data}
    spec:
      accessModes: [ReadWriteOnce]
      resources: {requests: {storage: 1Gi}}
```

Job (V2 shown; change `FAIL_CODE`, `FAIL_INDEX` and `backoffLimit` for the other variants):
```yaml
apiVersion: batch/v1
kind: Job
metadata: {name: shard-processor, namespace: t16}
spec:
  completionMode: Indexed
  completions: 6
  parallelism: 3
  backoffLimit: 3
  activeDeadlineSeconds: 300
  ttlSecondsAfterFinished: 600
  podFailurePolicy:
    rules:
    - action: FailJob
      onExitCodes: {containerName: main, operator: In, values: [42]}
    - action: Ignore
      onPodConditions: [{type: DisruptionTarget}]
  template:
    spec:
      restartPolicy: Never          # required when using podFailurePolicy
      containers:
      - name: main
        image: busybox:1.36
        env: [{name: FAIL_INDEX, value: "4"}, {name: FAIL_CODE, value: "42"}]
        command: ["sh", "-c"]
        args:
        - |
          echo "processing shard $JOB_COMPLETION_INDEX on $HOSTNAME"; sleep 15
          [ "$JOB_COMPLETION_INDEX" = "$FAIL_INDEX" ] && { echo "shard failed" >&2; exit "$FAIL_CODE"; }
          echo "shard $JOB_COMPLETION_INDEX done"
```
- V3 mid-run drain: `kubectl drain <node> --pod-selector=job-name=shard-processor --ignore-daemonsets --delete-emptydir-data`, then `kubectl uncordon <node>`.
- Backup command: `redis-cli -h redis-0.redis-hl --rdb /backup/dump-$(date +%Y%m%d-%H%M%S).rdb`
- Restore: copy the newest dump to `/data/dump.rdb` in a fresh `redis:7.2-alpine` pod, start it with `redis-server --dir /data --dbfilename dump.rdb --appendonly no`, then run `redis-cli DBSIZE`.
</details>

### 🚀 Stretch
Re-run the Job with `backoffLimitPerIndex: 1` and `maxFailedIndexes: 2` (GA in v1.33):
1. Index 4 fails, but **every other shard still completes**.
2. The Job ends with `.status.failedIndexes: "4"`.

Then write a one-liner that re-submits **only the failed shards**. This is how real data pipelines avoid reprocessing everything.

---

## Task 17 — RBAC & Security: Least Privilege for Humans and Robots

**Level:** 🔴 Expert · **⏱️** 120 min · **Namespaces:** `t17-dev`, `t17-prod`

### 🎯 Scenario
Three findings from NovaCart's last security review:
1. The CI pipeline used a **cluster-admin kubeconfig**, which leaked in a build log.
2. A contractor who left months ago **still had access**.
3. A developer with "only create pods" permission read the **payment secrets**.

You'll reproduce all three, then design access that a security auditor would sign off on.

### 🧠 You will master
AuthN vs authZ (Kubernetes has no User objects) · the CSR API for client certificates · Role/ClusterRole × RoleBinding/ClusterRoleBinding combinations · impersonation and `auth can-i` · `resourceNames` limits · aggregated ClusterRoles for CRDs · **escalation paths** · RBAC's built-in escalation prevention · why certificates can't be revoked · `system:masters`.

### 🛠️ Mission

**Part A — A human user via the CSR API**
1. Create a key and CSR for `priya` with the subject `/CN=priya/O=novacart:developers`. Submit a `CertificateSigningRequest` using signer `kubernetes.io/kube-apiserver-client` and `expirationSeconds: 86400`. Approve it, extract the certificate and add a kubeconfig context `priya@lab`.
2. Bind the **group** `novacart:developers` with two RoleBindings:
   - ClusterRole `edit` in `t17-dev`.
   - ClusterRole `view` in `t17-prod`.

   Why RoleBindings and not ClusterRoleBindings?
3. As priya:
   - Run `kubectl auth whoami`.
   - Create a Deployment in dev; this should succeed.
   - Scale something in prod; this should be denied.
   - Read secrets in prod; this should be denied. Why does `view` deliberately exclude secrets?

   From your admin context, run `kubectl auth can-i --list` as priya. Why do you also need `--as-group`?

**Part B — A robot with least privilege**

4. Create Deployments `web` and `api` in `t17-dev` and a ServiceAccount `deployer`. Write a Role that lets `deployer`:
   - `get`/`list`/`watch`/`patch` **only** the Deployment `web`.
   - Read pods.

   Nothing else.
5. Mint a **1-hour** token (`kubectl create token deployer --duration=1h`) and build `deployer.kubeconfig` from it. Prove:
   - `kubectl set image` and `kubectl rollout status` on `web` both **work**.
   - The same commands on `api` are **denied**.
   - `get secrets` is **denied**.
   - `delete deploy web` is **denied**.

**Part C — Aggregated ClusterRoles for your CRDs**

6. Create the small CRD `backups.ops.novacart.io` (see Hints). As priya, try to create a `Backup` in `t17-dev`; it's denied, because `edit` doesn't know your CRD.
7. Create ClusterRole `backup-editor` with the label `rbac.authorization.k8s.io/aggregate-to-edit: "true"`. Prove that priya can now create Backups, and that the rule appeared **inside** `clusterrole/edit`.

**Part D — Think like an attacker**

8. Simulate a careless setup:
   - ServiceAccount `ci-admin` in `t17-dev`, bound to `cluster-admin`.
   - ServiceAccount `junior`, whose Role allows only `create pods` and `get pods/log`.

   As junior, create a pod that runs as `ci-admin` and prints its token. Read the log, then use the stolen token to **list secrets in every namespace**. Write 3 mitigations.
9. Give `junior` permission to create Roles and RoleBindings in `t17-dev`. Then:
   - (a) Create a Role granting `get secrets`.
   - (b) Bind yourself to ClusterRole `admin`.

   Both are denied. Explain RBAC's escalation prevention and the 3 dangerous verbs that bypass it.
10. Write a list of **"permissions that are secretly admin"**. Aim for at least 8.

**Part E — Offboarding: the uncomfortable truth**

11. Priya leaves. Delete every binding that names *her*; you'll find there are none, because her access came through the **group**. Prove her certificate still works. List your options and their costs.
12. Run `kubectl auth whoami` with your own admin context. Are you in `system:masters` or `kubeadm:cluster-admins`? Why did kubeadm v1.29+ split `admin.conf` and `super-admin.conf`?

**Part F — Audit and guardrails**

13. **Who can do this?** Install a `who-can` RBAC lookup plugin (for example from krew). Run `kubectl who-can create pods -n t17-dev` and `kubectl who-can get secrets -n t17-prod`. Find every subject that can create pods in dev, and explain why "can create pods" is an escalation path (see Part D).
14. **Anonymous access:** call the API server with no credentials: `kubectl get --raw /version`, then `curl -sk https://<apiserver>/api/v1/namespaces/t17-prod/secrets`. Explain the two different answers, using the `system:anonymous` user and the `system:public-info-viewer` role. Then write the kube-apiserver flag that turns anonymous access off, and describe what it would break.
15. **Admission guardrails:** write a `ValidatingAdmissionPolicy` that rejects any Deployment in `t17-prod` without an `owner` label, and bind it to that namespace with a `ValidatingAdmissionPolicyBinding`. Show the rejection message, add the label, and show the Deployment is accepted. Explain what RBAC can't check that an admission policy can.

### 💥 Break it
- "Accidentally" create a **ClusterRoleBinding** of `edit` to `novacart:developers`. Now priya can delete pods in `kube-system`. Find the offending binding with a jq one-liner, as you would during an audit.
- Open `kubectl exec -it` as priya into a pod, then delete her bindings. **Is the open session terminated?** What does that mean for incident response?

### ✅ Prove it
- [ ] `kubectl auth whoami` as priya shows her group, plus the dev-allowed and prod-denied evidence.
- [ ] `deployer` can roll out `web` and nothing else, shown with a can-i matrix.
- [ ] The `backups` rule visible inside `clusterrole/edit`.
- [ ] Token theft via `create pods`, reproduced, with 3 mitigations.
- [ ] Both escalation attempts denied (`attempting to grant RBAC permissions not currently held`).
- [ ] An offboarding write-up: why removing user bindings wasn't enough.
- [ ] The `who-can` output for `create pods` and `get secrets`, with any subjects you didn't expect.
- [ ] Anonymous `/version` (200) vs `secrets` (403), and the reason for each.
- [ ] The admission rejection message, then the accepted Deployment after you add the label.

```bash
kubectl --context priya@lab auth whoami
kubectl auth can-i --list -n t17-prod --as priya --as-group novacart:developers
kubectl --kubeconfig deployer.kubeconfig set image deploy/web web=nginx:1.27-alpine
kubectl get clusterrole edit -o yaml | grep -B2 -A6 backups
kubectl get rolebindings,clusterrolebindings -A -o json | jq -r '.items[]
  | select(any(.subjects[]?; .name=="novacart:developers"))
  | "\(.kind) \(.metadata.namespace // "-") \(.metadata.name) -> \(.roleRef.name)"'
```

### 🎤 Interview drill
1. How does Kubernetes authenticate users? Is there a User object?
2. Role, ClusterRole, RoleBinding, ClusterRoleBinding: why would you bind a ClusterRole with a RoleBinding?
3. A developer has only `create pods` in a namespace. What can they actually do?
4. How do you revoke a user's access? What if they use a client certificate?
5. How do you give CI/CD access to a cluster securely?
6. What stops a user from granting themselves more permissions?

<details><summary><b>Answer key</b></summary>

1. There are no User objects. Authentication methods are X.509 client certificates (CN = user, O = groups), bearer tokens (ServiceAccount tokens, OIDC ID tokens), an authenticating proxy, or a webhook. The API server trusts the asserted identity, and RBAC then authorizes the request. ServiceAccounts are the only identities that exist as API objects.
2. A **Role** holds namespaced rules. A **ClusterRole** holds cluster-scoped or non-resource rules, *or* serves as a reusable template. A **RoleBinding** grants permissions inside one namespace and may reference a ClusterRole, so you define `edit` once and grant it per namespace. A **ClusterRoleBinding** grants permissions everywhere, so use it rarely.
3. Effectively, they are namespace admin:
   - Run pods as **any ServiceAccount** in the namespace, and steal its token and privileges.
   - **Mount any Secret** in the namespace.
   - If Pod Security allows it, use hostPath or privileged containers and take over the node.

   Mitigations:
   - Pod Security `restricted`.
   - A policy engine that restricts `serviceAccountName` and volume types.
   - No powerful ServiceAccounts in shared namespaces.
4. Remove the bindings for the user **and their groups**. Client certificates **can't be revoked**: kube-apiserver has no CRL/OCSP, and the group is baked into the certificate. Your options are to wait for expiry (so issue short-lived certificates), remove the group bindings (which affects everyone in the group), or rotate the CA (painful).

   For humans, use **OIDC/SSO** with short-lived tokens and IdP group membership. Keep client certificates for break-glass only. Open exec sessions and watches survive revocation until they close.
5. Use a dedicated ServiceAccount per pipeline and environment, with a least-privilege Role and **short-lived** tokens (TokenRequest). Better still, use OIDC federation from the CI system, or a GitOps pull model where CI holds **no** cluster credentials at all. Never use cluster-admin or long-lived token Secrets. Audit everything.
6. RBAC escalation prevention: you can create or update a Role only with permissions you **already hold**, unless you have the `escalate` verb. You can bind only roles whose permissions you hold, unless you have `bind`. `impersonate` lets you act as anyone. Treat these three verbs as cluster-admin.

**Secretly admin:**
- `create pods` (and Deployments, Jobs and so on) in privileged namespaces.
- `get`/`list`/`watch` secrets.
- `create pods/exec` or `pods/attach`.
- `impersonate`.
- `escalate` / `bind`.
- `create serviceaccounts/token`.
- `nodes/proxy`.
- `patch` on namespaces, which lets you relax Pod Security labels.
- `update` on mutating or validating webhook configurations.
- `approve` on CSRs plus `sign` on a signer.
- Writes to `persistentvolumes` with a hostPath.
</details>

<details><summary><b>💡 Hints</b></summary>

```bash
openssl genrsa -out priya.key 2048
openssl req -new -key priya.key -out priya.csr -subj "/CN=priya/O=novacart:developers"
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata: {name: priya}
spec:
  request: $(base64 -w0 < priya.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
EOF
kubectl certificate approve priya
kubectl get csr priya -o jsonpath='{.status.certificate}' | base64 -d > priya.crt
kubectl config set-credentials priya --client-key=priya.key --client-certificate=priya.crt --embed-certs=true
kubectl config set-context priya@lab --cluster=kind-lab --user=priya --namespace=t17-dev
```

Token-only kubeconfig. Use a *separate* file so your admin client certificate isn't sent along with it:
```bash
TOKEN=$(kubectl create token deployer -n t17-dev --duration=1h)
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
kubectl config view --raw --minify -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d > ca.crt
K="--kubeconfig=deployer.kubeconfig"
kubectl config $K set-cluster lab --server="$SERVER" --certificate-authority=ca.crt --embed-certs=true
kubectl config $K set-credentials deployer --token="$TOKEN"
kubectl config $K set-context deployer --cluster=lab --user=deployer --namespace=t17-dev
kubectl config $K use-context deployer
```

- **`resourceNames` gotcha:** it can't restrict `create` (the name isn't known yet). For `list`/`watch`, the client must send `fieldSelector=metadata.name=<name>`, which `kubectl rollout status` does.
- Use the stolen token with curl, not kubectl, to avoid sending your admin certificate too:
  `curl -s --cacert ca.crt -H "Authorization: Bearer $STOLEN" "$SERVER/api/v1/secrets" | jq -r '.items[].metadata.name' | head`
- Minimal CRD:
  ```yaml
  apiVersion: apiextensions.k8s.io/v1
  kind: CustomResourceDefinition
  metadata: {name: backups.ops.novacart.io}
  spec:
    group: ops.novacart.io
    scope: Namespaced
    names: {plural: backups, singular: backup, kind: Backup}
    versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties: {schedule: {type: string}}
  ```

**ValidatingAdmissionPolicy (CEL) for the owner label:**
```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata: {name: require-owner-label}
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: ["apps"]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["deployments"]
  validations:
  - expression: "has(object.metadata.labels) && 'owner' in object.metadata.labels"
    message: "Deployments in this namespace must carry an owner label."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata: {name: require-owner-label}
spec:
  policyName: require-owner-label
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels: {kubernetes.io/metadata.name: t17-prod}
```
</details>

### 🚀 Stretch
**Audit logging: who read the secrets?**
1. Write an audit `Policy` with these levels:
   - `None` for noisy reads such as `events`.
   - `Metadata` for `secrets` and `configmaps`.
   - `RequestResponse` for `rbac.authorization.k8s.io`.
   - `Metadata` as the default.
2. Copy it to `/etc/kubernetes/pki/audit-policy.yaml` on the control-plane node.
3. Add `--audit-policy-file=/etc/kubernetes/pki/audit-policy.yaml` and `--audit-log-path=-` to the API server; the `-` sends audit events to stdout. Back up the manifest first.
4. Re-run the Part D token theft.
5. Find the audit event that shows the `ci-admin` ServiceAccount listing secrets, using `kubectl logs -n kube-system kube-apiserver-lab-control-plane | grep '"resource":"secrets"' | jq …`.

---

## Task 18 — Monitoring & Logging: Debug Without SSH

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespace:** `t18`

### 🎯 Scenario
It's 2 AM and you're on call. Grafana is down, and you have **no SSH** to the nodes, only `kubectl`. Seven NovaCart workloads are misbehaving. You'll learn every built-in signal Kubernetes offers, then use them on a set of planted faults against the clock.

### 🧠 You will master
The resource metrics pipeline (cAdvisor → kubelet → metrics-server → Metrics API → `kubectl top`/HPA) · working set vs RSS vs cache · kubelet Summary and cAdvisor endpoints · every important `kubectl logs` flag · where logs live on the node, their format and rotation · kubelet and runtime logs (`journalctl`, `crictl`) · why `kubectl logs` isn't a logging strategy · events (dedup, TTL, `kubectl events`) · a repeatable triage method.

### 🛠️ Mission

**Part A — Metrics without Prometheus**
1. **Draw** the resource-metrics pipeline. Then query every layer:
   - `kubectl top nodes`, then `kubectl top pods -A --containers --sort-by=memory`.
   - The Metrics API, raw: `kubectl get --raw /apis/metrics.k8s.io/v1beta1/namespaces/kube-system/pods | jq '.items[0]'`.
   - The kubelet Summary API: `/api/v1/nodes/lab-worker/proxy/stats/summary`. Extract each pod's CPU nanocores and working-set bytes with jq.
   - The kubelet's cAdvisor endpoint: `/api/v1/nodes/lab-worker/proxy/metrics/cadvisor`. Find `container_memory_working_set_bytes` and `container_cpu_cfs_throttled_periods_total`.
2. Explain these in your journal:
   - Working set vs RSS vs page cache.
   - Why `kubectl top` differs from `free` on a node.
   - Why metrics-server is **not** a monitoring system: it keeps no history and only the latest scrape.
   - Why you still need kube-state-metrics and node-exporter in production: metrics-server reports current CPU and memory only, not object state (replica counts, pod phases) or host metrics.

**Part B — Logs in depth**

3. Deploy `chatty` (busybox, 2 replicas). It logs an incrementing counter every 100ms to stdout, and every 10th line to stderr. Practise:
   - `--since=2m`, `--tail=20`, `--timestamps`, `-f`.
   - `-l app=chatty --prefix --max-log-requests=10`.
   - `--all-containers`, `--previous`.
4. On the node (`docker exec -it lab-worker bash`), find:
   - The pod log files under `/var/log/pods/t18_<pod>_<uid>/<container>/`.
   - Their symlinks in `/var/log/containers/`.

   Explain every field of one raw CRI log line: `<timestamp> <stream> <P|F> <message>`. Then read the logs that `kubectl logs` can't show you: the kubelet's own log (`journalctl -u kubelet`, or on kind `docker exec lab-worker journalctl -u kubelet --no-pager | tail -50`) and the container runtime's view (`crictl ps -a`). Name two situations where you need them.
5. **Rotation:** run pod `flood`, which writes about 50 MB of logs quickly (see Hints). Compare `kubectl logs flood | wc -c` with the files on the node. Read the kubelet's `containerLogMaxSize` and `containerLogMaxFiles` from its `configz` endpoint. Prove that `kubectl logs` only returns the **current** file. What happens to all of these logs when the pod is deleted?

**Part C — Events**

6. Use `kubectl events -n t18 --types=Warning` and `kubectl events --for pod/<name>`.
   - Find an event with `count > 1` and explain deduplication.
   - How long do events live (`--event-ttl`)? Where are they stored, and why does that matter at scale?

**Part D — The 2 AM drill**

7. Apply the **planted faults** manifest from the collapsed block below **without reading it**. Ideally a friend applies it for you. Start a 30-minute timer.

   For each of the 7 workloads, fill in this table, then fix each one and verify the fix:

   | Workload | Symptom (`kubectl get`) | Signal that proved the root cause | Root cause | Fix |
   |---|---|---|---|---|
   | | | | | |

<details><summary><b>⚠️ Planted faults manifest (apply without reading!)</b></summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: pay-worker, namespace: t18}
spec:
  replicas: 1
  selector: {matchLabels: {app: pay-worker}}
  template:
    metadata: {labels: {app: pay-worker}}
    spec:
      containers:
      - name: app
        image: polinux/stress
        command: ["stress"]
        args: ["--vm", "1", "--vm-bytes", "250M", "--vm-hang", "1"]
        resources: {limits: {memory: 100Mi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: pricing, namespace: t18}
spec:
  replicas: 1
  selector: {matchLabels: {app: pricing}}
  template:
    metadata: {labels: {app: pricing}}
    spec:
      containers:
      - name: app
        image: nginx:1.27-alpine
        env:
        - name: CURRENCY
          valueFrom: {configMapKeyRef: {name: pricing-config, key: currency}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: catalog, namespace: t18}
spec:
  replicas: 1
  selector: {matchLabels: {app: catalog}}
  template:
    metadata: {labels: {app: catalog}}
    spec:
      containers:
      - {name: app, image: "nginx:1.27-alpinee"}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: recommender, namespace: t18}
spec:
  replicas: 1
  selector: {matchLabels: {app: recommender}}
  template:
    metadata: {labels: {app: recommender}}
    spec:
      containers:
      - name: app
        image: nginx:1.27-alpine
        resources: {requests: {memory: 200Gi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: search, namespace: t18}
spec:
  replicas: 1
  selector: {matchLabels: {app: search}}
  template:
    metadata: {labels: {app: search}}
    spec:
      containers:
      - name: app
        image: nginx:1.27-alpine
        readinessProbe: {httpGet: {path: /, port: 8080}, periodSeconds: 5}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: reports, namespace: t18}
spec:
  replicas: 1
  selector: {matchLabels: {app: reports}}
  template:
    metadata: {labels: {app: reports}}
    spec:
      containers:
      - name: app
        image: busybox:1.36
        command: ["sh", "-c"]
        args:
        - |
          while true; do
            s=$(date +%s); i=0
            while [ $i -lt 300000 ]; do i=$((i+1)); done
            echo "report batch took $(( $(date +%s) - s ))s"
          done
        resources: {requests: {cpu: 20m}, limits: {cpu: 20m}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: notifier, namespace: t18}
spec:
  replicas: 1
  selector: {matchLabels: {app: notifier}}
  template:
    metadata: {labels: {app: notifier}}
    spec:
      containers:
      - name: app
        image: busybox:1.36
        command: ["sh", "-c", "echo 'notifier v2.3 starting'; sleep 2; echo 'FATAL: env SMTP_PASSWORD not set' >&2; exit 3"]
```
The complaint about `reports` is: *"batches are 20× slower than in staging"*.
</details>

### 💥 Break it
- Scale metrics-server to 0 and run `kubectl top pods`, then `kubectl describe hpa` for any HPA. Which `APIService` reports unavailable? Restore metrics-server.

### ✅ Prove it
- [ ] Your pipeline diagram, plus output from all 4 metric layers.
- [ ] One raw CRI log line, annotated.
- [ ] Rotation evidence: node file sizes vs `kubectl logs | wc -c`, plus the kubelet `configz` values.
- [ ] The completed 7-row triage table, with all workloads fixed and the time you took.
- [ ] Your personal **"10 commands at 2 AM"** cheat sheet.
- [ ] A kubelet log excerpt from the node, and one `crictl ps -a` listing, with the situations where each one helps.

```bash
kubectl get --raw /api/v1/nodes/lab-worker/proxy/stats/summary \
  | jq '.pods[] | {pod: .podRef.name, cpuNano: .cpu.usageNanoCores, wsBytes: .memory.workingSetBytes}' | head -40
kubectl get --raw /api/v1/nodes/lab-worker/proxy/configz | jq '.kubeletconfig | {containerLogMaxSize, containerLogMaxFiles}'
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl get pods -n t18 -o wide; kubectl events -n t18 --types=Warning
```

### 🎤 Interview drill
1. How does `kubectl top` work? Why might it say `Metrics API not available`?
2. Where do container logs go, and what happens on rotation and on pod deletion?
3. A pod is in CrashLoopBackOff and `kubectl logs` shows nothing useful. What next?
4. Why do you need a logging stack if `kubectl logs` exists?
5. Events vs logs: what's the difference, and how long do events live?

<details><summary><b>Answer key</b></summary>

1. cAdvisor, inside the kubelet, collects container stats, and the kubelet exposes them. metrics-server scrapes every kubelet (about every 15s) and keeps **only the latest** sample in memory. It serves the aggregated API `metrics.k8s.io`, which `kubectl top`, the HPA and VPA consume.

   "Not available" usually means one of these:
   - metrics-server isn't installed or isn't ready.
   - The `APIService` is unavailable.
   - The kubelet TLS or certificate configuration is wrong (labs use `--kubelet-insecure-tls`).
2. The app writes to stdout/stderr. The container runtime writes CRI-format files under `/var/log/pods/…`, symlinked from `/var/log/containers/`. The kubelet rotates them, by default at `containerLogMaxSize: 10Mi` with 5 files kept. `kubectl logs` streams the **current** file through the kubelet. Everything is **deleted with the pod**, and `--previous` keeps only the last terminated instance.
3. Work through these in order:
   1. `kubectl logs --previous`.
   2. `kubectl describe pod`: the Last State's exit code and reason, and the events. Common exit codes:
      - 137: SIGKILL or OOM.
      - 1 or 2: an application error.
      - 126 or 127: the command isn't executable or wasn't found.
      - 139: a segfault.
   3. Check the command, args, env, config mounts, and whether a liveness probe is killing it.
   4. Reproduce it with `kubectl debug <pod> -it --copy-to=dbg --container=app -- sh`, or override the command with `sleep infinity` and run the binary by hand.
4. Logs vanish on rotation, pod deletion, eviction and node loss. `kubectl logs` has no cross-pod or time-range search, no retention for compliance, no alerting and no correlation, and it adds load on the kubelet and API server.

   Use a node-level agent DaemonSet (Fluent Bit, Grafana Alloy, Vector) that ships to a central store (Loki, Elasticsearch, a cloud service).
5. **Events** are records about Kubernetes objects written by controllers and the kubelet: scheduling, pulls, kills, probe failures. They're stored in etcd, deduplicated, and kept **1 hour** by default. **Logs** are application output. Ship events to your log store with an event exporter if you need history.

**Planted faults (spoilers):**

| Workload | Root cause |
|---|---|
| `pay-worker` | OOMKilled: a 250M allocation under a 100Mi limit |
| `pricing` | CreateContainerConfigError: ConfigMap `pricing-config` is missing |
| `catalog` | ImagePullBackOff: image tag typo |
| `recommender` | Pending: requests 200Gi of memory |
| `search` | Running 0/1: readiness probe on port 8080, but nginx listens on 80 |
| `reports` | CPU-throttled at a 20m limit; seen in `kubectl top` and the cAdvisor throttling metrics |
| `notifier` | CrashLoopBackOff with exit code 3; the cause is only visible via `kubectl logs --previous` |
</details>

<details><summary><b>💡 Hints</b></summary>

- `chatty` args: `i=0; while true; do i=$((i+1)); echo "tick $i"; [ $((i % 10)) -eq 0 ] && echo "warn $i" >&2; sleep 0.1; done`
- `flood` args: `pad=$(head -c 80 /dev/zero | tr '\0' x); i=0; while [ $i -lt 600000 ]; do echo "line $i $pad"; i=$((i+1)); done; sleep 3600`
- Throttling for one pod: `kubectl get --raw /api/v1/nodes/<node>/proxy/metrics/cadvisor | grep container_cpu_cfs_throttled_periods_total | grep reports`
</details>

### 🚀 Stretch
Preview of Task 36:
1. Install Fluent Bit with Helm: `helm repo add fluent https://fluent.github.io/helm-charts`, then install `fluent/fluent-bit` into namespace `logging`.
2. Configure its output as `stdout` with `Format json_lines`, keeping the default `kubernetes` filter.
3. Find an **enriched** record for `chatty`, with pod, namespace and labels added.
4. Delete `notifier` and prove its FATAL line still exists in the agent's output. That's why node agents exist.

---

# Part II — Advanced & Cluster Administration

> 🧑‍🏫 **Tutor's note:** Part I taught you how Kubernetes *behaves*. Part II teaches you to *run* it for many teams: placement, isolation, identity, tenancy, maintenance, upgrades, extension and delivery. These are the tasks that separate "I deploy to Kubernetes" from "I operate Kubernetes", which is exactly what senior interviews probe.

---

## Task 24 — Pod Scheduling: Placement Design for a Payments Platform

**Level:** 🔴 Expert · **⏱️** 100 min · **Namespace:** `t24`

### 🎯 Scenario
NovaCart's PCI auditor requires payment workloads to run on **dedicated nodes**, isolated from everything else, with **no single point of failure**. Meanwhile, the frontend must spread evenly across 3 zones so a zone outage costs at most a third of capacity. And on-call wants to know why pods on a dead node took 5+ minutes to come back.

### 🧠 You will master
Taints/tolerations vs node affinity (and why dedicated nodes need **both**) · required vs preferred rules · pod (anti-)affinity · topology spread constraints, including the `nodeTaintsPolicy` trap · `NoExecute` and `tolerationSeconds` · default not-ready/unreachable tolerations · how to read `FailedScheduling` messages · the scheduler's filter→score pipeline.

### 🛠️ Mission

**Setup**
```bash
kubectl label node lab-worker  topology.kubernetes.io/zone=zone-a
kubectl label node lab-worker2 topology.kubernetes.io/zone=zone-b
kubectl label node lab-worker3 topology.kubernetes.io/zone=zone-c dedicated=payments
kubectl taint node lab-worker3 dedicated=payments:NoSchedule
```

**Part A — Dedicated payment nodes**
1. Deploy `payments` (2 replicas, `nginx:1.27-alpine`) with three rules:
   - A toleration for the taint.
   - **Required** node affinity to `dedicated=payments`.
   - **Required** pod anti-affinity on `kubernetes.io/hostname`.
2. One pod stays Pending. Decode the `FailedScheduling` message **clause by clause**: which nodes were rejected, and by which rule? Run `kubectl describe node` on the rejected nodes and compare their taints and allocated resources with what the message says.
3. Prove why you need both a taint *and* affinity:
   - Remove the affinity but keep the toleration. Where can payments pods land now?
   - Deploy an unrelated pod without the toleration. Can it land on `lab-worker3`?
4. With only one dedicated node in the lab, make the Deployment fully schedulable by switching to **preferred** anti-affinity. Then write the *production* design: how many dedicated nodes, in which zones, and with which rules.

**Part B — Zone spreading and the `nodeTaintsPolicy` trap**

5. Deploy `frontend` (6 replicas) with a topology spread constraint: zone, `maxSkew: 1`, `whenUnsatisfiable: DoNotSchedule`. **Predict** the distribution before applying. You'll probably get **only 2 Running and 4 Pending**. Explain why: which zone is counted, and with how many pods?
6. Fix it with `nodeTaintsPolicy: Honor`. Verify 3+3 across zone-a and zone-b.
7. Change it to `whenUnsatisfiable: ScheduleAnyway` (without the fix) and compare. When would you pick each mode? Also read the `minDomains` and `matchLabelKeys` fields in the docs. Explain what `minDomains` does when there are fewer zones than the number you set, and why `matchLabelKeys: [pod-template-hash]` lets each rollout balance on its own.

**Part C — NoExecute and failover timing**

8. Deploy `batch-worker` (2 replicas) with a toleration `maintenance=planned:NoExecute` and `tolerationSeconds: 60`. Then taint `lab-worker` with `maintenance=planned:NoExecute` and record timestamps:
   - Which pods are evicted **immediately**?
   - Which pods are evicted after 60s?
   - Where do the replacement batch-worker pods land? Can they **bounce back onto the tainted node**? Why, and how does `kubectl drain` avoid that?
9. Print the tolerations of any ordinary pod and find the two `NoExecute` tolerations for **300s**. Who added them? Write out the timeline of a node failure, from heartbeat loss to the replacement pod running. Then tune a latency-critical stateless Deployment to fail over faster, and state the risk.

**Part D — Co-location with pod affinity**

10. Run `cache` (Redis, one replica, label `app=cache`). Deploy `worker` (3 replicas) with **required** pod affinity to `app=cache` on `kubernetes.io/hostname`. Predict where the workers land, then check. Next, delete the `cache` pod and scale `worker` to 4. Which pod stays Pending, why, and what happens to the three workers that are already running?
11. Change the affinity to **preferred**, with weight 100, and scale `worker` to 3 again. Explain the difference between required and preferred in one sentence each, and name one real case where co-location is worth losing scheduling flexibility.

### 💥 Break it
- Set **required** anti-affinity with `topologyKey: topology.kubernetes.io/zone` and 4 replicas, with only 3 zones. What happens to the 4th replica? Why do large clusters prefer topology spread over hard pod anti-affinity?
- Use a nodeSelector with a typo (`dedicated: payment`). Read the message, then fix it.

### ✅ Prove it
- [ ] The payments `FailedScheduling` message decoded, and your production placement design.
- [ ] Frontend at 2/6 Running with `Ignore`, and 6/6 with `Honor`, shown in a pods-by-zone listing.
- [ ] A NoExecute eviction timeline: immediate vs 60s, plus the bounce-back answer.
- [ ] The failure-timeline write-up, with your tuned toleration and its risk.
- [ ] Pod-affinity results: where the workers landed, which pods stayed Pending with `required`, and the `preferred` result.
- [ ] Your explanation of `minDomains` and `matchLabelKeys`, with the case you reasoned through.

```bash
kubectl get nodes -L topology.kubernetes.io/zone,dedicated
kubectl get pods -n t24 -o wide --sort-by=.spec.nodeName
kubectl get events -n t24 --field-selector reason=FailedScheduling
kubectl get pod <pod> -n t24 -o jsonpath='{.spec.tolerations}' | jq
```

### 🎤 Interview drill
1. Taints/tolerations vs node affinity: why do dedicated nodes need both?
2. Pod anti-affinity vs topology spread constraints: when do you use each?
3. Pods on a failed node took over 5 minutes to reschedule. Why, and how do you tune it?
4. What are the risks of required vs preferred rules?
5. How does the scheduler choose a node?

<details><summary><b>Answer key</b></summary>

1. A **taint** repels pods that don't tolerate it, but a toleration doesn't *attract* a pod. **Affinity** attracts a pod but doesn't repel others. Dedicated nodes need both: the taint keeps everyone else out, and the affinity keeps payments in.
2. **Anti-affinity** expresses "never with X". Hard anti-affinity is all-or-nothing and expensive at scale, because the scheduler must compare against every matching pod. **Topology spread** expresses "evenly across domains" with a tolerated skew, and works better for HA spreading. Use anti-affinity for strict separation, for example two replicas on the same host being unacceptable.
3. The node lifecycle controller marks the node NotReady after the monitor grace period (about 40–50s, depending on version). The node is tainted `unreachable:NoExecute`. Pods tolerate that taint for **300s** by default (added by the DefaultTolerationSeconds admission plugin), and only then are they evicted and recreated.

   **Tuning:** set a per-pod `tolerationSeconds` (e.g. 30) for stateless services, or change the API server defaults. **Risk:** network blips cause mass rescheduling and thundering herds. StatefulSet pods aren't replaced until the node is confirmed gone.
4. **Required** rules can leave pods Pending forever and block rollouts and drains. **Preferred** rules can be silently violated, for example ending up with all replicas on one node. Pair preferred rules with monitoring.
5. A pod moves through the scheduling queue, then **Filter** plugins (NodeResourcesFit, NodeAffinity, TaintToleration, PodTopologySpread, InterPodAffinity, VolumeBinding…). If nothing fits, **PostFilter** runs (preemption). Then **Score** plugins run and their weights are combined, then Reserve/Permit, then **Bind**. On large clusters, `percentageOfNodesToScore` limits how many nodes are scored.

**The Part B trap:** by default `nodeTaintsPolicy: Ignore`, so zone-c (the tainted payments node) counts as a domain with **0** frontend pods. Any placement that makes another zone reach 2 creates a skew of 2 > maxSkew, so only one pod each fits in zone-a and zone-b. `Honor` excludes domains the pod can't tolerate.

**The bounce-back:** the scheduler treats a tolerated NoExecute taint as schedulable and ignores `tolerationSeconds`, so evicted pods can land on the same node again. `kubectl drain` *cordons* the node first, adding a NoSchedule `unschedulable` taint.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
      tolerations:
      - {key: dedicated, operator: Equal, value: payments, effect: NoSchedule}
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - {key: dedicated, operator: In, values: [payments]}
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector: {matchLabels: {app: payments}}
            topologyKey: kubernetes.io/hostname
---
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: topology.kubernetes.io/zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector: {matchLabels: {app: frontend}}
        # nodeTaintsPolicy: Honor
```
🧹 **Cleanup when done:** `kubectl taint node lab-worker3 dedicated-`, `kubectl taint node lab-worker maintenance-`, `kubectl label node lab-worker3 dedicated-`. Keep the zone labels; later tasks reuse them.
</details>

### 🚀 Stretch
Run a **second scheduler** next to the default one, following the "Configure Multiple Schedulers" page in the Kubernetes docs:
1. Use the `kube-scheduler` image matching your cluster version.
2. Add a `KubeSchedulerConfiguration` with profile `bin-packing`, using `NodeResourcesFit` with `scoringStrategy: MostAllocated`.
3. Deploy 6 pods with `schedulerName: bin-packing` and compare their placement with the default `LeastAllocated` spreading.

When does a company want bin-packing? Think about cost, and about the Cluster Autoscaler's scale-down.

---

## Task 25 — Init & Multi-Container Patterns: Sidecars Done Right

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespaces:** `t25`, `t25-data`

### 🎯 Scenario
NovaCart's nightly report Job "never finishes", and the on-call engineer has been deleting it by hand every morning for months. Elsewhere, the shop crashes on startup whenever the database is slow to come up. And the platform team wants Prometheus metrics from nginx without rebuilding the image. All three are multi-container design problems.

### 🧠 You will master
Init container semantics (sequential, run-to-completion, idempotent) · **native sidecars** (`initContainers` + `restartPolicy: Always`, GA in v1.33) and why they fix Jobs · startup and shutdown ordering · the **adapter** and **ambassador** patterns with real tools · the effective resource requests of pods with init containers and sidecars.

### 🛠️ Mission

**Part A — Init containers as gates**
1. Deploy `shop` with two init containers:
   - `wait-for-db`: `postgres:16-alpine` running `until pg_isready -h db -p 5432; do …; sleep 2; done`.
   - `render-config`: writes an `index.html`, including the environment name and a render timestamp, into a shared `emptyDir`.

   The main container is nginx, serving that file. **Don't** create the DB yet. Observe `Init:0/2` and read the `wait-for-db` logs.
2. Create `db` (`postgres:16-alpine`, `POSTGRES_PASSWORD=lab`) and its Service. Watch the pod move through `Init:1/2` → `PodInitializing` → `Running`.
3. Delete the `db` Deployment while `shop` is Running. Does `shop` notice? Now delete the `shop` pod. What happens? What does this teach you about init containers vs health checks?

**Part B — The Job that never finishes**

4. Create Job `report-v1`: a main container writes 5 rows to `/logs/report.log` and exits 0. A `log-shipper` runs alongside it as a **regular** container (`tail -F`). Observe that the main container completes but the **Job never completes**. Explain why.
5. Create `report-v2`, which moves `log-shipper` into `initContainers` with `restartPolicy: Always`, making it a native sidecar. Then:
   - Prove the Job completes.
   - Prove the sidecar started **before** the main container and was stopped **after** it, using container timestamps from `kubectl get pod -o json`.
   - Explain why that shutdown order matters for log shippers and service-mesh proxies.

**Part C — Adapter and ambassador**

6. **Adapter:** run `web` (nginx exposing `stub_status` on 8080, configured from a ConfigMap) with the sidecar `nginx/nginx-prometheus-exporter:1.1.0` and `--nginx.scrape-uri=http://127.0.0.1:8080/stub_status`. Curl `:9113/metrics` and find `nginx_connections_active`. Why is this an *adapter*?
7. **Ambassador:** run Redis in `t25-data`. In `t25`, run `counter`:
   - The app container (`redis:7.2-alpine`) runs `redis-cli -h 127.0.0.1 incr visits` in a loop. It only knows **localhost**.
   - An ambassador sidecar (`nicolaka/netshoot`) runs `socat TCP-LISTEN:6379,fork,reuseaddr TCP:redis.t25-data.svc.cluster.local:6379`.

   Prove the counter increases in the real Redis. Then name 2 production tools that are ambassadors.

**Part D — Resource math (paper first, then verify)**

8. A pod has, in order:
   - Init container `A`, requesting 500m.
   - **Native sidecar** `S`, requesting 100m.
   - Init container `B`, requesting 300m.
   - App container, requesting 200m.

   Compute the pod's **effective CPU request** step by step. Then create a pod whose init container requests more CPU than any node has, and observe that the pod stays **Pending**, even though its app is tiny.

**Part E — Shared process space and lifecycle hooks**

9. Set `shareProcessNamespace: true` on `counter`. From the sidecar, list the app's processes with `ps`, and explain why PID 1 is no longer the app's own entrypoint. Then explain what that changes for signal handling, and link it to the graceful-shutdown lesson in Task 06.
10. Add a `postStart` hook that sleeps for 20 seconds and a `preStop` hook that writes a marker file. Show that `postStart` can run **after** the app has started serving. Then make the hook fail and record the `FailedPostStartHook` event. Explain why you should never use `postStart` as a readiness gate.

### 💥 Break it
- Make `render-config` exit 1. Record the pod status progression (`Init:Error` → `Init:CrashLoopBackOff`) and how you'd find the cause.
- Give `report-v2`'s sidecar a `startupProbe` that never succeeds. What happens to the main container?

### ✅ Prove it
- [ ] An `Init:0/2` → `Running` timeline with the `wait-for-db` logs.
- [ ] `report-v1` stuck vs `report-v2` Complete, with sidecar start and stop timestamps around the main container.
- [ ] `nginx_connections_active` from the exporter, and `visits` increasing in `t25-data` Redis.
- [ ] Your effective-request calculation, and the Pending pod.
- [ ] The `ps` output from the sidecar, with your PID 1 explanation.
- [ ] The `postStart` timing, and the `FailedPostStartHook` event from the failing hook.

```bash
kubectl get pod -n t25 -l app=shop -w
kubectl get pod <report-v2-pod> -n t25 -o json | jq '[.status.initContainerStatuses[], .status.containerStatuses[]]
  | map({name, started: .state.terminated.startedAt // .state.running.startedAt, finished: .state.terminated.finishedAt})'
kubectl exec -n t25-data deploy/redis -- redis-cli get visits
```

### 🎤 Interview drill
1. Init containers vs sidecars: what's the difference?
2. Why did Jobs with sidecars hang, and how do native sidecars fix that?
3. Name 4 multi-container patterns, with a real example of each.
4. How are resource requests calculated for pods with init containers and sidecars?
5. Do init containers run again when the main container restarts?

<details><summary><b>Answer key</b></summary>

1. **Init containers** run **sequentially**, each to completion, before the app starts. Regular init containers don't support probes. **Sidecars** run *alongside* the app for the pod's whole life.

   Native sidecars (init containers with `restartPolicy: Always`) start in init order, which can be gated by their `startupProbe`. They keep running, get restarted if they crash, and are stopped **after** the app containers.
2. A Job completes when *all* containers terminate successfully. A regular sidecar never exits, so the pod never finishes. A native sidecar doesn't block pod completion: once the main containers exit, the kubelet terminates the sidecars.
3. The four patterns:
   - **Sidecar** extends the app, e.g. a log shipper or a service-mesh proxy (Envoy).
   - **Ambassador** proxies outbound connections, e.g. Cloud SQL Auth Proxy or a mesh outbound proxy.
   - **Adapter** normalises output, e.g. a Prometheus exporter or a log-format converter.
   - **Init** prepares the pod: migrations, config rendering, waiting for dependencies, fixing permissions.
4. Effective request = max over each phase of what's running at once:
   - Each init container plus the sidecars already started before it.
   - All app containers plus all sidecars.

   In Part D: during A, 500m; during B, S + B = 400m; while running, S + app = 300m. The **effective request is 500m**.
5. No. They run when the pod is created, or when the pod sandbox is recreated, not on an app container restart. They must still be **idempotent**, because a pod can be re-initialised.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
# report-v2 (native sidecar)
spec:
  template:
    spec:
      restartPolicy: Never
      initContainers:
      - name: log-shipper
        image: busybox:1.36
        restartPolicy: Always            # ← this makes it a native sidecar
        command: ["sh", "-c", "touch /logs/report.log; tail -F /logs/report.log"]
        volumeMounts: [{name: logs, mountPath: /logs}]
      containers:
      - name: report
        image: busybox:1.36
        command: ["sh", "-c", "for i in 1 2 3 4 5; do echo row-$i >> /logs/report.log; sleep 2; done"]
        volumeMounts: [{name: logs, mountPath: /logs}]
      volumes: [{name: logs, emptyDir: {}}]
```
nginx config for the adapter (mount it as `/etc/nginx/conf.d/default.conf`):
```nginx
server { listen 80; location / { root /usr/share/nginx/html; } }
server { listen 8080; location /stub_status { stub_status; allow 127.0.0.1; deny all; } }
```
</details>

### 🚀 Stretch
Gate the app on its sidecar:
1. Give a native sidecar (an nginx reverse proxy) a `startupProbe` that only succeeds after 15s.
2. Prove the **app container doesn't start** until the sidecar's startup probe passes.

This is exactly how service meshes avoid "app started before the proxy was ready" errors.

---

## Task 26 — Network Policies: Zero-Trust Namespace

**Level:** 🔴 Expert · **⏱️** 120 min · **Namespaces:** `t26-edge`, `t26-shop`, `t26-data`, `t26-other`

### 🎯 Scenario
A penetration tester ran a pod in a random namespace and reached NovaCart's **database** directly. Your mandate: **default-deny everything**, then allow only the required flows: `edge gateway → frontend → api → db`. Prove it with a reachability matrix, not with hope.

### 🧠 You will master
Policy isolation semantics (a pod is isolated once any policy selects it) · default-deny for ingress *and* egress · the **DNS egress gotcha** · cross-namespace selectors · the **AND vs OR** YAML trap · additive policies (there is no "deny" in v1) · stateful replies · REFUSED vs TIMEOUT · testing with a matrix · what vanilla NetworkPolicy can't do.

### 🛠️ Mission

**Setup.** Every workload uses `registry.k8s.io/e2e-test-images/agnhost:2.40`, which includes `curl` and `dig`:

| Namespace | Workload (label `app=`) | Args |
|---|---|---|
| `t26-edge` | `gw`, which simulates the ingress controller | `netexec --http-port=8080` |
| `t26-shop` | `frontend` (Service port 80 → 8080) | `netexec --http-port=8080` |
| `t26-shop` | `api` (Service port 8080) | `netexec --http-port=8080` |
| `t26-data` | `db` (Service port 5432) | `netexec --http-port=5432` |
| `t26-other` | `attacker` | `netexec --http-port=8080` |

1. Write `matrix.sh` (starter in Hints). It prints a table with sources as rows and destinations (`frontend`, `api`, `db`, DNS, external) as columns, with each cell showing OK / REFUSED / TIMEOUT / DNS-FAIL. Run a **baseline**: everything should be OK.
2. **Write the intended matrix first**, on paper: which cells must be OK after you're done?
3. Apply **default-deny ingress + egress** in `t26-shop` and `t26-data`. Run the matrix. Even **DNS fails**. Explain why, then add a DNS-egress policy (UDP **and** TCP 53 to `kube-system` pods labelled `k8s-app=kube-dns`). A default-deny policy is an empty `podSelector: {}` with `policyTypes: [Ingress, Egress]` and no rules. Write one yourself, then explain what changes if you leave out `policyTypes` and write only ingress rules.
4. Add the allow-list:
   - `gw` → `frontend:8080`.
   - `frontend` → `api:8080`, which needs **egress** on frontend **and** ingress on api.
   - `api` → `db:5432`, across namespaces.

   Run the matrix until it matches your intended matrix exactly.
5. **AND vs OR trap:** create `t26-edge/intruder`. Rewrite the frontend ingress rule so that `namespaceSelector` and `podSelector` are **two list items** instead of one. Show that `intruder` can now reach the frontend. Explain the YAML difference precisely.
6. **Additivity:** add a policy "allow all ingress from the same namespace" in `t26-shop`. Can any other policy "override" it? How do clusters implement explicit, prioritised **deny** rules?
7. **Statefulness:** `api` can reach `db`, but `db` has no egress allowed. Why do the replies still get back?

8. **Port ranges and named ports:** allow `api` to reach `db` on the range 5400–5500 with `endPort`. Prove that 5432 still works, that 5600 times out (the policy drops the packets), and that the policy also works when the port is referenced by name (name the `db` container's port `postgres` and reference it that way).
9. **Carve out an exception:** write the egress rule that allows `0.0.0.0/0` **except** the cloud metadata address `169.254.169.254/32`, using `ipBlock.except`. You can't test that address on kind, so justify your YAML with `kubectl explain networkpolicy.spec.egress.to.ipBlock`. Then explain why hostNetwork pods are outside NetworkPolicy's reach.

### 💥 Break it
- Remove the DNS policy only. What error does `curl` show now, and how would you tell DNS failures from policy drops in a real incident?
- Point the `api → db` rule at the wrong port (5433). Is the result REFUSED or TIMEOUT, and why?
- Scale `db` to 0 while the allow rule exists, then test `db` from `api` **and** from `gw`, which has no egress policy. Do the two sources show the same verdict? Explain what that tells you about telling *policy* problems apart from *missing endpoints*.

### ✅ Prove it
- [ ] Baseline matrix, intended matrix and final matrix; final = intended.
- [ ] The DNS gotcha reproduced and fixed.
- [ ] The AND vs OR leak demonstrated with `intruder`.
- [ ] Answers on additivity and statefulness.
- [ ] All your policies in one file, `t26-policies.yaml`, each with a one-line comment explaining its purpose.
- [ ] The `endPort` checks: 5432 and an in-range port allowed, 5600 timing out, and the named-port policy working.
- [ ] Your `ipBlock.except` rule, with the `kubectl explain` output that backs it.

```bash
./matrix.sh
kubectl get networkpolicy -A
kubectl describe networkpolicy -n t26-shop
```

### 🎤 Interview drill
1. What happens if a namespace has no NetworkPolicies? What enforces policies?
2. You applied default-deny and everything broke, including DNS. Why?
3. What's the difference between an AND rule and an OR rule in a `from` block?
4. How do you deny one specific flow if NetworkPolicies are allow-only?
5. What can't vanilla NetworkPolicy do?

<details><summary><b>Answer key</b></summary>

1. All traffic is allowed. Policies are enforced by the **CNI plugin** (Calico, Cilium, …). If your CNI doesn't implement them, they're silently ignored, which is why this lab installs Calico. A pod becomes isolated for a direction as soon as **any** policy selecting it lists that `policyType`.
2. Default-deny egress also blocks **DNS lookups** to CoreDNS. Allow UDP and TCP 53 to the kube-dns pods in `kube-system`. TCP is needed for large responses and for some resolvers.
3. A single list item with both `namespaceSelector` and `podSelector` means pods **matching both**. Two separate items (two dashes) mean **either**: all pods in matching namespaces, *or* matching pods in the policy's own namespace. One dash changes your security posture.
4. In vanilla `networking.k8s.io/v1` you can't; policies are additive allow-lists. Use CNI extensions (Calico `GlobalNetworkPolicy` with `Deny` and ordering, Cilium policies) or the admin-level policy APIs (`AdminNetworkPolicy`), where your CNI supports them.
5. Vanilla NetworkPolicy has no explicit deny or priority, no FQDN/DNS-name egress rules, no L7 rules (HTTP paths or methods), no logging, and no cluster-wide defaults (they're per namespace). It also doesn't control node or hostNetwork traffic.

**Intended final matrix:**

| From ↓ / To → | frontend | api | db | DNS | external |
|---|---|---|---|---|---|
| `gw` | OK | TIMEOUT | TIMEOUT | OK | OK |
| `frontend` | TIMEOUT | OK | TIMEOUT | OK | TIMEOUT |
| `api` | TIMEOUT | TIMEOUT | OK | OK | TIMEOUT |
| `attacker` | TIMEOUT | TIMEOUT | TIMEOUT | OK | OK |

Policy drops usually cause **timeouts**. A Service with no endpoints, or a closed port, usually gives **REFUSED** (a fast error), which is a big hint during incidents. But an **egress policy on the client** can turn even that into a timeout: with no endpoints, the packet is never DNAT'd to an allowed pod IP, so the policy drops it. Always check **both** the EndpointSlices and the policies.
</details>

<details><summary><b>💡 Hints</b></summary>

```bash
#!/usr/bin/env bash
# matrix.sh — rows = sources, columns = destinations
SRCS="t26-edge/gw t26-shop/frontend t26-shop/api t26-other/attacker"
DSTS="frontend.t26-shop:80 api.t26-shop:8080 db.t26-data:5432 dns example.com:443"
verdict() { case $1 in 0) echo OK;; 6) echo DNS-FAIL;; 7) echo REFUSED;; 28) echo TIMEOUT;; *) echo "ERR($1)";; esac; }
printf '%-20s' 'FROM \ TO'; for d in $DSTS; do printf '%-24s' "$d"; done; echo
for s in $SRCS; do
  ns=${s%/*}; app=${s#*/}
  pod=$(kubectl get pod -n "$ns" -l app="$app" -o jsonpath='{.items[0].metadata.name}')
  printf '%-20s' "$s"
  for d in $DSTS; do
    if [ "$d" = dns ]; then
      out=$(kubectl exec -n "$ns" "$pod" -- dig +short +time=2 +tries=1 kubernetes.default.svc.cluster.local 2>/dev/null)
      [ -n "$out" ] && v=OK || v=DNS-FAIL
    else
      case $d in *:443) url="https://$d";; *) url="http://$d";; esac
      kubectl exec -n "$ns" "$pod" -- curl -s -o /dev/null --connect-timeout 3 --max-time 4 "$url" >/dev/null 2>&1
      v=$(verdict $?)
    fi
    printf '%-24s' "$v"
  done; echo
done
```
- When DNS is blocked, curl may report TIMEOUT (code 28) rather than DNS-FAIL, because name resolution counts toward the connect timeout. That's why there's a separate `dns` column.
- If your corporate network blocks `example.com`, replace it with an external URL you can reach, or drop the column.
- AND form, the correct one:
  ```yaml
  ingress:
  - from:
    - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: t26-edge}}
      podSelector: {matchLabels: {app: gw}}
    ports: [{port: 8080, protocol: TCP}]
  ```
- Policies match the **pod port** (8080), not the Service port (80), because Service traffic is DNAT'd before the policy is evaluated.
</details>

### 🚀 Stretch
Let `api` talk to the **Kubernetes API server** under default-deny:
1. Allowing the `kubernetes` Service ClusterIP doesn't work. Find the real endpoint with `kubectl get endpointslices -n default -l kubernetes.io/service-name=kubernetes`.
2. Allow egress with an `ipBlock` of that IP as `/32` on port **6443**.
3. Explain why the ClusterIP approach fails.

---

## Task 27 — Pod Security: Harden a Workload to `restricted`

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespaces:** `t27`, `t27-lab`

### 🎯 Scenario
NovaCart's security team wants every application namespace at the Pod Security **`restricted`** level by next quarter, with **zero outages** during the rollout. You'll learn exactly what each control blocks by performing the attack it prevents. Then you'll harden a real workload and design the rollout.

### 🧠 You will master
Pod Security Admission (PSA) levels (privileged/baseline/restricted) and modes (enforce/audit/warn) · version pinning · server-side dry-run of label changes · the "Deployment created, but no pods" failure mode · hardening controls (non-root, no privilege escalation, drop ALL capabilities, seccomp, read-only root filesystem) · a real container-escape demo · what PSA *can't* do.

### 🛠️ Mission

**Part A — Warn before you enforce**
1. Create namespace `t27` with these labels:
   - `enforce=baseline`
   - `audit=restricted`
   - `warn=restricted`
   - `enforce-version=v1.33` (pin it to your cluster's minor version)
2. Deploy a plain `nginx:1.27-alpine` Deployment `web`. Read **every warning** printed on apply and translate each one into a securityContext field.
3. Before enforcing, run `kubectl label --dry-run=server --overwrite ns t27 pod-security.kubernetes.io/enforce=restricted`. What does it report about the existing pods?

**Part B — The silent failure**

4. Enforce `restricted` for real. Do the running pods die? Run `kubectl rollout restart deploy/web`.
   - What does `kubectl get deploy` show?
   - Where is the actual error? Find it in the **ReplicaSet** events.
   - Which Deployment condition would alert you to this in production?

**Part C — Harden it**

5. Rebuild `web` so it passes `restricted`, using `nginxinc/nginx-unprivileged:1.27-alpine` on port 8080. Apply:
   - `runAsNonRoot`
   - `allowPrivilegeEscalation: false`
   - `capabilities.drop: [ALL]`
   - `seccompProfile: RuntimeDefault`
   - `readOnlyRootFilesystem: true`, with an `emptyDir` at `/tmp`
6. Verify that it serves traffic, then run three checks:
   - `kubectl exec … -- id` shows a non-root UID.
   - `touch /etc/x` fails.
   - `cat /proc/1/status | grep -E 'CapEff|NoNewPrivs|Seccomp'` shows CapEff 0, NoNewPrivs 1 and Seccomp 2.

**Part D — Why it matters: the escape (lab only!)**

7. Label `t27-lab` with `enforce=privileged`. Run a pod with `privileged: true` and `hostPID: true` (`nicolaka/netshoot`), then `kubectl exec` into it and run `nsenter -t 1 -m -u -i -n -p -- sh`. You're now root **on the node**:
   - Check `hostname`.
   - Read `/var/lib/kubelet/pki/`.
   - Run `crictl ps` and see **every container on the node**.
8. Try to create the same pod in a `baseline` namespace and in `t27`. Record the exact violations listed.

**Part E — Rollout design**

9. Write the plan to move **200 existing namespaces** to `restricted` without outages. Cover:
   - Audit/warn first.
   - How you'll collect violations (audit-log annotations, dry-run).
   - Fixing the workloads.
   - Exemptions (system namespaces, specific runtimeClasses).
   - Version pinning.
   - Enforcement waves.
   - Prevention through CI linting.

### 💥 Break it
- Set `runAsNonRoot: true` on the plain `nginx:1.27-alpine` image. Record the exact status and error message. Why can't the kubelet allow it?
- Use `readOnlyRootFilesystem: true` on nginx-unprivileged **without** the `/tmp` emptyDir. Read the crash log. How do you find every path an app needs to write?

### ✅ Prove it
- [ ] The warnings from Part A, each mapped to a field.
- [ ] The ReplicaSet `FailedCreate` event, and the Deployment condition you'd alert on.
- [ ] The hardened `web` serving traffic, with `id`, the `touch` failure and CapEff/NoNewPrivs/Seccomp values.
- [ ] Node-takeover evidence from `t27-lab`, and the rejection messages elsewhere.
- [ ] Your 200-namespace rollout plan (1 page).

```bash
kubectl get ns t27 --show-labels
kubectl describe rs -n t27 | sed -n '/Events/,$p'
kubectl get deploy web -n t27 -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.reason}{"\n"}{end}'
kubectl exec -n t27 deploy/web -- sh -c 'id; grep -E "CapEff|NoNewPrivs|Seccomp" /proc/1/status'
```

### 🎤 Interview drill
1. What replaced PodSecurityPolicy, and how is it different?
2. What does each PSA level block? Give 3 examples per level.
3. A Deployment applied fine, but no pods appear. Why, and where do you look?
4. What does each restricted control actually buy you?
5. How would you roll out `restricted` to 200 namespaces safely?

<details><summary><b>Answer key</b></summary>

1. PodSecurityPolicy was removed in v1.25 and replaced by **Pod Security Admission**: a built-in admission controller driven by namespace labels, with 3 fixed levels and enforce/audit/warn modes. It **doesn't mutate** and has no custom rules. For custom, mutating or registry policies, use Kyverno, Gatekeeper or ValidatingAdmissionPolicy (Task 42).
2. **privileged:** no restrictions at all.

   **baseline** blocks known escalations:
   - Privileged containers.
   - hostPID, hostIPC and hostNetwork.
   - hostPath volumes and hostPorts.
   - Adding risky capabilities.
   - Unsafe sysctls.
   - AppArmor/SELinux overrides.

   **restricted** adds:
   - The container must run as non-root.
   - `allowPrivilegeEscalation: false`.
   - Drop ALL capabilities; only `NET_BIND_SERVICE` may be added back.
   - A seccomp profile of RuntimeDefault or Localhost.
   - Only safe volume types.
3. Admission (PSA, quota or a webhook) rejects the **pods**, but the Deployment and ReplicaSet objects exist. Look at the ReplicaSet events for `FailedCreate` and the Deployment condition `ReplicaFailure`. Eventually the rollout also hits `ProgressDeadlineExceeded`.
4. What each control buys you:
   - **Non-root:** a breakout lands as an unprivileged user.
   - **`allowPrivilegeEscalation: false`:** sets `no_new_privs`, so setuid binaries can't escalate.
   - **Drop ALL:** removes capabilities like NET_RAW (spoofing) and CHOWN/DAC_OVERRIDE.
   - **seccomp RuntimeDefault:** blocks dozens of rarely needed, dangerous syscalls.
   - **Read-only root filesystem:** an attacker can't drop tools or modify the app, and the writable paths become explicit.
5. The rollout:
   1. Label every namespace `warn`/`audit=restricted`.
   2. Collect violations from warnings, audit annotations and `--dry-run=server`.
   3. Fix the workloads in priority order.
   4. Add CI checks so new violations can't merge.
   5. Configure exemptions centrally.
   6. Pin `enforce-version`.
   7. Enforce in waves, starting with low-risk namespaces, and alert on `FailedCreate`.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
    spec:
      securityContext:
        runAsNonRoot: true
        seccompProfile: {type: RuntimeDefault}
      containers:
      - name: web
        image: nginxinc/nginx-unprivileged:1.27-alpine
        ports: [{containerPort: 8080}]
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities: {drop: ["ALL"]}
        volumeMounts: [{name: tmp, mountPath: /tmp}]
      volumes: [{name: tmp, emptyDir: {}}]
```
- `runAsNonRoot` needs a **numeric** non-zero UID, either in the image's `USER` or set via `runAsUser`, so the kubelet can verify it.
- Escape pod: `hostPID: true`, `securityContext: {privileged: true}`, `command: ["sleep", "86400"]`.
</details>

### 🚀 Stretch
**User namespaces** (beta; they need a recent kernel and container runtime, so they may not work on every kind host):
1. Run a pod with `hostUsers: false`.
2. Compare `cat /proc/self/uid_map` with a normal pod's. Container root should map to an unprivileged high UID on the host.

If it fails on your setup, document *why*. That's a valid result, and good interview material.

---

## Task 28 — Service Accounts & Workload Identity: Tokens, Audiences & Identity Without Passwords

**Level:** 🔴 Expert · **⏱️** 100 min · **Namespace:** `t28`

### 🎯 Scenario
NovaCart has static cloud keys in Secrets, a CI token that never expires, and a pod-to-Vault integration that uses a shared password. The CISO wants **no long-lived credentials anywhere**. You'll learn how Kubernetes tokens really work, from the JWT claims to bound-token invalidation and OIDC discovery, because that's the basis of every "keyless" cloud integration.

### 🧠 You will master
JWT anatomy (iss, sub, aud, exp, and pod/node binding claims) · projected tokens with custom **audiences** and expiry · calling the API server from a pod · **401 vs 403** · bound-token invalidation and TokenReview · the OIDC issuer and JWKS · how IRSA/GKE/Azure workload identity work · `automountServiceAccountToken` · finding and retiring legacy tokens.

### 🛠️ Mission

**Part A — Dissect the default token**
1. Create ServiceAccount `app` and pod `client` (`curlimages/curl:8.8.0`, `sleep 86400`) using it. Decode the mounted token with the `jwtd` helper from Hints and explain every claim.
   - Compare `exp` with `iat`. Surprised? Find the `warnafter` claim and look up `--service-account-extend-token-expiration`.
   - Find the **pod name and UID** inside the token. Why are they there?

**Part B — Audience-scoped token**

2. Add a projected `serviceAccountToken` volume with `audience: vault`, `expirationSeconds: 600` and `path: vault-token`. Decode it and compare `aud` and the lifetime with the default token.

**Part C — Calling the API: 403, then 200, then 401**

3. From inside `client`, curl `https://kubernetes.default.svc/api/v1/namespaces/t28/pods` using the default token and the mounted CA. You get **403**. Read who you are in the message.
4. Grant the least privilege needed (a Role to list pods, plus a RoleBinding) and get **200**.
5. Repeat the call using the **`vault`-audience** token. You get **401**. Explain precisely why that's 401 and not 403.

**Part D — Bound tokens die with their pod**

6. Copy the token out of `client`, then validate it from your machine with a **TokenReview**; it's authenticated. Delete the pod and run the TokenReview again. Explain why a stolen token is now useless, and contrast this with a legacy Secret-based token.
7. Create a **legacy** token Secret (type `kubernetes.io/service-account-token`) for `app`. Decode it: is there an `exp`? Use it once, then check the label `kubernetes.io/legacy-token-last-used`. Find all legacy tokens in the cluster with a field selector.

**Part E — Identity without passwords**

8. Read the cluster's OIDC discovery documents with `kubectl get --raw /.well-known/openid-configuration` and `/openid/v1/jwks`. Then draw a **sequence diagram** for one of AWS IRSA/EKS Pod Identity, GKE Workload Identity Federation or Azure Workload Identity:
   - Who trusts which issuer?
   - Which audience does the token carry?
   - Who exchanges what for which credential?
   - Where does the private key live?
9. Harden it:
   - Set `automountServiceAccountToken: false` on the `default` ServiceAccount of `t28`.
   - Prove that a new pod has no token.
   - Explain why this is the right default for pods that never call the API.

**Part F — Short-lived tokens for humans and pipelines**

10. Create a 10-minute token for `app` with `kubectl create token app --audience=vault --duration=10m`. Decode it and compare it with the projected token from Part B. Explain why this is the right way to give a CI job or a person a token, and why no Secret is created.
11. Create a `docker-registry` Secret `regcred`, then add it to the `app` ServiceAccount's `imagePullSecrets`. Start a new pod that uses `app` **without** listing the secret in its own spec. Check `spec.imagePullSecrets` on the pod, even if the image pull fails because the credentials are fake, and explain where that secret came from.

### 💥 Break it
- Set `expirationSeconds: 300` on the projected token. Who rejects it, and what is the minimum?
- Delete the ServiceAccount `app` while a pod still uses it. Do the pod's API calls still work? Why is that a nasty production failure mode?

### ✅ Prove it
- [ ] The decoded default token with each claim explained, including the `exp`/`warnafter` explanation.
- [ ] The `vault` token showing `aud: ["vault"]` and a 600s lifetime.
- [ ] The 403 → 200 → 401 sequence, with the reason for each.
- [ ] TokenReview `true` before the pod deletion and `false` after.
- [ ] A legacy token without `exp`, its last-used label, and a cluster-wide legacy token list.
- [ ] Your workload-identity sequence diagram.
- [ ] The `kubectl create token` output, decoded, with its audience and lifetime checked.
- [ ] The pod's `imagePullSecrets` injected from the ServiceAccount, not from its own spec.

```bash
kubectl get --raw /.well-known/openid-configuration | jq
kubectl get secrets -A --field-selector type=kubernetes.io/service-account-token
kubectl create -o jsonpath='{.status.authenticated}{"  "}{.status.error}{"\n"}' -f - <<EOF
apiVersion: authentication.k8s.io/v1
kind: TokenReview
spec: {token: "$TOKEN"}
EOF
```

### 🎤 Interview drill
1. What's the difference between a legacy ServiceAccount token and a bound (projected) token?
2. How does a pod get cloud credentials without static keys?
3. 401 vs 403: what's the difference?
4. Why disable automounting of ServiceAccount tokens?
5. A ServiceAccount token leaked from a pod. What's the blast radius, and how do you respond?

<details><summary><b>Answer key</b></summary>

1. **Legacy tokens** are stored in a Secret, never expire, aren't audience-bound, and are tied only to the ServiceAccount. **Bound tokens**, issued through the TokenRequest API and projected into the pod, are audience-scoped, time-limited, rotated by the kubelet, and **bound to the pod** (and the node, in newer versions). They're invalid once the pod is deleted.
2. **Workload identity federation.** The cluster is an OIDC issuer with a public JWKS. Cloud IAM is configured to trust that issuer for a given `sub` (`system:serviceaccount:<ns>:<sa>`) and audience. The pod presents its projected token, with an audience such as `sts.amazonaws.com`, to the cloud STS and gets short-lived cloud credentials in return. No secrets are stored anywhere.
3. **401 Unauthorized:** authentication failed. The server doesn't know who you are: wrong audience, expired token, bad signature, or the bound object was deleted. **403 Forbidden:** the server knows exactly who you are, but RBAC says no.
4. Most pods never call the API. An auto-mounted token is free loot for anyone with RCE or file-read in the container. Opt in only where it's needed.
5. **Blast radius:** whatever RBAC grants that ServiceAccount, until the token expires or its pod is deleted.

   **Response:**
   - Delete the pod, which invalidates bound tokens.
   - Check the audit logs for the token's use.
   - Reduce the ServiceAccount's RBAC.
   - Rotate any secrets it could read.
   - For legacy tokens, delete the token Secret.

   Short lifetimes and minimal RBAC are what make this survivable.
</details>

<details><summary><b>💡 Hints</b></summary>

```bash
# JWT payload decoder (handles base64url and padding)
jwtd() { local p; p=$(cut -d. -f2 | tr '_-' '/+'); while [ $(( ${#p} % 4 )) -ne 0 ]; do p="$p="; done; echo "$p" | base64 -d | jq .; }
kubectl exec -n t28 client -- cat /var/run/secrets/kubernetes.io/serviceaccount/token | jwtd
```
```yaml
  volumes:
  - name: vault-token
    projected:
      sources:
      - serviceAccountToken: {audience: vault, expirationSeconds: 600, path: vault-token}
```
- API call from inside the pod:
  `kubectl exec -n t28 client -- sh -c 'T=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token); curl -s --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt -H "Authorization: Bearer $T" https://kubernetes.default.svc/api/v1/namespaces/t28/pods | head -15'`
- Legacy token Secret: `type: kubernetes.io/service-account-token` with the annotation `kubernetes.io/service-account.name: app`. Use it once by repeating the in-pod curl with `T` set to the legacy token, so no admin client cert is involved.
- `curlimages/curl`'s ENTRYPOINT is `curl`, so the pod needs `command: ["sleep", "86400"]`, not `args`.
- Capture the token for the TokenReview: `TOKEN=$(kubectl exec -n t28 client -- cat /var/run/secrets/kubernetes.io/serviceaccount/token)`. The deleted pod is ignoring SIGTERM, so wait until it's **fully gone** (about 30s) before you re-check.
</details>

### 🚀 Stretch
**Pod → Vault with zero shared secrets:**
1. Install Vault in dev mode:
   ```bash
   helm repo add hashicorp https://helm.releases.hashicorp.com
   helm install vault hashicorp/vault -n t28-vault --create-namespace --set server.dev.enabled=true
   ```
2. Inside `vault-0`:
   - Enable the `kubernetes` auth method.
   - Configure `kubernetes_host=https://kubernetes.default.svc`.
   - Write a KV secret and a read policy.
   - Create a role bound to ServiceAccount `app` in namespace `t28`, with `audience=vault`.
3. From `client`, POST the **`vault`-audience** token to `/v1/auth/kubernetes/login` and use the returned Vault token to read the secret.

Explain how Vault verified the pod. Hint: TokenReview.

---

## Task 29 — ResourceQuota, LimitRange & Multi-Tenancy: Tenant Onboarding Kit

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespaces:** `t29-team-a`, `t29-team-b`

### 🎯 Scenario
NovaCart is onboarding 15 squads onto a shared cluster. Last month one squad's runaway Job spawned 600 pods and starved everyone. Another squad created a `LoadBalancer` that cost real money.

Your job is to build a **tenant onboarding kit**: one templated folder that turns an empty namespace into a safe, fair, isolated tenant. Then you'll attack it as a tenant and prove that it holds.

### 🧠 You will master
- LimitRange defaulting and validation (`default`, `defaultRequest`, `min`, `max`, `maxLimitRequestRatio`).
- ResourceQuota for compute, object counts, storage and Service types.
- Quota **scopes**: PriorityClass, BestEffort, Terminating.
- Why a quota makes requests mandatory.
- Quota failure modes: ReplicaSet `FailedCreate`, stalled rollouts.
- RBAC for tenants.
- Soft vs hard multi-tenancy: namespaces vs vCluster vs separate clusters.

### 🛠️ Mission

**Part A — Build the kit**
1. Create a folder `tenant-kit/` of templated YAML. Use `${TEAM}` as the variable and render it with `envsubst`. The kit contains:
   - **Namespace** `t29-${TEAM}`, labelled `tenant=${TEAM}`, with PSA `enforce=baseline` and `warn=restricted`.
   - **LimitRange:**
     - Container defaults: requests 100m/128Mi, limits 500m/256Mi.
     - Max 1 CPU / 1Gi; min 50m / 64Mi.
     - `maxLimitRequestRatio.cpu: 4`.
     - PVC max 5Gi.
   - **ResourceQuota `compute`:**
     - `requests.cpu: 2`, `requests.memory: 2Gi`
     - `limits.cpu: 4`, `limits.memory: 4Gi`
     - `pods: 10`
     - `services.loadbalancers: 0`, `services.nodeports: 0`
     - `persistentvolumeclaims: 3`, `requests.storage: 10Gi`
     - `count/jobs.batch: 5`
   - **RBAC:** group `${TEAM}-devs` gets ClusterRole `edit` through a RoleBinding in its own namespace only.
   - **NetworkPolicy:** default-deny ingress, plus allow from the same namespace.
2. Onboard `team-a` and `team-b` with one command each.

**Part B — Defaulting surprises**

3. Create a pod with **no** resources. What does `kubectl get pod -o yaml` show for resources, and *which component* added them?
4. Create a pod `limit-only` that sets **only** `limits.cpu: 800m`. Predict its CPU request, then check. Explain why it isn't the LimitRange's `defaultRequest`.
5. Try requests 100m with limits 1 CPU. Which rule rejects it? Copy the exact message.

**Part C — Quota under pressure**

6. Delete the Part B pods first, because they count against the quota too.
   - Deploy `burst` in team-a: `nginx:1.27-alpine`, 3 replicas, each requesting 500m/256Mi with limits 1/512Mi.
   - Scale it to 6. How many pods run?
   - Where is the error? What does `kubectl get deploy` show?
   - Read `kubectl describe quota compute`.
7. Scale `burst` back to 2. Delete the LimitRange (temporarily) and create a pod without resources. Read the error.
   - Restore the LimitRange.
   - Explain why a quota and a LimitRange **always ship together**.
8. Try `kubectl expose deploy burst --type=NodePort --port 80`. Why is this a cost control *and* a security control?
9. **Priority abuse:**
   1. Create the PriorityClass `novacart-critical` (value 100000).
   2. Add a second quota `critical` to team-a: a `scopeSelector` for that PriorityClass with `pods: "1"`.
   3. Create two pods that use the class. The second must be rejected.
    4. Set `preemptionPolicy: Never` on a second PriorityClass and `globalDefault: true` on a third. Create a pod without `priorityClassName` and check which priority it received. Explain why only one PriorityClass may be the global default, and what `preemptionPolicy: Never` changes about preemption.

**Part D — Attack your own tenant**

10. As admin, deploy a small `web` Deployment + Service in team-b. Then act as a team-a developer with `--as=alice --as-group=team-a-devs` and try to:
    - List pods in team-b.
    - Edit team-a's quota.
    - Create a RoleBinding that gives yourself `admin`.
    - Run a privileged pod.
    - Curl team-b's `web` from a pod in team-a.
    - Create a `LoadBalancer` Service.

    Record each attempt in a **tenant isolation scorecard**: attack → blocked by → evidence.
11. List three things your kit **cannot** stop, and name the control that would stop each one. Think about:
    - The shared kernel.
    - CRDs and other cluster-scoped objects.
    - Node-level noisy neighbours (disk I/O, PIDs).
    - API server load.

### 💥 Break it
- **Fill the quota exactly.** Delete the other pods and scale `burst` to 4, so `requests.cpu` is at 2/2. Then run `kubectl rollout restart deploy/burst` and watch the rollout stall. Why does it stall? Give two fixes.
- Create a Job with `parallelism: 20` in team-a. What stops it, and where do the rejected pods show up?

### ✅ Prove it
- [ ] `tenant-kit/` rendering two tenants with one command each.
- [ ] The defaulted resources from Part B, including the limit-only surprise.
- [ ] The ReplicaSet `FailedCreate` "exceeded quota" event and the `describe quota` output.
- [ ] The NodePort rejection and the PriorityClass quota rejection.
- [ ] Your tenant isolation scorecard, plus the "cannot stop" list.
- [ ] Your explanation of the rollout stall, and the fix.
- [ ] The default-priority result, and your explanation of `preemptionPolicy: Never`.

```bash
kubectl describe quota -n t29-team-a
kubectl get pod limit-only -n t29-team-a -o jsonpath='{.spec.containers[0].resources}{"\n"}'
kubectl get events -n t29-team-a --field-selector reason=FailedCreate
kubectl auth can-i --list -n t29-team-a --as=alice --as-group=team-a-devs | head -25
```

### 🎤 Interview drill
1. LimitRange vs ResourceQuota: what does each do, and when is each enforced?
2. We added a ResourceQuota, and now some Deployments won't create pods. Why?
3. A Deployment shows `4/6`, and there are no Pending pods. What's going on?
4. How do you design multi-tenancy on Kubernetes? When is a namespace not enough?
5. How do you stop teams from giving everything the highest priority?

<details><summary><b>Answer key</b></summary>

1. Both are namespaced and enforced by **admission**, when objects are created or updated.
   - **LimitRange** works **per object**: it defaults requests/limits and enforces min, max and the limit/request ratio for each container, pod or PVC.
   - **ResourceQuota** works on the **namespace total**: it caps sums (CPU, memory, storage) and counts (pods, Services, any `count/<resource>`).
   - Neither one throttles anything at runtime. That's the job of cgroups (limits) and the scheduler (requests).
2. Once a quota covers `requests.cpu`, `limits.memory` and so on, **every** new pod must set those values, or it's rejected with "must specify …". The fix is a LimitRange that supplies defaults, plus right-sizing the workloads.
3. Admission (a quota, PSA or a webhook) is rejecting pod creation, so the pods never exist and can't be Pending. Check the ReplicaSet events for `FailedCreate` and the Deployment's `ReplicaFailure` condition.
4. Isolation comes in levels:
   - **Soft multi-tenancy:** a namespace per tenant, with RBAC, quotas, a LimitRange, NetworkPolicy, PSA and a policy engine. Add dedicated node pools with taints where needed.
   - **Stronger isolation:** vCluster (a separate control plane per tenant on shared nodes) or sandboxed runtimes (gVisor, Kata).
   - **Hard multi-tenancy:** a separate cluster per tenant. Use it for untrusted tenants, compliance boundaries, or very different upgrade schedules.

   A namespace can't isolate cluster-scoped resources (CRDs, webhooks), the kernel, or noisy neighbours' disk and network I/O.
5. Give each namespace a quota with a `PriorityClass` scope. For **cluster-wide** protection, configure the ResourceQuota admission plugin with `limitedResources`: pods using that class are then allowed **only** in namespaces that have a matching quota. Add a policy (Kyverno or ValidatingAdmissionPolicy) that allowlists which namespaces may use critical classes.
</details>

<details><summary><b>💡 Hints</b></summary>

```bash
export TEAM=team-a; for f in tenant-kit/*.yaml; do envsubst < "$f"; echo "---"; done | kubectl apply -f -
```
```yaml
apiVersion: v1
kind: LimitRange
metadata: {name: defaults, namespace: t29-${TEAM}}
spec:
  limits:
  - type: Container
    default:        {cpu: 500m, memory: 256Mi}
    defaultRequest: {cpu: 100m, memory: 128Mi}
    max:            {cpu: "1", memory: 1Gi}
    min:            {cpu: 50m, memory: 64Mi}
    maxLimitRequestRatio: {cpu: "4"}
  - type: PersistentVolumeClaim
    max: {storage: 5Gi}
---
apiVersion: v1
kind: ResourceQuota
metadata: {name: critical, namespace: t29-${TEAM}}
spec:
  hard: {pods: "1"}
  scopeSelector:
    matchExpressions:
    - {scopeName: PriorityClass, operator: In, values: ["novacart-critical"]}
```
- API **defaulting** sets requests equal to limits, and it runs *before* admission plugins such as the LimitRanger. That's why the limit-only pod gets an 800m request.
- Two ways to unblock a rollout that the quota blocks: `maxSurge: 0` (with `maxUnavailable` of at least 1), or leave headroom in the quota.
- Impersonation needs `--as` whenever you use `--as-group`. Your admin user is allowed to impersonate.
</details>

### 🚀 Stretch
**Cluster-wide priority protection:**
1. Back up the kube-apiserver manifest *outside* the manifests directory.
2. Write an `AdmissionConfiguration` under `/etc/kubernetes/pki/`, which is already mounted into the apiserver. Give the `ResourceQuota` plugin a `limitedResources` entry for pods with PriorityClass `novacart-critical`.
3. Add `--admission-control-config-file` to the apiserver.
4. Prove that team-b, which has no matching quota, can no longer use the class at all.

Then compare with a **vCluster** for team-c (`vcluster create team-c -n t29-team-c`). What can a vCluster tenant do that a namespace tenant can't, such as install CRDs or be cluster-admin inside?

---

## Task 30 — PDBs & Node Maintenance: Patch Tuesday Without an Outage

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespace:** `t30`

### 🎯 Scenario
NovaCart patches every node once a month. Last quarter, someone drained two nodes at once and checkout went dark for 4 minutes. The next month, a drain hung at 2 a.m. for three hours, blocked by a single-replica service.

Your mission:
1. Patch all three workers under live traffic with **zero failed requests**.
2. Then handle every kind of stuck drain.

### 🧠 You will master
- `cordon`, `drain` and `uncordon`.
- The Eviction API vs `delete`.
- PDB `minAvailable` vs `maxUnavailable`, and `ALLOWED DISRUPTIONS`.
- Single-replica deadlocks.
- `unhealthyPodEvictionPolicy`.
- The multiple-PDB error.
- What PDBs do **not** protect against.
- Drain-safe workload design: replicas, spread, readiness, `preStop`.
- Rebalancing after maintenance.

### 🛠️ Mission

**Part A — A drain-safe app**
1. Deploy `checkout` (podinfo 6.7.0, 4 replicas) with:
   - A readiness probe on `/readyz`.
   - A `preStop` sleep of 5s, using the native `lifecycle.preStop.sleep` action.
   - A `topologySpreadConstraints` entry on `kubernetes.io/hostname` with `maxSkew: 1`, `whenUnsatisfiable: DoNotSchedule` and `nodeTaintsPolicy: Honor`. Task 24 showed why you need `Honor`: cordoned and control-plane nodes would otherwise count as empty domains.
   - A ClusterIP Service on port 9898.
2. Create PDB `checkout` with `maxUnavailable: 1`.
3. Start the probe with `TARGET=http://checkout:9898/`. **Pin it to the control-plane node** by adding `nodeName: lab-control-plane` under `spec`, so no drain ever touches it. A bare pod on a node makes `kubectl drain` refuse to run (you'll try this in Break it).

**Part B — Patch Tuesday**

4. Drain the workers **one at a time**:
   1. `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=5m`
   2. "Patch" the node (just wait 30s).
   3. `kubectl uncordon <node>`.
   4. Repeat for the next worker.

   During each drain, watch `kubectl get pdb,pods -n t30 -o wide -w` in a second terminal.
5. Count probe failures. The target is **0**. If you got failures, find out why: readiness? `preStop`? spread?
6. Check the pod distribution after the last uncordon. Is it balanced? Why doesn't Kubernetes move pods back by itself?

Pods from earlier tasks get evicted too. If a leftover PDB or bare pod blocks a drain, treat that as real-world practice: handle it, or clean up old task namespaces first.

**Part C — The stuck drains**

7. **Single replica:**
   1. Deploy `ledger` (podinfo, 1 replica) with PDB `minAvailable: 1`.
   2. Drain its node and read the message that repeats every 5 seconds.
   3. Press Ctrl-C and **uncordon** the node.

   Write down three ways out, and when each one is acceptable:
   - Scale up first.
   - Relax the PDB temporarily.
   - Use `--disable-eviction`.
8. **Unhealthy pods:** first delete `ledger` and its PDB, so they don't block this drain.
   1. Deploy `inventory` (podinfo, 3 replicas, spread across nodes like `checkout`) with PDB `minAvailable: 2`.
   2. Make **two** of its pods unready.
   3. Drain the node of one *unready* pod. It's blocked, even though that pod serves nothing. Why?
   4. Press Ctrl-C and patch the PDB with `unhealthyPodEvictionPolicy: AlwaysAllow`.
   5. Drain again, then uncordon.
9. **Delete vs evict:** recreate `ledger` with its PDB, so ALLOWED DISRUPTIONS is 0. Now `kubectl delete` its pod. It works. What does that tell you about what a PDB actually guards?

**Part D — The runbook**

10. Write a node-maintenance runbook with these sections:
    - **Pre-checks:** PDBs with 0 allowed disruptions, spare capacity.
    - **Order:** one node at a time, with a drain timeout.
    - **Blocker procedure.**
    - **Post-checks.**
    - **Comms.**

    Include the jsonpath query that lists blocking PDBs.

**Part E — Node failures are not drains**

11. **Cordon is a taint:** cordon `lab-worker3` and read its `spec.taints`. Find `node.kubernetes.io/unschedulable`. Predict whether a DaemonSet pod can still land on the cordoned node, then check. Explain why.
12. **Drain evictions leave a trail:** read about the `DisruptionTarget` pod condition in the Kubernetes docs. Explain how a monitoring system could use it to tell a drain from a crash.
13. **Graceful node shutdown:** on a kubeadm VM, set `shutdownGracePeriod` and `shutdownGracePeriodCriticalPods` in the kubelet configuration, then reboot a worker while the probe runs. On kind, read the same settings in the docs and explain what the kubelet does during a reboot.
14. **Non-graceful failure:** stop `lab-worker3` (on kind, `docker stop lab-worker3`; start it again when you finish). Record when the node turns NotReady and how long its pods stay Terminating. Then, as an on-call engineer who has confirmed the machine is really dead, add the `node.kubernetes.io/out-of-service:NoExecute` taint and record how quickly the pods are removed. Explain why that taint is dangerous if the node was only partitioned.

### 💥 Break it
- Create a **second** PDB that also selects the `checkout` pods, then drain. Read the error. Why can't the Eviction API handle two PDBs?
- Change the `checkout` PDB to `maxUnavailable: 0` and drain. What happens? How would a policy engine (Task 42) stop this from ever being merged?
- Run a bare pod (no controller) on a worker and drain that node without `--force`. Read the refusal. Why does drain protect bare pods, and what do you lose with `--force`?

### ✅ Prove it
- [ ] A probe log with 0 failures across 3 sequential drains. If it isn't 0, the root cause and your fix.
- [ ] The pod distribution before and after, with your explanation.
- [ ] The `ledger` stuck-drain message and your 3 options.
- [ ] `inventory` blocked under the default policy, then the drain succeeding with `AlwaysAllow`.
- [ ] Evidence that `delete` bypasses the PDB.
- [ ] Your runbook and the blocking-PDB query.
- [ ] The cordon taint on the node, and what the DaemonSet pod did.
- [ ] The node-failure timeline: NotReady time, Terminating duration, and removal time after the out-of-service taint.

```bash
kubectl get pdb -n t30
kubectl logs probe -n t30 | awk '$2 != "200"' | wc -l
kubectl get pods -n t30 -o wide --sort-by=.spec.nodeName
kubectl get pdb -A -o jsonpath='{range .items[?(@.status.disruptionsAllowed==0)]}{.metadata.namespace}/{.metadata.name}{"\n"}{end}'
```

### 🎤 Interview drill
1. What is a PodDisruptionBudget? What does it protect against, and what doesn't it?
2. A node drain is stuck. How do you debug and resolve it?
3. `minAvailable` or `maxUnavailable`: which do you prefer, and why?
4. What problem does `unhealthyPodEvictionPolicy` solve?
5. How do you make node maintenance zero-downtime end to end?
6. A node is down and its pods are stuck in Terminating. What do you do, and what must you confirm first?

<details><summary><b>Answer key</b></summary>

1. A PDB limits **voluntary disruptions that go through the Eviction API**: drains, cluster-autoscaler or Karpenter scale-down, and the descheduler. It does **not** protect against:
   - Node crashes and other involuntary disruptions.
   - `kubectl delete`.
   - Deployment rolling updates, which `maxUnavailable` governs.
2. Debug it:
   1. Read drain's output. It names the pod and the PDB.
   2. Run `kubectl get pdb -A` and look for ALLOWED DISRUPTIONS 0.
   3. Find out *why*: a single replica, unready pods, a PDB that's too strict, or replacement pods Pending elsewhere because there's no capacity.

   Then fix it, safest option first:
   1. Add capacity or replicas.
   2. Fix the unhealthy pods, or use `AlwaysAllow`.
   3. Relax the PDB temporarily, with a change record.
   4. Last resort: `--disable-eviction`, accepting the downtime.
3. Usually **`maxUnavailable`**. It scales with the replica count and never deadlocks a single replica the way `minAvailable: 1` does. Use `minAvailable` when you need an absolute quorum, e.g. 2 of 3 members.
4. With the default policy (`IfHealthyBudget`), once an app is below its budget, even its **unready** pods can't be evicted. A broken app then blocks node maintenance forever. `AlwaysAllow` lets unready pods be evicted, since they aren't serving traffic anyway.
5. End to end:
   - **Workload design:** at least 2 replicas, topology spread, a PDB with `maxUnavailable`, readiness probes, a `preStop` delay, and graceful SIGTERM handling with a long enough `terminationGracePeriodSeconds`.
   - **Platform:** spare capacity, one node at a time, drain timeouts, alerts on PDBs with 0 allowed disruptions, and a descheduler for rebalancing.

6. First confirm that the node is really dead, through power, network or hypervisor checks. A partitioned node can look the same from the control plane, and force-removing its pods can leave two copies of a stateful pod running. Once it's confirmed, apply the `node.kubernetes.io/out-of-service:NoExecute` taint so the pods are removed and their volumes detached. Remove the taint once the node is back and clean.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: inventory, namespace: t30}
spec:
  minAvailable: 2
  unhealthyPodEvictionPolicy: AlwaysAllow   # default is IfHealthyBudget
  selector: {matchLabels: {app: inventory}}
```
- `lifecycle: {preStop: {sleep: {seconds: 5}}}` needs v1.30+. On older clusters use `exec: {command: ["sleep", "5"]}`.
- To make a specific pod unready: `kubectl exec -n t30 <pod> -- curl -s -X POST localhost:9898/readyz/disable`.
- With `IfHealthyBudget`, an unready pod can be evicted only while `currentHealthy >= desiredHealthy`. Two unready pods out of 3, with `minAvailable: 2`, breaks that.
</details>

### 🚀 Stretch
Install the **Descheduler** (Helm chart `descheduler/descheduler`, run as a Job) with the `RemovePodsViolatingTopologySpreadConstraint` and `LowNodeUtilization` plugins.
1. Skew `checkout` by draining and uncordoning one node.
2. Run the descheduler.
3. Prove that it rebalances *through the Eviction API*, so it respects your PDBs.

---

## Task 31 — Cluster Administration: Upgrade, Renew, Back Up, Restore

**Level:** 🔴 Expert · **⏱️** 180 min · **Cluster:** your Option B VMs, or a **disposable** kind cluster `t31` (never your main `lab`)

### 🎯 Scenario
NovaCart runs self-managed kubeadm clusters in two data centres. An audit found three problems:
- Nobody has tested an etcd restore in 18 months.
- The certificates expire in 23 days.
- One cluster is a minor version behind.

You'll do the three core admin jobs end to end: **renew certificates**, **back up and restore etcd**, and **upgrade one minor version**. Then you'll write the runbooks.

### 🧠 You will master
- The kubeadm PKI layout and certificate lifetimes.
- Cert renewal, and which components need a restart.
- etcd snapshot and restore with `etcdctl`/`etcdutl`.
- What RPO means in practice.
- Static pods and mirror pods.
- The kubeadm upgrade flow: plan → apply → nodes.
- The version-skew policy, and pkgs.k8s.io per-minor repos.
- What to back up besides etcd.

> 🧑‍🏫 **Tutor's warning:** everything in this task is destructive. On kind, use a **separate** cluster so `lab` stays safe. If `t31` breaks badly, run `kind delete cluster --name t31` and start again. Recovering from a mess is part of the learning. Check your kubectl context before every destructive command.

### 🛠️ Mission

**Part 0 — A cluster one minor behind**
1. **VMs:** install kubeadm, kubelet and kubectl one minor *below* the newest, and `kubeadm init` with 1 control plane + 1 worker.

   **kind:**
   1. Pick the **previous-minor** node image from your kind version's release notes. For example, if `lab` runs v1.33.x, use `kindest/node:v1.32.x@sha256:…`.
   2. Create cluster `t31` with 1 control plane + 1 worker.
   3. Switch to `kubectl config use-context kind-t31`.

**Part A — Certificates**

2. Run `kubeadm certs check-expiration` on the control plane and answer:
   - Which certificates exist?
   - Which CA signs each one?
   - What are the lifetimes, CA vs leaf?
   - Which important client certificate is **not** in this list, and rotates by itself? (Hint: the kubelet's.)
3. Renew everything with `kubeadm certs renew all` and read kubeadm's final message.
   - **Before restarting anything**, check the end date of the certificate the apiserver serves on the wire.
   - Restart the control-plane static pods the safe way: move their manifests to `/root/manifests-off/` (**outside** `/etc/kubernetes/manifests`), wait ~20s, then move them back.
   - Check the end date again, and run `check-expiration` again.

   Which components hot-reload some certificates, and which only read them at startup? Why does kubeadm tell you to restart all of them?

**Part B — etcd backup & restore drill**

4. Create canary data **before** the backup:
   - Namespace `t31` with ConfigMap `before-backup` (value: the current time).
   - Deployment `canary` (nginx, 2 replicas).
5. Install the official `etcdctl` + `etcdutl` binaries on the control-plane node, matching your etcd version (see Hints).
   1. Take a snapshot with `etcdctl snapshot save` to `/root/snap.db`.
   2. Inspect it with `etcdutl snapshot status -w table`.
   3. Copy it **off the node**, because a backup on the machine you're protecting isn't a backup.
6. Make changes **after** the backup: create ConfigMap `after-backup` in `t31`, and delete Deployment `canary`. Then **restore**:
   1. `etcdutl snapshot restore` into a **new** data dir, `/var/lib/etcd-restored`. Pass the member's `--name`, `--initial-cluster` and `--initial-advertise-peer-urls`, copied from `etcd.yaml`.
   2. Stop the API server, controller-manager and scheduler by moving their manifests out.
   3. Point the `etcd-data` hostPath in `etcd.yaml` at the restored dir. Wait for etcd to come back (`crictl ps | grep etcd`).
   4. Move the other manifests back.
7. Verify:
   - `before-backup` and `canary` (with running pods) are back.
   - `after-backup` is **gone**.

   Write down your **RPO** in one sentence. What else would you need to rebuild a control-plane node from scratch?

**Part C — Upgrade one minor version**

8. Read the official version-skew policy. Write down the rules for:
   - kube-apiserver HA members.
   - controller-manager and scheduler.
   - kubelet and kube-proxy.
   - kubectl.

   Why is the order "control plane first, one minor at a time"?
9. Upgrade the control plane:
   1. Upgrade `kubeadm` to the latest patch of the next minor. On VMs, switch the pkgs.k8s.io repo to the new minor. On kind, download the binary from `dl.k8s.io`.
   2. Run `kubeadm upgrade plan`.
   3. Run `kubeadm upgrade apply vX.Y.Z`.
   4. Read what it changed: static manifests, CoreDNS, kube-proxy, and certificates (renewed automatically).
10. Upgrade the kubelets, **one node at a time**, control plane first, then the worker:
    1. Drain the node.
    2. On the worker only, run `kubeadm upgrade node`.
    3. Upgrade the `kubelet` (and `kubectl`) binaries.
    4. `systemctl daemon-reload && systemctl restart kubelet`.
    5. Uncordon the node.
11. Verify that `kubectl get nodes` shows the new version everywhere and that every `kube-system` pod is healthy.

**Part D — Runbooks**

12. Write three 1-page runbooks: *Certificate renewal*, *etcd restore* and *Minor upgrade*. Give each one pre-checks, steps, verification, and abort/rollback criteria.

13. **Pre-upgrade checks:** run `pluto detect-all-in-cluster` (or `kubent`) to find deprecated or removed APIs in the cluster. Run `kubectl get --raw='/readyz?verbose'` before and after the upgrade and compare the checks. Note that `kubectl get componentstatuses` is deprecated and unreliable, so use `/readyz` instead. Explain why a removed API can break workloads after an upgrade even when every pod is healthy.

### 💥 Break it
- **Where does state live?**
  1. Point `etcd-data` at an **empty** directory and restart the API server.
  2. Run `kubectl get ns,nodes,deploy -A`. If kubectl says `Forbidden`, ask yourself where your admin's RBAC binding is stored.
  3. What happens to the running pods?
  4. Point it back at the restored data and restart the API server again.
- **Static vs mirror pods:**
  1. `kubectl delete pod kube-scheduler-<node> -n kube-system`. What happens?
  2. Move `kube-scheduler.yaml` out of the manifests directory, then create a Deployment. What happens to its pods?
  3. Move the manifest back.

  Explain the difference between the two outcomes.

### ✅ Prove it
- [ ] `check-expiration` before and after, and the on-the-wire end date before and after the restart.
- [ ] The snapshot status table; restore evidence (`before-backup` and `canary` present, `after-backup` absent); your RPO statement.
- [ ] `kubectl get nodes -o wide` showing the new version on both nodes.
- [ ] Your skew-policy table and three runbooks.
- [ ] A deprecated-API scan result, and the `/readyz?verbose` output before and after the upgrade.

```bash
docker exec t31-control-plane kubeadm certs check-expiration
PORT=$(docker port t31-control-plane 6443/tcp | head -1 | cut -d: -f2)
echo | openssl s_client -connect 127.0.0.1:$PORT 2>/dev/null | openssl x509 -noout -enddate
kubectl --context kind-t31 get cm,deploy -n t31
kubectl --context kind-t31 get nodes -o wide
```

### 🎤 Interview drill
1. Walk me through upgrading a kubeadm cluster by one minor version.
2. What is the Kubernetes version-skew policy?
3. How do you back up and restore etcd? What else must you back up?
4. The control-plane certificates have expired. What are the symptoms, and how do you recover?
5. What RPO and RTO does your etcd backup strategy give you, and how would you improve them?

<details><summary><b>Answer key</b></summary>

1. The upgrade, in order:
   1. Read the release notes for removed APIs; tools like `pluto` and `kubectl-convert` help.
   2. Back up etcd.
   3. Switch the package repo to the next minor.
   4. Upgrade kubeadm on the first control plane, then run `kubeadm upgrade plan` and `kubeadm upgrade apply vX.Y.Z`.
   5. On the other control planes, run `kubeadm upgrade node`.
   6. For each node, control planes first, then workers: drain → upgrade kubelet/kubectl → `daemon-reload` + restart kubelet → uncordon.

   Go one minor at a time and verify between steps.
2. The skew rules:
   - **kube-apiserver HA members:** within 1 minor of each other.
   - **controller-manager, scheduler, cloud-controller-manager:** never newer than the apiserver; at most 1 minor older.
   - **kubelet and kube-proxy:** never newer than the apiserver; up to **3** minors older (since v1.28; previously 2).
   - **kubectl:** within ±1 minor of the apiserver.
3. **Back up:** run `etcdctl snapshot save` (with endpoint and certs) on a schedule. Store the snapshots off-cluster and encrypted, because they contain every Secret. **Test restores regularly.**

   **Restore:**
   1. `etcdutl snapshot restore` into a new data dir with the correct member flags.
   2. With the API servers stopped, point etcd at the restored dir.
   3. Restart the control-plane components.

   **Also back up:**
   - `/etc/kubernetes/pki`, especially the CA keys.
   - The kubeadm config.
   - The encryption-at-rest config.
   - Workloads: GitOps plus Velero, because PV data isn't in etcd.
4. **Symptoms:**
   - kubectl fails with `x509: certificate has expired or is not yet valid`.
   - Control-plane components can't talk to the apiserver.
   - Kubelets go NotReady if their client certs expired; they're normally auto-rotated.

   **Fix:**
   1. Run `kubeadm certs renew all` on each control-plane node.
   2. Restart the static pods.
   3. Update the kubeconfigs: copy the new `admin.conf` to `~/.kube/config`.

   **Prevention:**
   - kubeadm renews certificates on every upgrade, so regular upgrades keep them fresh.
   - Monitor expiry, e.g. with the `apiserver_client_certificate_expiration_seconds` metric or an x509 exporter.
5. **RPO** is the backup interval: hourly snapshots mean you can lose up to 60 minutes of changes. GitOps can replay most desired state. **RTO** is the time to restore, restart and reconcile.

   To improve both:
   - Take snapshots more often.
   - Keep copies off-site.
   - Run automated restore tests.
   - Run HA etcd (3 or 5 members), so a full restore is rarely needed.
   - Use GitOps, so the cluster can be rebuilt from Git.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
# t31.yaml — kind create cluster --name t31 --image kindest/node:<previous-minor-tag> --config t31.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
```
```bash
# Install etcdctl/etcdutl on the node, matching the etcd version in the etcd image tag
ETCD_VER=v$(kubectl --context kind-t31 -n kube-system get pod etcd-t31-control-plane \
  -o jsonpath='{.spec.containers[0].image}' | sed 's/.*://; s/-.*//')
docker exec t31-control-plane sh -c "curl -sL https://github.com/etcd-io/etcd/releases/download/$ETCD_VER/etcd-$ETCD_VER-linux-amd64.tar.gz | tar xz -C /tmp && cp /tmp/etcd-$ETCD_VER-linux-amd64/etcdctl /tmp/etcd-$ETCD_VER-linux-amd64/etcdutl /usr/local/bin/"

# On the node (docker exec -it t31-control-plane bash):
etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /root/snap.db
etcdutl snapshot status /root/snap.db -w table
grep -E -- '--(name|initial-cluster|initial-advertise-peer-urls)=' /etc/kubernetes/manifests/etcd.yaml
etcdutl snapshot restore /root/snap.db --data-dir /var/lib/etcd-restored \
  --name t31-control-plane --initial-cluster t31-control-plane=https://<IP>:2380 \
  --initial-advertise-peer-urls https://<IP>:2380
cp /etc/kubernetes/manifests/etcd.yaml /root/etcd.yaml.bak          # backup OUTSIDE the manifests dir
sed -i 's#path: /var/lib/etcd$#path: /var/lib/etcd-restored#' /etc/kubernetes/manifests/etcd.yaml

# Back on your machine: the off-node copy
docker cp t31-control-plane:/root/snap.db ./snap.db
```
- Use `arm64` instead of `amd64` in the download URLs on ARM machines.
- Upgrading binaries on kind: `curl -L -o /usr/bin/kubeadm https://dl.k8s.io/release/vX.Y.Z/bin/linux/amd64/kubeadm && chmod +x /usr/bin/kubeadm`. Do the same for `kubelet`.
- kind's environment may trip some preflight checks. Read each one and skip only that check, with `--ignore-preflight-errors=<CheckName>`. kubeadm pulls new images, so the node needs internet access (or your proxy).
- In a 2-node cluster, pods evicted from the worker go Pending until you uncordon it. Production clusters need spare capacity for this.
- **VMs (apt):** the repos are per minor. Change `/v1.32/` to `/v1.33/` in `/etc/apt/sources.list.d/kubernetes.list`, run `apt-get update`, then `apt-mark unhold kubeadm && apt-get install -y kubeadm='1.33.x-*' && apt-mark hold kubeadm`.
- Short on RAM? Stop the `lab` node containers while you work (`docker stop lab-control-plane lab-worker lab-worker2 lab-worker3`) and `docker start` them afterwards. kind clusters usually come back fine.
</details>

### 🚀 Stretch
**Automate the backups.** Write a **CronJob** that:
- Is pinned to the control-plane node (nodeSelector + toleration).
- Runs the etcd image and mounts the etcd certs plus a hostPath backup directory.
- Takes an hourly snapshot and keeps only the last 24.

Then add a monthly **restore test** to your runbook. An untested backup is a rumour.

When you're done, run `kind delete cluster --name t31` and `kubectl config use-context kind-lab`.

---

## Task 32 — Cluster Networking & CoreDNS: Follow the Packet, Fix the DNS

**Level:** 🔴 Expert · **⏱️** 120 min · **Namespaces:** `t32`, `t32-corp`

### 🎯 Scenario
"The network is slow" tickets land on your desk every week. Last week it was DNS (it's always DNS). A service calling an external API sent about 10 DNS queries per request, and CoreDNS hit its CPU limit at peak.

Your mission:
1. Trace one request from pod to pod across nodes, at every hop.
2. Fix the DNS amplification.
3. Add a corporate stub domain.
4. Survive a CoreDNS outage.

### 🧠 You will master
- Pod network namespaces and veth pairs.
- Calico routing: per-node IP blocks, IPIP tunnels.
- kube-proxy Service NAT: `KUBE-SERVICES` → `KUBE-SVC-*` → `KUBE-SEP-*`.
- conntrack.
- `tcpdump` on a node through `kubectl debug node`.
- `resolv.conf`, search domains and `ndots:5`.
- CoreDNS plugins: `log`, `forward`, `cache`, `reload`.
- Stub domains.
- DNS failure symptoms.
- NodeLocal DNSCache.

### 🛠️ Mission

**Part A — Follow the packet**
1. In `t32`, deploy:
   - `echo`: agnhost `netexec --http-port=8080`, 2 replicas, with a ClusterIP Service on port 80 → 8080. Name the Service port `http`, because SRV records need a named port. Make sure at least one `echo` pod runs on a node **other than** `lab-worker`.
   - A client pod `c` (agnhost, `args: ["pause"]`) pinned to `lab-worker`.
2. Map the path with real values:
   - **Inside `c`:** run `ip addr` and `ip route`. The default gateway is `169.254.1.1`, an address no interface has. Why does it work? (Proxy ARP on the host-side veth.)
   - **On the node:** run `docker exec lab-worker ip route`. Find the route to `c`'s IP (a `cali*` interface) and the route to the other node's pod block (via `tunl0` = IPIP).
   - **Service NAT:** run `docker exec lab-worker iptables-save -t nat | grep 't32/echo'`. Follow `KUBE-SERVICES` → `KUBE-SVC-…` → `KUBE-SEP-…` (DNAT) and explain the `--probability` rules.
3. Capture the traffic:
   1. Open a node debug shell: `kubectl debug node/lab-worker -it --image=nicolaka/netshoot --profile=sysadmin`.
   2. In it, run `tcpdump -ni any 'tcp port 80 or tcp port 8080'`.
   3. From `c`, curl `http://echo.t32/hostname` several times.

   Answer:
   - Where do you see the ClusterIP, and where only pod IPs?
   - For the cross-node request, what does `tcpdump -ni eth0 ip proto 4` (IPIP) show?
   - Find the connection with `conntrack -L -d <ClusterIP>`.
4. Draw the full packet walk for both the request and the reply, with real IPs at every hop.

**Part B — DNS amplification**

5. Read `c`'s `/etc/resolv.conf`. Explain `search` and `options ndots:5`.
6. Turn on CoreDNS query logging: add the `log` plugin to the Corefile with `kubectl -n kube-system edit cm coredns`. The `reload` plugin applies it within about 30–45s.
7. From `c`, resolve an external name the way an app does: `curl -s -o /dev/null -m 5 http://example.com`. Count the CoreDNS log lines that mention `example.com`.
   - Which names were queried, and in which order?
   - Do any search domains come from your **host** (e.g. a corporate domain)?
8. Fix it, and measure each option:
   - **(a)** A trailing dot: `example.com.`
   - **(b)** A new client pod with `dnsConfig.options: [{name: ndots, value: "1"}]`.
   - **(c)** Explain why NodeLocal DNSCache helps even where (a) and (b) aren't possible.

**Part C — Stub domain for corporate DNS**

9. In `t32-corp`, run a fake corporate DNS server:
   - CoreDNS `registry.k8s.io/coredns/coredns:v1.11.3`.
   - A Corefile that answers `ldap.corp.internal → 10.10.10.10` from the `hosts` plugin and listens on port **1053**, which avoids needing privileges for port 53.
   - Service `corp-dns` on port 53 → 1053, for both UDP and TCP.
10. Add a `corp.internal:53` server block to the **cluster** Corefile that forwards to the `corp-dns` ClusterIP. Verify with `dig +short ldap.corp.internal` from `c`.

**Part D — CoreDNS outage drill**

11. Scale CoreDNS to 0: `kubectl -n kube-system scale deploy coredns --replicas=0`. From `c`, compare:
    - `curl -m 10 http://echo.t32/hostname`
    - `curl -m 10 http://<echo ClusterIP>/hostname`

    How long does a failing lookup take? What would users and dashboards show?
12. Scale it back to 2. Write the alerts you'd want: kube-dns has 0 endpoints; the rate of `coredns_dns_responses_total{rcode="SERVFAIL"}`; a synthetic DNS probe.

**Part E — Discovery records and host networking**

13. **Service and pod records:** resolve `_http._tcp.echo.t32.svc.cluster.local` with `dig SRV` and read the port and target it returns. Then resolve `c` by its pod IP in the pod-DNS form (the IP with dashes, then `.t32.pod.cluster.local`). Explain which records CoreDNS creates for a ClusterIP Service, which for a headless Service, and which for pods.
14. **Host-networked pods:** run a pod with `hostNetwork: true` and check its `/etc/resolv.conf` and whether it can resolve `echo.t32`. Then set `dnsPolicy: ClusterFirstWithHostNet` and compare. Explain why hostNetwork pods need this setting to use cluster DNS.

### 💥 Break it
- **The Corefile time bomb.**
  1. Put a typo in the Corefile, e.g. `forwrd . /etc/resolv.conf`. Does DNS break immediately? Check the CoreDNS logs.
  2. Now run `kubectl -n kube-system rollout restart deploy coredns`. What happens, and why is this so dangerous in production?
  3. Fix it fast.
- Create a pod with `dnsPolicy: Default` and curl `http://echo.t32/`. Why does it fail? When are `Default`, or `None` plus `dnsConfig`, the right choice?

### ✅ Prove it
- [ ] The packet-walk diagram with real IPs, an excerpt of the iptables chain, and tcpdump lines showing the ClusterIP vs pod IPs and the IPIP traffic.
- [ ] DNS query counts for one external lookup: default vs trailing dot vs `ndots: 1`.
- [ ] `dig ldap.corp.internal` returning `10.10.10.10` through the stub domain.
- [ ] An outage symptoms table, plus your alert definitions.
- [ ] Your Corefile time-bomb explanation.
- [ ] The SRV record for the named port, and the pod A record for `c`.
- [ ] The `hostNetwork` DNS comparison: `ClusterFirst` vs `ClusterFirstWithHostNet`.

```bash
docker exec lab-worker iptables-save -t nat | grep 't32/echo'
kubectl exec -n t32 c -- cat /etc/resolv.conf
kubectl logs -n kube-system -l k8s-app=kube-dns --since=2m | grep -c example.com
kubectl exec -n t32 c -- dig +short ldap.corp.internal
```

### 🎤 Interview drill
1. Pod A runs `curl http://orders`. Walk me through everything that happens.
2. What is `ndots:5`, and how does it hurt? How do you fix it?
3. How does kube-proxy implement a Service? Compare iptables, IPVS, nftables and eBPF (Cilium).
4. Users see random 5-second delays on DNS. What are the causes and fixes?
5. How do you make the cluster resolve on-prem names like `*.corp.internal`?
6. A large upload hangs between two pods, but small requests work. What do you check first?

<details><summary><b>Answer key</b></summary>

1. **DNS:**
   1. The resolver reads `resolv.conf`. Because of the search list and `ndots:5`, it tries `orders.<ns>.svc.cluster.local` first.
   2. It queries the kube-dns ClusterIP, which is DNATed to a CoreDNS pod.
   3. It gets back the Service's ClusterIP.

   **Connect:**
   1. The client opens a TCP connection to `ClusterIP:80`.
   2. On the *source* node, iptables/nftables (or eBPF) DNATs it to one endpoint's `podIP:targetPort`, and conntrack records the translation.
   3. The CNI routes the packet: through veths on the same node, or across nodes through an overlay (IPIP/VXLAN) or BGP routes.
   4. The packet reaches the destination pod's veth and the app.

   The reply is reverse-NATed by conntrack, so the client only ever sees the ClusterIP. NetworkPolicy is enforced by the CNI along the way.
2. A name with fewer than 5 dots is first tried with every search domain appended. So an external name causes 3–5 wasted NXDOMAIN lookups, each sent twice (A and AAAA), before the real one.

   Fixes:
   - Use FQDNs with a trailing dot.
   - Lower `ndots` via `dnsConfig`.
   - Run NodeLocal DNSCache.
   - Use CoreDNS `autopath`.
   - Cache in the client.
3. kube-proxy modes:
   - **iptables:** sequential chains, with random probabilities to pick an endpoint. Rule updates get slow on big clusters.
   - **IPVS:** an in-kernel L4 load balancer with hash lookups and several algorithms.
   - **nftables** (GA in v1.33): maps and sets instead of linear chains, and much faster updates.
   - **eBPF** (e.g. Cilium's kube-proxy replacement): load-balances at the socket level and skips much of the conntrack/NAT work. It gives the best performance and observability (Hubble).
4. Causes:
   - **The classic one:** a conntrack race. When parallel A and AAAA UDP queries share one socket (glibc), one packet gets dropped, and the resolver waits for its 5s timeout.
   - CoreDNS is overloaded or CPU-throttled.
   - There are too few CoreDNS replicas.
   - The upstream DNS is slow.
   - `ndots` amplification multiplies the load.

   Fixes:
   - NodeLocal DNSCache, which uses TCP upstream and no conntrack on the pod-to-local path.
   - `options single-request-reopen`.
   - Scale CoreDNS, and don't give it tight CPU limits.
   - Watch `coredns_dns_request_duration_seconds` and the `coredns_forward_*` metrics.
5. Add a stub domain: a `corp.internal:53 { forward . <on-prem DNS IPs>; cache }` server block in the CoreDNS Corefile. Make sure firewalls let CoreDNS pods reach those IPs. On managed clusters, use the provider's mechanism, e.g. AKS's `coredns-custom` ConfigMap or GKE's kube-dns stub domains / Cloud DNS.

6. Suspect an MTU mismatch first. Packets bigger than the path MTU are dropped, or fragmentation is blocked, so small requests pass and large ones hang. Compare the MTU on the pod interface, the overlay (VXLAN and IPIP add overhead) and the host NIC. Then reproduce it with `ping -M do -s <size>`, lowering the size until the ping succeeds.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
apiVersion: v1
kind: Pod
metadata: {name: c, namespace: t32}
spec:
  nodeName: lab-worker
  containers:
  - {name: c, image: registry.k8s.io/e2e-test-images/agnhost:2.40, args: ["pause"]}
```
```
# Corefile for the fake corporate DNS (t32-corp)
corp.internal:1053 {
    hosts {
        10.10.10.10 ldap.corp.internal
    }
    log
}

# Extra server block for the CLUSTER Corefile (kube-system/coredns ConfigMap)
corp.internal:53 {
    errors
    cache 30
    forward . <corp-dns ClusterIP>
}
```
- The corp CoreDNS container needs `args: ["-conf", "/etc/coredns/Corefile"]`, with the ConfigMap mounted at `/etc/coredns`.
- Check Calico's encapsulation with `kubectl get ippools.crd.projectcalico.org -o yaml`. Look at `ipipMode` and `vxlanMode`.
- `dig` ignores the search list by default (add `+search` to use it). curl and most apps go through the normal resolver, which applies search domains and `ndots`.
- The `kubectl debug node` pod stays after you exit. Delete it: `kubectl get pods | grep node-debugger`.
- Remove the `log` plugin when you're done. Query logging is expensive at scale.
</details>

### 🚀 Stretch
Install **NodeLocal DNSCache**: take `nodelocaldns.yaml` from `kubernetes/kubernetes` under `cluster/addons/dns/nodelocaldns`, and replace the `__PILLAR__…__` placeholders as the docs describe. Re-run the external-lookup test and compare the latency and the CoreDNS query counts. Explain how NodeLocal DNSCache avoids the conntrack race.

**Alternative:** switch kube-proxy to `nftables` mode (GA in v1.33) and compare `nft list ruleset` with the iptables chains you traced.

---

## Task 33 — CRDs & Operators: Build Your Own Operator

**Level:** 🔴 Expert · **⏱️** 180 min · **Namespace:** `t33`

### 🎯 Scenario
NovaCart's marketing team launches a microsite every week. Each launch is a ticket to the platform team: a Deployment, a Service, a ConfigMap, a DNS entry, and the cleanup nobody remembers.

You'll turn that into a self-service API, `kind: Website`, with:
- Server-side validation.
- An operator that reconciles it, cleans up after itself and survives restarts.

### 🧠 You will master
- CRD design: group/version/kind, scope, structural schema, defaults.
- CEL validation rules, including immutability with `oldSelf`.
- Printer columns.
- The `status` and `scale` subresources.
- The reconcile loop: level-triggered and idempotent.
- ownerReferences and garbage collection.
- Finalizers.
- `observedGeneration` and conditions.
- Operator RBAC.
- Debugging stuck deletions.
- CRD versioning.

### 🛠️ Mission

**Part A — Design the API**
1. Write the CRD `websites.novacart.io`: version `v1alpha1`, Namespaced, kind `Website`, short name `ws`.

   **Spec fields:**
   - `domain`: string, required, maxLength 253, must match a DNS name ending in `.novacart.io`.
   - `replicas`: integer from 1 to 10, default 2.
   - `image`: string, default `nginx:1.27-alpine`.
   - `content`: string, maxLength 2048.

   **Status fields:** `availableReplicas`, `phase`, `observedGeneration`, `conditions`.

   **CEL rules:**
   - `domain` is **immutable**: a transition rule using `oldSelf`.
   - A domain starting with `shop.` needs `replicas >= 2`.

   **Printer columns:** Domain, Replicas, Available, Phase, Age.

   **Subresources:**
   - `status`.
   - `scale`: spec `.spec.replicas`, status `.status.availableReplicas`.
2. Test the API **before** any operator exists:
   1. Run `kubectl explain website.spec`.
   2. Create a valid `ws/promo` and check that the defaults were applied.
   3. Try four invalid changes:
      - A bad domain.
      - `replicas: 50`.
      - A `shop.` site with 1 replica.
      - Changing the `domain` of an existing site.
   4. Does `kubectl scale ws/promo --replicas=3` work?
   5. Try to set `.status.phase` with `kubectl edit`. What happens, and why?

**Part B — Write the operator**

3. Build it with **kopf** (Python, fastest to learn) or **kubebuilder** (Go, what most production operators use). Run it **locally** against your kubeconfig first.

   For each Website, it must ensure:
   - ConfigMap `<name>-html`, with `index.html` = `spec.content`.
   - Deployment `<name>`, with the replicas and image from the spec and the ConfigMap mounted at `/usr/share/nginx/html`.
   - Service `<name>` on port 80.
   - All three **owned** by the Website, through ownerReferences.
   - Status: `availableReplicas`, `phase` (`Progressing`/`Ready`), `observedGeneration`, and a `Ready` condition.
4. Make it **level-triggered**: drift must be fixed even when no Website changed. Use a periodic resync, or watch the owned Deployments.

   Test: run `kubectl scale deploy promo --replicas=5` and `kubectl delete svc promo`. The operator must restore both.
5. Add a **finalizer** that "deregisters the domain" on delete. For example, the operator adds an entry to a ConfigMap `dns-registry` on create, and removes it on delete.

**Part C — Prove it's a good operator**

6. **Idempotency:** restart the operator 3 times. There must be no duplicate resources, and the owned Deployment's `resourceVersion` must not change when nothing changed.
7. **Generation tracking:** change `spec.content`.
   - Watch `metadata.generation` and `status.observedGeneration` converge.
   - Check that the new page is served (port-forward + curl).
8. **Finalizer behaviour:** stop the operator and delete `ws/promo`. It hangs in `Terminating`. What do you see in `metadata`? Start the operator again and watch the deletion complete and the `dns-registry` entry disappear.
9. **Ship it:**
   1. Build an image and load it: `kind load docker-image website-operator:0.1 --name lab`.
   2. Run it in-cluster as a Deployment with its own ServiceAccount and **least-privilege** RBAC.
   3. Show the result of `kubectl auth can-i --list --as=system:serviceaccount:t33:website-operator -n t33`.

### 💥 Break it
- Remove the operator's permission on `websites/status`. What breaks? What *doesn't* break (resources still get created!)? How would a user or an alert notice? (Hint: `observedGeneration`.)
- **The stuck namespace.**
  1. Scale the in-cluster operator to 0 while a Website still exists, then delete the namespace `t33`.
  2. Diagnose the stuck namespace from its `status.conditions`.
  3. Resolve it properly by running the operator **locally**. Its in-cluster copy lives in the namespace being deleted.
  4. Your delete handler must tolerate already-deleted objects. Does it?

  When is force-removing finalizers acceptable, and what does it leak?

### ✅ Prove it
- [ ] `kubectl get ws` showing your printer columns, the four rejected objects with their messages, and a working `kubectl scale ws`.
- [ ] Operator logs for: create, drift fix (scale + deleted Service), content change, finalizer.
- [ ] `generation` equal to `observedGeneration` after updates.
- [ ] Owned resources garbage-collected after a delete.
- [ ] The in-cluster operator with least-privilege RBAC (`can-i --list` output).
- [ ] Your stuck-namespace diagnosis.

```bash
kubectl get ws -n t33
kubectl get ws promo -n t33 -o jsonpath='{.metadata.generation} {.status.observedGeneration} {.status.phase}{"\n"}'
kubectl get deploy,svc,cm -n t33 -o custom-columns=NAME:.metadata.name,OWNER-KIND:.metadata.ownerReferences[0].kind,OWNER:.metadata.ownerReferences[0].name
kubectl get ns t33 -o jsonpath='{range .status.conditions[*]}{.type}: {.message}{"\n"}{end}'
```

### 🎤 Interview drill
1. What's the difference between a CRD, a controller and an operator?
2. What makes a good reconcile loop?
3. What are finalizers, and why do namespaces get stuck in `Terminating`?
4. How do you evolve a CRD from `v1alpha1` to `v1` without breaking users?
5. When should you **not** write an operator?

<details><summary><b>Answer key</b></summary>

1. They're layers:
   - A **CRD** extends the API with a new type: storage, validation and REST endpoints. It has no behaviour of its own.
   - A **controller** is a loop that watches objects and drives the actual state toward the desired state.
   - An **operator** is controllers + CRDs that encode the operational knowledge for one application: backups, failover, upgrades. Examples: CloudNativePG, Prometheus Operator.
2. A good reconcile loop:
   - Is **level-triggered**: it reconciles the full desired state rather than reacting to diffs.
   - Is **idempotent**: create-or-update, or server-side apply.
   - Sets ownerReferences on children, so garbage collection works.
   - Uses finalizers only for *external* cleanup.
   - Writes status through the status subresource, with `observedGeneration` and conditions.
   - Requeues with backoff and never blocks.
   - Uses leader election for HA, least-privilege RBAC, and exposes metrics.
3. A finalizer is an entry in `metadata.finalizers`. A delete only sets `deletionTimestamp`, then waits until every finalizer has been removed by its controller.

   If that controller is gone (an uninstalled operator, a broken webhook, an unavailable aggregated API), the object stays `Terminating`, and so does its namespace.

   Diagnose through the namespace's `status.conditions`: `NamespaceContentRemaining`, `NamespaceFinalizersRemaining`, or discovery failures. Fix the controller. Force-removing finalizers skips the cleanup and can leak external resources.
4. Evolve it in steps:
   1. Add the new version next to the old one (`served: true`), keeping exactly one `storage: true`.
   2. If the schemas differ, add a **conversion webhook**.
   3. Migrate stored objects to the new storage version.
   4. Mark the old version `deprecated` (with a `deprecationWarning`).
   5. Stop serving the old version only once clients have moved.

   Never make a breaking change *within* a version.
5. Don't write one when:
   - Templating (Helm/Kustomize) plus GitOps covers the need, with no ongoing operational logic.
   - A mature operator already exists.
   - Your team can't run it as a production service, with on-call, upgrades and RBAC reviews.
   - A CronJob or a policy engine's generate rule would do.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
# CRD fragment (inside spec.versions[0])
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [domain]
              x-kubernetes-validations:
              - rule: "!self.domain.startsWith('shop.') || self.replicas >= 2"
                message: "shop sites need at least 2 replicas"
              properties:
                domain:
                  type: string
                  maxLength: 253
                  pattern: '^([a-z0-9-]+\.)+novacart\.io$'
                  x-kubernetes-validations:
                  - {rule: "self == oldSelf", message: "domain is immutable"}
                replicas: {type: integer, minimum: 1, maximum: 10, default: 2}
                image: {type: string, default: "nginx:1.27-alpine"}
                content: {type: string, maxLength: 2048}
            status:
              type: object
              x-kubernetes-preserve-unknown-fields: true   # kopf also stores its own progress here
      subresources:
        status: {}
        scale: {specReplicasPath: .spec.replicas, statusReplicasPath: .status.availableReplicas}
      additionalPrinterColumns:
      - {name: Domain, type: string, jsonPath: .spec.domain}
      - {name: Replicas, type: integer, jsonPath: .spec.replicas}
      - {name: Available, type: integer, jsonPath: .status.availableReplicas}
      - {name: Phase, type: string, jsonPath: .status.phase}
      - {name: Age, type: date, jsonPath: .metadata.creationTimestamp}
```
```python
# kopf skeleton (pip install kopf kubernetes; run: kopf run --standalone -n t33 operator.py)
import kopf

@kopf.on.create('novacart.io', 'v1alpha1', 'websites')
@kopf.on.update('novacart.io', 'v1alpha1', 'websites')
@kopf.on.resume('novacart.io', 'v1alpha1', 'websites')
def reconcile(spec, name, namespace, body, meta, patch, logger, **_):
    # 1. build desired ConfigMap / Deployment / Service as dicts
    # 2. kopf.adopt(child, owner=body)            -> ownerReferences + namespace
    # 3. create-or-patch each child (kubernetes client); tolerate 409/404
    # 4. patch.status['observedGeneration'] = meta['generation']
    ...

@kopf.timer('novacart.io', 'v1alpha1', 'websites', interval=30)
def resync(**kwargs):        # level-triggered drift correction
    ...

@kopf.on.delete('novacart.io', 'v1alpha1', 'websites')
def deregister(spec, logger, **_):   # kopf adds a finalizer automatically for delete handlers
    ...
```
- **kubebuilder route:**
  ```bash
  kubebuilder init --domain novacart.io
  kubebuilder create api --group web --version v1alpha1 --kind Website
  ```
  Use `controllerutil.CreateOrUpdate` + `SetControllerReference`, and `Owns(&appsv1.Deployment{})`, which gives you the level-triggered watches.
- **kopf RBAC:**
  - Cluster-wide: `list`/`watch` on `customresourcedefinitions`.
  - Namespaced: `create` on `events`, plus your own resources: `websites`, `websites/status`, `deployments`, `services`, `configmaps`.
  - `--standalone` means kopf needs no peering CRDs.
- Images built locally and loaded with `kind load` need `imagePullPolicy: IfNotPresent` (the default for non-`latest` tags).
</details>

### 🚀 Stretch
**Version the API.** Add `v1beta1`, in which `content` is renamed to `html`.
1. Write a conversion webhook; kubebuilder can scaffold one with `kubebuilder create webhook --conversion`.
2. Make `v1beta1` the storage version.
3. Prove that existing objects can be read at **both** versions (`kubectl get websites.v1alpha1.novacart.io` and `websites.v1beta1.novacart.io`).

Explain why storage-version migration matters before you stop serving `v1alpha1`.

---

## Task 34 — Kustomize: One Base, Three Environments, Zero Copy-Paste

**Level:** 🟠 Advanced · **⏱️** 90 min · **Namespaces:** `t34-dev`, `t34-staging`, `t34-prod`

### 🎯 Scenario
NovaCart's `catalog` service has three almost-identical YAML folders, one each for dev, staging and prod, and they've drifted apart:
- A memory-limit fix reached prod but never staging.
- A debug flag from staging leaked into prod.

You'll replace the copies with **one base, three overlays and reusable components**. Config changes must roll out automatically, and every change must be reviewed as a diff before it touches the cluster.

### 🧠 You will master
- Bases and overlays.
- `namespace`, `labels` (with `includeSelectors: false`) vs the deprecated `commonLabels`.
- `images` and `replicas`.
- Strategic-merge vs JSON 6902 patches, and patch `target`s.
- `configMapGenerator`/`secretGenerator` with hash suffixes, and `behavior: merge`.
- Components.
- `replacements`.
- `kubectl kustomize`, `kubectl diff -k`, `kubectl apply -k`.
- The HPA vs `replicas` conflict.

### 🛠️ Mission

**Part A — The base**
1. Build `t34/base/`:
   - Deployment `catalog`: label and selector `app: catalog`, one container also named `catalog` running `ghcr.io/stefanprodan/podinfo:6.6.0` on port 9898, with `envFrom` a ConfigMap `catalog-config`.
   - Service `catalog` on port 9898.
   - A `configMapGenerator` that builds `catalog-config` from `config.env`, containing `PODINFO_UI_MESSAGE=hello from base` and `PODINFO_UI_COLOR=#34577c`.
2. Render it with `kubectl kustomize t34/base`. Find the **hash suffix** on the ConfigMap's name. Then find where Kustomize rewrote the Deployment's reference to match it.

**Part B — Three overlays**

3. Create `overlays/dev`, `overlays/staging` and `overlays/prod`:

   | | dev | staging | prod |
   |---|---|---|---|
   | namespace | `t34-dev` | `t34-staging` | `t34-prod` |
   | label `env` | dev | staging | prod |
   | image tag | 6.7.0 | 6.7.0 | 6.6.0 |
   | replicas | 1 | 2 | 3 |
   | UI message | `dev` | `staging` | `prod` |
   | extras | — | — | PDB, resource limits, anti-affinity, a Secret |

   Build them with these Kustomize features:
   - `labels` with `includeSelectors: false`.
   - The `images` and `replicas` fields.
   - `configMapGenerator` with `behavior: merge`.
   - Prod's resource limits as a **strategic-merge** patch file.
   - Prod's `podAntiAffinity` as an inline **JSON 6902** patch.
   - A `secretGenerator` that reads `api-key.txt`. Add that file to `.gitignore`.
4. Create the three namespaces first. `kubectl diff` does a server-side dry run, so it fails if the namespace doesn't exist.

   Then review before you apply: run `kubectl diff -k overlays/prod` (the first time, everything shows as new), then `kubectl apply -k`. Deploy all three environments.

**Part C — Components and replacements**

5. Create two components (`kind: Component`):
   - `components/debug`: adds a `netshoot` sidecar. Use it in **dev only**.
   - `components/hpa`: adds an HPA (min 2, max 6, CPU 70%). Use it in **staging and prod**.

   Prod now has `replicas: 3` but an HPA minimum of 2. With no load, the HPA scales prod down to 2 after its scale-down window (about 5 minutes). Then re-apply prod and watch `kubectl get hpa,deploy -n t34-prod -w`.
   - Who wins, and for how long?
   - Fix the conflict.
6. Prod needs an audit label `app.kubernetes.io/version` on the Deployment that always matches the running image tag. Add a `replacements` rule that copies the tag from the container image (`delimiter: ':'`, `index: 1`).

   To test it, temporarily set prod's `images:` tag to `6.7.0` and render the overlay. Does the label say `6.6.0` (the base's tag) or `6.7.0`? What does that tell you about the order in which Kustomize runs its transformers? Set the tag back afterwards.

**Part D — The safe change workflow**

7. Start the probe in `t34-prod` against `http://catalog:9898/`. Change prod's UI message, then run `diff -k` and `apply -k`.
   - Do the pods roll **automatically**? Why?
   - `curl` the endpoint and check the new message.
   - What happened to the **old** ConfigMap? Who cleans it up?

8. **Name and annotation transformers:** in `overlays/dev`, add `namePrefix: dev-` and a `commonAnnotations` entry for a `team` annotation. Render the overlay and list every field Kustomize changed, including the Deployment's references to the ConfigMap. Explain why `commonAnnotations` leaves selectors alone while the deprecated `commonLabels` field changed them. Then read the `helmCharts` field in the Kustomize docs, and explain when you would inflate a Helm chart from Kustomize instead of rendering it with Helm alone.

### 💥 Break it
- Replace prod's `labels` with `commonLabels: {team: catalog}` and apply. Read the error. Why are Deployment selectors immutable, and how does `labels` with `includeSelectors: false` avoid this?
- Set `generatorOptions: {disableNameSuffixHash: true}`, change the message and apply. Do the pods pick up the change? What does this tell you about running pods and ConfigMap-based env vars?

### ✅ Prove it
- [ ] The tree of `base/`, `overlays/` and `components/`, with no duplicated YAML.
- [ ] The three environments running with different tags, replicas and messages.
- [ ] `kubectl diff -k` output reviewed before a prod change.
- [ ] An automatic rollout on a config change, and the new message served.
- [ ] The HPA/replicas fix, the replacement label, and the `commonLabels` error explained.
- [ ] The rendered `namePrefix` and annotation changes, with every changed reference listed.

```bash
for e in dev staging prod; do kubectl get deploy catalog -n t34-$e -o jsonpath='{.metadata.namespace} {.spec.replicas} {.spec.template.spec.containers[0].image} {.metadata.labels.app\.kubernetes\.io/version}{"\n"}'; done
kubectl kustomize t34/overlays/prod | grep -E 'image:|name: catalog-config|env:'
kubectl diff -k t34/overlays/prod
kubectl exec -n t34-prod probe -- curl -s catalog:9898/ | grep message
```

### 🎤 Interview drill
1. Kustomize vs Helm: when do you use each? Can you combine them?
2. Why do generated ConfigMaps get a hash suffix, and what's the catch?
3. Strategic-merge patch vs JSON 6902 patch: when do you use each?
4. What are Components, and when are they better than more overlays?
5. Your HPA keeps getting reset to 3 replicas after every deploy. Why?

<details><summary><b>Answer key</b></summary>

1. **Helm** templates, packages and manages release lifecycles (install, upgrade, rollback, hooks). It's ideal for distributing third-party apps with many options.

   **Kustomize** patches plain YAML without templates and is built into kubectl. It's ideal for your own apps' environment differences, and for last-mile patches on third-party YAML, including rendered Helm charts (`helmCharts`, or as a Helm post-renderer).

   Many teams use both: Helm for vendor charts, Kustomize for in-house apps and overlays, and Argo CD renders both.
2. When the content changes, the name changes. The pod template then changes, which triggers an **automatic rollout**. A rollback to an old ReplicaSet also gets the old, matching ConfigMap.

   The catch:
   - Old ConfigMaps pile up and need pruning (GitOps prune or label-based cleanup).
   - Anything that references the ConfigMap by a fixed name breaks.
3. **Strategic merge** is a YAML fragment merged by keys; lists merge by `name`. It's readable and great for built-in types. It can't easily delete fields or target list positions, and on CRDs without merge keys it replaces whole lists.

   **JSON 6902** uses precise operations (`add`, `remove`, `replace`, `test`) on exact paths, including list indexes and `/-` to append. Use it for CRDs, deletions and precise inserts.
4. Components are reusable, optional feature bundles (debug, HPA, monitoring, TLS) that you mix into any overlay. Without them, you get an explosion of environment × feature overlays and copy-pasted patches.
5. The manifest sets `replicas` (in YAML or through Kustomize's `replicas:` field), so every apply or sync puts that value back over the HPA's. Remove `replicas` from Git for HPA-managed workloads, or tell Argo CD to ignore `/spec/replicas`. Watch out for a one-time reset when you first remove the field.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: t34-prod
resources: [../../base, pdb.yaml]
components: [../../components/hpa]
labels:
- pairs: {env: prod}
  includeSelectors: false
  includeTemplates: true
images:
- {name: ghcr.io/stefanprodan/podinfo, newTag: "6.6.0"}
replicas:
- {name: catalog, count: 3}           # remember Part C, step 5
configMapGenerator:
- {name: catalog-config, behavior: merge, literals: ["PODINFO_UI_MESSAGE=prod"]}
secretGenerator:
- {name: catalog-secret, files: [api-key.txt]}
patches:
- path: resources-patch.yaml          # strategic merge: containers matched by name
- target: {kind: Deployment, name: catalog}
  patch: |-
    - op: add
      path: /spec/template/spec/affinity
      value:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              topologyKey: kubernetes.io/hostname
              labelSelector: {matchLabels: {app: catalog}}
replacements:
- source:
    kind: Deployment
    name: catalog
    fieldPath: spec.template.spec.containers.[name=catalog].image
    options: {delimiter: ":", index: 1}
  targets:
  - select: {kind: Deployment, name: catalog}
    fieldPaths: ["metadata.labels.[app.kubernetes.io/version]"]
    options: {create: true}
```
```yaml
# components/debug/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
patches:
- target: {kind: Deployment, name: catalog}
  patch: |-
    - op: add
      path: /spec/template/spec/containers/-
      value: {name: debug, image: nicolaka/netshoot, command: ["sleep", "86400"]}
```
- The HPA needs metrics-server, which you installed in Task 13.
- `kubectl apply -k` doesn't delete objects that you remove from the kustomization. GitOps tools (Task 35) prune them for you.
</details>

### 🚀 Stretch
**Last-mile patching of a third-party chart.**
1. Add a `helmCharts:` entry that inflates the official podinfo Helm chart (repo `https://stefanprodan.github.io/podinfo`).
2. Patch it from an overlay: add a toleration, and change the resources.
3. Build it with `kustomize build --enable-helm` (standalone kustomize).

Explain when this beats forking the chart.

---

## Task 35 — GitOps, CI/CD & Deployment Strategies: Git Is the Only Way to Prod

**Level:** 🔴 Expert · **⏱️** 180 min · **Namespaces:** `argocd`, `t35-dev`, `t35-staging`, `t35-prod`

### 🎯 Scenario
NovaCart deploys with `kubectl apply` from engineers' laptops, and nobody knows exactly what's running in prod. Last month an engineer hot-fixed prod with `kubectl edit`, and the next deploy silently overwrote the fix.

You'll make **Git the only way to change prod**:
- Argo CD continuously reconciles the cluster from Git.
- CI builds, scans and proposes changes, but never touches the cluster.
- Every rollback is a `git revert`.

### 🧠 You will master
- GitOps principles: declarative, versioned, pulled, continuously reconciled.
- Argo CD Applications: automated sync, `prune`, `selfHeal`, health vs sync status.
- Drift detection.
- ApplicationSets.
- Sync waves and hooks (PreSync/PostSync).
- Rollback by Git revert.
- The CI/CD split: image-tag promotion and immutable tags.
- Blue-green with plain Services.
- Secrets in GitOps.

> 🧑‍🏫 **Tutor's note:** you need a Git repo that Argo CD can read. Use a **private** repo on GitHub or GitLab that contains **only these lab manifests**, never company code. Alternatively, run Gitea inside the cluster. Give Argo CD a read-only deploy key or token.

### 🛠️ Mission

**Part A — Bootstrap**
1. Install Argo CD (see Hints), install the `argocd` CLI, port-forward `svc/argocd-server`, log in, and **change the admin password**.
2. Create repo `novacart-gitops` with `apps/catalog/`. Put your Task 34 Kustomize tree there, with the namespaces renamed to `t35-*`.
3. Create Application `catalog-dev`:
   - Path: `apps/catalog/overlays/dev`.
   - Destination namespace: `t35-dev`.
   - `syncPolicy.automated: {prune: true, selfHeal: true}`.
   - `syncOptions: [CreateNamespace=true]`.

   Watch it sync.

**Part B — Drift, self-heal, prune**

4. Create drift three ways: `kubectl scale`, `kubectl set env`, and deleting the Service. What does Argo CD do each time, and how fast?

   Then turn **off** `selfHeal` and drift again. Read `argocd app diff catalog-dev` and the OutOfSync status.
5. **Prune:** delete a manifest from Git and watch Argo CD remove the resource.

   Then protect a resource you never want auto-deleted (e.g. a PVC) with the annotation `argocd.argoproj.io/sync-options: Prune=false`.
6. Write your **emergency-change procedure** for a GitOps world: a fast-track PR, who approves, and when (and how) you'd pause auto-sync with an audit trail.

**Part C — ApplicationSet & promotion**

7. Replace the single Application with an **ApplicationSet** that generates `catalog-dev`, `catalog-staging` and `catalog-prod`. Use a list generator or a git directory generator.

   **Bonus:** make prod **manual-sync only**, either with `templatePatch` (goTemplate) or as a separate Application.
8. **Promote a release:**
   1. Bump dev's image tag with a commit and verify it.
   2. Promote to staging, then prod, with PRs.
   3. Roll prod back with **`git revert`** and time it.

   Now try `argocd app rollback` while auto-sync is on. What happens, and why?

**Part D — Waves & hooks**

9. Add ordering:
   - Put the ConfigMap in sync wave `-1`.
   - Add a `PreSync` hook Job `db-migrate` (busybox: `echo migrating; sleep 10`) with `hook-delete-policy: BeforeHookCreation`.
   - Add a `PostSync` Job `smoke-test` that curls the Service and fails on anything but 200.

   Watch the order in `argocd app get`.
10. Commit a new image tag **and** a failing `db-migrate` (`exit 1`).
    - Does the Deployment update?
    - Why does this protect prod?
    - Why must the migration still be backward compatible? (Task 39 covers expand/contract.)

**Part E — CI and blue-green**

11. Write a CI pipeline (GitHub Actions or GitLab CI) for the **app** repo with these stages:
    1. Lint and test.
    2. Build.
    3. Trivy scan: fail on CRITICAL, with `--ignore-unfixed`.
    4. Push the image tagged with the **git SHA**.
    5. Check out the GitOps repo and run `kustomize edit set image` in `overlays/dev`.
    6. Commit as a bot.
    7. Prod promotion goes through a PR.

    CI never gets cluster credentials. Run it if you can; otherwise review it line by line.
12. **Blue-green in Git:**
    - Two Deployments: `catalog-blue` (6.6.0) and `catalog-green` (6.7.0).
    - Service `catalog-live` selects `version: blue`; Service `catalog-preview` selects green.
    - Run the probe against `catalog-live`.
    - Switch `catalog-live` to green with a commit, then revert it.

    Count probe failures and the time each switch took. What does blue-green cost, and what can't it protect you from?

**Part F — Patterns for real clusters**

13. **App of Apps:** create a root Application `root` that points at a folder of Application manifests (one per environment). Sync it once and show how the child apps appear. Explain how App of Apps differs from the ApplicationSet in Part C, and when you'd choose each.
14. **Ignore what the HPA owns:** once `catalog` has an HPA, Argo CD with `selfHeal` keeps resetting `replicas`. Reproduce the fight. Then compare two fixes: remove `replicas` from the manifest, so Git no longer owns the number, or keep it and add `ignoreDifferences` on `/spec/replicas`. Which one would you pick, and what happens on a fresh deploy with each?
15. **Server-side apply and dry runs:** set `ServerSideApply=true` in `syncOptions` on one application, and explain what changes about field ownership. Then run `kubectl apply --dry-run=server -f` on a bad change (for example, an invalid label value) and read the admission error before the change is ever merged.

### 💥 Break it
- Commit a broken manifest, e.g. `apiVersion: apps/v2`. What does Argo CD show? Is the running app affected?
- Make two Applications manage the same Deployment. What does Argo CD warn about, and what is the tug-of-war you'd see? How do AppProjects and "one owner per resource" prevent it?

### ✅ Prove it
- [ ] `argocd app list` showing 3 apps from one ApplicationSet, all Synced/Healthy.
- [ ] Evidence of drift being reverted, and of pruning.
- [ ] A PreSync failure blocking a rollout, and the PostSync smoke test passing.
- [ ] `git log` showing the revert, and your time-to-rollback.
- [ ] The CI pipeline file, with a Trivy gate and an automated tag bump.
- [ ] The blue-green switch, with the probe's failure count.
- [ ] The App of Apps tree, with the child applications it created.
- [ ] The HPA fight reproduced, and the fix showing Argo CD staying Synced while the HPA changes `replicas`.

```bash
kubectl get applications,applicationsets -n argocd
argocd app list
argocd app history catalog-prod
argocd app get catalog-dev --show-operation
```

### 🎤 Interview drill
1. What is GitOps? How is it different from a CI pipeline running `kubectl apply`?
2. How do you manage secrets with GitOps?
3. How do you promote a release across environments?
4. Rolling vs blue-green vs canary: when do you use each?
5. How do you roll back in GitOps? Why not `kubectl rollout undo`?
6. Should Git hold `replicas` for a Deployment that an HPA manages?

<details><summary><b>Answer key</b></summary>

1. In GitOps, the desired state is **declared in Git**, so it's versioned, reviewed and audited. An in-cluster agent **pulls** it and **continuously reconciles**, detecting drift and healing it.

   A push pipeline is different:
   - CI holds cluster credentials, so a compromised CI system means a compromised cluster.
   - It applies once and never corrects drift.
   - Nothing guarantees that the cluster matches Git.
2. **Never put plain Secrets in Git.** The options:
   - **Sealed Secrets:** encrypted to the cluster's key.
   - **SOPS** (with age or KMS), through an Argo CD plugin.
   - **External Secrets Operator**, syncing from Vault or a cloud secret manager, so Git holds only references. This is the most common at scale.

   Also restrict who can deploy what with RBAC and AppProjects.
3. **Build once**, then promote the same immutable tag (or digest) by changing each environment's overlay through PRs. Automate dev; gate staging and prod with approvals, tests and SLO checks. Tools like Kargo, Argo CD Image Updater or CI bots help. Never rebuild per environment.
4. Each strategy trades off differently:
   - **Rolling:** the default and cheap. Old and new versions serve together, and a rollback is another rollout.
   - **Blue-green:** a full parallel stack, with instant switch and rollback. It needs 2× capacity, and all users move at once.
   - **Canary:** a small percentage first, judged by metrics. It has the smallest blast radius but needs traffic splitting and good metrics (Task 39).

   All three need backward-compatible database changes.
5. `git revert` the change, and Argo CD syncs the previous state. Git stays the source of truth and the audit log.

   `kubectl rollout undo` and `argocd app rollback` create **drift**:
   - With self-heal on, Argo CD immediately re-applies Git's (bad) state.
   - With it off, the cluster silently diverges from Git.

6. No. Git describes the desired state, and the HPA changes `replicas` at runtime. If the manifest keeps a number, a GitOps sync with `selfHeal` keeps overwriting the HPA's decisions. Either remove `replicas` from the manifest, or tell Argo CD to ignore `/spec/replicas` with `ignoreDifferences`.
</details>

<details><summary><b>💡 Hints</b></summary>

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8443:443 &
argocd login localhost:8443 --username admin --insecure
```
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: {name: catalog, namespace: argocd}
spec:
  goTemplate: true
  generators:
  - list:
      elements:
      - {env: dev}
      - {env: staging}
      - {env: prod}
  template:
    metadata: {name: 'catalog-{{.env}}'}
    spec:
      project: default
      source:
        repoURL: https://github.com/<you>/novacart-gitops.git
        targetRevision: main
        path: 'apps/catalog/overlays/{{.env}}'
      destination: {server: https://kubernetes.default.svc, namespace: 't35-{{.env}}'}
      syncPolicy:
        automated: {prune: true, selfHeal: true}
        syncOptions: [CreateNamespace=true]
```
- Hook annotations:
  - `argocd.argoproj.io/hook: PreSync`
  - `argocd.argoproj.io/hook-delete-policy: BeforeHookCreation`
  - `argocd.argoproj.io/sync-wave: "-1"`
- Trivy gate: `trivy image --exit-code 1 --severity CRITICAL --ignore-unfixed "$IMAGE"`.
- Tag bump: `cd apps/catalog/overlays/dev && kustomize edit set image ghcr.io/stefanprodan/podinfo=ghcr.io/stefanprodan/podinfo:6.7.0`.
- Pin an Argo CD version for anything long-lived. `stable` is fine for a lab.
</details>

### 🚀 Stretch
**Secrets the GitOps way.**
1. Install the **External Secrets Operator** (Helm repo `https://charts.external-secrets.io`).
2. Create a `ClusterSecretStore`. Use the Vault from Task 28's Stretch, or ESO's built-in `fake` provider.
3. Commit an `ExternalSecret`, let Argo CD deploy it, and prove the repo holds **no secret values**.

Then explain how secret rotation flows end to end.

---

## Task 36 — Observability Stack: Metrics, Logs & Alerts That Tell a Story

**Level:** 🔴 Expert · **⏱️** 180 min · **Namespaces:** `monitoring`, `t36`

### 🎯 Scenario
NovaCart's on-call engineers get 200 alerts a week and ignore most of them. Last Friday, `shop` returned errors for 40 minutes before a customer complained. No alert fired, because a label typo meant Prometheus had **silently stopped scraping `shop`** weeks earlier.

You'll build an observability stack where:
- Every page is **actionable** and links to a **runbook**.
- **Missing data** is itself an alert.
- On-call can go from page → dashboard → logs → root cause in **under 5 minutes**.

### 🧠 You will master
- The kube-prometheus-stack architecture: Prometheus Operator, Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics.
- ServiceMonitor and PrometheusRule CRDs, and the **label selectors** that wire them up (the #1 gotcha).
- PromQL: `rate`, ratios, `histogram_quantile`, `by` aggregations; recording rules.
- RED for services, USE for resources; CPU throttling.
- Alert design: symptoms over causes, `for`, severity, runbooks, routing, grouping, inhibition, silences, the Watchdog (dead man's switch).
- Loki and Alloy: labels vs log content, LogQL filters, parsers and metric queries.
- Cardinality: what it is, how to find it, how to cut it.

### 🛠️ Mission

**Part A — Stand up the stack**
1. Install **kube-prometheus-stack** as release `kps` in `monitoring`, using the values file in the Hints. It adds Loki as a Grafana data source and routes `t36` alerts to a webhook sink.
   - Port-forward Prometheus (`svc/prometheus-operated 9090`), Alertmanager (`svc/alertmanager-operated 9093`) and Grafana (`svc/kps-grafana 3000:80`).
   - Get the Grafana admin password from Secret `kps-grafana`.
2. Open Prometheus → **Status → Targets**. On kind, several targets are **down**: etcd, kube-scheduler, kube-controller-manager and kube-proxy.
   - Explain why: they bind their metrics endpoints to `127.0.0.1`.
   - Fix kube-proxy properly: set `metricsBindAddress: 0.0.0.0:10249` in ConfigMap `kube-proxy` (namespace `kube-system`), then restart the DaemonSet.
   - For the control-plane components, decide what you'd do in production. Either bind to the node IP and firewall the port, or disable those scrapes on managed clusters where you can't reach them anyway (chart values `kubeEtcd.enabled`, `kubeScheduler.enabled`, `kubeControllerManager.enabled`).
3. Draw the path a metric takes: app `/metrics` → Service → ServiceMonitor → Prometheus Operator → generated scrape config → TSDB → rule evaluation → Alertmanager → receiver.

**Part B — Instrument `shop`**

4. In `t36`, deploy:
   - `shop`:
     - podinfo `6.7.0`, 2 replicas, container name `shop`;
     - `command: ["./podinfo", "--port=9898", "--level=debug"]`;
     - requests `cpu: 100m, memory: 64Mi`, limits `memory: 128Mi`.
   - A Service `shop`, labelled `app: shop`, with a **named** port `http`.
   - The `traffic` Deployment from the Hints. Its `ERROR_PCT` and `SLOW_PCT` env vars control what share of requests hit `/status/500` and `/delay/2`.

   `curl` `/metrics` and find the request counter and the latency histogram. On podinfo 6.x these are `http_requests_total{status}` and `http_request_duration_seconds_bucket`; confirm on your version.
5. Create a ServiceMonitor for `shop` **without** the `release: kps` label. Does the target appear?
   - Explain why from the Prometheus CR: `kubectl get prometheus -n monitoring -o yaml | grep -A3 serviceMonitorSelector`.
   - Add the label and watch the target appear.
   - Then create a **PodMonitor** for the `traffic` Deployment, which has no Service, and explain when a PodMonitor is the right choice over a ServiceMonitor.
6. Write the queries:
   - **RED:** requests per second, error ratio (5xx ÷ all), p99 latency.
   - **USE** for the shop pods: CPU usage vs request, CPU **throttling** ratio, working-set memory vs limit, restarts.

   Then make the RED queries **recording rules**: `shop:http_requests:rate5m`, `shop:http_errors:ratio_rate5m`, `shop:http_latency:p99_5m`. Why do recording rules matter at scale?

**Part C — Alerts that page the right person for the right reason**

7. Write a PrometheusRule (labelled `release: kps`) with three alerts:

   | Alert | Condition | Severity |
   |---|---|---|
   | `ShopHighErrorRate` | 5xx ratio > 5% for 2m | `page` |
   | `ShopHighLatencyP99` | p99 > 1s for 5m | `ticket` |
   | `ShopTargetMissing` | no healthy `shop` target for 5m: `absent(up{job="shop"} == 1)` | `page` |

   Every alert needs:
   - a `namespace: t36` label (aggregated expressions lose it, and routing depends on it);
   - a `summary` that shows the current value;
   - a `runbook_url`.
8. Deploy the alert sink (Hints). Set `ERROR_PCT=10` on `traffic` and time the whole chain:

   errors start → alert **pending** → **firing** → Alertmanager → JSON arrives at the sink.

   Explain each delay: scrape interval, the `rate` window, `evaluation_interval`, `for`, `group_wait`. Then set `ERROR_PCT=0` and catch the **resolved** notification.
9. Write the runbook `shop-high-error-rate.md`. Cover:
   - what the alert means;
   - user impact;
   - which dashboards and queries to open;
   - likely causes;
   - mitigation;
   - when to escalate, and to whom.
10. Alertmanager hygiene:
    - Create a **silence** for a planned maintenance window, with `amtool` or the UI.
    - Add an **inhibition rule**: while `ShopTargetMissing` fires, suppress `ShopHighErrorRate` for the same namespace.
    - Explain `group_by`, `group_wait`, `group_interval` and `repeat_interval` in one sentence each.

**Part D — Logs that complete the story**

11. Install **Loki** (monolithic, filesystem storage, `auth_enabled: false`) and **Grafana Alloy** (a 1-replica Deployment using `loki.source.kubernetes`) from the Hints. Check that logs arrive: Grafana → Explore → Loki → `{namespace="t36"}`.
12. Practise LogQL:
    - Look at one raw podinfo log line first.
    - Parse and filter it: `{namespace="t36", app="shop"} | json | uri=~"/status/5.."`.
    - Turn it into a metric: failing requests per pod per minute with `sum by (pod) (count_over_time(... [1m]))`.

    Why must `uri` be **parsed at query time** rather than become a Loki **label**?
13. **The story drill.**
    1. Build one Grafana dashboard, `Shop — RED + USE + Logs`: RED rows from your recording rules, USE rows, a logs panel and a `$namespace` variable.
    2. Save it as JSON in a ConfigMap labelled `grafana_dashboard: "1"` in `monitoring`, so the dashboard lives as code.
    3. Have a friend (or your future self, without peeking) apply **one** of these:
       - `ERROR_PCT=15`;
       - `SLOW_PCT=20`;
       - shop's CPU limit set to `50m`;
       - shop's memory limit set to `8Mi`.
    4. Find which one it was **using only Grafana**, and time yourself.

### 💥 Break it
- **Lose the rules.** Remove `release: kps` from your PrometheusRule and set `ERROR_PCT=20`. Nothing pages: it's the Friday outage again. How would you have known? Consider:
  - the Watchdog (dead man's switch);
  - `promtool check rules` and `promtool test rules` in CI;
  - checking that the operator actually loaded your rule groups;
  - `absent()` alerts.

  Put the label back.
- **Flapping.** Set `for: 0m` on `ShopHighErrorRate` and `ERROR_PCT=5`, right on the threshold. Count the notifications over 15 minutes. Then fix the flapping with `for`, `keep_firing_for` or a multi-window rule (Task 38).

### ✅ Prove it
- [ ] The pipeline drawing, with the down targets explained or fixed.
- [ ] The `shop` target UP, and the missing-label gotcha demonstrated.
- [ ] Recording rules and three alerts loaded; the firing → resolved chain timed, with every delay explained.
- [ ] The runbook, a silence and an inhibition rule.
- [ ] LogQL queries returning data, and the dashboard provisioned from a ConfigMap.
- [ ] The story drill solved with Grafana alone, and your time recorded.
- [ ] The `traffic` PodMonitor target, and the reason you'd pick a PodMonitor over a ServiceMonitor.

```bash
kubectl get servicemonitor,prometheusrule -n t36 --show-labels
kubectl -n monitoring port-forward svc/prometheus-operated 9090 >/dev/null & sleep 2
curl -s localhost:9090/api/v1/query --data-urlencode 'query=up{job="shop"}' | jq -r '.data.result[] | "\(.metric.pod) \(.value[1])"'
curl -s localhost:9090/api/v1/rules | jq -r '.data.groups[].rules[] | select(.name | test("^(Shop|shop:)")) | "\(.name) \(.health) \(.state // "-")"'
kubectl logs -n monitoring deploy/alert-sink --tail=300 | grep -o 'alertname[^,]*' | sort | uniq -c
```

### 🎤 Interview drill
1. Walk me through how a metric gets from a pod to a page in kube-prometheus-stack.
2. RED, USE and the four golden signals: what's the difference, and when do you use each?
3. Prometheus uses 40 GB of RAM and keeps getting OOMKilled. What's going on, and how do you fix it?
4. How do you design alerting that people trust, without alert fatigue?
5. Loki vs Elasticsearch: why does Loki care so much about labels?

<details><summary><b>Answer key</b></summary>

1. The path, step by step:
   - The app exposes `/metrics`.
   - A **ServiceMonitor** selects the Service by label. The **Prometheus Operator** turns it into scrape config, but only if the Prometheus CR's `serviceMonitorSelector` matches the ServiceMonitor's labels (in kps, `release: <release>`).
   - Prometheus scrapes every pod behind the Service and stores the samples in its TSDB.
   - It evaluates **PrometheusRules** every evaluation interval. An alert is *pending* until `for` has elapsed, then *firing*.
   - The alert goes to **Alertmanager**, which dedups, groups, inhibits, applies silences, and routes it to a receiver (pager, chat, webhook).
2. They cover different things:
   - **RED** (Rate, Errors, Duration) is for request-driven **services**; it's what users feel.
   - **USE** (Utilisation, Saturation, Errors) is for **resources**: CPU, memory, disks, NICs, node pools.
   - The **golden signals** (latency, traffic, errors, saturation) are Google SRE's superset.

   **Page on RED/SLO symptoms. Diagnose with USE** and use it for capacity planning.
3. Almost always **cardinality**: too many unique series.
   - **Causes:** labels with unbounded values (user IDs, full URLs, pod IPs, error messages), or high churn (frequent deployments, short-lived jobs).
   - **Diagnose:** `prometheus_tsdb_head_series`, `topk(10, count by (__name__)({__name__=~".+"}))`, and the TSDB status page.
   - **Fix:**
     - `metricRelabelings` to drop the metric or label;
     - fix the instrumentation;
     - set limits (`sampleLimit`, `labelLimit`);
     - long term, shard, or remote-write to Thanos, Mimir or VictoriaMetrics.
4. Make every alert earn its place:
   - Alert on **symptoms** users feel; use causes for diagnosis.
   - Every page must be **urgent, actionable and have a runbook**. Anything else is a ticket.
   - Use `for` or burn rates to ignore blips.
   - Use routing, grouping and inhibition so one incident means one page.
   - Detect missing data with a **dead man's switch** and `absent()`.
   - Review noisy alerts every week, and delete or tune them.
   - Track pages per shift as a health metric.
5. **Elasticsearch** indexes the full text of every log: powerful but expensive.

   **Loki** indexes only a small **label set** and stores compressed chunks. You filter by labels, then grep the content. That makes it cheap and simple, as long as labels stay low-cardinality:
   - Good labels: namespace, app, container.
   - Never labels: request IDs, user IDs.

   High-cardinality labels create millions of tiny streams and kill Loki. Parse fields at query time (`| json`) or use structured metadata.
</details>

<details><summary><b>💡 Hints</b></summary>

```yaml
# kps-values.yaml
grafana:
  additionalDataSources:
  - {name: Loki, type: loki, access: proxy, url: "http://loki-gateway.monitoring.svc"}
alertmanager:
  config:
    route:
      receiver: "null"                 # lab only; a real default route goes to a team channel
      group_by: [alertname, namespace]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      routes:
      - receiver: sink
        matchers: ['namespace = "t36"']
    receivers:
    - name: "null"
    - name: sink
      webhook_configs:
      - {url: "http://alert-sink.monitoring.svc:8080/", send_resolved: true}
```
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace -f kps-values.yaml
kubectl -n monitoring create deployment alert-sink --image=mendhak/http-https-echo:44 --port=8080
kubectl -n monitoring expose deployment alert-sink --port=8080
kubectl -n monitoring get secret kps-grafana -o jsonpath='{.data.admin-password}' | base64 -d; echo
```
```yaml
# traffic.yaml — apply with -n t36
apiVersion: apps/v1
kind: Deployment
metadata: {name: traffic}
spec:
  selector: {matchLabels: {app: traffic}}
  template:
    metadata: {labels: {app: traffic}}
    spec:
      containers:
      - name: traffic
        image: curlimages/curl:8.8.0
        env:
        - {name: ERROR_PCT, value: "0"}     # % of requests sent to /status/500
        - {name: SLOW_PCT, value: "0"}      # % of requests sent to /delay/2
        command: ["sh", "-c"]
        args:
        - |
          i=0
          while true; do
            i=$(( (i + 1) % 100 ))
            if   [ "$i" -lt "$ERROR_PCT" ]; then p=/status/500
            elif [ "$i" -lt $((ERROR_PCT + SLOW_PCT)) ]; then p=/delay/2
            else p=/; fi
            curl -s -o /dev/null "http://shop:9898$p"
            sleep 0.1
          done
```
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: {name: shop, namespace: t36, labels: {release: kps}}
spec:
  selector: {matchLabels: {app: shop}}
  endpoints:
  - {port: http, interval: 15s}         # the Service port *name*, not its number
---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata: {name: shop, namespace: t36, labels: {release: kps}}
spec:
  groups:
  - name: shop.recording
    rules:
    - record: shop:http_errors:ratio_rate5m
      expr: |
        sum(rate(http_requests_total{namespace="t36",status=~"5.."}[5m]))
          / sum(rate(http_requests_total{namespace="t36"}[5m]))
    - record: shop:http_latency:p99_5m
      expr: histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{namespace="t36"}[5m])))
  - name: shop.alerts
    rules:
    - alert: ShopHighErrorRate
      expr: shop:http_errors:ratio_rate5m > 0.05
      for: 2m
      labels: {severity: page, namespace: t36}
      annotations:
        summary: 'shop 5xx ratio is {{ $value | humanizePercentage }}'
        runbook_url: https://github.com/<you>/runbooks/blob/main/shop-high-error-rate.md
```
- **Throttling ratio:** `sum by (pod) (rate(container_cpu_cfs_throttled_periods_total{namespace="t36",container="shop"}[5m])) / sum by (pod) (rate(container_cpu_cfs_periods_total{namespace="t36",container="shop"}[5m]))`. It only exists once the container has a CPU limit, and that absence is a clue in itself.
- **Silence:** `amtool silence add alertname=ShopHighErrorRate --duration=1h --comment="planned maintenance" --alertmanager.url=http://localhost:9093`.

```yaml
# loki-values.yaml (community chart; keys change between versions, so check the chart README)
deploymentMode: Monolithic            # older grafana/loki charts: SingleBinary
loki:
  auth_enabled: false
  commonConfig: {replication_factor: 1}
  storage: {type: filesystem}
  schemaConfig:
    configs:
    - {from: "2024-04-01", store: tsdb, object_store: filesystem, schema: v13, index: {prefix: loki_index_, period: 24h}}
singleBinary: {replicas: 1}
backend: {replicas: 0}
read: {replicas: 0}
write: {replicas: 0}
chunksCache: {enabled: false}
resultsCache: {enabled: false}
lokiCanary: {enabled: false}
test: {enabled: false}
---
# alloy-values.yaml
controller: {type: deployment, replicas: 1}   # loki.source.kubernetes tails logs via the API: one instance, no duplicates
alloy:
  configMap:
    content: |
      discovery.kubernetes "pods" {
        role = "pod"
      }
      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_label_app"]
          target_label  = "app"
        }
      }
      loki.source.kubernetes "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [loki.write.default.receiver]
      }
      loki.write "default" {
        endpoint {
          url = "http://loki-gateway.monitoring.svc/loki/api/v1/push"
        }
      }
```
```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install loki grafana-community/loki -n monitoring -f loki-values.yaml
helm upgrade --install alloy grafana/alloy -n monitoring -f alloy-values.yaml
kubectl -n monitoring create configmap shop-dashboard --from-file=shop.json
kubectl -n monitoring label configmap shop-dashboard grafana_dashboard=1
```
- In production, run Alloy (or Fluent Bit) as a **DaemonSet** that tails `/var/log/pods` on each node, or turn on Alloy clustering. Tailing every pod through the API server doesn't scale.
</details>

### 🚀 Stretch
**Add traces, the third pillar.**
1. Deploy an OpenTelemetry Collector and Grafana Tempo.
2. Enable podinfo's OpenTelemetry tracing. Check its README for the current flag or env var.
3. Link the three pillars: logs → traces with Loki **derived fields**, and metrics → traces with **exemplars**.

Then explain head-based vs tail-based sampling, and when you'd pay for tail sampling.

---

## Task 37 — Microservices Troubleshooting: The Broken Boutique Challenge

**Level:** 🔴 Expert · **⏱️** 150 min · **Namespace:** `t37`

### 🎯 Scenario
NovaCart has acquired a startup whose shop runs as 11 microservices: Google's open-source **Online Boutique**. On handover night, a message arrives: *"the site is broken."* There are no docs, no dashboards, and the original team has left.

A script will inject **4 random faults out of 7**. Your job:
- Find and fix all four within **45 minutes**.
- Prove each fix.
- Keep an incident log as you go.

This is exactly what live "debugging round" interviews and real on-call shifts feel like.

### 🧠 You will master
- Mapping an unknown system's dependencies from its manifests.
- Outside-in troubleshooting: user symptom → failing call → dependency → Service → EndpointSlice → pod → config.
- Reading failure signatures:
  - `connection refused` vs `i/o timeout`;
  - gRPC `Unavailable`;
  - OOMKilled and CPU throttling;
  - `ImagePullBackOff`, `CrashLoopBackOff` (read `logs --previous`), `CreateContainerConfigError` (a missing ConfigMap or Secret key), `Pending` with `FailedScheduling`, and stalled rollouts.
  - `Forbidden` from RBAC, and `Evicted` pods.
- Finding **what changed**: rollout history, events, ReplicaSet ages, `managedFields`, and diffing live state against the source of truth.
- Minimal, reversible fixes, and professional verification.

### 🛠️ Mission

**Part A — Recon (while everything still works)**
1. Create `t37` and deploy Online Boutique (Hints). Wait until every Deployment is Available. Port-forward `svc/frontend 8080:80`, browse the shop and **complete a purchase**.
2. Build the **dependency map** from the `*_ADDR` environment variables (jq one-liner in the Hints) and draw it.
   - Which services must be up for the **home page** to render?
   - Which for **checkout**?
3. Test graceful degradation. Scale `adservice` to 0 for a minute: does the home page still load? Repeat with `currencyservice`, then restore both. Mark each dependency as **hard** (page fails) or **soft** (page degrades).
4. Record your healthy baseline:
   - pod and restart counts;
   - the home page's status and timing: `curl -s -o /dev/null -w '%{http_code} %{time_total}\n' localhost:8080/`;
   - a few lines of `loadgenerator` logs (container `main`).

**Part B — The challenge (45 minutes)**

5. Save `break-boutique.sh` from the Hints, run it once, and start a timer. Rules:
   - Ideally, ask a friend to run it, so you don't even know the candidate faults.
   - Don't decode `.answers.b64` until you're done.
   - No `kubectl diff` against the upstream manifest yet; that's Part D.
6. Keep an **incident log** as you work:

   | Time | Observation | Hypothesis | Test | Result |
   |---|---|---|---|---|

7. Work outside-in:
   1. The symptom: which page or action fails, and the exact error text.
   2. The logs of the component that reports it.
   3. The dependency it calls.
   4. That dependency's Service, EndpointSlice, pods, events and config.

   Use `kubectl logs --previous` for a crash loop, and `kubectl debug` with a copy of the pod when a container has no shell or dies before you can exec into it.

    For each fault, record the **evidence** that proves it, the **minimal fix** (restore a value; don't delete and recreate), and the **verification**.

   Some faults are **silent**: nothing user-visible breaks. Find them anyway.
8. Score yourself:

   | Item | Points |
   |---|---|
   | Fault found, with evidence | +20 each |
   | Fault fixed and verified | +5 each |
   | Finished within 45 min | +10 |
   | Each peek at the answers or the script | −10 |
   | Each change to something that wasn't broken | −5 |

   Target: **90+** out of 110.

**Part C — Prove recovery**

9. Declare "resolved" only when all of these are true:
   - every Deployment shows `updated == ready == desired`;
   - no pods are restarting;
   - a full purchase works;
   - `loadgenerator` logs show no new failures;
   - no ReplicaSet is stuck half-rolled-out.

   Then decode `.answers.b64` and compare.

**Part D — Find what changed, the fast way**

10. Reset (Hints), rerun the script, and this time start with **"what changed?"**:
    - `kubectl diff -n t37 -f <upstream manifest URL>` compares the live state with the source of truth (your stand-in for Git).
    - `kubectl rollout history`, and the ages of the ReplicaSets.
    - Events sorted by time.
    - `managedFields` (jq in the Hints), which records **which tool changed which fields, and when**.

    Questions:
    - Which faults does the diff find instantly?
    - Which two does it **miss**, and why?
    - How many of the 7 would Argo CD with `selfHeal` and `prune` (Task 35) have fixed on its own?

### 💥 Break it
- **Same symptom, different cause.** Reset, then inject only f5 and f6 by hand. Both break checkout.
  1. Before testing, predict for each how long checkout hangs and the exact error text.
  2. Measure it.
  3. Prove which fault is which from a debug pod, with `nc -zv -w 3` against the **configured** address and the **real** one.
  4. Explain both at the packet level: a Calico drop at the destination, vs a ClusterIP port with no kube-proxy rule. Note that this can behave differently in other kube-proxy modes.
- **Pair challenge.** Swap with a friend: each of you writes 3 *new* faults for the other. Ideas:
  - a wrong `targetPort`;
  - a readiness probe on the wrong port;
  - a ResourceQuota that blocks new pods;
  - a taint with no toleration;
  - a broken `dnsConfig`;
  - a bad ConfigMap value.
- Reference a Secret key that doesn't exist from one Deployment in `t37`. Find the event that names the missing key, then fix the reference, not the Secret.

### ✅ Prove it
- [ ] The dependency map, with hard and soft dependencies marked.
- [ ] The incident log: 4 faults, each with evidence → fix → verification, and timestamps.
- [ ] Your score (target 90+), and a healthy end state with a successful order.
- [ ] Part D: what the diff caught vs missed, plus your `managedFields` output.
- [ ] The f5 vs f6 comparison, with measured timings and error texts.
- [ ] A `CreateContainerConfigError` diagnosis, with the event message that named the missing key.

```bash
kubectl get pods -n t37 -o wide
kubectl get deploy -n t37 -o custom-columns=NAME:.metadata.name,WANT:.spec.replicas,UPDATED:.status.updatedReplicas,READY:.status.readyReplicas
kubectl get endpointslices -n t37 -o custom-columns='SVC:.metadata.labels.kubernetes\.io/service-name,PORTS:.ports[*].port,ADDRS:.endpoints[*].addresses[0]'
kubectl get events -n t37 --sort-by=.lastTimestamp | tail -20
kubectl logs -n t37 deploy/loadgenerator -c main --tail=20
```

### 🎤 Interview drill
1. "Users say the site is down." Walk me through your first five minutes.
2. A pod is Running and Ready, but requests through its Service fail. What could cause that?
3. `connection refused` vs `i/o timeout`: what does each tell you in Kubernetes?
4. Something changed in the cluster and nobody admits to it. How do you find out what, when and who?
5. How can a broken Deployment cause **no** user-visible symptom, and why is that still dangerous?

<details><summary><b>Answer key</b></summary>

1. In order:
   1. **Confirm and scope** the problem: what fails, for whom, since when, and is it all users? Reproduce it with curl and timings.
   2. **Communicate**: declare an incident if it's real, and post a first status.
   3. Check **recent changes**: deployments, config, infrastructure.
   4. Look at the **edge's golden signals**, then follow the failing call **outside-in** along the dependency map.
   5. **Mitigate first** (roll back, fail over, scale), and find the root cause after the bleeding stops.
2. Possible causes:
   - The Service selector or `targetPort` doesn't match the pods, so there are empty or wrong endpoints.
   - A NetworkPolicy blocks the traffic.
   - The client uses the wrong address or port (a config error).
   - The readiness probe doesn't check the real path or its dependencies.
   - The app returns errors while still passing probes (a broken downstream, bad config, a full connection pool).
   - CPU throttling causes timeouts.
   - DNS problems on the client side.
   - A service-mesh or mTLS policy.
3. Each points to a different layer:
   - **Refused** means a fast RST: the packet reached a host and nothing was listening on that port. In Kubernetes it often means a Service with **no endpoints**, because kube-proxy rejects traffic to it.
   - A **timeout** means packets were silently dropped: a NetworkPolicy or firewall, a dead node, a black-holed IP or port, or routing/MTU problems.
   - A **DNS failure** (`could not resolve`) is a third, separate signature.

   The signature tells you which layer to inspect next.
4. Several sources, from quickest to most complete:
   - `kubectl rollout history` and ReplicaSet creation times.
   - Events, which only live about an hour by default.
   - `managedFields`: the manager and timestamp for each field set.
   - `kubectl diff` or the GitOps diff against Git.
   - **API audit logs**: who, what and when, with the source IP. This is the authoritative answer.

   Prevent the problem with GitOps plus RBAC, so humans can't `kubectl edit` prod.
5. A rolling update with `maxUnavailable: 0` (the default rounds down to 0 for small replica counts) keeps the old pods serving while the new pods crash or can't pull their image. Users see nothing.

   But the **next** node drain, eviction or HPA scale-up creates pods from the broken template, and that's when the outage hits, often at 3 a.m.

   Detect it with `kubectl rollout status`, the `ProgressDeadlineExceeded` condition, and kube-state-metrics alerts on stuck rollouts.
</details>

<details><summary><b>💡 Hints</b></summary>

```bash
kubectl create namespace t37
kubectl apply -n t37 -f https://raw.githubusercontent.com/GoogleCloudPlatform/microservices-demo/main/release/kubernetes-manifests.yaml
kubectl wait -n t37 --for=condition=Available deploy --all --timeout=10m
kubectl -n t37 port-forward svc/frontend 8080:80

# Dependency map
kubectl get deploy -n t37 -o json | jq -r '.items[] | .metadata.name as $d
  | .spec.template.spec.containers[].env[]? | select(.name | endswith("_ADDR"))
  | "\($d) -> \(.value)"' | sort

# Who changed what, and when
kubectl get deploy,svc,networkpolicy -n t37 -o json | jq -r '.items[] | "\(.kind)/\(.metadata.name): "
  + ([.metadata.managedFields[] | "\(.manager)\(if .subresource then "/" + .subresource else "" end)@\(.time)"] | join(", "))'

# Reset to a clean shop
kubectl delete namespace t37 --wait && kubectl create namespace t37 \
  && kubectl apply -n t37 -f https://raw.githubusercontent.com/GoogleCloudPlatform/microservices-demo/main/release/kubernetes-manifests.yaml
```
- Container names: every service's container is `server`, except `redis-cart` (`redis`) and `loadgenerator` (`main`).
- The frontend references a `shoppingassistantservice` that isn't deployed. It's an optional feature, and a red herring in your map.

```bash
#!/usr/bin/env bash
# break-boutique.sh: injects 4 random faults (out of 7) into namespace t37
set -euo pipefail
NS=t37
f1() { kubectl -n "$NS" scale deploy redis-cart --replicas=0; }
f2() { kubectl -n "$NS" patch svc currencyservice --type merge -p '{"spec":{"selector":{"app":"currencyservice-v2"}}}'; }
f3() { kubectl -n "$NS" set resources deploy recommendationservice -c server --requests=memory=24Mi --limits=memory=24Mi; }
f4() { kubectl -n "$NS" set resources deploy frontend -c server --requests=cpu=20m --limits=cpu=20m; }
f5() { kubectl -n "$NS" apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: payment-lockdown}
spec:
  podSelector: {matchLabels: {app: paymentservice}}
  policyTypes: [Ingress]
EOF
}
f6() { kubectl -n "$NS" set env deploy checkoutservice PAYMENT_SERVICE_ADDR=paymentservice:50052; }
f7() { img=$(kubectl -n "$NS" get deploy adservice -o jsonpath='{.spec.template.spec.containers[0].image}')
       kubectl -n "$NS" set image deploy adservice server="${img%:*}:v9.9.9"; }
picked=$(printf 'f%s\n' 1 2 3 4 5 6 7 | shuf -n 4 | sort)
for f in $picked; do "$f" >/dev/null; done
echo "$picked" | base64 > .answers.b64
echo "4 faults injected into $NS. The clock starts now."
```

**Triage checklist:**
1. What exactly fails, and what's the error text? The frontend's error page and logs quote the failing downstream call.
2. `kubectl get pods`: look for NotReady pods, restarts, recent ages, extra pods from a stuck rollout.
3. `kubectl get events --sort-by=.lastTimestamp`.
4. For the failing dependency: compare its Service selector and ports, its EndpointSlices, and the address the client is configured to use.
5. `kubectl describe pod`: Last State (`OOMKilled`), probe failures, image pull errors. Use `kubectl top pod` to spot CPU pinned at its limit.
6. `kubectl get networkpolicy`.
7. What changed: rollout history, ReplicaSet ages, `managedFields` timestamps.
8. Test directly from a debug pod: `kubectl run -n t37 dbg --rm -it --image=nicolaka/netshoot -- nc -zv -w 3 <svc> <port>`.
</details>

### 🚀 Stretch
**Diagnose with traces instead of guesses.**
1. Deploy an OpenTelemetry Collector and Jaeger (or Tempo).
2. Enable tracing in Online Boutique. The services read env vars such as `ENABLE_TRACING` and `COLLECTOR_SERVICE_ADDR`; check the repo docs for the current names.
3. Rerun the challenge and compare your time-to-diagnose with and without traces.

**Bonus:** install Linkerd and use its per-deployment success rates, which you get without changing any code.

---

# Part III — Production Engineering & SRE at Scale

> 🧑‍🏫 **Tutor's note:** Parts I and II taught you to build and operate clusters. Part III is about running a *business* on them:
> - reliability becomes a number you agree with product managers;
> - releases make their own go/no-go decisions;
> - disasters are rehearsed, costs are owned, and only trusted code runs;
> - failure is injected on purpose, and incidents are run like drills.
>
> Most tasks build on Task 36's monitoring stack, so keep `kps` installed. In senior and SRE interviews, these are the stories that land offers. Bring **numbers** (minutes of budget, seconds of RTO, money saved per month), not adjectives.

---

## Task 38 — SRE Fundamentals: SLOs & Error Budgets for Checkout

**Level:** 🔴 Expert · **⏱️** 120 min · **Namespaces:** `monitoring`, `t38`

### 🎯 Scenario
NovaCart's sales team promised a big customer **"99.99% uptime"**, with no measurement behind it. Meanwhile developers and operations argue every week: devs want to ship daily, and ops want a release freeze after every outage. On-call gets paged for 2-minute blips, yet a slow 3-hour degradation last month went unnoticed.

The VP of Engineering asks you for three things:
- A **number** that says how reliable checkout is, *as users experience it*.
- A **rule** that decides, without arguments, when the team ships features and when it fixes reliability.
- **Alerts** that page for anything that threatens that number, and for nothing else.

### 🧠 You will master
- SLI vs SLO vs SLA, and choosing SLIs from a **user journey**.
- SLIs as **good events ÷ valid events**, and why probes and scrapes must be excluded.
- Error budgets in requests and in minutes, and what "99.99%" really costs.
- The **error budget policy**: turning a number into decisions.
- **Burn rate** and **multi-window, multi-burn-rate** alerting (the Google SRE Workbook method), including the detection-time maths.
- SLO recording rules, the `or vector(0)` / "no data" traps, and 28-day windows vs Prometheus retention.
- Unit-testing alert rules with `promtool`.
- Toil: what it is, and why SREs cap it.

### 🛠️ Mission

**Part A — Set up**
1. You need Task 36's `kps` stack, alert sink and `traffic.yaml`. Task 36's Alertmanager only routes `t36` to the sink.
   - Widen the child route matcher to `namespace =~ "t[0-9]+"` in `kps-values.yaml`.
   - Run `helm upgrade` (Hints). From now on, every later task's alerts reach the sink.
2. In `t38`, deploy (Hints):
   - `checkout`: podinfo `6.7.0`, 3 replicas, container `checkout`, `command: ["./podinfo", "--port=9898", "--level=info"]`.
   - A Service `checkout` (label `app: checkout`, named port `http`), and a ServiceMonitor labelled `release: kps`.
   - Traffic: `sed 's#http://shop:9898#http://checkout:9898#' traffic.yaml | kubectl apply -n t38 -f -`.

   Confirm that `up{namespace="t38"}` shows 3 targets.

**Part B — Write the SLO before you write any PromQL**

3. Create `slo-checkout.md`. For the journey *"a customer places an order"*, write:
   - **Availability SLI:** the proportion of *valid* requests that don't return 5xx.
     - Define *valid*: exclude kubelet probes and Prometheus scrapes. podinfo labels them `path="healthz"`, `"readyz"` and `"metrics"`.
     - Explain why `http_requests_total` can't do this but `http_request_duration_seconds_count` can. Look at the labels.
   - **Latency SLI:** the proportion of valid requests served in **under 250 ms**. Explain why the threshold must sit on a histogram bucket boundary (`le="0.25"`).
   - **SLOs:** availability **99.5%** and latency **99%**, both over a rolling **28 days**. Justify 28 days over a calendar month.
   - Which 4xx codes, if any, count as bad? Defend your answer.
4. Fill in the error-budget table and keep it in the doc:

   | SLO | Window | Budget (fraction of requests) | Budget (minutes of full outage) |
   |---|---|---|---|
   | 99.5% | 28 d | ? | ? |
   | 99.9% | 30 d | ? | ? |
   | 99.95% | 30 d | ? | ? |
   | 99.99% | 30 d | ? | ? |

   Then answer the sales promise:
   - Detecting and rolling back a bad deploy takes 15 minutes. How many bad deploys per **quarter** can 99.99% absorb?
   - Checkout calls `payment` (99.9%) and the database (99.95%) **in series**. What's the best availability checkout can possibly offer? What does that do to the 99.99% promise?

**Part C — Record the SLIs**

5. Write a PrometheusRule (labelled `release: kps`) with recording rules `slo:sli_error:ratio_rate<W>` for W = `5m`, `30m`, `1h`, `2h`, `6h`, `1d` and `3d`. Generate them with the script in the Hints rather than by hand: only the window changes.
6. Add a group with `interval: 5m` (long windows are expensive to evaluate) that records:
   - `slo:sli_error:ratio_rate28d`, using `increase` over 28 d;
   - `slo:error_budget:remaining_ratio` = `1 - ratio_28d / 0.005`.

   kps keeps only **10 days** of data by default. What does that do to a 28-day query? Fix it in the values (`prometheus.prometheusSpec.retention`). Then note what production uses instead: Thanos, Mimir, or another long-term store.
7. Add the latency SLI, `slo:sli_latency_bad:ratio_rate5m` and `…1h`, using the `le="0.25"` bucket.

**Part D — Burn-rate alerts**

8. **Burn rate** = error ratio ÷ error budget (here, ÷ 0.005). A burn rate of 1 spends exactly the whole budget over the SLO window. Implement the SRE Workbook's three alerts:

   | Alert | Severity | Long window | Short window | Burn rate | Budget spent when it fires* |
   |---|---|---|---|---|---|
   | `CheckoutBudgetBurnFast` | page | 1h | 5m | 14.4 | 2% |
   | `CheckoutBudgetBurnMedium` | page | 6h | 30m | 6 | 5% |
   | `CheckoutBudgetBurnSlow` | ticket | 3d | 6h | 1 | 10% |

   \*Of a 30-day budget. The table was designed for 30 days; on our 28-day window the numbers are slightly higher.

   An alert fires only when **both** windows are over the threshold. Explain what each window is for:
   - The **long** window gives precision: it's a real problem, not a blip.
   - The **short** window gives a fast **reset**: the alert clears soon after the fix, instead of waiting an hour for the long window to drain.
9. **Predict before you measure.** Time to fire ≈ (burn rate × 0.005 ÷ error ratio) × long window. Fill in when each alert fires for error ratios of **100%, 50%, 10%, 5% and 1%**. Which alert catches each case, and which cases page nobody?
10. **Measure it.**
    - Set `ERROR_PCT=50` on `traffic` and time how long `CheckoutBudgetBurnFast` takes to reach the sink.
    - Compare with your prediction, adding `for: 2m` and the pipeline delays you measured in Task 36.
    - Set `ERROR_PCT=0` and time the resolve. Which window made it resolve quickly?
11. How much budget did the drill burn? Read `slo:error_budget:remaining_ratio` before and after, and check it against your own calculation.

**Part E — Test alerts like code**

12. Burn-rate rules are easy to get subtly wrong, and you can't wait 3 days to see the ticket alert fire. Extract the rule groups (`yq '.spec' slo-rules.yaml > rules.yaml`) and write `slo-test.yaml` with two `promtool` test cases (Hints):
    - **Fast burn:** 1 hour clean, then 50% errors. No alert at 60m; `CheckoutBudgetBurnFast` firing at 80m.
    - **Slow burn:** 1% errors for 3 days. `CheckoutBudgetBurnSlow` firing, and neither page alert.
13. Run `promtool test rules slo-test.yaml` until it's green. Then break a threshold on purpose (14.4 → 1.44) and watch the test go red. Note **which** case fails: not "fast burn" (it still fires at 80m), but "slow burn pages nobody". Only a negative test catches an over-sensitive alert. This is the CI gate that Task 36's "lose the rules" lesson asked for.

**Part F — Policy, dashboard, toil**

14. Add an **error budget policy** to `slo-checkout.md`, written as if product, engineering and SRE leads were about to sign it. Cover:
    - Budget above 50%: ship freely.
    - Below 25%: what slows down (for example, canary required, no Friday releases)?
    - Exhausted: feature freeze. Only reliability fixes and security patches ship until the 28-day SLI is back above target.
    - Any single incident that burns more than 20% of the budget gets a postmortem (Task 44).
    - Who can grant an exception, and how disagreements escalate.
15. Build a Grafana **SLO dashboard** and provision it from a ConfigMap, as in Task 36. Panels: current SLI; 28-day SLI vs target; budget remaining as a burn-down over time; burn rates for 1h, 6h and 3d.
16. **Toil audit.** List five recurring manual chores from Tasks 06–37, or from your current job. For each one:
    - Minutes per month.
    - Is it toil? Toil is manual, repetitive, automatable, has no lasting value, and grows with load.
    - What would automating it take?

    Google SRE caps toil at 50% of an SRE's time. Why have a cap at all?

### 💥 Break it
- **The naive page.** Add `alert: CheckoutErrorsNaive` with `expr: slo:sli_error:ratio_rate5m > 0.005` and `for: 0m`.
  - Set `ERROR_PCT=1` for 20 minutes. The naive alert pages the whole time; the burn-rate alerts stay quiet. A burn rate of 2 deserves a ticket at most, not a 3 a.m. page.
  - Then set `ERROR_PCT=100` for 2 minutes, then back to 0. The naive alert pages; `CheckoutBudgetBurnFast` doesn't, because 2 minutes of total outage costs about 1% of the 28-day budget.
  - Which behaviour is right? Write the two-sentence answer you'd give a VP who asks: "Why did nobody get paged for 2 minutes of 100% errors?"
- **The impossible threshold.** Change the latency threshold to 300 ms (`le="0.3"`). The SLI turns into "no data". Why? Give two fixes: pick a bucket boundary, or change the buckets (for example, with native histograms).
- **No data is not good data.**
  1. Remove `or vector(0)` from the 5m rule and set `ERROR_PCT=0`.
  2. Run `kubectl -n t38 rollout restart deploy/checkout`. The new pods have never served a 5xx, so no 5xx series exists, and the SLI *disappears* instead of showing 0.
  3. Why is "no data" the most dangerous value an SLO rule can have? Which alert protects you (`absent()`)?

  Put `or vector(0)` back.

### ✅ Prove it
- [ ] `slo-checkout.md`: SLIs, SLOs, the budget table, the 99.99% analysis, the policy and the toil audit.
- [ ] Recording rules for 7 windows, plus 28d and budget remaining, all healthy.
- [ ] Your detection-time table, and a measured fast-burn time within ~2 minutes of your prediction.
- [ ] `promtool test rules` green, and red when you break a threshold.
- [ ] The SLO dashboard showing the budget your drill consumed.

```bash
kubectl -n monitoring port-forward svc/prometheus-operated 9090 >/dev/null & sleep 2
for q in slo:sli_error:ratio_rate5m slo:sli_error:ratio_rate1h slo:error_budget:remaining_ratio; do
  printf '%-36s ' "$q"
  curl -s localhost:9090/api/v1/query --data-urlencode "query=$q" | jq -r '.data.result[0].value[1] // "NO DATA"'
done
curl -s localhost:9090/api/v1/rules | jq -r '.data.groups[] | select(.name | startswith("checkout-slo")) | .rules[] | "\(.name) \(.health) \(.state // "-")"'
docker run --rm -v "$PWD":/w -w /w --entrypoint promtool prom/prometheus:v3 test rules slo-test.yaml
```

### 🎤 Interview drill
1. Explain SLI, SLO and SLA. Who owns each one, and what happens when each is missed?
2. Why shouldn't checkout aim for 100%? What does 99.99% mean in minutes per month, and what does it force you to change about how you deploy?
3. What is a burn rate? Why is multi-window, multi-burn-rate alerting better than "page if errors > 1% for 5 minutes"?
4. The error budget is exhausted, and product wants to launch a big feature on Friday. What happens?
5. The SLO dashboard says 99.97%, but customers are complaining. Give five possible reasons.

<details><summary><b>Answer key</b></summary>

1. The three terms:
   - **SLI:** a measurement of user-visible behaviour, usually good events ÷ valid events. Example: the share of checkout requests that don't return 5xx.
   - **SLO:** an internal target for an SLI over a window, such as 99.5% over 28 days. The service team owns it together with product. Missing it triggers the **error budget policy**, not lawyers.
   - **SLA:** an external contract with consequences such as credits or refunds. Business and legal own it. It must be **looser** than the SLO (for example, SLA 99.0% with SLO 99.5%), so you get warned long before you owe money.
2. 100% is impossible and infinitely expensive:
   - Dependencies, networks and clients fail, and users can't tell 99.99% from 100% because their own Wi-Fi and phones are less reliable than that.
   - Each extra nine costs roughly 10× more and slows delivery.

   99.99% over 30 days is **4.32 minutes** per month, about 13 minutes a quarter. A single 15-minute bad deploy breaks it. Hitting it means:
   - no human in the detection loop: automated canary analysis and automatic rollback (Task 39);
   - redundancy across zones or regions (Task 40);
   - progressive rollouts and no big-bang migrations;
   - dependencies at least as reliable, or redundancy and fallbacks around them.
3. **Burn rate** is how fast you spend the budget compared with "exactly on budget": error ratio ÷ (1 − SLO).
   - At burn rate 1, the budget lasts exactly the window. At 14.4, a 30-day budget is gone in about 2 days, and 2% of it disappears in an hour.
   - A fixed "errors > 1% for 5m" rule has bad **precision**: it pages for blips that barely touch the budget.
   - It also has bad **recall**: 0.8% errors for a month never pages, yet it burns 160% of a 99.5% budget.
   - Multi-window, multi-burn-rate alerts page only when the budget is draining fast enough to matter. The long window proves the problem is real, the short window makes the alert reset quickly after the fix, and slow burns become tickets instead of pages.
   - It's one consistent method across every service, with known detection times.
4. The **policy** decides, not the loudest person; that's why it's signed in advance.
   - With the budget exhausted, the feature waits. Only reliability fixes, security patches and risk-reducing changes ship until the SLI recovers.
   - An exception can come only from the executive who signed the policy. They accept the risk explicitly, in writing, usually with extra safeguards: a canary, a feature flag, a tested rollback and on-call staffed.
   - Meanwhile, the incidents that burned the budget get postmortems, and their action items get priority.
   - Point out the flip side: when the budget is healthy, the same policy lets developers ship faster without asking permission.
5. Common reasons:
   - **Measured in the wrong place.** Server-side metrics can't see failures in DNS, the CDN, the load balancer, TLS, client-side JavaScript or mobile networks. Add edge/LB metrics, real-user monitoring and synthetic probes.
   - **Errors that look like success.** For example, HTTP 200 with an error in the body (podinfo's own `ErrorResponse` does exactly this), wrong results, or empty search pages. You need correctness SLIs.
   - **The wrong SLI.** Availability is fine but latency is terrible, or the complaints are about search or delivery, not checkout.
   - **Averages hide a segment.** One region, payment method or big customer sits at 0% while the global ratio looks fine. Slice SLIs by critical dimensions.
   - **Dilution and exclusions.** Health checks, bots and synthetic traffic count as good events; 4xx or client timeouts that are really your bugs are excluded.
   - **The window.** A 28-day average hides one terrible day, and customers remember that day.
   - **Missing data treated as good**, for example scrapes failing during the incident.
   - The SLO may simply be too loose. An SLO is a hypothesis about user happiness: revisit it when it disagrees with users.
</details>

<details><summary><b>💡 Hints</b></summary>

**Widen the alert route** (and give Prometheus enough retention for a 28-day window):
```yaml
# kps-values.yaml: change these parts, then re-run the same helm upgrade as Task 36
prometheus:
  prometheusSpec:
    retention: 30d
alertmanager:
  config:
    route:
      routes:
      - receiver: sink
        matchers: ['namespace =~ "t[0-9]+"']   # was: namespace = "t36"
```

**checkout** (apply with `kubectl create ns t38; kubectl apply -f checkout.yaml`):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: checkout, namespace: t38}
spec:
  replicas: 3
  selector: {matchLabels: {app: checkout}}
  template:
    metadata: {labels: {app: checkout}}
    spec:
      containers:
      - name: checkout
        image: ghcr.io/stefanprodan/podinfo:6.7.0
        command: ["./podinfo", "--port=9898", "--level=info"]
        ports: [{name: http, containerPort: 9898}]
        readinessProbe: {httpGet: {path: /readyz, port: http}}
        livenessProbe: {httpGet: {path: /healthz, port: http}}
        resources:
          requests: {cpu: 100m, memory: 64Mi}
          limits: {memory: 128Mi}
---
apiVersion: v1
kind: Service
metadata: {name: checkout, namespace: t38, labels: {app: checkout}}
spec:
  selector: {app: checkout}
  ports: [{name: http, port: 9898}]
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: {name: checkout, namespace: t38, labels: {release: kps}}
spec:
  selector: {matchLabels: {app: checkout}}
  endpoints: [{port: http, interval: 15s}]
```

**Generate the rules** (`bash gen-slo-rules.sh > slo-rules.yaml && kubectl apply -f slo-rules.yaml`):
```bash
#!/usr/bin/env bash
# gen-slo-rules.sh: one SLI definition, many windows
SEL='namespace="t38",job="checkout",path!~"healthz|readyz|metrics"'
cat <<EOF
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata: {name: checkout-slo, namespace: t38, labels: {release: kps}}
spec:
  groups:
  - name: checkout-slo.sli
    rules:
EOF
for w in 5m 30m 1h 2h 6h 1d 3d; do cat <<EOF
    - record: slo:sli_error:ratio_rate$w
      expr: |
        (sum(rate(http_request_duration_seconds_count{$SEL,status=~"5.."}[$w])) or vector(0))
        /
        sum(rate(http_request_duration_seconds_count{$SEL}[$w]))
EOF
done
for w in 5m 1h; do cat <<EOF
    - record: slo:sli_latency_bad:ratio_rate$w
      expr: |
        1 - sum(rate(http_request_duration_seconds_bucket{$SEL,le="0.25"}[$w]))
          / sum(rate(http_request_duration_seconds_count{$SEL}[$w]))
EOF
done
cat <<EOF
  - name: checkout-slo.budget
    interval: 5m
    rules:
    - record: slo:sli_error:ratio_rate28d
      expr: |
        (sum(increase(http_request_duration_seconds_count{$SEL,status=~"5.."}[28d])) or vector(0))
        /
        sum(increase(http_request_duration_seconds_count{$SEL}[28d]))
    - record: slo:error_budget:remaining_ratio
      expr: 1 - slo:sli_error:ratio_rate28d / 0.005
  - name: checkout-slo.alerts
    rules:
    - alert: CheckoutBudgetBurnFast
      expr: slo:sli_error:ratio_rate1h > (14.4 * 0.005) and slo:sli_error:ratio_rate5m > (14.4 * 0.005)
      for: 2m
      labels: {severity: page, namespace: t38, slo: checkout-availability}
      annotations:
        summary: checkout is burning its error budget at more than 14.4x
        runbook_url: https://runbooks.novacart.example/checkout-slo-burn
    - alert: CheckoutBudgetBurnMedium
      expr: slo:sli_error:ratio_rate6h > (6 * 0.005) and slo:sli_error:ratio_rate30m > (6 * 0.005)
      for: 2m
      labels: {severity: page, namespace: t38, slo: checkout-availability}
      annotations:
        summary: checkout is burning its error budget at more than 6x
        runbook_url: https://runbooks.novacart.example/checkout-slo-burn
    - alert: CheckoutBudgetBurnSlow
      expr: slo:sli_error:ratio_rate3d > 0.005 and slo:sli_error:ratio_rate6h > 0.005
      for: 15m
      labels: {severity: ticket, namespace: t38, slo: checkout-availability}
      annotations:
        summary: checkout will exhaust its error budget before the window ends
        runbook_url: https://runbooks.novacart.example/checkout-slo-burn
EOF
```
In real life, `severity: ticket` routes to a ticket queue, not a pager. Here everything goes to the sink.

**The promtool test** (`yq '.spec' slo-rules.yaml > rules.yaml` first):
```yaml
# slo-test.yaml
rule_files: [rules.yaml]
evaluation_interval: 1m
tests:
- name: fast burn pages
  interval: 1m
  input_series:
  - series: 'http_request_duration_seconds_count{namespace="t38",job="checkout",path="root",status="200"}'
    values: '0+60x150'
  - series: 'http_request_duration_seconds_count{namespace="t38",job="checkout",path="status",status="500"}'
    values: '0x60 60+60x89'            # clean for 1h, then 60 errors/min = 50%
  alert_rule_test:
  - eval_time: 60m
    alertname: CheckoutBudgetBurnFast
    exp_alerts: []
  - eval_time: 80m
    alertname: CheckoutBudgetBurnFast
    exp_alerts:
    - exp_labels: {severity: page, namespace: t38, slo: checkout-availability}
      exp_annotations:
        summary: checkout is burning its error budget at more than 14.4x
        runbook_url: https://runbooks.novacart.example/checkout-slo-burn
- name: slow burn files a ticket and pages nobody
  interval: 1m
  input_series:
  - series: 'http_request_duration_seconds_count{namespace="t38",job="checkout",path="root",status="200"}'
    values: '0+99x4400'
  - series: 'http_request_duration_seconds_count{namespace="t38",job="checkout",path="status",status="500"}'
    values: '0+1x4400'                 # 1% errors = burn rate 2
  alert_rule_test:
  - eval_time: 3d
    alertname: CheckoutBudgetBurnSlow
    exp_alerts:
    - exp_labels: {severity: ticket, namespace: t38, slo: checkout-availability}
      exp_annotations:
        summary: checkout will exhaust its error budget before the window ends
        runbook_url: https://runbooks.novacart.example/checkout-slo-burn
  - {eval_time: 3d, alertname: CheckoutBudgetBurnFast, exp_alerts: []}
  - {eval_time: 3d, alertname: CheckoutBudgetBurnMedium, exp_alerts: []}
```
- `exp_labels` leaves out `alertname`; promtool adds it.
- promtool compares **annotations** too, so keep them static, or match the rendered template text exactly.
- Run it with the same Prometheus version as your cluster if you can: `kubectl -n monitoring get prometheus -o jsonpath='{.items[0].spec.version}'`.

**Check your numbers:**
- **Budgets:**
  - 99.5%/28d: 0.005 × 40,320 min = **201.6 min**;
  - 99.9%/30d: **43.2 min**;
  - 99.95%/30d: **21.6 min**;
  - 99.99%/30d: **4.32 min**, about 13 minutes a quarter. That's **zero** 15-minute incidents per quarter.
- **Serial dependencies:** 0.999 × 0.9995 ≈ **99.85%**, before checkout's own failures. 99.99% is impossible without redundancy or decoupling, for example two payment providers, or accepting the order and charging asynchronously.
- **28 days:** every window holds exactly four of each weekday, and the budget doesn't magically refill on the 1st of the month.
- **Detection times** (long-window crossing, before `for` and pipeline delays):

  | Error ratio | Fast (14.4×, 1h) | Medium (6×, 6h) | Slow ticket (1×, 3d) |
  |---|---|---|---|
  | 100% | 4.3 min | 10.8 min | 21.6 min |
  | 50% | 8.6 min | 21.6 min | 43.2 min |
  | 10% | 43.2 min | 108 min | 3.6 h |
  | 5% | never | 3.6 h | 7.2 h |
  | 1% | never | never | 36 h |

  Note that the fast alert always fires after the same **4.32 "full-outage minutes"** have been spent (14.4 × 0.005 × 60 min): that's the 2%. For the 50% drill, expect about 8.6 + 2 (`for`) + ~1 (pipeline) ≈ **11–12 minutes**.
- **Timing the drill:**
  ```bash
  kubectl -n t38 set env deploy/traffic ERROR_PCT=50; date +%T
  watch -n 15 "curl -s localhost:9090/api/v1/alerts | jq -r '.data.alerts[] | select(.labels.namespace==\"t38\") | \"\(.labels.alertname) \(.state) \(.activeAt)\"'"
  kubectl logs -n monitoring deploy/alert-sink --since=30m | grep -o 'alertname[^,]*' | sort | uniq -c
  ```
</details>

### 🚀 Stretch
**Generate SLOs, don't hand-write them.** Rewrite the availability SLO as a Sloth spec, then generate the rules and diff them against yours:
```yaml
# sloth-checkout.yaml
version: "prometheus/v1"
service: "checkout"
labels: {owner: "payments-team"}
slos:
- name: "requests-availability"
  objective: 99.5
  description: "Checkout requests that don't return 5xx."
  sli:
    events:
      error_query: sum(rate(http_request_duration_seconds_count{namespace="t38",job="checkout",path!~"healthz|readyz|metrics",status=~"5.."}[{{.window}}]))
      total_query: sum(rate(http_request_duration_seconds_count{namespace="t38",job="checkout",path!~"healthz|readyz|metrics"}[{{.window}}]))
  alerting:
    name: CheckoutSLOBurn
    page_alert: {labels: {severity: page}}
    ticket_alert: {labels: {severity: ticket}}
```
```bash
docker run --rm -v "$PWD":/w ghcr.io/slok/sloth generate -i /w/sloth-checkout.yaml > sloth-rules.yaml
```
Sloth defaults to a 30-day window; check its docs for current flags. Pyrra (a `ServiceLevelObjective` CRD with a UI) is the alternative to compare.

Then go further:
- Add burn-rate alerts for the latency SLO.
- Write an SLO for an **asynchronous** system, where availability makes no sense. A freshness SLI fits: "99% of orders are processed within 60 s of being placed".

---

## Task 39 — Progressive Delivery: Canary With an Automatic Brain

**Level:** 🔴 Expert · **⏱️** 150 min · **Namespaces:** `argo-rollouts`, `t39`

### 🎯 Scenario
Last quarter, a NovaCart release passed every test and became Ready on every pod. It still failed about one request in three. The rolling update had put it on 100% of pods within 40 seconds, and nobody noticed for 25 minutes.

The postmortem's top action item reads:
> *"A bad release must reach a small slice of users first, and be rolled back by a machine, not by a human at 3 a.m."*

You own that action item for the `catalog` service. A Deployment can't do it alone: it knows "Ready", not "healthy for users". You'll install **Argo Rollouts**, give it a brain (an analysis wired to Prometheus), and prove it stops a bad release on its own.

### 🧠 You will master
- Why `RollingUpdate` plus probes isn't safe delivery, and what canary and blue-green add.
- The Argo Rollouts model: `Rollout`, `AnalysisTemplate`, `AnalysisRun`, stable vs canary ReplicaSets, and the `rollouts-pod-template-hash` label.
- Canary steps **without** a traffic router, where weights are approximated by replica counts.
- Automated analysis with Prometheus:
  - Scoping the query to the **canary's pods only**.
  - `successCondition` / `failureCondition`, `failureLimit`, `consecutiveErrorLimit` and `initialDelay`.
- The four measurement outcomes (Successful, Failed, Error, Inconclusive), what each does to a rollout, and the **NaN** vs **"no data"** traps.
- `abort`, `retry`, `promote` and `undo`, and why in GitOps the real rollback is a `git revert`.
- Blue-green with a preview stack, a pre-promotion smoke test (Job provider), manual promotion and instant rollback.
- The **expand/contract** pattern for database changes under progressive delivery.

### 🛠️ Mission

**Part A — Install**
1. Install the Argo Rollouts controller and the `kubectl argo rollouts` plugin (Hints). Check:
   - `kubectl -n argo-rollouts get deploy` is Available.
   - `kubectl argo rollouts version` works.
   - Optional: `kubectl argo rollouts dashboard`, then open http://localhost:3100.
2. You also need Task 36's `kps` stack and `traffic.yaml`.

**Part B — Make the canary observable**
3. In `t39`, deploy `catalog.yaml` (Hints):
   - Service `catalog` with ports `http` (9898) and `metrics` (9797).
   - ServiceMonitor `catalog` (label `release: kps`) on port `metrics`, with **`podTargetLabels: [rollouts-pod-template-hash]`**.
   - Rollout `catalog` v1:
     - podinfo `6.6.0`, 5 replicas, `command: ["./podinfo", "--port=9898", "--port-metrics=9797", "--level=info"]`.
     - Readiness on `/readyz` (port 9898), liveness on `/healthz` (port 9797).
     - Canary steps: 20% → pause 2m → 50% → pause 2m → 80% → pause 2m.
   - Traffic: `sed 's#http://shop:9898#http://catalog:9898#' traffic.yaml | kubectl apply -n t39 -f -`. Leave `ERROR_PCT` and `SLOW_PCT` at 0.
4. Watch the first deploy with `kubectl argo rollouts get rollout catalog -n t39 --watch`. All 5 pods start at once and no steps run. Why? (There's no stable version to protect yet.)
5. In Prometheus, run:
   ```promql
   sum by (rollouts_pod_template_hash) (rate(http_request_duration_seconds_count{namespace="t39"}[1m]))
   ```
   You get one series per ReplicaSet. This label is the whole trick: without it, you can't tell canary traffic from stable traffic.

**Part C — Give it a brain**
6. Create the AnalysisTemplate `catalog-error-rate` (Hints):
   - One argument: `canary-hash`.
   - The query: the 5xx ratio of **only the canary's pods** over `[2m]`, excluding probe and scrape paths.
   - `interval: 30s`, `initialDelay: 60s`, `failureLimit: 2`.
   - `successCondition: result[0] < 0.05` and `failureCondition: result[0] >= 0.05`.

   Before you wire it in, predict what the query returns:
   - When the canary has served **no requests yet**.
   - When it **has** served requests, but none in the last 2 minutes.

   You'll test both in Break it.
7. Add **background analysis** to the Rollout (Hints): `startingStep: 1`, passing `canary-hash` with `valueFrom.podTemplateHashValue: Latest`.

**Part D — Ship a good release, then a bad one**
8. **v2 (good):** `kubectl argo rollouts set image catalog catalog=ghcr.io/stefanprodan/podinfo:6.7.0 -n t39`.
   - Watch it walk through 20 → 50 → 80 → 100% on its own.
   - Write down the canary/stable pod split at each step. Explain why 50% of 5 pods gives 3 canary pods.
   - Read the measurements with `kubectl describe analysisrun -n t39`.
9. **v3 (bad):** add `--random-error` to the command (the JSON patch is in Hints). The pods still pass their probes almost all the time, but about a third of requests fail. Start a stopwatch and record:
   - When the canary pod became Ready.
   - Every measurement value.
   - When the rollout aborted, and the pod split at that moment.
10. After the abort, the Rollout is `Degraded` and the stable ReplicaSet is back to 5 pods. But `spec.template` **still describes the bad version**.
    - What would `retry` do now? What would a GitOps tool do on its next sync?
    - Fix it properly: revert the spec with `kubectl argo rollouts undo`, or re-apply the v2 manifest (your `git revert`).
    - Observe that returning to the stable ReplicaSet **skips every step and the analysis**.
11. **Measure the blast radius** (queries in Hints):
    - Count the 5xx responses users got during the v3 attempt.
    - Estimate the same for a plain rolling update: 100% bad within ~40 s, and 25 minutes until a human noticed.
    - Put the two numbers side by side. That's your interview sentence.
    - Now count the **4xx** too. `--random-error` also returns 400 and 409, so users saw far more failures than your analysis did. Should your canary SLI count them? Answer: not client 4xx in general, but you need a signal for server-caused ones.
12. Practise the operator verbs on a v4 (for example 6.7.0 with `--level=debug`):
    - `promote` (skip the current pause), `promote --full` (skip everything), `abort`, and `retry rollout`.
    - Write one line for each: when would you use it at 3 a.m.?

**Part E — Blue-green with a smoke test**
13. Deploy `catalog-bg.yaml` (Hints):
    - A blue-green Rollout with Services `catalog-bg` (active) and `catalog-bg-preview`.
    - `autoPromotionEnabled: false` and `scaleDownDelaySeconds: 120`.
    - A `prePromotionAnalysis` that runs a **Job**: 60 requests to the preview Service, failing on any non-200.
14. Start the version loop against the **active** Service in a second terminal (Hints). Then:
    1. **Ship the bad build** (add `--random-error`). The preview comes up, the smoke Job fails and the rollout aborts. The loop never changes: no user ever saw the bad build. Then `undo` to get back to Healthy.
    2. **Ship the good build** (image `6.7.0`). The smoke test passes and the rollout pauses. Curl the preview yourself, then `promote`. How long did the switch take in the loop?
    3. **Within 120 s, run `kubectl argo rollouts undo catalog-bg -n t39`.** How fast did the active Service flip back, and why could it? Repeat after the delay has expired and compare.
15. Fill in this table from your own runs:

    | | Rolling update | Canary (no traffic router) | Blue-green |
    |---|---|---|---|
    | Extra capacity during the rollout | | | |
    | Users exposed to a bad build | | | |
    | Rollback speed | | | |
    | Old and new versions serve at the same time? | | | |
    | Exact traffic percentages possible? | | | |

**Part F — The database question**
16. v5 of `catalog` renames the DB column `addr` to `shipping_address`.
    - During a canary, v4 and v5 run **at the same time** against **one** database.
    - An abort means v4 must keep working with whatever v5 already wrote.

    Write the **expand/contract** plan as a sequence of releases (model answer in Hints).

### 💥 Break it
- **Blind analysis.**
  1. Remove `podTargetLabels` from the ServiceMonitor, wait 2 minutes, then ship a **good** release.
  2. The query now returns nothing, so every measurement ends in `Error`. Once `consecutiveErrorLimit` is exceeded (default 4), the **good** release is aborted.
  3. Find the message in `kubectl describe analysisrun`.

  A broken metrics pipeline just blocked every deploy. How would you catch it before release day? Consider:
  - `dryRun` for new metrics.
  - Alerting on the controller's `analysis_run_phase` metric.
  - An `on-analysis-run-error` notification.
- **No traffic.** Run two experiments:
  1. Scale `traffic` to 0, wait 3 minutes, then ship a release. The canary has no request series at all, so the result is **empty**, which gives `Error` and eventually an abort.
  2. Ship a release with traffic on. After the first Successful measurement, scale `traffic` to 0. Within 2 minutes the ratio becomes 0/0 = **NaN**. Both conditions are false, so the measurement is **Inconclusive**, and the rollout **pauses** for a human.

  Decide what NaN should mean for NovaCart, then write a `successCondition` that fails closed on NaN (Hints).
- **Loose threshold.** Change the conditions to `< 0.5` / `>= 0.5` and ship the bad build again. It walks all the way to 100%: the analysis only knows what you told it. Where does a defensible threshold come from? Think about the stable version's baseline and Task 38's SLO.

### ✅ Prove it
- [ ] The first deploy skipped the steps, and you can explain why.
- [ ] v2 walked 20 → 50 → 80 → 100% with a Successful AnalysisRun and no human involved.
- [ ] v3 aborted automatically. You have the timeline (Ready → failed measurements → abort) and the pod split at the abort.
- [ ] The revert went straight back to stable with no steps, and the Rollout is `Healthy`.
- [ ] You have the blast radius: failed requests under the canary vs. your estimate for a rolling update.
- [ ] Blue-green: the bad build never reached the active Service. You measured promote and undo times, inside and outside `scaleDownDelaySeconds`.
- [ ] You can explain Successful, Failed, Error and Inconclusive and what each does to a rollout, including NaN vs. empty.
- [ ] The comparison table and the expand/contract plan are written down.

```bash
kubectl argo rollouts get rollout catalog -n t39          # Status: ✔ Healthy; stable runs 6.7.0
kubectl get analysisrun -n t39 \
  -o custom-columns=NAME:.metadata.name,PHASE:.status.phase,MESSAGE:.status.message
kubectl get rs -n t39 -L rollouts-pod-template-hash        # who is stable, who was the canary
kubectl get rollout catalog -n t39 -o jsonpath='{.status.stableRS}{"\n"}'
kubectl argo rollouts get rollout catalog-bg -n t39       # active vs preview
```

### 🎤 Interview drill
1. "Every pod was Ready, yet users saw errors. How do you make deployments safe?"
2. "The canary analysis passed, but the release still hurt users. Give three reasons."
3. "Your Rollout was aborted. What state is it in, what will Argo CD do, and how do you roll back properly?"
4. "How do you ship a database schema change with canaries or blue-green?"
5. "Fixed thresholds, or comparing the canary against the stable version? What are the traps?"

<details><summary><b>Answer key</b></summary>

1. **Ready isn't healthy.** Readiness says "this process can take traffic", not "this release is good for users". So make each release earn its traffic:
   - Expose a small slice first (canary), or a full idle copy (blue-green).
   - Judge it on **user-facing** signals such as error rate and latency, scoped to the **new pods only**.
   - Let a machine abort on bad signals. Promote automatically only when you trust the analysis.
   - Keep a backstop: SLO burn-rate alerts (Task 38) catch what the analysis misses.
2. **Why a canary can pass and still hurt users:**
   - **Too little traffic.** 20 requests can't tell 1% errors from 5%. Require a minimum request count before judging.
   - **Wrong signal.** Errors returned as HTTP 200 with an error body (podinfo's own `ErrorResponse` does this). Failures in a downstream service. 4xx caused by the server.
   - **Only at scale.** Connection-pool exhaustion, cache stampedes, lock contention. These appear at 100%, not at 20%.
   - **Slow failures.** A memory leak, a nightly job's code path, a certificate expiring after the analysis window.
   - **A diluted query.** Measuring all pods instead of the canary's hash turns the canary's 11% into 2% fleet-wide.
   - A **loose threshold**, or a metric still in `dryRun`.
3. **After an abort:**
   - The canary is scaled to 0, the stable ReplicaSet serves 100%, and the Rollout is `Degraded`. But `spec.template` still holds the bad version.
   - Argo CD reports the app as Degraded (it understands Rollout health). Git still says "bad version".
   - `retry` would run the bad release again. A manual `undo` fixes the cluster, but with self-heal Argo CD re-applies git and you're back to the bad spec.
   - The proper rollback is a **`git revert`**. The template then matches the stable ReplicaSet, so the controller fast-tracks: no steps, no analysis.
   - Rolling back to an *older, fully promoted* revision runs every step again, unless you set `spec.rollbackWindow`.
4. **Expand/contract (parallel change).** Each step is its own backward-compatible release:
   1. **Expand:** add the new column (nullable). Deploy code that writes both columns and still reads the old one.
   2. **Migrate:** backfill, then switch reads to the new column, still writing both.
   3. **Contract:** stop writing the old column. Drop it in a later release.

   Any two adjacent versions must work on the same schema, because canaries run them side by side and aborts go backwards. Never ship a destructive migration in the same release as the code that needs it.
5. **Fixed vs. relative thresholds.** A fixed threshold is simple but brittle: a noisy dependency pushes the stable version over 5% too, and 5% may be far too lax for checkout.
   - Comparing canary vs. stable (`podTemplateHashValue: Stable`) cancels out shared noise.
   - The traps:
     - Unequal populations: old pods have warm caches and long-lived connections.
     - Few canary samples, so high variance.
     - Time-of-day effects.
   - The fixes: an `Experiment` with a **baseline** of the old version at the same size as the canary; a Kayenta-style statistical comparison; a minimum sample size.
</details>

<details><summary><b>💡 Hints</b></summary>

**Install** (pin a version in real life; `latest` is fine for the lab):
```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
curl -LO https://github.com/argoproj/argo-rollouts/releases/latest/download/kubectl-argo-rollouts-linux-amd64
chmod +x kubectl-argo-rollouts-linux-amd64
sudo mv kubectl-argo-rollouts-linux-amd64 /usr/local/bin/kubectl-argo-rollouts
kubectl argo rollouts version
```

**catalog.yaml** (v1, without analysis):
```yaml
apiVersion: v1
kind: Namespace
metadata: {name: t39}
---
apiVersion: v1
kind: Service
metadata: {name: catalog, namespace: t39, labels: {app: catalog}}
spec:
  selector: {app: catalog}
  ports:
  - {name: http, port: 9898, targetPort: http}
  - {name: metrics, port: 9797, targetPort: metrics}
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: {name: catalog, namespace: t39, labels: {release: kps}}
spec:
  selector: {matchLabels: {app: catalog}}
  podTargetLabels: [rollouts-pod-template-hash]   # appears as rollouts_pod_template_hash
  endpoints: [{port: metrics, interval: 15s}]
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: {name: catalog, namespace: t39}
spec:
  replicas: 5
  revisionHistoryLimit: 5
  selector: {matchLabels: {app: catalog}}
  template:
    metadata: {labels: {app: catalog}}
    spec:
      containers:
      - name: catalog
        image: ghcr.io/stefanprodan/podinfo:6.6.0
        command: ["./podinfo", "--port=9898", "--port-metrics=9797", "--level=info"]
        ports:
        - {name: http, containerPort: 9898}
        - {name: metrics, containerPort: 9797}
        readinessProbe: {httpGet: {path: /readyz, port: 9898}, periodSeconds: 5}
        livenessProbe: {httpGet: {path: /healthz, port: 9797}, periodSeconds: 10}
        resources: {requests: {cpu: 20m, memory: 32Mi}}
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 2m}
      - setWeight: 50
      - pause: {duration: 2m}
      - setWeight: 80
      - pause: {duration: 2m}
```
- The metrics port (9797) is a separate small server that only serves `/metrics` and `/healthz`. It reads the same counters as the main port.
- Without a traffic router, "weight" means **pod share**. The controller picks the closest whole number and rounds up on ties: with 5 replicas, that's 1, 3 and 4 canary pods. For exact percentages, you need a traffic router (see Stretch).

**analysis.yaml**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: {name: catalog-error-rate, namespace: t39}
spec:
  args:
  - name: canary-hash
  metrics:
  - name: canary-5xx-ratio
    interval: 30s
    initialDelay: 60s           # let the canary collect some traffic first
    failureLimit: 2             # the 3rd Failed measurement fails the run
    successCondition: result[0] < 0.05
    failureCondition: result[0] >= 0.05
    provider:
      prometheus:
        address: http://prometheus-operated.monitoring.svc:9090
        query: |
          (sum(rate(http_request_duration_seconds_count{namespace="t39",rollouts_pod_template_hash="{{args.canary-hash}}",path!~"healthz|readyz|metrics",status=~"5.."}[2m])) or vector(0))
          /
          sum(rate(http_request_duration_seconds_count{namespace="t39",rollouts_pod_template_hash="{{args.canary-hash}}",path!~"healthz|readyz|metrics"}[2m]))
```
**Step 7:** add this under `spec.strategy.canary` (next to `steps:`) and apply:
```yaml
      analysis:
        templates: [{templateName: catalog-error-rate}]
        startingStep: 1               # start once the 20% step is reached
        args:
        - name: canary-hash
          valueFrom: {podTemplateHashValue: Latest}
```

**How each measurement is judged:**

| Query result | `result[0] < 0.05` | `result[0] >= 0.05` | Measurement | Effect on the rollout |
|---|---|---|---|---|
| `[0.01]` | true | false | Successful | continues |
| `[0.11]` | false | true | Failed | more than `failureLimit` → **abort** |
| `[NaN]` (0/0: no recent traffic) | false | false | **Inconclusive** | **pauses** for a human (`inconclusiveLimit` defaults to 0) |
| `[]` (no series at all) | evaluation error | | **Error** | more than `consecutiveErrorLimit` in a row (default 4) → **abort** |

- With only a `successCondition`, NaN would be **Failed** instead.
- To fail closed explicitly, use `successCondition: "!isNaN(result[0]) && result[0] < 0.05"` with no `failureCondition`.

**The bad build (v3).** JSON patch works on custom resources; strategic merge patch doesn't:
```bash
kubectl -n t39 patch rollout catalog --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/command/-","value":"--random-error"}]'
```
- In podinfo 6.x, `--random-error` fails about a third of requests with 500, 400 or 409, so about 11% are 5xx. It decides once per second, so errors come in bursts.
- Readiness on port 9898 goes through the same code, so it may flap occasionally. Port 9797 doesn't, so scrapes and liveness stay clean.

**The timeline to expect** (yours will differ by tens of seconds):

| t | Event |
|---|---|
| 0:00 | Patch applied; canary ReplicaSet created with 1 pod |
| ~0:10 | Canary Ready → step 1 begins → AnalysisRun created |
| ~1:10 | First measurement (after `initialDelay`): about 0.1 → Failed (1) |
| ~1:40 | Failed (2) |
| ~2:10 | Failed (3) is more than `failureLimit` → run Failed → **abort** (the 50% step may have just started) |
| ~2:15 | Canary scaled to 0, stable back to 5 pods, Rollout `Degraded` |

**Recover, then check:**
```bash
kubectl argo rollouts undo catalog -n t39       # or re-apply the v2 manifest from git
kubectl argo rollouts get rollout catalog -n t39 --watch   # straight back to stable, no steps
```

**Blast radius:**
```promql
# failed responses by status code, over the period of the v3 attempt
sum by (status) (increase(http_request_duration_seconds_count{namespace="t39",path!~"healthz|readyz|metrics",status!~"2.."}[15m]))
```
A rough estimate with about 9 req/s from `traffic`:
- **Canary:** 1 of 5 pods for about 130 s → 0.2 × 9 × 0.11 × 130 ≈ **25** 5xx responses.
- **Rolling update:** 100% of pods for 25 minutes → 9 × 0.11 × 1,500 ≈ **1,500** 5xx responses.
- Including 4xx, multiply both by 3.

So: "The canary limited the damage to about 25 failed requests instead of about 1,500, and nobody got paged."

**The operator verbs:**

| Command | Use it when |
|---|---|
| `kubectl argo rollouts promote catalog` | You've seen enough at this step; move to the next one |
| `kubectl argo rollouts promote catalog --full` | Emergency fix: skip all remaining steps and analysis (use rarely) |
| `kubectl argo rollouts abort catalog` | You see trouble before the analysis does |
| `kubectl argo rollouts retry rollout catalog` | The abort was caused by a flaky metric, not by the release |
| `kubectl argo rollouts undo catalog` | Go back a revision (in GitOps, do it in git instead) |

**catalog-bg.yaml:**
```yaml
apiVersion: v1
kind: Service
metadata: {name: catalog-bg, namespace: t39}
spec:
  selector: {app: catalog-bg}       # the controller adds the pod-template-hash itself
  ports: [{name: http, port: 9898, targetPort: 9898}]
---
apiVersion: v1
kind: Service
metadata: {name: catalog-bg-preview, namespace: t39}
spec:
  selector: {app: catalog-bg}
  ports: [{name: http, port: 9898, targetPort: 9898}]
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: {name: catalog-bg-smoke, namespace: t39}
spec:
  metrics:
  - name: smoke
    provider:
      job:
        spec:
          backoffLimit: 0
          template:
            spec:
              restartPolicy: Never
              containers:
              - name: smoke
                image: curlimages/curl:8.8.0
                command: ["sh", "-c"]
                args:
                - |
                  fails=0
                  for i in $(seq 1 60); do
                    code=$(curl -s -o /dev/null -m 2 -w '%{http_code}' http://catalog-bg-preview:9898/)
                    [ "$code" = 200 ] || fails=$((fails + 1))
                    sleep 0.25
                  done
                  echo "non-200 responses: $fails/60"
                  [ "$fails" -eq 0 ]
---
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: {name: catalog-bg, namespace: t39}
spec:
  replicas: 3
  revisionHistoryLimit: 3
  selector: {matchLabels: {app: catalog-bg}}
  template:
    metadata: {labels: {app: catalog-bg}}
    spec:
      containers:
      - name: catalog
        image: ghcr.io/stefanprodan/podinfo:6.6.0
        command: ["./podinfo", "--port=9898", "--level=info"]
        ports: [{name: http, containerPort: 9898}]
        readinessProbe: {httpGet: {path: /readyz, port: 9898}, periodSeconds: 5}
        resources: {requests: {cpu: 20m, memory: 32Mi}}
  strategy:
    blueGreen:
      activeService: catalog-bg
      previewService: catalog-bg-preview
      autoPromotionEnabled: false
      scaleDownDelaySeconds: 120
      prePromotionAnalysis:
        templates: [{templateName: catalog-bg-smoke}]
```
- The smoke test spreads 60 requests over about 15 s, on purpose. Errors that come in one-second bursts need a sampling window much longer than a second. A tight loop of 60 requests might fit inside one "good" second and pass a bad build.
- Order of events: the preview ReplicaSet becomes fully available → `prePromotionAnalysis` runs → on success, the rollout pauses (`autoPromotionEnabled: false`) → you `promote` → the active Service switches → after `scaleDownDelaySeconds`, the old ReplicaSet is scaled down.

**The version loop** (second terminal):
```bash
kubectl -n t39 run vloop --rm -it --image=curlimages/curl:8.8.0 --restart=Never -- sh -c \
  'while true; do printf "%s " "$(date +%T)"; curl -s -m 1 http://catalog-bg:9898/version; echo; sleep 0.5; done'
```

**Bad build, then recover:**
```bash
kubectl -n t39 patch rollout catalog-bg --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/command/-","value":"--random-error"}]'
kubectl get analysisrun,job -n t39                 # the smoke Job fails → run Failed → aborted
kubectl argo rollouts undo catalog-bg -n t39       # template = active again → Healthy
```

**Good build, promote, undo:**
```bash
kubectl argo rollouts set image catalog-bg catalog=ghcr.io/stefanprodan/podinfo:6.7.0 -n t39
kubectl argo rollouts get rollout catalog-bg -n t39 --watch   # wait for "Paused"
kubectl -n t39 run pcheck --rm -it --image=curlimages/curl:8.8.0 --restart=Never -- curl -s http://catalog-bg-preview:9898/version
kubectl argo rollouts promote catalog-bg -n t39
kubectl argo rollouts undo catalog-bg -n t39       # within 120 s: an instant selector flip
```
- Within `scaleDownDelaySeconds`, the old ReplicaSet is still running, so undo is a fast-track and just flips the selector.
- After the delay, undo is a full new rollout: preview pods start, the smoke test runs, and the rollout pauses for promotion.

**Expand/contract model answer for Part F:**

| Release | Schema | Code writes | Code reads | Safe to abort back to the previous release? |
|---|---|---|---|---|
| R1 | add nullable `shipping_address` | both columns | `addr` | yes: the old code ignores the new column |
| R2 | backfill `shipping_address` from `addr` (a batch job) | both | `shipping_address` | yes: `addr` is still written |
| R3 | — | `shipping_address` only | `shipping_address` | yes, back to R2 |
| R4 | drop `addr` | | | only after R3 has been stable for a while |

Run migrations as a separate, backward-compatible step, not inside an app's startup on the canary pods.
</details>

### 🚀 Stretch
- **Exact percentages.** Install a Gateway API implementation and the Argo Rollouts Gateway API traffic-router plugin (`argoproj-labs/rollouts-plugin-trafficrouter-gatewayapi`). Then redo the canary with `setWeight: 5` on only 2 replicas. Check the plugin docs for header-based routing, so testers can reach the canary before any user does.
- **Relative analysis.** Also pass `stable-hash` (`podTemplateHashValue: Stable`). Fail when the canary's error ratio exceeds the stable's by more than 1 percentage point, and only judge after at least 100 canary requests.
- **A fair comparison.** Use an `Experiment` step that runs a **baseline** (the old version) and the canary at the same size, side by side.
- **Adopt an existing Deployment** with `spec.workloadRef` (`scaleDown: progressively`) instead of rewriting it as a Rollout.
- **Tell humans.** Configure Argo Rollouts notifications with a webhook to Task 36's alert sink, on `on-rollout-aborted` and `on-analysis-run-error`.
- **GitOps.** Manage `catalog` with Argo CD (Task 35). Repeat the bad release from git. Watch the app turn Degraded, then roll back with a `git revert`.

---

## Task 40 — HA, Multi-Cluster & DR: Lose a Control Plane, Restore a Region

**Level:** 🔴 Expert · **⏱️** 180 min · **Clusters:** `t40-ha`, `t40-dr` (separate kind clusters) · **Namespaces:** `t40`, `t40-app`

### 🎯 Scenario
NovaCart's auditors ask two questions, and nobody can answer them with numbers:
1. "What happens to the shop if a control-plane machine dies? And if two do?"
2. "If the whole cluster is gone tomorrow, how long until checkout is back (**RTO**), and how much data is lost (**RPO**)?"

The current answer is "we have backups", but nobody has ever restored one.

Your job: build a highly available cluster, break it on purpose, and measure what really happens. Then destroy it completely and restore the business data into a brand-new cluster, with a stopwatch running.

> 💻 **Resources:** this task needs about 6 GB of free RAM on top of Docker.
> - `docker pause` on the `lab` nodes frees CPU but **not** RAM.
> - If memory is tight, run `kind delete cluster --name lab` and recreate it from the Lab Setup before Task 41.

### 🧠 You will master
- HA control-plane anatomy:
  - Stacked etcd, the API load balancer.
  - Leader election for the scheduler and controller-manager (Leases).
- etcd **quorum** maths, and why 3 or 5 members, never 2 or 4.
- **Fail-static:** what keeps working when the API is down, and what silently stops.
- The node-failure timeline:
  - The node-monitor grace period, `unreachable` taints, `tolerationSeconds`.
  - Endpoint removal, and the error window users actually see.
- StatefulSet **at-most-once** semantics and the `node.kubernetes.io/out-of-service` taint (non-graceful node shutdown).
- Velero:
  - Backup storage locations, schedules and TTLs.
  - File-system backup and its **hostPath** limitation.
  - **Application-consistent** backups with hooks.
- A real DR drill: measured RTO and RPO, a read-only backup location, a runbook.
- Multi-region architecture: active-passive vs active-active, GSLB, replication and RPO.

### 🛠️ Mission

**Part A — Build an HA cluster**
1. Create `t40-ha` with **3 control planes and 2 workers** (Hints). Then look at what kind built:
   - `docker ps --filter name=t40-ha`: what is `t40-ha-external-load-balancer`, and which port does your kubeconfig point at?
   - `kubectl get pods -n kube-system -o wide | grep -E 'etcd|apiserver|scheduler|controller'`: how many of each, and on which nodes?
   - The etcd member list and `endpoint status --cluster` (the `etcdctl` helper is in Hints): who is the etcd **leader**?
   - `kubectl -n kube-system get lease kube-scheduler kube-controller-manager -o custom-columns=NAME:.metadata.name,HOLDER:.spec.holderIdentity`: three schedulers run, but only one schedules. Why?
2. Start two monitors and keep them running for Parts B and C (Hints):
   - **API loop** (terminal 1): `kubectl get --raw=/readyz` once a second, printing `UP` or `DOWN`.
   - **Data-plane probe** (a container): `curl` to the `web` NodePort on `t40-ha-worker` five times a second, printing the status code.
3. In `t40`, deploy `web` (nginx, 4 replicas spread over both workers, NodePort 30080) and the StatefulSet `ledger` (2 replicas, one per worker preferred).

**Part B — Lose the control plane**

Before each drill, **write down your prediction**. Then run it.

4. **Lose one.** Pause the control-plane node that hosts the **etcd leader**: `docker pause <node>`.
   - How long was the API `DOWN`, if at all?
   - Who is the new etcd leader? Did the scheduler/controller-manager Lease holders move?
   - Did the data plane notice anything?
5. **Lose two.** Pause a second control plane. Etcd now has 1 of 3 members, so there's no quorum.
   - The API is `DOWN`. Try `kubectl scale deploy web --replicas=6`: what happens?
   - Is the data-plane probe still getting `200`? Why does the shop keep working with no control plane?
   - List what has **silently stopped**:
     - Scheduling and self-healing.
     - HPA.
     - Endpoint updates.
     - New deploys.
     - Token and certificate rotation.
     - Your Task 39 canary analysis.
   - Inspect etcd from inside the node: `kubectl` can't help now (Hints: `docker exec` + `crictl`).
6. **Recover.** Unpause **one** node. How long until `UP`? Then unpause the other and check that all three etcd members are healthy and caught up.
7. Answer in writing:
   - Why would 4 members be no better than 3?
   - What does a 2-data-centre etcd layout do when the link between the sites breaks?

**Part C — Lose a worker**
8. Pause `t40-ha-worker2` and start a stopwatch. Record:
   1. When the data-plane probe starts failing, and what share of requests fail. (They're the ones kube-proxy sends to pods on the frozen node.)
   2. When the node turns `NotReady`, and which taint it gets (`kubectl describe node`).
   3. When the probe is clean again, and why it recovers *at that moment*.
   4. When `web`'s pods on worker2 are evicted and replaced. Why ~5 minutes? Find the injected toleration in `kubectl get pod -o yaml`.
   5. What happens to `ledger`'s pod on worker2: it stays `Terminating` forever, and no replacement appears. Why is that the **correct** behaviour for a StatefulSet?
9. Unpause, wait until everything is Ready, then:
   - Give `web` explicit `tolerationSeconds: 30` for `unreachable` and `not-ready` (Hints) and repeat the drill.
   - What did you gain? What would this setting do during a 60-second network blip across a 100-node cluster?
    - Also give `web` a PodDisruptionBudget with `minAvailable: 3`. Explain why it does nothing for this unplanned node failure, but would stop a `kubectl drain` from taking out too many `web` pods at once.
10. Repeat the pause one more time. This time, act as the on-call engineer who has *confirmed the machine is dead*:
    - Apply the `node.kubernetes.io/out-of-service=nodeshutdown:NoExecute` taint and watch `ledger` move.
    - Then unpause and **remove** the taint.
    - Answer in writing: what could go wrong if the node had only been partitioned, not dead? This is called **fencing**.

**Part D — Back up the business, not just the YAML**
11. Start the S3-compatible object store (SeaweedFS) on the `kind` Docker network, create the bucket `velero`, then install the Velero CLI and server with the node-agent (Hints).
12. In `t40-app`, deploy PostgreSQL (`postgres:17-alpine`) as a StatefulSet (Hints):
    - A PVC for its data directory, plus an `emptyDir` mounted at `/backup`.
    - Velero **hook annotations**:
      - A pre-backup hook runs `pg_dump` into `/backup/shop.sql`.
      - A post-restore hook loads that file once Postgres is ready.

    Seed 1,000 rows into `orders`.
13. Check an assumption before you trust it:
    - `kubectl get pv -o jsonpath='{.items[*].spec.hostPath}'`: what kind of volume did kind's `standard` StorageClass create?
    - Then read the Velero docs' file-system backup limitations. Why did you need a dump hook at all?
14. Create a schedule `shop-hourly` (`@every 1h`, TTL 72h, namespace `t40-app`). Trigger a backup now with `velero backup create --from-schedule shop-hourly --wait`.
    - Read `velero backup describe <name> --details` and `velero backup logs <name>`.
    - Find the line about the `data` volume. What did Velero skip, and why will your restore still work?
15. Record **T_backup** (the backup's completion time). Then insert 50 rows named `late-*`: they're your unprotected data.

**Part E — The disaster**
16. Record **T_disaster**, then delete the whole cluster: `kind delete cluster --name t40-ha`. It's gone, along with its etcd.
17. Restore into a new cluster, `t40-dr`, and keep the stopwatch running (Hints):
    1. Create the cluster.
    2. Install Velero against the same bucket.
    3. Wait for the backups to appear in `velero backup get`.
    4. Set the backup location to **`ReadOnly`**, so the DR side can't delete or overwrite the primary's backups.
    5. `velero restore create --from-backup <name> --wait`.
    6. Watch the restore hook load the dump.
18. Record **T_restored**, the moment `select count(*) from orders` answers. Then calculate:
    - **RTO** = T_restored − T_disaster.
    - **RPO** = T_disaster − T_backup.
    - Confirm the data loss: 1,000 rows restored, 0 of the 50 `late-*` rows.

    Now explain to the auditors: which part of your RTO was waiting for tools, and which was waiting for decisions?

**Part F — Write it down**
19. Write a one-page **DR runbook** for checkout (template in Hints):
    - Trigger criteria, and who may declare a disaster.
    - The exact commands, with verification after each step.
    - Communication.
    - The criteria for failing back.
20. Write a **multi-region design** for checkout with targets **RTO 15 min, RPO 1 min**. Cover:
    - Active-passive vs active-active.
    - How traffic moves (GSLB / health-checked DNS, and TTLs).
    - How the **database** replicates, and why async replication means RPO > 0.
    - How both clusters stay identical (GitOps, an ApplicationSet with a cluster generator).
    - How often you will test it.

    Model answer in Hints.

**Part G — Manage two clusters from one place**

21. If Task 35's Argo CD is still running, register `t40-dr` with it (`argocd cluster add kind-t40-dr --name dr`). Write an ApplicationSet with a cluster generator that deploys the same `web` manifests to both clusters. Explain how a cluster generator differs from a list generator.
22. Write one paragraph comparing three ways to reach a second cluster: a multi-cluster networking or service-export tool (Submariner or Liqo), a global DNS or load balancer in front of both clusters, and application-level replication. Say which one you'd pick for checkout, and why.

### 💥 Break it
- **The backup that wasn't.** Do this one in `t40-ha`, **between steps 15 and 16** (before the disaster):
  1. Remove the hook annotations from the StatefulSet. The pod restarts with a fresh, empty `/backup`.
  2. Take a new backup, and restore it into a scratch namespace with `--namespace-mappings t40-app:t40-scratch`.
  3. The backup says `Completed`, yet in `t40-scratch` Postgres starts as a brand-new database: the `orders` table **doesn't even exist**.
  4. Find the `hostPath volume which is not supported` warning in `velero backup logs`.
  5. Put the hooks back, take a fresh backup, and use **that** backup's name in step 17.

  Write the sentence you'll say in interviews: *"A backup isn't a backup until you've restored it."*
- **Restore collision.** Run the same restore again into `t40-app` while it still exists. Read the warnings:
  - By default (`--existing-resource-policy=none`), existing objects are skipped.
  - What would `update` change? What would it still not change?
  - Why are verification restores done into a mapped namespace, or a scratch cluster?
- **Blind backups.** Break the backup location on purpose (either cluster works):
  - Use a wrong `s3Url`, or a wrong key in the `cloud-credentials` Secret.
  - Watch `velero backup-location get` turn `Unavailable`. From now on, every scheduled backup would fail, silently, unless someone is watching.
  - Which signals would have paged you? `velero_backup_last_successful_timestamp` and backup-location availability, alerted on the way Task 36 taught.
  - Undo the change and confirm the location is `Available` again.

### ✅ Prove it
- [ ] You can draw the HA control plane: 3 API servers behind a load balancer, 3 stacked etcd members, and one active scheduler and controller-manager each (Leases).
- [ ] Measured: the API impact of losing 1 control plane, then 2 (quorum loss), and the recovery time after unpausing one.
- [ ] Shown that the data plane kept serving during quorum loss, with a list of what silently stopped.
- [ ] Node-failure timeline measured: errors start, NotReady, errors stop, eviction (default vs. 30 s).
- [ ] `ledger` moved only after the out-of-service taint, and you can explain fencing.
- [ ] An app-consistent backup with hooks; the hostPath limitation found in the logs.
- [ ] A full DR drill into `t40-dr`: 1,000 rows restored and 0 `late-*` rows, with RTO and RPO measured.
- [ ] Written: the DR runbook and the multi-region design.
- [ ] The ApplicationSet with the cluster generator, producing one Application per cluster.

```bash
kubectl --context kind-t40-dr -n t40-app exec pg-0 -- psql -U postgres -d shop -tAc \
  "select count(*) filter (where item like 'item-%'), count(*) filter (where item like 'late-%') from orders"
# expect: 1000|0
velero --kubecontext kind-t40-dr restore get                       # Phase: Completed
kubectl --context kind-t40-dr -n velero get backupstoragelocation default \
  -o jsonpath='{.spec.accessMode} {.status.phase}{"\n"}'           # ReadOnly Available
```

### 🎤 Interview drill
1. "How many control-plane nodes do you run, and why? What happens when you lose one? Two?"
2. "The API server is down. Is production down?"
3. "A node dies. Walk me through the timeline until its pods run elsewhere. Why don't StatefulSet pods move on their own?"
4. "How do you back up a Kubernetes cluster *and its data*, and how do you know the backup works?"
5. "Design checkout for RTO 15 minutes and RPO 1 minute across two regions."

<details><summary><b>Answer key</b></summary>

1. **Three, or five for large and critical clusters, spread across failure domains (zones).** etcd needs a majority: quorum = ⌊n/2⌋ + 1.
   - 3 members tolerate 1 failure; 5 tolerate 2.
   - 4 members also tolerate only 1, but every write must reach 3 of them. That's slower, with no extra safety.
   - 2 members tolerate **0** failures: worse than 1.
   - **Losing one:** a short blip while etcd re-elects a leader and the load balancer marks the dead API server down. Then it's business as usual, just without spare capacity.
   - **Losing two of three:** no quorum, so the API is unavailable until a member comes back. Never "fix" this by forcing a new single-member cluster unless you're restoring from a snapshot on purpose.
2. **Usually not, at first.** Kubernetes fails static:
   - Running pods keep running.
   - kube-proxy/iptables rules and CoreDNS's data stay in place, so traffic keeps flowing.
   - But **nothing changes**: no scheduling, no self-healing, no scaling (HPA), no endpoint updates, no deploys, no token or certificate rotation.
   - Risk grows with time, and any failure now stays broken. Restoring quorum is the priority.
3. **The node-failure timeline:**
   - The kubelet stops posting heartbeats. After `node-monitor-grace-period` (50 s on recent versions; 40 s before), the node becomes `NotReady`/`Unknown`, gets the `node.kubernetes.io/unreachable:NoExecute` taint, and its pods are marked not Ready.
   - Endpoints drop them, so the errors stop. Until that moment, kube-proxy kept sending a share of requests to the dead node.
   - After the default `tolerationSeconds: 300`, the pods are evicted. A Deployment immediately creates replacements elsewhere.
   - A StatefulSet guarantees **at most one** pod per identity. The old pod can't be *confirmed* dead (the kubelet is unreachable), so creating `ledger-1` elsewhere could give two writers.
   - A human (or automation with real fencing) confirms the node is off and applies the `out-of-service` taint. Pods are then force-deleted, volumes detached, and the replacement starts.
4. **Two layers:**
   - **Cluster state:** etcd snapshots (Task 31) for the control plane, plus Velero/GitOps for namespaced resources.
   - **Data:** volume snapshots or file-system backup, and **application-consistent** dumps for databases, using hooks or the database's own tooling.
   - Store backups off-cluster and immutable (object lock), with a TTL that matches your retention policy.
   - **Prove it:** scheduled restore tests into a scratch cluster, with measured RTO/RPO, and alerts on backup freshness and storage-location health.
   - The DR cluster uses the backup location **read-only**.
5. **Warm standby (active-passive):**
   - Cluster B is always deployed and synced by GitOps (an ApplicationSet targeting both clusters), scaled down but ready.
   - **Database:** a managed cross-region replica with continuous async replication, giving an RPO of seconds (meets 1 min). Synchronous replication would give RPO 0, but costs latency on every write.
   - **Traffic:** health-checked GSLB/DNS with a low TTL (30–60 s), or an anycast global load balancer.
   - **Failover runbook:** promote the replica → scale up B → switch traffic → verify. Practised quarterly, it fits inside 15 minutes.
   - **Active-active** cuts RTO to about zero, but needs multi-writer data or data partitioned by user/region. It's far harder: conflicts, consistency.
   - Mention the failure you must avoid: **split brain**. Only one primary database may ever accept writes.
</details>

<details><summary><b>💡 Hints</b></summary>

**kind-t40-ha.yaml:**
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: t40-ha
nodes:
- role: control-plane
- role: control-plane
- role: control-plane
- role: worker
- role: worker
```
```bash
kind create cluster --config kind-t40-ha.yaml          # context: kind-t40-ha
kubectl get nodes                                      # 3 control planes + t40-ha-worker, t40-ha-worker2
```
Use **`docker pause` / `docker unpause`** for every failure drill, never `docker stop`:
- A paused node is frozen, exactly like a hung machine.
- A stopped kind node may get a new IP when it restarts, which breaks a multi-node kind cluster.

**etcdctl helper** (needs a working API; when quorum is lost, use the `crictl` version below):
```bash
etcdctl() {
  kubectl -n kube-system exec etcd-t40-ha-control-plane -- etcdctl \
    --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key "$@"
}
etcdctl member list -w table
etcdctl endpoint status --cluster -w table      # IS LEADER, RAFT TERM, RAFT INDEX
```
If `etcd-t40-ha-control-plane` is the node you paused, exec into another member's pod instead.

**When quorum is lost** (pick a node you did *not* pause):
```bash
docker exec -it t40-ha-control-plane3 sh -c 'crictl exec $(crictl ps --name etcd -q) etcdctl \
  --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health --cluster'
```

**The monitors:**
```bash
# terminal 1: the API, through kind's load balancer
while true; do
  if kubectl --context kind-t40-ha get --raw=/readyz --request-timeout=2s >/dev/null 2>&1; then s=UP; else s=DOWN; fi
  echo "$(date +%T) $s"; sleep 1
done | tee api.log

# the data plane: a container on the same Docker network as the nodes
docker run -d --name t40-probe --network kind curlimages/curl:8.8.0 sh -c \
  'while true; do echo "$(date +%T) $(curl -s -o /dev/null -m 1 -w %{http_code} http://t40-ha-worker:30080/)"; sleep 0.2; done'
docker logs -f t40-probe                       # 000 = timeout or connection failure
docker logs t40-probe | awk '$2 != "200"' | head -1    # first failure
```

**t40-workloads.yaml:**
```yaml
apiVersion: v1
kind: Namespace
metadata: {name: t40}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: web, namespace: t40}
spec:
  replicas: 4
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      topologySpreadConstraints:
      - {maxSkew: 1, topologyKey: kubernetes.io/hostname, whenUnsatisfiable: DoNotSchedule, labelSelector: {matchLabels: {app: web}}}
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        ports: [{containerPort: 80}]
        readinessProbe: {httpGet: {path: /, port: 80}, periodSeconds: 2}
---
apiVersion: v1
kind: Service
metadata: {name: web, namespace: t40}
spec:
  type: NodePort
  selector: {app: web}
  ports: [{port: 80, targetPort: 80, nodePort: 30080}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: ledger, namespace: t40}
spec:
  serviceName: ledger
  replicas: 2
  selector: {matchLabels: {app: ledger}}
  template:
    metadata: {labels: {app: ledger}}
    spec:
      topologySpreadConstraints:
      - {maxSkew: 1, topologyKey: kubernetes.io/hostname, whenUnsatisfiable: ScheduleAnyway, labelSelector: {matchLabels: {app: ledger}}}
      containers:
      - name: ledger
        image: busybox:1.36
        command: ["sh", "-c", "while true; do date; sleep 5; done"]
```
`ledger` has no volumes on purpose. With a kind local volume, the replacement would stay `Pending` even after the taint, because its PV is pinned to the dead node. That's another reason real HA needs replicated storage or replication at the application level.

**Faster eviction for `web`** (add under `spec.template.spec`):
```yaml
      tolerations:
      - {key: node.kubernetes.io/unreachable, operator: Exists, effect: NoExecute, tolerationSeconds: 30}
      - {key: node.kubernetes.io/not-ready, operator: Exists, effect: NoExecute, tolerationSeconds: 30}
```
- These override the defaults (300 s) that the `DefaultTolerationSeconds` admission plugin injects.
- The trade-off: a short network blip now causes mass rescheduling. The node lifecycle controller dampens this: it slows evictions when many nodes are unhealthy at once.

**Fencing, then the taint:**
```bash
kubectl taint node t40-ha-worker2 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
kubectl -n t40 get pods -o wide -w             # ledger-N is force-deleted and recreated on t40-ha-worker
docker unpause t40-ha-worker2
kubectl taint node t40-ha-worker2 node.kubernetes.io/out-of-service=nodeshutdown:NoExecute-
```

**What to expect** (your seconds will differ; the order shouldn't):

| Drill | API loop | Data plane | Why |
|---|---|---|---|
| Pause 1 control plane (the etcd leader) | `DOWN` for 0 to a few s | all `200` | New etcd election; the LB health-checks the dead API server out |
| Pause a 2nd control plane | `DOWN` | all `200` | 1 of 3 members: no quorum, so no reads or writes through the API |
| Unpause one | `UP` after ~10–30 s | all `200` | Quorum is back; controllers re-acquire their Leases |
| Pause `t40-ha-worker2` | `UP` | ~50% `000` until `NotReady` (~50 s) | kube-proxy still routes to pods on the frozen node |
| + ~5 min | `UP` | clean | `tolerationSeconds: 300` expires; `web` replaced, `ledger` stuck `Terminating` |

**The object store** (SeaweedFS's S3 gateway; the MinIO image used in older guides is no longer published):
```bash
cat > s3.json <<'EOF'
{"identities":[{"name":"velero","credentials":[{"accessKey":"velero","secretKey":"velero-lab-secret"}],
  "actions":["Admin","Read","Write","List","Tagging"]}]}
EOF
docker run -d --name t40-s3 --network kind -v t40-s3-data:/data \
  -v "$PWD/s3.json":/etc/seaweedfs/s3.json:ro \
  chrislusf/seaweedfs:4.59 server -dir=/data -s3 -s3.config=/etc/seaweedfs/s3.json
sleep 10
docker run --rm --network kind -e AWS_ACCESS_KEY_ID=velero -e AWS_SECRET_ACCESS_KEY=velero-lab-secret \
  -e AWS_DEFAULT_REGION=us-east-1 amazon/aws-cli --endpoint-url http://t40-s3:8333 s3 mb s3://velero
S3_IP=$(docker inspect -f '{{.NetworkSettings.Networks.kind.IPAddress}}' t40-s3); echo "$S3_IP"
```
- Pods use the container's **IP**, because cluster DNS can't resolve Docker container names.
- The store lives outside both clusters, like a real off-site bucket. Keep it running until the end of the task.
- These are lab-only credentials; never reuse them.

**Velero** (check the plugin compatibility matrix in the Velero AWS plugin README when you change versions):
```bash
curl -LO https://github.com/velero-io/velero/releases/download/v1.19.0/velero-v1.19.0-linux-amd64.tar.gz
tar -xzf velero-v1.19.0-linux-amd64.tar.gz && sudo mv velero-v1.19.0-linux-amd64/velero /usr/local/bin/
printf '[default]\naws_access_key_id = velero\naws_secret_access_key = velero-lab-secret\n' > credentials-velero

velero install --provider aws \
  --image velero/velero:v1.19.0 \
  --plugins velero/velero-plugin-for-aws:v1.15.0 \
  --bucket velero --secret-file ./credentials-velero \
  --use-volume-snapshots=false \
  --backup-location-config region=us-east-1,s3ForcePathStyle="true",s3Url=http://$S3_IP:8333 \
  --use-node-agent --default-volumes-to-fs-backup
kubectl -n velero rollout status deploy/velero
velero backup-location get                     # PHASE: Available
```
`--default-volumes-to-fs-backup` makes file-system backup opt-out. The opt-in alternative is the pod annotation `backup.velero.io/backup-volumes: <names>`.

**t40-app.yaml** (PostgreSQL with Velero hooks):
```yaml
apiVersion: v1
kind: Namespace
metadata: {name: t40-app}
---
apiVersion: v1
kind: Secret
metadata: {name: pg, namespace: t40-app}
stringData: {password: lab-only-password}
---
apiVersion: v1
kind: Service
metadata: {name: pg, namespace: t40-app}
spec:
  clusterIP: None
  selector: {app: pg}
  ports: [{port: 5432}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: pg, namespace: t40-app}
spec:
  serviceName: pg
  replicas: 1
  selector: {matchLabels: {app: pg}}
  template:
    metadata:
      labels: {app: pg}
      annotations:
        pre.hook.backup.velero.io/container: postgres
        pre.hook.backup.velero.io/command: '["/bin/sh","-c","pg_dump -h 127.0.0.1 -U postgres -d shop --clean --if-exists -f /backup/shop.sql"]'
        pre.hook.backup.velero.io/timeout: 120s
        pre.hook.backup.velero.io/on-error: Fail
        post.hook.restore.velero.io/container: postgres
        post.hook.restore.velero.io/command: '["/bin/sh","-c","until pg_isready -h 127.0.0.1 -U postgres; do sleep 1; done; psql -h 127.0.0.1 -U postgres -d shop -v ON_ERROR_STOP=1 -f /backup/shop.sql"]'
        post.hook.restore.velero.io/wait-for-ready: "true"
        post.hook.restore.velero.io/wait-timeout: 5m
        post.hook.restore.velero.io/exec-timeout: 120s
        post.hook.restore.velero.io/on-error: Fail
    spec:
      containers:
      - name: postgres
        image: postgres:17-alpine
        env:
        - {name: POSTGRES_DB, value: shop}
        - name: POSTGRES_PASSWORD
          valueFrom: {secretKeyRef: {name: pg, key: password}}
        - {name: PGDATA, value: /var/lib/postgresql/data/pgdata}
        ports: [{containerPort: 5432}]
        readinessProbe:
          exec: {command: ["pg_isready", "-h", "127.0.0.1", "-U", "postgres"]}
          periodSeconds: 5
        volumeMounts:
        - {name: data, mountPath: /var/lib/postgresql/data}
        - {name: backup, mountPath: /backup}
      volumes:
      - name: backup
        emptyDir: {}
  volumeClaimTemplates:
  - metadata: {name: data}
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: standard
      resources: {requests: {storage: 1Gi}}
```
How the pieces fit:
- **Backup:** the pre-hook writes a consistent dump to the `emptyDir`. File-system backup copies that `emptyDir` (it's supported), but skips `data`, which is a **hostPath** PV on kind.
- **Restore:** Velero recreates the pod. An init container waits until the node-agent has put `shop.sql` back. Postgres starts on an empty PVC. The post-restore hook loads the dump.
- **`-h 127.0.0.1` is deliberate.** During first-time initialisation, the image runs a temporary server that only listens on a Unix socket. TCP readiness means the *real* server is up.
- Some local-path provisioner versions can create `local`-type PVs instead (via a StorageClass or PVC annotation). File-system backup supports those. Don't count on it here; check `spec.hostPath` as in step 13.

**Seed data, schedule, backup:**
```bash
kubectl -n t40-app exec pg-0 -- psql -U postgres -d shop -c \
  "create table orders(id serial primary key, item text, created_at timestamptz default now());
   insert into orders(item) select 'item-'||g from generate_series(1,1000) g;"
velero schedule create shop-hourly --schedule="@every 1h" --include-namespaces t40-app --ttl 72h
velero backup create --from-schedule shop-hourly --wait
velero backup get
velero backup logs <name> | grep -i hostpath
date +%T                                         # T_backup
kubectl -n t40-app exec pg-0 -- psql -U postgres -d shop -c \
  "insert into orders(item) select 'late-'||g from generate_series(1,50) g;"
```

**The disaster and the restore:**
```bash
date +%T; kind delete cluster --name t40-ha                # T_disaster
docker rm -f t40-probe
kind create cluster --name t40-dr                          # context: kind-t40-dr
velero install ...                                         # the same command as before ($S3_IP is unchanged)
velero backup get                                          # backups appear after the first sync (~1 min)
kubectl -n velero patch backupstoragelocation default --type merge -p '{"spec":{"accessMode":"ReadOnly"}}'
velero restore create shop-dr --from-backup <name> --wait
velero restore describe shop-dr --details                  # hooks, warnings, volume restores
kubectl -n t40-app get pods -w
kubectl -n t40-app exec pg-0 -- psql -U postgres -d shop -tAc "select count(*) from orders"; date +%T   # T_restored
```
If a restore needs a different StorageClass in the target cluster, Velero's `change-storage-class` ConfigMap remaps it.

**DR runbook template:**
```markdown
# DR runbook: checkout (owner: platform team, last tested: YYYY-MM-DD, measured RTO: __ min)
## Declare
- Trigger: primary cluster/region unavailable > 15 min, or data corruption confirmed.
- Who may declare: incident commander + engineering manager on call.
## Steps (verify after every step)
1. Freeze deploys; post status-page update (template link).
2. Create/scale target cluster → verify nodes Ready.
3. Install Velero, BSL ReadOnly → verify `velero backup get` lists last night's backup.
4. Restore → verify restore Completed, hooks succeeded, row counts vs. last known.
5. Switch traffic (DNS/GSLB) → verify synthetic checkout succeeds from outside.
## Communicate
- Every 30 min to stakeholders; data-loss window (RPO) stated explicitly.
## Fail back
- Only after primary is rebuilt, data re-synced, and a quiet window agreed.
```

**Multi-region model answer for step 20:**

| Concern | Choice for checkout |
|---|---|
| Topology | Active-passive warm standby in region B. Same manifests through GitOps (an ApplicationSet cluster generator), scaled to minimum |
| Data | Managed Postgres with a cross-region async replica (lag of a few seconds, so RPO ≪ 1 min). Promote it on failover |
| Traffic | Health-checked GSLB/DNS with a 30–60 s TTL, or a global anycast load balancer |
| Failover | A runbook plus one-click automation: promote the replica → scale up B → switch traffic → run a synthetic checkout. Target < 15 min |
| Avoid | Split brain. Fence the old primary (revoke its writes) before promoting the replica |
| Prove | A quarterly game day with measured RTO/RPO (Task 43), and a restore test every month |
</details>

### 🚀 Stretch
- **Control-plane backup, the hard way.** Take an `etcdctl snapshot save` from `t40-ha`. Then rebuild a 3-member etcd cluster from it after losing all members. Compare the result with what Velero gives you.
- **Volume data without dumps.** In a kubeadm VM lab with a CSI driver, use Velero's CSI snapshot data movement for PVC contents. Compare the consistency guarantees with your `pg_dump` hook.
- **Multi-cluster GitOps.** Register both kind clusters in Argo CD and deploy `web` to both with an ApplicationSet cluster generator.
  - From inside another cluster, the API address must be the internal one: use `kind get kubeconfig --name t40-dr --internal`.
- **Ransomware-proof backups.** Read about S3 object lock (immutability). Why must the credentials in a production cluster be unable to delete their own backups?
- **Alert on backup freshness:** page when `time() - velero_backup_last_successful_timestamp{schedule="shop-hourly"} > 2 * 3600`.

---

## Task 41 — Capacity, Performance & FinOps: Find the Knee, Cut the Bill

**Level:** 🔴 Expert · **⏱️** 150 min · **Namespaces:** `t41`, `t41-dev`

### 🎯 Scenario
Two emails land on the same Monday:
- **The CFO:** "Our Kubernetes bill grew 40% this year while traffic grew 10%. Explain it, then fix it."
- **The catalog team:** "Black Friday is in six weeks. How many pods do we need? And why does p99 spike when CPU is only at 30%?"

Nobody has numbers. "Add more pods" and "cut every request in half" are both guesses: the first wastes money, and the second causes an outage. Today you replace guesses with measurements:
- where one pod breaks;
- what CPU limits really cost;
- where every dollar goes;
- a capacity plan you can defend line by line.

> 🧑‍🏫 **Tutor's note:** performance and cost are the same problem seen from two sides. Every request you don't measure becomes either a slow user or an idle core you pay for. Interviewers love candidates who can move between the two in one breath: "p99 is high *because* of this limit, and fixing it saves *this* much".

> 💻 **Resources:** this task runs on `lab` (`kubectl config use-context kind-lab`). Load tests need CPU, so delete Task 40's clusters first: `kind delete cluster --name t40-dr` (and `t40-ha`, if it still exists). It also needs:
> - kube-prometheus-stack from Task 36 (your `kps-values.yaml` and its helm command);
> - metrics-server and VPA from Task 13.
>
> If you recreated `lab` after Task 40, reinstall those first.

### 🧠 You will master
- **Load testing that doesn't lie:** open vs closed models, **coordinated omission**, and a k6 step test that finds the **latency knee**.
- **Little's Law** (L = λ·W) for sizing load-generator VUs, thread pools and database connection pools.
- The **throttling tax:** how a CPU limit hurts p99 long before average CPU reaches the limit, measured with cAdvisor, plus the `GOMAXPROCS` fix.
- **CPU cost per request**, and an **HPA target derived from data** rather than copied from a blog.
- **Right-sizing** from Prometheus percentiles vs **VPA** (including VPA's 250 MiB floor and its OOM bump), and in-place resize vs GitOps.
- **Cost allocation:** allocated, idle and unallocated cost; showback by team; unit economics.
- **Scale-to-zero schedules** with server-side apply, and why they can save exactly $0.
- A **Black Friday capacity model** with N+1 zones, node packing and a downstream check.

### 🛠️ Mission

**Part A — Find the knee**

1. Create `t41` and deploy `catalog` (YAML in Hints):
   - podinfo `6.7.0`, **1 replica**;
   - `requests: {cpu: 100m, memory: 64Mi}` and `limits: {cpu: 100m, memory: 128Mi}`;
   - a Service, and a ServiceMonitor labelled `release: kps`.

   Why is the CPU limit equal to the request for this test? Every kind node claims your whole laptop (Task 15). A limit equal to the request keeps the test honest: you measure what one pod is **guaranteed**, which is the worst case on a busy node, not what it can borrow from an idle laptop.
2. Save `knee.js` and the `k6run` helper from the Hints. `knee.js` is an **open-model step test**. For each rate in `RATES`, it holds a `constant-arrival-rate` for `STEP` seconds. At the end it prints one row per step with:
   - the target and achieved rate;
   - p50, p95 and p99;
   - the error percentage and **dropped iterations**;
   - in-flight requests (L = λ·W);
   - a verdict against the SLO: p99 ≤ 100 ms, errors < 1%, nothing dropped.
3. Run it (about 6 minutes) and keep the output:
   ```bash
   k6run knee.js RATES=50,100,200,300,400,600,800,1000 | tee knee-v1.txt
   ```
   - The **knee** is the last `OK` row before p99, errors or drops take off. Write that rate down as `R_knee`.
   - **Every row is `OK`?** podinfo is faster than your laptop's k6 can push. Halve the CPU request **and** limit to `50m` and rerun. Don't raise the rates instead: k6 and the cluster share the same machine.
   - **p99 is bad even at 50 rps?** Note it and keep going; Part B explains it.
4. Read the table like a performance engineer:
   - Where does p99 start rising while p50 stays flat? That's queueing starting: a few unlucky requests are waiting.
   - Where do **dropped iterations** appear? Check it with Little's Law: in-flight = achieved rate × average latency. When in-flight needs more VUs than the script's `maxVUs`, k6 has no free VU to send the next request. It *tells* you, instead of silently sending less.
   - Past the knee, does the achieved rate still match the target rate? When it doesn't, the pod's throughput has saturated.
   - Is the bottleneck the service or the load generator? Run `kubectl top pod -n t41` during a step. If the k6 pod is pegged, you found k6's knee, not catalog's.
5. **CPU cost per request.**
   - Run one quiet step well below the knee: `k6run knee.js RATES=100 STEP=120`.
   - As soon as it finishes, query `sum(rate(container_cpu_usage_seconds_total{namespace="t41",container="catalog"}[2m]))` and divide by 100. That's CPU-seconds per request, the most useful number in capacity planning.
   - Work out `util_knee` = (CPU per request × `R_knee`) ÷ CPU request.

   Does the knee come at 100% of the request, or earlier? Keep the answer for Part B.

**Part B — The throttling tax**

6. Pick `R_test` ≈ 60% of `R_knee`. Run `k6run knee.js RATES=<R_test> STEP=120` against three variants of `catalog`. Wait for each rollout to finish before you test; the patches are in the Hints.

   | Variant | CPU limit | `GOMAXPROCS` |
   |---|---|---|
   | V1 | 100m | Go's default: **every** CPU the node reports (podinfo 6.7.0 is built with Go 1.22) |
   | V2 | 100m | From the downward API `limits.cpu`, which rounds 100m up to **1** |
   | V3 | **None** (the request stays 100m) | Go's default |

   For each variant, record four numbers (queries in the Hints):
   - k6's p99;
   - the server-side p99, from podinfo's own histogram;
   - the **throttled-period ratio**;
   - the CPU used.
7. Explain your table in four sentences, using these ideas:
   - A CPU limit becomes a CFS quota per **100 ms period**: 100m means 10 ms of CPU time per period, across **all** threads.
   - With `GOMAXPROCS` = 12, the Go runtime can burn those 10 ms in under 1 ms of wall time. Then every thread waits for the next period, and whichever request was in flight absorbs the wait.
   - Average CPU over a 2-minute window looks fine; p99 doesn't.

   Then answer:
   - Why does V3 have **no** throttling series at all?
   - Since **Go 1.25**, the runtime sets `GOMAXPROCS` from the cgroup CPU limit automatically. JVMs have been container-aware since Java 10 / 8u191. Which runtime versions does NovaCart run, and what would that change about V1?
8. **Derive the HPA target from data, not habit.** You plan capacity on the **guaranteed** case, so use `util_knee` from step 5, which was measured under the limit.
   - Scale-up takes time. The metrics window, the HPA sync, pod start-up and readiness add up to roughly 60–90 s.
   - Suppose traffic can grow **30%** in that time. Then the HPA has to act while there's still 30% headroom: `target = util_knee ÷ 1.3`.
   - Write your target down and compare it with the 80% that teams copy from blog posts. Which one would have paged someone on Black Friday?
   - From your V1–V3 data, decide NovaCart's CPU-limit policy for catalog, and keep catalog on that variant for the rest of this task.

**Part C — Start the fleet and the meter**

9. Deploy three more podinfo services in `t41`, with 2 replicas each and requests "as found in the wild":

   | App | CPU request | Memory request | How it got that way |
   |---|---|---|---|
   | `reviews` | `1` | `1Gi` | Copied from a Java template in 2021 |
   | `search` | `10m` | `16Mi` | "Requests are optional, right?" |
   | `cart` | `100m` | `64Mi` | Someone measured once |

   Start `steady.js` as a **40-minute Job** (Hints). It sends:
   - catalog 50 rps;
   - reviews 20 rps;
   - cart 30 rps;
   - search 30 rps, with a burst to 200 rps every 5 minutes.

   Do steps 10–13 while it runs.
10. Create a VPA in `updateMode: "Off"` for each of `reviews`, `search` and `cart`. "Off" means it only makes recommendations; nothing changes.
11. Apply the **FinOps recording rules** (`finops.yaml` in Hints).
    - The prices are NovaCart's fictional blended rates: **$0.032 per vCPU-hour** and **$0.0043 per GiB-hour**.
    - They're stored as metrics, so finance can change a price without anyone touching a query.
     - Shared namespaces: allocate by pod labels such as `team` and `cost-center` instead of by namespace, and aggregate with `sum by (team)`. Say what happens to the cost of a pod that has no `team` label.

    Per namespace, the rules compute:
    - **Allocated cost** = max(requested, used) × price. You pay for what you reserve, plus anything you burst above it. This is the OpenCost-style rule.
    - **Idle cost** = (requested − used, never below 0) × price. The **team** owns this.

    And per cluster:
    - **Total cost** = every node's allocatable × price. That's what the invoice says.
    - **Unallocated cost** = total − all allocated cost. It's capacity nobody asked for, and the **platform** team owns it.
12. **Showback by team.** kube-state-metrics exports **no** Kubernetes labels unless you allow-list them.
    - Allow-list the namespace label `team` (Hints).
    - Label `t41` with `team=catalog`, and `monitoring` and `kube-system` with `team=platform`. (`t41-dev` gets `team=catalog` when you create it in Part E.)
    - Produce the cost per team per month.
    - Everything else lands in `label_team=""`, the **unowned** bucket. How would you drive it to zero for good? Task 42 gives you the tool.
13. **Unit economics.** Compute catalog's cost per **million requests** (Hints).
    - Why does a CFO trust this number more than the total bill?
    - What does it mean if the total rises 40% but this number falls?

**Part D — Right-size with evidence**

14. After **at least 30 minutes** of steady load, build the right-sizing report with PromQL (Hints). NovaCart's rules:
    - **CPU request** = p95 of usage × 1.15, minimum 10m.
    - **Memory request = memory limit** = peak working set × 1.25, minimum 32Mi.

    | App | CPU req now | p95 CPU | VPA target | New CPU req | Mem req now | Peak WS | VPA target | New mem | $/month saved |
    |---|---|---|---|---|---|---|---|---|---|
15. Compare your numbers with VPA's (`kubectl -n t41 get vpa`, then `describe`) and explain every difference:
    - VPA targets the **p90** of a decaying usage histogram, plus a **15%** safety margin. For memory, it uses the **peak in each 24-hour interval**.
    - VPA has **per-pod floors** of 25 millicores and **250 MiB**, split across the pod's containers. That's why it "recommends" about 250 MiB for an app using 20 MiB. Copy that blindly and your right-sizing project *raises* the bill.
    - For `search`: does a p95 of 2-minute rates capture a 30-second burst? Which number protects it, and what does having no CPU limit buy it?
16. Apply the new sizes in two ways (commands in Hints):
    - **In place**, on one `cart` pod, with `--subresource resize`. Change only the requests; the QoS class must stay the same. In-place resize is GA in v1.35, and beta (on by default) in v1.33–1.34. Prove that `restartCount` didn't move.
    - **Through the template**, with `kubectl set resources` on all three Deployments. This triggers a rolling restart.

    Then explain why "in place only" is wrong for a GitOps team. The next rollout, or Argo CD's next sync, brings the old numbers back. In-place resize is a tool for automation, such as VPA's `InPlaceOrRecreate` mode. Git stays the source of truth.
17. Record `namespace:cost_idle_hourly:usd{namespace="t41"} * 730` (dollars per month) before and after. Which single app was most of the waste?

**Part E — Office hours for dev (and why it saved $0)**

18. Create `t41-dev`, labelled `team=catalog`, with three Deployments: `dev-web`, `dev-api` and `dev-worker` (podinfo, 2 replicas, requests `250m`/`256Mi`).
19. Build **office hours** with two CronJobs, both with `timeZone: Asia/Kolkata`:
    - `office-hours-down` at **20:00 Mon–Fri**.
    - `office-hours-up` at **08:00 Mon–Fri**.

    How they work (everything is in the Hints):
    - Both run `registry.k8s.io/kubectl`. It's distroless: no shell, just kubectl.
    - Each one **server-side applies** a tiny manifest from a ConfigMap that only sets `spec.replicas` (0 at night, 2 by day), with the field manager `office-hours`.
    - Their ServiceAccount may only `get` and `patch` Deployments in `t41-dev`.
20. Trigger both by hand with `kubectl create job --from=cronjob/...`. Then prove and answer:
    - Replicas went 2 → 0 → 2.
    - `managedFields` shows that `office-hours` owns `spec.replicas`.
    - Suppose Argo CD also manages these Deployments, and Git says `replicas: 2`. Who wins, and how quickly? What's the standard fix?
    - The schedule is off 108 of the week's 168 hours. What does that save dev per month, on paper?
21. Now the plot twist. Scale dev down again and look at the **money**:
    - `namespace:cost_hourly:usd{namespace="t41-dev"}` dropped. But `cluster:cost_hourly:usd` didn't move, and `cluster:cost_unallocated_hourly:usd` rose by exactly what dev "saved". You moved cost from one bucket to another.
    - Money only leaves when a **node** leaves. Compute each node's requested CPU as a fraction of its allocatable (Hints). Decide which worker a Cluster Autoscaler could remove, and what would block it:
      - pods without a controller;
      - pods with a local PV pinned to that node;
      - PDBs that allow 0 disruptions;
      - `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`;
      - kube-system pods without a PDB.
    - Run `kubectl drain <worker> --ignore-daemonsets --delete-emptydir-data --dry-run=server --timeout=60s` and list exactly what stops you.
    - Name one thing drain does **not** check that the autoscaler's simulation does: whether every evicted pod can actually be scheduled somewhere else.

**Part F — The Black Friday capacity plan**

22. Write `capacity-plan.md` for catalog. Use your own `R_knee` and CPU per request, plus these business inputs:
    - Normal peak **1,500 rps**; Black Friday forecast **×5**; forecast error **+20%**.
    - **3 zones**, and the shop must survive losing one.
    - A deploy freeze on the day; p99 SLO of 150 ms.

    The plan must contain:
    - The safe per-pod rate, `R_safe` = 75% of `R_knee`, and why not 100%.
    - Pods for the load, then × 3/2 to survive losing a zone, rounded up to a multiple of 3.
    - Nodes, from the per-pod requests, node allocatable minus DaemonSets, and 85% packing efficiency. Check CPU **and** memory; the larger answer wins.
    - HPA settings for the day:
      - a pre-scaled `minReplicas` (why can't you trust a reactive HPA in the first minute?);
      - `maxReplicas`;
      - your target from step 8.
    - **A downstream check with Little's Law:** concurrent DB queries = queries/s × average query time. Compare it with pods × pool size, and with Postgres `max_connections`.
    - The cost of the day, and one sentence for the CFO.

### 💥 Break it
- **The closed-model lie (coordinated omission).**
  1. Put catalog back to V1: `kubectl -n t41 set resources deploy catalog --limits=cpu=100m`.
  2. Run `closed.js`: 10 VUs with no think time. k6 reports a calm p99 and some throughput `X`.
  3. Now run `knee.js` with `RATES` set to 1.1 × `X`. Same service, same minute, a very different story.

  Explain why a closed model can never show you the knee: when the server slows down, the load generator politely slows down with it. Real users don't.
- **Right-sizing silently doubled the HPA.**
  1. Put catalog on your chosen variant with 2 replicas, and give it the HPA from the Hints (70% CPU utilization).
  2. Run `knee.js` with `STEP=600` at a rate where the HPA settles at about 3 replicas. If you can't push enough load, lower `averageUtilization`; the lesson doesn't depend on the exact number.
  3. Mid-run, "right-size" its CPU request from 100m to 50m.

  Replicas roughly double for the same traffic. Utilization is a percentage of the request, so the cost you saved per pod comes back as extra pods. Fix it with an absolute target that doesn't move when requests do: `target: {type: AverageValue, averageValue: <the same CPU per pod>}`.
- **Sized to the average.**
  1. Set `search` memory to `requests = limits = 32Mi`, because "the dashboard said 18 MiB on average".
  2. Run `echo.js`: 10 VUs posting 4 MiB bodies to `/api/echo`, which reads each whole body into memory.
  3. Capture the `OOMKilled` and its exit code.
  4. Watch VPA's memory target for `search` jump on its next loop. After an OOM, VPA bumps memory to the larger of ×1.2 and +100 MiB.

  What's the lesson for any right-sizing tool that only sees averages?

### ✅ Prove it
- [ ] `knee-v1.txt` with the knee marked, and the in-flight number at the knee checked against Little's Law.
- [ ] CPU per request and `util_knee`, the V1/V2/V3 table, and your four-sentence explanation.
- [ ] Your HPA target with its arithmetic, and catalog's CPU-limit policy.
- [ ] All FinOps rules `ok`, plus:
  - cost per namespace and per team (including the unowned bucket);
  - idle and unallocated cost;
  - catalog's cost per million requests.
- [ ] The right-sizing table with the VPA comparison; the in-place resize with `restartCount` unchanged; idle cost before and after, in $/month.
- [ ] Office hours working (2 → 0 → 2, and `office-hours` in `managedFields`), plus the "$0 saved" explanation with your drain dry-run output.
- [ ] A `capacity-plan.md` that a reviewer could check line by line.

```bash
kubectl -n monitoring port-forward svc/prometheus-operated 9090 >/dev/null & sleep 2
q() { curl -s localhost:9090/api/v1/query --data-urlencode "query=$1" | jq -r '.data.result[] | "\(.metric | del(.__name__) | tostring) \(.value[1])"'; }
q 'sum by (container) (rate(container_cpu_cfs_throttled_periods_total{namespace="t41"}[5m])) / sum by (container) (rate(container_cpu_cfs_periods_total{namespace="t41"}[5m]))'
q 'sort_desc(round(namespace:cost_hourly:usd * 730, 0.01))'
q 'sort_desc(round(namespace:cost_idle_hourly:usd * 730, 0.01))'
q 'round(cluster:cost_unallocated_hourly:usd * 730, 0.01)'
curl -s localhost:9090/api/v1/rules | jq -r '.data.groups[] | select(.name | startswith("finops")) | .rules[] | "\(.name) \(.health)"'
kubectl -n t41 get vpa
kubectl -n t41-dev get deploy -o custom-columns=NAME:.metadata.name,REPLICAS:.spec.replicas
kubectl -n t41-dev get deploy dev-web --show-managed-fields \
  -o jsonpath='{range .metadata.managedFields[*]}{.manager}{"  "}{.operation}{"\n"}{end}'
```

### 🎤 Interview drill
1. How do you find out how much traffic one pod can take? How do you turn that into a replica count and an HPA target?
2. What is coordinated omission? How can a load test report a great p99 while users suffer?
3. A service's p99 spikes, but its CPU is only at 30% of the limit. Walk me through the cause, the proof and the fix.
4. How would you split a shared Kubernetes bill across teams? What do you do with idle and unallocated cost?
5. We scaled every dev namespace to zero at night and cut all requests by 40%. Next month the bill was the same, and we had an incident. What happened?

<details><summary><b>Answer key</b></summary>

1. **Measure one pod, then multiply, with margins.**
   - Run an **open-model** step test (a constant arrival rate per step) against one pod with production-like requests, limits, data and dependencies. The knee is the highest rate at which the SLO (p99 and errors) still holds.
   - Also measure CPU per request at a comfortable rate.
   - Plan at 70–80% of the knee (`R_safe`). The margin absorbs noisy neighbours, slower nodes and cache misses.
   - **Replicas** = ceil(peak ÷ `R_safe`), then × Z/(Z−1) to survive losing one of Z zones, then round up so they spread evenly across zones.
   - **HPA target** = utilization at the knee ÷ (1 + the traffic growth possible during your scale-up reaction time). For example, 91% ÷ 1.3 ≈ 70%.
   - Re-run the test on every major release: capacity regresses silently.
2. **Coordinated omission.**
   - A **closed-model** generator has a fixed number of users, and each one waits for its response before sending the next request. So it slows down exactly when the system slows down. Requests that *would* have arrived during a stall are never sent, so they're never measured. The histogram leaves out the worst moments, in step with the stall.
   - Real users arrive independently of your latency: that's an **open model**.
   - Fixes:
     - arrival-rate executors (k6 `constant-arrival-rate` and `ramping-arrival-rate`);
     - tools that correct for it (wrk2, HdrHistogram's corrected recording);
     - always reporting achieved vs target rate, plus dropped iterations.
3. **CFS throttling.**
   - **Cause:** the CPU limit becomes a quota per 100 ms period (`cpu.max`). A multi-threaded runtime can burn the whole quota in a few milliseconds of wall time; examples are Go with `GOMAXPROCS` = host cores, JVM GC threads and Node.js thread pools. Then **all** of its threads pause until the period ends, and any request in flight waits up to ~100 ms. Average usage stays low because it's averaged over seconds.
   - **Proof:**
     - `rate(container_cpu_cfs_throttled_periods_total) / rate(container_cpu_cfs_periods_total)` is high while usage stays below the limit, and p99 moves with it.
     - `nr_throttled` keeps growing in `cpu.stat`.
     - Note that kube-prometheus-stack drops `container_cpu_cfs_throttled_seconds_total` by default; the periods ratio survives.
   - **Fix:**
     - For latency-critical services, remove the CPU limit and keep an honest request. CPU weight still protects neighbours under contention.
     - Or make the runtime container-aware: `GOMAXPROCS` from the downward API, automaxprocs, Go 1.25+, or `-XX:ActiveProcessorCount`.
     - Or raise the limit.
     - Then alert on the throttled ratio.
4. **Allocate by reservation.**
   - Charge each container max(request, usage) × unit price, with CPU and memory priced separately from the node prices.
   - Sum by namespace, then by owner team through a namespace label that is allow-listed in kube-state-metrics. Enforce that label with policy, so "unowned" stays at zero.
   - **Idle cost** (requested but unused) belongs to the team: it's their right-sizing backlog.
   - **Unallocated cost** (node capacity nobody requested) belongs to the platform team: bin-packing, node sizes and autoscaler settings.
   - **Shared costs** (control plane, monitoring, ingress) are spread in proportion to allocated cost.
   - Start with showback, and move to chargeback once people trust the numbers.
   - Report **unit costs** (for example, cost per 1,000 orders), so growth isn't mistaken for waste.
   - Tools: OpenCost or Kubecost, and the cloud's cost export with labels.
5. **Three classic traps.**
   - **The nodes didn't go away.** The pods' cost just moved to "unallocated".
     - Scale-down was blocked by bare pods, local PVs, PDBs with 0 allowed disruptions, `safe-to-evict: "false"`, kube-system pods, node-group minimums, or pods spread thinly across every node.
     - Without consolidation (Cluster Autoscaler scale-down, Karpenter consolidation, the descheduler), you keep paying for the same nodes.
     - Commitments (reserved instances, savings plans) can also mean that fewer on-demand hours don't change the invoice.
   - **HPAs scale on utilization relative to requests.** Cutting requests by 40% makes the HPAs run about 1 ÷ 0.6 ≈ 1.67× the pods for the same load. Re-derive the targets, or use `AverageValue`.
   - **The incident.** Either memory was sized to the average, so legitimate peaks got OOMKilled; or CPU requests went so low that, under node contention, the pods were starved (CPU weight is proportional to requests) and burned the latency SLO.

   Right-size from peaks and high percentiles, keep a margin, and roll the change out like any other: gradually, while watching the SLO.
</details>

<details><summary><b>💡 Hints</b></summary>

**catalog.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: catalog, namespace: t41}
spec:
  replicas: 1
  selector: {matchLabels: {app: catalog}}
  template:
    metadata: {labels: {app: catalog}}
    spec:
      containers:
      - name: catalog
        image: ghcr.io/stefanprodan/podinfo:6.7.0
        command: ["./podinfo", "--port=9898", "--port-metrics=9797", "--level=info"]
        ports:
        - {name: http, containerPort: 9898}
        - {name: metrics, containerPort: 9797}
        readinessProbe: {httpGet: {path: /readyz, port: 9898}, periodSeconds: 5, timeoutSeconds: 3}
        resources:
          requests: {cpu: 100m, memory: 64Mi}
          limits: {cpu: 100m, memory: 128Mi}
---
apiVersion: v1
kind: Service
metadata: {name: catalog, namespace: t41, labels: {app: catalog}}
spec:
  selector: {app: catalog}
  ports:
  - {name: http, port: 9898, targetPort: http}
  - {name: metrics, port: 9797, targetPort: metrics}
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: {name: catalog, namespace: t41, labels: {release: kps}}
spec:
  selector: {matchLabels: {app: catalog}}
  endpoints: [{port: metrics, interval: 15s}]
```
- Past the knee, do errors jump together with `Readiness probe failed` events? Then you've found a second-order effect: overload → slow probes → the pod leaves the endpoints → errors (Task 14). Note it in your table. With more replicas, this is how one overloaded pod pushes its traffic onto the others.

**The `k6run` helper** (paste it into your shell):
```bash
# k6run <script.js> [KEY=VALUE ...]: runs k6 as a throwaway pod in t41 and streams its output
k6run() {
  local script=$1; shift
  local envs=(); for kv in "$@"; do envs+=(--env "$kv"); done
  kubectl -n t41 run "k6-$(date +%s)" --rm -i --quiet --restart=Never --pod-running-timeout=3m \
    --image=grafana/k6:1.8.3 "${envs[@]}" -- run -q - < "$script"
}
```

**knee.js**
```js
// knee.js: an open-model step test. One constant-arrival-rate step per rate, then a knee table.
import http from 'k6/http';

const TARGET = __ENV.TARGET || 'http://catalog:9898/api/info';
const RATES  = (__ENV.RATES || '50,100,200,300,400,600,800,1000').split(',').map(Number);
const STEP   = Number(__ENV.STEP || 40);    // seconds per step
const GAP    = 5;                           // seconds between steps
const SLO_MS = Number(__ENV.SLO_MS || 100); // p99 objective
const MAXVU  = Number(__ENV.MAXVU || 300);  // every VU costs k6 memory

const name = (r) => 'r' + String(r).padStart(5, '0');
const scenarios = {};
const thresholds = {};
RATES.forEach((r, i) => {
  const s = name(r);
  scenarios[s] = {
    executor: 'constant-arrival-rate',
    rate: r, timeUnit: '1s', duration: `${STEP}s`,
    startTime: `${i * (STEP + GAP)}s`, gracefulStop: `${GAP}s`,
    preAllocatedVUs: Math.min(Math.ceil(r * 0.05) + 5, MAXVU), // Little: λ × 50 ms, plus slack
    maxVUs: Math.min(Math.ceil(r * 0.5) + 10, MAXVU),          // enough for ~500 ms of latency
  };
  // Always-true thresholds: they only make k6 keep per-step sub-metrics for the table below.
  thresholds[`http_req_duration{scenario:${s}}`] = ['p(99)>=0'];
  thresholds[`http_req_failed{scenario:${s}}`] = ['rate>=0'];
  thresholds[`http_reqs{scenario:${s}}`] = ['count>=0'];
  thresholds[`dropped_iterations{scenario:${s}}`] = ['count>=0'];
});

export const options = {
  discardResponseBodies: true,
  summaryTrendStats: ['avg', 'p(50)', 'p(95)', 'p(99)', 'max'],
  scenarios,
  thresholds,
};

export default function () {
  http.get(TARGET, { timeout: '5s' });
}

export function handleSummary(data) {
  const v = (metric, stat) => {
    const m = data.metrics[metric];
    return m && m.values && m.values[stat] !== undefined ? m.values[stat] : 0;
  };
  const pad = (x) => String(x).padStart(9);
  const out = [
    `target=${TARGET} step=${STEP}s  OK means: p99<=${SLO_MS}ms, errors<1%, 0 dropped`,
    ['rate', 'achieved', 'p50ms', 'p95ms', 'p99ms', 'maxms', 'err%', 'dropped', 'inflight'].map(pad).join('') + '  verdict',
  ];
  for (const r of RATES) {
    const s = name(r);
    const d = `http_req_duration{scenario:${s}}`;
    const achieved = v(`http_reqs{scenario:${s}}`, 'count') / STEP;
    const p99 = v(d, 'p(99)');
    const err = v(`http_req_failed{scenario:${s}}`, 'rate') * 100;
    const dropped = v(`dropped_iterations{scenario:${s}}`, 'count');
    const inflight = achieved * v(d, 'avg') / 1000; // Little's Law: L = λ × W
    const ok = p99 <= SLO_MS && err < 1 && dropped === 0;
    out.push([r, achieved.toFixed(0), v(d, 'p(50)').toFixed(1), v(d, 'p(95)').toFixed(1), p99.toFixed(1),
      v(d, 'max').toFixed(0), err.toFixed(2), dropped, inflight.toFixed(1)].map(pad).join('') + `  ${ok ? 'OK' : 'BREACH'}`);
  }
  return { stdout: out.join('\n') + '\n' };
}
```

**closed.js** and **echo.js** (both use k6's normal end-of-test summary)
```js
// closed.js: a closed model. 10 users, each waiting for its answer before asking again.
import http from 'k6/http';
export const options = {
  discardResponseBodies: true,
  summaryTrendStats: ['avg', 'p(50)', 'p(99)', 'max'],
  scenarios: { closed: { executor: 'constant-vus', vus: Number(__ENV.VUS || 10), duration: '60s' } },
};
export default function () {
  http.get(__ENV.TARGET || 'http://catalog:9898/api/info', { timeout: '5s' });
}
```
```js
// echo.js: 10 users posting 4 MiB bodies. podinfo's /api/echo reads each whole body into memory.
import http from 'k6/http';
const BODY = 'x'.repeat(Number(__ENV.MIB || 4) * 1024 * 1024);
export const options = {
  discardResponseBodies: true,
  scenarios: { flood: { executor: 'constant-vus', vus: Number(__ENV.VUS || 10), duration: '45s' } },
};
export default function () {
  http.post(__ENV.TARGET || 'http://search:9898/api/echo', BODY, { timeout: '10s' });
}
```

**Queries for Parts A and B** (run them right after a step finishes)
```promql
# CPU used by catalog, in cores
sum(rate(container_cpu_usage_seconds_total{namespace="t41", container="catalog"}[2m]))

# share of 100 ms periods in which catalog was throttled (0–1)
sum(rate(container_cpu_cfs_throttled_periods_total{namespace="t41", container="catalog"}[2m]))
  / sum(rate(container_cpu_cfs_periods_total{namespace="t41", container="catalog"}[2m]))

# server-side p99 in seconds, from podinfo's own histogram
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{namespace="t41", job="catalog", path!~"healthz|readyz"}[2m])))
```
- The server's p99 is lower than k6's. Where does the difference go? It's the kernel accept queue, the Service NAT, and any time the process was throttled before the handler started its timer. Users feel the client-side number; that's the one your SLO uses.

**The variants**
```bash
# V2: GOMAXPROCS from the CPU limit (the downward API rounds 100m up to 1)
kubectl -n t41 patch deploy catalog --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/env","value":[{"name":"GOMAXPROCS","valueFrom":{"resourceFieldRef":{"resource":"limits.cpu","divisor":"1"}}}]}]'
kubectl -n t41 rollout status deploy/catalog && kubectl -n t41 exec deploy/catalog -- printenv GOMAXPROCS   # 1

# V3: no CPU limit, and no GOMAXPROCS
kubectl -n t41 patch deploy catalog --type=json -p='[{"op":"remove","path":"/spec/template/spec/containers/0/env"},{"op":"remove","path":"/spec/template/spec/containers/0/resources/limits/cpu"}]'
kubectl -n t41 rollout status deploy/catalog
```
- **The typical shape** (your numbers will differ):
  - V1 has the highest throttled ratio and the highest p99.
  - V2 is lower on both.
  - V3 has no throttling series at all, and the lowest p99, as long as the node has idle CPU.
  - On a machine with few cores, V1 and V2 look more alike: fewer threads means smaller bursts.
- If a container has **no** CPU limit, the downward API's `limits.cpu` returns the node's allocatable CPU. That's one more reason V3 drops the variable.

**The fleet, the steady load and the VPAs**
```bash
for spec in "reviews 1 1Gi" "search 10m 16Mi" "cart 100m 64Mi"; do
  set -- $spec
  kubectl -n t41 create deployment "$1" --image=ghcr.io/stefanprodan/podinfo:6.7.0 --replicas=2 --port=9898
  kubectl -n t41 set resources deploy "$1" --requests="cpu=$2,memory=$3"
  kubectl -n t41 expose deploy "$1" --port=9898
done
for d in reviews search cart; do
kubectl apply -f - <<EOF
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata: {name: $d, namespace: t41}
spec:
  targetRef: {apiVersion: apps/v1, kind: Deployment, name: $d}
  updatePolicy: {updateMode: "Off"}
EOF
done
```
- `kubectl create deployment` names the container `podinfo`, after the image. That's why the right-sizing queries below derive the **app** from the pod name with `label_replace`.

```js
// steady.js: 40 minutes of "normal" traffic. search gets a burst to 200 rps every 5 minutes.
import http from 'k6/http';

const MIN = Number(__ENV.MINUTES || 40);
const steady = (svc, rate) => ({
  executor: 'constant-arrival-rate', rate, timeUnit: '1s', duration: `${MIN}m`,
  preAllocatedVUs: 10, maxVUs: 60, exec: 'hit', env: { SVC: svc },
});
const bursts = [];
for (let i = 0; i < MIN / 5; i++) {
  bursts.push({ target: 30, duration: '4m' }, { target: 200, duration: '30s' }, { target: 30, duration: '30s' });
}

export const options = {
  discardResponseBodies: true,
  scenarios: {
    catalog: steady('catalog', 50),
    reviews: steady('reviews', 20),
    cart: steady('cart', 30),
    search: { executor: 'ramping-arrival-rate', startRate: 30, timeUnit: '1s', stages: bursts,
              preAllocatedVUs: 20, maxVUs: 150, exec: 'hit', env: { SVC: 'search' } },
  },
};

export function hit() {
  http.get(`http://${__ENV.SVC}:9898/api/info`, { timeout: '5s' });
}
```
```bash
kubectl -n t41 create configmap k6-steady --from-file=steady.js
kubectl apply -f - <<'EOF'
apiVersion: batch/v1
kind: Job
metadata: {name: steady, namespace: t41}
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: k6
        image: grafana/k6:1.8.3
        args: ["run", "-q", "/scripts/steady.js"]
        resources: {requests: {cpu: 250m, memory: 256Mi}}
        volumeMounts: [{name: scripts, mountPath: /scripts}]
      volumes:
      - {name: scripts, configMap: {name: k6-steady}}
EOF
```

**finops.yaml**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata: {name: finops, namespace: t41, labels: {release: kps}}
spec:
  groups:
  - name: finops.prices                # fictional NovaCart rates: finance edits only this group
    rules:
    - {record: "novacart:price_cpu_core_hour:usd", expr: "vector(0.032)"}
    - {record: "novacart:price_memory_gib_hour:usd", expr: "vector(0.0043)"}
  - name: finops.namespace
    interval: 1m
    rules:
    # requests of Pending/Running pods, from kube-prometheus-stack's built-in k8s.rules
    - record: namespace:cpu_requests:cores
      expr: sum by (namespace) (namespace_cpu:kube_pod_container_resource_requests:sum)
    - record: namespace:memory_requests:gib
      expr: sum by (namespace) (namespace_memory:kube_pod_container_resource_requests:sum) / 2^30
    - record: namespace:cpu_usage:cores
      expr: sum by (namespace) (node_namespace_pod_container:container_cpu_usage_seconds_total:sum_rate5m)
    - record: namespace:memory_usage:gib
      expr: sum by (namespace) (container_memory_working_set_bytes{job="kubelet", metrics_path="/metrics/cadvisor", container!="", image!=""}) / 2^30
    # allocated = max(requested, used); the trailing "or"s keep namespaces that only have one side
    - record: namespace:cpu_allocated:cores
      expr: (namespace:cpu_requests:cores >= namespace:cpu_usage:cores) or namespace:cpu_usage:cores or namespace:cpu_requests:cores
    - record: namespace:memory_allocated:gib
      expr: (namespace:memory_requests:gib >= namespace:memory_usage:gib) or namespace:memory_usage:gib or namespace:memory_requests:gib
    - record: namespace:cost_hourly:usd
      expr: |
        namespace:cpu_allocated:cores * on() group_left() novacart:price_cpu_core_hour:usd
          + namespace:memory_allocated:gib * on() group_left() novacart:price_memory_gib_hour:usd
    - record: namespace:cost_idle_hourly:usd
      expr: |
        clamp_min(namespace:cpu_requests:cores - namespace:cpu_usage:cores, 0) * on() group_left() novacart:price_cpu_core_hour:usd
          + clamp_min(namespace:memory_requests:gib - namespace:memory_usage:gib, 0) * on() group_left() novacart:price_memory_gib_hour:usd
  - name: finops.cluster
    interval: 1m
    rules:
    - record: cluster:cost_hourly:usd
      expr: |
        sum(kube_node_status_allocatable{resource="cpu"}) * on() group_left() novacart:price_cpu_core_hour:usd
          + sum(kube_node_status_allocatable{resource="memory"}) / 2^30 * on() group_left() novacart:price_memory_gib_hour:usd
    - record: cluster:cost_unallocated_hourly:usd
      expr: cluster:cost_hourly:usd - sum(namespace:cost_hourly:usd)
```
- If your kube-prometheus-stack version lacks the `namespace_*:kube_pod_container_resource_requests:sum` rules, build them yourself: take `kube_pod_container_resource_requests` and multiply it, `on (namespace, pod)`, by `kube_pod_status_phase{phase=~"Pending|Running"} == 1`.
- On kind, every node "costs" your whole laptop (the capacity lie from Task 15). So the unallocated bucket will be huge. The *method* is what matters here.

**Showback by team**
```yaml
# kps-values.yaml: add this block
kube-state-metrics:
  metricLabelsAllowlist:
  - namespaces=[team]
```
```bash
# re-run the Task 36 command, pinned to the chart version you already run
KPS_VER=$(helm list -n monitoring -o json | jq -r '.[] | select(.name=="kps") | .chart | sub("^kube-prometheus-stack-"; "")')
helm upgrade --install kps prometheus-community/kube-prometheus-stack -n monitoring --version "$KPS_VER" -f kps-values.yaml
kubectl -n monitoring get deploy kps-kube-state-metrics -o yaml | grep -o 'metric-labels-allowlist=[^ "]*'
kubectl label ns t41 team=catalog --overwrite
kubectl label ns monitoring kube-system team=platform --overwrite
```
```promql
# $ per team per month; the {} row is the unowned bucket
sort_desc(sum by (label_team) (namespace:cost_hourly:usd * on (namespace) group_left (label_team) kube_namespace_labels) * 730)

# catalog: $ per million requests
(
    sum(kube_pod_container_resource_requests{namespace="t41", pod=~"catalog-.*", resource="cpu"}) * on() group_left() novacart:price_cpu_core_hour:usd
  + sum(kube_pod_container_resource_requests{namespace="t41", pod=~"catalog-.*", resource="memory"}) / 2^30 * on() group_left() novacart:price_memory_gib_hour:usd
)
/ on() (sum(rate(http_requests_total{namespace="t41", job="catalog"}[10m])) * 3600 / 1e6)
```

**The right-sizing report** (run it before you change anything)
```promql
# p95 CPU per app over the last 30 minutes, in millicores
max by (app) (label_replace(
  quantile_over_time(0.95,
    sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="t41", pod=~"(reviews|search|cart)-.*", container!=""}[2m]))[30m:30s]),
  "app", "$1", "pod", "(.+)-[^-]+-[^-]+")) * 1000

# peak working set per app over the last 30 minutes, in MiB
max by (app) (label_replace(
  max_over_time(container_memory_working_set_bytes{namespace="t41", pod=~"(reviews|search|cart)-.*", container!=""}[30m]),
  "app", "$1", "pod", "(.+)-[^-]+-[^-]+")) / 2^20

# what each app requests today
max by (app, resource) (label_replace(
  kube_pod_container_resource_requests{namespace="t41", pod=~"(reviews|search|cart)-.*"},
  "app", "$1", "pod", "(.+)-[^-]+-[^-]+"))
```
```bash
# In place, on one cart pod: change only the requests, so the QoS class stays the same
POD=$(kubectl -n t41 get pod -l app=cart -o jsonpath='{.items[0].metadata.name}')
kubectl -n t41 patch pod "$POD" --subresource resize --patch \
  '{"spec":{"containers":[{"name":"podinfo","resources":{"requests":{"cpu":"<new-cpu>","memory":"<new-mem>"}}}]}}'
kubectl -n t41 get pod "$POD" -o jsonpath='{.status.containerStatuses[0].restartCount}{"  "}{.status.containerStatuses[0].resources}{"\n"}'

# Through the template, for real (in a GitOps shop this is a pull request)
kubectl -n t41 set resources deploy cart --requests=cpu=<new-cpu>,memory=<new-mem> --limits=memory=<new-mem>
```

**Office hours**
```yaml
# office-hours.yaml: apply with  sed "s/KUBECTL_TAG/$KUBECTL_TAG/" office-hours.yaml | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata: {name: office-hours, namespace: t41-dev}
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: office-hours, namespace: t41-dev}
rules:
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: office-hours, namespace: t41-dev}
roleRef: {apiGroup: rbac.authorization.k8s.io, kind: Role, name: office-hours}
subjects: [{kind: ServiceAccount, name: office-hours, namespace: t41-dev}]
---
apiVersion: batch/v1
kind: CronJob
metadata: {name: office-hours-down, namespace: t41-dev}
spec:
  schedule: "0 20 * * 1-5"
  timeZone: Asia/Kolkata
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          serviceAccountName: office-hours
          restartPolicy: Never
          containers:
          - name: kubectl
            image: registry.k8s.io/kubectl:KUBECTL_TAG
            args: ["apply", "--server-side", "--field-manager=office-hours", "--force-conflicts", "-f", "/cfg/night.yaml"]
            volumeMounts: [{name: cfg, mountPath: /cfg}]
          volumes: [{name: cfg, configMap: {name: office-hours}}]
---
apiVersion: batch/v1
kind: CronJob
metadata: {name: office-hours-up, namespace: t41-dev}
spec:
  schedule: "0 8 * * 1-5"
  timeZone: Asia/Kolkata
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          serviceAccountName: office-hours
          restartPolicy: Never
          containers:
          - name: kubectl
            image: registry.k8s.io/kubectl:KUBECTL_TAG
            args: ["apply", "--server-side", "--field-manager=office-hours", "--force-conflicts", "-f", "/cfg/day.yaml"]
            volumeMounts: [{name: cfg, mountPath: /cfg}]
          volumes: [{name: cfg, configMap: {name: office-hours}}]
```
```bash
kubectl create ns t41-dev && kubectl label ns t41-dev team=catalog
for d in dev-web dev-api dev-worker; do
  kubectl -n t41-dev create deployment "$d" --image=ghcr.io/stefanprodan/podinfo:6.7.0 --replicas=2
  kubectl -n t41-dev set resources deploy "$d" --requests=cpu=250m,memory=256Mi
done
for mode in day night; do
  n=2; [ "$mode" = night ] && n=0
  for d in dev-web dev-api dev-worker; do
    printf 'apiVersion: apps/v1\nkind: Deployment\nmetadata: {name: %s, namespace: t41-dev}\nspec: {replicas: %s}\n---\n' "$d" "$n"
  done > "$mode.yaml"
done
kubectl -n t41-dev create configmap office-hours --from-file=day.yaml --from-file=night.yaml
KUBECTL_TAG=$(kubectl version -o json | jq -r .serverVersion.gitVersion)   # the kubectl image has a tag for every release
sed "s/KUBECTL_TAG/$KUBECTL_TAG/" office-hours.yaml | kubectl apply -f -
kubectl -n t41-dev create job night-now --from=cronjob/office-hours-down
kubectl -n t41-dev wait --for=condition=complete job/night-now --timeout=2m && kubectl -n t41-dev logs job/night-now
```
- The first apply that *changes* `spec.replicas` needs `--force-conflicts`. The field was owned by `kubectl-create`, and server-side apply refuses to silently take a field another manager set to a different value. After that, `office-hours` owns it.
- **Argo CD:** with self-heal on, it puts `replicas: 2` back within minutes, and it shows the app OutOfSync until it does. This is the same fix as for an HPA: remove `replicas` from Git, or set `ignoreDifferences` on `/spec/replicas` with the `RespectIgnoreDifferences=true` sync option. Production alternatives: a KEDA `cron` scaler (Task 13 Stretch), kube-green, or kube-downscaler.
- **The arithmetic:** off from 20:00 to 08:00 on four weeknights (48 h), plus Friday 20:00 to Monday 08:00 (60 h), is 108 of 168 hours, or 64%.

**Requested CPU per node, as a fraction of allocatable**
```promql
sort(
  sum by (node) (
    kube_pod_container_resource_requests{resource="cpu"}
    * on (namespace, pod) group_left() max by (namespace, pod) (kube_pod_status_phase{phase=~"Pending|Running"} == 1)
  )
  / on (node) kube_node_status_allocatable{resource="cpu"}
)
```
- On kind, every ratio looks tiny because each node claims the whole laptop. So the **blockers** decide, not the ratios. The Cluster Autoscaler's default scale-down threshold is 50% requested utilization for about 10 minutes, and only when every pod can move.
- `kubectl drain --dry-run=server` sends real eviction requests in dry-run mode, so PDB refusals show up. Bare pods fail with "cannot delete Pods that declare no controller".
- A PDB that allows 0 disruptions makes drain retry every 5 seconds, **forever** by default, even in dry-run. That's why the command has `--timeout=60s`.

**The HPA for the break**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: {name: catalog, namespace: t41}
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: catalog}
  minReplicas: 2
  maxReplicas: 12
  metrics:
  - type: Resource
    resource:
      name: cpu
      target: {type: Utilization, averageUtilization: 70}
      # the fix: target: {type: AverageValue, averageValue: 70m}   (70% of the old 100m request)
```

**A worked capacity example** (fictional numbers, to check your *method*, not your answer)

| Step | Working | Result |
|---|---|---|
| Measured | `R_knee` = 260 rps per pod at a 1 vCPU request; CPU per request 3.5 ms → 0.91 vCPU at the knee | `util_knee` = 91% |
| Safe rate | 0.75 × 260 | `R_safe` = 195 rps |
| Peak | 1,500 × 5 × 1.2 | 9,000 rps |
| Pods for load | ceil(9,000 ÷ 195) = ceil(46.2) | 47 |
| Survive a zone | 47 × 3/2 = 70.5 → 71 → next multiple of 3 | **72 pods** (24 per zone) |
| Requests | 72 × (1 vCPU, 1.5 GiB) | 72 vCPU, 108 GiB |
| Node capacity | 16 vCPU / 64 GiB node; allocatable ≈ 15.4 vCPU / 58 GiB; DaemonSets 0.6 vCPU / 1 GiB; × 0.85 packing | 12.6 vCPU, 48.5 GiB usable |
| Nodes | CPU: ceil(72 ÷ 12.6) = 6; memory: ceil(108 ÷ 48.5) = 3 → CPU wins | **6 nodes** (2 per zone; 24 ≤ 2 × 12.6 ✓) |
| HPA | target 91% ÷ 1.3 ≈ 70%; `minReplicas` 72 from 06:00 (pre-scaled), `maxReplicas` 108 | — |
| Database | 9,000 rps × 2 queries × 4 ms = **72** concurrent queries. A pool of 10 per pod × 72 pods = 720 connections ≫ Postgres's default `max_connections` of 100 | PgBouncer in transaction mode, plus 2–4 connections per pod |
| Cost | Node = 16 × $0.032 + 64 × $0.0043 = $0.787/h. Black Friday: 6 × 24 h = $113. Normal day: 3 nodes (one per zone) = $57 | **≈ $57 extra for the day** |

The CFO sentence: *"Black Friday capacity costs about $57 extra for the day. A single minute of checkout downtime at peak costs more."*

</details>

### 🚀 Stretch
- **OpenCost next to your rules:** install it against kps's Prometheus and compare its namespace allocation with `namespace:cost_hourly:usd`. Find one difference and explain it. Think about storage, load balancers, network, and node prices from a real price list.
- **A capacity gate in CI:** on every release, run `knee.js` at `R_safe` with real thresholds (`p(99)<150` and `rate<0.01`). Fail the pipeline when capacity regresses by more than 10%. Performance becomes a test instead of a hope.
- **VPA in place:** on Kubernetes v1.35+, switch one VPA to `InPlaceOrRecreate`, with `minAllowed`/`maxAllowed` and `controlledValues: RequestsOnly`. Watch the requests change while `restartCount` stays put. Check the feature-gate status in your VPA version's docs first.
- **Real consolidation:** on a cloud cluster, compare the Cluster Autoscaler's scale-down with Karpenter's consolidation (`WhenEmptyOrUnderutilized`). Add spot nodes behind PDBs and topology spread, and measure node-hours saved per week.
- **The Universal Scalability Law:** put a shared dependency in the request path, then measure max throughput at 1, 2, 4 and 8 replicas. Fit the USL and find where adding pods stops helping.
- **A cost anomaly alert:** page the owning team when `namespace:cost_hourly:usd` has been 30% above `namespace:cost_hourly:usd offset 1w` for 6 hours *and* unit cost rose too. Growth is fine; waste isn't.

<!-- APPEND-NEXT -->
