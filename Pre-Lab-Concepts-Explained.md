# Pre-Lab Concepts Explained (Beginner Friendly)

> Companion guide to [Kube-Production-Lab.md → Section 3: Pre-Lab Setup](./Kube-Production-Lab.md#3-pre-lab-setup-not-timed).
> Read this **before** (or while) you run the setup commands. Each topic answers: **What is it? Why do we need it? What does the setup command do? How do I check it works?**

---

## Table of Contents

0. [First: What is Helm and `helm repo add`?](#0-first-what-is-helm-and-helm-repo-add)
1. [Kyverno: the security guard at the door](#1-kyverno-the-security-guard-at-the-door)
2. [Jetstack (cert-manager): the automatic certificate office](#2-jetstack-cert-manager-the-automatic-certificate-office)
3. [Sealed Secrets: a locked box for passwords in Git](#3-sealed-secrets-a-locked-box-for-passwords-in-git)
4. [KEDA (kedacore): autoscaling based on events](#4-keda-kedacore-autoscaling-based-on-events)
5. [loadgen: fake users that never sleep](#5-loadgen-fake-users-that-never-sleep)
6. [Readiness gate: the pre-flight checklist](#6-readiness-gate-the-pre-flight-checklist)
7. [`etcd_ctl endpoint health`: is the cluster's brain alive?](#7-etcd_ctl-endpoint-health-is-the-clusters-brain-alive)
8. [Big picture: how everything fits together](#8-big-picture-how-everything-fits-together)
9. [Quick revision cheat sheet](#9-quick-revision-cheat-sheet)

---

## 0. First: What is Helm and `helm repo add`?

You will see these lines in Step 3.7:

```bash
helm repo add jetstack        https://charts.jetstack.io
helm repo add kyverno         https://kyverno.github.io/kyverno/
helm repo add sealed-secrets  https://bitnami-labs.github.io/sealed-secrets
helm repo add kedacore        https://kedacore.github.io/charts
helm repo update
```

### In simple words
- **Helm** = the "app store" / package manager for Kubernetes (like `apt` on Ubuntu or the Play Store on a phone).
- A **chart** = one installable package (a bundle of many YAML files with settings).
- A **repo** = a website that hosts charts.
- `helm repo add <nickname> <url>` = "remember this store under this nickname". It **installs nothing** yet.
- `helm repo update` = "download the latest list of packages from all stores".
- `helm upgrade --install <release-name> <repo-nickname>/<chart> -n <namespace>` = actually **install** (or upgrade if already installed).

| Repo nickname | Who publishes it | What chart we install from it |
|---|---|---|
| `jetstack` | Jetstack (the company that created cert-manager) | `jetstack/cert-manager` |
| `kyverno` | Kyverno project | `kyverno/kyverno` |
| `sealed-secrets` | Bitnami Labs | `sealed-secrets/sealed-secrets` |
| `kedacore` | KEDA project (the GitHub org is called *kedacore*) | `kedacore/keda` |

> 💡 **Key point that confuses beginners:** `jetstack` and `kedacore` are just **repo names (publishers)**, not the tools themselves. The tools are **cert-manager** and **KEDA**.

### Check it
```bash
helm repo list          # shows all repo nicknames you added
helm list -A            # shows everything actually installed (all namespaces)
```

---

## 1. Kyverno: the security guard at the door

### What is it?
**Kyverno** is a **policy engine** for Kubernetes. It checks every object (Pod, Deployment, Service, ...) **before** it is saved in the cluster, and can **allow**, **reject**, or **change** it according to rules you write in YAML.

### Real-life analogy
A security guard at an office entrance with a rule book:
- "No entry without an ID badge" → *reject pods without resource limits*.
- "Everyone gets a visitor sticker" → *automatically add a label to every pod*.

### Why do we need it?
Kubernetes by itself lets anyone with permission create almost anything, e.g. a container using the `:latest` image tag or running as root. Kyverno enforces **company rules** automatically, so mistakes are stopped at the door instead of found later in production.

### How it works

```mermaid
flowchart LR
  you[kubectl apply pod.yaml] --> api[API server]
  api --> kyv{Kyverno checks the rules}
  kyv -- passes --> etcd[(Saved in etcd → pod runs)]
  kyv -- breaks a rule --> deny[Rejected: 'denied the request']
```

This "check before saving" step is called **admission control**, and Kyverno is an **admission webhook** (the API server calls Kyverno and waits for its answer).

### Key words
| Word | Meaning |
|---|---|
| **ClusterPolicy** | A Kyverno rule set that applies to the whole cluster |
| **Policy** | Same, but only for one namespace |
| **validate** rule | Check an object → allow or deny |
| **mutate** rule | Change an object automatically (e.g. add a label) |
| **generate** rule | Create extra objects automatically (e.g. a NetworkPolicy for every new namespace) |
| **Audit** mode | Only *report* violations (safe to try first) |
| **Enforce** mode | Actually *block* violations |
| **PolicyException** | A documented "this one is allowed to break the rule" |

### Tiny example (you will do a similar one in Task 3, Step 3.4)
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: { name: disallow-latest-tag }
spec:
  rules:
    - name: no-latest
      match: { any: [ { resources: { kinds: [Pod] } } ] }
      validate:
        failureAction: Audit           # start with Audit, switch to Enforce later
        message: "Do not use the ':latest' image tag."
        pattern:
          spec:
            containers:
              - image: "!*:latest"
```

### Setup command explained
```bash
helm upgrade --install kyverno kyverno/kyverno -n kyverno --create-namespace
```
"Install the `kyverno` chart from the `kyverno` repo, call the release `kyverno`, put it in the `kyverno` namespace and create that namespace if it is missing."

### Check it works
```bash
kubectl -n kyverno get pods                  # all Running
kubectl get crd | grep kyverno               # Kyverno added new object types (clusterpolicies, ...)
```

---

## 2. Jetstack (cert-manager): the automatic certificate office

### What is it?
`jetstack` is the Helm repo. The tool we install from it is **cert-manager**, which **creates and renews TLS (HTTPS) certificates automatically** inside Kubernetes.

### Real-life analogy
A passport office that **issues** your passport and **renews it before it expires**, without you having to remember.

### Why do we need it?
- The shop must be served over **HTTPS** (`https://shop.local:30443`).
- HTTPS needs a **certificate**. Certificates **expire**. Expired certificates = website down.
- cert-manager watches every certificate and renews it in time.

### How it works

```mermaid
flowchart LR
  ing[Ingress or Certificate object asks for a cert] --> cm[cert-manager]
  cm --> iss[Issuer: who signs? e.g. our lab CA or Let's Encrypt]
  iss --> sec[(Secret with tls.crt + tls.key)]
  sec --> nginx[ingress-nginx uses it for HTTPS]
```

### Key words
| Word | Meaning |
|---|---|
| **Certificate** | "Please give me a certificate for `shop.local`" |
| **Issuer / ClusterIssuer** | The authority that signs certificates (namespace-wide / cluster-wide) |
| **CA (Certificate Authority)** | The "trusted signer". Browsers/curl trust a certificate if they trust its CA |
| **Self-signed** | A certificate that signs itself (used only to bootstrap our own CA) |

### What the lab does (Step 3.9)
1. Installs cert-manager:
   ```bash
   helm upgrade --install cert-manager jetstack/cert-manager -n cert-manager --create-namespace --set crds.enabled=true
   ```
   `crds.enabled=true` = also install cert-manager's new object types (Certificate, Issuer, ...).
2. Creates a **private lab CA** in 3 steps (because Let's Encrypt cannot reach `shop.local`):
   - `selfsigned-bootstrap` → an issuer that can sign itself.
   - `shop-root-ca` → our root CA certificate, created by step 1.
   - `shop-ca-issuer` → the issuer apps use; it signs with our root CA.
3. Saves the CA's public part to `$LAB/ca.crt`, so `curl --cacert` trusts the shop.

### Check it works
```bash
kubectl -n cert-manager get pods        # 3 pods Running (controller, cainjector, webhook)
kubectl get clusterissuer               # READY True for both issuers
```

---

## 3. Sealed Secrets: a locked box for passwords in Git

### What is it?
**Sealed Secrets** (by Bitnami) lets you **encrypt** a Kubernetes Secret so it is **safe to commit to Git**. Only the controller running in *your* cluster can decrypt it.

### The problem it solves
A normal Kubernetes **Secret is NOT encrypted**, it is only **base64-encoded** (anyone can decode it):
```bash
echo 'Y2hhbmdlLW1lLWxhYi1vbmx5' | base64 -d     # → change-me-lab-only
```
So you **must never** put a normal Secret YAML in Git. But the lab rule is "everything comes from Git". Sealed Secrets fixes that conflict.

### Real-life analogy
A **padlock box with a public slot**:
- Anyone can drop a letter in through the slot (encrypt with the **public key**).
- Only the owner with the **private key** (the controller in the cluster) can open the box.

### How it works

```mermaid
flowchart LR
  s[Normal Secret YAML on your laptop] -->|kubeseal + public key| ss[SealedSecret YAML: encrypted]
  ss -->|safe| git[(Git repo)]
  git -->|kubectl apply| ctrl[sealed-secrets controller in cluster: has private key]
  ctrl --> real[Real Secret created in the cluster]
```

### Two pieces you install
| Piece | Where | Installed by |
|---|---|---|
| **Controller** (holds the private key, decrypts) | In the cluster (`kube-system`) | `helm upgrade --install sealed-secrets sealed-secrets/sealed-secrets -n kube-system` |
| **`kubeseal` CLI** (encrypts on your machine) | On the master | Step 3.5 download commands |

### What you will do in Task 3 (Step 3.5)
```bash
# 1) Get the cluster's PUBLIC key
kubeseal --fetch-cert --controller-name=sealed-secrets --controller-namespace=kube-system > platform/sealed-secrets.pem
# 2) Create a normal secret locally (dry-run, never sent to the cluster) and seal it
kubectl create secret generic db-credentials -n shop --from-literal=password=... --dry-run=client -o yaml \
  | kubeseal --cert platform/sealed-secrets.pem -o yaml > shop/base/db-credentials-sealed.yaml
```

> ⚠️ **Back up the controller's private key.** If the cluster is lost and you don't have that key, no one can decrypt the SealedSecrets in Git ever again.

### Check it works
```bash
kubectl -n kube-system get pods | grep sealed-secrets     # Running
kubeseal --version                                        # CLI installed
```

---

## 4. KEDA (kedacore): autoscaling based on events

### What is it?
`kedacore` is the Helm repo; the tool is **KEDA = Kubernetes Event-Driven Autoscaling**. It scales your pods up and down based on **events/outside signals**, not just CPU.

### HPA vs KEDA
| | **HPA** (built into Kubernetes) | **KEDA** |
|---|---|---|
| Scales on | CPU / memory (mainly) | Queue length, Prometheus query, Kafka lag, cron schedule, HTTP rate, 60+ sources |
| Scale to **zero** pods? | ❌ No (minimum 1) | ✅ Yes |
| Example | "CPU > 70% → add pods" | "100 orders waiting in the queue → add pods; queue empty → 0 pods" |

> 💡 KEDA does **not replace** HPA. It **creates and feeds an HPA** for you, using the external numbers.

### Real-life analogy
A supermarket manager:
- **HPA**: "Cashiers look tired (CPU high) → open more counters."
- **KEDA**: "The queue has 30 people (event) → open more counters. Store empty at night → close all counters (scale to zero)."

### How it works
```mermaid
flowchart LR
  src[Event source: Prometheus / queue / cron] --> keda[KEDA operator]
  keda --> hpa[HPA created by KEDA]
  hpa --> dep[Deployment: replicas up / down]
```

### Key word
- **ScaledObject** = the KEDA YAML that says "scale *this* Deployment based on *that* signal, between *min* and *max* replicas" (you meet it in Task 2, Step 2.4, as an optional extra).

### Setup command explained
```bash
helm upgrade --install keda kedacore/keda -n keda --create-namespace
```
It is marked **⭐ optional**: you only need it for the bonus part of Task 2.

### Check it works
```bash
kubectl -n keda get pods            # keda-operator, keda-operator-metrics-apiserver, admission webhooks Running
kubectl get crd | grep keda         # scaledobjects.keda.sh, ...
```

---

## 5. loadgen: fake users that never sleep

### What is it?
**loadgen** (load generator) is **not a downloaded product**. It is a tiny pod the lab creates itself (Step 3.10), using the `curlimages/curl` image. It sends an HTTPS request to the shop **every ~0.2 seconds** and **logs the HTTP status code**.

### Why do we need it?
During the lab you will drain nodes, roll out bad releases, break things... The question is always: **"Did real users notice?"** loadgen *acts as your users*, so you can measure that.

### What it does, line by line
```sh
while true; do                                   # forever
  for p in $TARGET_PATHS; do                     # for "/" and "/api/"
    code=$(curl ... "https://shop.local$p")      # call the shop through the ingress
    echo "$(date +%H:%M:%S) $p $code"            # log: time  path  status
  done
  sleep "$SLEEP_SECONDS"                         # wait 0.2 s
done
```
Example log lines:
```
10:02:11 / 200
10:02:11 /api/ 200
10:02:12 /api/ 503      ← a user saw an error!
```

### HTTP status codes you'll see
| Code | Meaning | In this lab |
|---|---|---|
| `200` | OK | Good ✅ |
| `404` | Not Found | **Expected during pre-lab** (shop not deployed yet) |
| `5xx` (500, 502, 503, 504) | Server error | Users are hurting ❌ |
| `000` | No answer at all (timeout/connection failed) | Users are hurting ❌ |

### The `errs` helper turns logs into a number
```bash
errs 60s
# requests=600 errors=0 error_ratio=0.0000     ← target during every task
```
It counts how many lines in the last 60 s had a `5xx` or `000` code.

### Check it works
```bash
kubectl -n loadgen get pods
kubectl logs -n loadgen deploy/loadgen --tail=3     # lines ending in 404 right now = correct
```

---

## 6. Readiness gate: the pre-flight checklist

### What is it?
In this lab, the **readiness gate (Step 3.11)** is simply a **checklist of 7 commands**. All must pass **before you start the timer** for the tasks.

> ⚠️ Don't confuse it with Kubernetes' *Pod readiness gates* (`spec.readinessGates`) — a different, advanced feature. Here it just means "**is the lab ready?**".

### Real-life analogy
A pilot's **pre-flight checklist**: fuel ✔, engines ✔, flaps ✔. You don't take off if any item fails, because a problem found mid-air is much harder to fix.

### The 7 checks explained
| # | Command | What it proves | Pass when |
|---|---|---|---|
| 1 | `kubectl get nodes` | All 3 machines are part of the cluster and healthy | 3 × `Ready` |
| 2 | `kubectl get pods -A --no-headers \| grep -vE 'Running\|Completed' \|\| echo "ALL PODS HEALTHY"` | No pod is crashing/pending anywhere. `grep -v` hides good pods; if nothing is left, `grep` "fails" and `echo` prints the message | `ALL PODS HEALTHY` |
| 3 | `kubectl top nodes` | metrics-server works (needed for HPA autoscaling) | CPU/memory numbers appear |
| 4 | `kubectl get crd \| grep -cE 'rollouts\|clusterpolicies\|sealedsecrets\|certificates\|prometheusrules'` | Argo Rollouts, **Kyverno**, **Sealed Secrets**, **cert-manager**, Prometheus all installed their object types (CRDs) | a count **≥ 5** |
| 5 | `kubectl get storageclass` | Pods can get disks (PVCs) automatically | `local-path (default)` |
| 6 | `curl -sk -o /dev/null -w '%{http_code}\n' https://$NODE_IP:30443` | The front door (ingress-nginx on NodePort 30443) answers | `404` (no shop yet = correct) |
| 7 | `etcd_ctl endpoint health` | The cluster database (etcd) is healthy | `is healthy` (see next section) |

> 💡 **CRD = Custom Resource Definition**: a way for add-ons to teach Kubernetes new object types (e.g. `ClusterPolicy`, `SealedSecret`, `Certificate`). Check 4 counts them to prove the add-ons are installed.

### If a check fails
| Failing check | Usual cause / fix |
|---|---|
| 1 | Node `NotReady` → check `kubelet` on that node: `sudo systemctl status kubelet` |
| 2 | `kubectl get pods -A \| grep -vE 'Running\|Completed'` to see which one, then `kubectl describe pod ...` (often images still downloading → wait) |
| 3 | "metrics not available yet" → wait 1 minute |
| 4 | A Helm install failed → `helm list -A` and re-run that install |
| 5 | Re-run Step 3.6 |
| 6 | `000` → ingress pods not running or wrong `$NODE_IP` (`source ~/k8s-lab/lab-env.sh`) |
| 7 | See next section |

---

## 7. `etcd_ctl endpoint health`: is the cluster's brain alive?

### First, what is etcd?
**etcd** is the **database of Kubernetes**. Every object you create (pods, deployments, secrets, ...) is stored there as a key/value entry. If etcd is down, the API server cannot read or save anything: **the cluster is frozen**.

Analogy: etcd is the **brain / memory** of the cluster. The API server is the **mouth** everyone talks to; only the API server talks to etcd.

### What are `etcdctl`, `etcdutl` and `etcd_ctl`?
| Name | What it is |
|---|---|
| `etcdctl` | Official CLI to **talk to a running etcd** (health, get keys, snapshot save) |
| `etcdutl` | Official CLI to work on **etcd files offline** (snapshot status, restore) |
| `etcd_ctl` | **A shortcut (shell function) made by the lab** in `lab-env.sh` (Step 3.4). It is NOT an official tool. |

### Why a shortcut?
etcd only accepts **TLS (encrypted, certificate-authenticated)** connections. Without the shortcut you'd have to type this every time:
```bash
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
```
- `--endpoints` → where etcd listens (on the master)
- `--cacert` → trust etcd's certificate authority
- `--cert` → our client certificate (who we are)
- `--key` → our private key (the proof)
The function bundles all of that, so you just type:
```bash
etcd_ctl endpoint health
```
(`"$@"` at the end of the function means "plus whatever words you type after `etcd_ctl`".)

| Part | Meaning |
|---|---|
| `sudo` | Certificates in `/etc/kubernetes/pki` are readable only by root |
| `ETCDCTL_API=3` | Use the v3 API (the one Kubernetes uses) |
| `--endpoints` | etcd's address. `127.0.0.1` → **run it on the master** |
| `endpoint health` | "Are you alive and able to save data?" |

### Expected output
```
https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 9.8ms
```
- **healthy** = etcd is up.
- **successfully committed proposal** = it could actually **write** a test entry (not just "process running").
- **took = ...ms** = how fast. A few ms is great; hundreds of ms = slow disk, a warning sign.

### Common errors
| Error | Cause | Fix |
|---|---|---|
| `etcd_ctl: command not found` | `lab-env.sh` not loaded in this terminal | `source ~/k8s-lab/lab-env.sh` |
| `etcdctl: command not found` | Tool not installed | Re-run the etcd part of Step 3.5 |
| `open /etc/kubernetes/pki/etcd/...: no such file` | You are on a **worker**, not the master | SSH to the master |
| `context deadline exceeded` | etcd down, or wrong certificates | `kubectl -n kube-system get pods \| grep etcd`; on master `sudo crictl ps \| grep etcd` |

### Other `etcd_ctl` commands used later in the lab
```bash
etcd_ctl endpoint status -w table                  # version, DB size, leader
etcd_ctl member list -w table                      # members of the etcd cluster
etcd_ctl get /registry/secrets/shop/db-credentials --print-value-only   # Task 3: shows Secrets are plaintext in etcd!
etcd_ctl snapshot save /var/backups/etcd/lab-snap.db                    # Task 5: back up the whole cluster
```

> ⚠️ An etcd snapshot contains **every Secret** of the cluster. Treat backup files like passwords.

---

## 8. Big picture: how everything fits together

```mermaid
flowchart TB
  lg[loadgen: fake users] -->|HTTPS every 0.2s| ing[ingress-nginx :30443]
  cm[cert-manager from jetstack] -->|TLS certificate| ing
  ing --> shop[Shop pods: frontend / backend / checkout]
  keda[KEDA from kedacore] -->|scale up/down| shop
  you[You: kubectl apply] --> api[API server]
  api -->|check rules| kyv[Kyverno]
  api --> etcd[(etcd: cluster database)]
  git[(Git: SealedSecret YAML)] --> ss[sealed-secrets controller] -->|creates real Secret| api
  gate[Readiness gate: 7 checks incl. etcd_ctl endpoint health] -.verifies.-> api & etcd & ing
```

| Tool | One-line job | Used in |
|---|---|---|
| **Kyverno** | Blocks/changes objects that break the rules | Task 3 |
| **cert-manager** (repo `jetstack`) | Creates and renews HTTPS certificates | Pre-lab, Task 1 |
| **Sealed Secrets** | Encrypts secrets so they can live in Git | Task 3 |
| **KEDA** (repo `kedacore`) | Autoscaling on events, can scale to zero | Task 2 (optional) |
| **loadgen** | Fake users that measure if real users would see errors | Every task (`errs`) |
| **Readiness gate** | Checklist that the lab is ready before the timer starts | Pre-lab |
| **`etcd_ctl endpoint health`** | Confirms the cluster database is alive and writable | Pre-lab, Tasks 3 and 5 |

---

## 9. Quick revision cheat sheet

- **`helm repo add`** = save the store address. **`helm upgrade --install`** = actually install.
- **Kyverno** = rule-checking security guard (admission webhook). Start in **Audit**, then **Enforce**.
- **jetstack** = publisher; **cert-manager** = tool. Issuer signs → Certificate → Secret → HTTPS.
- **Secret ≠ encrypted** (only base64). **SealedSecret** = encrypted with the cluster's public key, safe for Git. `kubeseal` = the CLI that encrypts.
- **kedacore** = publisher; **KEDA** = event-driven autoscaler that drives an HPA and can scale to **0**.
- **loadgen** = curl in a loop; log line = `time path status`. `404` in pre-lab is **normal**. Target `errs` → `error_ratio=0.0000`.
- **Readiness gate** = 7 checks; all must pass before starting.
- **etcd** = Kubernetes' database. **`etcd_ctl`** = lab shortcut for `etcdctl` + TLS certificates. Run on the **master**. Healthy = `successfully committed proposal`.

### Self-test questions
1. Does `helm repo add kyverno ...` install Kyverno? *(No, it only registers the repo.)*
2. Why is a normal Secret in Git dangerous? *(base64 is not encryption; anyone can decode it.)*
3. What can KEDA do that HPA cannot? *(Scale on external events and scale to zero.)*
4. Why is `404` from the front door a **pass** in the readiness gate? *(nginx answered; the shop simply isn't deployed yet.)*
5. Why must `etcd_ctl` run on the master? *(etcd listens on `127.0.0.1` there and its certificates are in `/etc/kubernetes/pki` on the master.)*
6. What does "successfully committed proposal" prove beyond "process running"? *(etcd can actually write data.)*
