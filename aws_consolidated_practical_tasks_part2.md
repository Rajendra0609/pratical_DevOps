# 🧭 AWS Consolidated Practical Workbook (Part 2) — S3 · Route 53 · Load Balancing · RDS · Secrets Manager · CloudWatch · ECR · EKS (7 Console-Only Tasks + Capstone)

> **Trainer's note:** In Part 1 ([IAM · VPC · EC2](./aws_consolidated_practical_tasks.md)) you learned to build a secure network and run servers in it. Part 2 adds what turns servers into a **real product**: storage, DNS, load balancing, a managed database, secrets, observability and containers. There are **seven hands-on tasks**, each covering one or two services. The **eighth task is a capstone** that combines all eight services into one production-style platform.
>
> **Everything is done in the AWS Management Console.** Command-line steps appear only where the console cannot do the job, and each one is marked **🔧 Necessary CLI**. There are four kinds:
> 1. **Proving an IAM role from inside a workload** (an EC2 instance or a pod). The console cannot show you what a workload's credentials can do.
> 2. **Moving Secrets Manager version labels** (Task 5). The console cannot move a staging label, so it cannot roll a secret back or clear a stuck rotation. The same goes for deleting a secret without a recovery window.
> 3. **Building and pushing a container image** (`docker`). The ECR console stores images but cannot build them.
> 4. **Applying Kubernetes manifests** (`kubectl`). The EKS console can *view* Kubernetes objects but cannot create them.
>
> All of these run in **AWS CloudShell**, a browser terminal inside the console, so nothing is installed on your laptop. A few run in a **Session Manager** shell on an instance. Client tools such as `curl`, `dig` and `psql` are not the AWS CLI, so use them freely.

| Service | Companion guide (theory + labs) | Practised in |
|---|---|---|
| S3 | [AWS_Route53_S3_DevOps_MasterGuide.md](./AWS_Route53_S3_DevOps_MasterGuide.md) (S3 part) | T1, T8 |
| Route 53 + ACM | [AWS_Route53_S3_DevOps_MasterGuide.md](./AWS_Route53_S3_DevOps_MasterGuide.md) (Route 53 part, §3.1–3.2) | T2, T3, T8 |
| Elastic Load Balancing | [ALB_NLB_AutoScaling_Mastery.md](./ALB_NLB_AutoScaling_Mastery.md) | T3, T7, T8 |
| RDS | [AWS-RDS-DisasterRecovery-DevOps-Guide.md](./AWS-RDS-DisasterRecovery-DevOps-Guide.md) | T4, T8 |
| Secrets Manager | [AWS_Secrets_Manager_Mastery.md](./AWS_Secrets_Manager_Mastery.md) | T5, T7, T8 |
| CloudWatch | [AWS-SNS-SQS-CloudWatch-Logs-Mentor-Guide.md](./AWS-SNS-SQS-CloudWatch-Logs-Mentor-Guide.md) · [AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md](./AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md) | T6, T7, T8 |
| ECR + EKS | [AWS_Containers_Master_Guide.md](./AWS_Containers_Master_Guide.md) (Parts 2, 5, 6, 7, 11) | T7, T8 |

---

## 📋 Contents

1. [Coverage Review of Your Guides](#coverage-review)
2. [How to Use This Workbook (Fast-Learning Loop)](#how-to-use)
3. [Before You Start — Setup, Cost, Domain & Shared Foundation](#before-you-start)
4. [Progress Tracker](#progress-tracker)
5. [Task 1 — S3 Deep Dive: Security, Encryption, Versioning, Lifecycle, Replication & Events](#task-1)
6. [Task 2 — Route 53: Hosted Zones, Records, Health Checks & Routing Policies](#task-2)
7. [Task 3 — Elastic Load Balancing: ALB Rules, Canary, HTTPS, Access Logs & NLB](#task-3)
8. [Task 4 — RDS PostgreSQL: Private Database, Multi-AZ Failover, Replicas, Backups & PITR](#task-4)
9. [Task 5 — Secrets Manager: KMS, Versions, Rotation, Policies, Replication & Audit](#task-5)
10. [Task 6 — CloudWatch: Agent, Logs Insights, Metric Filters, Alarms, Dashboards & Synthetics](#task-6)
11. [Task 7 — ECR + EKS: From Image Supply Chain to an Auto Mode Cluster with ALB Ingress & Pod Identity](#task-7)
12. [Task 8 — 🏆 Capstone: "NovaCart" Containerized Production Platform](#task-8)
13. [Master Cleanup Checklist](#master-cleanup)
14. [What to Learn Next](#next-steps)

---

<a id="coverage-review"></a>
## 1. Coverage Review of Your Guides

### ✅ Verdict

Your guides cover these eight services at **associate level and beyond** (SAA-C03, SysOps/CloudOps Associate, and much of DevOps Professional). Each guide has theory, labs and interview questions. What they cannot give you is **muscle memory**: clicking through the real console, reading real errors and fixing them. This workbook adds that. The table shows **where each topic is explained** and **which task practises it**.

| Domain | Topic | Covered in | Practised in |
|---|---|---|---|
| **S3** | Buckets, Block Public Access, bucket policies, ACLs disabled | Route53/S3 guide §2.1–2.3 | **T1, T8** |
| | Versioning, delete markers | §2.5 | **T1** |
| | Storage classes, lifecycle rules | §2.7–2.8 | **T1, T8** |
| | Replication (CRR) | §2.6 | **T1** |
| | Static website hosting | §2.4 | **T1, T2, T8** |
| | Event notifications | §2.9 | **T1** |
| | SSE-S3 vs SSE-KMS, bucket keys | §2.12 | **T1, T8** |
| | Object Lock (WORM) | §2.14 | **T1** |
| | Presigned URLs | §2.16 | **T1, T8** |
| | Server access logs, Storage Lens, access points | §2.15, §2.17–2.18 | **T1** *(access points: stretch)* |
| **Route 53** | Public vs private hosted zones, NS/SOA, delegation | Route53/S3 guide §1.4 | **T2** |
| | Records, TTL, CNAME vs alias | §1.5–1.7 | **T2, T3, T8** |
| | Weighted, failover, multivalue, latency, geolocation routing | §1.8–1.16 | **T2, T8** |
| | Health checks + CloudWatch alarms | §1.11–1.12 | **T2, T8** |
| | ACM certificates with DNS validation | §3.1, ALB guide §11 | **T2, T3, T8** |
| | Resolver, DNSSEC, query logging | §1.18–1.20 | **T2 stretch** *(query logging)* |
| **ELB** | ALB vs NLB vs GWLB, choosing one | ALB guide §5, §10 | **T3** |
| | Target groups, listeners, health checks | §6 | **T3, T7, T8** |
| | Path/host/header rules, redirects, fixed responses, weighted target groups | §7, §12 | **T3** |
| | HTTPS with ACM, 80 → 443 redirect, Route 53 alias | §11 | **T3, T8** |
| | Stickiness, deregistration delay, fail-open, cross-zone | §6–7 | **T3** |
| | Access logs, metrics, 502/503/504 troubleshooting | §21, §24 | **T3, T6** |
| | NLB static IPs and client IP preservation | §8 | **T3** |
| | Kubernetes Ingress → ALB | Containers guide §5.7 | **T7, T8** |
| **RDS** | DB subnet groups, SG chaining, private access | RDS guide §5–7 | **T4, T8** |
| | Multi-AZ and failover | §8 | **T4, T8** |
| | Read replicas and promotion | §9 | **T4** |
| | Automated backups, snapshots, point-in-time restore | §10–11 | **T4, T8** |
| | Encryption, parameter groups, RDS-managed master password | §12, Secrets guide §28 | **T4, T8** |
| | Monitoring: Database Insights, log exports, events | §13 | **T4, T6** |
| | DR strategies, cross-Region copies, AWS Backup | §15–20, §22 | **T8 stretch** |
| | RDS Proxy, IAM database authentication | §27–28 | ⏭️ *Read only (stretch ideas in T8)* |
| **Secrets Manager** | Creating and retrieving secrets | Secrets guide §5–6 | **T5** |
| | Versions and staging labels | §7 | **T5** |
| | Delete and restore | §8 | **T5** |
| | Customer managed KMS keys | §9 | **T5, T8** |
| | IAM and resource-based policies | §10 | **T5** |
| | Rotation (Lambda single-user and RDS-managed) | §11, §28 | **T5, T8** |
| | Replication to another Region | §12 | **T5** |
| | Secrets Manager vs Parameter Store | §13 | **T5** |
| | EKS integration (CSI driver, SDK + Pod Identity) | §15 | **T7, T8** |
| | Auditing with CloudTrail | §18 | **T5, T8** |
| **CloudWatch** | Metrics, namespaces, dimensions, statistics, percentiles | Mentor guide §4, ELK guide §9 | **T6** |
| | Alarms (static, anomaly detection, composite) → SNS | Mentor §4, ELK §9 | **T6, T8** |
| | Dashboards and metric math | Mentor §4 | **T6, T8** |
| | Log groups, retention, Logs Insights, metric filters, Live Tail | Mentor §6, ELK §10 | **T6, T8** |
| | CloudWatch agent | ELK §11 | **T6** |
| | Synthetics canaries | ELK App F | **T6, T8** |
| | Container Insights | ELK App G, Containers guide Part 7 | **T7, T8** |
| | EventBridge rules | ELK App B | **T5, T6** |
| **ECR** | Private repositories, push/pull authentication | Containers guide §2.1–2.3 | **T7, T8** |
| | Lifecycle policies | §2.4 | **T7, T8** |
| | Image scanning | §2.5 | **T7, T8** |
| | Tag immutability | §2.7 | **T7, T8** |
| | Encryption with KMS | §2.8 | **T7** |
| | Pull-through cache | §2.9 | **T7** |
| | Replication, repository policies | §2.6, §2.12 | **T7 stretch** |
| **EKS** | Cluster architecture, EKS Auto Mode | Containers guide Part 5, §5.21 | **T7, T8** |
| | Access entries (IAM → Kubernetes) | §5.17 | **T7, T8** |
| | Pod Identity (vs IRSA) | §5.8 | **T7, T8** |
| | Ingress → ALB | §5.7 | **T7, T8** |
| | HPA and node autoscaling | §5.9 | **T7, T8** |
| | Troubleshooting | Part 11 | **T7, T8 game day** |
| | ECS and Fargate | Parts 3–4 | ⏭️ *Out of scope here. They deserve their own workbook.* |

### ⚠️ Gaps worth knowing

These are **not errors** in your guides. They are services that real architectures use next to these eight, but that this workbook only touches:

| Gap | Why it matters | Where this workbook touches it |
|---|---|---|
| **CloudFront + Origin Access Control + WAF** | The real way to serve S3 content and protect web apps | T1 🧠 (why S3 websites are HTTP-only); Route53/S3 guide §3.1; [What to Learn Next](#next-steps) |
| **Aurora** (Serverless v2, Global Database) | Many teams choose Aurora over RDS | T4 🧠 comparison only |
| **DynamoDB** | Key-value data at any scale | Not covered |
| **KMS key policies in depth** | Every encryption question ends up here | T1 and T5 use customer managed keys; read KMS next |
| **Helm, GitOps (Argo CD), CI/CD pipelines** | How teams really deploy to EKS | Containers guide Part 8; not practised because these are CLI/Git-driven by design |
| **Custom Karpenter NodePools, Spot, Graviton** | EKS cost optimisation | T7 uses Auto Mode's built-in node pools; custom NodePools are a stretch goal |
| **Distributed tracing** (X-Ray / OpenTelemetry / Application Signals) | Following one request across services | Mentioned in T7 (CloudWatch Observability add-on) |

> 💡 **Console-only adaptation:** EKS is the one service where the console alone isn't enough, because Kubernetes objects are created with `kubectl`. Task 7 and the capstone keep the CLI to the minimum: one `update-kubeconfig` command, a few `kubectl apply` commands and a `docker build/push`. Everything else (cluster, add-ons, access, Pod Identity, ECR, ALB inspection, monitoring) is done in the console.

---

<a id="how-to-use"></a>
## 2. How to Use This Workbook (Fast-Learning Loop)

Every task uses the same blocks:

| Block | Purpose |
|---|---|
| **Header** | Level · time · 💲 cost warning · services · what to read first |
| 🏢 **Real-world context** | Why engineers do this at work |
| 🎯 **Goal** | What you will prove |
| 🖥️ **Steps** (Parts A, B, C …) | Click-by-click console instructions |
| 🔧 **Necessary CLI** | The few command-line steps the console can't do, run in CloudShell or Session Manager |
| 🧪 **Break-it experiments** | Deliberately break something and observe. This is where most of the learning happens. |
| ✅ **Success criteria** | Objective proof you are done |
| 💡 **Hints** (collapsed) | Open only after 10 minutes stuck |
| 🧠 **Check your understanding** (collapsed answers) | Answer *before* opening |
| 🧹 **Cleanup** | What to delete now vs keep for later tasks |
| 🎤 **Interview takeaway** | The one-liner to remember |

**The fast-learning loop (use it on every Part):**

1. **Predict.** Before clicking *Create*, write one line: *"I expect X because Y."*
2. **Do.** Build it in the console and type values yourself (no copy-paste of names).
3. **Observe.** Check the result against your prediction.
4. **Break.** Run the 🧪 experiment and explain the failure **before** fixing it.
5. **Teach.** Explain the concept aloud in 60 seconds (the 🎤 takeaway helps).

> 📝 Keep a notes file open for values you will reuse: account ID, bucket names, KMS key ARNs, instance IDs, ALB DNS name, DB endpoint, secret ARNs, ECR repository URI and cluster name.

---

<a id="before-you-start"></a>
## 3. Before You Start — Setup, Cost, Domain & Shared Foundation

### 3.1 Account, Regions and safety

- **Use a sandbox account**, never production. Several steps break things on purpose.
- **Sign in as your admin IAM user with MFA** (`lab-admin` from Part 1), never as root.
- **Primary Region:** choose ONE (for example `us-east-1`) and call it `<REGION>`. Check the Region selector (top-right) at the start of every session.
- **Second Region:** some steps copy data to another Region (for example `us-west-2`). Call it `<DR_REGION>`.
- **Some things always live in `us-east-1`:** Route 53 health-check metrics (and therefore their alarms), ACM certificates used by CloudFront, and billing metrics.
- **Instance type:** `t3.micro` (or whichever type the launch wizard marks *Free tier eligible*). **AMI:** Amazon Linux 2023.
- **Free plan accounts:** if a step is blocked by your account plan (EKS is a common one), check *Billing and Cost Management* for plan restrictions. You may need to upgrade to a paid plan.
- **Console UI drift:** AWS renames buttons from time to time. If a label differs, look for the closest equivalent; the concepts don't change.

### 3.2 💲 Cost — read this once, carefully

Part 2 uses more **hourly-billed** resources than Part 1. Approximate `us-east-1` list prices (check the [AWS Pricing Calculator](https://calculator.aws/) for your Region):

| Resource | Approx. price | Used in |
|---|---|---|
| EC2 `t3.micro` | ≈ $0.0104/hour | T2–T6 |
| Public IPv4 address | $0.005/hour each | T2–T8 |
| ALB / NLB | ≈ $0.0225/hour + capacity units | T3, T6–T8 |
| NAT Gateway | ≈ $0.045/hour + $0.045/GB | T7, T8 |
| Interface VPC endpoint | ≈ $0.01/hour per AZ | T5, T8 |
| RDS PostgreSQL `db.t4g.micro` | ≈ $0.016/hour Single-AZ, **double for Multi-AZ**, plus storage | T4–T6, T8 |
| EKS cluster | $0.10/hour, plus an Auto Mode fee on top of each node's EC2 price | T7, T8 |
| KMS customer managed key | $1/month, prorated | T1, T5, T8 |
| Secrets Manager | $0.40 per secret per month, prorated, plus $0.05 per 10,000 API calls | T5, T7, T8 |
| Route 53 | $0.50 per hosted zone per month (no charge if deleted within 12 hours of creation); health checks ≈ $0.50–0.75/month each; a domain ≈ $3–15+/year | T2, T3, T8 |
| CloudWatch | Custom metrics $0.30/month each; logs $0.50/GB ingested; Synthetics ≈ $0.0012 per canary run; 3 dashboards free | T6–T8 |

**Typical cost:** Tasks 1–6 cost cents to a couple of dollars per sitting. **Task 7 is about $0.25–0.40/hour** and **the capstone about $0.35–0.55/hour** while running.

**Three rules that keep the bill small:**
1. **Always run the 🧹 Cleanup block** when you finish a sitting.
2. **Pausing for a day or more?**
   - Stop the EC2 instances (a stopped instance loses its public IP, so the IPv4 charge stops too).
   - **Stop** the RDS instance. It restarts by itself after 7 days.
   - Delete the load balancers, the NAT gateway, the interface endpoints and the EKS cluster. They are quick to recreate.
3. **Raise your Part 1 budget** to about $25/month, with email alerts at 50%, 80% and 100%. Also turn on **Cost Anomaly Detection** in *Billing and Cost Management*; it is free.

### 3.3 🌐 Domain decision: Track A or Track B

Route 53 and HTTPS are far more realistic with a real domain. Pick a track **before Task 2**:

| | **Track A — you have a domain** (recommended) | **Track B — no domain** |
|---|---|---|
| Hosted zone | Public: `<DOMAIN>` (for example `rajlab.click`), or a delegated subdomain like `aws.<your-domain>` | Private: `lab2.internal`, associated with `lab2-vpc` |
| Where you test DNS | Anywhere (`dig`, a browser), plus the console's **Test record** tool | Only from inside the VPC (a Session Manager shell) |
| TLS certificate | Free public ACM certificate, DNS-validated in one click | A self-signed certificate imported into ACM (browsers warn; use `curl -k`) |
| Extra cost | Domain ≈ $3–15+/year (non-refundable), plus $0.50/zone/month | $0.50/zone/month |
| What you skip | Nothing | Geolocation/latency tests, trusted HTTPS, and the capstone's Route 53 failover to S3 |

**Track A set-up (do it a day before Task 2; registration can take minutes to hours):**
- **Option 1, buy a cheap domain:** Route 53 → **Registered domains** → **Register domains** → search for a name → choose a cheap TLD → contacts, with **privacy protection** on → decide on **auto-renew** (turn it off if you won't keep the domain) → submit. Confirm the verification email. Route 53 creates the **public hosted zone** for you.
- **Option 2, use a domain you already own elsewhere** (GoDaddy, Namecheap, …): Route 53 → **Hosted zones** → **Create hosted zone** `aws.<your-domain>` (Public). Copy its 4 **NS** values. At your registrar, add an **NS record** for `aws` with those 4 values. From now on, `<DOMAIN>` = `aws.<your-domain>`. *(This is called subdomain delegation, and it's a common real-world pattern.)*

### 3.4 🖥️ AWS CloudShell: your browser terminal

- Open it with the **`>_` icon** in the console's top bar. It runs in the Region you have selected.
- It uses **your console identity**, so it has exactly your permissions. There are no access keys to manage.
- **Pre-installed:** AWS CLI v2, `kubectl`, `docker` (in most Regions), `psql`, `python3` with `boto3`, `git`, `jq` and `curl`. Install anything else with `sudo dnf install -y <package>`.
- **Storage:** only `$HOME` (1 GB per Region) persists between sessions. System packages you install disappear when the session ends.
- **Timeout:** a session ends after about 20–30 minutes of inactivity.
- **VPC environments:** **Actions** (or the **+** menu) → **Create VPC environment** → choose a VPC, subnet and security groups. The shell then runs **inside your VPC** and can reach private resources such as RDS. VPC environments don't keep files.

### 3.5 Naming and tagging conventions

| Item | Convention |
|---|---|
| Name prefix (Tasks 1–7) | `lab2-` |
| Name prefix (Task 8) | `nova-` |
| Tags on everything taggable | `Project=lab2` (T1–T7) or `Project=nova` (T8), `Owner=<your-name>`, `Environment=lab` |
| Placeholders to replace | `<ACCOUNT_ID>`, `<REGION>`, `<DR_REGION>`, `<SUFFIX>` (for example your initials + 4 digits), `<DOMAIN>`, `<ALB_DNS>`, `<DB_ENDPOINT>`, `<ECR_URI>` |

<a id="shared-foundation"></a>
### 3.6 🧱 Shared foundation (F0) — build once before Task 1 (~30 min)

Tasks 1–7 share a small foundation, so you don't rebuild it every day. It costs almost nothing while idle: there is **no NAT gateway** yet; Task 7 adds one.

**F0-1 · VPC.** VPC → **Create VPC** → **VPC and more**:
- **Name tag auto-generation:** `lab2` · **IPv4 CIDR:** `10.20.0.0/16` · **Number of AZs:** 2.
- **Public subnets:** 2 (`10.20.0.0/24`, `10.20.1.0/24`). **Private subnets:** 2 (`10.20.10.0/24`, `10.20.11.0/24`). Open *Customize subnets CIDR blocks* to set these.
- **NAT gateways:** **None** · **VPC endpoints:** **S3 Gateway** · **Enable DNS hostnames** ✅ and **DNS resolution** ✅ → **Create VPC**.
- Study the **preview diagram** before creating: two route tables for the private subnets, one for the public subnets, and the S3 gateway endpoint attached to the private route tables.

**F0-2 · Public IPs.** VPC → **Subnets** → select each **public** subnet → **Actions** → **Edit subnet settings** → tick **Enable auto-assign public IPv4 address** → **Save**.

**F0-3 · Subnet tags for EKS (used in Task 7).** On each subnet, open the **Tags** tab → **Manage tags**:
- **Public** subnets: `kubernetes.io/role/elb` = `1`
- **Private** subnets: `kubernetes.io/role/internal-elb` = `1`

These tags tell EKS where to place internet-facing and internal load balancers.

**F0-4 · Security group.** EC2 → **Security groups** → **Create** `lab2-sg-web` in `lab2-vpc` → inbound **HTTP 80 from 0.0.0.0/0**. There is no SSH rule; you'll use Session Manager. *(Task 3 tightens this rule.)*

**F0-5 · Instance role.** IAM → **Roles** → **Create role** → **AWS service: EC2** → attach `AmazonSSMManagedInstanceCore` → name `lab2-ec2-role`. *(Tasks 5 and 6 add permissions to it.)*

**F0-6 · Launch template.** EC2 → **Launch templates** → **Create launch template** `lab2-web-lt`:
- **AMI:** Amazon Linux 2023 · **Instance type:** `t3.micro` · **Key pair:** *Don't include* · **Security group:** `lab2-sg-web`.
- **Advanced details:** **IAM instance profile** `lab2-ec2-role` · **Metadata version:** *V2 only (token required)* · **Resource tags:** `Project=lab2`.
- **User data:** paste the script below. It serves a **web site on port 80** and a tiny **"API" on port 8080** from the same instance. Task 3 uses this to show that a target group is *instance + port*.

```bash
#!/bin/bash
# lab2 web server: port 80 = web site, port 8080 = "api" (same instance, two target groups)
dnf install -y httpd
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
md() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/$1"; }
IID=$(md instance-id)
AZ=$(md placement/availability-zone)

echo "<h1 style='color:blue'>lab2 WEB v1</h1><p>$IID in $AZ</p>" > /var/www/html/index.html
echo "OK" > /var/www/html/health

mkdir -p /var/www/api/api
echo "{\"svc\":\"api\",\"version\":\"v1\",\"instance\":\"$IID\",\"az\":\"$AZ\"}" > /var/www/api/api/index.html
echo "OK" > /var/www/api/health
cat > /etc/httpd/conf.d/lab2-api.conf <<'EOF'
Listen 8080
<VirtualHost *:8080>
    DocumentRoot /var/www/api
</VirtualHost>
EOF

systemctl enable --now httpd
```

**F0-7 · Alerts topic.** SNS → **Topics** → **Create topic** → **Standard** → `lab2-alerts` → **Create subscription** → protocol **Email** → your address → **confirm** the email you receive. Tasks 1, 2, 4, 5 and 6 send alerts here.

**F0-8 · Budget.** Billing → **Budgets** → edit your Part 1 budget to about **$25** with alerts at 50/80/100%. Turn on **Cost Anomaly Detection** (free).

> ✅ **F0 done when:** `lab2-vpc` has 4 subnets (public ones auto-assign IPs and all 4 have the EKS tags), `lab2-sg-web`, `lab2-ec2-role` and `lab2-web-lt` exist, and your SNS email subscription shows **Confirmed**.

---

<a id="progress-tracker"></a>
## 4. Progress Tracker

| # | Task | Level | Time | 💲 Billable while running | Done | My 1-line takeaway |
|---|---|---|---|---|---|---|
| F0 | Shared foundation | 🟢 | 0.5 h | — (nothing hourly) | ☐ | |
| 1 | S3: security, KMS, versioning, lifecycle, replication, events, website | 🟢→🟡 | 3 h | KMS key (prorated), S3 pennies | ☐ | |
| 2 | Route 53: zones, records, health checks, routing policies, ACM | 🟡 | 3 h | Hosted zone, health checks, 2 × EC2 + IPv4 | ☐ | |
| 3 | ELB: ALB rules, canary, HTTPS, access logs, NLB | 🟡→🔴 | 3 h | ALB, NLB (short), 2 × EC2 | ☐ | |
| 4 | RDS PostgreSQL: private DB, Multi-AZ, replica, PITR | 🟡→🔴 | 3.5 h | RDS (×2 while Multi-AZ), replica, restored copy | ☐ | |
| 5 | Secrets Manager: KMS, versions, rotation, policies, replication, audit | 🔴 | 3.5 h | Secrets, KMS key, interface endpoint × 2 AZs, RDS | ☐ | |
| 6 | CloudWatch: agent, logs, metric filters, alarms, dashboards, canary | 🔴 | 3 h | ALB, 2 × EC2, RDS, canary runs, custom metrics | ☐ | |
| 7 | ECR + EKS Auto Mode: image → cluster → Ingress → Pod Identity | 🔴→🟣 | 4–5 h | **EKS, NAT GW, nodes, ALB** | ☐ | |
| 8 | 🏆 Capstone "NovaCart" | 🟣 | 8–12 h (3 sittings) | **EKS, NAT GW, ALB, RDS Multi-AZ, canary** | ☐ | |

> ⏱️ **Pace suggestion:** one task per study day, with a 30-minute review of the previous task's 🧠 questions at the start of each day (spaced repetition).
>
> **Carry-over chain:**
> - The 2 web servers from Task 2 are reused in Tasks 3, 5 and 6.
> - The ALB from Task 3 is reused in Task 6.
> - The database from Task 4 is reused in Tasks 5 and 6.
>
> Do Tasks 2 → 6 on consecutive days if you can, and use the pause rules in §3.2 between sittings.

---

<a id="task-1"></a>
## Task 1 — S3 Deep Dive: Security, Encryption, Versioning, Lifecycle, Replication & Events

**Level:** 🟢→🟡 · **Time:** 3 h · **💲 Cost:** ~$0.10 (a KMS key at $1/month prorated, a few MB of storage, a few cents of replication) · **Services:** S3, KMS, IAM, SNS
**Read first:** [AWS_Route53_S3_DevOps_MasterGuide.md](./AWS_Route53_S3_DevOps_MasterGuide.md), S3 §2.1–2.18 (especially §2.3 policies and Block Public Access, §2.5 versioning, §2.6 replication, §2.8 lifecycle, §2.12 encryption)

🏢 **Real-world context:** S3 holds a company's build artifacts, logs, backups, user uploads and static sites. Many AWS data-leak headlines are misconfigured buckets. A DevOps engineer is expected to build buckets that are:
- **private by default**
- **encrypted with a key the company controls**
- **protected against accidental deletion**
- **cheaper over time**
- **copied to another Region for DR**
- **wired to events**

…all without breaking the applications that use them.

🎯 **Goal:** By the end you will have:
- a private, versioned bucket encrypted with your own KMS key, plus proof that **S3 permission alone cannot read KMS-encrypted data**
- recovered a "deleted" file using versioning
- a lifecycle rule that moves logs to cheaper storage and expires them
- presigned URLs that expire
- an upload event that emails you
- a public static website with a custom error page (website hosting is the only reason you'll ever make a bucket public on purpose)
- cross-Region replication to a DR bucket
- an Object Lock (WORM) demo that shows who can and cannot delete protected data

### 🖥️ Part A — Create your own KMS key and a private, encrypted, versioned bucket

1. Console search → **KMS** → **Customer managed keys** → **Create key**:
   - **Symmetric** · **Encrypt and decrypt** → Next.
   - **Alias** `lab2-s3` → Next.
   - **Key administrators:** your admin user → Next.
   - **Key users:** your admin user → Next.
2. On the review page, **read the key policy** before clicking **Finish**. Find the statement with `"Sid": "Enable IAM User Permissions"` and the Principal `arn:aws:iam::<ACCOUNT_ID>:root`.
   > 👀 This statement means *"IAM policies in this account may grant access to this key."* Without it, only the key policy itself could grant access, and an IAM policy alone would never be enough. Every KMS permission question comes back to this.
3. **S3** → **Create bucket** → **General purpose**:
   - **Name:** `lab2-data-<SUFFIX>` · **Object Ownership:** *ACLs disabled*.
   - **Block all public access** ✅ · **Bucket Versioning:** *Enable* · tags `Project=lab2`.
   - **Default encryption:** *Server-side encryption with AWS Key Management Service keys (SSE-KMS)* → *Choose from your AWS KMS keys* → `alias/lab2-s3` · **Bucket Key:** *Enable*.
   - **Create bucket**.
4. On your laptop, create `report.txt` containing `v1`. Open the bucket → **Create folder** `reports` → open it → **Upload** `report.txt`.
   - Open the object → **Properties** → **Server-side encryption settings** shows SSE-KMS with your key ARN.
   - Click **Open** → you see `v1`.

### 🖥️ Part B — Prove that KMS is a second lock

5. IAM → **Roles** → **Create role** → **AWS account** → **This account** → attach `AmazonS3ReadOnlyAccess` → name `lab2-s3-reader` → **Create role**.
6. Account menu (top-right) → **Switch role** → enter your account ID, role `lab2-s3-reader` and display name `S3Reader` → **Switch role**.
7. As **S3Reader**, open `lab2-data-<SUFFIX>/reports/`:
   - You **can list** the object and read its properties.
   - Click **Open** → ❌ `AccessDenied`. Read the message: it complains about **`kms:Decrypt`**, not S3.
8. Switch back to your admin identity. Copy the key ARN from **KMS** → your key → **General configuration**. Then IAM → role `lab2-s3-reader` → **Add permissions** → **Create inline policy** → **JSON** → name `lab2-kms-decrypt-via-s3`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "DecryptOnlyThroughS3",
         "Effect": "Allow",
         "Action": "kms:Decrypt",
         "Resource": "arn:aws:kms:<REGION>:<ACCOUNT_ID>:key/<KEY_ID>",
         "Condition": {
           "StringEquals": { "kms:ViaService": "s3.<REGION>.amazonaws.com" }
         }
       }
     ]
   }
   ```

9. Switch to **S3Reader** again:
   - **Open** now works ✅.
   - Try to **Upload** a file → ❌ (the role is read-only).
   - Switch back.
   > 💡 `kms:ViaService` limits the grant to requests that **S3 makes on the role's behalf**. The role can't call KMS directly to decrypt anything else with this key.

### 🖥️ Part C — Versioning: undo a delete

10. Edit `report.txt` on your laptop to contain `v2` and upload it to `reports/` again. Turn on **Show versions** → you see two versions, each with its own **Version ID**.
11. Turn **Show versions** off → select `report.txt` → **Delete** → type `delete` → the object "disappears".
12. Turn **Show versions** on. A **Delete marker** now sits on top of the two versions. Select **only the delete marker** → **Delete** → type `permanently delete` → the object is back (`v2`).
13. Roll back to `v1`: with **Show versions** on, select the **v2 version** (not v1) → **Delete** → `permanently delete` → **Open** shows `v1` as current again.
    > 👀 **There are two kinds of delete.**
    > - A delete **without** a version ID adds a delete marker. You can undo it.
    > - A delete of **a specific version ID** is permanent.
    >
    > This is why least-privilege policies often allow `s3:DeleteObject` but deny `s3:DeleteObjectVersion`.

### 🖥️ Part D — Lifecycle rules and archive restores (cost over time)

14. Upload two or three small files into a new `logs/` folder.
15. Bucket → **Management** → **Create lifecycle rule** → name `lab2-logs-tiering` → *Limit the scope of this rule using one or more filters* → **Prefix** `logs/`. Tick these **Lifecycle rule actions**:
    - **Transition current versions:** *Standard-IA* after **30** days → **Add transition** → *Glacier Instant Retrieval* after **90** days (tick the cost acknowledgement).
    - **Expire current versions:** after **365** days.
    - **Permanently delete noncurrent versions:** **30** days after they become noncurrent, keeping **2** newer versions.
    - **Delete … incomplete multipart uploads:** after **7** days.

    Review the **timeline** the console draws at the bottom → **Create rule**.
    > 💡 Lifecycle runs in the background about once a day, so you won't see transitions today. S3 enforces minimums; for example, objects must be at least 30 days old to move to Standard-IA. By default, objects **smaller than 128 KB are not transitioned**, because the per-object overhead would cost more than it saves.
16. **Archive and restore:** **Upload** `logs/archive-demo.txt` → expand **Properties** → **Storage class:** *Glacier Flexible Retrieval* → **Upload**. Select it → **Open** → ❌ you can't read an archived object directly.
17. Select it → **Actions** → **Initiate restore**:
    - Keep the restored copy for **1** day.
    - Retrieval tier: **Standard** (3–5 hours) or **Bulk** (cheapest, 5–12 hours).
    - **Initiate restore**. The object shows *restoration in progress*.

    Check back later. Once it's restored, **Open** works for as long as the temporary copy exists.

### 🖥️ Part E — Presigned URLs: temporary access without making anything public

18. Select `reports/report.txt` → **Object actions** → **Share with a presigned URL** → **2 minutes** → **Create presigned URL**. The URL is copied to your clipboard.
19. Paste it into a **private/incognito** window, where you're not signed in → ✅ the file downloads or displays. Wait 3 minutes and reload → ❌ `Request has expired`.
    > 👀 A presigned URL is signed with **its creator's credentials**. It can never do more than the creator could, including the KMS decrypt. Apps use them all the time for downloads, and for uploads with `PUT` URLs. The capstone uses them too.

### 🖥️ Part F — Event notifications → SNS email

20. Bucket → **Properties** → **Event notifications** → **Create event notification**:
    - **Name** `lab2-upload-alert` · **Prefix** `uploads/`.
    - **Event types:** *All object create events*.
    - **Destination:** *SNS topic* → `lab2-alerts`.
    - **Save changes** → ❌ *"Unable to validate the following destination configurations"*.

    **Predict why** before you read on.
21. The SNS topic doesn't trust S3 to publish yet. SNS → **Topics** → `lab2-alerts` → **Edit** → **Access policy**. Add this statement inside the existing `"Statement": [ … ]` array, and mind the comma:

    ```json
    {
      "Sid": "AllowS3Publish",
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "SNS:Publish",
      "Resource": "arn:aws:sns:<REGION>:<ACCOUNT_ID>:lab2-alerts",
      "Condition": {
        "ArnLike": { "aws:SourceArn": "arn:aws:s3:::lab2-data-<SUFFIX>" },
        "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" }
      }
    }
    ```

    **Save changes**, then save the event notification again ✅. *(S3 immediately sends an `s3:TestEvent` message, so that email may arrive first.)*
22. Create a folder `uploads/` and upload any file to it. Within about a minute you get an email with the event JSON: `eventName: ObjectCreated:Put`, plus the bucket, key and size.
    > 💡 In production, the destination is usually one of:
    > - **SQS**, to buffer the work.
    > - **Lambda**, to process the file.
    > - **EventBridge**, to fan out with filtering rules. There's a toggle for it at the bottom of the same Properties page.

### 🖥️ Part G — Static website hosting (a deliberately public bucket)

23. **Create bucket** `lab2-site-<SUFFIX>`:
    - **Uncheck** *Block all public access* and tick the acknowledgement.
    - **Versioning:** *Enable* (replication needs it in Part H).
    - **Default encryption:** *SSE-S3*.
    - **Create bucket**.
24. On your laptop, create `index.html` containing `<h1>lab2 static site v1</h1>` and `error.html` containing `<h1>Oops - lab2 custom error page</h1>`. Upload both.
25. **Properties** → **Static website hosting** → **Edit** → *Enable* → *Host a static website* → index `index.html`, error `error.html` → **Save changes**. Copy the **Bucket website endpoint** from the bottom of the Properties tab and open it → ❌ **403 Forbidden**. Website hosting is on, but nothing is readable yet.
26. **Permissions** → **Bucket policy** → **Edit**:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "PublicReadForWebsite",
          "Effect": "Allow",
          "Principal": "*",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::lab2-site-<SUFFIX>/*"
        }
      ]
    }
    ```

    **Save** → the bucket now shows **Publicly accessible** in red. Reload the endpoint → ✅ your page.
27. Open `<endpoint>/does-not-exist.html` → you get **your** error page. Open **CloudShell** (`>_` in the top bar) and run `curl -sI <endpoint>/does-not-exist.html | head -1` → the status is **403, not 404**. Why? See 🧠 Q4.

### 🖥️ Part H — Cross-Region Replication (a DR copy)

28. Switch the console to `<DR_REGION>` → **Create bucket** `lab2-site-dr-<SUFFIX>`:
    - Block Public Access **on**.
    - **Versioning:** *Enable* (required on both sides).
    - Encryption: SSE-S3.
    - **Create bucket**.

    Switch back to `<REGION>`.
29. Open `lab2-site-<SUFFIX>` → **Management** → **Replication rules** → **Create replication rule**:
    - **Name** `lab2-site-to-dr` · **Status:** *Enabled*.
    - **Scope:** *Apply to all objects in the bucket*.
    - **Destination:** *Choose a bucket in this account* → **Browse S3** → `lab2-site-dr-<SUFFIX>`.
    - **IAM role:** *Create new role*.
    - **Additional replication options:** ✅ *Delete marker replication*.
    - **Save**.
30. When asked *"Replicate existing objects?"*, choose **No**. *(Existing objects need S3 Batch Replication, which is a separate, billed job.)*
31. Upload a new file `about.html` → open it → **Properties**. **Replication status** shows `PENDING`, then `COMPLETED` after a refresh or two.
    - Open the DR bucket: `about.html` is there with replication status `REPLICA`.
    - **`index.html` and `error.html` are not**, because they existed before the rule.
32. Test how deletes replicate:
    - In the source bucket, delete `about.html` with **Show versions** off.
    - In the DR bucket, turn **Show versions** on: the **delete marker has been replicated**.
    - In the source bucket, permanently delete the **specific version** of `about.html` → the DR bucket **still has it**.
    > 👀 S3 never replicates **version-specific deletes**. So if someone permanently deletes versions in production, by mistake or as an attacker, your DR copy survives.

### 🖥️ Part I — Object Lock (WORM): who can delete protected data?

33. **Create bucket** `lab2-lock-<SUFFIX>`:
    - Block Public Access on.
    - Expand **Advanced settings** → **Object Lock:** *Enable* → tick the acknowledgement. Versioning turns on automatically.
    - **Create bucket**.
34. **Properties** → **Object Lock** → **Edit** → **Default retention:** *Enable* → **Mode:** *Governance* → **1** day → **Save changes**. Upload `audit.txt` → open it → **Properties** → **Object Lock retention** shows *Governance* until tomorrow.
35. Give `lab2-s3-reader` delete rights on this bucket only, with an inline policy named `lab2-lock-delete`:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "AllowDeletesInLockBucket",
          "Effect": "Allow",
          "Action": ["s3:DeleteObject", "s3:DeleteObjectVersion"],
          "Resource": "arn:aws:s3:::lab2-lock-<SUFFIX>/*"
        }
      ]
    }
    ```

36. Switch to **S3Reader**:
    - Turn **Show versions** on → select the `audit.txt` **version** → **Delete** → `permanently delete` → ❌ **Access denied**, because the version is locked.
    - Turn **Show versions** off → delete `audit.txt` → ✅ it "works".
    - Turn **Show versions** back on: you only added a **delete marker**, and the locked version is untouched.
37. Switch back to admin → with **Show versions** on, permanently delete the delete marker **and** the locked version → ✅ it succeeds. Two things make this work: the S3 console automatically sends the `x-amz-bypass-governance-retention:true` header, and your admin identity has `s3:BypassGovernanceRetention`.
    > 👀 **Governance** mode stops normal users; privileged users can bypass it. **Compliance** mode stops **everyone**, including root, until the date passes. Before that date, the only way to remove the object is to close the AWS account. Always test with governance first, and **never** use compliance mode with a long period in a lab.

### 🧪 Part J — Break-it experiments

38. **Block Public Access beats policies:** paste the public-read policy from step 26 into `lab2-data-<SUFFIX>`'s bucket policy (change the bucket name) → **Save** → ❌ rejected, because it conflicts with Block Public Access.
39. **Website + HTTPS-only = broken website:** add this statement to the `lab2-site-<SUFFIX>` policy → reload the website → ❌ 403 on every page:

    ```json
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::lab2-site-<SUFFIX>",
        "arn:aws:s3:::lab2-site-<SUFFIX>/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
    ```

    The S3 website endpoint **speaks only HTTP**, so every request counts as insecure. Remove the statement.

    Then add the same statement, with that bucket's ARNs, to the **`lab2-data-<SUFFIX>`** policy and **keep it**. On a private bucket it's best practice, and the console keeps working because it uses HTTPS.
40. **Encryption is set per object:** change `lab2-data-<SUFFIX>`'s **Default encryption** to *SSE-S3* → open `reports/report.txt` → **Properties** → it's **still SSE-KMS**. Defaults apply only to new writes. Change the default back to SSE-KMS with `alias/lab2-s3` and Bucket Key enabled.
41. **Versioning is one-way:** **Properties** → **Bucket Versioning** → **Edit** → the only options are *Enable* and *Suspend*. A versioned bucket can never become unversioned again.
42. 👀 **Look around:** **S3** → **Storage Lens** → the **default dashboard**. It's free, and data appears after 24–48 hours. It shows storage totals, growth, noncurrent-version bytes and incomplete multipart uploads for the whole account.

### ✅ Success criteria

- [ ] `lab2-data-<SUFFIX>` is private and versioned, with SSE-KMS (`alias/lab2-s3`), a Bucket Key, and an HTTPS-only policy
- [ ] You showed that S3 read access without `kms:Decrypt` fails, then fixed it with a `kms:ViaService`-scoped grant
- [ ] You recovered a deleted object by removing its delete marker, and rolled back to an older version
- [ ] A lifecycle rule on `logs/` transitions, expires, cleans up noncurrent versions and aborts incomplete uploads
- [ ] A presigned URL worked, then expired
- [ ] An upload to `uploads/` emailed you through SNS
- [ ] The website served your page and custom error page, and you can explain the 403
- [ ] New objects replicated to `<DR_REGION>`, the delete marker replicated, and a version delete did not
- [ ] Object Lock blocked a normal user's delete, and you explained governance vs compliance

<details><summary>💡 Hints</summary>

- *"The website still returns 403 after adding the policy"* → check:
  - `Resource` must end with `/*`.
  - Block Public Access must be off **for the bucket and for the account**. Look under S3 → *Block Public Access settings for this account*. If you turned that on in Part 1, turn it off only while you do Part G, or skip the public site.
  - The objects must not be SSE-KMS encrypted.
- *"The event notification won't save"* → check:
  - The topic policy must allow `s3.amazonaws.com` to `SNS:Publish`.
  - `aws:SourceArn` must match the bucket ARN exactly.
  - The topic must be in the bucket's Region.
  - S3 can't publish to a topic encrypted with the AWS managed `aws/sns` key.
- *"Replication status is blank"* → only objects created **after** the rule replicate, and versioning must be on in both buckets. Check the rule's scope too.
- *"Switch role says the information is invalid"* → check the account ID and role name. The role's trust policy must trust your account.
- *"The lifecycle rule won't save"* → *Expire current versions* and *Delete expired object delete markers* can't be in the same rule; untick the latter. Transitions to Standard-IA need at least 30 days.
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **Why did `AmazonS3ReadOnlyAccess` fail on the KMS-encrypted file, and why wouldn't SSE-S3 fail?** With SSE-KMS, reading needs two permissions: `s3:GetObject` **and** `kms:Decrypt` on the key. With SSE-S3, S3 manages the key, so there's no separate permission to grant. That second lock is the point of SSE-KMS: it separates duties, and CloudTrail records every decrypt.
2. **What does an S3 Bucket Key do?** S3 gets a short-lived bucket-level key from KMS and uses it to create the per-object data keys. That cuts KMS calls, and their cost, by up to 99%. In CloudTrail, the encryption context becomes the bucket ARN instead of the object ARN.
3. **What's the difference between deleting with "Show versions" off and on?** With it off, S3 adds a **delete marker**, a soft delete you can undo. With it on, deleting a specific version ID is **permanent**.
4. **Why did a missing page return 403, not 404?** The policy grants only `s3:GetObject`. Without `s3:ListBucket`, S3 won't reveal whether a key exists, so it returns 403. A public `ListBucket` grant would produce 404s, but it would also let anyone list your whole bucket.
5. **Why is an S3 website HTTP-only, why can't it serve SSE-KMS objects, and what do real teams use instead?** Website endpoints don't support TLS, and anonymous requests can't call KMS. Real teams keep the bucket **private** and put **CloudFront with Origin Access Control (OAC)** in front of it. That gives HTTPS with an ACM certificate, caching, WAF, and SSE-KMS support through the key policy.
6. **Why does replication need versioning on both buckets, and why aren't version deletes replicated?** Replication tracks object **versions**. Not replicating version-specific deletes protects the DR copy from malicious or accidental permanent deletion. Existing objects need **Batch Replication**. SSE-KMS objects replicate only if you opt in and the replication role can use both the source and destination keys.
7. **Governance vs compliance vs legal hold?**
   - **Governance:** users with `s3:BypassGovernanceRetention` can delete the object or shorten the lock.
   - **Compliance:** nobody can, not even root, until the date passes.
   - **Legal hold:** has no date. It stays until someone with `s3:PutObjectLegalHold` removes it.
8. **Why add lifecycle actions for noncurrent versions and incomplete multipart uploads?** Versioning keeps *every* version forever, so the bill grows silently. Incomplete multipart upload parts don't appear in the console, but you are billed for them.
</details>

🧹 **Cleanup:**
- **Keep:** `lab2-data-<SUFFIX>` and the `alias/lab2-s3` key. Task 7 lists this bucket from a pod, and the master cleanup deletes both.
- **Delete now:**
  - The replication rule, then the IAM role it created (named like `s3crr_role_for_lab2-site-…`).
  - **Empty**, then **delete**, `lab2-site-<SUFFIX>`, `lab2-site-dr-<SUFFIX>` and `lab2-lock-<SUFFIX>`. If emptying the lock bucket fails, wait until the 1-day retention passes and try again.
  - The `lab2-upload-alert` event notification, and the `AllowS3Publish` statement in the topic policy.
  - The `lab2-s3-reader` role.

🎤 **Interview takeaway:** *"My buckets are private with Block Public Access, versioned, and encrypted with SSE-KMS and a Bucket Key, so reading data needs both S3 and KMS permissions. Lifecycle rules control cost, including noncurrent versions and abandoned uploads. Replication with delete-marker replication gives DR without copying permanent deletes. Public content goes through CloudFront with OAC, never a public bucket."*

---

<a id="task-2"></a>
## Task 2 — Route 53: Hosted Zones, Records, Health Checks & Routing Policies

**Level:** 🟡 · **Time:** 3 h · **💲 Cost:** ~$0.70 per sitting (hosted zone $0.50/month, free if deleted within 12 h; health checks prorated; 2 × `t3.micro` + public IPv4 for ~3 h), plus the domain on Track A, Option 1 · **Services:** Route 53, ACM, EC2, CloudWatch, SNS
**Read first:** [AWS_Route53_S3_DevOps_MasterGuide.md](./AWS_Route53_S3_DevOps_MasterGuide.md), Route 53 §1.1–1.20 (especially §1.4–1.7 zones, records, TTL and alias; §1.8–1.12 routing policies, health checks and failover) and §3.1

🏢 **Real-world context:** DNS is the front door of every system, and one of the first things to check in an outage ("it's always DNS"). DevOps engineers do these jobs regularly:
- create records for new services
- shift traffic gradually with weighted records (blue/green, canary)
- build failover to a static maintenance page
- validate TLS certificates through DNS
- debug "I changed the record but users still see the old server" (caching)

🎯 **Goal:** By the end you will have:
- a hosted zone (public on Track A, private on Track B), and you'll understand NS, SOA and delegation
- A, CNAME and TXT records, plus proof of why the zone apex can't be a CNAME
- watched TTL caching with `dig`
- health checks with a CloudWatch alarm that emails you
- weighted (canary), failover and multivalue routing, and watched failover happen
- *(Track A)* geolocation and latency routing, tested with the console's **Test record** tool
- an ACM certificate ready for Task 3's HTTPS listener

> 📌 **In this task:**
> - `<ZONE>` means `<DOMAIN>` on Track A and `lab2.internal` on Track B.
> - **Your test shell** is **CloudShell** on Track A. On Track B it's a **Session Manager** session on `lab2-web-a` (EC2 → instance → **Connect** → **Session Manager**), because a private zone answers only inside its VPC.
> - In the test shell, install `dig` once with `sudo dnf install -y bind-utils`.

### 🖥️ Part A — Launch the two web servers (reused in Tasks 3, 5 and 6)

1. EC2 → **Launch templates** → `lab2-web-lt` → **Actions** → **Launch instance from template**:
   - **Subnet:** the **public** subnet in the first AZ.
   - **Resource tags:** `Name` = `lab2-web-a`.
   - **Launch instance**.

   Repeat for **`lab2-web-b`** in the public subnet of the **second** AZ.
2. After 2–3 minutes, copy each instance's **Public IPv4 address** and **Private IPv4 address** into your notes. Open `http://<public-ip>` → *lab2 WEB v1 … i-… in us-east-1a*. Also open `/health` → `OK`.
   > 👀 Public IPs change when an instance is stopped and started. Records that point at raw IPs are fragile. Task 3 fixes that properly by putting a load balancer in front.

### 🖥️ Part B — The hosted zone and delegation

3. **Track A:** Route 53 → **Hosted zones** → open `<DOMAIN>`.
   - It already contains an **NS** record (4 name servers) and an **SOA** record.
   - Compare the NS values with what the parent zone delegates to. For a registered domain, check **Registered domains** → your domain → **Name servers**. For a delegated subdomain, check the NS record you created at your registrar.
   - In CloudShell, run `dig NS <DOMAIN> +short` → the same 4 servers.
   - Run `dig +trace <DOMAIN> | tail -20` → follow the chain: root servers → TLD servers → Route 53.
   > 👀 Delete and recreate a hosted zone and it gets **new** name servers. Until the parent's NS record is updated, the whole domain is dead. This is a classic self-inflicted outage.
4. **Track B:** Route 53 → **Hosted zones** → **Create hosted zone**:
   - **Name** `lab2.internal` · **Private hosted zone**.
   - **Region** `<REGION>` · **VPC** `lab2-vpc`.
   - **Create**.

   It also has NS and SOA records, but nothing on the internet can see them. Resolution works only inside `lab2-vpc` because of the VPC association, plus *DNS resolution* and *DNS hostnames*, which you enabled in F0.

### 🖥️ Part C — Basic records, TTL and the apex rule

5. In your zone → **Create record**:
   - `web-a` · **A** → web-a's **public** IP (Track A) or **private** IP (Track B) · **TTL** `60` · **Simple routing** → **Create records**.
   - Do the same for `web-b`.
6. Create two more records:
   - `old-site` · **CNAME** → `web-a.<ZONE>`.
   - `_lab2-owner` · **TXT** → `"owner=<your-name>"`. TXT values need the quotes.
7. In the test shell, run:

   ```bash
   dig web-a.<ZONE> +noall +answer      # A record + remaining TTL
   dig old-site.<ZONE> +noall +answer   # CNAME, then the A record it points to
   dig TXT _lab2-owner.<ZONE> +short
   ```

8. **TTL caching (Track A):** run `dig web-a.<DOMAIN> +noall +answer` three times, 10 seconds apart. The TTL **counts down**, because CloudShell's resolver is caching the answer. Now ask Route 53 directly:

   ```bash
   NS1=$(dig NS <DOMAIN> +short | head -1)
   dig @$NS1 web-a.<DOMAIN> +noall +answer +comments | grep -E "flags|IN"
   ```

   The authoritative server always returns the full `60` and sets the `aa` (authoritative answer) flag.
9. 🧪 **The apex rule:** create a record with an **empty name** (the zone apex), type **CNAME**, value `web-a.<ZONE>` → ❌ *"RRSet of type CNAME with DNS name … is not permitted at apex"*. DNS forbids a CNAME next to the apex's NS and SOA records. Route 53's answer is the **alias record** (Task 3).

### 🖥️ Part D — Health checks with alarms

10. Route 53 → **Health checks** → **Create health check**:
    - **Name** `lab2-hc-web-a` · **Endpoint** · **Specify endpoint by:** *IP address*.
    - **HTTP** · web-a's **public** IP · port **80** · path `/health`.
    - **Advanced:** request interval *Standard (30 s)*, failure threshold **3**.
    - Next → **Create alarm:** *Yes* → **Existing SNS topic** → `lab2-alerts` → **Create health check**.
    > 💡 Route 53 publishes health-check metrics only in **us-east-1**, so the alarm and its SNS topic must be there. If your `<REGION>` isn't `us-east-1`, create a `lab2-alerts` topic in us-east-1 too.
11. Repeat for **`lab2-hc-web-b`**. Use the public IP on Track B as well. The health checkers live **on the internet**, so they can't reach private IPs.
12. After about a minute, both show **Healthy**. Open one → the **Health checkers** tab lists checkers in many Regions and the last response each one got. The **Monitoring** tab graphs `HealthCheckStatus`.

### 🖥️ Part E — Routing policies: weighted, failover, multivalue

13. **Weighted (a 90/10 canary).** **Create record** `app` · **A**:
    - **Routing policy:** *Weighted* · value web-a's IP · **Weight** `90` · **Health check** `lab2-hc-web-a` · **Record ID** `blue` · **TTL** `1`.
    - **Add another record:** `app` · A · weighted · web-b's IP · **Weight** `10` · health check `lab2-hc-web-b` · **Record ID** `green` · TTL `1`.
    - **Create records**.
14. Count the answers:

    ```bash
    # Track A: ask the authoritative server directly (no caching)
    for i in $(seq 1 40); do dig @$NS1 app.<DOMAIN> +short; done | sort | uniq -c
    # Track B: ask the VPC resolver (TTL 1 keeps caching out of the way)
    for i in $(seq 1 40); do dig app.lab2.internal +short; sleep 1; done | sort | uniq -c
    ```

    You should see roughly 36 / 4. Weights are **relative**: 90/10 is the same as 9/1.
15. Make web-b fail. Open a Session Manager shell on **web-b** and run `sudo systemctl stop httpd`.
    - After about 90 seconds, `lab2-hc-web-b` turns **Unhealthy**, and an alarm email arrives a minute or two later.
    - Rerun the loop → **only web-a** answers.
    - Run `sudo systemctl start httpd` → it recovers by itself.
16. **Failover to a maintenance page.** Set up the secondary target first:
    - **Track A:** in S3, create bucket **`status.<DOMAIN>`**. The name must match the record name exactly.
      - Turn Block Public Access off and enable **static website hosting**.
      - Upload an `index.html` containing `<h1>Maintenance - back soon</h1>`.
      - Add the public-read bucket policy from Task 1, step 26.
    - **Track B:** the secondary is simply web-b.

    Then create the records:
    - **Primary:** `status` · A · *Failover* · **Primary** · web-a's IP · health check `lab2-hc-web-a` · Record ID `primary`.
    - **Secondary:** `status` · A · *Failover* · **Secondary**. **Track A:** turn on **Alias** → *Alias to S3 website endpoint* → your Region → the `status.<DOMAIN>` endpoint. **Track B:** web-b's IP. Record ID `secondary`.
17. Stop httpd on **web-a** → wait until `lab2-hc-web-a` is **Unhealthy**.
    - `dig status.<ZONE> +short` → now returns the secondary.
    - **Track A:** a browser shows `http://status.<DOMAIN>` → the maintenance page.
    - Start httpd → traffic **fails back** automatically.
18. **Multivalue answer.** Create two `mv` records · A · *Multivalue answer*:
    - web-a's IP with `lab2-hc-web-a` · Record ID `mv-a`.
    - web-b's IP with `lab2-hc-web-b` · Record ID `mv-b`.

    `dig mv.<ZONE> +short` returns **both** IPs. Stop httpd on one server → after the health check fails, only the healthy IP is returned. Start httpd again.
    > 💡 Multivalue is "simple routing with health checks". It returns up to 8 healthy IPs and lets the client choose. It's **not** a load balancer: no connection draining, no TLS, and clients cache the IPs.

### 🖥️ Part F — Geolocation and latency routing (Track A)

19. Find your laptop's public IP by opening `https://checkip.amazonaws.com` in a browser. Get CloudShell's IP with `curl -s https://checkip.amazonaws.com`.
20. **Geolocation:** create two `geo` records · A · *Geolocation*:
    - **Location:** *your country* → web-a's IP · Record ID `geo-home`.
    - **Location:** *Default* → web-b's IP · Record ID `geo-default`.
21. **Latency:** create two `lat` records · A · *Latency*:
    - **Region** `us-east-1` → web-a's IP · Record ID `lat-use1`.
    - **Region** `ap-south-1` → web-b's IP · Record ID `lat-aps1`.

    Web-b doesn't really live in Mumbai. Latency routing trusts the **Region you assign**, not where the IP actually is.
22. Hosted zone → **Test record** → record name `geo`, type A → **EDNS0 client subnet IP:** your laptop's IP → **Get response** → web-a. Repeat with CloudShell's IP → web-b (Default). Do the same for `lat`.
    > 👀 Without a **Default** location, users from unlisted countries get **no answer** (NOERROR with an empty answer section). Always add a Default record.

### 🖥️ Part G — An ACM certificate for Task 3

23. **Track A:** **Certificate Manager** in `<REGION>` (it must be the same Region as the load balancer):
    - **Request** → **Request a public certificate**.
    - **Fully qualified domain name:** `<DOMAIN>` → **Add another name to this certificate** → `*.<DOMAIN>`.
    - **DNS validation** · **RSA 2048** → **Request**.
    - Open the certificate → **Create records in Route 53** → **Create records**.
    - Within a few minutes, the status goes from *Pending validation* to **Issued**.

    Find the new `_….<DOMAIN>` **CNAME** in your zone and **never delete it** while the certificate is in use: ACM uses it to **auto-renew**.
24. **Track B:** in CloudShell, create a self-signed certificate:

    ```bash
    openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
      -keyout lab2.key -out lab2.crt \
      -subj "/CN=www.lab2.internal" \
      -addext "subjectAltName=DNS:www.lab2.internal,DNS:*.lab2.internal"
    cat lab2.crt; cat lab2.key
    ```

    Then **Certificate Manager** → **Import a certificate** → paste the **certificate body** and the **private key** → **Import**. Delete `lab2.key` from CloudShell afterwards. Imported certificates **don't auto-renew**; ACM only warns you before they expire.

### 🧪 Part H — Break-it experiments

25. **DNS fails open:** in `lab2-sg-web`, temporarily **remove** the `HTTP 80 from 0.0.0.0/0` rule.
    - After about 2 minutes, **both** health checks are unhealthy.
    - Rerun the `app` loop from step 14 → Route 53 **still returns both IPs**. When every record in a group is unhealthy, Route 53 answers as if they were all healthy, because some answer beats none.
    - **Restore the rule.**
26. **Stale answers:** change `web-a`'s TTL to `300` and its value to web-b's IP, then immediately query it through a caching resolver (CloudShell on Track A). The old IP can stick for up to 5 minutes. Put the record back.
    > 💡 Real migrations: **lower the TTL a day ahead**, make the change, then raise the TTL again.
27. *(Optional, Track A or B)* **Resolver query logging:** Route 53 → **Resolver** → **Query logging** → **Configure query logging**:
    - **Destination:** a new CloudWatch log group `/lab2/dns`.
    - **VPC:** `lab2-vpc`.

    Run some `dig` commands from web-a, then look in the log group: every DNS query from the VPC is there, which helps a lot during security investigations. **Delete the configuration** afterwards (it's billed per GB).

### ✅ Success criteria

- [ ] You can explain NS, SOA and delegation, and you saw the `aa` flag (Track A) or private-zone resolution (Track B)
- [ ] A, CNAME and TXT records resolve, and the apex CNAME was rejected
- [ ] Two health checks are Healthy, and an alarm email arrived when web-b failed
- [ ] The weighted split was about 90/10, and an unhealthy record dropped out
- [ ] The failover record switched to the secondary and failed back
- [ ] The multivalue record returned only healthy IPs
- [ ] *(Track A)* The Test record tool showed different geolocation and latency answers for different client IPs
- [ ] An ACM certificate is **Issued** (Track A) or imported (Track B)
- [ ] You watched DNS fail open when every record was unhealthy

<details><summary>💡 Hints</summary>

- *"`dig` returns nothing on Track B"* → are you running it **inside** the VPC (Session Manager on web-a)? Is the zone associated with `lab2-vpc`? Are *DNS resolution* and *DNS hostnames* both enabled on the VPC?
- *"The health check is unhealthy but the site works in my browser"* → check: health checkers come from public AWS IP ranges, so the SG must allow them; the path must be exactly `/health`; the IP must be the current **public** IP, which changes after a stop/start.
- *"No alarm email"* → the alarm must be in **us-east-1**, and its SNS subscription must be **Confirmed**.
- *"The S3 alias doesn't appear for the secondary record"* → the bucket name must match the record name exactly (`status.<DOMAIN>`), and website hosting must be enabled.
- *"ACM is stuck on Pending validation"* → is the validation CNAME in the **same** public zone that the internet actually resolves? Check delegation with `dig NS <DOMAIN>`.
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **Alias vs CNAME?**
   - **Alias** is a Route 53 feature. It works at the zone apex and answers with the target's IPs directly. Queries to AWS targets are free. It inherits the target's TTL and can **evaluate target health**.
   - **CNAME** is standard DNS. It's not allowed at the apex, adds an extra lookup, and its queries are billed.
2. **Why did the TTL count down through CloudShell but not from the name server?** Caching resolvers count down. Authoritative servers always return the configured TTL. So after a change, users can see the old answer for up to the **old** TTL.
3. **Why did the weighted record return both IPs when both were unhealthy?** Route 53 **fails open**: if every record in a group is unhealthy, it treats them all as healthy. An ALB does the same with targets (Task 3).
4. **Why must health-check alarms live in us-east-1?** Route 53 is a global service, and its health-check metrics are published only in us-east-1.
5. **How do you health-check something private, like an internal ALB or RDS?** Route 53 health checkers are on the internet. Use a health check that monitors a **CloudWatch alarm** (for example on `HealthyHostCount`), or a **calculated** health check that combines other checks.
6. **When would you pick each routing policy?**
   - **Weighted:** canaries and blue/green.
   - **Failover:** active-passive DR.
   - **Latency:** multi-Region active-active.
   - **Geolocation:** compliance or localisation.
   - **Multivalue:** cheap client-side spreading across healthy IPs.
   - **Simple:** one target.
7. **Why must the S3 failover bucket be named `status.<DOMAIN>`?** The S3 website endpoint chooses the bucket from the HTTP **Host header**, so the bucket name must equal the hostname.
8. **Why use DNS validation for ACM rather than email?** As long as the CNAME exists, ACM renews automatically with no human involved. It also works for wildcards. Email validation needs someone to click a link every year.
</details>

🧹 **Cleanup:**
- **Delete now:**
  - Both health checks and their CloudWatch alarms (in us-east-1). Task 3 tightens the web SG, so they'd go unhealthy anyway.
  - The `web-a`, `web-b`, `old-site`, `_lab2-owner`, `app`, `status`, `mv`, `geo` and `lat` records.
  - The `status.<DOMAIN>` bucket.
  - Any Resolver query-logging configuration.
- **Keep:**
  - `lab2-web-a` and `lab2-web-b`. Stop them if you're pausing; Tasks 3, 5 and 6 reuse them.
  - The hosted zone.
  - The ACM certificate and its validation CNAME (Task 3; the capstone reuses the Track A wildcard).

🎤 **Interview takeaway:** *"I use alias records for AWS targets and the zone apex, lower TTLs before changes, and attach health checks so weighted, failover and multivalue records drop unhealthy endpoints automatically. I remember that DNS fails open when everything is unhealthy and that clients cache answers for the TTL. Certificates come from ACM with DNS validation, so they renew themselves."*

---

<a id="task-3"></a>
## Task 3 — Elastic Load Balancing: ALB Rules, Canary, HTTPS, Access Logs & NLB

**Level:** 🟡→🔴 · **Time:** 3 h · **💲 Cost:** ~$0.30 per sitting (ALB ≈ $0.0225/h + capacity units; NLB for ~30 min; 2 × `t3.micro`) · **Services:** ELB (ALB, NLB), EC2, ACM, Route 53, S3
**Read first:** [ALB_NLB_AutoScaling_Mastery.md](./ALB_NLB_AutoScaling_Mastery.md) §5–8 (ELB family, target groups, listeners, health checks, ALB, NLB), §11–12 (TLS, HTTPS and advanced routing) and §24 (troubleshooting)

🏢 **Real-world context:** Every production web app sits behind a load balancer. Engineers use it to:
- route `/api` to one service and `/` to another
- run canary releases by shifting 10% of traffic
- terminate TLS with ACM and redirect HTTP to HTTPS
- turn on access logs for audits
- debug 502/503/504 errors at 3 a.m. (the most frequent job)

🎯 **Goal:** By the end you will have:
- an internet-facing ALB in front of web servers that **only** the ALB can reach
- two target groups on the same instances (web on port 80, API on port 8080) with path-based routing
- header-based routing, a fixed response and a redirect rule
- a weighted blue/green canary with stickiness
- HTTPS with your ACM certificate, an HTTP→HTTPS redirect and a Route 53 **alias** record
- ALB access logs in S3, read and understood
- an NLB with static IPs and client-IP preservation, compared with the ALB's `X-Forwarded-For`
- reproduced and explained **502, 503 and 504**

> ▶️ Start `lab2-web-a` and `lab2-web-b` if they're stopped.

### 🖥️ Part A — Security group chaining

1. EC2 → **Security groups** → **Create security group** `lab2-sg-alb` in `lab2-vpc` with two inbound rules: **HTTP 80** and **HTTPS 443**, both from `0.0.0.0/0`.
2. Edit **`lab2-sg-web`** inbound rules:
   - **Delete** `HTTP 80 from 0.0.0.0/0`.
   - Add **HTTP 80**, source = the **`lab2-sg-alb`** security group.
   - Add **Custom TCP 8080**, source = `lab2-sg-alb`.

   Now `http://<web-a public IP>` **times out**: the instances accept traffic only from the load balancer.

### 🖥️ Part B — Two target groups on the same instances

3. EC2 → **Target groups** → **Create target group**:
   - **Instances** · name `lab2-tg-web` · **HTTP 80** · VPC `lab2-vpc`.
   - **Health check path** `/health`.
   - **Advanced:** healthy threshold **2**, unhealthy threshold **2**, interval **10** s, timeout **5** s, success codes `200`.
   - Next → select web-a and web-b → **Include as pending below** → **Create target group**.
4. Create **`lab2-tg-api`** the same way, but with **HTTP 8080** and health check path `/health`. Register both instances on port **8080**.
   > 👀 A target group is *targets + port + health check*. The same two instances now back two different "services".

### 🖥️ Part C — The ALB and listener rules

5. EC2 → **Load balancers** → **Create load balancer** → **Application Load Balancer**:
   - Name `lab2-alb` · **Internet-facing** · **IPv4** · VPC `lab2-vpc`.
   - **Mappings:** both AZs, using the **public** subnets.
   - **Security groups:** remove *default* and add `lab2-sg-alb`.
   - **Listener** HTTP:80 → forward to `lab2-tg-web`.
   - **Create load balancer**.

   It takes about 3 minutes to become **Active**.
6. Copy the ALB **DNS name**. Open `http://<ALB_DNS>` and refresh several times → the instance ID and AZ alternate. The **Resource map** tab draws listener → rules → target groups → targets, with each target's health.
7. **Listeners and rules** → select **HTTP:80** → **Manage rules** → **Add rule**, three times:

   | Name | Priority | Condition | Action |
   |---|---|---|---|
   | `api` | 10 | **Path** `/api/*` | Forward to `lab2-tg-api` |
   | `block-admin` | 20 | **Path** `/admin*` | **Return fixed response** `403`, `text/plain`, body `Admin is not exposed` |
   | `docs` | 30 | **Path** `/docs` | **Redirect to URL** `https://docs.aws.amazon.com/elasticloadbalancing/`, status `301` |

8. Test everything from **CloudShell**:

   ```bash
   ALB=<ALB_DNS>
   curl -s  http://$ALB/                     # web page (port 80 target group)
   curl -s  http://$ALB/api/                 # JSON from port 8080
   curl -si http://$ALB/admin | head -1      # 403 written by the ALB itself
   curl -sI http://$ALB/docs | grep -iE "^HTTP|^location"   # 301 + Location
   ```

   > 👀 Rules are evaluated in **priority order** (lowest number first), and the **default rule** runs last. Only the API rule reaches port 8080.

### 🖥️ Part D — Weighted blue/green canary, stickiness and header routing

9. Make web-b look like a new release. In a **Session Manager** shell on web-b, run:

   ```bash
   sudo sed -i 's/blue/green/; s/v1/v2/' /var/www/html/index.html
   ```

10. Create two more target groups, both **HTTP 80** with health check path `/health`:
    - `lab2-tg-blue`, with **web-a only** registered.
    - `lab2-tg-green`, with **web-b only** registered.
11. **HTTP:80** listener → edit the **default action** → **Forward to target groups** → `lab2-tg-blue` weight **90** → **Add target group** `lab2-tg-green` weight **10** → **Save**. Then count versions in CloudShell:

    ```bash
    for i in $(seq 1 50); do curl -s http://$ALB/ | grep -o "v[12]"; done | sort | uniq -c
    ```

    You should see about 45 × `v1` and 5 × `v2`. Change the weights to **50/50**, then **0/100**, and rerun each time. That's a complete blue/green cutover, **effective immediately** because there's no DNS TTL involved.
12. **Stickiness:** set the weights to 50/50 → turn on **Target group stickiness** for 5 minutes → **Save**. Then:

    ```bash
    curl -s -c jar.txt http://$ALB/ | grep -o "v[12]"                                   # get a cookie
    for i in $(seq 1 10); do curl -s -b jar.txt http://$ALB/ | grep -o "v[12]"; done | uniq -c
    grep -o "AWSALB[A-Z]*" jar.txt | sort -u
    ```

    With the cookie, the same version answers every time. Without it, versions are mixed. Turn stickiness off again.
13. **Header routing:** add a rule `canary` with priority **5**:
    - Condition **HTTP header** `X-Canary` = `true` → forward to `lab2-tg-green`.
    - Test it: `curl -s -H "X-Canary: true" http://$ALB/ | grep -o "v[12]"` → always `v2`. Testers can reach green before any real user does.

    Finally, set the default action back to **forward to `lab2-tg-web`** only.

### 🖥️ Part E — HTTPS, redirect and an alias record

14. **Listeners** → **Add listener** → **HTTPS:443**:
    - **Default action:** forward to `lab2-tg-web`.
    - **Security policy:** keep the recommended one.
    - **Default SSL/TLS certificate:** *From ACM* → your Task 2 certificate.
    - **Add**.

    Rules belong to a listener, so add an **`api`** rule here too: path `/api/*` → `lab2-tg-api`.
15. Turn port 80 into a pure redirect:
    - On **HTTP:80**, delete the `api`, `block-admin`, `docs` and `canary` rules.
    - Edit the default action → **Redirect to URL** → **HTTPS**, port **443**, status **301**. Keep the default host, path and query (`#{host}`, `#{path}`, `#{query}`).
16. **Alias record:**
    - **Track A:** zone `<DOMAIN>` → **Create record** `www` · **A** → **Alias** on → *Alias to Application and Classic Load Balancer* → `<REGION>` → `dualstack.lab2-alb-…` → **Evaluate target health** on → **Create**. Open `http://www.<DOMAIN>` → you land on **https://** with a 🔒 trusted certificate.
    - **Track B:** zone `lab2.internal` → `www` · A · Alias → the same ALB. From a Session Manager shell on web-a, run `curl -sI http://www.lab2.internal | grep -i location` and `curl -sk https://www.lab2.internal/api/`. You need `-k` because the certificate is self-signed.
17. Inspect the certificate the ALB presents. Track A, in CloudShell:

    ```bash
    openssl s_client -connect www.<DOMAIN>:443 -servername www.<DOMAIN> </dev/null 2>/dev/null \
      | openssl x509 -noout -subject -issuer -dates
    ```

    > 💡 TLS **terminates at the ALB**. The instances still speak plain HTTP, and the ALB tells them about the original request with the `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Port` headers.

### 🖥️ Part F — Access logs

18. Create bucket `lab2-alb-logs-<SUFFIX>` in `<REGION>` → Block Public Access **on** → **Default encryption: SSE-S3**. ALB access logs support only SSE-S3. Then add this **bucket policy**:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "AllowAlbLogDelivery",
          "Effect": "Allow",
          "Principal": { "Service": "logdelivery.elasticloadbalancing.amazonaws.com" },
          "Action": "s3:PutObject",
          "Resource": "arn:aws:s3:::lab2-alb-logs-<SUFFIX>/alb/AWSLogs/<ACCOUNT_ID>/*"
        }
      ]
    }
    ```

19. `lab2-alb` → **Attributes** → **Edit** → **Monitoring** → **Access logs** ✅ → S3 URI `s3://lab2-alb-logs-<SUFFIX>/alb` → **Save changes**. ELB proves it can write by dropping an `ELBAccessLogTestFile` into the bucket.
20. Generate traffic with a mix of good and bad paths:

    ```bash
    for i in $(seq 1 30); do curl -sk -o /dev/null https://$ALB/; curl -sk -o /dev/null https://$ALB/api/; curl -sk -o /dev/null https://$ALB/nope; done
    ```

    Logs arrive about every **5 minutes** under `alb/AWSLogs/<ACCOUNT_ID>/elasticloadbalancing/<REGION>/YYYY/MM/DD/`. To read one, either download a `.log.gz` and open it with 7-Zip, or in CloudShell run `aws s3 cp s3://lab2-alb-logs-<SUFFIX>/alb/ ./alb --recursive` and then `zcat $(find alb -name "*.gz" | head -1) | head -3`. Find these fields:
    - the client IP
    - `request_processing_time`, `target_processing_time` and `response_processing_time`
    - **`elb_status_code` vs `target_status_code`**
    - the `"request"` line
    - `target_group_arn`
    - `trace_id` (`Root=1-…`)
    - `matched_rule_priority`
    > 👀 The two status codes tell you **who** produced an error: the ALB itself, or your application. A time of `-1` means the target never answered.

### 🖥️ Part G — The NLB: static IPs and the client's real IP

21. Create the NLB's pieces:
    - Security group `lab2-sg-nlb` with inbound **TCP 80 from 0.0.0.0/0**.
    - In `lab2-sg-web`, add **HTTP 80** from source `lab2-sg-nlb`.
    - Target group `lab2-tg-nlb`: **Instances** · **TCP 80** · health check **HTTP** `/health` · register both instances.
22. **Create load balancer** → **Network Load Balancer**:
    - `lab2-nlb` · Internet-facing · both **public** subnets.
    - **Security group:** `lab2-sg-nlb`. It can only be attached at creation time.
    - **Listener** TCP 80 → `lab2-tg-nlb` → **Create**.

    Wait until it's **Active** and both targets are healthy.
23. Compare the two load balancers in CloudShell:

    ```bash
    NLB=<NLB_DNS>
    for i in 1 2 3; do curl -s http://$NLB/ | head -1; done
    dig +short $NLB      # one static IP per AZ, for the NLB's whole life
    dig +short $ALB      # ALB IPs can change as it scales, so always use DNS/alias for an ALB
    curl -s https://checkip.amazonaws.com    # CloudShell's public IP
    ```

    Then, in a Session Manager shell on web-a, run `sudo tail -5 /var/log/httpd/access_log`:
    - Requests through the **NLB** show **CloudShell's real public IP**, because the client IP is preserved.
    - Requests through the **ALB** show a **10.20.x.x** address: the ALB node. The ALB is a proxy. The real client IP travels in the `X-Forwarded-For` header, which the default Apache log format doesn't print.
24. Delete **`lab2-nlb`**, `lab2-tg-nlb`, the NLB rule in `lab2-sg-web`, and `lab2-sg-nlb`.

### 🧪 Part H — Break-it experiments: the 5xx family

Watch each failure from CloudShell with `curl -sk -o /dev/null -w "%{http_code}\n" https://$ALB/`, or `/api/` for the API.

25. **503:** **deregister both** targets from `lab2-tg-api` → `/api/` returns **503**: the target group has **no registered targets**. Register them again.
26. **502 and fail-open:**
    - Stop httpd on **web-b only** (`sudo systemctl stop httpd`). After a few 502s while the health check catches up, the ALB sends everything to web-a: **no errors**.
    - Now stop httpd on **web-a too**. Both targets turn unhealthy, yet the ALB **keeps sending traffic to them** (fail-open). They refuse the connection, so you get **502**.
    - Start httpd on both.
27. **504:** in `lab2-sg-web`, delete the inbound rules whose source is `lab2-sg-alb`. Connections are now silently dropped, so after about 10 seconds the ALB gives up with **504**. Restore the rules.
28. **Connection draining:** `lab2-tg-web` → **Attributes** → set **Deregistration delay** to **30** s → deregister web-b → it shows **Draining** for 30 s, then disappears. In-flight requests get time to finish. Register it again.

### ✅ Success criteria

- [ ] Web instances are reachable **only** through the load balancer (SG source = ALB SG)
- [ ] Path, header, fixed-response and redirect rules all behaved as predicted
- [ ] Weighted target groups shifted traffic 90/10 → 50/50 → 0/100, and stickiness pinned a client
- [ ] `http://` redirects to `https://`, the certificate comes from ACM, and `www` is an alias record
- [ ] You read an access log line and can explain `elb_status_code` vs `target_status_code`
- [ ] You showed the NLB's static IPs and client-IP preservation
- [ ] You reproduced 502, 503 and 504 and can explain each one

<details><summary>💡 Hints</summary>

- *"Targets are unhealthy"* → check:
  - `lab2-sg-web` must allow the port (80 **and** 8080) **from `lab2-sg-alb`**.
  - The health check path must be `/health`.
  - httpd must be running: `systemctl status httpd`.
  - The target group's **Health status details** column often names the problem (`Health checks failed with these codes: [404]`, `Request timed out`).
- *"`/api/` returns 404"* → the rule's path must be `/api/*`. The 404 here is Apache's: the API vhost serves `/api/index.html` from `/var/www/api/api/`.
- *"The access logs setting won't save (Access Denied)"* → check the `Resource` path: it must be `bucket/prefix/AWSLogs/<ACCOUNT_ID>/*`, and the prefix must match. The bucket must use **SSE-S3**. Some older Regions also accept a legacy policy that names the ELB account ID; see the ELB docs page *"Enable access logs for your Application Load Balancer"*.
- *"The HTTPS listener has no certificate to pick"* → the certificate must be in the **same Region** as the ALB and **Issued** (or imported).
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **ALB vs NLB vs GWLB?**
   - **ALB:** layer 7 (HTTP/HTTPS/gRPC). Routes by path, host and header; integrates with WAF and authentication.
   - **NLB:** layer 4 (TCP/UDP/TLS). Static or Elastic IPs, very high throughput, client-IP preservation, PrivateLink.
   - **GWLB:** layer 3. Places inline security appliances such as firewalls in the traffic path.
2. **502 vs 503 vs 504?**
   - **503:** no registered targets.
   - **502:** the target refused or broke the connection, or sent a malformed response.
   - **504:** the target didn't accept the connection or didn't answer within the timeout.

   Always split `HTTPCode_ELB_5XX_Count` from `HTTPCode_Target_5XX_Count`. A 500 written by your app is a **target** 5xx.
3. **Why is a weighted target-group canary better than weighted DNS inside one Region?** It takes effect instantly with no TTL caching, works per request, can combine with header rules and stickiness, and is easy to roll back. Weighted DNS is for shifting traffic **between** load balancers or Regions.
4. **Why use the ALB's security group as the source rather than a CIDR?** ALB nodes change IPs as the ALB scales. An SG reference follows them automatically and allows nothing else.
5. **What is fail-open, and why does the ALB do it?** If every target in a group is unhealthy, the ALB routes to all of them anyway. It assumes the health check is more likely wrong than every server being dead.
6. **How does the app know the client used HTTPS and what the client's IP was?** From `X-Forwarded-Proto` and `X-Forwarded-For`. For encryption all the way to the instance, use an HTTPS target group: the ALB re-encrypts the traffic, but it doesn't validate the target's certificate.
7. **The ALB has no static IP. A partner insists on allow-listing IPs. What do you do?** Put **AWS Global Accelerator** in front of the ALB (2 static anycast IPs), or an **NLB with Elastic IPs** that forwards to the ALB as a target.
8. **What does the deregistration delay protect, and when do you change it?** It protects in-flight requests while a target leaves the group. Lower it (10–30 s) for fast deployments of short requests. Raise it for long uploads or downloads.
</details>

🧹 **Cleanup:**
- **Delete now:**
  - The NLB, `lab2-tg-nlb` and `lab2-sg-nlb`, if you haven't already.
  - `lab2-tg-blue` and `lab2-tg-green`.
  - Undo the change on web-b: `sudo sed -i 's/green/blue/; s/v2/v1/' /var/www/html/index.html`.
- **Keep for Task 6:** `lab2-alb` (HTTPS + redirect), `lab2-tg-web`, `lab2-tg-api`, the log bucket, the `www` alias and both instances.
- ⚠️ An idle ALB still costs ~$0.55/day. If you won't reach Task 6 within ~3 days, **delete the ALB** and the `www` record now. Task 6 tells you how to recreate them quickly.

🎤 **Interview takeaway:** *"An ALB is layer 7: listener rules route by path, host or header, weighted target groups give instant canaries without DNS caching, and ACM certificates terminate TLS behind an HTTP-to-HTTPS redirect. Targets accept traffic only from the ALB's security group. For any 5xx, I first separate ELB codes from target codes: 503 means no targets, 502 means the target refused or broke the connection, 504 means it never answered in time. For static IPs or raw TCP I use an NLB, which also preserves the client IP."*

---

<a id="task-4"></a>
## Task 4 — RDS PostgreSQL: Private Database, Multi-AZ Failover, Replicas, Backups & PITR

**Level:** 🟡→🔴 · **Time:** 3.5 h · **💲 Cost:** ~$0.30–0.60 per sitting (`db.t4g.micro` ≈ $0.016/h, **×2 while Multi-AZ**; a replica and a restored copy for ~30 min each; storage) · **Services:** RDS, VPC, Secrets Manager (RDS-managed master password), CloudShell VPC environment, SNS, CloudWatch Logs
**Read first:** [AWS-RDS-DisasterRecovery-DevOps-Guide.md](./AWS-RDS-DisasterRecovery-DevOps-Guide.md) §4–14 (fundamentals, networking, create, connect, Multi-AZ, replicas, backups, PITR, encryption and parameter groups, monitoring, maintenance) and §34 (troubleshooting). *The guide's examples use MySQL. This task uses PostgreSQL: the RDS console steps are the same, and only the client and SQL differ.*

🏢 **Real-world context:** Nearly every app needs a relational database, and on AWS that usually means RDS. AWS runs the database engine; the DevOps engineer owns the boring but critical parts:
- private networking and encryption
- backups that **actually restore**
- failover drills and read scaling
- parameter changes without surprise reboots
- alerts when something happens

🎯 **Goal:** By the end you will have:
- a private, encrypted PostgreSQL instance that only a "client" security group can reach
- a master password managed by RDS in Secrets Manager, which no human needs to know
- connected with `psql` over TLS from **CloudShell running inside your VPC**
- measured a real **Multi-AZ failover** with a probe loop
- hit a documented limitation (RDS-managed passwords vs read replicas), worked around it, then created, tested and **promoted** a read replica
- recovered from a "bad `DELETE`" with **point-in-time restore**
- seen dynamic vs static parameters, database logs and event notifications

### 🖥️ Part A — Network, subnet group and parameter group

1. EC2 → **Security groups** → create two groups in `lab2-vpc`:
   - `lab2-sg-dbclient` with **no inbound rules**. It's a badge that clients wear.
   - `lab2-sg-db` with inbound **PostgreSQL 5432** from source **`lab2-sg-dbclient`**.
2. RDS → **Subnet groups** → **Create DB subnet group** → `lab2-db-subnets` → VPC `lab2-vpc` → both AZs → only the two **private** subnets (`10.20.10.0/24`, `10.20.11.0/24`) → **Create**.
3. RDS → **Parameter groups** → **Create parameter group**:
   - **Engine type:** PostgreSQL · **Family:** `postgres17` · **Type:** DB Parameter Group.
   - **Name:** `lab2-pg-params` → **Create**.

   Open it → **Edit** and set:
   - `log_min_duration_statement` = `500` (log queries slower than 500 ms).
   - `log_connections` = `1`.

   **Save changes**. Notice the **Apply type** column: *dynamic* or *static*.

### 🖥️ Part B — Create the database

4. RDS → **Create database** → **Standard create** (called *Full configuration* in newer consoles) → **PostgreSQL** → latest **17.x** → template **Dev/Test**. Then set:
   - **Availability:** *Single-AZ DB instance* (you'll convert it later).
   - **DB instance identifier:** `lab2-pg` · **Master username:** `postgres` · **Credentials management:** *Managed in AWS Secrets Manager* (default key).
   - **Instance class:** Burstable → `db.t4g.micro` · **Storage:** gp3, 20 GiB, storage autoscaling **off**.
   - **Connectivity:**
     - *Don't connect to an EC2 compute resource*.
     - VPC `lab2-vpc`.
     - Subnet group `lab2-db-subnets`.
     - **Public access: No**.
     - Security group: **`lab2-sg-db`** only (remove *default*).
   - **Monitoring:** *Database Insights – Standard* (includes 7 days of Performance Insights). Leave Enhanced Monitoring off.
   - **Additional configuration:**
     - **Initial database name** `appdb` · parameter group `lab2-pg-params`.
     - Automated backups **7 days** · **Encryption** on (`aws/rds`).
     - **Log exports:** ✅ *PostgreSQL log*.
     - **Deletion protection** ✅.
   - **Create database**. It takes about 10 minutes.
5. **While it creates, set up alerts.** RDS → **Event subscriptions** → **Create event subscription** → `lab2-db-events`:
   - **Target:** ARN of `lab2-alerts`.
   - **Source type:** *Instances* → all instances.
   - **Event categories:** all.

   You'll get emails for the failover, the reboot and other events below.
6. **Also while it creates:** open `lab2-pg` → **Configuration** → **Master credentials ARN** → it links to a secret named `rds!db-…` in Secrets Manager. Its **Rotation** tab shows RDS rotates it **every 7 days**. Task 5 digs into this.

### 🖥️ Part C — Connect from inside the VPC

7. **CloudShell** → **+** → **Create VPC environment**:
   - **Name:** `lab2-vpc-shell` · VPC `lab2-vpc` · a **private** subnet · security group **`lab2-sg-dbclient`**.
   - **Create**. It opens as a separate tab.
   > 💡 A VPC environment has no public IP, and this VPC has no NAT gateway yet, so this shell can't reach the internet or most AWS APIs. It **can** reach anything inside the VPC, and `psql` is pre-installed.
8. Copy the password from Secrets Manager → `rds!db-…` → **Retrieve secret value**. Copy the endpoint from `lab2-pg` → **Connectivity & security**. Then, in the VPC shell:

   ```bash
   export PGHOST=<DB_ENDPOINT> PGPORT=5432 PGUSER=postgres PGDATABASE=appdb PGSSLMODE=require PGCONNECT_TIMEOUT=3
   read -s PGPASSWORD && export PGPASSWORD     # paste the password + Enter (not echoed, not in history)
   psql -c "select version();"
   psql -c "select ssl, version, cipher from pg_stat_ssl where pid = pg_backend_pid();"
   ```

   You should see `ssl = t`, and TLS 1.2 or 1.3.
9. Create some data:

   ```bash
   psql <<'SQL'
   CREATE TABLE orders (id serial PRIMARY KEY, item text NOT NULL, created_at timestamptz DEFAULT now());
   INSERT INTO orders (item) SELECT 'item-' || g FROM generate_series(1, 1000) g;
   SELECT count(*) FROM orders;
   SQL
   ```

10. **Prove it's private.** In the **normal** CloudShell tab (outside the VPC), run:

    ```bash
    getent hosts <DB_ENDPOINT>     # resolves to a private 10.20.x.x address
    timeout 5 bash -c "</dev/tcp/<DB_ENDPOINT>/5432" && echo OPEN || echo "BLOCKED (as expected)"
    ```

### 🖥️ Part D — Multi-AZ failover drill

11. `lab2-pg` → **Modify** → **Availability** → *Multi-AZ DB instance* (create a standby) → **Continue** → **Apply immediately** → **Modify DB instance**. This takes 10–20 minutes without downtime: RDS snapshots the primary and builds a synchronous standby in the other AZ.
12. When the status is **Available**, note **Availability Zone** and **Secondary Zone** on the **Connectivity & security** tab. Start a probe loop in the VPC shell, which opens a **new connection** every second:

    ```bash
    while true; do printf "%s " "$(date +%T)"; psql -tA -c "select inet_server_addr();" 2>&1 | head -1; sleep 1; done
    ```

13. `lab2-pg` → **Actions** → **Reboot** → ✅ **Reboot with failover** → **Confirm**. Watch the loop:
    - Connection errors for roughly **30–120 seconds**.
    - Then success, with a **different server IP**.

    Afterwards, **Ctrl+C** the loop and record the outage length in your notes. The console's AZ and Secondary Zone have swapped, the **Logs & events** tab shows *Multi-AZ instance failover started/completed*, and the email has arrived.
    > 👀 The endpoint **name** never changed: RDS pointed its DNS record at the new primary. Apps must **reconnect** and must **not cache DNS** forever. Old JVM defaults that cached DNS are a classic cause of "the DB failed over but the app didn't".
14. Switch back to **Single-AZ** (Modify → *Single-AZ* → Apply immediately) to halve the cost.

### 🖥️ Part E — Read replica and promotion

15. **Meet a real-world limitation first.** `lab2-pg` → **Actions** → **Create read replica**:
    - Identifier `lab2-pg-replica` · `db.t4g.micro` · the **other** AZ.
    - **Public access: No** · SG `lab2-sg-db`.
    - **Create**.

    ❌ RDS refuses. Depending on the console version, the action is blocked up front, or you get an error like *"Creating read replicas for source instance with engine postgres where ManageMasterUserPassword is enabled is not supported"*.
    > 👀 This is documented: an RDS-managed master password doesn't support read replicas on any engine except SQL Server and Db2, and it doesn't support Blue/Green Deployments either. Teams usually find out on the day they need a replica, so read a feature's limitations before you make it a standard.

    **Work around it** with a self-managed password for the rest of this part:
    - `lab2-pg` → **Modify** → **Settings** → **Credentials management** → *Self managed* (older consoles: untick *Manage master credentials in AWS Secrets Manager*).
    - Enter a new master password: 8–128 printable characters, without `/`, `"` or `@`. Keep it in your password manager.
    - **Continue** → **Apply immediately** → **Modify DB instance**. There's no downtime. RDS **deletes** the `rds!db-…` secret and sets your password.
    - In the VPC shell, run `read -s PGPASSWORD && export PGPASSWORD` again with the new password, then `psql -c "select 1;"`.

    When `lab2-pg` is **Available**, repeat **Create read replica** with the same settings. This time it works. It takes about 10 minutes.
16. Test it from the VPC shell:

    ```bash
    R=<REPLICA_ENDPOINT>
    psql -h $R -c "select pg_is_in_recovery();"                  # t = I am a replica
    psql -h $R -c "select count(*) from orders;"                 # 1000, the data is there
    psql -h $R -c "insert into orders(item) values ('x');"       # ERROR: read-only transaction
    psql -c "insert into orders(item) values ('fresh');" && sleep 1 && psql -h $R -tA -c "select item from orders order by id desc limit 1;"
    ```

    The new row appears on the replica almost immediately (asynchronous replication). The replica's **Monitoring** tab graphs **ReplicaLag**.
17. Replica → **Actions** → **Promote** → **Promote read replica**. It takes about 5 minutes. Then `select pg_is_in_recovery();` returns `f`, and inserts work. It's now an **independent** database. Promotion is a **one-way door**, and it's exactly how you'd cut over to a cross-Region replica during a disaster.
18. **Clean up and switch back:**
    - Delete the promoted `lab2-pg-replica`: **Actions** → **Delete** → no final snapshot → tick the acknowledgement. If deletion protection blocks you, **Modify** to turn it off first.
    - `lab2-pg` → **Modify** → **Settings** → **Credentials management** → *Managed in AWS Secrets Manager* → default key → **Continue** → **Apply immediately**. RDS generates a new password and creates a **new** `rds!db-…` secret with a new ARN. **Configuration** → **Master credentials ARN** now links to it.
    - Copy the new password from that secret into the VPC shell (`read -s PGPASSWORD && export PGPASSWORD`), then `psql -c "select 1;"`.
    > 💡 In production, decide this up front. If you'll need RDS read replicas, keep a self-managed master password in **your own** secret and rotate it with a Lambda function (Task 5 builds exactly that). Password changes on the source replicate to its replicas.

### 🖥️ Part F — Snapshot and point-in-time recovery

19. `lab2-pg` → **Actions** → **Take snapshot** → `lab2-pg-manual-1`. Manual snapshots stay until **you** delete them, even after the database is gone.
20. Simulate a disaster:

    ```bash
    psql -tA -c "select now();"                         # note this UTC time: just BEFORE the mistake
    sleep 60
    psql -c "delete from orders where id <= 500;"       # oops: half the table, gone
    psql -tA -c "select count(*) from orders;"          # 501 rows left (1001 - 500)
    ```

21. `lab2-pg` → **Actions** → **Restore to point in time**:
    - **Custom date and time** = the time you noted (convert from UTC if the console shows your local time zone). Note the **Latest restorable time**, usually about 5 minutes behind now.
    - Identifier `lab2-pg-pitr` · `db.t4g.micro` · **Single-AZ** · subnet group `lab2-db-subnets`.
    - **Public access: No** · SG `lab2-sg-db` · parameter group `lab2-pg-params`.
    - If the page offers a master-credentials option, leave it off. For PostgreSQL, the restored copy keeps the `postgres` password it had at that moment, which is the one in your VPC shell.
    - **Restore**. It takes 10–15 minutes.
    > 👀 A restore **always creates a new instance with a new endpoint**. RDS can't restore in place.
22. Recover the lost rows, as you would in real life:

    ```bash
    P=<PITR_ENDPOINT>
    psql -h $P -tA -c "select count(*) from orders;"                          # 1001: everything is back
    psql -h $P -c "\copy (select * from orders where id <= 500) to 'lost.csv' csv"
    psql -c "\copy orders from 'lost.csv' csv"
    psql -tA -c "select count(*) from orders;"                                # 1001 again on lab2-pg
    ```

23. Delete `lab2-pg-pitr` (no final snapshot).

### 🖥️ Part G — Parameters, logs and Database Insights

24. **Dynamic parameter:** in `lab2-pg-params`, change `log_min_duration_statement` to `200` → **Save**. In the VPC shell, `psql -tA -c "show log_min_duration_statement;"` returns `200ms` **without a reboot**.
25. **Static parameter:** change `max_connections` to `100` → **Save**. `lab2-pg` → **Configuration** → the parameter group status is now **pending-reboot**, and `show max_connections;` still shows the old value. **Actions** → **Reboot** (no failover) → now it shows `100`.
26. **Logs:** run `psql -c "select pg_sleep(1);"`. Then open `lab2-pg` → **Logs & events** → the latest `postgresql.log` file, or **CloudWatch** → **Log groups** → `/aws/rds/instance/lab2-pg/postgresql`. You'll find:
    - `duration: 100x ms statement: select pg_sleep(1);`
    - `connection authorized: … SSL enabled (protocol=TLSv1.3 …)`
27. **Database Insights:** in the VPC shell, run `for i in 1 2 3; do psql -c "select count(*) from generate_series(1,30000000);"; done`. Then `lab2-pg` → **Monitoring** → **Database Insights**: the **DB load** chart rises, split into CPU and waits, and **Top SQL** names your query.

### 🧪 Part H — Break-it experiments

28. **Timeout vs refusal:**
    - Run `PGPASSWORD=wrong psql -c "select 1"` → it fails **instantly** with `password authentication failed`. You **reached** the database.
    - Delete the inbound rule in `lab2-sg-db` → `psql -c "select 1"` **hangs**, then fails with `timeout expired`. The **network** blocked you.
    - Restore the rule.
    > 💡 **Timeout means network** (SG, NACL or route). **An instant error means you reached the server** (authentication, database name, TLS).
29. **TLS is enforced:** `PGSSLMODE=disable psql -c "select 1"` → ❌ `no pg_hba.conf entry … no encryption`. RDS for PostgreSQL 15+ sets `rds.force_ssl = 1` by default.
30. **Deletion protection:** `lab2-pg` → **Actions** → **Delete** → RDS refuses until you modify the instance and turn protection off. Cancel.
31. **Storage only grows:** **Modify** → **Allocated storage** → `15` → validation error. You can increase RDS storage, but never shrink it. Cancel.

### ✅ Success criteria

- [ ] `lab2-pg` is private (no public access, private subnets) and reachable only from `lab2-sg-dbclient`
- [ ] The master password is RDS-managed in Secrets Manager, and you connected with TLS (`ssl = t`)
- [ ] You measured a Multi-AZ failover outage, saw the server IP change, and got the event email
- [ ] You hit the managed-password limit on read replicas, worked around it, and switched back to an RDS-managed secret afterwards
- [ ] The replica rejected writes, showed replicated data, and was promoted
- [ ] PITR to a new instance recovered the deleted rows, and you copied them back
- [ ] You showed a dynamic parameter applying immediately and a static one needing a reboot
- [ ] You can tell a network timeout from an authentication error at a glance

<details><summary>💡 Hints</summary>

- *"psql: connection timed out"* → check:
  - You're in the **VPC** CloudShell tab, not the normal one.
  - The VPC environment uses `lab2-sg-dbclient`.
  - `lab2-sg-db` allows 5432 from it.
  - The DB is **Available**.
- *"psql warns about a different major version"* → harmless. CloudShell's `psql` can be older than the server.
- *"Create read replica fails with 'ManageMasterUserPassword is enabled'"* → expected. Follow step 15: switch to a self-managed password first.
- *"password authentication failed right after step 15 or 18"* → the master password changed. Run `read -s PGPASSWORD && export PGPASSWORD` again with the current one.
- *"I can't create a VPC environment"* → there's a limit of 2 VPC environments per user. Delete an old one.
- *"The restore time is rejected"* → it must be earlier than the **Latest restorable time**, and later than the oldest automated backup.
- *"The parameter group family isn't offered"* → it must match the engine's major version (`postgres17` for 17.x).
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **Multi-AZ vs read replica?**
   - **Multi-AZ:** a **synchronous** standby for high availability. You can't read from it, and failover is automatic. It's always in the same Region.
   - **Read replica:** **asynchronous** and readable. You promote it manually. It can be cross-Region, so it serves read scaling and DR.
   - **Multi-AZ DB cluster:** a third option, with two **readable** synchronous standbys.
2. **What happened during the failover?** The standby was promoted, and the endpoint's DNS record moved to it. That took about 1–2 minutes. Apps need retry logic, and they must re-resolve DNS.
3. **Why does PITR create a new instance, and what's the RPO?** RDS restores the nearest snapshot and replays the transaction logs, which are uploaded about every 5 minutes, up to your chosen time. The original keeps running. The RPO is roughly 5 minutes (the *Latest restorable time*).
4. **Static vs dynamic parameters?** Dynamic parameters apply without a reboot. Static ones wait for the next reboot, and the instance shows **pending-reboot** until then. You can't edit the default parameter group, so always attach your own from day one, because switching groups later needs a reboot.
5. **Why isn't `sslmode=require` enough in production?** It encrypts the connection but doesn't **verify the server's identity**, so a man-in-the-middle is possible. Production uses `verify-full` with the RDS CA bundle (`global-bundle.pem`). The capstone app does this.
6. **Why use an RDS-managed master password, and what's the catch?** No human ever needs to know it. RDS rotates it automatically, every 7 days by default. It's encrypted in Secrets Manager, every read is audited, and the secret's lifecycle is tied to the database. **The catch:** it doesn't support read replicas (except on SQL Server and Db2) or Blue/Green Deployments. On most engines, snapshot and point-in-time restores come back with a self-managed password, which you can switch back with **Modify**. If you need replicas, keep a self-managed master password in your own secret with Lambda rotation.
7. **Automated backups vs manual snapshots?**
   - **Automated backups:** a daily snapshot plus transaction logs, kept 1–35 days. They enable PITR, and are removed with the database unless you choose to retain them.
   - **Manual snapshots:** kept until you delete them. You can copy them to other Regions and share them with other accounts.
8. **Why does `lab2-sg-dbclient` have no rules?** It works as a badge. The DB security group allows *members* of this group. Security groups are stateful, so the client needs no inbound rules for return traffic.
9. **When would you pick Aurora instead?** When you need faster failover (often under 30 s), up to 15 low-lag replicas, storage that grows automatically, Global Database for cross-Region DR in about a second, or Serverless v2. It costs more for small, steady workloads.
</details>

🧹 **Cleanup:**
- **Delete now:** `lab2-pg-replica` and `lab2-pg-pitr`, if they still exist.
- **Keep for Tasks 5–6:** `lab2-pg` (Single-AZ), `lab2-sg-db`, `lab2-sg-dbclient`, the CloudShell VPC environment, the parameter group, the event subscription and the snapshot `lab2-pg-manual-1`.
- **Pausing?** `lab2-pg` → **Actions** → **Stop temporarily**. It restarts automatically after 7 days. Storage is still billed while it's stopped.

🎤 **Interview takeaway:** *"I run RDS in private subnets with security-group-to-security-group access, encryption, a custom parameter group, an RDS-managed master secret (unless I need read replicas, which it doesn't support on most engines) and deletion protection. Multi-AZ gives synchronous HA with DNS-based failover in about a minute. Read replicas give asynchronous read scaling and a promotable DR copy. Point-in-time restore always creates a new instance, so recovery means restore, verify, then copy data back or repoint the app. I drill failovers and restores, because a backup you've never restored is only a hope."*

---

<a id="task-5"></a>
## Task 5 — Secrets Manager: KMS, Versions, Rotation, Policies, Replication & Audit

**Level:** 🔴 · **Time:** 3.5 h · **💲 Cost:** ~$0.20–0.50 per sitting (one secret at $0.40/month and one KMS key at $1/month, both prorated; Lambda costs pennies), **plus the Secrets Manager interface endpoint ≈ $0.02/h for 2 AZs (≈ $0.48/day)**, plus `lab2-pg` and 2 × `t3.micro` while they run · **Services:** Secrets Manager, KMS, RDS, Lambda, VPC endpoints, IAM, EventBridge, CloudWatch, CloudTrail, SNS
**Read first:** [AWS_Secrets_Manager_Mastery.md](./AWS_Secrets_Manager_Mastery.md) §5–13 (create, retrieve, versions and staging labels, delete and restore, KMS, IAM and resource policies, rotation, replication, vs Parameter Store), §14 (application patterns), §18 (monitoring and audit), §21 (troubleshooting) and §28 (RDS-managed master password)

🏢 **Real-world context:** Passwords hard-coded in code, config files and container images are among the most common causes of cloud breaches. In real teams, Secrets Manager work means:
- one secret per app and environment, readable only by that app's role
- rotation that changes the password **without** breaking the app
- alerts when a secret changes or a rotation fails
- a fast rollback when someone saves a bad value
- answering *"who read this secret, and when?"* during an audit or an incident

🎯 **Goal:** By the end you will have:
- a customer-managed KMS key and a least-privilege database user, `app_user`
- an app secret, `lab2/app/db`, that only `lab2-ec2-role` can read, with KMS as a **second lock**
- an "app" on EC2 that fetches its credentials when it connects instead of storing them
- read version labels and **rolled back** a bad change, with EventBridge emailing you on every change
- turned on Lambda rotation, watched it **fail twice**, diagnosed each failure from the logs and fixed it
- rotated the RDS master password with **managed rotation** (no Lambda) and compared the two
- locked a secret to your VPC with a resource policy
- deleted and restored a secret, replicated it to another Region and traced every read in CloudTrail

> ▶️ Start `lab2-web-a`, `lab2-web-b` and `lab2-pg` if they're stopped. Open the **VPC** CloudShell tab (`lab2-vpc-shell`) and re-run the `export` line from Task 4 step 8. Copy the **current** master password from the `rds!db-…` secret (the one created in Task 4 step 18), run `read -s PGPASSWORD && export PGPASSWORD`, then check with `psql -tA -c "select count(*) from orders;"` (1001).

### 🖥️ Part A — A KMS key and an app user

1. KMS → **Customer managed keys** → **Create key**:
   - **Symmetric** · **Encrypt and decrypt** → Next.
   - **Alias** `lab2-secrets` · tag `Project=lab2` → Next.
   - **Key administrators:** your admin user → Next.
   - **Key users:** **none** → Next → **Finish**.
   > 💡 No key users is deliberate. The key policy's `Enable IAM User Permissions` statement (Task 1 step 2) lets IAM policies grant use of the key, so in step 7 you'll give `kms:Decrypt` to exactly one role.
2. In the **VPC** CloudShell tab, create a database login for the app with only the rights it needs:

   ```bash
   psql <<'SQL'
   CREATE ROLE app_user LOGIN PASSWORD 'TempOnly-ChangeMe-123';
   GRANT CONNECT ON DATABASE appdb TO app_user;
   GRANT USAGE ON SCHEMA public TO app_user;
   GRANT SELECT, INSERT ON orders TO app_user;
   GRANT USAGE ON SEQUENCE orders_id_seq TO app_user;
   SQL
   ```

   > 💡 The password is temporary on purpose. In step 23, rotation replaces it with one that no human ever sees.
3. Prove what `app_user` can and can't do:

   ```bash
   PGUSER=app_user PGPASSWORD='TempOnly-ChangeMe-123' psql -c "insert into orders (item) values ('from-app_user') returning id;"   # works
   PGUSER=app_user PGPASSWORD='TempOnly-ChangeMe-123' psql -c "delete from orders where item = 'from-app_user';"   # permission denied for table orders
   psql -tA -c "select count(*) from orders;"   # 1002 (this one runs as postgres)
   ```

### 🖥️ Part B — Store the secret

4. Secrets Manager → **Store a new secret**:
   - **Secret type:** *Credentials for Amazon RDS database*.
   - **User name** `app_user` · **Password** `TempOnly-ChangeMe-123`.
   - **Encryption key:** `lab2-secrets`.
   - **Database:** select `lab2-pg` → Next.
   > 👀 Choosing the database makes the console add `engine`, `host`, `port` and `dbInstanceIdentifier` to the secret's JSON. The rotation function in Part E needs these keys.
5. **Secret name** `lab2/app/db` · tag `Project=lab2` → Next → leave **Automatic rotation** off → Next. On the review page, read the **Sample code**: this is how an app fetches the secret. → **Store**.
6. Open `lab2/app/db` → **Overview** tab → **Secret value** → **Retrieve secret value** → **Edit** → **Key/value** → **+ Add row**: `dbname` = `appdb` → **Save**.
   - Saving creates a **new version**. Secrets Manager keeps the old one with the label `AWSPREVIOUS`.
   - Note the **Secret ARN**. It ends in `lab2/app/db-` plus **6 random characters**, which matters in step 7.

### 🖥️ Part C — Least-privilege reads from EC2

7. IAM → **Roles** → `lab2-ec2-role` → **Add permissions** → **Create inline policy** → **JSON**. Replace `<LAB2_SECRETS_KEY_ARN>` with the key's ARN (KMS → `lab2-secrets` → **ARN**):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "ReadOneSecret",
         "Effect": "Allow",
         "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
         "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:lab2/app/db-??????"
       },
       {
         "Sid": "DecryptThroughSecretsManagerOnly",
         "Effect": "Allow",
         "Action": "kms:Decrypt",
         "Resource": "<LAB2_SECRETS_KEY_ARN>",
         "Condition": {
           "StringEquals": { "kms:ViaService": "secretsmanager.<REGION>.amazonaws.com" }
         }
       }
     ]
   }
   ```

   Name it `lab2-read-app-db-secret` → **Create policy**.
   > 💡 `-??????` matches exactly the 6-character suffix. A `*` would also match any other secret whose name starts with `lab2/app/db`.
8. EC2 → `lab2-web-b` → **Actions** → **Security** → **Change security groups** → add **`lab2-sg-dbclient`** → **Save**. web-b now wears the badge that `lab2-sg-db` trusts.
9. **🔧 Necessary CLI** (only the instance itself can show what its role can read). Connect to `lab2-web-b` with **Session Manager**, type `bash`, then:

   ```bash
   sudo dnf install -y jq postgresql17 || sudo dnf install -y jq postgresql16 || sudo dnf install -y jq postgresql15
   export AWS_DEFAULT_REGION=<REGION> AWS_PAGER=""
   aws sts get-caller-identity --query Arn --output text   # …:assumed-role/lab2-ec2-role/i-…

   dbenv() {
     local s
     s=$(aws secretsmanager get-secret-value --secret-id lab2/app/db --query SecretString --output text) || return 1
     export PGHOST=$(jq -r .host <<<"$s") PGPORT=$(jq -r .port <<<"$s") \
            PGUSER=$(jq -r .username <<<"$s") PGPASSWORD=$(jq -r .password <<<"$s") \
            PGDATABASE=$(jq -r .dbname <<<"$s") PGSSLMODE=require PGCONNECT_TIMEOUT=3
     echo "dbenv: $PGUSER@$PGHOST:$PGPORT/$PGDATABASE"
   }

   dbenv && psql -c "select current_user, count(*) from orders;"   # app_user | 1002
   ```

   > 💡 `dbenv` behaves like a well-written app: it fetches the credentials **when it connects**, keeps them only in memory and never writes them to disk. You'll run it again after every change in this task.
10. **🔧 Necessary CLI**, still on web-b. Least privilege in action:

    ```bash
    aws secretsmanager list-secrets                                      # AccessDeniedException: it can't even list secrets
    aws secretsmanager get-secret-value --secret-id '<RDS_SECRET_ARN>'   # AccessDeniedException: other secrets are off limits
    ```

    Use the ARN of the `rds!db-…` secret in **single quotes**, because bash treats `!` specially.
11. **KMS is a second lock.** Edit `lab2-read-app-db-secret` → delete the `DecryptThroughSecretsManagerOnly` statement → **Save**. Wait about 15 seconds, then on web-b run `dbenv` → ❌ `AccessDeniedException … Access to KMS is not allowed`. Put the statement back → `dbenv` works again.
    > 💡 With a customer-managed key, reading a secret needs **two** permissions: `secretsmanager:GetSecretValue` on the secret **and** `kms:Decrypt` on the key. `kms:ViaService` lets the role use the key only through Secrets Manager, never to decrypt anything directly. With the default `aws/secretsmanager` key, `GetSecretValue` alone is enough, because that key's policy trusts everyone in the account who comes through Secrets Manager.

### 🖥️ Part D — Versions, labels, alerts and rollback

12. **Set up alerts first.** EventBridge → **Rules** → **Create rule**:
    - **Name** `lab2-secret-rotated` · **Event bus** `default` · **Rule with an event pattern** → Next.
    - **Event source:** *AWS events or EventBridge partner events* · **Creation method:** *Custom pattern (JSON editor)*:

      ```json
      {
        "source": ["aws.secretsmanager"],
        "detail-type": ["Secret Label Updated"],
        "detail": {
          "name": [{ "prefix": "lab2/" }],
          "labelUpdated": ["AWSCURRENT"]
        }
      }
      ```

    - **Target:** *AWS service* → **SNS topic** → `lab2-alerts` → Next → Next → **Create rule**.
    > 👀 SNS → `lab2-alerts` → **Access policy**: the console added a statement that lets `events.amazonaws.com` publish. In Task 1 step 21 you wrote the S3 equivalent by hand.
    > 💡 Secrets Manager sends `Secret Label Updated` events to the default event bus by itself, with no CloudTrail trail needed, whenever a label moves (except `AWSPENDING` and `AWSPREVIOUS`). This pattern keeps only *"`AWSCURRENT` moved on a `lab2/` secret"*, which means *"apps will now get a different value"*.
13. **🔧 Necessary CLI** (version labels are an API feature, and you need these commands for the rollback in step 15). In the **normal** CloudShell tab:

    ```bash
    aws secretsmanager describe-secret --secret-id lab2/app/db --query VersionIdsToStages
    aws secretsmanager get-secret-value --secret-id lab2/app/db --version-stage AWSPREVIOUS \
      --query SecretString --output text | jq 'del(.password)'
    ```

    You see two version IDs, one labelled `AWSCURRENT` and one `AWSPREVIOUS`. The previous version has no `dbname`: it's what you stored in step 5.
14. **Make a bad change.** `lab2/app/db` → **Retrieve secret value** → **Edit** → set `port` to `5433` → **Save**.
    - Within a minute, `lab2-alerts` emails you the event: `AWSCURRENT` moved.
    - On web-b: `dbenv && psql -c "select 1"` → `dbenv` shows `:5433`, then `psql` fails after 3 seconds with `timeout expired`.
    > 💡 It's a timeout, not an instant error: `lab2-sg-db` allows only 5432, so packets to 5433 are silently dropped (Task 4 step 28).
15. **🔧 Necessary CLI** (the console can't move a label). Roll back in the normal CloudShell tab:

    ```bash
    aws secretsmanager describe-secret --secret-id lab2/app/db --query VersionIdsToStages
    BAD=<AWSCURRENT_VERSION_ID>      # the port 5433 version
    GOOD=<AWSPREVIOUS_VERSION_ID>    # the last good version
    aws secretsmanager update-secret-version-stage --secret-id lab2/app/db \
      --version-stage AWSCURRENT --move-to-version-id "$GOOD" --remove-from-version-id "$BAD"
    aws secretsmanager describe-secret --secret-id lab2/app/db --query VersionIdsToStages
    ```

    - Another email arrives. On web-b, `dbenv && psql -c "select 1"` works again.
    - The last command shows that `AWSPREVIOUS` moved **by itself** to the bad version.
    - The step 5 version is gone from the list: it lost its last label in step 14. Secrets Manager treats unlabelled versions as deprecated and deletes them once a secret has more than 100 versions.
    > 💡 **Rollback vs roll forward.** Moving `AWSCURRENT` back is an instant rollback that creates no new version. The console can't move labels, so there you'd **roll forward** by saving the old value again as a new version. Either way, apps that cached the bad value keep using it until they fetch again.

### 🖥️ Part E — Lambda rotation: fail, diagnose, fix

16. **Predict first:** the rotation function will run inside `lab2-vpc`, in the database's private subnets. This VPC has no NAT gateway and no Secrets Manager endpoint. What will happen? Then: `lab2/app/db` → **Rotation** tab → **Rotation configuration** → **Edit rotation**:
    - Turn on **Automatic rotation** · **Schedule expression builder** → every **30 days** (schedules use UTC) · leave **Window duration** empty.
    - ✅ **Rotate immediately when the secret is stored**.
    - **Rotation function:** **Create a new Lambda function** → name `lab2-rotate-app-db`. The console adds the prefix `SecretsManager`.
    - **Rotation strategy:** **Single user** → **Save**.

    The console deploys the function from an AWS template with CloudFormation, which takes 1–2 minutes, and then starts the first rotation.
    > 👀 Because the secret uses your own key, Secrets Manager also gives the function's role permission to use `lab2-secrets`. You don't write that policy.
17. Lambda → **Functions** → `SecretsManagerlab2-rotate-app-db`:
    - **Configuration** → **VPC**: `lab2-vpc`, the two **private** subnets and security group **`lab2-sg-db`**. The console copied the database's network settings. If no VPC is shown, choose **Edit** and set exactly these.
    - **Configuration** → **Environment variables**: `SECRETS_MANAGER_ENDPOINT` is the **public** URL `https://secretsmanager.<REGION>.amazonaws.com`.
    - **Monitor** → **View CloudWatch logs** → the newest log stream: `Found credentials in environment variables.`, then nothing, then `Task timed out after 30.0x seconds`.
    > 💡 **A long, silent run that ends in a timeout means the network.** The function's first call to Secrets Manager hangs, because private subnets with no NAT have no route to a public endpoint. It's the first case in the Secrets Manager rotation troubleshooting guide.
    > 👀 EC2 → **Network interfaces**: Lambda created interfaces described as `AWS Lambda VPC ENI-…` in the private subnets. That's how a VPC function gets private IPs, and why those subnets need a path to every service the function calls.
18. **Alarm on rotation failures.** CloudWatch → **Alarms** → **Create alarm** → **Select metric** → **Lambda** → **By Function Name** → `SecretsManagerlab2-rotate-app-db` · **Errors** → **Select metric**:
    - **Statistic** *Sum* · **Period** *5 minutes* · **Greater/Equal** `1`.
    - **Additional configuration** → **Missing data treatment:** *Treat missing data as good (not breaching threshold)* → Next.
    - **Notification:** *In alarm* → `lab2-alerts`. **Add notification** → *OK* → `lab2-alerts` → Next.
    - **Name** `lab2-rotation-errors` → **Create alarm**. It may go straight to **In alarm** because of the run in step 17.
    > 💡 Lambda's `Errors` metric counts timeouts too. Alarm on every rotation function: otherwise a failed rotation is silent, because apps keep working with the old password and nobody notices.
19. **🔧 Necessary CLI** (clearing a stuck label). `lab2/app/db` → **Rotation** tab → **Rotate secret immediately** → **Rotate**. It's refused: *"A previous rotation isn't complete…"*. In the normal CloudShell tab, look at the versions:

    ```bash
    aws secretsmanager describe-secret --secret-id lab2/app/db --query VersionIdsToStages
    ```

    A third version carries only `AWSPENDING`. Secrets Manager created it when the rotation started, and the failed run never finished. Define a helper that clears it, then run it:

    ```bash
    clear_pending() {
      local v
      v=$(aws secretsmanager describe-secret --secret-id lab2/app/db --query VersionIdsToStages --output json |
          jq -r 'to_entries[] | select(any(.value[]; . == "AWSPENDING") and all(.value[]; . != "AWSCURRENT")) | .key')
      if [ -n "$v" ]; then
        aws secretsmanager update-secret-version-stage --secret-id lab2/app/db --version-stage AWSPENDING --remove-from-version-id "$v"
        echo "cleared AWSPENDING from $v"
      else
        echo "nothing to clear"
      fi
    }
    clear_pending
    ```

    **Rotate secret immediately** again. It's accepted and fails the same way, and the alarm emails you if it hasn't already.
    > 💡 Secrets Manager **retries** a failed rotation several times by itself. It refuses new rotations while `AWSPENDING` sits on a version that isn't `AWSCURRENT`. Removing that label is the documented way to start over.
20. **Fix 1: a private path to Secrets Manager.**
    - EC2 → **Security groups** → **Create security group** `lab2-sg-endpoints` in `lab2-vpc`, with two inbound rules: **HTTPS 443** from `lab2-sg-db`, and **HTTPS 443** from `lab2-sg-web`.
    - VPC → **Endpoints** → **Create endpoint**:
      - Name `lab2-vpce-secretsmanager` · **AWS services** · service `com.amazonaws.<REGION>.secretsmanager` · VPC `lab2-vpc`.
      - **Additional settings** → ✅ **Enable DNS name**.
      - Subnets: the two **private** subnets · security group `lab2-sg-endpoints` · policy **Full access** → **Create endpoint**.
      - Wait for **Available** (about 2 minutes).
    - On web-b: `getent hosts secretsmanager.<REGION>.amazonaws.com` now returns **10.20.x.x** addresses. Run `dbenv` to confirm it still works.
    > 👀 Private DNS applies to the **whole VPC**, not only to the rotation function. web-b now reaches Secrets Manager through the endpoint too, which is why `lab2-sg-endpoints` must allow `lab2-sg-web`.
21. Clear and retry: `clear_pending` → **Rotate secret immediately**. The newest log stream shows progress, then a new problem:
    - `createSecret: Successfully put secret for ARN … and version …`. The function **reached** Secrets Manager. ✅
    - Then about 30 seconds of nothing, ending in `Task timed out after 30.0x seconds` (or `setSecret: Unable to log into database with previous, current, or pending secret of secret arn …`).
    - Retries may log `createSecret: Successfully retrieved secret for …`: the pending password already exists, so it's reused.
    > 💡 **Read the duration.** Each login attempt waits up to 5 seconds with TLS, then 5 more without it. `setSecret` tries the pending, current and previous passwords, so when every attempt hangs it runs out of its 30 seconds. A **fast** `Unable to log into database` would mean wrong passwords. A **slow** one means the function can't reach the database. AWS's rotation troubleshooting guide uses the same rule: a step that runs for more than about 5 seconds points at the network. **Why can't it?** It wears `lab2-sg-db`, and `lab2-sg-db` allows 5432 only from `lab2-sg-dbclient`.
22. **Fix 2: a path to the database.** `lab2-sg-db` → **Edit inbound rules** → **Add rule**: **PostgreSQL 5432**, source **`lab2-sg-db`** (the group itself) → **Save rules**.
    > 💡 Members of `lab2-sg-db` (the function) may now reach other members (the database). There are two alternatives:
    > - Put the function in a dedicated `lab2-sg-rotation` group that `lab2-sg-db` allows. This is the cleanest.
    > - Add `lab2-sg-dbclient` to the function. It's quick, but it's a hand edit to a resource that CloudFormation manages, so the stack drifts.
23. `clear_pending` → **Rotate secret immediately**. Within seconds, the newest log stream shows all four steps, mixed with `Successfully established … connection as user 'app_user' …` lines:

    ```text
    createSecret: Successfully put secret for ARN … and version ….
    setSecret: Successfully set password for user app_user in PostgreSQL DB for secret arn ….
    testSecret: Successfully signed into PostgreSQL DB with AWSPENDING secret in ….
    finishSecret: Successfully set AWSCURRENT stage to version … for secret ….
    ```

    - `lab2-alerts` emails you that `AWSCURRENT` moved.
    - The **Rotation** tab now shows a **Last rotated date** and a **Next rotation date**.
    - Within about 10 minutes, the alarm returns to **OK** and emails you again.
    > 👀 The `Successfully established` lines say **SSL/TLS**. `lab2-pg` refuses anything else (`rds.force_ssl=1`, Task 4), so the template's first attempt, TLS with a check of the database's certificate, is the one that works.
24. Prove it:
    - VPC shell: `PGUSER=app_user PGPASSWORD='TempOnly-ChangeMe-123' psql -c "select 1"` → ❌ `password authentication failed`. The temporary password is dead.
    - web-b: `psql -c "select 1"` → ❌ the same error, because `PGPASSWORD` still holds the value from your last `dbenv`. Now run `dbenv && psql -c "select 1"` → ✅.
    > 💡 **How apps survive rotation:** fetch the secret when opening a connection, not once at startup. On an authentication failure, fetch it again and retry once. These tools do it for you:
    > - the Secrets Manager caching clients for the AWS SDKs
    > - the **Secrets Manager Agent** on EC2, ECS and EKS
    > - on EKS, the Secrets Store CSI driver with the AWS provider (Task 7)
    >
    > Connections that are already open survive a password change. Only new logins need the new password.

### 🖥️ Part F — RDS-managed rotation, no Lambda

25. Open the `rds!db-…` secret:
    - The console says RDS manages it, so you can't edit its value or its rotation function.
    - **Rotation** tab: on, every **7 days**, with **no Lambda function** in your account. This is *managed rotation*. The owning service rotates the secret itself, so it needs no VPC endpoint, no security group rule and no function to alarm on.
26. Rotate it on demand: RDS → `lab2-pg` → **Modify** → **Settings** → **Credentials management** → ✅ **Rotate secret immediately** → **Continue** → **Apply immediately** (required for this change) → **Modify DB instance**.
    - In the VPC shell, `psql -c "select 1"` now fails with `password authentication failed for user "postgres"`. Copy the new password from `rds!db-…` → **Retrieve secret value**, and run `read -s PGPASSWORD && export PGPASSWORD` again.
    - Your inbox: probably an RDS event email (`lab2-db-events` covers all categories), but **nothing** from `lab2-secret-rotated`. **Why?** Its pattern matches only names that start with `lab2/`. To include RDS-managed secrets too, use `"name": [{ "prefix": "lab2/" }, { "prefix": "rds!" }]`.
    > 💡 **Managed vs Lambda rotation:** managed rotation needs no code and no networking, and the service owns the failures. Use it for RDS master passwords. Lambda rotation covers everything else: app users, API keys, and master passwords when you need read replicas (Task 4).

### 🖥️ Part G — Lock the secret to your VPC

27. `lab2/app/db` → **Overview** tab → **Resource permissions** → **Edit permissions**. Paste this, with `<VPC_ID>` replaced by the ID of `lab2-vpc`:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "DenyReadsFromOutsideLab2Vpc",
          "Effect": "Deny",
          "Principal": "*",
          "Action": "secretsmanager:GetSecretValue",
          "Resource": "*",
          "Condition": {
            "StringNotEquals": { "aws:SourceVpc": "<VPC_ID>" }
          }
        }
      ]
    }
    ```

    → **Save**.
    > 💡 In a secret's resource policy, `"Resource": "*"` means *this secret*. AWS adds `aws:SourceVpc` to a request only when it arrives through a VPC endpoint. Requests from the console or the internet don't carry the key, so `StringNotEquals` is true for them and the Deny applies.
28. Test it:
    - Console: **Retrieve secret value** → ❌ access denied, even for you as an administrator. An explicit Deny beats every Allow.
    - web-b: `dbenv && psql -c "select 1"` → ✅. Since step 20, web-b's calls arrive through the endpoint in `lab2-vpc`.
    - **Rotation** tab → **Rotate secret immediately** → the logs show all four steps, because the function's calls come through the endpoint too. Then on web-b, `dbenv && psql -c "select 1"` → ✅ with the new password.
    > 👀 You can still open the secret and edit or delete this policy, because it denies only `GetSecretValue`. That's your break-glass path. A Deny on `secretsmanager:*` from outside the VPC would also block you from fixing the policy in the console.
29. Remove it: **Resource permissions** → **Edit permissions** → clear the code field → **Save**. **Retrieve secret value** works again.

### 🖥️ Part H — Delete and restore, replicate, audit

30. **Delete and restore:** `lab2/app/db` → **Actions** → **Delete secret** → waiting period **7** days → **Schedule deletion**.
    - On web-b: `dbenv` → ❌ `InvalidRequestException … because it was marked for deletion`.
    - Secrets list → **Preferences** (gear icon) → turn on **Show secrets scheduled for deletion** → **Save** → open `lab2/app/db` → **Cancel deletion** → **Cancel deletion**.
    - `dbenv` works again.
    > 💡 The waiting period is 7–30 days (30 by default). Until it ends, you can restore the secret, and nobody can create a new secret with its name. Deleting with no recovery window is possible only from the CLI or API (`--force-delete-without-recovery`).
31. **Replicate to `<DR_REGION>`:** `lab2/app/db` → **Replication** tab → **Replicate secret** → in **Add replica regions**, choose **AWS Region** `<DR_REGION>` and **Encryption key** `aws/secretsmanager` → **Replicate**. Wait until **Replication status** shows the replica is in sync.
    - Switch the console to `<DR_REGION>` → Secrets Manager → `lab2/app/db`. It's marked as a **replica**: you can read it but not edit it. Its ARN is the same except for the Region.
    - **Retrieve secret value**: the same password, and the same `host`, which still points at `lab2-pg` in `<REGION>`.
    - Back in `<REGION>`: `lab2/app/db` → **Replication** tab → select the `<DR_REGION>` replica → **Actions** → **Delete Replica**. It's removed at once, with no waiting period. (You can't delete a primary secret while it still has replicas.)
    > 💡 You chose `aws/secretsmanager` because KMS keys are Regional: `lab2-secrets` doesn't exist in `<DR_REGION>`. A multi-Region key is the other option.
    >
    > A replica gives apps in the DR Region a local copy that stays in sync and keeps working even if Secrets Manager in the primary Region has problems. Rotation runs only in the primary, and the new value is copied over. A replica **isn't** database DR: `host` still names the primary database. In a real failover you'd **promote** the replica to a standalone secret and point `host` at the DR database.
32. **Audit the reads.** After 5–15 minutes: CloudTrail → **Event history** → **Lookup attributes** → **Event name** = `GetSecretValue`.
    - The **User name** column shows `i-…` (web-b's role session), `SecretsManagerlab2-rotate-app-db` (the rotation function) and you. Your denied reads from step 28 are there too: open one, and it has an `errorCode`.
    - Open one of web-b's events: `requestParameters.secretId` names the secret; `sourceIPAddress` is a private `10.20.x.x` address, because the call came through the endpoint; the event may also carry `vpcEndpointId`.
    - Change the filter to **Event name** = `Decrypt` and open one: `requestParameters.encryptionContext.SecretARN` names the secret that was decrypted with `lab2-secrets`.
    > 💡 Event history keeps 90 days of management events for one Region. For real audits, send a CloudTrail **trail** to an S3 bucket (ideally in a separate logging account) and query it with Athena or CloudTrail Lake.

> 💡 **Secrets Manager or Parameter Store?**
>
> | | Secrets Manager | Parameter Store `SecureString` |
> |---|---|---|
> | Cost | $0.40 per secret per month + $0.05 per 10,000 API calls | Standard parameters free; advanced $0.05 per parameter per month |
> | Maximum value size | 64 KB | 4 KB (standard) or 8 KB (advanced) |
> | Rotation | Built in: managed, or Lambda templates | None; you build it yourself |
> | Cross-Region replicas | Built in | None |
> | Best for | Credentials that must rotate: database passwords, API keys | Configuration, and secrets that rarely change |
>
> Apps that already use Parameter Store can read a Secrets Manager secret through it, at `/aws/reference/secretsmanager/<secret-name>`.

### 🧪 Part I — Break-it experiments

33. **A password changed by hand.** In the VPC shell (connected as `postgres`): `psql -c "ALTER ROLE app_user PASSWORD 'HandChanged-123';"`
    - web-b: `dbenv && psql -c "select 1"` → ❌ `password authentication failed`, instantly.
    - **Rotate secret immediately** → it fails **fast**, with `setSecret: Unable to log into database with previous, current, or pending secret …`, and the alarm fires. **Why can't rotation repair this?** Single-user rotation must log in **as** `app_user` to change its password, and none of the stored passwords works any more.
    - Recover: `clear_pending` → **Retrieve secret value** → **Edit** → `password` = `HandChanged-123` → **Save** → **Rotate secret immediately** → it succeeds → `dbenv && psql -c "select 1"` ✅.
    > 💡 This is why teams **never** change a rotated password outside Secrets Manager. With the **alternating users** strategy, a separate admin secret changes the passwords, so rotation would repair this by itself.
34. **🔧 Necessary CLI** (only the instance can show its own timeout). **An endpoint that blocks a client:** `lab2-sg-endpoints` → delete the inbound rule from `lab2-sg-web`. On web-b:

    ```bash
    AWS_MAX_ATTEMPTS=1 aws secretsmanager get-secret-value --secret-id lab2/app/db --query Name --cli-connect-timeout 5
    ```

    → ❌ `Connect timeout on endpoint URL: "https://secretsmanager.<REGION>.amazonaws.com/"`. Restore the rule → the same command prints `"lab2/app/db"`.
    > 💡 This is a classic outage. A team adds interface endpoints to save on NAT costs, and private DNS silently moves **every** client in the VPC onto them. Any client that the endpoint's security group doesn't allow now times out.
35. **The missing suffix.** In `lab2-read-app-db-secret`, change the first statement's Resource to `arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:lab2/app/db` (no `-??????`) → **Save** → wait about 15 seconds → `dbenv` → ❌ `AccessDeniedException`. Put the `-??????` back.
    > 💡 IAM compares the policy with the secret's **full ARN**, which always ends in the random suffix. `-??????` gives an exact match.
36. **The KMS kill switch.** KMS → `lab2-secrets` → **Key actions** → **Disable** → confirm. On web-b, `dbenv` → ❌ a KMS error (for example `DecryptionFailure`). **Key actions** → **Enable** → `dbenv` ✅.
    > 💡 Disabling a key instantly blocks every secret it protects, for every caller, including rotation. It's an emergency brake. **Scheduling deletion** of the key makes those secrets unreadable forever once the waiting period ends, so delete keys last.

### ✅ Success criteria

- [ ] `lab2/app/db` is encrypted with `lab2-secrets`, and `lab2-ec2-role` can read only that secret (listing and `rds!db-…` are denied)
- [ ] You showed that a missing `kms:Decrypt` breaks reads even when `GetSecretValue` is allowed
- [ ] You rolled back a bad value by moving `AWSCURRENT`, and got an email for the change and for the rollback
- [ ] Rotation logged all four steps, the temporary password is dead, and `dbenv` still works
- [ ] You can explain both failed rotations from their duration and logs, and `lab2-rotation-errors` went to **In alarm** and back to **OK**
- [ ] You rotated the RDS master secret on demand and can explain why `lab2-secret-rotated` stayed quiet
- [ ] The VPC-only policy blocked the console but not web-b or rotation, and it's removed now
- [ ] You deleted and restored the secret, replicated it to `<DR_REGION>`, and removed the replica
- [ ] CloudTrail shows `GetSecretValue` calls by web-b, by the rotation function and by you

<details><summary>💡 Hints</summary>

- *"Step 17's logs show `createSecret: Successfully put secret…` straight away"* → the function isn't in the VPC, so it reached the public endpoint. Lambda → **Configuration** → **VPC** → **Edit** → `lab2-vpc`, the private subnets and `lab2-sg-db`. If Lambda complains about `CreateNetworkInterface`, attach the AWS managed policy `AWSLambdaVPCAccessExecutionRole` to the function's role.
- *"A previous rotation isn't complete"* → run `clear_pending` (step 19), then rotate again.
- *"`clear_pending: command not found`"* → CloudShell restarted your session. Paste the function from step 19 again.
- *"Access to KMS is not allowed"* when you didn't expect it → the key ARN in the Decrypt statement is wrong, or `kms:ViaService` names the wrong Region.
- *"`dbenv` prints `…/null`"* → the secret has no `dbname` key. Redo step 6.
- *"`dbenv: command not found`"* → you're in `sh`, or in a new session. Type `bash`, then paste the function from step 9 again.
- *"No email from `lab2-secret-rotated`"* → check:
  - The secret's name starts with `lab2/`.
  - On the rule's **Monitoring** tab, **Invocations** rises and **FailedInvocations** stays at 0.
  - The topic's access policy allows `events.amazonaws.com`. If it doesn't, remove the target and add it again.
- *"Rotation logs `… key is missing from secret JSON`"* → the secret lacks `host`, `username` or `password`. Edit the value and add the key.
- *"web-b hangs on `dbenv` after step 20"* → `lab2-sg-endpoints` doesn't allow HTTPS from `lab2-sg-web`.
- *"The alarm fires again after a successful rotation"* → it's a retry of an earlier, abandoned rotation. Its log names an old version (`… has no stage for rotation …` or `… not set as AWSPENDING …`). The retries stop by themselves, and the alarm returns to **OK**.
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **A role has `secretsmanager:GetSecretValue` on a secret, but reads fail with "Access to KMS is not allowed". Why, and what does `kms:ViaService` add?** The secret uses a customer managed key, so the caller also needs `kms:Decrypt` on that key. `kms:ViaService` allows the decrypt only when Secrets Manager makes it on the caller's behalf, so the role can't use the key directly on anything else.
2. **What are `AWSCURRENT`, `AWSPREVIOUS` and `AWSPENDING`, and how do you roll back?** They're staging labels on versions. Apps read `AWSCURRENT` by default. `AWSPREVIOUS` marks the last value, and `AWSPENDING` marks the version being rotated in. To roll back, move `AWSCURRENT` to the previous version; `AWSPREVIOUS` follows automatically, and no new version is created.
3. **What are the four rotation steps, and why does `testSecret` come before `finishSecret`?** `createSecret` stores a new password as `AWSPENDING`, `setSecret` sets it in the database, `testSecret` logs in with it, and `finishSecret` moves `AWSCURRENT` to it. Testing first means apps never receive a password that doesn't work.
4. **Single user or alternating users?**
   - **Single user** changes one user's password. It's simple, but logins with the old password fail until clients fetch the new one.
   - **Alternating users** keeps two users (`app_user` and `app_user_clone`) and changes the one that isn't current, using a separate admin secret. The old credentials keep working until the next rotation, so there's no login gap. It can also repair a password changed by hand (step 33).
5. **Why did rotation need an interface endpoint, and why did web-b start using it too?** The function runs in private subnets with no NAT gateway, so it couldn't reach the public Secrets Manager endpoint. With private DNS, the public service name resolves to the endpoint's private IPs for everything in the VPC, web-b included. That's why the endpoint's security group must allow every client.
6. **Managed rotation or Lambda rotation?** The owning service (here RDS) does managed rotation: no code, no network setup, and the service handles failures. Lambda rotation works for any secret, but you own the function, its network path and its alarms.
7. **How should an app use a secret that rotates?** Fetch it when opening a connection, or cache it briefly with a caching client or the Secrets Manager Agent. On an authentication failure, fetch again and retry once. Never bake secrets into images, code or environment files.
8. **When would you choose Parameter Store `SecureString` instead?** For configuration and secrets that rarely change, when cost matters and you don't need rotation, replication or values over 4–8 KB.
9. **What does a replica give you, and what doesn't it?** A synced, read-only copy in another Region that keeps working if the primary Region has problems. It doesn't protect the database: `host` still names the primary. In a DR event, you promote the replica to a standalone secret and point it at the DR database.
10. **A database password leaked into a public Git repo. What do you do?** Rotate it immediately and check that apps picked up the new value. Search CloudTrail for unusual `GetSecretValue` calls and the database logs for unknown logins. Remove the password from the repo's history, add secret scanning to CI, and review who can read the secret.
</details>

🧹 **Cleanup:**
- **Delete now:**
  - The secret `lab2/app/db`: **Actions** → **Delete secret** → **7** days. To remove it at once, use **🔧 Necessary CLI** (the console always keeps a recovery window): `aws secretsmanager delete-secret --secret-id lab2/app/db --force-delete-without-recovery`.
  - The rotation stack: Lambda → `SecretsManagerlab2-rotate-app-db` → **Configuration** → **Tags** → copy the value of `aws:cloudformation:stack-name` → CloudFormation → delete that stack. It removes the function and its role. The function's network interfaces can take 20–40 minutes to disappear.
  - The log group `/aws/lambda/SecretsManagerlab2-rotate-app-db`, the alarm `lab2-rotation-errors` and the rule `lab2-secret-rotated`.
  - The endpoint `lab2-vpce-secretsmanager` (≈ $0.48/day), then the security group `lab2-sg-endpoints`.
  - KMS → `lab2-secrets` → **Key actions** → **Schedule key deletion** → **7** days. Do this only after deleting the secret.
  - Remove `lab2-sg-dbclient` from web-b, the self-referencing 5432 rule from `lab2-sg-db`, and the inline policy `lab2-read-app-db-secret`.
  - `app_user` can stay. It goes away with `lab2-pg`.
- **Keep for Task 6:** `lab2-pg`, `lab2-web-a`, `lab2-web-b`, `lab2-alb` (if you kept it), the security groups, `lab2-alerts` and the CloudShell VPC environment.
- **Pausing?** Stop web-a, web-b and `lab2-pg`. If you pause for more than a day, delete the endpoint first.

🎤 **Interview takeaway:** *"Each app and environment gets its own secret, encrypted with a customer managed KMS key. The app's role can read only that exact ARN and can decrypt only through Secrets Manager. RDS master passwords use managed rotation. App users use Lambda rotation in the database's VPC, with a Secrets Manager endpoint, a security-group path to the database, an alarm on the function's errors, and EventBridge alerts when labels move. If someone saves a bad value, I roll back by moving `AWSCURRENT`. Apps fetch credentials when they connect and refetch on an authentication failure, so rotation never breaks them. For sensitive secrets I add a VPC-only resource policy, rely on the recovery window against accidental deletes, and audit every read in CloudTrail."*

---

<a id="task-6"></a>
## Task 6 — CloudWatch: Agent, Logs Insights, Metric Filters, Alarms, Dashboards & Synthetics

**Level:** 🔴 · **Time:** 3 h · **💲 Cost:** ~$0.30–0.60 per sitting (canary runs ≈ $0.0012 each, so ≈ $0.35/day at one run every 5 minutes; about 5 custom metrics at $0.30/month and 6 alarms at $0.10–0.50/month each, prorated and partly in the free tier; log ingestion $0.50/GB; Live Tail by the minute), plus `lab2-alb` ≈ $0.55/day, `lab2-pg` and 2 × `t3.micro` while they run · **Services:** CloudWatch (agent, Logs, Logs Insights, Live Tail, metric filters, alarms, dashboards, Synthetics), Systems Manager (Run Command, Parameter Store), EventBridge, SNS, ELB, EC2, RDS, IAM
**Read first:** [AWS-SNS-SQS-CloudWatch-Logs-Mentor-Guide.md](./AWS-SNS-SQS-CloudWatch-Logs-Mentor-Guide.md) §4 (metrics, alarms and dashboards) and §6 (CloudWatch Logs), then [AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md](./AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md) §9–11 (metrics, alarms, dashboards, Logs and the agent), §15 (best practices and cost control), Appendix B (EventBridge) and Appendix F (Synthetics)

🏢 **Real-world context:** When something breaks at 3 a.m., the on-call engineer must answer three questions fast: *is it broken for users, where, and why?* In real teams, CloudWatch work means:
- installing the **agent** to see what AWS can't see from outside the OS: memory, disk space and application log files
- searching every server's logs at once with **Logs Insights**, instead of SSH and `grep`
- turning log lines into **metrics**, and metrics into **alarms**
- testing the site **the way a user does**, with synthetic canaries
- paging people only when **users are affected**, so alerts don't turn into noise (*alarm fatigue*)
- building **dashboards** that show a service's health at a glance

🎯 **Goal:** By the end you will have:
- installed and configured the CloudWatch agent on both web servers **without logging in to them**, using Run Command and a config stored in Parameter Store
- shipped Apache's access and error logs to CloudWatch Logs with a retention period, and searched them (and the database logs) with Logs Insights and Live Tail
- turned 4xx responses into a custom metric with a metric filter, and alarmed on it
- a heartbeat **canary** that loads your site from outside every 5 minutes and keeps screenshots
- static, anomaly-detection, M-of-N and missing-data alarms, combined into one **composite alarm** that pages you only for a real outage
- run two outage drills and seen why only one of them paged you
- an operations dashboard with percentiles, metric math, a search expression, alarm status and a Logs Insights table
- an EventBridge rule that emails a readable message when an instance stops
- broken the monitoring itself and seen how quietly that fails

> ▶️ Start `lab2-web-a`, `lab2-web-b` and `lab2-pg` if they're stopped. Run this task's commands in the **normal** CloudShell tab (the VPC environment has no internet access, so it can't reach the ALB), starting with `ALB=<ALB_DNS>`. Check that both target groups show healthy targets.
>
> **Deleted the ALB after Task 3?** Recreate it in about 10 minutes; the target groups and security groups still exist:
> - Repeat Task 3 step 5, but make the listener **HTTPS:443** → forward to `lab2-tg-web`, with your Task 2 certificate (as in step 14).
> - Once it's **Active**, add the `api` rule to HTTPS:443 (`/api/*` → `lab2-tg-api`). Then **Add listener** **HTTP:80** → **Redirect to URL** → HTTPS, port 443, status 301 (step 15).
> - Point the `www` alias record at the new ALB (step 16), and use the new DNS name for `ALB=`.

### 🖥️ Part A — An anomaly model and the CloudWatch agent

1. **Start the anomaly model first.** A new model needs up to 3 hours of data before it's ready, so let it learn while you work. CloudWatch → **Alarms** → **All alarms** → **Create alarm** → **Select metric** → **EC2** → **Per-Instance Metrics** → web-a's `CPUUtilization` → **Select metric**:
   - **Statistic** *Average* · **Period** *5 minutes*.
   - **Conditions:** **Anomaly detection** → *Greater than the band* → **Anomaly detection threshold** `2`.
   - **Next** → **In alarm** → `lab2-alerts` → **Next** → name `lab2-web-a-cpu-anomaly` → **Create alarm**.
   > 💡 A **static** threshold ("CPU above 80%") works when you know the limit. **Anomaly detection** learns the metric's normal pattern (by time of day and day of week) and draws a grey band around it; the alarm fires when the metric leaves the band. The threshold `2` sets the band's width in standard deviations: a smaller number means a narrower band and a more sensitive alarm. A young model may fire once or twice, for example during the agent install in steps 3–5. That's expected.
2. IAM → **Roles** → `lab2-ec2-role` → **Add permissions** → **Attach policies** → `CloudWatchAgentServerPolicy`.
   > 💡 This AWS managed policy lets the agent publish metrics and logs and read its config from Parameter Store, but only from parameters whose names start with `AmazonCloudWatch-`. That's why step 4 uses that prefix.
3. **Install the agent on both servers at once, without logging in.** Systems Manager → **Run Command** → **Run command** → document **`AWS-ConfigureAWSPackage`**:
   - **Action** *Install* · **Name** `AmazonCloudWatchAgent` · **Version** blank (the latest).
   - **Target selection:** *Choose instances manually* → tick web-a and web-b.
   - **Output options:** untick **Enable an S3 bucket**.
   - **Run** → wait for **Success** on both → click an instance ID → **View output**.
   > 👀 In a real fleet you target instances **by tag** (for example `Project=lab2`), or use a State Manager association so that new instances get the agent automatically.
4. **Keep the agent's config in one central place.** Systems Manager → **Parameter Store** → **Create parameter** → name `AmazonCloudWatch-lab2-web` · **Tier** *Standard* · **Type** *String*. Paste this as the **Value**, then **Create parameter**:

   ```json
   {
     "agent": {
       "metrics_collection_interval": 60
     },
     "metrics": {
       "namespace": "CWAgent",
       "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
       "metrics_collected": {
         "mem": { "measurement": ["mem_used_percent"] },
         "disk": { "measurement": ["used_percent"], "resources": ["/"], "drop_device": true }
       }
     },
     "logs": {
       "logs_collected": {
         "files": {
           "collect_list": [
             {
               "file_path": "/var/log/httpd/access_log",
               "log_group_name": "/lab2/web/access",
               "log_stream_name": "{instance_id}",
               "timestamp_format": "%d/%b/%Y:%H:%M:%S %z"
             },
             {
               "file_path": "/var/log/httpd/error_log",
               "log_group_name": "/lab2/web/error",
               "log_stream_name": "{instance_id}"
             }
           ]
         }
       }
     }
   }
   ```

   > 👀 There's no `run_as_user`, so the agent runs as **root**. That's deliberate: `/var/log/httpd` is readable only by root. The agent's setup wizard suggests the `cwagent` user, which collects metrics fine but ships **no logs** from here; the only clue is a "permission denied" error in the agent's own log.
   > 👀 On its first start, the agent reads existing log files **from the beginning**. `timestamp_format` tells it to use the time written in each access-log line, which is when the request really happened. Without it, every old line from Tasks 3–5 would be stamped with the upload time and look as if it happened just now. The error log has no `timestamp_format`, so its old lines will show today's time.
5. **Push the config to both servers.** **Run Command** → **Run command** → document **`AmazonCloudWatch-ManageAgent`**:
   - **Action** *configure* · **Mode** *ec2* · **Optional Configuration Source** *ssm* · **Optional Configuration Location** `AmazonCloudWatch-lab2-web` · **Optional Restart** *yes*.
   - Choose web-a and web-b manually, untick the S3 bucket → **Run** → **Success** on both.
   > 💡 This is how fleets are managed: change the parameter once, run `ManageAgent` again, and every server reloads the same config. No SSH and no config drift.
6. **Check that data arrives.**
   - CloudWatch → **Log groups**: `/lab2/web/access` and `/lab2/web/error` exist, each with **one stream per instance ID**. Open an access-log stream; new lines arrive every few seconds.
   - Select both groups → **Actions** → **Edit retention setting(s)** → **1 week** → **Save**.
   - **Metrics** → **All metrics** → **CWAgent** → **InstanceId** → `mem_used_percent` for both instances. Then **CWAgent** → **InstanceId, fstype, path** → `disk_used_percent`.
   > 👀 Look at the access-log lines. The client IP is always a private `10.20.0.x` or `10.20.1.x` address: an **ALB node**, not the user, because Apache's default log format doesn't include `X-Forwarded-For`. Most lines are `ELB-HealthChecker/2.0`: 2 target groups × at least 2 ALB nodes, every 10 seconds, on each server.
   > 💡 New log groups default to **Never expire**, so you pay to store every line forever. Setting retention on day one is one of the easiest CloudWatch cost wins.

### 🖥️ Part B — Search logs, tail them live and turn them into a metric

7. **Make some traffic.** In CloudShell:

   ```bash
   for i in $(seq 1 60); do
     curl -sk -o /dev/null https://$ALB/
     curl -sk -o /dev/null https://$ALB/api/
     curl -sk -o /dev/null https://$ALB/nope-$((i % 3))
   done
   ```

   That's 120 × `200` and 60 × `404`, spread over three missing paths.
8. **Logs Insights.** CloudWatch → **Logs Insights** → query language *Logs Insights QL* → log group `/lab2/web/access` → time range **30m**:

   ```
   filter @message not like /ELB-HealthChecker/
   | parse @message /^(?<ip>\S+) \S+ \S+ \[[^\]]+\] "(?<method>\S+) (?<path>\S+)[^"]*" (?<status>\d{3}) /
   | stats count(*) as hits by status, path
   | sort hits desc
   | limit 20
   ```

   Expect `200` for `/` and `/api/` with 60 hits each, and `404` for `/nope-0`, `/nope-1` and `/nope-2` with 20 each (more if you ran the loop twice or browsed the site). **Save** the query as `lab2-top-paths`. Then run this one and open the **Visualization** tab:

   ```
   parse @message /" (?<status>\d{3}) /
   | filter status like /^4/
   | stats count(*) as errors_4xx by bin(1m)
   ```

   > 💡 Logs Insights charges for the data it **scans** (about $0.005 per GB). Choose the narrowest time range and only the log groups you need before you press **Run**.
9. **The database logs, with the same tool.** Switch the log group to `/aws/rds/instance/lab2-pg/postgresql` (exported since Task 4), and set a **Custom** time range that covers Tasks 4–5 (for example, the last 2 weeks):

   ```
   filter @message like /connection authorized|authentication failed/
   | parse @message /UTC:[^:]*:(?<user>[^@:]*)@(?<db>[^:]*):\[\d+\]:(?<level>[A-Z]+):/
   | stats count(*) as events by level, user, db
   | sort events desc
   ```

   `LOG` rows are successful logins and `FATAL` rows are failed ones. Look for `app_user` (Task 5's app, rotation and break-its), `postgres` (you) and probably `rdsadmin`, the user RDS itself connects with.
   > 👀 RDS for PostgreSQL starts every line with the prefix `%t:%r:%u@%d:[%p]:` (time, client address and port, user@database, process ID). The `parse` regex just walks through that prefix.
   > 💡 After a security incident, this is exactly what you'll be asked: *who logged in, from where, and how many attempts failed?*
10. **Live Tail.** CloudWatch → **Live Tail** → select `/lab2/web/error` → **Start**. In a Session Manager shell on web-b, run `sudo systemctl restart httpd`. Within seconds, Apache's *shutting down* and *resuming normal operations* lines stream in. Press **Stop**.
    > 💡 Live Tail is `tail -f` for every server at once. It's billed per **minute of session time**, so stop sessions you aren't watching.
11. **A metric filter: turn 4xx lines into a number.** **Log groups** → `/lab2/web/access` → **Actions** → **Create metric filter**:
    - **Filter pattern:**

      ```
      [ip, id, user, timestamp, request, status_code=4*, bytes, referer, agent]
      ```

    - **Test pattern:** pick one of the instance streams → **Test pattern** → only the 404 lines match, each split into named fields. If nothing matches, the sample holds only the most recent lines, which are all health checks: re-run the loop from step 7 and test again.
    - **Next** → filter name `lab2-web-4xx` → metric namespace `lab2/web` → metric name `Http4xx` → metric value `1` → default value `0` → unit *Count* → **Next** → **Create metric filter**.
    > 👀 This is a **space-delimited** pattern with one name per field. Text inside `[…]` or `"…"` counts as **one** field, so the timestamp and the request line fill one slot each.
    > 💡 A metric filter counts only events that arrive **after** you create it; there's no backfill. The default value `0` makes quiet minutes report zero instead of leaving gaps. (You can't combine a default value with dimensions.)
12. **See the metric.** Re-run the loop from step 7 and wait 2–3 minutes. **Metrics** → **All metrics** → **lab2/web** → **Metrics with no dimensions** → `Http4xx` → **Graphed metrics** → statistic **Sum**, period **1 minute** → about **60** in the minute (or two) the loop ran.

### 🖥️ Part C — A synthetic canary: test like a user

13. CloudWatch → **Application Signals** → **Synthetics Canaries** → **Create canary** → **Use a blueprint** → **Heartbeat monitoring**:
    - **Name** `lab2-www`.
    - **Application or endpoint URL:**
      - **Track A:** `https://www.<DOMAIN>/`
      - **Track B:** `http://<ALB_DNS>/`. The canary runs a real browser, which rejects your self-signed certificate, so it checks over plain HTTP. First give HTTP:80 a way to answer: `lab2-alb` → **HTTP:80** → **Manage rules** → **Add rule** `heartbeat-root`, priority **10**, **Path** `/` → forward to `lab2-tg-web`. (It's a lab compromise: `/` on port 80 no longer redirects to HTTPS.)
    - **Runtime version:** the default · **Schedule:** *Run continuously*, every **5 minutes**.
    - **Data storage:** leave blank (Synthetics creates a default results bucket) · **Access permissions:** *Create a new role* · no alarms, no VPC · tag `Project=lab2` → **Create canary**.
    > 👀 A canary is a Lambda function that drives a headless Chrome browser **outside your VPC**. It reaches your site the way users do: public DNS, the TLS certificate, the ALB, a target, and back. It checks `/`, the page users load, not `/health`.
14. **Inspect it** after about 10 minutes. `lab2-www` → **Availability**: the runs **Passed** → open a run → **Screenshots**, **HAR file** (a waterfall of every request with its DNS, TLS and wait times) and **Logs**. Then create the alarm **`lab2-canary-failed`**:
    - **Alarms** → **Create alarm** → **Select metric** → search `lab2-www` → **CloudWatchSynthetics** → **CanaryName** → `SuccessPercent` → **Average**, **5 minutes**.
    - **Static**, *Lower than* `90` → **Additional configuration** → **Missing data treatment:** *Treat missing data as bad (breaching threshold)*.
    - **Next** → **Remove** the notification (the composite alarm in step 18 does the paging) → name `lab2-canary-failed` → **Create alarm**.
    > 👀 Find the canary's requests in `/lab2/web/access`: one every 5 minutes, with a browser user agent instead of `curl` or `ELB-HealthChecker`. Read that user agent string; it's how you'd filter synthetic traffic out of real-user numbers. On Track A you may also see the browser ask for `/favicon.ico` and get a 404.
    > 💡 For a heartbeat, **no data is bad news**. If the canary itself stops running, *missing = breaching* turns that silence into an alarm instead of a calm green dashboard.

### 🖥️ Part D — Alarms that page only for real user impact

15. **A static alarm on your log metric.** **Alarms** → **Create alarm** → **Select metric** → **lab2/web** → **Metrics with no dimensions** → `Http4xx`:
    - **Statistic** *Sum* · **Period** *1 minute* → **Static**, *Greater/Equal* `30`.
    - **Next** → **In alarm** → `lab2-alerts` → **Next** → name `lab2-web-4xx-spike` → **Create alarm**.
    - **Trigger it** from CloudShell:

      ```bash
      for i in $(seq 1 80); do curl -sk -o /dev/null https://$ALB/scan-$i; done
      ```

      The email arrives within about 3 minutes, and the alarm returns to **OK** a minute or two later.
    > 👀 A sudden burst of 404s on random paths usually means a vulnerability scanner is probing the site, or a release broke some links.
16. **An M-out-of-N alarm.** **Create alarm** → **Select metric** → **ApplicationELB** → **Per AppELB, per TG Metrics** → `UnHealthyHostCount` for `lab2-tg-web`:
    - **Statistic** *Maximum* · **Period** *1 minute* → **Static**, *Greater/Equal* `1` → **Additional configuration** → **Datapoints to alarm** `2` out of `2`.
    - **Next** → **Remove** the notification → name `lab2-tg-unhealthy` → **Create alarm**.
    > 💡 **M out of N** fires only when M of the last N periods breach. 2 out of 2 ignores a one-minute blip; 3 out of 5 still catches a target that keeps flapping between healthy and unhealthy.
17. **An alarm where missing data is good news.** **Create alarm** → **Select metric** → **ApplicationELB** → **Per AppELB Metrics** → `HTTPCode_ELB_5XX_Count` for `lab2-alb`:
    - **Not in the list?** It appears only after the ALB's first 5xx error, so a recreated ALB doesn't have it yet. Repeat Task 3 step 25: deregister both `lab2-tg-api` targets, request `https://$ALB/api/` a few times (503), then register them again. A new metric can take up to 15 minutes to show up.
    - **Statistic** *Sum* · **Period** *1 minute* → **Static**, *Greater/Equal* `5` → **Additional configuration** → **Missing data treatment:** *Treat missing data as good (not breaching threshold)*.
    - **Next** → **Remove** the notification → name `lab2-alb-5xx` → **Create alarm**.
    > 👀 The ALB publishes this metric only in minutes that had errors. Healthy minutes have **no data**, not a zero, which is why missing data must count as good here.
18. **One alarm that pages: a composite.** **Alarms** → **All alarms** → tick `lab2-canary-failed`, `lab2-alb-5xx` and `lab2-tg-unhealthy` → **Create composite alarm**. Replace the generated condition with:

    ```
    ALARM("lab2-canary-failed") OR (ALARM("lab2-alb-5xx") AND ALARM("lab2-tg-unhealthy"))
    ```

    **Next** → **In alarm** → `lab2-alerts` → **Next** → name `lab2-web-outage` → **Create composite alarm**.
    > 💡 Read it as *"a user-like check fails, **or** users get errors **because** targets are down."* One unhealthy target on its own isn't an outage, because the ALB routes around it. And however many children fire, you get **one** email per incident.
19. **Drill 1: one server fails.** Start a probe in CloudShell and leave it running:

    ```bash
    while true; do curl -sk -o /dev/null -w "%{http_code} " https://$ALB/; sleep 1; done
    ```

    - In a Session Manager shell on web-b, break its health check: `sudo mv /var/www/html/health /var/www/html/health.off`.
    - Watch for about 3 minutes. The probe prints only `200`s, because the ALB stops sending traffic to web-b. `lab2-tg-unhealthy` goes **In alarm**, but `lab2-web-outage` stays **OK**, and **no email** arrives.
    - Restore it with `sudo mv /var/www/html/health.off /var/www/html/health`, and wait until `lab2-tg-unhealthy` is back to **OK**.
20. **Drill 2: a real outage.** Keep the probe running. On **both** servers, run `sudo systemctl stop httpd`:
    - The probe switches to `502`. With every target unhealthy, the ALB *fails open* and keeps trying them all (Task 3), but nothing is listening.
    - Within about 3 minutes, `lab2-alb-5xx` and `lab2-tg-unhealthy` go **In alarm**, and `lab2-web-outage` sends **one** email.
    - Leave it broken until the canary has a failed run (up to about 10 minutes). Open that run: it **Failed** with the 502 in its logs, usually with a screenshot of the error page. `lab2-canary-failed` goes **In alarm** too, but no second email arrives, because the composite is already in alarm.
    - Run `sudo systemctl start httpd` on both servers, then stop the probe with **Ctrl+C**.
    > 💡 Open `lab2-web-outage`: its page lists every child alarm and its state, which tells the on-call engineer *why* it fired.
21. **Anomaly drill.** Open `lab2-web-a-cpu-anomaly`. If its graph shows a grey band, the model is ready; if not, come back to this step at the end of the task. In a Session Manager shell on web-a, start two CPU burners and leave the session open:

    ```bash
    timeout 900 yes > /dev/null &
    timeout 900 yes > /dev/null &
    ```

    Both vCPUs run at 100% for 15 minutes (the `t3` spends CPU credits; a few cents at most). The alarm should fire within about 10–15 minutes. Build the dashboard in Part E while you wait.
    > 💡 You never chose a CPU number: the alarm fired because CPU left its learned normal range. That's what anomaly detection is for: metrics with a rhythm, where "too high" depends on the time of day.

> 💡 **Which alarm for which job?**
>
> | Alarm type | Use it when | In this task |
> |---|---|---|
> | Static threshold | You know the limit | `lab2-web-4xx-spike` |
> | Anomaly detection | The metric has a daily or weekly rhythm | `lab2-web-a-cpu-anomaly` |
> | M out of N | Short blips are normal | `lab2-tg-unhealthy` |
> | Missing data = good | The metric exists only when something goes wrong | `lab2-alb-5xx` |
> | Missing data = bad | Silence itself is the problem: heartbeats, agents, batch jobs | `lab2-canary-failed` |
> | Composite | Only a combination of signals means users are affected | `lab2-web-outage` |

### 🖥️ Part E — An operations dashboard

22. CloudWatch → **Dashboards** → **Create dashboard** → name `lab2-ops` → **Create dashboard**. Add two **Line** widgets, and name each one by clicking its title (the pencil icon) before **Create widget**:
    - **Requests:** **ApplicationELB** → **Per AppELB Metrics** → `RequestCount` for `lab2-alb` → **Graphed metrics** → *Sum*, *1 minute*.
    - **Latency p50/p99:** `TargetResponseTime` for `lab2-alb` → **Graphed metrics** → statistic `p50` → **Duplicate** the row (an icon in its **Actions** column) → set the copy to `p99`.
    > 💡 Why percentiles? If 98 requests take 10 ms and 2 take 5 seconds, the average is about 110 ms and looks fine, but p99 is 5 seconds: some users are waiting. Alarm and report on p90/p99, not the average.
23. **Three more Line widgets:**
    - **Error rate (metric math):** `HTTPCode_ELB_5XX_Count` for `lab2-alb` (it becomes `m1`) and `RequestCount` (`m2`), both *Sum*, *1 minute* → **Add math** → **Start with empty expression** → `100 * FILL(m1, 0) / m2` → **Apply** → label it `5xx %` → untick `m1` and `m2`, so only the percentage is drawn.
    - **Memory on every server (search expression):** **Add math** → **Start with empty expression** → paste this → **Apply**:

      ```
      SEARCH('{CWAgent,InstanceId} MetricName="mem_used_percent"', 'Average', 60)
      ```

    - **Database:** **RDS** → **Per-Database Metrics** → `CPUUtilization` and `DatabaseConnections` for `lab2-pg` → in **Graphed metrics**, move `DatabaseConnections` to the right Y axis (the arrow in its **Y axis** column).
    > 💡 `FILL(m1, 0)` turns "no 5xx this minute" (missing data) into a zero, so the line doesn't break. A **search expression** picks up new servers as soon as they publish the metric, so the dashboard needs no edits after you scale out. In production, add `HTTPCode_Target_5XX_Count` (errors your app returned) to the error rate too; it appears only after a target has returned a 5xx.
24. **Finish the dashboard.**
    - **Alarm status:** **Add widget** → **Alarm status** → tick the six `lab2-` alarms from this task → **Create widget**.
    - **Top paths:** Logs Insights → **Saved queries** → `lab2-top-paths` → **Run query** → **Add to dashboard** → `lab2-ops` → widget type **Logs table** → **Add to dashboard**.
    - **Canary:** **Add widget** → **Number** → **CloudWatchSynthetics** → `SuccessPercent` for `lab2-www` → **Create widget**.
    - Set the time range to **3h** and auto refresh to **1 minute**, then **Save**.
    > 👀 A Logs Insights widget re-runs its query on every refresh, and every run is billed for the data it scans. On busy dashboards, prefer metric widgets fed by metric filters.
    > 💡 The first 3 dashboards (up to 50 metrics each) are free; each extra one costs about $3 per month. CloudWatch also builds **Automatic dashboards** for the services you use, which are handy for a quick look.

### 🖥️ Part F — EventBridge: alerts for things that happen, not just numbers

25. EventBridge → **Rules** → **Create rule**:
    - **Name** `lab2-ec2-state` · **Event bus** `default` · **Rule with an event pattern** → Next.
    - **Event source:** *AWS events or EventBridge partner events* · **Creation method:** *Custom pattern (JSON editor)*:

      ```json
      {
        "source": ["aws.ec2"],
        "detail-type": ["EC2 Instance State-change Notification"],
        "detail": {
          "state": ["stopped", "terminated"]
        }
      }
      ```

    - **Target:** *AWS service* → **SNS topic** → `lab2-alerts` → **Additional settings** → **Configure target input:** *Input transformer* → **Configure input transformer**.
    - **Input path:**

      ```json
      {"instance": "$.detail.instance-id", "state": "$.detail.state", "time": "$.time", "region": "$.region"}
      ```

    - **Template:**

      ```
      "Instance <instance> is now <state> in <region> at <time>."
      ```

    - **Confirm** → Next → Next → **Create rule**.
    > 👀 Without a transformer, the email is the raw event JSON. For an SNS target, a text template must be wrapped in double quotes, and the quotes show up in the email.
26. **Test it.** EC2 → stop `lab2-web-b` → the email arrives within a minute or two → start web-b again. httpd and the agent are enabled services, so both come back on their own.
    > 💡 AWS service events on the default bus are free, and a rule can target SNS, Lambda, SQS, Step Functions, Systems Manager Automation and many more.
    > 💡 You've now used three alerting paths: **RDS event subscriptions** (Task 4), **EventBridge rules** for things that *happen* (Tasks 5–6), and **CloudWatch alarms** for numbers that *cross a line* (this task).

### 🧪 Part G — Break-it experiments: when monitoring fails silently

27. **The agent loses its permissions.** IAM → **Roles** → `lab2-ec2-role` → **Permissions** → select `CloudWatchAgentServerPolicy` → **Remove**. After about 3 minutes, on web-a:

    ```bash
    sudo tail -n 20 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
    ```

    Look for `AccessDenied` errors that name `cloudwatch:PutMetricData` (and similar ones for `logs:PutLogEvents`). On `lab2-ops`, the memory lines just stop, and **nothing alerts you**. Attach the policy again, wait about 5 minutes and observe: did the log lines written during the gap arrive late, or are they missing? Is there a hole in the memory graph?
    > 💡 This is why you **monitor the monitoring**: an alarm on an agent metric (for example `mem_used_percent`) with *missing data = bad* would have caught it.
28. **A noisy composite.** **All alarms** → `lab2-web-outage` → **Actions** → **Edit** → change the condition to:

    ```
    ALARM("lab2-canary-failed") OR ALARM("lab2-alb-5xx") OR ALARM("lab2-tg-unhealthy")
    ```

    Save it, then repeat drill 1 (step 19). This time you're paged for a single unhealthy server that no user noticed. Restore web-b's health file, then put back the condition from step 18.
    > 💡 Every page should need a human **right now**. Everything else belongs in a ticket, a chat channel or a dashboard.
29. **The canary stops.** **Synthetics Canaries** → select `lab2-www` → **Actions** → **Stop**. Within about 10–20 minutes, `lab2-canary-failed` goes **In alarm** because its data is missing, and the composite emails you. Then **Actions** → **Start**; both alarms return to **OK** after the next successful run.
    > 💡 For planned maintenance, make silence a decision instead of an accident: give the composite an **actions suppressor**, or disable the alarm actions for the maintenance window.

### ✅ Success criteria

- [ ] The CloudWatch agent runs on both servers, installed and configured with Run Command from `AmazonCloudWatch-lab2-web`, without SSH
- [ ] `/lab2/web/access` and `/lab2/web/error` keep data for 1 week with one stream per instance, and the `CWAgent` memory and disk metrics have data
- [ ] Logs Insights answered "which paths and status codes?" for the web tier and "who logged in, and how many attempts failed?" for the database
- [ ] `Http4xx` counted your 404s, and `lab2-web-4xx-spike` emailed you
- [ ] `lab2-www` passes, and you saw one of its failed runs (with its logs) in drill 2
- [ ] You can explain why drill 1 sent no email and drill 2 sent exactly one
- [ ] `lab2-web-a-cpu-anomaly` fired without you choosing a CPU threshold
- [ ] `lab2-ops` shows requests, p50/p99 latency, the 5xx %, memory for every server, the database, alarm status, the top paths and the canary
- [ ] Stopping web-b sent a one-line, readable EventBridge email
- [ ] You can explain each Part G failure and how you'd detect it in production

<details><summary>💡 Hints</summary>

- *"Run Command fails, or my instances aren't in the list"* → Systems Manager → **Fleet Manager**: both instances must be **Online** managed nodes. That needs `AmazonSSMManagedInstanceCore` on `lab2-ec2-role` and a network path to Systems Manager (here: a public subnet and a public IP). **View output** shows the exact error.
- *"No log groups and no `CWAgent` metrics"* → on the instance, check `sudo systemctl status amazon-cloudwatch-agent` and the agent log (path in step 27). The usual causes are a JSON typo, a parameter name without the `AmazonCloudWatch-` prefix, or the policy from step 2 missing.
- *"Metrics arrive, but no logs"* → your config probably has `"run_as_user": "cwagent"`, and that user can't read `/var/log/httpd`. Remove it from the parameter and run `AmazonCloudWatch-ManageAgent` again.
- *"The metric filter has no data"* → it doesn't backfill, so make new 404s after creating it. Check the pattern with **Test pattern**; Apache's combined format has exactly 9 fields.
- *"Logs Insights returns nothing"* → widen the time range, check that the right log group is selected, and confirm its streams are still receiving lines.
- *"The canary fails from its very first run"* → read the run's **Logs**. Track B: the URL must be `http://<ALB_DNS>/`, and the `heartbeat-root` rule must exist. Track A: `https://www.<DOMAIN>/` must open in your own browser with a trusted 🔒.
- *"The anomaly alarm stays in Insufficient data"* → a new model can take up to 3 hours. Do step 21 at the end of the task.
- *"The composite alarm won't save"* → the child names must match exactly, inside straight double quotes (`"`), not curly ones.
- *"No EventBridge email"* → check the rule's **Monitoring** tab. If **Invocations** rises but no email arrives, check the subscription and your spam folder. If **FailedInvocations** rises, check the topic's access policy and the template's quotes.
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **Why do you need the CloudWatch agent when EC2 already sends metrics?** EC2's built-in metrics come from the hypervisor, outside the OS: CPU, network, disk I/O and status checks. Memory use, disk-space use and application log files live inside the OS, so only an agent running there can send them.
2. **Logs Insights or a metric filter?** Logs Insights answers ad hoc questions (investigations, post-mortems) and is billed per GB scanned. A metric filter watches continuously and cheaply, but counts only events that arrive after you create it. Investigate with Insights, then turn the question you keep asking into a metric filter and an alarm.
3. **What are the four ways an alarm can treat missing data, and when do you use each?** *missing* (the default: missing points are skipped, and if all of them are missing the alarm goes to **Insufficient data**), *notBreaching* (missing is good), *breaching* (missing is bad) and *ignore* (keep the current state). Use *breaching* for heartbeats, canaries, agents and batch jobs, where silence is the problem. Use *notBreaching* for metrics that exist only when something goes wrong, such as `HTTPCode_ELB_5XX_Count`.
4. **What does "3 out of 5 datapoints" mean, and why use it?** The alarm fires when any 3 of the last 5 periods breach. It ignores one-off blips but still catches a metric that flaps, so you get fewer false alarms without missing real problems.
5. **Why put a composite alarm in front of the child alarms?** It pages only when a combination of signals means users are affected, it sends one notification per incident instead of one per child, and an actions suppressor can silence it during planned maintenance.
6. **Why alarm on p99 latency instead of the average?** The average hides the slow tail: a few very slow requests barely move it. p99 tells you what the slowest 1% of users experience, and they're the ones who complain first.
7. **How is a canary different from an ALB health check?** A health check runs inside the VPC, checks one target at a time and decides where the ALB routes traffic. A canary tests the whole user path from the internet: DNS, the certificate, the ALB, the routing rules and the page itself. Only the canary catches an expired certificate or a broken DNS record.
8. **When do you use a static threshold, and when anomaly detection?** A static threshold when you know the limit (disk 90% full, more than N errors a minute). Anomaly detection when "normal" changes with the time of day or the day of the week, like traffic or CPU on a busy service.
9. **How do you keep logs for years without paying CloudWatch prices?** Keep CloudWatch retention short, and stream the logs out with a subscription filter (to Firehose and then S3, or to OpenSearch or Lambda), or run an export task to S3. S3 lifecycle rules then move old logs to Glacier.
10. **An alarm was deleted, or its actions were disabled, and nobody admits it. How do you find out who did it?** CloudTrail records `DeleteAlarms`, `PutMetricAlarm` and `DisableAlarmActions` with the caller's identity, the time and the source IP. With a trail that's logging, an EventBridge rule on these calls (*AWS API Call via CloudTrail*) can alert you the moment it happens.
</details>

🧹 **Cleanup:**
- **Delete now (Task 6):**
  - The canary: **Synthetics Canaries** → `lab2-www` → **Actions** → **Stop**, then **Delete**, and tick the option to delete its IAM role and policy. Then delete its log group `/aws/lambda/cwsyn-lab2-www-…`, and empty and delete the results bucket `cw-syn-results-<ACCOUNT_ID>-<REGION>` unless other canaries use it.
  - The alarms: the composite `lab2-web-outage` **first**, then the other five.
  - The rule `lab2-ec2-state` (before you terminate the instances, or every termination emails you), the dashboard `lab2-ops`, the parameter `AmazonCloudWatch-lab2-web`, and the log groups `/lab2/web/access` and `/lab2/web/error` (the metric filter goes with them).
- **Delete now (no later task uses the web tier or the database):**
  - The `www` alias record, then `lab2-alb`, then the target groups `lab2-tg-web` and `lab2-tg-api`.
  - Terminate `lab2-web-a` and `lab2-web-b`.
  - `lab2-pg`: **Modify** → untick **Enable deletion protection** → **Apply immediately**. Then **Actions** → **Delete**: no final snapshot, and don't retain automated backups. Its `rds!db-…` master secret is deleted with it.
  - The snapshot `lab2-pg-manual-1`, the event subscription `lab2-db-events` and the log group `/aws/rds/instance/lab2-pg/postgresql`.
  - The CloudShell VPC environment `lab2-vpc-shell`, and the bucket `lab2-alb-logs-<SUFFIX>` (empty it first).
  - Security groups, the DB subnet group, the parameter group and the launch template cost nothing; the master cleanup removes them.
- **Keep for Task 7:** the F0 foundation (`lab2-vpc` with its EKS subnet tags, `lab2-alerts`, `lab2-ec2-role`), `lab2-data-<SUFFIX>` with `alias/lab2-s3`, and your hosted zone and ACM certificate (the capstone reuses them).
- **Pausing?** Stop the canary, web-a, web-b and `lab2-pg`. Away for more than a day? Delete the ALB too; the ▶️ note at the top of this task shows how to recreate it.

🎤 **Interview takeaway:** *"I install the CloudWatch agent with Systems Manager, from a config kept in Parameter Store, so every server ships the same memory, disk and log data, and I set log retention on day one. I investigate with Logs Insights, and anything I need to watch continuously becomes a metric filter and an alarm. A synthetic canary tests the real user path from outside. Child alarms for 5xx errors, unhealthy hosts and the canary feed a composite alarm that pages only when users are affected, which keeps alarm fatigue down. I use percentiles for latency, anomaly detection for metrics with a daily rhythm, missing-data-as-breaching for heartbeats, and EventBridge for state changes. And I break the monitoring on purpose to prove we'd notice."*

---

<a id="task-7"></a>
## Task 7 — ECR + EKS: From Image Supply Chain to an Auto Mode Cluster with ALB Ingress & Pod Identity

**Level:** 🔴→🟣 · **Time:** 4–5 h · **💲 Cost:** ~$0.25–0.40 per hour while it runs (EKS control plane $0.10/h; NAT gateway ≈ $0.045/h + $0.045/GB processed; 2–3 Auto Mode nodes at the EC2 price plus the Auto Mode management fee; the Ingress ALB ≈ $0.0225/h; $0.005/h per public IPv4 address), plus pennies for ECR storage, Container Insights and one secret. **Finish and clean up in one day** · **Services:** ECR (repositories, scanning, lifecycle policies, pull-through cache, replication), EKS (Auto Mode, access entries, Pod Identity, add-ons), ELB, VPC (NAT gateway), IAM, Secrets Manager, CloudWatch Container Insights, S3, KMS
**Read first:** [AWS_Containers_Master_Guide.md](./AWS_Containers_Master_Guide.md) Part 2 (ECR: Topics 2.1–2.9 and 2.12), Part 5 (EKS: Topics 5.1–5.3, 5.6–5.9, 5.14, 5.17, 5.18, 5.21, 5.24 and 5.26), Topic 7.1 (Container Insights) and Part 11 (troubleshooting), then [AWS_Secrets_Manager_Mastery.md](./AWS_Secrets_Manager_Mastery.md) §15 (Kubernetes integration) and [AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md](./AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md) Appendix G (Container Insights)

🏢 **Real-world context:** Most teams now ship software as container images and run them on Kubernetes. A DevOps or platform engineer owns the whole path from `docker push` to a pod serving users:
- a **private registry** with guardrails: tags nobody can overwrite, CVE scans on every push, automatic cleanup, and a cache for public images so a Docker Hub rate limit or outage can't block a deploy
- a **cluster** whose nodes are launched, patched, scaled and replaced for you, so your time goes into workloads instead of servers
- **access control** that maps IAM identities to Kubernetes permissions: a developer can look at their namespace but can't delete production
- **IAM for pods**, so each app gets exactly the AWS permissions it needs, with no access keys anywhere
- an **Ingress** that turns a few lines of YAML into an ALB, and **rollouts** that don't drop a single request
- **autoscaling** at two levels (pods and nodes), and **observability** for both

🎯 **Goal:** By the end you will have:
- an ECR repository that is immutable, KMS-encrypted and scanned on push, with a lifecycle policy you tested before you turned it on
- a pull-through cache rule, so public images come through your own registry
- an EKS **Auto Mode** cluster that started with **zero nodes** and launched nodes only when pods needed them
- a read-only viewer role limited to one namespace by an **access entry**, and proof of what it can't do
- an app exposed by an **Ingress** that created an internet-facing ALB with pod IPs as its targets
- a rolling update and a rollback under a request loop, with zero failed requests
- a pod that reads S3 through **EKS Pod Identity** (no keys), and a pod without it that gets nothing
- Container Insights metrics and logs, plus pod autoscaling (HPA) and node autoscaling, up and back down
- a Secrets Manager secret mounted into a pod as a file by the Secrets Store CSI driver
- broken the image, the tag, the CPU architecture, the pod's IAM and the readiness probe, and fixed each one

> ▶️ Task 6 removed the web tier and the database. This task needs only the F0 foundation (`lab2-vpc` with its EKS subnet tags) and `lab2-data-<SUFFIX>` from Task 1. Run commands in the **normal** CloudShell tab, and check first that it has Docker: `docker version`. If the command isn't found, see the hint *"CloudShell has no Docker"*. The cluster takes about 15 minutes to create, so **start it first** (step 1) and do Parts B and C while it builds.

### 🖥️ Part A — Start the cluster, then give the private subnets a way out

1. **Start the cluster first.** EKS → **Clusters** → **Create cluster** → **Quick configuration (with EKS Auto Mode)**:
   - **Name** `lab2-eks` · keep the default **Kubernetes version**.
   - **Cluster IAM role:** **Create recommended role** → in the IAM tab that opens, accept the defaults → **Create role** (it's named `AmazonEKSAutoClusterRole`). Back in the EKS tab, click the refresh icon and select it.
   - **Node IAM role:** the same again; this one is `AmazonEKSAutoNodeRole`.
   - **VPC** `lab2-vpc`. The **subnets** fill in; check that only the two **private** subnets are selected.
   - Open **View quick configuration defaults** and read what you're getting (endpoint access, node pools, and which settings you can change later) → **Create**.
   > 👀 Open `AmazonEKSAutoNodeRole` in IAM: it has only `AmazonEKSWorkerNodeMinimalPolicy` and `AmazonEC2ContainerRegistryPullOnly`. Nodes can join the cluster and pull images, and that's all. Your apps get their own permissions in Part F, not the node's.
   > 💡 **Auto Mode** means AWS runs the parts of a cluster you'd otherwise install, patch and upgrade yourself: node provisioning and scaling (Karpenter), the VPC CNI, kube-proxy, CoreDNS, the EBS CSI driver, the Pod Identity agent and the load balancer controller. You still own your workloads (their requests, probes and rollouts), IAM and the network. Until a pod needs a node, you pay only for the control plane.
2. **A NAT gateway.** Auto Mode puts nodes in the private subnets, and they need outbound access to reach the EKS API, ECR and other AWS services. F0 has no NAT, so add one. VPC → **NAT gateways** → **Create NAT gateway**:
   - **Name** `lab2-nat-a` · **Subnet** `lab2-subnet-public1-<az>` · **Connectivity type** *Public*. If the console asks for an availability mode, choose the **zonal** one.
   - **Allocate Elastic IP** → **Create NAT gateway**. Wait for **Available** (1–2 minutes).
3. **Route the private subnets through it.** VPC → **Route tables** → `lab2-rtb-private1-<az>` → **Routes** → **Edit routes** → **Add route**: destination `0.0.0.0/0` → target **NAT gateway** `lab2-nat-a` → **Save changes**. Repeat for `lab2-rtb-private2-<az>`.
   > 👀 Both private route tables already have a `pl-…` route to the S3 gateway endpoint from F0. ECR stores image layers in S3, so layer downloads take that free route instead of the NAT gateway, which charges per GB.
   > 💡 Nodes in private subnets must reach the EKS API, ECR, S3, STS, EKS Auth (for Pod Identity) and CloudWatch Logs. Production clusters use one NAT gateway **per AZ** (a single NAT is a single point of failure, and cross-AZ traffic costs money), or **VPC interface endpoints** for each of those services and no internet route at all. One NAT is a lab shortcut.

### 🖥️ Part B — A private registry with guardrails

4. **The repository.** ECR → **Private registry** → **Repositories** → **Create repository**:
   - **Repository name** `lab2/web`. The `lab2/` prefix groups related repositories, and the filters in steps 5 and 11 use it.
   - **Image tag mutability:** **Immutable**; leave the exclusion box empty.
   - **Encryption configuration:** **AWS KMS** → keep the default AWS managed key `aws/ecr` → **Create**.
   - Copy the repository **URI**, `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/lab2/web`. This task calls it `<ECR_URI>`.
   > 💡 With **immutable tags**, `v3` is always the same image: nobody can push something different under a tag that's already in production, and a rollback really goes back. The exclusion box lets chosen tags, such as `latest`, stay mutable. **Encryption** is fixed when you create a repository; changing it means a new repository and copying the images. AES-256 is the default. KMS adds a CloudTrail record of every key use, and a customer managed key would add your own key policy, rotation and cross-account control, for the price of the key and its KMS calls.
5. **Scan on push.** **Private registry** → **Scanning** → **Edit** → **Basic scanning** → under **Scan on push filters**, add the filter `lab2/*` → **Save**.
   > 💡 Without a filter, basic scanning runs only when you start it by hand. **Basic** scanning checks the image's OS packages against a CVE database once, on push. **Enhanced** scanning hands the job to Amazon Inspector: it also checks language packages (pip, npm, Maven, Go modules and more), **rescans continuously** as new CVEs are published, and charges per image. Production registries usually use Enhanced and send the findings to Security Hub or a ticketing system.
6. **A pull-through cache for public images.** **Private registry** → **Pull through cache** → **Add rule** → **Upstream registry** *Amazon ECR Public* → **Next** → cache repository prefix `ecr-public` → **Next** → **Create**.
   > 💡 Now `<ACCOUNT_ID>.dkr.ecr.<REGION>.amazonaws.com/ecr-public/<path>` serves `public.ecr.aws/<path>` through **your** registry. The first pull copies the image into a private repository, and later pulls come from your copy. Deploys keep working through upstream rate limits and outages, your scanning and lifecycle rules cover public images too, and your nodes pull only from ECR. Authenticated upstreams such as Docker Hub and GitHub Container Registry also work; their credentials go in a Secrets Manager secret whose name starts with `ecr-pullthroughcache/`.

### 🖥️ Part C — Build, push, cache and clean up images

7. **🔧 Necessary CLI** (the console can't build images or log Docker in to ECR). In the **normal** CloudShell tab, replace `<REGION>` and run:

   ```bash
   export AWS_PAGER="" REGION=<REGION>
   ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
   ECR=$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com
   uname -m
   docker version --format '{{.Server.Version}}'
   aws ecr get-login-password --region $REGION | docker login --username AWS --password-stdin $ECR
   echo "export AWS_PAGER='' REGION=$REGION ACCOUNT_ID=$ACCOUNT_ID ECR=$ECR" > ~/lab2-env.sh
   ```

   You should see `x86_64`, a Docker version and **Login Succeeded**. The architecture matters: Auto Mode's default node pool runs only x86_64 (amd64) nodes, and an image runs only on the architecture it was built for (step 32). The last line saves your variables, so run `source ~/lab2-env.sh` in every new CloudShell session or tab. The login lasts 12 hours; if a push later fails with `no basic auth credentials` or an expired token, run the login line again.
8. **Build and push four versions** of a tiny nginx image whose page shows its version and the pod that served it:

   ```bash
   mkdir -p ~/lab2-web && cd ~/lab2-web
   cat > default.conf <<'EOF'
   server {
       listen 80;
       location = /healthz { access_log off; return 200 "ok\n"; }
       location / { default_type text/plain; return 200 "lab2-web __VERSION__ | pod $hostname\n"; }
   }
   EOF
   cat > Dockerfile <<'EOF'
   FROM public.ecr.aws/docker/library/nginx:stable-alpine
   ARG VERSION=v1
   COPY default.conf /etc/nginx/conf.d/default.conf
   RUN sed -i "s/__VERSION__/${VERSION}/" /etc/nginx/conf.d/default.conf
   EOF
   for v in v1 v2 v3 v4; do
     docker build --build-arg VERSION=$v -t $ECR/lab2/web:$v . && docker push $ECR/lab2/web:$v
   done
   ```

   Then open ECR → `lab2/web` → **Images**: four tags, each with a **digest**, a size and a **scan status**. Open `v4` and read its **vulnerabilities**: each finding has a severity and names the package to update (an empty list is a good result too).
   > 👀 A **tag** is a label you choose. The **digest** (`sha256:…`) is a hash of the image content, so it can never point to anything else. Production manifests often pin `image@sha256:…` for that reason.
   > 💡 Every push after `v1` prints `Layer already exists` for most layers. All four images share the nginx base layers and differ in one small layer, so ECR stores (and bills) the shared layers only once.
9. **Pull through the cache.** Run `docker pull $ECR/ecr-public/docker/library/busybox:latest`. Back in **Repositories**, a new repository, `ecr-public/docker/library/busybox`, has appeared by itself.
   > 👀 Your nodes can use the cache too: the node role's `AmazonEC2ContainerRegistryPullOnly` policy includes `ecr:BatchImportUpstreamImage`, which lets a pull fetch an image from the upstream registry into your cache. Part G runs this busybox image on the cluster.
10. **Test a lifecycle policy before you trust it.** ECR → **Repositories** → select `lab2/web` → **Actions** → **Lifecycle policies** → **Edit test rules** → **Create rule**:
    - Rule 1: **Rule priority** `1` · **Rule description** `expire untagged after 1 day` · **Image status** *Untagged* · **Match criteria** *Days since image created* `1` · **Rule action** *Expire* → **Save**.
    - Rule 2: **Rule priority** `2` · **Rule description** `keep the newest 3 v* images` · **Image status** *Tagged (prefix matching)*, tag prefix `v` · **Match criteria** *Image count* `3` · **Rule action** *Expire* → **Save**.
    - **Save and run test**. Under **Image matches for test lifecycle rules**, only `v1` would expire.
    - Happy with that? **Apply as lifecycle policy**. Matching images expire within 24 hours.
    > 💡 Lifecycle rules don't know what's deployed. If a cluster still runs an image when it expires, nothing happens at first; then a pod gets rescheduled (a node is replaced, or the app scales out) and fails with `ImagePullBackOff`. Keep enough images, or keep the tags you deploy out of the rules.
11. **Stretch — replication and repository policies.**
    - **Private registry** → **Settings** → under **Replication configuration**, **Edit** → **Add replication rule** → choose **cross-Region** replication → **Next** → destination Region `<DR_REGION>` → **Next** → add a filter on the repository name prefix `lab2/` → **Next** → review → **Submit**.
    - Only images pushed **after** the rule exists are replicated, so push a fifth version: `docker build --build-arg VERSION=v5 -t $ECR/lab2/web:v5 . && docker push $ECR/lab2/web:v5`. A few minutes later, switch the console to `<DR_REGION>`: `lab2/web` is there, with `v5`.
    - Back in your Region, your lifecycle policy will now expire `v1` and `v2`, keeping the newest three. Later steps use only `v3` and `v4`.
    - Open `lab2/web` → **Permissions**: it's empty. Inside one account, IAM policies alone decide who can push and pull. A **repository policy** is for **other** accounts (for example, letting a production account pull images built in a tools account with `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` and `ecr:BatchCheckLayerAvailability`) or for explicit Deny statements.
    > 💡 Replicate images to the Region you'd fail over to, so your DR cluster doesn't depend on ECR in the failed Region. A lifecycle policy acts only in its own Region: unless you turn on replication of deletes, give the DR repository its own policy.

### 🖥️ Part D — Explore the cluster and control who gets in

12. **Explore the new cluster.** When `lab2-eks` shows **Active**, walk through the cluster page's left menu:
    - **Overview:** the Kubernetes version, the API server endpoint, and EKS Auto Mode enabled.
    - **Compute** → **Nodes** tab: **empty**. Nothing needs to run yet, so there are no nodes and no EC2 cost.
    - **Networking:** the private subnets and the **cluster security group**.
    - **Add-ons:** few or none. The components Auto Mode runs for you aren't listed as add-ons.
    - **Access** → **Access entries** tab: your own identity with `AmazonEKSClusterAdminPolicy` (whoever creates the cluster gets admin by default), plus entries Auto Mode created for its roles, such as `AmazonEKSAutoNodeRole`, which lets nodes join.
    > 👀 Older guides give IAM identities access by editing the `aws-auth` ConfigMap. This cluster uses **access entries** instead: they're EKS API objects, so you manage them in the console, CloudFormation or Terraform and see every change in CloudTrail, and a typo in a ConfigMap can no longer lock everyone out.
13. **A role for a read-only teammate.** IAM → **Roles** → **Create role** → **AWS account** → **This account** → **Next** → attach **no** policies → **Next** → name `lab2-eks-viewer` → **Create role**. Open it → **Add permissions** → **Create inline policy** → **JSON**:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "EksConsoleAndKubeconfig",
          "Effect": "Allow",
          "Action": ["eks:Describe*", "eks:List*", "eks:AccessKubernetesApi"],
          "Resource": "*"
        }
      ]
    }
    ```

    Name it `lab2-eks-console-view` → **Create policy**.
    > 💡 EKS access has **two layers**. IAM decides which **AWS API** calls you can make: `eks:DescribeCluster` (which `aws eks update-kubeconfig` needs) and `eks:AccessKubernetesApi` (which the console needs to show Kubernetes objects). Kubernetes authorization, here the access entry from step 14, decides what you can do **inside** the cluster. You need both.
14. **Give the role read-only access to one namespace.** EKS → `lab2-eks` → **Access** → **Access entries** → **Create access entry**:
    - **IAM principal ARN** `arn:aws:iam::<ACCOUNT_ID>:role/lab2-eks-viewer` · **Type** *Standard* → **Next**.
    - **Add access policy:** **Policy name** `AmazonEKSViewPolicy` · **Access scope** *Kubernetes namespace* · **Namespace** `lab2` → **Add policy** → **Next** → **Create**.
    > 💡 An access policy works like a Kubernetes RoleBinding (namespace scope) or ClusterRoleBinding (cluster scope) to a ready-made role. `AmazonEKSViewPolicy` can read most objects, but not Secrets. For finer control, give the access entry **Kubernetes groups** instead and bind those groups to your own RBAC Roles. The `lab2` namespace doesn't exist yet; step 16 creates it.
15. **🔧 Necessary CLI** (changes to a cluster's workloads are made with kubectl). Connect as yourself:

    ```bash
    source ~/lab2-env.sh
    aws eks update-kubeconfig --name lab2-eks --region $REGION --alias lab2-admin
    kubectl get nodes
    kubectl get nodepools
    kubectl get pods -A
    kubectl version
    ```

    - `get nodes` says **No resources found**, and `get pods -A` shows little or nothing: Auto Mode runs CoreDNS, kube-proxy and the CNI as part of its managed nodes, not as pods you can see.
    - `get nodepools` lists `general-purpose` and `system`, the Karpenter node pools Auto Mode created.
    - `kubectl version` shows the client and server versions. kubectl supports one minor version of difference either way.
    > 👀 Open `~/.kube/config`: there's no password or token in it, only a command (`aws eks get-token`) that turns your current IAM credentials into a short-lived token every time kubectl runs.

### 🖥️ Part E — Deploy, expose with an Ingress, and roll out safely

16. **🔧 Deploy the app.** One file creates a namespace, a Deployment, a Service and an Ingress. The heredoc is **unquoted** (`<<EOF`), so the shell fills in `$ECR`:

    ```bash
    cd ~/lab2-web
    cat > web.yaml <<EOF
    apiVersion: v1
    kind: Namespace
    metadata:
      name: lab2
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: web
      namespace: lab2
    spec:
      replicas: 2
      selector:
        matchLabels:
          app: web
      strategy:
        type: RollingUpdate
        rollingUpdate:
          maxUnavailable: 0
          maxSurge: 1
      template:
        metadata:
          labels:
            app: web
        spec:
          topologySpreadConstraints:
            - maxSkew: 1
              topologyKey: topology.kubernetes.io/zone
              whenUnsatisfiable: DoNotSchedule
              labelSelector:
                matchLabels:
                  app: web
          containers:
            - name: web
              image: $ECR/lab2/web:v3
              ports:
                - containerPort: 80
              resources:
                requests:
                  cpu: 100m
                  memory: 64Mi
                limits:
                  memory: 128Mi
              readinessProbe:
                httpGet:
                  path: /healthz
                  port: 80
                periodSeconds: 5
              livenessProbe:
                httpGet:
                  path: /healthz
                  port: 80
                initialDelaySeconds: 10
                periodSeconds: 10
              lifecycle:
                preStop:
                  exec:
                    command: ["sleep", "10"]
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: web
      namespace: lab2
    spec:
      selector:
        app: web
      ports:
        - port: 80
          targetPort: 80
    ---
    apiVersion: eks.amazonaws.com/v1
    kind: IngressClassParams
    metadata:
      name: lab2-alb
    spec:
      scheme: internet-facing
    ---
    apiVersion: networking.k8s.io/v1
    kind: IngressClass
    metadata:
      name: lab2-alb
    spec:
      controller: eks.amazonaws.com/alb
      parameters:
        apiGroup: eks.amazonaws.com
        kind: IngressClassParams
        name: lab2-alb
    ---
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: web
      namespace: lab2
      annotations:
        alb.ingress.kubernetes.io/healthcheck-path: /healthz
    spec:
      ingressClassName: lab2-alb
      rules:
        - http:
            paths:
              - path: /*
                pathType: ImplementationSpecific
                backend:
                  service:
                    name: web
                    port:
                      number: 80
    EOF
    kubectl apply -f web.yaml
    ```

    > 💡 What each object does:
    > - **Deployment:** keeps 2 copies (replicas) of the pod running and replaces them gradually on every change. `maxUnavailable: 0` with `maxSurge: 1` means *start one new pod and wait until it's ready before stopping an old one*. The **topology spread** rule puts the replicas in different AZs. **Requests** are what the scheduler reserves for the pod (and what Auto Mode uses to size nodes); the memory **limit** is where the container gets killed. The **readiness probe** decides when a pod receives traffic, the **liveness probe** decides when it's restarted, and **preStop** keeps a stopping pod serving for 10 more seconds while the ALB stops sending it requests.
    > - **Service:** a stable name (`web.lab2.svc.cluster.local`) and virtual IP in front of whichever pods carry the label `app: web`.
    > - **IngressClassParams + IngressClass:** tell Auto Mode's built-in load balancer controller to create **internet-facing** ALBs for every Ingress of this class.
    > - **Ingress:** HTTP routing rules. The controller turns them into an ALB, a listener, a rule and a target group, and keeps those in sync with the pods.
17. **Watch nodes appear for your pods.**

    ```bash
    kubectl get pods -n lab2 -w
    ```

    The pods stay **Pending** for a minute or two, then turn **Running**. Press Ctrl+C, then:

    ```bash
    kubectl get nodeclaims
    kubectl get nodes -L topology.kubernetes.io/zone,node.kubernetes.io/instance-type,karpenter.sh/capacity-type
    ```

    In the console, **Compute** → **Nodes** shows two nodes in two different AZs, and **Resources** → **Workloads** → **Pods** shows your two pods. EC2 → **Instances** lists the nodes as well, but EKS manages them: there's no SSH, you can't change them, and EKS replaces each one within 21 days with a freshly patched node.
    > 👀 That was **Karpenter**, running inside Auto Mode. It saw Pending pods, read their requests and the topology spread rule, and launched right-sized on-demand instances in the right AZs. A **NodeClaim** is its record of each launch. There's no node group and no Auto Scaling group.
18. **Find the ALB the Ingress created.**

    ```bash
    kubectl get ingress -n lab2 -w
    ```

    After a minute or two, **ADDRESS** shows a DNS name; press Ctrl+C. In EC2 → **Load Balancers**, a new ALB (usually named `k8s-…`) sits in the **public** subnets, which the controller found through the `kubernetes.io/role/elb` tag from F0-3:
    - **Listeners and rules:** HTTP:80, with a rule for `/*`.
    - Its **target group:** target type **IP**, and the targets are your **pod IPs**, not instance IDs. Wait until both are **healthy**; the ALB checks `/healthz`, as the annotation asked.

    Then save the address and send a few requests:

    ```bash
    ING=$(kubectl get ingress web -n lab2 -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
    echo "ING=$ING" >> ~/lab2-env.sh
    for i in 1 2 3 4 5 6; do curl -s http://$ING/; done
    ```

    You get `lab2-web v3 | pod web-…`, alternating between the two pod names. A brand-new ALB's DNS name can take a few minutes to resolve.
    > 💡 With **IP targets**, the ALB sends traffic straight to the pods. **Instance** targets would send it to a NodePort on each node, with one more hop inside the cluster. On a cluster without Auto Mode, you'd install the **AWS Load Balancer Controller** yourself (with Helm and its own IAM role); Auto Mode has one built in, which is why the IngressClass names the controller `eks.amazonaws.com/alb`.
19. **A rolling update with zero downtime.** Open a **second** CloudShell tab (**Actions**, or the **+** menu → **New tab**) and start a request loop there. `-f` makes curl treat HTTP errors such as 502 as failures:

    ```bash
    source ~/lab2-env.sh
    while true; do curl -sf -m 2 http://$ING/ || echo "FAILED"; sleep 0.5; done
    ```

    In the first tab, roll out `v4`, then roll it back:

    ```bash
    kubectl set image deployment/web web=$ECR/lab2/web:v4 -n lab2
    kubectl rollout status deployment/web -n lab2
    kubectl rollout history deployment/web -n lab2
    kubectl rollout undo deployment/web -n lab2
    kubectl rollout status deployment/web -n lab2
    ```

    The loop switches from `v3` to `v4` and back, and never prints `FAILED`. During a rollout, refresh the target group's **Targets** tab: new pod IPs register, and old ones show **draining** before they disappear.
    > 💡 Three settings made this safe: `maxUnavailable: 0` (old pods stay until new ones are ready), the readiness probe (a new pod gets traffic only once `/healthz` answers), and `preStop` (a stopping pod keeps serving while the ALB deregisters it). Without `preStop` you'd see occasional 502s. A self-installed Load Balancer Controller can add **pod readiness gates** for an even tighter handshake. Also notice that `rollout undo` doesn't rewind anything: it creates a **new revision** from the old template, as `rollout history` shows.
20. **Prove the viewer's limits.** Add a second kubeconfig context that assumes `lab2-eks-viewer`. `update-kubeconfig` also switches you to the new context:

    ```bash
    aws eks update-kubeconfig --name lab2-eks --region $REGION --alias lab2-viewer \
      --role-arn arn:aws:iam::$ACCOUNT_ID:role/lab2-eks-viewer
    kubectl get pods -n lab2
    kubectl get pods -n kube-system
    kubectl auth can-i delete pods -n lab2
    kubectl auth can-i get secrets -n lab2
    kubectl config use-context lab2-admin
    ```

    - `get pods -n lab2` works.
    - `-n kube-system` is **Forbidden**, and the error names the user: the assumed `lab2-eks-viewer` role.
    - Both `can-i` checks answer **no**.
    - The last line switches you back to admin. **Don't skip it**, or the next steps fail with Forbidden.
    - Optional: in the console, **Switch role** to `lab2-eks-viewer` and open the cluster's **Resources** page. You can see the pods in `lab2`, but not other namespaces' objects. Switch back afterwards.
    > 💡 When kubectl says **Forbidden** or **Unauthorized**, first run `kubectl config current-context` and `aws sts get-caller-identity`. Half of all cluster access problems are the wrong context or the wrong identity.

### 🖥️ Part F — IAM for pods with EKS Pod Identity

21. **A role that pods can assume.** IAM → **Roles** → **Create role** → **AWS service** → use case **EKS** → **EKS - Pod Identity** → **Next** → attach no policies → name `lab2-pod-s3-reader` → **Create role**. Open its **Trust relationships** tab: the principal is the service `pods.eks.amazonaws.com`, allowed `sts:AssumeRole` and `sts:TagSession`. Then **Add permissions** → **Create inline policy** → **JSON**. Copy `<KEY_ID>` from `alias/lab2-s3`'s ARN in KMS, as in Task 1 step 8:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "ListTheBucket",
          "Effect": "Allow",
          "Action": "s3:ListBucket",
          "Resource": "arn:aws:s3:::lab2-data-<SUFFIX>"
        },
        {
          "Sid": "ReadObjects",
          "Effect": "Allow",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::lab2-data-<SUFFIX>/*"
        },
        {
          "Sid": "DecryptOnlyThroughS3",
          "Effect": "Allow",
          "Action": "kms:Decrypt",
          "Resource": "arn:aws:kms:<REGION>:<ACCOUNT_ID>:key/<KEY_ID>",
          "Condition": {
            "StringEquals": { "kms:ViaService": "s3.<REGION>.amazonaws.com" }
          }
        }
      ]
    }
    ```

    Name it `lab2-read-data-bucket` → **Create policy**.
    > 💡 There are two ways to give pods an IAM role. **IRSA** (IAM Roles for Service Accounts) needs an OIDC provider for each cluster, and each role's trust policy must name the cluster's OIDC URL, the namespace and the service account. **Pod Identity** roles trust one service principal, so the **same role** works in any cluster, and the link between a role and a service account is an EKS API object (step 22). Both give pods short-lived credentials. Use Pod Identity on new clusters unless something specifically needs IRSA.
22. **Link the role to a service account.** EKS → `lab2-eks` → **Access** → **Pod Identity** tab → under **Pod Identity associations**, **Create** → **IAM role** `lab2-pod-s3-reader` · **Kubernetes namespace** `lab2` · **Kubernetes service account** `s3-reader` → **Create**.
    > 💡 The service account doesn't exist yet, and that's fine. The association is an AWS object, controlled by IAM and recorded in CloudTrail, so a developer can't grant their pod a role just by editing YAML. Only roles that trust `pods.eks.amazonaws.com` appear in the role list.
23. **🔧 Test it from a pod.** The pod runs the AWS CLI image, using the `s3-reader` service account. Replace `<SUFFIX>`:

    ```bash
    kubectl create serviceaccount s3-reader -n lab2
    kubectl run s3-test -n lab2 --image=public.ecr.aws/aws-cli/aws-cli:latest --restart=Never \
      --env AWS_DEFAULT_REGION=$REGION --overrides='{"spec":{"serviceAccountName":"s3-reader"}}' \
      --command -- sleep 3600
    kubectl wait pod/s3-test -n lab2 --for=condition=Ready --timeout=180s
    kubectl exec -n lab2 s3-test -- sh -c 'env | grep AWS_CONTAINER'
    kubectl exec -n lab2 s3-test -- aws sts get-caller-identity
    kubectl exec -n lab2 s3-test -- aws s3 ls s3://lab2-data-<SUFFIX>/reports/
    kubectl exec -n lab2 s3-test -- aws s3 cp s3://lab2-data-<SUFFIX>/reports/report.txt -
    kubectl exec -n lab2 s3-test -- aws s3 ls
    ```

    - `env` shows `AWS_CONTAINER_CREDENTIALS_FULL_URI` (`http://169.254.170.23/v1/credentials`, the Pod Identity agent on the node) and `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE` (a service account token mounted into the pod). EKS injected both because of the association.
    - `get-caller-identity` shows `assumed-role/lab2-pod-s3-reader/…`.
    - You can list `reports/` and print `report.txt`: it says `v1`, the version you rolled back to in Task 1. The SSE-KMS decryption worked through `kms:ViaService`.
    - `aws s3 ls` (list all buckets) fails with **AccessDenied**: the pod can do only what its role allows.
    > 💡 You wrote no credential code. AWS SDKs and the CLI find those two environment variables on their own and refresh the credentials before they expire. Pod Identity also attaches **session tags** (the cluster name, namespace, service account and more), so one shared role can use ABAC conditions, for example "only S3 keys under a prefix named after my namespace".
24. **A pod without the association gets nothing.**

    ```bash
    kubectl run no-sa -n lab2 --image=public.ecr.aws/aws-cli/aws-cli:latest --restart=Never \
      --env AWS_DEFAULT_REGION=$REGION --command -- sleep 3600
    kubectl wait pod/no-sa -n lab2 --for=condition=Ready --timeout=180s
    kubectl exec -n lab2 no-sa -- aws sts get-caller-identity
    kubectl delete pod no-sa -n lab2 --now
    ```

    It fails with **Unable to locate credentials**. The pod runs as the namespace's `default` service account, which has no association.
    > 👀 It didn't fall back to the **node's** role either. Auto Mode nodes enforce IMDSv2 with a hop limit of 1, so a pod, one network hop further away, can't reach the instance metadata service. On nodes you manage yourself, setting that limit is your job; without it, every pod can borrow the node role's permissions.
    > 💡 Credentials are injected when a pod **starts**. Create the association before you deploy; if you add one for an app that's already running, restart its pods (`kubectl rollout restart deployment/<name>`).

### 🖥️ Part G — Add-ons, Container Insights, autoscaling and mounted secrets

25. **Install three add-ons.** EKS → `lab2-eks` → **Add-ons** → **Get more add-ons** → tick:
    - **Amazon CloudWatch Observability**
    - **AWS Secrets Store CSI Driver provider**
    - **Metrics Server** (in the community add-ons section)

    → **Next**. For CloudWatch Observability, under **Add-on access**, choose **EKS Pod Identity** → **Create recommended role** (an IAM tab creates it; come back, refresh and select it). Keep the default versions → **Next** → **Create**. Wait until all three show **Active**.
    > 👀 **Access** → **Pod Identity** now also lists an association for the service account `cloudwatch-agent` in the namespace `amazon-cloudwatch`. The console set up Pod Identity for the add-on exactly as you did by hand in step 22.
    > 💡 **CloudWatch Observability** runs the CloudWatch agent and Fluent Bit on every node: node, pod and container metrics for **Container Insights**, and every container's logs into CloudWatch Logs. It also brings **Application Signals** (automatic APM for Java, Python, .NET and Node.js services, with service maps and SLOs), which this nginx demo doesn't use. The **Secrets Store CSI Driver provider** (ASCP) mounts Secrets Manager secrets into pods as files (step 29). **Metrics Server** supplies the CPU and memory numbers for `kubectl top` and the HPA.
26. **Container Insights.** Make sure the request loop in the second tab is still running; restart it if CloudShell timed out. After 5–10 minutes, open CloudWatch → **Container Insights** (under **Insights** or **Infrastructure monitoring** in the left menu) → cluster `lab2-eks`:
    - Drill down from the cluster to its nodes, then to the namespace `lab2` and its pods: CPU, memory, network and restarts for each.
    - **Log groups** → filter on `/aws/containerinsights/lab2-eks/`: **application** (your containers' stdout and stderr), **dataplane**, **host** and **performance**. If any shows retention **Never expire**, set it to **1 week**.
    - **Logs Insights** → log group `/aws/containerinsights/lab2-eks/application`:

      ```
      fields @timestamp, kubernetes.pod_name, log
      | filter kubernetes.namespace_name = "lab2"
      | sort @timestamp desc
      | limit 20
      ```

      You see nginx access-log lines from your request loop, each tagged with its pod's name. The ALB's health checks to `/healthz` are missing because `default.conf` switched off their access log, a common way to keep noise (and cost) out of the logs.
27. **🔧 Autoscaling at two levels.** Check that Metrics Server works, then create a HorizontalPodAutoscaler (HPA):

    ```bash
    kubectl top nodes
    kubectl top pods -n lab2
    cat > hpa.yaml <<'EOF'
    apiVersion: autoscaling/v2
    kind: HorizontalPodAutoscaler
    metadata:
      name: web
      namespace: lab2
    spec:
      scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: web
      minReplicas: 2
      maxReplicas: 6
      metrics:
        - type: Resource
          resource:
            name: cpu
            target:
              type: Utilization
              averageUtilization: 50
    EOF
    kubectl apply -f hpa.yaml
    ```

    - **Pods.** Generate load from inside the cluster with busybox, pulled through your cache, and watch the HPA:

      ```bash
      kubectl create deployment load -n lab2 --replicas=2 \
        --image=$ECR/ecr-public/docker/library/busybox:latest \
        -- sh -c 'while true; do wget -q -O- http://web.lab2.svc.cluster.local/ >/dev/null; done'
      kubectl get hpa -n lab2 -w
      ```

      Within a few minutes, **TARGETS** passes 50% and **REPLICAS** grows beyond 2. If the CPU stays low, run `kubectl scale deployment load -n lab2 --replicas=4`. Press Ctrl+C when you've seen enough.
    - **Nodes.** Give the load pods a large CPU request so they no longer fit, and add more of them:

      ```bash
      kubectl set resources deployment load -n lab2 --requests=cpu=500m
      kubectl scale deployment load -n lab2 --replicas=6
      kubectl get pods -n lab2
      kubectl get nodeclaims -w
      ```

      Some pods are **Pending**. Within a minute or so a new NodeClaim appears, a node joins, and the pods start. Watch it in **Compute** → **Nodes** too.
    - **Back down.** `kubectl delete deployment load -n lab2`. The HPA returns `web` to 2 replicas after its 5-minute scale-down window, and a few minutes later Auto Mode removes the empty or underused nodes (**consolidation**).
    > 💡 Two autoscalers work together. The **HPA** adds pods when their CPU use is high **relative to their requests**, and Auto Mode (Karpenter) adds nodes when pods can't be scheduled. Neither works well without sensible **requests**: with no CPU request, the HPA has no percentage to compute, and requests that are too small pack too many busy pods onto one node.
    > 👀 CloudTrail → **Event history** → filter on **Event name** `BatchGetImage`. Within about 15 minutes you see image pulls made by your nodes' role, `AmazonEKSAutoNodeRole`, including pulls from the busybox cache repository.
28. **A secret for a pod.** Secrets Manager → **Store a new secret** → **Other type of secret** → key `api_key`, value `demo-123` → **Encryption key** `aws/secretsmanager` → **Next** → name `lab2/eks/demo` → **Next** → **Next** → **Store**. Then:
    - IAM → **Create role** → **AWS service** → **EKS** → **EKS - Pod Identity** → no policies → name `lab2-pod-secrets` → **Create role**. Add an inline policy named `lab2-read-eks-demo-secret`:

      ```json
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "ReadOneSecret",
            "Effect": "Allow",
            "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
            "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:lab2/eks/demo-??????"
          }
        ]
      }
      ```

    - EKS → `lab2-eks` → **Access** → **Pod Identity** → **Create**: role `lab2-pod-secrets` · namespace `lab2` · service account `secret-reader`.
    > 👀 `aws/secretsmanager` is an AWS managed key, so the role needs no `kms:Decrypt` (Task 5, step 11). `-??????` matches the 6 random characters that Secrets Manager adds to every secret's ARN.
29. **🔧 Mount the secret as a file.** The heredoc is unquoted again, so the shell fills in `$REGION` and `$ECR`:

    ```bash
    cat > secret-demo.yaml <<EOF
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: secret-reader
      namespace: lab2
    ---
    apiVersion: secrets-store.csi.x-k8s.io/v1
    kind: SecretProviderClass
    metadata:
      name: lab2-demo-secret
      namespace: lab2
    spec:
      provider: aws
      parameters:
        region: $REGION
        usePodIdentity: "true"
        objects: |
          - objectName: "lab2/eks/demo"
            objectType: "secretsmanager"
            objectAlias: "demo.json"
    ---
    apiVersion: v1
    kind: Pod
    metadata:
      name: secret-demo
      namespace: lab2
    spec:
      serviceAccountName: secret-reader
      containers:
        - name: app
          image: $ECR/ecr-public/docker/library/busybox:latest
          command: ["sleep", "3600"]
          volumeMounts:
            - name: secrets
              mountPath: /mnt/secrets-store
              readOnly: true
      volumes:
        - name: secrets
          csi:
            driver: secrets-store.csi.k8s.io
            readOnly: true
            volumeAttributes:
              secretProviderClass: lab2-demo-secret
    EOF
    kubectl apply -f secret-demo.yaml
    kubectl wait pod/secret-demo -n lab2 --for=condition=Ready --timeout=180s
    kubectl exec -n lab2 secret-demo -- cat /mnt/secrets-store/demo.json
    ```

    - You see `{"api_key":"demo-123"}`.
    - Change the value: secret `lab2/eks/demo` → **Retrieve secret value** → **Edit** → `demo-456` → **Save**. Wait 2–3 minutes and `cat` the file again. Whether it has changed depends on the driver's **secret rotation** setting; note what yours does.
    - Recreate the pod (`kubectl delete pod secret-demo -n lab2`, then the `apply`, `wait` and `exec` lines again): the new pod always reads `demo-456`.
    > 💡 The CSI driver fetches the secret **when the pod starts**, with the pod's own Pod Identity role, and writes it to an in-memory volume (tmpfs), never to the node's disk or to etcd. If the pod can't fetch it, the pod doesn't start (`FailedMount`), which is better than starting without its password. The alternatives: the app calls the Secrets Manager **SDK** itself, so it always gets the current value and handles rotation (the Task 8 app does this), or the driver also syncs the value into a Kubernetes **Secret** (handy for environment variables, but then a copy lives in etcd).

### 🧪 Part H — Break-it experiments (predict first, then try)

Keep the request loop running in the second tab throughout, and run `source ~/lab2-env.sh` first in any new tab.

30. **An image that doesn't exist.** `kubectl set image deployment/web web=$ECR/lab2/web:v9 -n lab2`, then `kubectl get pods -n lab2`. One new pod shows **ErrImagePull**, then **ImagePullBackOff**; `kubectl describe pod <that-pod> -n lab2` shows ECR's `not found` error in its events. The request loop **never fails**: with `maxUnavailable: 0`, the old pods keep serving, because the new one never becomes ready. Fix it with `kubectl rollout undo deployment/web -n lab2`.
    > 💡 A broken release **stalls** instead of taking the site down. In a pipeline, `kubectl rollout status --timeout=…` failing is the signal to roll back automatically.
31. **Overwrite a released tag.** In `~/lab2-web`, run `docker build --build-arg VERSION=hotfix -t $ECR/lab2/web:v4 . && docker push $ECR/lab2/web:v4`. The push is **rejected**: the tag `v4` already exists in an immutable repository and can't be overwritten. (If the push fails with a login error instead, rerun the login line from step 7, then try again.)
    > 💡 Ship every fix under a **new** tag, such as `v4.1` or the Git commit SHA. Then "what's running in production?" has exactly one answer, and a rollback returns to exactly the bytes you tested.
32. **The wrong CPU architecture.** Ask for an Arm (Graviton) node:

    ```bash
    kubectl run arm-test -n lab2 --image=$ECR/lab2/web:v3 --restart=Never \
      --overrides='{"spec":{"nodeSelector":{"kubernetes.io/arch":"arm64"}}}'
    kubectl get pod arm-test -n lab2
    kubectl describe pod arm-test -n lab2
    kubectl get nodeclaims
    ```

    The pod stays **Pending**, its events show **FailedScheduling**, and no new NodeClaim appears. Auto Mode has nothing it's allowed to launch: the built-in `general-purpose` NodePool allows only amd64 instances, and the `system` pool takes only critical add-ons (it has a taint).
    - **Stretch — your own NodePool.** Allow Graviton and Spot instances:

      ```bash
      cat > arm-pool.yaml <<'EOF'
      apiVersion: karpenter.sh/v1
      kind: NodePool
      metadata:
        name: lab2-arm
      spec:
        template:
          spec:
            nodeClassRef:
              group: eks.amazonaws.com
              kind: NodeClass
              name: default
            requirements:
              - key: eks.amazonaws.com/instance-category
                operator: In
                values: ["c", "m"]
              - key: kubernetes.io/arch
                operator: In
                values: ["arm64"]
              - key: karpenter.sh/capacity-type
                operator: In
                values: ["spot", "on-demand"]
        limits:
          cpu: "4"
        disruption:
          consolidationPolicy: WhenEmptyOrUnderutilized
          consolidateAfter: 30s
      EOF
      kubectl apply -f arm-pool.yaml
      kubectl get nodeclaims -w
      ```

      An arm64 node launches (often Spot), and the pod is scheduled on it, but it still fails: either **ErrImagePull** with `no match for platform in manifest`, or **CrashLoopBackOff** with `exec format error` in `kubectl logs arm-test -n lab2`. Your image was built on an x86_64 machine, so it exists only for amd64.
    - Clean up: `kubectl delete pod arm-test -n lab2` and, if you created it, `kubectl delete nodepool lab2-arm`. Its node goes away with it.
    > 💡 Graviton instances usually cost about 20% less than comparable x86 ones, and Spot capacity can be up to 90% cheaper. But Spot nodes can be taken back with a 2-minute warning, so run only interruption-tolerant workloads there. To run on both architectures, build a **multi-arch** image (`docker buildx build --platform linux/amd64,linux/arm64 …`): one tag points to a list with an image for each architecture, and each node pulls its own. A NodePool's `limits` cap how much it can launch, a cheap guard against a runaway scale-out.
33. **Remove a pod's IAM.** EKS → **Access** → **Pod Identity** → select the `s3-reader` association → **Delete**. Then recreate the test pod and try again (replace `<SUFFIX>`):

    ```bash
    kubectl delete pod s3-test -n lab2 --now
    kubectl run s3-test -n lab2 --image=public.ecr.aws/aws-cli/aws-cli:latest --restart=Never \
      --env AWS_DEFAULT_REGION=$REGION --overrides='{"spec":{"serviceAccountName":"s3-reader"}}' \
      --command -- sleep 3600
    kubectl wait pod/s3-test -n lab2 --for=condition=Ready --timeout=180s
    kubectl exec -n lab2 s3-test -- aws s3 ls s3://lab2-data-<SUFFIX>/reports/
    ```

    **Unable to locate credentials**: the service account still exists, but nothing links it to a role. (If you see a different error, or none, wait a minute and recreate the pod again: the deletion can take a moment to reach the cluster.) Recreate the association (step 22), then recreate the pod with the same commands: the `ls` works again.
    > 💡 An app that already holds credentials can keep using them until they expire, so deleting an association isn't an instant kill switch. To cut access **now**, remove the role's permissions or add a Deny to it in IAM; that applies to the very next API call.
34. **A readiness probe on the wrong port.**

    ```bash
    kubectl patch deployment web -n lab2 --type=json \
      -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/port","value":8080}]'
    kubectl rollout status deployment/web -n lab2 --timeout=60s
    kubectl get pods -n lab2
    ```

    The new pod runs but stays **0/1** (not ready), and `rollout status` gives up after 60 seconds. The request loop keeps working: a pod that isn't ready gets no traffic, and the old pods stay. Fix it with `kubectl rollout undo deployment/web -n lab2`.
    - **Bonus:** `kubectl scale deployment web -n lab2 --replicas=0`. The loop prints `FAILED`: the ALB has no targets left and returns **503**. Scaling to 0 also pauses the HPA. Scale back with `kubectl scale deployment web -n lab2 --replicas=2`.
    > 💡 A wrong **liveness** probe is much worse: Kubernetes keeps **killing** healthy containers (CrashLoopBackOff, with the restart count climbing). Point liveness at something cheap that fails only when a restart would really help, never at a dependency such as the database.

### ✅ Success criteria

- [ ] `lab2/web` is immutable, KMS-encrypted and scanned on push, and you read the vulnerability findings for `v4`
- [ ] The lifecycle test showed which images would expire (only `v1`) before you applied the policy
- [ ] The pull-through cache created `ecr-public/docker/library/busybox` on the first pull, and your pods ran that image
- [ ] `lab2-eks` started with zero nodes, and nodes appeared only when pods were Pending
- [ ] `lab2-eks-viewer` could list pods in `lab2` but got **Forbidden** in `kube-system`, and `can-i` said **no** to deleting pods and reading secrets
- [ ] The Ingress created an internet-facing ALB whose targets are **pod IPs**, and `curl` showed both pods answering
- [ ] The rollout to `v4` and the undo printed zero `FAILED` lines
- [ ] `s3-test` read `lab2-data-<SUFFIX>` through Pod Identity with no keys, listing all buckets was denied, and `no-sa` got no credentials at all
- [ ] Container Insights showed your cluster, nodes and pods, and Logs Insights found your nginx lines
- [ ] The HPA scaled `web` out, Auto Mode launched a node for the Pending pods, and both scaled back down
- [ ] `secret-demo` read `lab2/eks/demo` from a mounted file, and you know when it picks up a new value
- [ ] You can explain each Part H failure: what you saw, why it happened, and how you'd spot it in production

<details><summary>💡 Hints</summary>

- *"CloudShell has no Docker"* (`docker: command not found`) → CloudShell has Docker only in some Regions. Open it in one that does, such as `us-east-1`, in a separate browser tab: `https://console.aws.amazon.com/cloudshell/home?region=us-east-1`. In step 7, still set `REGION=<REGION>`: the ECR login, the pushes and kubectl all take the Region from that variable, so they still reach your repository and cluster in `<REGION>`. CloudShell keeps a separate `$HOME` in each Region, so run all of Task 7 from that same shell.
- *"Creating the cluster fails with an error about my account or plan"* → accounts on the AWS **Free plan** can't use some services, and EKS may be one of them (§3.1). Check your plan in **Billing and Cost Management**; you may need to upgrade to a paid plan for Tasks 7 and 8.
- *"kubectl says `Unauthorized` or `Forbidden`"* → run `kubectl config current-context` and `aws sts get-caller-identity`. **Unauthorized** means EKS doesn't recognize the identity: it has no access entry (were you signed in as someone else when you created the cluster?). **Forbidden** means it's recognized but not allowed. Usually you're still in the `lab2-viewer` context: `kubectl config use-context lab2-admin`.
- *"Pods stay Pending, and no NodeClaim appears"* → `kubectl describe pod <pod> -n lab2` and read **Events**. If no NodePool allows what the pod asks for (a nodeSelector such as `arm64` in step 32, or requests bigger than any allowed instance), Auto Mode has nothing to launch. `kubectl get nodepools` must show `general-purpose` as **Ready**.
- *"A NodeClaim appears, but its node never becomes Ready"* → nodes in the private subnets can't reach AWS services. Check that `lab2-nat-a` is **Available** in a **public** subnet and that **both** private route tables send `0.0.0.0/0` to it (steps 2–3). `kubectl describe nodeclaim <name>` shows how far the launch got.
- *"The Ingress never gets an ADDRESS"* → `kubectl describe ingress web -n lab2` and read **Events**. The usual causes: the public subnets lack the `kubernetes.io/role/elb` = `1` tag (F0-3), `ingressClassName` doesn't match the IngressClass's name, or the Ingress uses an annotation that Auto Mode's controller doesn't support.
- *"curl gets 503 or 504 from the ALB"* → **503**: no pod is Ready, so the target group has no targets (`kubectl get pods -n lab2`, and the **Targets** tab). **504**, or targets stuck **unhealthy**: the ALB can't reach the pods on port 80. Check that `/healthz` answers inside a pod (`kubectl exec -n lab2 deploy/web -- wget -qO- http://localhost/healthz`), and don't edit the security group rules the controller created.
- *"`ErrImagePull` or `ImagePullBackOff`"* → `kubectl describe pod` names the cause: `not found` (a typo, or the lifecycle policy expired that tag; see step 10's 💡), `403` or `denied` (the node role can't pull from that repository, or a repository policy denies it), or `no match for platform in manifest` (the wrong CPU architecture, step 32). **CrashLoopBackOff** with `exec format error` in `kubectl logs` is the same architecture problem, found when the container starts.
- *"A pod has no AWS credentials (`Unable to locate credentials`)"* → the association must name exactly the pod's namespace and service account (`kubectl get pod <pod> -n lab2 -o jsonpath='{.spec.serviceAccountName}'`), and the pod must have started **after** the association existed, so delete it and run it again. If you get `AccessDenied` instead, the pod has credentials, but the role's policy lacks that action or resource.
- *"`secret-demo` is stuck in `ContainerCreating` with `FailedMount`"* → `kubectl describe pod secret-demo -n lab2`. **AccessDenied:** check the policy's secret ARN (with `-??????`) and the association (`lab2` / `secret-reader`). **ResourceNotFound:** check `objectName` and `region` in the SecretProviderClass. **Driver or provider errors:** wait until the **AWS Secrets Store CSI Driver provider** add-on is **Active**. Then delete the pod and apply the file again.
- *"The HPA shows `<unknown>/50%`"* → Metrics Server must work (`kubectl top pods -n lab2`), the container needs a CPU **request**, and a new HPA needs 1–2 minutes for its first reading. `kubectl describe hpa web -n lab2` shows the reason.
- *"`kubectl logs`, `kubectl top` or a `cloudwatch-agent` pod fails with `remote error: tls: internal error`"* → this tends to happen for a short time on a brand-new node. Wait a minute and try again. If a `cloudwatch-agent` pod keeps crashing, delete it (`kubectl delete pod <name> -n amazon-cloudwatch`); its replacement normally starts fine.
- *"`kubectl version` warns about the version skew, or commands fail strangely"* → CloudShell's kubectl must be within one minor version of the cluster. Get the matching one into `~/bin`, which persists: `mkdir -p ~/bin && curl -Lo ~/bin/kubectl https://dl.k8s.io/release/<VERSION>/bin/linux/amd64/kubectl && chmod +x ~/bin/kubectl && export PATH=~/bin:$PATH`. `<VERSION>` is the cluster's version with its patch number, such as `v1.33.1`: the **Server Version** from `kubectl version`, without the `-eks-…` part.
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **Why make tags immutable, and how do you ship a fix then?** A tag then always means the same image, so what you tested is what runs, and a rollback really returns to the old bytes. Ship every fix under a new tag (`v4.1` or the Git SHA). Pinning the digest (`image@sha256:…`) gives the same guarantee even where tags can be overwritten.
2. **Basic or Enhanced scanning?** Basic scanning checks the image's OS packages for known CVEs when it's pushed (or when you start a scan), at no extra cost. Enhanced scanning uses Amazon Inspector: it also covers language packages, rescans continuously as new CVEs are published, and sends its findings to Security Hub and EventBridge, for a price per image. Production registries usually use Enhanced.
3. **Why pull public images through a cache?** Deploys and node replacements keep working through upstream rate limits and outages, the cached copies get your scanning, lifecycle rules and IAM controls, and nodes need to reach only ECR, because ECR itself fetches from the upstream registry. That works even from subnets with no internet route.
4. **In EKS Auto Mode, what does AWS run for you, and what is still your job?** AWS runs the control plane and what you'd otherwise install and upgrade in every cluster: node provisioning, scaling and consolidation (Karpenter), node patching and replacement (every node within 21 days), the VPC CNI, kube-proxy, CoreDNS, the EBS CSI driver, the Pod Identity agent and the load balancer controller. You still own your workloads (images, requests, probes, rollouts, PDBs), access (access entries and Pod Identity roles), the network (subnets, NAT gateways or endpoints) and when to upgrade the Kubernetes version.
5. **Access entries or the `aws-auth` ConfigMap?** Access entries are EKS API objects. You manage them with IAM permissions from the console, CloudFormation or Terraform, every change is in CloudTrail, and a bad edit can't lock everyone out. Access policies can be scoped to namespaces, and for finer control you map an entry to Kubernetes groups bound to your own RBAC roles. `aws-auth` is the older method: one ConfigMap inside the cluster, edited with kubectl, where a typo can break everyone's access. New clusters should use access entries.
6. **IRSA or Pod Identity?** Both give a pod short-lived credentials for an IAM role through its service account. IRSA needs an IAM OIDC provider for each cluster, and each role's trust policy names that cluster's OIDC issuer, namespace and service account, so roles are tied to clusters. Pod Identity roles trust one service principal, the link is an association made through the EKS API, the same role works in any cluster, and session tags allow ABAC. Use Pod Identity on new EKS clusters; IRSA still covers what Pod Identity doesn't support, such as Fargate and Windows pods.
7. **Why did `no-sa` get no credentials, not even the node's?** It ran as the namespace's `default` service account, which has no association, so EKS injected nothing. The SDK then tried the instance metadata service, but Auto Mode nodes enforce IMDSv2 with a hop limit of 1, so the pod couldn't reach it. On nodes you manage, set that limit yourself, or every pod inherits the node role.
8. **Readiness, liveness and startup probes: what happens when each fails?** A failing **readiness** probe takes the pod out of the Service and the ALB's targets but leaves it running; in step 34 that stalled the rollout safely. A failing **liveness** probe makes the kubelet restart the container, so use it only for states a restart fixes, never to check a dependency. A **startup** probe holds off the other two until a slow-starting app is up.
9. **HPA or node autoscaling: what does each scale, and why do both depend on requests?** The HPA changes the number of pods based on a metric such as CPU use **as a percentage of the request**. Auto Mode (Karpenter) adds nodes when pods are Pending because their requests don't fit, and removes empty or underused nodes. Without requests, the HPA has no percentage to compute and Karpenter can't size the nodes. The HPA alone stops at a ceiling when the nodes are full; node autoscaling alone has nothing to react to.
10. **Your security team bans internet access from the node subnets. How do the nodes still pull from ECR?** Through interface endpoints for `ecr.api` and `ecr.dkr`, plus the free S3 **gateway** endpoint, because ECR serves image layers from S3. Nodes and pods also need endpoints for the other AWS APIs they call, such as STS, EKS Auth (for Pod Identity) and CloudWatch Logs. Public images still work through the pull-through cache, since ECR, not your nodes, fetches them. Interface endpoints bill per hour in each AZ plus per GB, so compare them with a NAT gateway's charges at your traffic volume.
</details>

🧹 **Cleanup:**
- **Delete now, in this order** (the cluster, the NAT gateway and the nodes bill by the hour):
  1. **The app and its ALB:** `kubectl delete -f ~/lab2-web/web.yaml`. This deletes the `lab2` namespace with everything in it, and the Ingress's ALB. Wait until the `k8s-…` load balancer has gone from EC2 → **Load Balancers**. If you deleted the cluster first, the ALB would stay behind and keep billing.
  2. **The cluster:** first open **Access** → **Pod Identity** and note the IAM role of the `cloudwatch-agent` association (item 6 deletes it). Then `lab2-eks` → **Delete** → type the name → **Delete**. Its add-ons, access entries and Pod Identity associations go with it, and Auto Mode terminates the nodes. This takes about 10 minutes.
  3. **The NAT gateway:** VPC → **NAT gateways** → `lab2-nat-a` → **Actions** → **Delete NAT gateway**. When it shows **Deleted**, release its address under **Elastic IPs**. Then remove the `0.0.0.0/0` route, now a **Blackhole**, from both private route tables.
  4. **ECR:** delete the repositories `lab2/web` and `ecr-public/docker/library/busybox` (their images go with them) and the pull-through cache rule `ecr-public`. If you did the stretch in step 11, also delete the replication rule (**Private registry** → **Settings**) and `lab2/web` in `<DR_REGION>`.
  5. **The secret** `lab2/eks/demo`: **Actions** → **Delete secret** → **7** days, or at once with **🔧 Necessary CLI**: `aws secretsmanager delete-secret --secret-id lab2/eks/demo --force-delete-without-recovery`.
  6. **IAM roles:** `lab2-pod-s3-reader`, `lab2-pod-secrets`, `lab2-eks-viewer` and the CloudWatch add-on's role from item 2.
  7. **Leftovers:** CloudWatch → **Log groups** → the `/aws/containerinsights/lab2-eks/…` groups. Then EC2 → **Security groups**, filtered on `lab2-vpc`: delete any group left whose name starts with `k8s-` or `eks-cluster-sg-lab2-eks`, because they would block deleting the VPC later.
- **Keep for Task 8:** the roles `AmazonEKSAutoClusterRole` and `AmazonEKSAutoNodeRole` (the capstone's cluster reuses them), your hosted zone, the ACM certificate, and `lab2-alerts` with its confirmed subscription. Task 8 builds its own VPC, so `lab2-vpc`, `lab2-data-<SUFFIX>` and `alias/lab2-s3` can wait for the [Master Cleanup Checklist](#master-cleanup); together they cost pennies a day.
- **Pausing?** Plan this task for one sitting: even idle, the cluster and the NAT gateway cost about $3.60 a day, plus any nodes. If you must stop, do items 1–3 only; your images, roles and secret wait at almost no cost. To resume, repeat steps 1–3, 14, 15 and 25, recreate the Pod Identity associations (steps 22 and 28), and apply your YAML files again.

🎤 **Interview takeaway:** *"Images go to ECR with immutable tags, KMS encryption, scan on push and a lifecycle policy I preview before applying, and public base images come through a pull-through cache, so an upstream rate limit can't block a deploy. I run EKS in Auto Mode in private subnets: AWS provisions, patches, scales and consolidates the nodes, and I focus on the workloads. People get in through access entries scoped to namespaces, and pods get AWS permissions through Pod Identity, never through access keys or the node's role. An Ingress creates an ALB with pod IPs as targets, and readiness probes, `maxUnavailable: 0` and a preStop delay make rollouts lossless, so a bad image just stalls until I roll back. The HPA scales pods on CPU relative to their requests while Karpenter adds and removes nodes, Container Insights gives me metrics and logs per pod, and secrets reach pods through the CSI driver or the SDK, using the pod's own role."*

---

<a id="task-8"></a>
## Task 8 — 🏆 Capstone: "NovaCart" Containerized Production Platform

**Level:** 🟣 · **Time:** 8–12 h (3 sittings) · **💲 Cost:** ~$0.35–0.55 per hour while it runs (EKS control plane $0.10/h; NAT gateway ≈ $0.045/h + $0.045/GB processed; 2–4 Auto Mode nodes at the EC2 price plus the Auto Mode management fee; the Ingress ALB ≈ $0.0225/h; RDS db.t4g.micro Multi-AZ ≈ $0.032/h + storage; the Secrets Manager endpoint ≈ $0.02/h for 2 AZs; the canary ≈ $0.0144/h; $0.005/h per public IPv4), plus pennies for two KMS keys, two secrets, ECR, S3, Container Insights and one health check. **Follow the pause plan between sittings** · **Services:** S3, Route 53, ACM, ELB, RDS for PostgreSQL, Secrets Manager, CloudWatch (Logs, Synthetics, Container Insights), ECR, EKS, VPC, IAM, KMS, EventBridge, SNS, Lambda, CloudTrail
**Read first:** [AWS_Containers_Master_Guide.md](./AWS_Containers_Master_Guide.md) Topics 5.7 (Ingress and the ALB), 5.8 (Pod Identity), 5.9 (autoscaling), 5.21 (Auto Mode) and Part 11 (troubleshooting), [AWS-RDS-DisasterRecovery-DevOps-Guide.md](./AWS-RDS-DisasterRecovery-DevOps-Guide.md) §15–20 (DR strategies, RPO and RTO) and §22 (AWS Backup), [AWS_Secrets_Manager_Mastery.md](./AWS_Secrets_Manager_Mastery.md) §14–15 (application and EKS integration), [AWS_Route53_S3_DevOps_MasterGuide.md](./AWS_Route53_S3_DevOps_MasterGuide.md) §1.11–1.12 (health checks and failover), §2.4 (website hosting), §2.7–2.8 (storage classes and lifecycle) and §3.1 (HTTPS with ACM), then [AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md](./AWS_SNS_SQS_CloudWatch_ELK_Logging_Mastery.md) Appendices F (Synthetics) and G (Container Insights)

### 🏢 The scenario

> **NovaCart** (a fictional online shop) runs its order service on one virtual machine, and the holiday peak is six weeks away. The CTO's requirements:
>
> 1. "Losing a pod, a server or a whole AZ must **not take the shop down**. If the database's primary fails, we're **back within 2 minutes, hands-off**."
> 2. "The platform must **scale itself** for the holiday rush and **shrink afterwards**."
> 3. "**HTTPS only**, with certificates that **renew themselves**. If the whole app is down, customers see a **maintenance page**, not an error."
> 4. "**Only the load balancer is public.** The database is reachable only by the app and by an admin shell."
> 5. "**No passwords** in code, images, manifests or environment variables. The app has **its own AWS identity**, and the database password **rotates without breaking it**."
> 6. "Data is encrypted with **our own KMS keys**. Customers upload photos through **short-lived links**, and the bucket is **never public**."
> 7. "Only **scanned, immutable images** run. A bad release **stalls instead of breaking** the shop, and rollback is **one command**."
> 8. "Developers can change **only their namespace**. Auditors **see everything and change nothing**."
> 9. "We can lose **at most 5 minutes of orders**. Show me a **tested restore**."
> 10. "**One alert** that means *customers are hurting*, **one dashboard**, an **audit trail of every secret read**, **everything tagged**, and a **monthly cost estimate**."

You are the platform engineer. Build it **from scratch in a new VPC**, using the console for everything except the few steps marked **🔧 Necessary CLI**, then prove every requirement.

🎯 **Goal:** By the end you will have:
- a three-tier VPC where only the ALB and the NAT gateway have public IPs, and the data subnets have no route out of the VPC
- a Python app on EKS Auto Mode that reads its database password through Pod Identity, connects with `verify-full` TLS and survives password rotation
- HTTPS through an ALB that the Ingress created, plus Route 53 failover to an S3 maintenance page (Track A)
- one composite alarm that pages, one dashboard, structured logs, a canary and a CloudTrail audit of every secret read
- 18 acceptance tests and 7 game-day scenarios, each with evidence

### 🗺️ Target architecture

```
                         Customers · Route 53 health checkers · the nova-shop canary
                                                      │
                                                      │ DNS shop.<DOMAIN> (failover record, Track A):
                                                      │   primary   = alias to the ALB + health check nova-hc-shop
                                                      │   secondary = alias to the S3 website (maintenance page)
                                                      │ HTTPS 443 (HTTP 80 → 301 to HTTPS)
                              ┌───────────────────────▼───────────────────────┐
   PUBLIC TIER                │ nova-alb (created by the Ingress) · ACM cert  │           public1/2: 10.30.0.0/24, 10.30.1.0/24
   rt: 0/0 → IGW              │ nova-nat-a (one zonal NAT gateway, in AZ a)   │           tag kubernetes.io/role/elb=1
                              └───────┬───────────────────────────────┬───────┘
                        AZ a          │                               │      AZ b
                 ┌────────────────────▼───────┐           ┌───────────▼────────────────┐
   APP TIER      │ Auto Mode node             │           │ Auto Mode node             │  private1/2: 10.30.10.0/24, 10.30.11.0/24
   rt: local     │ nova-app pods (Flask)      │           │ nova-app pods (Flask)      │  tag kubernetes.io/role/internal-elb=1
   + 0/0 → NAT   │ cluster SG · Pod Identity  │           │ cluster SG · Pod Identity  │
   + S3 gateway  └──────────┬─────────────────┘           └──────────────────┬─────────┘
                            │  5432 TLS (verify-full) · 443 to the endpoint  │
                 ┌──────────▼────────────────────────────────────────────────▼─────────┐
   DATA TIER     │ nova-pg Multi-AZ: primary (AZ a) + synchronous standby (AZ b)       │  nova-data-a/b: 10.30.20.0/24, 10.30.21.0/24
   rt: local     │ nova-vpce-secretsmanager: one ENI per data subnet (private DNS)     │  no tags · no route out of the VPC
   only          │ rotation Lambda SecretsManagernova-rotate-app-db (nova-sg-db)       │
                 └─────────────────────────────────────────────────────────────────────┘

   Outside the VPC: S3 nova-assets-<SUFFIX> (private, SSE-KMS nova-data, presigned URLs) · ECR nova/app (immutable, scanned)
                    Secrets Manager nova/app/db + rds!db-… (KMS nova-secrets) · CloudTrail audit of every GetSecretValue
                    CloudWatch: Container Insights, logs, canary nova-shop → composite alarm nova-outage → lab2-alerts
                    dashboard nova-ops · EKS access entries for nova-developer and nova-auditor
   Track B:         no failover record; shop.lab2.internal is a simple alias to the ALB in the private zone
```

### 📜 Requirements traceability (every requirement → where it's built → how it's proven)

| ID | Requirement | Built in | Proven by test |
|---|---|---|---|
| R1 | Survives the loss of a pod, a node or an AZ | Phases 1, 5 | AT-1, GD-1 |
| R2 | Database failover in under 2 minutes, hands-off | Phase 2 | AT-13, GD-2 |
| R3 | Scales out and back in by itself | Phase 5 | AT-15 |
| R4 | HTTPS only, with certificates that renew themselves | Phases 5, 6 | AT-2 |
| R5 | A maintenance page when the whole app is down | Phase 6 | GD-5 |
| R6 | Only the load balancer is public; the database is private | Phases 1, 2, 5 | AT-3, AT-4 |
| R7 | No secrets in code, images, manifests or env vars; the app has its own identity | Phases 3, 5 | AT-5, AT-6, AT-12 |
| R8 | The password rotates without breaking the app | Phase 3 | AT-14, GD-4 |
| R9 | Own KMS keys, short-lived upload links, a bucket that is never public | Phases 1, 2, 4 | AT-7, AT-8 |
| R10 | Only scanned, immutable images; a bad release stalls; one-command rollback | Phases 4, 5 | AT-9, AT-10, GD-3 |
| R11 | Developers change only their namespace; auditors only look | Phase 5 | AT-11 |
| R12 | At most 5 minutes of data loss; a tested restore | Phase 2 | AT-13, GD-7 |
| R13 | One paging alert, one dashboard, an audit trail of secret reads | Phase 7 | AT-16, AT-17, GD-5 |
| R14 | Everything tagged; a monthly cost estimate | All, Phase 10 | AT-18 |

> ▶️ **Before you start:**
> - Tasks 1–7 are done and cleaned up. `lab2-alerts` still shows **Confirmed**, and the roles `AmazonEKSAutoClusterRole` and `AmazonEKSAutoNodeRole` exist (Task 7 kept them).
> - **Track A:** your public hosted zone `<DOMAIN>` and the `*.<DOMAIN>` certificate in `<REGION>` (Task 2 step 23) still exist. **Track B:** you need the private zone `lab2.internal`; if you deleted it, step 40 recreates it.
> - In the **normal** CloudShell tab, check that `docker version` works (see Task 7's hint *"CloudShell has no Docker"*). You'll use that tab for every 🔧 step, and a **VPC** tab, `nova-vpc-shell` (step 12), for `psql`.
> - Tag as you go: `Project=nova`, `Owner=<your-name>`, `Environment=lab` on everything that takes tags.
> - Keep a notes file for the values you'll paste later: `<DATA_KEY_ID>`, `<SECRETS_KEY_ID>`, `<DB_ENDPOINT>`, `<RDS_SECRET_ARN>`, `<CLUSTER_SG>`, `<ALB_DNS>` and `<CERT_ARN>`.

### 🗓️ Sittings and the pause plan

Idle, the finished platform costs about **$0.42/hour**, so about **$6–9 overnight**. Plan the sittings like this:

| Sitting | Phases | Before you stop |
|---|---|---|
| 1 (3–4 h) | 0–3: design, network, keys, bucket, database, secret and rotation | **Stop** `nova-pg` (RDS → **Actions** → **Stop temporarily**). Pausing for more than a day? Also delete `nova-vpce-secretsmanager` (≈ $0.48/day) and recreate it (step 5) before Phase 5 |
| 2 (3–4 h) | 4–7: images, cluster, app, DNS, observability | Best: continue the next day. Pausing for longer? Use the recipe below |
| 3 (2–4 h) | 8–10, then the teardown | Nothing: the teardown removes everything |

**Long pause after sitting 2** (down to about $0.03/hour):
1. CloudWatch → `nova-shop` canary → **Actions** → **Stop**. Then `nova-outage` → **Actions** → **Edit** → remove its notification and save; otherwise the stopped canary's missing data pages you.
2. **🔧 Necessary CLI:** `kubectl delete -f ~/nova/nova.yaml`. Wait until `nova-alb` has gone from EC2 → **Load Balancers**.
3. Remove the `<CLUSTER_SG>` rules from `nova-sg-db` and `nova-sg-endpoints` (step 28). Note the IAM role of the `cloudwatch-agent` Pod Identity association, then delete `nova-eks`.
4. Delete `nova-nat-a`, then release its Elastic IP.
5. **Stop** `nova-pg`.

**Resume:**
1. Start `nova-pg`.
2. Recreate the NAT gateway and its routes (step 21), the cluster (step 20), the access entries (step 29), the Pod Identity association (step 30), the add-ons with their existing roles (step 31) and the cluster security group rules (step 28).
3. Run the `update-kubeconfig` commands (step 32), then `kubectl apply -f ~/nova/nova.yaml`.
4. The ALB keeps the name `nova-alb` but gets a **new DNS name and ARN**. Re-point the `shop` record (step 39 or 40), the health check `nova-hc-shop` (**Edit health check** → **Domain name**), the alarms `nova-alb-5xx` and `nova-healthy-low` (step 44) and the ALB widgets on `nova-ops` (step 47). Update `ALB` in `~/nova-env.sh`.
5. Start the canary, and add the `lab2-alerts` notification back to `nova-outage`.

> 💡 Every line of this recipe is toil that **infrastructure as code** removes: with CloudFormation, CDK or Terraform, pausing is one `destroy` and resuming is one `apply`. Doing it by hand once shows you exactly what those tools automate.

---

### 🧠 Phase 0 — Design on paper first (45 min, no console)

Produce these **before** touching AWS. Interviewers care about this part most.

1. **Architecture diagram**: redraw the one above in your own style (draw.io, Excalidraw or paper), and add two request paths: an **order** (customer → DNS → ALB → pod → secret → database) and a **photo upload** (customer → pod for a presigned URL → straight to S3).
2. **IP plan**: `10.30.0.0/16` with six `/24`s: two public, two private for the app and two for data. Check that it doesn't overlap `10.10.0.0/16` and `10.50.0.0/16` from Part 1 or `10.20.0.0/16` from F0, so the VPCs could be peered later.
3. **Security group matrix**: fill this in yourself first, then compare it with steps 4 and 28.

   | From \ To | ALB | Pods (cluster SG) | Database | Secrets Manager endpoint |
   |---|---|---|---|---|
   | Internet | ? | ? | ? | ? |
   | ALB | – | ? | ? | ? |
   | Pods | ? | – | ? | ? |
   | Rotation Lambda | ? | ? | ? | ? |
   | Admin shell | ? | ? | ? | ? |

4. **IAM matrix**: for you, `nova-developer`, `nova-auditor`, `nova-pod-app`, the node role and the rotation function's role, write down what each one can do in AWS **and** in Kubernetes, and why it needs that.
5. **Failure-mode list**: for the pod, the node, an AZ, the NAT gateway, the database primary, the Secrets Manager endpoint, a KMS key, the certificate, the image and the secret, ask *"what if it dies or is wrong?"*. Write down what customers would see and which mechanism handles it.
6. **Cost guess**: estimate the hourly and the 24×7 monthly cost from the header line. You'll check your guess in Phase 10.

---

### 🖥️ Phase 1 — Network and keys

1. **The VPC.** VPC → **Create VPC** → **VPC and more**:
   - **Name tag auto-generation:** `nova` · **IPv4 CIDR:** `10.30.0.0/16` · no IPv6 · **Number of AZs:** 2.
   - **Public subnets:** 2 (`10.30.0.0/24`, `10.30.1.0/24`). **Private subnets:** 2 (`10.30.10.0/24`, `10.30.11.0/24`). Open *Customize subnets CIDR blocks* to set these.
   - **NAT gateways:** **None** (the nodes need one, and step 21 adds it) · **VPC endpoints:** **S3 Gateway** · **Enable DNS hostnames** ✅ and **DNS resolution** ✅ → **Create VPC**.
   > 👀 The wizard names everything for you: `nova-vpc`, `nova-subnet-public1-<az>` and `nova-subnet-public2-<az>`, `nova-subnet-private1-<az>` and `nova-subnet-private2-<az>`, `nova-rtb-public`, and one route table per private subnet, `nova-rtb-private1-<az>` and `nova-rtb-private2-<az>`. The S3 gateway endpoint is attached to both private route tables.
2. **Two data subnets with no way out.** VPC → **Subnets** → **Create subnet** → VPC `nova-vpc`:
   - `nova-data-a` in the AZ of `nova-subnet-private1-<az>`, `10.30.20.0/24` → **Add new subnet** → `nova-data-b` in the other AZ, `10.30.21.0/24` → **Create subnet**.
   - **Route tables** → **Create route table** `nova-rtb-data` in `nova-vpc` → **Subnet associations** → **Edit subnet associations** → tick both data subnets → **Save associations**. Leave its routes alone: only `10.30.0.0/16 → local`.
   > 💡 A subnet with no explicit association uses the VPC's **main** route table. That works today, but anyone who later adds a route to the main table changes the data tier without noticing. An explicit association makes the design visible in the **Resource map**, and keeps it that way.
3. **Tags that tell EKS where load balancers go.** On each subnet → **Tags** → **Manage tags**:
   - both **public** subnets: `kubernetes.io/role/elb` = `1`
   - both **private** subnets: `kubernetes.io/role/internal-elb` = `1`
   - the **data** subnets: no EKS tags, so no load balancer can ever land there.

   Leave **auto-assign public IPv4** off on every subnet. The ALB and the NAT gateway get public addresses anyway, and nothing else should have one.
4. **Security groups.** EC2 → **Security groups** → **Create security group**, all in `nova-vpc`:
   - `nova-sg-dbclient` with **no inbound rules**. It's the badge the admin shell wears (step 12).
   - `nova-sg-db` with inbound **PostgreSQL 5432** from `nova-sg-dbclient` → **Create security group**. Then **Edit inbound rules** → **Add rule** → **PostgreSQL 5432** from **`nova-sg-db`** itself → **Save rules**. The rotation function will wear this group (step 17), and the self-reference lets it reach the database.
   - `nova-sg-endpoints` with inbound **HTTPS 443** from `nova-sg-db` (the rotation function) and **HTTPS 443** from `nova-sg-dbclient` (the admin shell, for debugging).
   > 💡 The pods aren't in any rule yet. Auto Mode pods use the **cluster security group**, which exists only after step 20, so you add it in step 28. You built both of Task 5's rotation fixes in advance: the endpoint and the self-reference.
5. **A private path to Secrets Manager.** The rotation function will run in the data subnets, which have no route out. VPC → **Endpoints** → **Create endpoint**:
   - Name `nova-vpce-secretsmanager` · **AWS services** · service `com.amazonaws.<REGION>.secretsmanager` · VPC `nova-vpc`.
   - **Additional settings** → ✅ **Enable DNS name**.
   - Subnets: `nova-data-a` and `nova-data-b` · security group `nova-sg-endpoints` · policy **Full access** → **Create endpoint**. It's **Available** in about 2 minutes.
   > 👀 Private DNS applies to the **whole VPC** (Task 5 step 20). Once the pods run, their Secrets Manager calls take this endpoint, not the NAT gateway, so the pods must be allowed into `nova-sg-endpoints` (step 28). CloudTrail records the endpoint's ID on every read (step 48).
6. **Two customer managed keys**, one per kind of data, so you can grant and audit them separately. KMS → **Customer managed keys** → **Create key**:
   - **Symmetric** · **Encrypt and decrypt** → Next → **Alias** `nova-data` · tags → Next.
   - **Key administrators:** your admin user → Next → **Key users:** **none** → Next → **Finish**.
   - Repeat for **`nova-secrets`**.
   - On each key → **Key rotation** tab → **Edit** → ✅ automatic rotation, every year → **Save**.
   - Note the two **key IDs** as `<DATA_KEY_ID>` and `<SECRETS_KEY_ID>`.
   > 💡 No key users is deliberate, as in Task 5. The key policy's `Enable IAM User Permissions` statement lets IAM policies grant use of a key (step 30), and RDS, S3 and Secrets Manager use the keys on your behalf through grants. `nova-data` protects the database and the bucket; `nova-secrets` protects the two secrets. Choose carefully: an RDS instance's key is **fixed at creation**, and changing it later means copying a snapshot with the new key and restoring it.

### 🖥️ Phase 2 — Bucket, database and admin shell

7. **The uploads bucket.** S3 → **Create bucket** → **General purpose**:
   - **Name:** `nova-assets-<SUFFIX>` · **Object Ownership:** *ACLs disabled*.
   - **Block all public access** ✅ · **Bucket Versioning:** *Enable* · tags.
   - **Default encryption:** *Server-side encryption with AWS Key Management Service keys (SSE-KMS)* → *Choose from your AWS KMS keys* → `nova-data` · **Bucket Key:** *Enable*.
   - **Create bucket**.
   > 💡 With **Bucket Key** on, S3 gets a short-lived bucket-level key from KMS and derives each object's data key from it, instead of calling KMS for every object. That cuts KMS requests, and their cost, by up to 99%.
8. **HTTPS only, and a lifecycle.** Bucket → **Permissions** → **Bucket policy** → **Edit** → paste this → **Save changes**:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "DenyInsecureTransport",
         "Effect": "Deny",
         "Principal": "*",
         "Action": "s3:*",
         "Resource": [
           "arn:aws:s3:::nova-assets-<SUFFIX>",
           "arn:aws:s3:::nova-assets-<SUFFIX>/*"
         ],
         "Condition": { "Bool": { "aws:SecureTransport": "false" } }
       }
     ]
   }
   ```

   Then **Management** → **Create lifecycle rule** → name `nova-uploads` → *Limit the scope of this rule using one or more filters* → **Prefix** `uploads/`. Tick these **Lifecycle rule actions**:
   - **Transition current versions:** *Standard-IA* after **30** days.
   - **Expire current versions:** after **365** days.
   - **Permanently delete noncurrent versions:** **7** days after they become noncurrent.
   - **Delete … incomplete multipart uploads:** after **1** day.

   → **Create rule**.
   > 💡 Leave *Delete expired object delete markers* unticked: S3 doesn't allow it in the same rule as *Expire current versions*. And if a browser uploaded straight to S3 with a presigned URL, the bucket would also need a **CORS** rule. This lab uploads with `curl`, which ignores CORS.
9. **Where the database lives, and what it logs.**
   - RDS → **Subnet groups** → **Create DB subnet group** → `nova-db-subnets` → VPC `nova-vpc` → both AZs → only `nova-data-a` and `nova-data-b` (`10.30.20.0/24`, `10.30.21.0/24`) → **Create**.
   - RDS → **Parameter groups** → **Create parameter group** → **Engine type:** PostgreSQL · **Family:** `postgres17` · **Type:** DB Parameter Group · **Name:** `nova-pg-params` → **Create**. Open it → **Edit** → `log_min_duration_statement` = `500` → **Save changes**.
   > 💡 Every statement slower than 500 ms is now logged with its duration: the cheapest slow-query detector there is. Unlike Task 4, leave `log_connections` off. The app opens a connection per request (step 24), so every request would add log lines you'd pay to store.
10. **The database.** RDS → **Create database** → **Standard create** (called *Full configuration* in newer consoles) → **PostgreSQL** → latest **17.x** → template **Dev/Test**. Then set:
    - **Availability:** *Multi-AZ DB instance* (not the *DB cluster* option).
    - **DB instance identifier:** `nova-pg` · **Master username:** `postgres` · **Credentials management:** *Managed in AWS Secrets Manager* → encryption key **`nova-secrets`**.
    - **Instance class:** Burstable → `db.t4g.micro` · **Storage:** gp3, 20 GiB · ✅ **Enable storage autoscaling**, maximum **50** GiB.
    - **Connectivity:**
      - *Don't connect to an EC2 compute resource*.
      - VPC `nova-vpc`.
      - Subnet group `nova-db-subnets`.
      - **Public access: No**.
      - Security group: **`nova-sg-db`** only (remove *default*).
    - **Monitoring:** *Database Insights – Standard*. Leave Enhanced Monitoring off.
    - **Additional configuration:**
      - **Initial database name** `novadb` · parameter group `nova-pg-params`.
      - Automated backups **7 days** · ✅ **Copy tags to snapshots**.
      - **Encryption** on → **AWS KMS key** `nova-data`.
      - **Log exports:** ✅ *PostgreSQL log*.
      - **Deletion protection** ✅.
    - **Create database**. A Multi-AZ instance takes about 15–20 minutes.
11. **While it creates:** RDS → **Event subscriptions** → **Create event subscription** → `nova-db-events`:
    - **Target:** ARN of `lab2-alerts` · **Source type:** *Instances* → *Select specific instances* → `nova-pg`.
    - **Event categories:** *Select specific event categories* → availability, failover, failure, low storage and maintenance → **Create**.

    Then open `nova-pg` → **Configuration** → **Master credentials ARN**. It links to a `rds!db-…` secret, encrypted with `nova-secrets`, which RDS rotates every **7 days**. Note its ARN as `<RDS_SECRET_ARN>`.
    > 💡 These five categories are the ones a human must know about. Backups, configuration changes and notifications would bury them; route those to a ticket queue, not to your phone.
12. **The admin shell.** When `nova-pg` is **Available**: **CloudShell** → **+** → **Create VPC environment**:
    - **Name:** `nova-vpc-shell` · VPC `nova-vpc` · subnet `nova-subnet-private1-<az>` · security group **`nova-sg-dbclient`**.
    - **Create**. It opens as a separate tab. You can have at most 2 VPC environments; if you hit the limit, delete `lab2-vpc-shell`.

    Copy the endpoint from `nova-pg` → **Connectivity & security** (note it as `<DB_ENDPOINT>`) and the password from the `rds!db-…` secret → **Retrieve secret value**. Then, in the VPC shell:

    ```bash
    export PGHOST=<DB_ENDPOINT> PGPORT=5432 PGUSER=postgres PGDATABASE=novadb PGSSLMODE=require PGCONNECT_TIMEOUT=3
    read -s PGPASSWORD && export PGPASSWORD     # paste the password + Enter
    psql -c "select version();"
    ```

    > 💡 `psql` needs no NAT gateway: the shell and the database are in the same VPC. VPC environments keep no files, so keep the `export` line in your notes; you'll paste it again after every timeout.
13. **The schema and a least-privilege app user:**

    ```bash
    psql <<'SQL'
    CREATE TABLE orders (
      id         bigserial PRIMARY KEY,
      item       text NOT NULL CHECK (length(item) BETWEEN 1 AND 100),
      created_at timestamptz NOT NULL DEFAULT now()
    );
    INSERT INTO orders (item) VALUES ('starter-1'), ('starter-2'), ('starter-3');
    CREATE ROLE nova_app LOGIN PASSWORD 'TempOnly-Nova-123';
    GRANT CONNECT ON DATABASE novadb TO nova_app;
    GRANT USAGE ON SCHEMA public TO nova_app;
    GRANT SELECT, INSERT ON orders TO nova_app;
    GRANT USAGE ON SEQUENCE orders_id_seq TO nova_app;
    SQL
    PGUSER=nova_app PGPASSWORD='TempOnly-Nova-123' psql -c "insert into orders (item) values ('bootstrap-test') returning id;"   # works
    PGUSER=nova_app PGPASSWORD='TempOnly-Nova-123' psql -c "delete from orders;"   # permission denied for table orders
    psql -tA -c "select count(*) from orders;"   # 4
    ```

    > 💡 The app can add and read orders, and nothing else: no `DELETE`, no `UPDATE`, no DDL. If it's ever compromised, the attacker can't wipe the table. The password is temporary on purpose: rotation replaces it in step 17, with one that no human ever sees.
14. **A known-good restore point.** `nova-pg` → **Actions** → **Take snapshot** → `nova-pg-baseline` → **Take snapshot**.
    > 💡 Automated backups plus the transaction logs, which RDS uploads to S3 about every 5 minutes, give **point-in-time restore** to any second in the 7-day window. That's an RPO of about 5 minutes, which meets R12, and GD-7 measures it. On a Multi-AZ instance, the backups are taken from the **standby**, so they don't slow the primary down.

### 🖥️ Phase 3 — The app's secret and its rotation

15. **The app's secret.** Secrets Manager → **Store a new secret**:
    - **Secret type:** *Credentials for Amazon RDS database* · **User name** `nova_app` · **Password** `TempOnly-Nova-123`.
    - **Encryption key:** `nova-secrets` · **Database:** select `nova-pg` → Next.
    - **Secret name** `nova/app/db` · tags → Next → leave **Automatic rotation** off → Next → **Store**.
    - Open it → **Overview** tab → **Retrieve secret value** → **Edit** → **Key/value** → **+ Add row**: `dbname` = `novadb` → **Save**.
    > 💡 The app reads `host`, `port`, `username`, `password` and `dbname` from this one JSON value, so the manifest carries only the secret's **name** (step 33). The ARN ends in 6 random characters, which matters for the policy in step 30.
16. **An email whenever a password changes.** EventBridge → **Rules** → **Create rule**:
    - **Name** `nova-secret-rotated` · **Event bus** `default` · **Rule with an event pattern** → Next.
    - **Event source:** *AWS events or EventBridge partner events* · **Creation method:** *Custom pattern (JSON editor)*:

      ```json
      {
        "source": ["aws.secretsmanager"],
        "detail-type": ["Secret Label Updated"],
        "detail": {
          "name": [{ "prefix": "nova/" }, { "prefix": "rds!" }],
          "labelUpdated": ["AWSCURRENT"]
        }
      }
      ```

    - **Target:** *AWS service* → **SNS topic** → `lab2-alerts` → Next → Next → **Create rule**.
    > 💡 The `rds!` prefix is the lesson from Task 5 step 26: it also catches the RDS-managed master secret, so you hear about both rotations.
17. **Rotation, built right the first time.** `nova/app/db` → **Rotation** tab → **Rotation configuration** → **Edit rotation**:
    - Turn on **Automatic rotation** · **Schedule expression builder** → every **30 days** · ✅ **Rotate immediately when the secret is stored**.
    - **Rotation function:** **Create a new Lambda function** → name `nova-rotate-app-db` (the console adds the prefix `SecretsManager`) · **Rotation strategy:** **Single user** → **Save**.

    The console deploys AWS's rotation template as a CloudFormation stack (about 2 minutes), and copies the database's network settings to the function: the data subnets and `nova-sg-db`. Because the endpoint (step 5) and the self-reference rule (step 4) already exist, the first rotation succeeds, without the two failures you fixed in Task 5.
18. **Prove it.**
    - Lambda → `SecretsManagernova-rotate-app-db` → **Configuration** → **VPC**: `nova-data-a`, `nova-data-b` and `nova-sg-db`.
    - **Monitor** → **View CloudWatch logs** → the newest log stream shows all four steps:

      ```text
      createSecret: Successfully put secret for ARN … and version ….
      setSecret: Successfully set password for user nova_app in PostgreSQL DB for secret arn ….
      testSecret: Successfully signed into PostgreSQL DB with AWSPENDING secret in ….
      finishSecret: Successfully set AWSCURRENT stage to version … for secret ….
      ```

    - `lab2-alerts` emails you that `AWSCURRENT` moved on `nova/app/db`.
    - VPC shell: `PGUSER=nova_app PGPASSWORD='TempOnly-Nova-123' psql -c "select 1"` → ❌ `password authentication failed`. The temporary password is dead, and no human knows the new one.
19. **An alarm for a rotation that fails.** CloudWatch → **Alarms** → **Create alarm** → **Select metric** → **Lambda** → **By Function Name** → `SecretsManagernova-rotate-app-db` · **Errors**:
    - **Statistic** *Sum* · **Period** *5 minutes* → **Static**, *Greater/Equal* `1` → **Additional configuration** → **Missing data treatment:** *Treat missing data as good (not breaching threshold)*.
    - **Next** → **In alarm** → `lab2-alerts` → **Add notification** → **OK** → `lab2-alerts` → **Next** → name `nova-rotation-errors` → **Create alarm**.
    > 💡 If a rotation ever gets stuck, with `AWSPENDING` left on a version that isn't `AWSCURRENT`, use the `clear_pending` helper from Task 5 step 19 with the secret ID changed to `nova/app/db`. That's **🔧 Necessary CLI**, because the console can't move a label.

### 🖥️ Phase 4 — The cluster and the image supply chain

20. **Start the cluster first** (it takes about 15 minutes; do steps 21–27 while it builds). EKS → **Clusters** → **Create cluster** → **Quick configuration (with EKS Auto Mode)**:
    - **Name** `nova-eks` · keep the default **Kubernetes version**.
    - **Cluster IAM role** `AmazonEKSAutoClusterRole` · **Node IAM role** `AmazonEKSAutoNodeRole` (both kept from Task 7).
    - **VPC** `nova-vpc` → **Subnets:** keep **only** `nova-subnet-private1-<az>` and `nova-subnet-private2-<az>`. Remove any public or data subnet the console pre-selected.
    - **Create**. Add the tags afterwards, on the cluster's **Tags** tab.
    > 👀 These subnets are where Auto Mode launches nodes and where EKS places the control plane's network interfaces. The ALB doesn't go here: the Ingress finds the public subnets by their `kubernetes.io/role/elb` tag (step 3).
21. **A way out for the nodes.** VPC → **NAT gateways** → **Create NAT gateway**:
    - **Name** `nova-nat-a` · **Subnet** `nova-subnet-public1-<az>` · **Connectivity type** *Public*. If the console asks for an availability mode, choose the **zonal** one.
    - **Allocate Elastic IP** → **Create NAT gateway**. Wait for **Available** (1–2 minutes).
    - **Route tables** → `nova-rtb-private1-<az>` → **Routes** → **Edit routes** → **Add route**: `0.0.0.0/0` → **NAT gateway** `nova-nat-a` → **Save changes**. Repeat for `nova-rtb-private2-<az>`. Leave `nova-rtb-data` alone.
    > 💡 One NAT gateway in AZ a is a lab saving, and a deliberate AZ dependency: if AZ a fails, the nodes and pods in AZ b lose their way out to ECR, EKS Auth (Pod Identity's credentials) and CloudWatch. Production uses one NAT gateway per AZ, or interface endpoints instead (Phase 10 compares the costs). Image layers come from S3 through the free gateway endpoint either way.
22. **The registry.** ECR → **Private registry** → **Repositories** → **Create repository**:
    - **Repository name** `nova/app` · **Image tag mutability:** **Immutable** · **Encryption configuration:** **AWS KMS** → `aws/ecr` · tags → **Create**.
    - **Private registry** → **Scanning** → **Edit** → **Basic scanning** → **Scan on push filters:** add `nova/*` → **Save**.
    - **Private registry** → **Pull through cache** → **Add rule** → **Upstream registry** *Amazon ECR Public* → **Next** → prefix `ecr-public` → **Next** → **Create**. (Task 7's cleanup deleted this rule.)
    > 💡 The Python base image and `busybox` come through this cache from ECR Public's copies of the Docker official images. Once they're cached, an upstream rate limit or outage can't block your builds or your pods.
23. **🔧 Necessary CLI** (the console can't build images or log Docker in to ECR). In the **normal** CloudShell tab, replace `<REGION>` and run:

    ```bash
    export AWS_PAGER="" REGION=<REGION>
    ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
    ECR=$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com
    aws ecr get-login-password --region $REGION | docker login --username AWS --password-stdin $ECR
    echo "export AWS_PAGER='' REGION=$REGION ACCOUNT_ID=$ACCOUNT_ID ECR=$ECR" > ~/nova-env.sh
    ```

    **Login Succeeded**. In every new CloudShell session, run `source ~/nova-env.sh` first (and the login line again before a push). Later steps append more variables to this file.
24. **The app.** A small Flask order service. It fetches its database credentials from Secrets Manager with the pod's own role, connects with `verify-full` TLS, logs one JSON line per request, fetches the secret again when a password stops working, and hands out presigned upload links:

    ```bash
    mkdir -p ~/nova && cd ~/nova
    cat > app.py <<'EOF'
    import json
    import os
    import socket
    import time
    import uuid
    from contextlib import closing

    import boto3
    import psycopg2
    from botocore.config import Config
    from flask import Flask, g, jsonify, request
    from werkzeug.exceptions import HTTPException

    REGION = os.environ["AWS_REGION"]
    SECRET_ID = os.environ["SECRET_ID"]
    BUCKET = os.environ["BUCKET"]
    VERSION = os.environ.get("APP_VERSION", "dev")
    POD = socket.gethostname()

    app = Flask(__name__)
    secrets = boto3.client(
        "secretsmanager",
        region_name=REGION,
        config=Config(connect_timeout=3, read_timeout=5,
                      retries={"total_max_attempts": 2, "mode": "standard"}),
    )
    s3 = boto3.client(
        "s3",
        region_name=REGION,
        endpoint_url=f"https://s3.{REGION}.amazonaws.com",
        config=Config(signature_version="s3v4", s3={"addressing_style": "virtual"}),
    )
    _creds = None


    def log(level, event, **fields):
        print(json.dumps({"level": level, "event": event, "pod": POD,
                          "version": VERSION, **fields}), flush=True)


    def get_creds(refresh=False):
        global _creds
        if _creds is None or refresh:
            _creds = json.loads(secrets.get_secret_value(SecretId=SECRET_ID)["SecretString"])
        return _creds


    def connect():
        for attempt in (1, 2):
            c = get_creds(refresh=(attempt == 2))
            try:
                return psycopg2.connect(
                    host=c["host"], port=c.get("port", 5432), dbname=c["dbname"],
                    user=c["username"], password=c["password"],
                    sslmode="verify-full", sslrootcert="/app/global-bundle.pem",
                    connect_timeout=3,
                )
            except psycopg2.OperationalError as e:
                if attempt == 1 and "password authentication failed" in str(e):
                    log("WARN", "db_auth_failed_refetching_secret")
                    continue
                raise


    def query(sql, args=(), fetch="all"):
        with closing(connect()) as conn:
            with conn, conn.cursor() as cur:
                cur.execute(sql, args)
                return cur.fetchone() if fetch == "one" else cur.fetchall()


    @app.before_request
    def start_timer():
        g.t0 = time.time()


    @app.after_request
    def log_request(resp):
        if request.path != "/healthz":
            log("INFO", "request", method=request.method, path=request.path,
                status=resp.status_code, ms=round((time.time() - g.get("t0", time.time())) * 1000))
        return resp


    @app.errorhandler(Exception)
    def unhandled(e):
        if isinstance(e, HTTPException):
            return e
        log("ERROR", "unhandled_error", error=str(e)[:300])
        return jsonify(error="service unavailable"), 503


    @app.get("/healthz")
    def healthz():
        return "ok\n"


    @app.get("/")
    def home():
        try:
            db_ip, orders = query("SELECT host(inet_server_addr()), count(*) FROM orders", fetch="one")
        except Exception as e:
            log("ERROR", "db_error", error=str(e)[:300])
            return f"NovaCart {VERSION} | pod {POD} | database unavailable\n", 503
        return f"NovaCart {VERSION} | pod {POD} | db {db_ip} | orders {orders}\n"


    @app.get("/api/orders")
    def list_orders():
        rows = query("SELECT id, item, created_at FROM orders ORDER BY id DESC LIMIT 10")
        return jsonify([{"id": r[0], "item": r[1], "created_at": r[2].isoformat()} for r in rows])


    @app.post("/api/orders")
    def create_order():
        body = request.get_json(silent=True)
        item = str(body.get("item", "")).strip() if isinstance(body, dict) else ""
        if not 1 <= len(item) <= 100:
            return jsonify(error="item must be 1-100 characters"), 400
        (order_id,) = query("INSERT INTO orders (item) VALUES (%s) RETURNING id", (item,), fetch="one")
        log("INFO", "order_created", order_id=order_id)
        return jsonify(id=order_id, item=item), 201


    @app.get("/api/upload-url")
    def upload_url():
        name = os.path.basename(request.args.get("name", ""))
        if not 1 <= len(name) <= 80:
            return jsonify(error="name must be 1-80 characters"), 400
        key = f"uploads/{uuid.uuid4()}-{name}"
        params = {"Bucket": BUCKET, "Key": key}
        return jsonify(
            key=key,
            put_url=s3.generate_presigned_url("put_object", Params=params, ExpiresIn=300),
            get_url=s3.generate_presigned_url("get_object", Params=params, ExpiresIn=300),
            expires_in=300,
        )
    EOF
    cat > requirements.txt <<'EOF'
    flask==3.1.*
    gunicorn==23.*
    boto3>=1.35
    psycopg2-binary==2.9.*
    EOF
    cat > Dockerfile <<'EOF'
    ARG BASE_IMAGE
    FROM $BASE_IMAGE
    ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install --no-cache-dir -r requirements.txt
    ADD https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem /app/global-bundle.pem
    RUN chmod 644 /app/global-bundle.pem
    COPY app.py .
    ARG VERSION=dev
    ENV APP_VERSION=$VERSION
    USER 10001
    EXPOSE 8080
    CMD ["gunicorn", "-b", "0.0.0.0:8080", "-w", "2", "--threads", "4", "--graceful-timeout", "15", "--worker-tmp-dir", "/dev/shm", "app:app"]
    EOF
    ```

    > 👀 Read the app before you run it. **Nothing secret is in it**: only the secret's name arrives, as an environment variable. `/healthz` never touches the database, so a database problem can't make Kubernetes restart healthy pods. `verify-full` checks that the server's certificate was issued by the RDS CA in `global-bundle.pem` **and** matches the host name, which is what Task 4's 🧠 said `require` doesn't do.
    > 💡 In the Dockerfile, `chmod` is needed because `ADD` from a URL creates the file readable only by root, and the app runs as user `10001`. Gunicorn's `--worker-tmp-dir /dev/shm` is needed because the container's root filesystem will be read-only (step 33). The app opens one database connection per request to stay simple; production apps use a connection pool, or **RDS Proxy** (stretch S2).
25. **Build and push three releases**, including a broken one for GD-3:

    ```bash
    cd ~/nova
    BASE=$ECR/ecr-public/docker/library/python:3.12-slim
    for v in 1.0.0 1.0.1; do
      docker build --build-arg BASE_IMAGE=$BASE --build-arg VERSION=$v -t $ECR/nova/app:$v . && docker push $ECR/nova/app:$v
    done
    rm -rf ~/nova-bad && cp -r ~/nova ~/nova-bad && echo 'raise RuntimeError("bad release")' >> ~/nova-bad/app.py
    docker build --build-arg BASE_IMAGE=$BASE --build-arg VERSION=1.0.2 -t $ECR/nova/app:1.0.2 ~/nova-bad && docker push $ECR/nova/app:1.0.2
    docker pull $ECR/ecr-public/docker/library/busybox:latest
    ```

    > 👀 The first build pulled `python:3.12-slim` through your cache, which created the repository `ecr-public/docker/library/python`. The `1.0.1` build reuses every layer up to `COPY app.py`; only the version layers differ, because `ARG VERSION` comes **after** the slow `pip install`. Order Dockerfile lines from the least to the most often changed. The last line creates the `busybox` cache repository that AT-15 needs.
26. **Read the scan.** ECR → `nova/app` → **Images**: three tags, each with a **digest** and a **scan status**. Open `1.0.0` and read its **vulnerabilities** by severity, with the package to update for each one.
    > 💡 Basic scanning reads the **OS packages** of the Debian base image. It can't see Python packages, or the libpq and OpenSSL copies bundled inside the `psycopg2-binary` wheel. **Enhanced** scanning (Amazon Inspector) covers language packages too and rescans as new CVEs are published (stretch S5).
27. **A lifecycle policy, tested before you trust it.** ECR → **Repositories** → select `nova/app` → **Actions** → **Lifecycle policies** → **Edit test rules** → **Create rule**:
    - Rule 1: **Rule priority** `1` · **Rule description** `expire untagged after 1 day` · **Image status** *Untagged* · **Match criteria** *Days since image created* `1` · **Rule action** *Expire* → **Save**.
    - Rule 2: **Rule priority** `2` · **Rule description** `keep the newest releases` · **Image status** *Tagged (prefix matching)*, tag prefix `1.` · **Match criteria** *Image count* `2` · **Rule action** *Expire* → **Save**.
    - **Save and run test**. Under **Image matches for test lifecycle rules**, `1.0.0` would expire: the release you're about to deploy, and your rollback target once AT-10 has moved the shop to `1.0.1`.
    - Edit rule 2 → **Image count** `10` → **Save and run test** → no matches. Now **Apply as lifecycle policy**.
    > 💡 This is the trap from Task 7 step 10, caught by a test instead of by an `ImagePullBackOff` during an incident. Size *keep the newest N* to cover every release that might still run or be rolled back to.

### 🖥️ Phase 5 — Identities, the app and its front door

28. **Explore the cluster, then let the pods in.** When `nova-eks` shows **Active**:
    - **Compute** → **Nodes:** empty. **Access** → **Access entries:** your own identity with `AmazonEKSClusterAdminPolicy`, plus the entries Auto Mode created for its roles.
    - **Networking:** copy the **Cluster security group** ID (named `eks-cluster-sg-nova-eks-…`) as `<CLUSTER_SG>`.
    - EC2 → **Security groups** → `nova-sg-db` → **Edit inbound rules** → **Add rule** → **PostgreSQL 5432** from `<CLUSTER_SG>` → **Save rules**.
    - `nova-sg-endpoints` → **Edit inbound rules** → **Add rule** → **HTTPS 443** from `<CLUSTER_SG>` → **Save rules**.
    > 👀 `nova-sg-db` now has exactly three sources: `nova-sg-dbclient`, itself and `<CLUSTER_SG>`. Compare both groups with your Phase 0 matrix.
    > 💡 Auto Mode nodes use the **cluster security group**, and so do the pods on them (and the control plane's network interfaces). That's simple but coarse: **every** pod in the cluster can now reach the database on 5432, not just `nova-app`. Only the password stops the others. For per-app network rules, use Kubernetes **NetworkPolicies** or a custom NodeClass with its own security group (stretch S11).
29. **Two people, two scopes.** IAM → **Roles** → **Create role** → **AWS account** → **This account** → **Next** → attach **no** policies → **Next** → name `nova-developer` → **Create role**. Open it → **Add permissions** → **Create inline policy** → **JSON** → paste this → name `nova-eks-console` → **Create policy**. Then do the same for **`nova-auditor`**:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "EksConsoleAndKubeconfig",
          "Effect": "Allow",
          "Action": ["eks:Describe*", "eks:List*", "eks:AccessKubernetesApi"],
          "Resource": "*"
        }
      ]
    }
    ```

    Then EKS → `nova-eks` → **Access** → **Access entries** → **Create access entry**, once for each role:
    - **IAM principal ARN** `arn:aws:iam::<ACCOUNT_ID>:role/nova-developer` · **Type** *Standard* → **Next** → **Add access policy:** **Policy name** `AmazonEKSEditPolicy` · **Access scope** *Kubernetes namespace* · **Namespace** `nova` → **Add policy** → **Next** → **Create**.
    - **IAM principal ARN** `arn:aws:iam::<ACCOUNT_ID>:role/nova-auditor` · **Type** *Standard* → **Next** → **Add access policy:** **Policy name** `AmazonEKSViewPolicy` · **Access scope** *Cluster* → **Add policy** → **Next** → **Create**.
    > 💡 `AmazonEKSEditPolicy` lets developers change almost anything in `nova`, including Secrets, and it includes `kubectl exec`. Inside a pod, they act with **the pod's IAM role**, so they can read whatever the app can. Production teams often give developers a narrower Kubernetes group bound to their own RBAC Role, and keep exec for break-glass access. `AmazonEKSViewPolicy` reads almost everything except Secrets, which is what an auditor needs.
30. **The app's own AWS identity.** IAM → **Roles** → **Create role** → **AWS service** → **EKS** → **EKS - Pod Identity** → **Next** → no policies → name `nova-pod-app` → **Create role**. Add an inline policy named `nova-app-access`, replacing `<REGION>`, `<ACCOUNT_ID>`, `<SUFFIX>`, `<SECRETS_KEY_ID>` and `<DATA_KEY_ID>`:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "ReadOneSecret",
          "Effect": "Allow",
          "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
          "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:nova/app/db-??????"
        },
        {
          "Sid": "DecryptThroughSecretsManagerOnly",
          "Effect": "Allow",
          "Action": "kms:Decrypt",
          "Resource": "arn:aws:kms:<REGION>:<ACCOUNT_ID>:key/<SECRETS_KEY_ID>",
          "Condition": {
            "StringEquals": { "kms:ViaService": "secretsmanager.<REGION>.amazonaws.com" }
          }
        },
        {
          "Sid": "UploadsOnly",
          "Effect": "Allow",
          "Action": ["s3:PutObject", "s3:GetObject"],
          "Resource": "arn:aws:s3:::nova-assets-<SUFFIX>/uploads/*"
        },
        {
          "Sid": "UseDataKeyThroughS3Only",
          "Effect": "Allow",
          "Action": ["kms:GenerateDataKey", "kms:Decrypt"],
          "Resource": "arn:aws:kms:<REGION>:<ACCOUNT_ID>:key/<DATA_KEY_ID>",
          "Condition": {
            "StringEquals": { "kms:ViaService": "s3.<REGION>.amazonaws.com" }
          }
        }
      ]
    }
    ```

    Then EKS → `nova-eks` → **Access** → **Pod Identity** tab → **Create** → **IAM role** `nova-pod-app` · **Kubernetes namespace** `nova` · **Kubernetes service account** `nova-app` → **Create**.
    > 💡 Each statement is the smallest that works: one secret (`-??????` matches the 6 random characters at the end of its ARN), one prefix of one bucket, and each key only through the one service that should use it. The app can't read the `rds!` master secret, list the bucket or delete anything (AT-6). A presigned URL can never do more than the identity that signed it, so these two S3 actions are also the most an upload link can ever do.
31. **Add-ons.** EKS → `nova-eks` → **Add-ons** → **Get more add-ons** → tick **Amazon CloudWatch Observability** and **Metrics Server** (in the community add-ons section) → **Next**. For CloudWatch Observability, under **Add-on access**, choose **EKS Pod Identity** → **Create recommended role** (an IAM tab creates it; come back, refresh and select it). Keep the default versions → **Next** → **Create**. Wait until both show **Active**.
    > 💡 This time there's no Secrets Store CSI driver. The app calls Secrets Manager itself, so it can fetch the new password the moment the old one fails (the retry in `connect()`, step 24) instead of waiting for a remounted file or a restart.
32. **🔧 Necessary CLI** (kubectl). Connect as yourself:

    ```bash
    source ~/nova-env.sh
    aws eks update-kubeconfig --name nova-eks --region $REGION --alias nova-admin
    kubectl get nodes
    kubectl get pods -A
    ```

    `get nodes` shows no node, or one: as soon as the add-ons' pods need somewhere to run, Auto Mode launches a node for them. `get pods -A` lists the CloudWatch agent, Fluent Bit and Metrics Server pods.
33. **🔧 Deploy NovaCart.** First, the certificate:
    - **Track A:** **Certificate Manager** → your `*.<DOMAIN>` certificate from Task 2 step 23 → copy its **ARN**.
    - **Track B:** Task 2's self-signed certificate lasted only 30 days, so make one for `shop.lab2.internal`:

      ```bash
      openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
        -keyout nova.key -out nova.crt \
        -subj "/CN=shop.lab2.internal" \
        -addext "subjectAltName=DNS:shop.lab2.internal"
      cat nova.crt; cat nova.key
      ```

      **Certificate Manager** → **Import a certificate** → paste the **certificate body** and the **private key** → **Import** → copy its **ARN**. Then delete the key: `rm nova.key`.

    Note the ARN as `<CERT_ARN>`. Now write the manifest. The heredoc is **unquoted** (`<<EOF`), so the shell fills in `$ECR`, `$REGION`, `$BUCKET` and `$CERT_ARN`; nothing else in the file contains a `$`:

    ```bash
    echo "export BUCKET=nova-assets-<SUFFIX> CERT_ARN=<CERT_ARN>" >> ~/nova-env.sh
    source ~/nova-env.sh
    cd ~/nova
    cat > nova.yaml <<EOF
    apiVersion: v1
    kind: Namespace
    metadata:
      name: nova
    ---
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: nova-app
      namespace: nova
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: nova-app
      namespace: nova
    spec:
      replicas: 3
      progressDeadlineSeconds: 120
      selector:
        matchLabels:
          app: nova-app
      strategy:
        type: RollingUpdate
        rollingUpdate:
          maxUnavailable: 0
          maxSurge: 1
      template:
        metadata:
          labels:
            app: nova-app
        spec:
          serviceAccountName: nova-app
          securityContext:
            runAsNonRoot: true
            seccompProfile:
              type: RuntimeDefault
          topologySpreadConstraints:
            - maxSkew: 1
              topologyKey: topology.kubernetes.io/zone
              whenUnsatisfiable: DoNotSchedule
              labelSelector:
                matchLabels:
                  app: nova-app
          containers:
            - name: app
              image: $ECR/nova/app:1.0.0
              ports:
                - containerPort: 8080
              env:
                - name: AWS_REGION
                  value: $REGION
                - name: SECRET_ID
                  value: nova/app/db
                - name: BUCKET
                  value: $BUCKET
              resources:
                requests:
                  cpu: 100m
                  memory: 192Mi
                limits:
                  memory: 384Mi
              readinessProbe:
                httpGet:
                  path: /healthz
                  port: 8080
                periodSeconds: 5
              livenessProbe:
                httpGet:
                  path: /healthz
                  port: 8080
                initialDelaySeconds: 10
                periodSeconds: 10
              lifecycle:
                preStop:
                  exec:
                    command: ["sleep", "10"]
              securityContext:
                allowPrivilegeEscalation: false
                readOnlyRootFilesystem: true
                capabilities:
                  drop: ["ALL"]
    ---
    apiVersion: policy/v1
    kind: PodDisruptionBudget
    metadata:
      name: nova-app
      namespace: nova
    spec:
      minAvailable: 2
      selector:
        matchLabels:
          app: nova-app
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: nova-app
      namespace: nova
    spec:
      selector:
        app: nova-app
      ports:
        - port: 80
          targetPort: 8080
    ---
    apiVersion: autoscaling/v2
    kind: HorizontalPodAutoscaler
    metadata:
      name: nova-app
      namespace: nova
    spec:
      scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: nova-app
      minReplicas: 3
      maxReplicas: 8
      metrics:
        - type: Resource
          resource:
            name: cpu
            target:
              type: Utilization
              averageUtilization: 60
    ---
    apiVersion: eks.amazonaws.com/v1
    kind: IngressClassParams
    metadata:
      name: nova-alb
    spec:
      scheme: internet-facing
      loadBalancerName: nova-alb
      certificateARNs:
        - $CERT_ARN
      sslPolicy: ELBSecurityPolicy-TLS13-1-2-2021-06
    ---
    apiVersion: networking.k8s.io/v1
    kind: IngressClass
    metadata:
      name: nova-alb
    spec:
      controller: eks.amazonaws.com/alb
      parameters:
        apiGroup: eks.amazonaws.com
        kind: IngressClassParams
        name: nova-alb
    ---
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: nova-app
      namespace: nova
      annotations:
        alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
        alb.ingress.kubernetes.io/ssl-redirect: '443'
        alb.ingress.kubernetes.io/healthcheck-path: /healthz
    spec:
      ingressClassName: nova-alb
      rules:
        - http:
            paths:
              - path: /*
                pathType: ImplementationSpecific
                backend:
                  service:
                    name: nova-app
                    port:
                      number: 80
    EOF
    grep -nE 'image:|value: |arn:' nova.yaml
    ```

    The `grep` shows the filled-in values. If one is missing (for example `image: /nova/app:1.0.0`), you forgot `source ~/nova-env.sh`: run it and write the file again. **Track B only:** remove the redirect with `sed -i '/ssl-redirect/d' nova.yaml`. A browser-based canary rejects a self-signed certificate (Task 6 step 13), so port 80 has to answer directly. Then apply it: `kubectl apply -f nova.yaml`.
    > 💡 What's new since Task 7:
    > - **Security contexts:** the container runs as user `10001`, can't gain privileges, has no Linux capabilities and can't write to its own filesystem, and the `RuntimeDefault` seccomp profile blocks unusual system calls. Someone who breaks into the app can't install tools or leave anything behind.
    > - **`progressDeadlineSeconds: 120`:** a rollout that makes no progress for 2 minutes is marked **failed** (GD-3), instead of after the default 10 minutes. Kubernetes doesn't roll back by itself; you, or your pipeline, do that.
    > - **PodDisruptionBudget:** voluntary disruptions, such as Auto Mode replacing or consolidating a node, can take only one of the three pods at a time.
    > - **HPA:** it's in the same file now. Under GitOps, remove `replicas` from the Deployment; otherwise every sync resets it to 3, and the HPA has to scale out again.
    > - **IngressClassParams:** it fixes the ALB's name, certificate and TLS policy at the class level. It's cluster-scoped, so a developer with access only to `nova` can't weaken it. The Ingress annotations add the HTTPS listener and the redirect from HTTP.
34. **Watch it come up.**

    ```bash
    kubectl get pods -n nova -o wide -w
    ```

    The pods stay **Pending** until Auto Mode has nodes for them, then turn **Running** and **1/1** ready. Press Ctrl+C, then wait for the ALB:

    ```bash
    kubectl get nodeclaims
    kubectl get ingress -n nova -w
    ```

    When **ADDRESS** shows `nova-alb-….elb.amazonaws.com`, press Ctrl+C, note it as `<ALB_DNS>` and save it:

    ```bash
    ALB=$(kubectl get ingress nova-app -n nova -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
    SHOP=https://shop.<DOMAIN>          # Track B: SHOP=http://$ALB
    echo "export ALB=$ALB SHOP=$SHOP" >> ~/nova-env.sh
    curl -sI http://$ALB/ | grep -iE '^(HTTP|location)'   # Track A: 301, Location: https://…:443/
    curl -sk https://$ALB/              # NovaCart 1.0.0 | pod nova-app-… | db 10.30.2x.x | orders 4
    ```

    A brand-new ALB's DNS name can take a few minutes to resolve. In EC2 → **Load Balancers** → `nova-alb`, **HTTP:80** redirects (Track B: forwards) and **HTTPS:443** uses your certificate with `ELBSecurityPolicy-TLS13-1-2-2021-06`. The target group's three targets are **pod IPs**, all **healthy**.
    > 👀 `orders 4` proves the whole chain: Pod Identity gave the pod credentials, Secrets Manager returned `nova/app/db` through the endpoint, KMS decrypted it, and PostgreSQL accepted a `verify-full` TLS login with a password no human has seen. `db 10.30.20.x` or `10.30.21.x` tells you which AZ holds the primary; watch it change in GD-2.
35. **🔧 Necessary CLI** (proving an IAM role from inside a workload):

    ```bash
    kubectl exec -n nova deploy/nova-app -- python -c "import boto3; print(boto3.client('sts').get_caller_identity()['Arn'])"
    ```

    It prints `arn:aws:sts::<ACCOUNT_ID>:assumed-role/nova-pod-app/…`: the app's own role, not the node's.
36. **Prove the people's limits.** Each `update-kubeconfig` also switches you to the new context:

    ```bash
    aws eks update-kubeconfig --name nova-eks --region $REGION --alias nova-dev \
      --role-arn arn:aws:iam::$ACCOUNT_ID:role/nova-developer
    kubectl auth can-i create deployments -n nova                # yes
    kubectl auth can-i get pods -n kube-system                   # no
    kubectl auth can-i create pods --subresource=exec -n nova    # yes
    aws eks update-kubeconfig --name nova-eks --region $REGION --alias nova-audit \
      --role-arn arn:aws:iam::$ACCOUNT_ID:role/nova-auditor
    kubectl get pods -A                                          # works
    kubectl auth can-i delete pods -n nova                       # no
    kubectl auth can-i get secrets -n nova                       # no
    kubectl config use-context nova-admin
    ```

    **Don't skip the last line**, or the next steps fail with Forbidden.
    > 👀 Write `pods/exec` as `--subresource=exec`. `kubectl auth can-i create pods/exec` asks about a pod **named** `exec`, and its answer means nothing.

### 🖥️ Phase 6 — DNS, failover and the maintenance page

37. **Track A: the maintenance page.** S3 → **Create bucket** → **General purpose** → **Name** `shop.<DOMAIN>` (it must match the record name exactly):
    - **Uncheck** *Block all public access* and tick the acknowledgement · **Default encryption** *SSE-S3* · tags → **Create bucket**.
    - On your laptop, create `index.html` containing `<h1>NovaCart maintenance - back soon</h1>`, and upload it.
    - **Properties** → **Static website hosting** → **Edit** → *Enable* → *Host a static website* → index `index.html` → **Save changes**.
    - **Permissions** → **Bucket policy** → **Edit** → the `PublicReadForWebsite` policy from Task 1 step 26, with `"Resource": "arn:aws:s3:::shop.<DOMAIN>/*"` → **Save changes**.
    - Open the **Bucket website endpoint** (at the bottom of **Properties**) → your maintenance page.
    > 💡 This bucket is the one deliberate exception to *"only the load balancer is public"*: a single static page with nothing secret in it. IAM Access Analyzer will flag it, and Phase 10 archives that finding with a written reason. That's how you document an accepted risk instead of ignoring it.
38. **Track A: a health check on the ALB itself.** Route 53 → **Health checks** → **Create health check**:
    - **Name** `nova-hc-shop` · **Endpoint** · **Specify endpoint by:** *Domain name*.
    - **Protocol** *HTTPS* · **Domain name** `<ALB_DNS>` · **Port** `443` · **Path** `/healthz`.
    - **Advanced configuration:** request interval *Standard (30 s)*, failure threshold **3**.
    - **Next** → **Create alarm:** *No* → **Create health check**. After about a minute it shows **Healthy**.
    > 💡 Three choices, each for a reason:
    > - **The ALB's own name, not `shop.<DOMAIN>`.** A check on the failover name tests whatever DNS currently returns. After a failover it would check the maintenance page, turn healthy, fail back, and flap.
    > - **HTTPS, not HTTP.** On port 80 the ALB answers every request itself with a 301, and Route 53 counts any 2xx or 3xx as healthy, so an HTTP check would pass with every pod dead. Route 53 doesn't validate certificates.
    > - **`/healthz` is shallow:** it proves that the ALB and at least one pod answer. A database problem doesn't fail it, on purpose, because the maintenance page wouldn't fix that. The canary (step 43) and `nova-app-errors` (step 44) catch database problems.
    >
    > There's no alarm on the health check: Route 53 publishes its metrics only in us-east-1, and the composite alarm (step 45) does the paging.
39. **Track A: the failover record.** Route 53 → **Hosted zones** → `<DOMAIN>` → **Create record**:
    - **Primary:** `shop` · A · **Alias** on → *Alias to Application and Classic Load Balancer* → `<REGION>` → `dualstack.nova-alb-…` · **Routing policy** *Failover* · **Failover record type** *Primary* · **Health check ID** `nova-hc-shop` · **Evaluate target health** *Yes* · **Record ID** `primary`.
    - **Add another record:** `shop` · A · **Alias** on → *Alias to S3 website endpoint* → `<REGION>` → the `shop.<DOMAIN>` endpoint · *Failover* · **Secondary** · no health check · **Evaluate target health** *No* · **Record ID** `secondary` → **Create records**.

    Test it from CloudShell:

    ```bash
    dig shop.<DOMAIN> +short                                        # the ALB's IP addresses
    curl -sI http://shop.<DOMAIN>/ | grep -iE '^(HTTP|location)'    # 301, Location: https://shop.<DOMAIN>:443/
    curl -s https://shop.<DOMAIN>/                                  # NovaCart 1.0.0 | … (no -k: the certificate is trusted)
    ```

    > 💡 The primary can fail in **two** ways: its health check, or **Evaluate target health**, which marks the alias unhealthy when the ALB has no healthy targets. The secondary has neither, so it's always available. That matters: if every record in a failover pair is unhealthy, Route 53 treats them all as healthy and keeps answering with the primary. The fallback must never depend on a check.
    > 👀 Think ahead: after a failover, `https://shop.<DOMAIN>` **fails**. An S3 website endpoint speaks only HTTP, and browsers that saw the ALB's 301 remember the redirect to HTTPS. Customers get a connection error instead of the maintenance page. Real shops put CloudFront in front of both origins (stretch S4). GD-5 shows you this.
40. **Track B: a private name for the shop.** Route 53 → **Hosted zones** → `lab2.internal` → **Edit hosted zone** → **Add VPC** → **Region** `<REGION>` · **VPC** `nova-vpc` → **Save changes**. (If you deleted the zone: **Create hosted zone**: **Name** `lab2.internal` · **Private hosted zone** · **Region** `<REGION>` · **VPC** `nova-vpc` → **Create**.) Then **Create record** → `shop` · A · **Alias** on → *Alias to Application and Classic Load Balancer* → `<REGION>` → `dualstack.nova-alb-…` · *Simple routing* → **Create records**. Test it from `nova-vpc-shell`:

    ```bash
    curl -sI http://shop.lab2.internal/ | head -1     # HTTP/1.1 200 OK
    curl -sk https://shop.lab2.internal/              # NovaCart 1.0.0 | …
    ```

    > 💡 Only the **name** is private. The ALB is internet-facing, so the VPC shell reaches its public IPs through `nova-nat-a`, and from outside the VPC you use `<ALB_DNS>`. Track B has no failover record: read the Track A results of GD-5 to see what it would do.

### 🖥️ Phase 7 — Observability and audit

41. **Traffic and logs.** Open a **second** CloudShell tab and leave this loop running through Phase 9. It stands in for your customers:

    ```bash
    source ~/nova-env.sh
    while true; do curl -sf -m 3 "$SHOP/" || echo "FAILED $(date +%T)"; sleep 0.5; done
    ```

    Each line names the version, the pod and the database IP that answered. Then, in CloudWatch:
    - **Log groups:** set **1 week** retention (select the groups → **Actions** → **Edit retention setting(s)**) on the four `/aws/containerinsights/nova-eks/…` groups, `/aws/rds/instance/nova-pg/postgresql` and `/aws/lambda/SecretsManagernova-rotate-app-db`.
    - **Logs Insights** → log group `/aws/containerinsights/nova-eks/application`. First the raw lines:

      ```
      fields @timestamp, kubernetes.pod_name, log
      | filter kubernetes.namespace_name = "nova"
      | sort @timestamp desc
      | limit 20
      ```

      Expand one event (the arrow at its left). Fluent Bit keeps the original line in `log` and, because the line is JSON, also parses it into `log_processed`. So the app's fields are real fields that you can count and average:

      ```
      filter kubernetes.namespace_name = "nova" and log_processed.event = "request"
      | stats count(*) as requests, avg(log_processed.ms) as avg_ms, pct(log_processed.ms, 99) as p99_ms by log_processed.status
      ```

      Then the query you'll want during incidents. Run it, then **Save** it as `nova-errors`:

      ```
      fields @timestamp, kubernetes.pod_name, log_processed.level, log_processed.event, log_processed.error
      | filter kubernetes.namespace_name = "nova" and log_processed.level in ["WARN", "ERROR"]
      | sort @timestamp desc
      | limit 50
      ```

      If your events have no `log_processed`, filter with `filter log like /db_error/` instead.
    - **Live Tail** → log group `/aws/containerinsights/nova-eks/application` → **Filter pattern** `order_created` → **Start**. In CloudShell, place an order: `curl -s -X POST -H 'Content-Type: application/json' -d '{"item":"live-tail-test"}' $SHOP/api/orders`. Its `order_created` line streams in within seconds. Press **Stop**: Live Tail bills by the minute.
    > 💡 One JSON line per request, with the same field names in every pod, is what makes logs queryable. Compare this with splitting Apache's text lines into fields in Task 6.
42. **Count the error lines.** **Log groups** → `/aws/containerinsights/nova-eks/application` → **Metric filters** tab → **Create metric filter**:
    - **Filter pattern:**

      ```
      { $.kubernetes.namespace_name = "nova" && $.log_processed.level = "ERROR" }
      ```

    - **Next** → filter name `nova-error-lines` → metric namespace `Nova/app` → metric name `AppErrors` → metric value `1` → default value `0` → unit *Count* → **Next** → **Create metric filter**.
    > 💡 A **JSON** filter pattern matches parsed fields, so an order whose item happens to contain the word *ERROR* isn't counted. The default value `0` is published for every minute in which log lines arrived but none matched, so a quiet minute reads zero instead of leaving a gap. There are no error lines yet; Phase 9 will make plenty.
43. **A canary that shops like a customer.** CloudWatch → **Application Signals** → **Synthetics Canaries** → **Create canary** → **Use a blueprint** → **Heartbeat monitoring**:
    - **Name** `nova-shop` · **Application or endpoint URL:** Track A `https://shop.<DOMAIN>/` · Track B `http://<ALB_DNS>/`.
    - **Runtime version:** the default · **Schedule:** *Run continuously*, every **5 minutes**.
    - **Data storage:** leave blank · **Access permissions:** *Create a new role* · no alarms, no VPC · tags → **Create canary**.
    > 💡 This is the **deep** check that `/healthz` deliberately isn't. Every run goes through public DNS, the certificate, the ALB, a pod, Secrets Manager and the database, because `/` runs a query. If any of them breaks, the run fails.
44. **Four signals, none of which pages on its own.** Create each one with **Alarms** → **Create alarm** → **Select metric** → the metric below. **Datapoints to alarm** and **Missing data treatment** are under **Additional configuration**. Then **Next** → **Remove** the notification → the name → **Create alarm**.

    | Alarm | Metric | Condition | Datapoints to alarm | Missing data |
    |---|---|---|---|---|
    | `nova-canary-failed` | **CloudWatchSynthetics** → **CanaryName** → `SuccessPercent` for `nova-shop` | *Average*, *5 minutes*, *Lower than* `90` | `2` out of `2` | bad (breaching) |
    | `nova-alb-5xx` | **ApplicationELB** → **Per AppELB Metrics** → `HTTPCode_ELB_5XX_Count` for `nova-alb` | *Sum*, *1 minute*, *Greater/Equal* `5` | `1` out of `1` | good (not breaching) |
    | `nova-healthy-low` | **ApplicationELB** → **Per AppELB, per TG Metrics** → `HealthyHostCount` for the target group `k8s-nova-novaapp-…` | *Minimum*, *1 minute*, *Lower than* `2` | `2` out of `2` | bad (breaching) |
    | `nova-app-errors` | **Nova/app** → **Metrics with no dimensions** → `AppErrors` | *Sum*, *1 minute*, *Greater/Equal* `5` | `3` out of `3` | good (not breaching) |

    **No `HTTPCode_ELB_5XX_Count` for `nova-alb` yet?** It appears only after the ALB's first 5xx. Cause one with a planned 1-minute outage: `kubectl scale deployment nova-app -n nova --replicas=0`, wait 30 seconds, run `curl -sk https://$ALB/` a few times (each gets a 503), then `kubectl scale deployment nova-app -n nova --replicas=3`. A new metric can take up to 15 minutes to appear.
    > 💡 Missing data is a decision you make **per alarm**. The ALB publishes 5xx counts only in minutes that have errors, so silence is good news. A canary that stops reporting is bad news. `HealthyHostCount` may stop reporting when the target group has **no** targets at all, which is exactly when it must fire. `AppErrors` always has data while logs flow (its default value), and if the logs stop, the canary still notices.
45. **The one alarm that pages.** **Alarms** → **All alarms** → tick the four alarms from step 44 → **Create composite alarm**. Replace the generated condition with:

    ```
    ALARM("nova-canary-failed") OR ALARM("nova-app-errors") OR (ALARM("nova-alb-5xx") AND ALARM("nova-healthy-low"))
    ```

    **Next** → **In alarm** → `lab2-alerts` → **Add notification** → **OK** → `lab2-alerts` → **Next** → name `nova-outage` → **Create composite alarm**.
    > 💡 Read it as *"customers are hurting"*: a customer-like check keeps failing, **or** the app keeps logging errors, **or** users get errors from the ALB **because** no pod is healthy. A single unhealthy pod, a one-off 5xx or one failed canary run wakes nobody. The **OK** email tells the on-call engineer when it's over.
46. **Two alarms for a ticket, not a pager.** These email `lab2-alerts` directly; in production they'd go to a separate topic that opens tickets:
    - `nova-db-storage`: **RDS** → **Per-Database Metrics** → `FreeStorageSpace` for `nova-pg` → *Minimum*, *5 minutes* → **Static**, *Lower than* `1073741824` (1 GiB).
    - `nova-db-cpu-anomaly`: `CPUUtilization` for `nova-pg` → *Average*, *5 minutes* → **Conditions:** **Anomaly detection** → *Greater than the band* → **Anomaly detection threshold** `2`.

    For both: **Next** → **In alarm** → `lab2-alerts` → **Next** → the name → **Create alarm**.
    > 💡 Storage autoscaling (step 10) adds space when less than 10% is free, so this alarm means autoscaling has reached its 50 GiB maximum, or is waiting out the 6 hours it needs between two increases, while the disk keeps filling. The anomaly model needs up to 3 hours of data before its band appears (Task 6 step 1).
47. **One dashboard.** **Dashboards** → **Create dashboard** → `nova-ops` → **Create dashboard**. Add these widgets, naming each one before **Create widget** (as in Task 6 step 22):
    - **Traffic** (Line): **ApplicationELB** → **Per AppELB Metrics** → `RequestCount` for `nova-alb` → *Sum*, *1 minute*.
    - **5xx %** (Line): `HTTPCode_ELB_5XX_Count` (`m1`), `HTTPCode_Target_5XX_Count` (`m2`) and `RequestCount` (`m3`) for `nova-alb`, all *Sum*, *1 minute* → **Add math** → **Start with empty expression** → `100 * (FILL(m1, 0) + FILL(m2, 0)) / m3` → **Apply** → untick `m1`, `m2` and `m3`. `HTTPCode_Target_5XX_Count` appears only after the app's first 5xx; if it isn't listed yet, leave it out and edit the widget after GD-2.
    - **Latency p50/p99** (Line): `TargetResponseTime` for `nova-alb` → statistic `p50` → **Duplicate** the row → `p99`.
    - **Healthy pods** (Line): **Per AppELB, per TG Metrics** → `HealthyHostCount` (*Minimum*) and `UnHealthyHostCount` (*Maximum*) for `k8s-nova-novaapp-…`, *1 minute*.
    - **Cluster** (Line): under **ContainerInsights**, search for and add `cluster_node_count` for `nova-eks`, `namespace_number_of_running_pods` for the namespace `nova`, and `pod_cpu_utilization` for `nova-app`.
    - **Database** (Line): **RDS** → **Per-Database Metrics** → `CPUUtilization` and `DatabaseConnections` for `nova-pg`, with `DatabaseConnections` on the right Y axis.
    - **Errors and storage** (Number): `AppErrors` (*Sum*) and `FreeStorageSpace` for `nova-pg` (*Minimum*).
    - **Alarms** (Alarm status): `nova-outage`, its four children, the two ticket alarms and `nova-rotation-errors`.
    - **Recent errors** (Logs table): first **Save** the dashboard, because this widget comes from another page. Then Logs Insights → **Saved queries** → `nova-errors` → **Run query** → **Add to dashboard** → `nova-ops` → **Logs table** → **Add to dashboard**.

    Back on `nova-ops`, set the time range to **3h** and auto refresh to **1 minute**, then **Save** again.
    > 👀 Arrange it top-down, the way an incident unfolds: are customers hurting (alarms, traffic, 5xx %, latency), where (pods, cluster), and why (database, recent errors)?
48. **Who read the secret?** CloudTrail → **Event history** → **Lookup attributes** → **Event name** = `GetSecretValue`:
    - The **User name** column shows the pods' role sessions, the rotation function `SecretsManagernova-rotate-app-db`, and you, if you opened the secret in the console.
    - Open one of the app's events. `userIdentity.arn` is `arn:aws:sts::<ACCOUNT_ID>:assumed-role/nova-pod-app/…`, `requestParameters.secretId` is `nova/app/db`, `vpcEndpointId` is the ID of `nova-vpce-secretsmanager`, and `sourceIPAddress` is a pod IP in `10.30.10.x` or `10.30.11.x`.
    - Change the filter to **Event name** = `Decrypt` and open one from the same minute. `requestParameters.encryptionContext.SecretARN` names `nova/app/db`, and `userIdentity.invokedBy` is `secretsmanager.amazonaws.com`. The app never calls KMS itself: Secrets Manager does it on the app's behalf, with the app's permissions.
    > 💡 Each gunicorn worker fetches the secret once and keeps it (step 24), so expect about one read per worker start: 3 pods × 2 workers on every rollout, plus a fresh read after each rotation. A burst of reads, or a reader that isn't `nova-pod-app` or the rotation function, is worth an alert. Event history keeps 90 days of management events for free; for longer, send a trail to S3 or use CloudTrail Lake.

#### ⭐ Stretch goals (pick any)

| Stretch | What to do (console) | Skill |
|---|---|---|
| S1 | An **AWS Backup** plan for `nova-pg` with a copy to `<DR_REGION>`, or RDS → **Replicate automated backups** to `<DR_REGION>` | Cross-Region DR for the database |
| S2 | **RDS Proxy** in front of `nova-pg`, using `nova/app/db`, and point the app at the proxy's endpoint | Connection pooling, faster failovers |
| S3 | **IAM database authentication:** `GRANT rds_iam TO nova_app`, `rds-db:connect` in `nova-pod-app`, and a short-lived token instead of a password | Database logins with no password at all |
| S4 | **CloudFront** in front of the ALB and the maintenance bucket (with OAC), plus **AWS WAF** managed rules. Or a WAF web ACL on the ALB itself, through the `alb.ingress.kubernetes.io/wafv2-acl-arn` annotation | An HTTPS maintenance page, edge security |
| S5 | **Enhanced scanning** (Amazon Inspector) for `nova/*`, and an EventBridge rule that sends **critical** findings to `lab2-alerts` | Continuous vulnerability management |
| S6 | 🔧 A Graviton + Spot NodePool (Task 7 step 32), and `docker buildx build --platform linux/amd64,linux/arm64` | Cheaper compute, multi-arch images |
| S7 | A NAT gateway per AZ, or interface endpoints for ECR (`api` and `dkr`), STS, EKS Auth and CloudWatch Logs, and **no NAT at all** | Removing the single-AZ dependency |
| S8 | **Alternating users** rotation for `nova/app/db`, with a separate admin secret (Task 5 🧠 Q4) | Rotation with zero failed requests (fixes GD-4) |
| S9 | Mount `nova/app/db` with the Secrets Store CSI driver (Task 7 step 29), and compare how each approach survives a rotation | Choosing how secrets reach a pod |
| S10 | ECR **replication** of `nova/` to `<DR_REGION>`, with its own lifecycle policy there | Images ready for a Regional failover |
| S11 | 🔧 Kubernetes **NetworkPolicies** (enable them in a custom NodeClass) so that only `nova-app` pods reach 5432, or a custom NodeClass security group | Per-workload network isolation |
| S12 | **ABAC** with Pod Identity session tags: allow `uploads/${aws:PrincipalTag/kubernetes-namespace}/*` in one shared role | One role for many namespaces |

---

### ✅ Phase 8 — Acceptance tests (prove every requirement)

Record **Pass/Fail plus evidence** (a screenshot or a pasted result) for each one. This table becomes part of your deliverables. Keep the request loop from step 41 running throughout.

| # | Test (console unless noted) | Expected result | Req |
|---|---|---|---|
| AT-1 | 🔧 `kubectl get pods -n nova -o wide`, `kubectl get nodes -L topology.kubernetes.io/zone` and `kubectl get pdb -n nova` | 3 pods **Running** on nodes in **two different AZs**; the PDB allows **1** disruption | R1 |
| AT-2 | **Track A:** 🔧 `curl -sI http://shop.<DOMAIN>/`, then `openssl s_client -connect shop.<DOMAIN>:443 -servername shop.<DOMAIN> </dev/null 2>/dev/null \| openssl x509 -noout -subject -issuer -enddate`. ACM → your certificate | **301** to `https://`; the certificate is for `*.<DOMAIN>`, issued by **Amazon**; ACM shows **In use: Yes** and **Renewal eligibility: Eligible**. **Track B:** the same `openssl` command, with `<ALB_DNS>` in place of `shop.<DOMAIN>` both times, shows `CN = shop.lab2.internal`, but HTTP isn't redirected (step 33 removed the redirect), and an imported certificate never renews. Write down its expiry date and who will replace it | R4 |
| AT-3 | EC2 → **Network interfaces**, filtered on `nova-vpc`, with the **Public IPv4 address** column shown | Only the ALB's interfaces and `nova-nat-a`'s have public IPs. The nodes, the database, the endpoint, the rotation function and the VPC shell have none | R6 |
| AT-4 | 🔧 From the **normal** CloudShell tab: `dig +short <DB_ENDPOINT>`, then `timeout 5 bash -c "</dev/tcp/<DB_ENDPOINT>/5432" && echo OPEN \|\| echo BLOCKED`. Then `nova-sg-db` → **Inbound rules** | A private `10.30.20.x` or `10.30.21.x` address, then **BLOCKED**: nothing outside the VPC can reach it. `nova-sg-db` allows 5432 from exactly three security groups, and from no CIDR | R6 |
| AT-5 | 🔧 `kubectl exec -n nova deploy/nova-app -- env \| grep -iE 'pass\|secret'` and `kubectl get secrets -n nova`. Search `app.py`, `Dockerfile` and `nova.yaml` for a password | Only `SECRET_ID=nova/app/db`: a name, not a value. **No resources found** in `nova`. No password in any file | R7 |
| AT-6 | 🔧 Step 35's identity command, then `kubectl exec -n nova deploy/nova-app -- python -c 'import boto3; boto3.client("secretsmanager").get_secret_value(SecretId="<RDS_SECRET_ARN>")'` | `assumed-role/nova-pod-app/…`, then **AccessDeniedException**: the app can't read the master secret | R7 |
| AT-7 | 🔧 The upload commands below the table | The PUT returns **200**; the GET link returns your file; the plain object URL returns **403**; 5 minutes later, the GET link returns **Request has expired**. In S3, the object shows **SSE-KMS** with `nova-data` and **Bucket Key: Enabled** | R9 |
| AT-8 | `nova-assets-<SUFFIX>` → **Permissions**; IAM Access Analyzer → **Findings**. Then 🔧 rerun the `U=` and `PUT=…` lines from AT-7 for a fresh link and try it over plain HTTP: `curl -s -o /dev/null -w "%{http_code}\n" "${GET/https:/http:}"` | All four Block Public Access settings **On**, **Bucket owner enforced**, no finding for this bucket, and **403** over HTTP (`DenyInsecureTransport`) | R9 |
| AT-9 | 🔧 In `~/nova`: `docker build --build-arg BASE_IMAGE=$ECR/ecr-public/docker/library/python:3.12-slim --build-arg VERSION=1.0.1-evil -t $ECR/nova/app:1.0.1 . && docker push $ECR/nova/app:1.0.1`. Then ECR → `nova/app` → **Images** | The push is **rejected**, because the tag exists and the repository is immutable. (If it fails with a login error instead, rerun the login line from step 23, then try again.) Every image has a completed scan, and you can name each one's worst finding | R10 |
| AT-10 | 🔧 `kubectl set image deployment/nova-app app=$ECR/nova/app:1.0.1 -n nova`, then `kubectl rollout status deployment/nova-app -n nova` | The loop's lines change from `1.0.0` to `1.0.1` with **zero** `FAILED` lines | R10 |
| AT-11 | 🔧 Rerun step 36's commands | Every answer matches its comment: the developer can deploy and exec only in `nova`; the auditor sees every namespace but can't delete pods or read secrets | R11 |
| AT-12 | 🔧 `curl -s -X POST -H 'Content-Type: application/json' -d '{"item":"at-12"}' $SHOP/api/orders`, then `curl -s $SHOP/api/orders`, then the POST again with `{"item":""}`. Then the TLS check below the table | **201** with the new `id`; the order is in the list; the empty item gets **400** `item must be 1-100 characters`. Every `nova_app` session uses TLS (`t`, plus its version) | R7 |
| AT-13 | RDS → `nova-pg` → **Configuration** and **Maintenance & backups** | **Multi-AZ: Yes**, with the secondary in the other AZ; encrypted with `nova-data`; **Latest restorable time** within the last 5 minutes; 7-day backups; **Deletion protection: Enabled** | R2, R12 |
| AT-14 | Secrets Manager → `nova/app/db` and the `rds!db-…` secret → **Rotation** tab; your inbox | `nova/app/db` has rotated, with the next rotation in 30 days; the step-16 email arrived; the temporary password fails (step 18) while the app keeps working. `rds!db-…` rotates every **7 days** | R8 |
| AT-15 | 🔧 The load test below the table | The HPA scales `nova-app` out (up to 8), Auto Mode adds a node if pods are **Pending**, and both scale back in after the load stops (allow 5–15 minutes) | R3 |
| AT-16 | CloudTrail → **Event history** → `GetSecretValue` (step 48) | Every read of `nova/app/db`, with who (`nova-pod-app` or the rotation function), from where (a pod IP and the endpoint's ID) and when | R13 |
| AT-17 | `nova-ops`; **Alarms** → `nova-outage`; SNS → `lab2-alerts` → **Subscriptions** | Every widget shows data. The composite names its four children and notifies `lab2-alerts`, whose email subscription is **Confirmed**. The children have no actions | R13 |
| AT-18 | **Resource Groups & Tag Editor** → **Tag Editor** → your Region · **All supported resource types** · tag key `Project`, value **(not tagged)** → **Search resources** → filter the results on `nova`. Then Billing → **Cost allocation tags** | What's left is mostly what other services created for you: the ALB and its target group, Auto Mode's nodes, the rotation function, the cache repositories and the log groups. Tag what you can, and explain the rest. `Project` is **Active** as a cost allocation tag | R14 |

**AT-7 commands** (normal CloudShell tab):

```bash
source ~/nova-env.sh
echo "hello from AT-7" > photo.txt
U=$(curl -s "$SHOP/api/upload-url?name=photo.txt")
PUT=$(jq -r .put_url <<<"$U"); GET=$(jq -r .get_url <<<"$U"); KEY=$(jq -r .key <<<"$U")
curl -s -o /dev/null -w "%{http_code}\n" -T photo.txt "$PUT"                               # 200
curl -s "$GET"                                                                               # hello from AT-7
curl -s -o /dev/null -w "%{http_code}\n" "https://$BUCKET.s3.$REGION.amazonaws.com/$KEY"   # 403
```

Run `curl -s "$GET"` again 5 minutes later. No AWS credentials were involved on the customer's side: the links carry a signature made with the pod's role, and they work only for that one key, that one method and those 5 minutes.

**AT-12 TLS check** (in `nova-vpc-shell`, after pasting the `export` and `read -s` lines from step 12). The app opens a short connection for each request, so sample many times:

```bash
for i in $(seq 1 150); do
  psql -Atc "select a.usename, s.ssl, s.version from pg_stat_activity a join pg_stat_ssl s using (pid) where a.usename = 'nova_app'"
  sleep 0.1
done | sort | uniq -c
```

Every line reads `nova_app|t|TLSv1.3` (or another TLS version). Any line with `f` is a fail.

**AT-15 load test** (normal CloudShell tab):

```bash
kubectl create deployment nova-load -n nova --replicas=4 \
  --image=$ECR/ecr-public/docker/library/busybox:latest \
  -- sh -c 'while true; do wget -q -O- http://nova-app.nova.svc.cluster.local/healthz >/dev/null; done'
kubectl get hpa -n nova -w
```

When **REPLICAS** has grown, press Ctrl+C and run `kubectl get pods -n nova -o wide` and `kubectl get nodeclaims` to see where the new pods landed. Then `kubectl delete deployment nova-load -n nova`, and watch both scale back in. The load hits `/healthz`, so the database isn't hammered and no log lines are written.

---

### 🔥 Phase 9 — Game day (break it on purpose)

Run each scenario, **write down what you observe before you look at the hints**, then fix it. Ideally a study partner breaks things while you look away. Keep the request loop running, and watch `nova-ops` and your inbox.

| # | Scenario | How to inject (console) | What to observe / prove |
|---|---|---|---|
| GD-1 | **A pod dies, then a node** | 🔧 `kubectl delete pod <a-nova-app-pod> -n nova`. When 3 pods are Ready again, pick a node that runs one (`kubectl get pods -n nova -o wide`) and run `kubectl delete node <name> --wait=false` | The loop shows no `FAILED` lines, or very few. The pod is replaced within seconds. Auto Mode drains the node within the PDB's limit, launches a replacement if the pods need one and terminates the instance; no alarm fires. *Discuss: what would losing AZ a take with it?* |
| GD-2 | **The database primary fails** | RDS → `nova-pg` → **Actions** → **Reboot** → ✅ **Reboot with failover** → **Confirm** | The loop prints `FAILED` for about 1–2 minutes (time it), then recovers by itself, and the `db` IP moves to the other data subnet. The RDS emails arrive, but usually **nothing pages**: `/healthz` stays up, the 503s are **target** 5xx, `nova-app-errors` needs 3 bad minutes in a row, and the canary needs 2 failed runs. *Should it have paged?* |
| GD-3 | **A bad release** | See the steps below | The new pod crash-loops, the rollout stalls while the old pods keep serving, Kubernetes marks it **failed** after 2 minutes, and one command rolls it back. The loop shows **zero** `FAILED` lines |
| GD-4 | **Rotation under load** | Secrets Manager → `nova/app/db` → **Rotation** tab → **Rotate secret immediately** → **Rotate** | The rotation email arrives, and the app picks up the new password by itself: `db_auth_failed_refetching_secret` lines appear in `nova-errors`. The loop may show a few `FAILED` lines, from the moment the password changed but before `AWSCURRENT` moved. Count them (S8 removes them) |
| GD-5 | **The whole app is down** | 🔧 `kubectl scale deployment nova-app -n nova --replicas=0`. After 10 minutes, scale back to `--replicas=3` | `nova-alb-5xx` and `nova-healthy-low` fire, and `nova-outage` emails you **once**, within about 3 minutes. **Track A:** `dig shop.<DOMAIN>` switches to the S3 website, and `http://shop.<DOMAIN>/` in a private browser window shows the maintenance page, but `https://` fails (step 39). After scaling back: fail-back, then the **OK** email |
| GD-6 | **Mystery fault** | Your partner secretly applies **one** fault from the list below | Diagnose it using only the loop, the alarms, `nova-ops`, Logs Insights, `kubectl describe`, `logs` and `get events`, and the console. Fix it, then write the timeline |
| GD-7 | **Restore to a point in time** | See the steps below | Your measured **RPO** (which orders the copy lost) and **RTO** (how long until it answered), compared with R12 |

**GD-3 steps (a release that stalls instead of breaking the shop):**

1. 🔧 `kubectl set image deployment/nova-app app=$ECR/nova/app:1.0.2 -n nova`, then watch with `kubectl get pods -n nova -w`.
2. One new pod goes **Error**, then **CrashLoopBackOff**. Press Ctrl+C. `kubectl logs <that-pod> -n nova --previous` shows a traceback with `RuntimeError: bad release`. The three old pods keep serving `1.0.1`: with `maxUnavailable: 0`, no old pod goes until a new one is ready.
3. Run `kubectl rollout status deployment/nova-app -n nova`. Once 2 minutes have passed without progress, it fails with `exceeded its progress deadline`, and `kubectl describe deployment nova-app -n nova` shows **Progressing** *False* with the reason **ProgressDeadlineExceeded**. The Deployment still asks for `1.0.2`: Kubernetes reports the failure, but doesn't undo it.
4. Roll back with one command: `kubectl rollout undo deployment/nova-app -n nova`. The crashing pod disappears, and `kubectl rollout history deployment/nova-app -n nova` lists the revisions.
5. Check the loop: zero `FAILED` lines. In a pipeline, the failed `rollout status` would trigger step 4 automatically.

**GD-6 fault list** (the partner picks one; you diagnose). *Restart* means 🔧 `kubectl rollout restart deployment/nova-app -n nova`, so that fresh pods have to fetch credentials and the secret again:

| Fault | Injection |
|---|---|
| F1 | `nova-sg-db` → delete the inbound rule from `<CLUSTER_SG>` |
| F2 | `nova-sg-endpoints` → delete the inbound rule from `<CLUSTER_SG>`, then *restart* |
| F3 | EKS → `nova-eks` → **Access** → **Pod Identity** → delete the `nova-app` association, then *restart* |
| F4 | IAM → `nova-pod-app` → `nova-app-access` → change one character of the secret ARN in `ReadOneSecret`, then *restart* |
| F5 | 🔧 `kubectl annotate ingress nova-app -n nova --overwrite alb.ingress.kubernetes.io/healthcheck-path=/healthzz` |
| F6 | 🔧 `kubectl patch service nova-app -n nova -p '{"spec":{"selector":{"app":"nova-ap"}}}'` |
| F7 | Secrets Manager → `nova/app/db` → **Retrieve secret value** → **Edit** → `dbname` = `novadbx` → **Save**, then *restart* |
| F8 | KMS → `nova-secrets` → **Key actions** → **Disable**, then *restart*. **Enable it again as soon as you've diagnosed it**, and never try this with `nova-data`: the database would lose access to its own storage |

**GD-7 steps (a tested restore):**

1. In `nova-vpc-shell`, as `postgres`, write a first marker: `psql -c "insert into orders (item) values ('gd7-early') returning id, created_at;"`. Wait **6 minutes**, write a second marker `gd7-late` the same way, and go straight to step 2.
2. RDS → `nova-pg` → **Actions** → **Restore to point in time** → **Latest restorable time** (note it, and note the clock time as T0):
   - **DB instance identifier** `nova-pg-restore` · **Availability:** *Single DB instance* (*Single-AZ DB instance deployment* in newer consoles) · **Instance class** `db.t4g.micro`.
   - VPC `nova-vpc` · subnet group `nova-db-subnets` · **Public access: No** · security group `nova-sg-db` only.
   - Parameter group `nova-pg-params` · deletion protection off.
   - **Restore to point in time**.
3. When `nova-pg-restore` is **Available**, note the clock time as T1. In the VPC shell: `PGHOST=<RESTORE_ENDPOINT> psql -c "select id, item, created_at from orders order by id desc limit 5;"`. The `postgres` password is the one `nova-pg` had at that time, the value of its `rds!db-…` secret. If you let the console manage the copy's credentials, use the copy's own new `rds!db-…` secret instead.
4. **RPO:** `gd7-early` is there; `gd7-late` probably isn't, because it was newer than the latest restorable time. That gap is your real data loss. **RTO:** T1 − T0, plus the time to point the app at the copy (`host` in `nova/app/db`) and check it.
5. Delete `nova-pg-restore`: **Actions** → **Delete** → untick **Create final snapshot** → acknowledge → **Delete**.

---

### 🔍 Phase 10 — Security audit & cost review (60 min)

1. **IAM Access Analyzer** → **Findings:** archive the finding for `shop.<DOMAIN>` with a written reason (a public maintenance page with nothing secret in it), and investigate anything else. The goal is zero unexplained active findings.
2. **Images:** `kubectl get pods -n nova -o jsonpath='{..image}'` lists what runs. For each image, read its Critical and High findings in ECR and note what would fix them: usually a newer base image, rebuilt under a new tag.
3. **Optional:** turn on the **Security Hub** and **Amazon Inspector** free trials, read what they report about the account, ECR and EKS, and turn them off before the trials end.
4. **Optional:** restrict the endpoint policy of `nova-vpce-secretsmanager` to your own account's secrets with `aws:ResourceAccount`. Keep `secretsmanager:GetRandomPassword` in a separate statement: it has no resource, and the rotation function needs it. Rotate once afterwards to prove nothing broke.
5. **Tags and cost:** finish AT-18, then open Cost Explorer → group by the tag `Project` (data appears about 24 hours after you activate the tag).
6. **The monthly estimate:** build a **[Pricing Calculator](https://calculator.aws/)** estimate for 24×7:
   - EKS: $73
   - the NAT gateway: ≈ $33, plus data
   - the Auto Mode nodes: ≈ $125 for two, with the management fee
   - the ALB: ≈ $22
   - RDS Multi-AZ: ≈ $28
   - the endpoint: ≈ $15
   - the canary: ≈ $10.50
   - 3 public IPv4 addresses: ≈ $11
   - plus CloudWatch, KMS, Secrets Manager and ECR

   Expect roughly **$300–400 a month**. Compare that with your Phase 0 guess.
7. **NAT or endpoints?** Price six interface endpoints (`ecr.api`, `ecr.dkr`, `sts`, `eks-auth`, `logs` and `monitoring`) in 2 AZs: ≈ $88 a month, plus $0.01/GB. Compare that with one NAT gateway (≈ $33, plus $0.045/GB) and with one per AZ (≈ $66).
   > 💡 At this scale, one NAT gateway is the cheapest option. Endpoints win on **security** (no internet path at all) and at high data volumes, and a NAT gateway per AZ wins on **availability**. Saying that honestly, with the numbers, is a strong interview answer.

### 📦 Deliverables

1. **Architecture diagram** (Phase 0, updated to match what you actually built), with the order and upload paths.
2. **One-page design doc**: requirements → decisions → trade-offs (one NAT gateway or two? one shared cluster security group? single-user rotation? how deep should the health check be? the maintenance page's HTTPS gap?).
3. **SG matrix, IAM matrix and failure-mode list** (Phase 0, corrected).
4. **Acceptance test table** with evidence (AT-1…AT-18).
5. **Game-day postmortem** for GD-3 or GD-6: timeline, impact, detection, root cause, fix, prevention. Add your measured RTO from GD-2 and RPO and RTO from GD-7.
6. **Monthly cost estimate** (Pricing Calculator link) plus the NAT vs endpoints comparison.
7. **STAR interview story** (Situation, Task, Action, Result) in 6–8 sentences.

### 🏅 Self-assessment rubric (100 points)

| Area | Points | Full marks when… |
|---|---|---|
| Design (Phase 0) | 10 | Diagram, IP plan, both matrices and the failure-mode list done **before** building |
| Network & security | 15 | Only the ALB and the NAT gateway are public (AT-3); the database is unreachable from outside (AT-4); security groups reference security groups; the data subnets have no route out |
| Data & DR | 15 | Failover timed (GD-2); restore tested with measured RPO and RTO (GD-7); everything encrypted with your keys (AT-13); private bucket with short-lived links (AT-7, AT-8) |
| Secrets & identity | 15 | No secret anywhere (AT-5); a least-privilege pod role (AT-6); a rotation the app survives (AT-14, GD-4); people scoped correctly (AT-11) |
| Containers & delivery | 15 | Immutable, scanned images (AT-9); zero-downtime rollout (AT-10); a bad release stalled and rolled back (GD-3); autoscaling at both levels (AT-15) |
| Observability | 15 | One alarm that pages only for customer impact (GD-5), a useful dashboard (AT-17), structured logs, the audit trail (AT-16), the fault diagnosed (GD-6) |
| Governance & cost | 10 | Tags (AT-18), Access Analyzer clean or justified, the cost estimate and the NAT comparison |
| Communication | 5 | Postmortem and STAR story are clear and concise |

**85+**: interview-ready for mid-level DevOps/platform roles · **70–84**: redo the weakest area · **< 70**: revisit the matching task (1–7).

### ✅ Success criteria

- [ ] All **18 acceptance tests pass**, with evidence.
- [ ] All **7 game-day scenarios** run; at least one postmortem written.
- [ ] Nothing has a public IP except the ALB and the NAT gateway, and nothing is public except the maintenance page.
- [ ] No password exists in code, images, manifests or environment variables.
- [ ] You can explain every arrow in the diagram, and every Allow and Deny in every policy, **without notes**.
- [ ] Everything torn down (below), and the next day's bill shows no stray charges.

<details><summary>💡 Hints (open only when stuck)</summary>

**CloudShell and kubectl**
- *"kubectl says `Forbidden`"* → run `kubectl config current-context`. You're probably still in `nova-dev` or `nova-audit` from step 36: `kubectl config use-context nova-admin`. For `Unauthorized`, see Task 7's hint. In every new CloudShell session, run `source ~/nova-env.sh` first.
- *"The request loop stopped, or CloudShell says the session ended"* → CloudShell ends a session after 20–30 minutes without keyboard or pointer input, and a running loop doesn't count as input. Reconnect, run `source ~/nova-env.sh` and start the loop again. The VPC shell keeps no files at all, so paste step 12's `export` and `read -s` lines again too.
- *"`docker: command not found`"* → see Task 7's hint *"CloudShell has no Docker"*, and run every 🔧 step of this task from that same Region's tab: `~/nova` and `~/nova-env.sh` live in its `$HOME`.

**Pods and images**
- *"The pods stay `Pending`"* → `kubectl describe pod <pod> -n nova`, then `kubectl get nodeclaims` and `kubectl describe nodeclaim <name>`. New nodes need a way out: `nova-nat-a` must be **Available** in `nova-subnet-public1-<az>`, and **both** `nova-rtb-private1-<az>` and `nova-rtb-private2-<az>` need `0.0.0.0/0` → `nova-nat-a` (step 21). The `DoNotSchedule` topology spread can also hold a pod back until Auto Mode has a node in the other AZ; give it a few minutes.
- *"`InvalidImageName`, and the image is `/nova/app:1.0.0`"* → `$ECR` was empty when you wrote `nova.yaml`. Run `source ~/nova-env.sh`, write the file again and check it with step 33's `grep` before you apply it.
- *"`ErrImagePull` with `not found`"* → that tag was never pushed (step 25), or the lifecycle policy expired it (step 27). ECR → `nova/app` → **Images** shows what exists.
- *"`CreateContainerConfigError`: `container has runAsNonRoot and image has non-numeric user`"* (or *`… image will run as root`*) → Kubernetes can only prove that a user isn't root from a number. Use `USER 10001` in the Dockerfile and push under a **new** tag, because the repository is immutable.
- *"`Read-only file system`, or `No usable temporary directory found`"* → gunicorn needs `--worker-tmp-dir /dev/shm` (step 24). Anything else that must write needs an `emptyDir` volume mounted where it writes.

**The shop answers `database unavailable` (503)** → read the `error` field: Logs Insights → **Saved queries** → `nova-errors`, or 🔧 `kubectl logs deploy/nova-app -n nova | grep db_error`.
- *"`could not read root certificate file "/app/global-bundle.pem"`"* → the `chmod 644` line is missing: `ADD` from a URL creates a file that only root can read.
- *"`root certificate file … does not exist`"* → the `ADD` line is missing, or the download failed.
- *"`server certificate for … does not match host name …`"* → `host` in `nova/app/db` must be the endpoint's **name**, not an IP address or a CNAME of your own. That's `verify-full` doing its job.
- *"`timeout expired`"* → `nova-sg-db` doesn't allow 5432 from `<CLUSTER_SG>` (step 28).
- *"`password authentication failed`, right after a `db_auth_failed_refetching_secret` line"* → the database and `AWSCURRENT` disagree: a rotation stopped half-way, or someone changed `nova_app`'s password by hand. See *"A rotation fails"* below.

**Credentials and permissions**
- *"`Unable to locate credentials`"* → the Pod Identity association must name exactly the namespace `nova` and the service account `nova-app` (step 30), and only pods created after it get credentials: 🔧 `kubectl rollout restart deployment/nova-app -n nova`. Then `kubectl exec -n nova deploy/nova-app -- env | grep AWS_CONTAINER` prints two variables.
- *"`AccessDeniedException` on `secretsmanager:GetSecretValue`"* → compare the ARN in `ReadOneSecret` with the secret's real one: the Region, the account ID and the `-??????` ending. For *"Access to KMS is not allowed"*, check `<SECRETS_KEY_ID>` and the Region in `kms:ViaService`. A policy fix works within seconds, without a restart: a pod whose fetch failed tries again on every request.
- *"`Connect timeout on endpoint URL: "https://secretsmanager…"`"* → `nova-sg-endpoints` doesn't allow 443 from `<CLUSTER_SG>` (step 28). The NAT gateway can't help: with private DNS, the whole VPC resolves that name to the endpoint.

**The front door and monitoring**
- *"The Ingress never gets an ADDRESS"* → `kubectl describe ingress nova-app -n nova` and read **Events**. The usual causes are a missing `kubernetes.io/role/elb` tag on the public subnets (step 3), or a certificate ARN with a typo or from another Region (`kubectl get ingressclassparams nova-alb -o yaml`). Fix it, then run `kubectl apply -f nova.yaml` again.
- *"The ALB returns 502, 503 or 504"* → see Task 7's hint. Here the pods listen on **8080** and the health check is `/healthz`. `kubectl get endpoints nova-app -n nova` must list three pod IPs on port 8080.
- *"The canary fails, but the shop works"* → open the failed run: its screenshots and logs show what the browser saw. **Track B:** the URL must be `http://<ALB_DNS>/`, and the `ssl-redirect` line must be gone from `nova.yaml` (step 33). **Track A:** the URL is `https://shop.<DOMAIN>/`.
- *"`AppErrors` stays at 0 although the logs show errors"* → a metric filter counts only events that arrive after it exists, so older errors never count. If your events have no `log_processed` (step 41's fallback), the JSON pattern can never match: edit the filter to the text pattern `?db_error ?unhandled_error`.

**DNS failover (Track A)**
- *"GD-5 doesn't fail over"* → the primary needs `nova-hc-shop` **and** **Evaluate target health** *Yes*; the secondary needs neither (step 39). Then be patient: the health check needs about 3 × 30 seconds to turn unhealthy, and resolvers keep the old answer for the alias's 60-second TTL.
- *"After the failover, `nova-alb-5xx` stays in ALARM"* → that's expected. Route 53's health checkers keep calling the ALB (with 30-second checks, about one request every 2 seconds on average), and each call gets a 503 until the pods are back.

**Tests and game days**
- *"AT-9's push succeeded"* → the repository is mutable, and `1.0.1` now points at the `1.0.1-evil` build. Make it **Immutable** (ECR → select `nova/app` → **Edit**), rebuild the real code with step 25's `docker build` line as `1.0.3`, `set image` to it, and compare the running digests (🔧 `kubectl get pods -n nova -o jsonpath='{..imageID}'`) with ECR's.
- *"The HPA shows `<unknown>/60%`"* → see Task 7's hint: Metrics Server must be **Active**, `kubectl top pods -n nova` must work, and a new HPA needs 1–2 minutes.
- *"AT-12's TLS check prints nothing"* → each app connection lasts only milliseconds, so the samples missed them. Keep the request loop running and sample longer: `seq 1 600`.
- *"GD-1: `kubectl delete node` returned at once, but the node is still there"* → `--wait=false` returns immediately on purpose. Watch with `kubectl get nodes,nodeclaims -w`: Auto Mode should cordon the node, evict its pods through the eviction API (so the PDB applies) and then terminate the instance, which can take a few minutes.
- *"GD-2 paged me"* → `nova-app-errors` counts per clock minute. A failover shorter than 2 minutes can still touch 3 clock minutes, and with 5 or more errors in each, it fills the 3-out-of-3 window. Whether it should page is 🧠 Q5.
- *"GD-7: `password authentication failed` on `nova-pg-restore`"* → the copy keeps the master password that `nova-pg` had at the restore time, so use the `rds!db-…` secret of `nova-pg`, or the copy's own new secret if the console made one. Otherwise reset it: `nova-pg-restore` → **Modify** → under **Credentials management**, choose *Self managed* if needed and set a new master password → **Continue** → **Apply immediately** → **Modify DB instance**.
- *"A rotation fails"* (`nova-rotation-errors` emails you) → open the newest log stream of `SecretsManagernova-rotate-app-db` and read the duration (Task 5 step 21):
  - A timeout with **no** `createSecret` line → the function can't reach Secrets Manager: `nova-sg-endpoints` must allow 443 from `nova-sg-db` (step 4), and the endpoint must be in the data subnets with private DNS on (step 5).
  - `createSecret` succeeds, then a **slow** timeout or `Unable to log into database…` → it can't reach the database: the self-referencing 5432 rule on `nova-sg-db` is missing (step 4).
  - A **fast** `Unable to log into database…` → wrong passwords: someone changed `nova_app`'s password by hand. Put the working one into the secret, as in Task 5 Part I.
  - Then clear and retry: `clear_pending` (Task 5 step 19, with the secret ID `nova/app/db`) → **Rotate secret immediately**.

**GD-6 symptom → fault map** (open only after you've diagnosed it!):

| Fault | Typical symptom | Fastest proof |
|---|---|---|
| F1 | 503s after about 3 s, with `db_error` *timeout expired*. `/healthz` and the targets stay healthy, so nothing fails over. `nova-app-errors` makes the composite page within about 4 minutes; the canary fails later | `psql` from the VPC shell still works, but `nova-sg-db` has no rule for `<CLUSTER_SG>` |
| F2 | 503s after about 6 s (two 3-second connect timeouts), with `Connect timeout on endpoint URL: "https://secretsmanager…"` | `nova-sg-endpoints` has no rule for `<CLUSTER_SG>` |
| F3 | 503s with `Unable to locate credentials` | `kubectl exec -n nova deploy/nova-app -- env \| grep AWS_CONTAINER` prints nothing; **Pod Identity** has no association for `nova-app` |
| F4 | Fast 503s with `AccessDeniedException` naming `nova-pod-app`, `secretsmanager:GetSecretValue` and `nova/app/db` | The ARN in `ReadOneSecret` doesn't match the secret's real ARN |
| F5 | The targets turn **unhealthy** (*Health checks failed with these codes: [404]*), yet the shop keeps working: an ALB whose targets are all unhealthy fails open. `nova-hc-shop` stays healthy and `nova-healthy-low` fires (see below) | The target group's health check path is `/healthzz` |
| F6 | Fast 503s from the ALB itself, and the target group has **no targets**. `nova-alb-5xx` and `nova-healthy-low` make the composite page within about 3 minutes, and Track A fails over | `kubectl get endpoints nova-app -n nova` shows `<none>`: the Service selects `app=nova-ap` |
| F7 | Fast 503s with `database "novadbx" does not exist`, and a `nova-secret-rotated` email arrived although nobody rotated | **Retrieve secret value** shows `dbname` = `novadbx` |
| F8 | Fast 503s with an error about decryption or the KMS key (the exact wording varies) | KMS → `nova-secrets` is **Disabled**; CloudTrail shows `Decrypt` calls that failed with `DisabledException` |

**F5 in more detail:** on Track A, **Evaluate target health** sees no healthy targets, so DNS fails over to the maintenance page although every pod is fine. The HTTPS loop prints `FAILED`, the canary fails after about 10 minutes, and the composite pages. On Track B, only `nova-healthy-low` fires and nothing pages: a silent degradation. Both belong in your postmortem.

**After the fix:** F3 and F7 also need a *restart*. Pod Identity injects its variables only when a pod is created, and the app fetches the secret again only after a **password** failure, so pods that cached `novadbx` keep using it. The other faults heal by themselves within a minute or two.

</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **Why is `/healthz` shallow on purpose, and what catches database problems instead?** The probes, the ALB and `nova-hc-shop` all use it. If it checked the database, one database blip would fail every pod at once: Kubernetes would restart healthy pods and take them all out of the Service, and Route 53 would fail over to a maintenance page that can't fix a database. Deep checks belong where they can't make things worse: the canary and `nova-app-errors`, which alert a human.
2. **Where does this design fail open, and why does the secondary record have no health check?** Route 53 answers with the primary when every record in a failover pair is unhealthy, and an ALB sends traffic to all its targets when every one of them is unhealthy. Both bet that a broken check is likelier than a broken everything. A check on the secondary could leave you with nothing to fail over to. F5 shows the price: the shop worked while its health checks were wrong, and on Track B only `nova-healthy-low` noticed.
3. **After a failover, HTTPS customers get a connection error instead of the maintenance page. Why, and what's the real fix?** An S3 website endpoint speaks only HTTP, and browsers remember the ALB's 301 to HTTPS. Put **CloudFront** in front (S4), with an ACM certificate in **us-east-1** and an **origin group**: the ALB as the primary origin, and a private S3 bucket with OAC as the secondary. CloudFront then fails over on 5xx responses to GET, HEAD and OPTIONS requests, and HTTPS never breaks. Custom error pages served from S3 are a simpler alternative.
4. **Why does each child alarm treat missing data differently?** Silence means something different for each metric. A canary that stops reporting, or a target group with no targets left, is the failure itself, so `nova-canary-failed` and `nova-healthy-low` treat missing data as bad. The ALB publishes 5xx counts only in minutes that have some, and `AppErrors` publishes 0 whenever logs flow, so for `nova-alb-5xx` and `nova-app-errors` missing data is good news. If the logs stop, the canary still notices.
5. **Read `nova-outage` aloud. Why did GD-2 usually not page, and should it have?** It pages when a customer-like check keeps failing, the app keeps logging errors, or the ALB returns errors **because** no pod is healthy. In GD-2, the 503s came from the targets, the pods stayed healthy, the errors usually filled fewer than 3 full minutes, and the canary needs 2 failed runs. A failover that heals itself within R2's 2 minutes arguably needs no human. If the business says every failed order matters, page on a shorter window and accept more noise. Either way it's a business decision, so write it down.
6. **Any pod in the cluster can reach the database and the endpoint. Why, and what limits the damage?** Auto Mode nodes, and so their pods, use the shared cluster security group, which you allowed into `nova-sg-db` and `nova-sg-endpoints`. The network can't tell the shop from any other workload. IAM still decides what a pod can read (only `nova-pod-app` can read `nova/app/db`), and the database still needs a password. To restrict the network too, use Kubernetes NetworkPolicies or a custom NodeClass security group (S11).
7. **Why did GD-4 cost a few failed requests, and how does S8 remove them?** Single-user rotation changes the one password in `setSecret`, but moves `AWSCURRENT` only in `finishSecret`, after `testSecret`. In between, the database has the new password while every fetch returns the old one, so new logins fail even after a refetch. Alternating users changes the password of the user that **isn't** current, and moves `AWSCURRENT` only once it works, so the current credentials never stop working.
8. **What are your real RPO and RTO, and what doesn't Multi-AZ protect you from?** RDS uploads transaction logs about every 5 minutes, so a point-in-time restore can lose up to about 5 minutes of orders, right at R12's limit; `gd7-late` showed it. The RTO is the restore (10–20 minutes or more) plus repointing the app and checking it. Multi-AZ replicates every change synchronously, including a bad `DELETE`: it gives availability, not recovery from mistakes.
9. **What can someone do with a presigned upload link?** Only what the signing role, `nova-pod-app`, may do, and only for one key, one method and 300 seconds. It stops working sooner if the role loses that permission or the temporary credentials that signed it expire. The bucket itself stays private, HTTPS-only and encrypted with `nova-data`, and the plain object URL returns 403.
10. **`nova-developer` has no Secrets Manager permission at all. Can they still read `nova/app/db`?** Yes, indirectly. `AmazonEKSEditPolicy` lets them exec into the app's pods, or create a pod that uses the `nova-app` service account, and that code receives `nova-pod-app`'s credentials. Whoever can run code as a service account effectively holds its IAM role. Close the gap with a narrower RBAC Role (no `exec`, deploys only through a pipeline), a separate production namespace or cluster, and admission policies that limit which service accounts developers' pods may use.
11. **AZ a fails. What keeps working, and what breaks?** The ALB, the pods in AZ b and the database (after its Multi-AZ failover, if the primary was in AZ a) keep serving. But AZ b's only way out is `nova-nat-a`, so its nodes can't pull new images or reach EKS Auth to renew Pod Identity credentials, and logs and metrics stop. Existing pods keep running, but new pods and nodes may not come up. The fix is one NAT gateway per AZ (≈ $33 a month each) or interface endpoints (S7).
12. **The ALB was rebuilt, for example after a pause. What had to change, and how do teams avoid that?** A new ALB gets a new DNS name and ARN, so the `shop` record, `nova-hc-shop`, `nova-alb-5xx`, `nova-healthy-low`, the dashboard's ALB widgets and `~/nova-env.sh` all pointed at the old one. The alarms break quietly: `nova-healthy-low` sits in ALARM on missing data (a clue, but it never pages alone), and `nova-alb-5xx` sees no data, which it treats as good, so the composite's ALB branch can never fire. Infrastructure as code passes references instead of copied values, and ExternalDNS can keep the record in step with the Ingress.
</details>

### 🧹 Teardown (in this order, to avoid dependency errors)

1. **Alarms and alerts first**, so the teardown doesn't page you. Delete the composite `nova-outage` **first**, then `nova-canary-failed`, `nova-alb-5xx`, `nova-healthy-low`, `nova-app-errors`, `nova-db-storage`, `nova-db-cpu-anomaly` and `nova-rotation-errors`. Then the dashboard `nova-ops`, the EventBridge rule `nova-secret-rotated` and the RDS event subscription `nova-db-events`.
2. **DNS:**
   - **Track A:** delete both `shop` records (`primary` and `secondary`), then the health check `nova-hc-shop`.
   - **Track B:** delete the `shop` record in `lab2.internal`, then **Edit hosted zone** → remove `nova-vpc` → **Save changes**. If `nova-vpc` is the zone's only VPC, Route 53 won't remove it; delete the zone instead, once only its NS and SOA records are left.
3. **Stretch goals and extras**, if you built them: CloudFront (**Disable**, wait, then **Delete**) and the WAF web ACL (S4); the RDS Proxy (S2); the AWS Backup recovery points and plan in both Regions, or the replicated automated backups in `<DR_REGION>` (S1); extra NAT gateways with their Elastic IPs, or extra endpoints (S7); Enhanced scanning back to **Basic**, and the findings rule (S5); the replication rule and the `<DR_REGION>` repository (S10); the admin secret (S8); any extra role or security group. Turn off Security Hub and Inspector if you started their trials in Phase 10.
4. **The canary:** `nova-shop` → **Actions** → **Stop**, then **Delete**, and tick the option to delete its IAM role and policy. Then delete its log group `/aws/lambda/cwsyn-nova-shop-…`, and empty and delete the bucket `cw-syn-results-<ACCOUNT_ID>-<REGION>`.
5. **The app and its ALB:** 🔧 `source ~/nova-env.sh` and `kubectl config use-context nova-admin`. Delete the Ingress first: `kubectl delete ingress nova-app -n nova` returns only after the controller has deleted the ALB and its target group. Then `kubectl delete -f ~/nova/nova.yaml --ignore-not-found` removes everything else. Check EC2: `nova-alb` and the target group `k8s-nova-novaapp-…` have gone. If the first command hangs for more than 5 minutes, press Ctrl+C and delete them by hand. **Track B:** then delete the imported `shop.lab2.internal` certificate in ACM.
6. **The cluster:** first open **Access** → **Pod Identity** and note the IAM role of the `cloudwatch-agent` association (item 13 deletes it). Remove the `<CLUSTER_SG>` rules from `nova-sg-db` and `nova-sg-endpoints`; otherwise EKS can't delete the cluster security group. Then `nova-eks` → **Delete** → type the name → **Delete**. Its add-ons, access entries and Pod Identity associations go with it, and Auto Mode terminates the nodes. This takes about 10 minutes.
7. **The NAT gateway:** `nova-nat-a` → **Actions** → **Delete NAT gateway**. When it shows **Deleted**, release its Elastic IP. The `0.0.0.0/0` routes, now **Blackhole**, go with the VPC.
8. **Secrets and the endpoint:**
   - `nova/app/db` → **Actions** → **Delete secret** → **7** days, or at once with 🔧 `aws secretsmanager delete-secret --secret-id nova/app/db --force-delete-without-recovery`.
   - The rotation stack: Lambda → `SecretsManagernova-rotate-app-db` → **Configuration** → **Tags** → copy the value of `aws:cloudformation:stack-name` → CloudFormation → delete that stack. It removes the function and its role. The function's network interfaces can take 20–40 minutes to disappear.
   - The endpoint `nova-vpce-secretsmanager`.
9. **The database:**
   - `nova-pg-restore`, if it's still there.
   - `nova-pg`: **Modify** → untick **Enable deletion protection** → **Continue** → **Apply immediately** → **Modify DB instance**. Then **Actions** → **Delete** → untick **Create final snapshot** and **Retain automated backups** → acknowledge → **Delete**. Its `rds!db-…` master secret is deleted with it.
   - When it's gone: the snapshot `nova-pg-baseline`, the DB subnet group `nova-db-subnets` and the parameter group `nova-pg-params`.
10. **The VPC shell:** CloudShell → `nova-vpc-shell` → **Actions** → **Delete**. Its network interface would otherwise block the VPC.
11. **ECR:** the repositories `nova/app`, `ecr-public/docker/library/python` and `ecr-public/docker/library/busybox` (their images go with them), the pull-through cache rule `ecr-public` and the scan-on-push filter `nova/*`.
12. **S3:** **Empty**, then **Delete**, `nova-assets-<SUFFIX>` (it's versioned, so emptying removes every version) and, on Track A, `shop.<DOMAIN>`.
13. **IAM roles:** `nova-developer`, `nova-auditor`, `nova-pod-app`, the CloudWatch add-on's role from item 6, and the canary's role if item 4 left it.
14. **The VPC:** `nova-vpc` → **Actions** → **Delete VPC** → type *delete* → **Delete**. It removes the subnets, route tables, internet gateway, S3 gateway endpoint, network ACLs and security groups. If a network interface blocks it, read its description: the rotation function's interfaces need time (item 8), and a leftover `k8s-…` or `eks-cluster-sg-nova-eks-…` security group can be deleted by hand, as in Task 7.
15. **KMS:** `nova-data` and `nova-secrets` → **Key actions** → **Schedule key deletion** → **7** days. Do this only once everything they encrypt is gone.
16. **Logs and local files:**
    - The log groups: the four `/aws/containerinsights/nova-eks/…` groups (the metric filter `nova-error-lines` goes with them), `/aws/rds/instance/nova-pg/postgresql` and `/aws/lambda/SecretsManagernova-rotate-app-db`. Optionally, the saved query `nova-errors`.
    - In CloudShell: `rm -rf ~/nova ~/nova-bad ~/nova-env.sh` (plus `photo.txt` and, on Track B, `nova.crt`), then `kubectl config delete-context` for `nova-admin`, `nova-dev` and `nova-audit`.
    - The metric `AppErrors` in `Nova/app` can't be deleted. It costs nothing once no new data arrives, and drops out of the console after two weeks.

**Keep for the [Master Cleanup Checklist](#master-cleanup):** `lab2-alerts` and its subscription, the roles `AmazonEKSAutoClusterRole` and `AmazonEKSAutoNodeRole`, your hosted zone and ACM certificate (Track A) or `lab2.internal` (Track B), and Task 7's leftovers `lab2-vpc`, `lab2-data-<SUFFIX>` and `alias/lab2-s3`. Together they cost pennies a day.

### 🎤 Interview takeaway

> "I built a containerized order service on **EKS Auto Mode** across two AZs, in a three-tier VPC where only the ALB and the NAT gateway are public and the database subnets have no route out. The app has its own IAM role through **Pod Identity**, reads a rotating database password from Secrets Manager through a VPC endpoint, connects with `verify-full` TLS, and survives rotation by refetching the secret when a login fails. Only immutable, scanned images run, and a bad release **stalls behind readiness probes and a progress deadline** until one command rolls it back. One composite alarm pages only when customers are hurting, a canary tests the real path, Route 53 fails over to a maintenance page, and CloudTrail shows every secret read. I proved it with 18 acceptance tests and 7 game days, including a database failover, a mystery fault diagnosed from logs and alarms, and a point-in-time restore with a measured RPO and RTO."

---

<a id="master-cleanup"></a>
## 🧹 Master Cleanup Checklist (all tasks)

Use this when you've finished Part 2, or before a long break. Each task's 🧹 block already removed most things, so this is the final sweep: it deletes what the tasks kept for later, and catches anything a skipped step or a stretch goal left behind. Work **top to bottom**; it follows dependency order. Check **three Regions**: `<REGION>`, `<DR_REGION>` and us-east-1.

**Start here**
- [ ] The [Task 8](#task-8) teardown is done (all 16 items). The cluster, the NAT gateway and the Multi-AZ database bill by the hour.

**Alarms and events** (first, so the cleanup doesn't email you)
- [ ] Composite alarms first: `lab2-web-outage` and `nova-outage`. Then every other `lab2-*` and `nova-*` alarm, in `<REGION>` **and** us-east-1, where Task 2's health-check alarms live.
- [ ] Canaries `lab2-www` and `nova-shop`: **Stop**, then **Delete** with their roles. Then their `/aws/lambda/cwsyn-…` log groups, and the bucket `cw-syn-results-<ACCOUNT_ID>-<REGION>` (empty it first).
- [ ] EventBridge rules `lab2-secret-rotated`, `lab2-ec2-state`, `nova-secret-rotated` and S5's findings rule. RDS event subscriptions `lab2-db-events` and `nova-db-events`.

**Compute & load balancing** (the 💲 items cost money while idle)
- [ ] 💲 Load balancers `lab2-alb`, `lab2-nlb`, `nova-alb` and any `k8s-…` ALB. Then the target groups `lab2-tg-web`, `lab2-tg-api`, `lab2-tg-blue`, `lab2-tg-green`, `lab2-tg-nlb` and any `k8s-…` group.
- [ ] 💲 EC2 instances `lab2-web-a` and `lab2-web-b` (check **all states**), the launch template `lab2-web-lt`, and any **EBS volume** in state *Available*.
- [ ] 💲 EKS clusters `lab2-eks` and `nova-eks`. Afterwards, EC2 → **Instances** shows none of their nodes still running.

**Containers**
- [ ] ECR repositories `lab2/web`, `nova/app`, `ecr-public/docker/library/busybox` and `ecr-public/docker/library/python`, plus any copies in `<DR_REGION>` (Task 7 step 11, S10).
- [ ] **Private registry** → **Settings:** the pull-through cache rule `ecr-public`, the scan filters `lab2/*` and `nova/*`, any replication rule, and **Enhanced** scanning back to **Basic** (S5).

**Databases**
- [ ] 💲 RDS instances `lab2-pg-replica`, `lab2-pg-pitr`, `lab2-pg`, `nova-pg-restore` and `nova-pg`. Turn off deletion protection first, then delete with no final snapshot and no retained automated backups. Their `rds!db-…` secrets go with them.
- [ ] Snapshots `lab2-pg-manual-1` and `nova-pg-baseline`, and anything under **Automated backups** → **Retained**, in `<REGION>` and (after S1) `<DR_REGION>`.
- [ ] 💲 The RDS Proxy (S2), and AWS Backup's recovery points and then its plan (S1), if you built them.
- [ ] DB subnet groups `lab2-db-subnets` and `nova-db-subnets`, and parameter groups `lab2-pg-params` and `nova-pg-params`.

**Secrets**
- [ ] Secrets `lab2/app/db`, `lab2/eks/demo`, `nova/app/db` and S8's admin secret: **7** days, or at once with 🔧 `aws secretsmanager delete-secret --secret-id <name> --force-delete-without-recovery`. If one refuses, delete its `<DR_REGION>` replica first (Task 5 step 31).
- [ ] The rotation functions `SecretsManagerlab2-rotate-app-db` and `SecretsManagernova-rotate-app-db`: delete the CloudFormation stack named in each function's `aws:cloudformation:stack-name` tag.

**Storage**
- [ ] **Empty**, then **Delete**: `lab2-data-<SUFFIX>`, `lab2-site-<SUFFIX>`, `lab2-site-dr-<SUFFIX>` (in `<DR_REGION>`), `lab2-lock-<SUFFIX>`, `lab2-alb-logs-<SUFFIX>`, `nova-assets-<SUFFIX>`, `status.<DOMAIN>` and `shop.<DOMAIN>`. If `lab2-lock-<SUFFIX>` won't empty, its 1-day *Governance* retention hasn't passed yet: try again tomorrow.
- [ ] The replication role `s3crr_role_for_lab2-site-…` (the rule `lab2-site-to-dr` goes with its bucket).

**DNS & certificates** (before the VPCs)
- [ ] Health checks `lab2-hc-web-a`, `lab2-hc-web-b` and `nova-hc-shop`.
- [ ] The records you created: `web-a`, `web-b`, `old-site`, `_lab2-owner`, `app`, `status`, `mv`, `geo`, `lat`, `www` and `shop`.
- [ ] Resolver **query logging** configurations, and the log group `/lab2/dns`.
- [ ] **Track B:** the private zone `lab2.internal` (delete its records first, leaving NS and SOA), and the imported certificates for `www.lab2.internal` and `shop.lab2.internal`.
- [ ] **Track A, only when you're completely done with the domain:** the ACM certificate and its validation CNAME, then the hosted zone ($0.50/month). Deleting a zone can't be undone: a new zone gets new name servers, so you'd have to update the registrar (or the parent zone's NS record, for a delegated subdomain). If you registered the domain and won't keep it, turn **auto-renew** off.

**Networking**
- [ ] 💲 NAT gateways `lab2-nat-a`, `nova-nat-a` and any from S7. When they show **Deleted**, release every **Elastic IP** you allocated.
- [ ] 💲 Interface endpoints `lab2-vpce-secretsmanager`, `nova-vpce-secretsmanager` and any from S7.
- [ ] CloudShell VPC environments `lab2-vpc-shell` and `nova-vpc-shell`.
- [ ] VPCs `lab2-vpc` and `nova-vpc`: **Actions** → **Delete VPC** → type *delete* → **Delete**. This also deletes their subnets, route tables, internet gateways, S3 gateway endpoints, network ACLs and security groups (every `lab2-sg-*` and `nova-sg-*`). If the console refuses, it lists what's left: usually a network interface (a rotation function's, a load balancer's or a VPC shell's) or a `k8s-…` or `eks-cluster-sg-…` security group.

**Monitoring & logs**
- [ ] Dashboards `lab2-ops` and `nova-ops`, and the Parameter Store parameter `AmazonCloudWatch-lab2-web`.
- [ ] Log groups `/lab2/web/access`, `/lab2/web/error`, `/lab2/dns`, `/aws/containerinsights/lab2-eks/…` and `/aws/containerinsights/nova-eks/…`, plus any `/aws/lambda/…` or `/aws/rds/…` group still there. Metric filters go with their log groups.
- [ ] Logs Insights saved queries `lab2-top-paths` and `nova-errors` (optional: they cost nothing).
- [ ] **Last:** the SNS topic `lab2-alerts` with its subscription, **and its us-east-1 twin** if you made one (Task 2 step 10).

**Keys (KMS)**
- [ ] **Schedule key deletion** (**7** days) for `alias/lab2-s3`, `lab2-secrets`, `nova-data` and `nova-secrets`, once nothing they encrypt is left. AWS managed keys (`aws/…`) can't be deleted and have no monthly fee.

**Identity**
- [ ] IAM roles `lab2-ec2-role` (the console deletes its instance profile too), `lab2-s3-reader`, `lab2-pod-s3-reader`, `lab2-pod-secrets`, `lab2-eks-viewer`, `nova-developer`, `nova-auditor` and `nova-pod-app`, the CloudWatch add-on roles (Tasks 7 and 8) and any canary role left. **Last**, once both clusters are gone: `AmazonEKSAutoClusterRole` and `AmazonEKSAutoNodeRole`.
- [ ] Any customer managed policy named `lab2-*` or `nova-*`. Inline policies went with their roles.
- [ ] **IAM Access Analyzer:** archive or resolve the findings, but keep the analyzer (it's free).
- [ ] **Security Hub** and **Amazon Inspector:** disable them if you turned them on (Task 8 Phase 10, S5).

**Keep forever:** root MFA, no root access keys, `lab-admin` (your daily admin user), the **budget**, **Cost Anomaly Detection**, the `Project` cost allocation tag and the Access Analyzer.

**Final check (next day)**
- [ ] **Billing and Cost Management** → **Bills**: charges by service **and** by Region. Nothing should still be accruing.
- [ ] **Resource Groups & Tag Editor** → **Tag Editor** → **All regions** · **All supported resource types** · tag key `Project` → **Search resources**. Anything tagged `lab2` or `nova` still exists; only KMS keys pending deletion may stay listed until their deletion date.
- [ ] In `<REGION>`, `<DR_REGION>` and us-east-1: no Elastic IPs, NAT gateways, interface endpoints, load balancers, EKS clusters or RDS instances.
- [ ] *(Optional)* CloudShell → **Actions** → **Delete** → type *delete*, in each Region you used, to wipe `$HOME` (`~/lab2-web`, `~/nova`, `~/.kube`). Otherwise CloudShell deletes it by itself 120 days after your last session in that Region.

---

<a id="next-steps"></a>
## 🚀 What to Learn Next

You can now build, secure, operate and deliberately break a containerized three-tier app on **S3, Route 53, ELB, RDS, Secrets Manager, CloudWatch, ECR and EKS**. These topics close the [gaps](#coverage-review) listed at the start, roughly in priority order:

| # | Topic | Why next | Hands-on idea (console) |
|---|---|---|---|
| 1 | **CloudFront + OAC + AWS WAF** | The real front door for S3 content and web apps, and the fix for the HTTP-only maintenance page (Task 8 🧠 Q3) | Build S4: an origin group with the ALB as primary and a private bucket with OAC as secondary, an ACM certificate in us-east-1, and a WAF managed rule group |
| 2 | **Infrastructure as code** (CloudFormation, then CDK or Terraform) | You've built everything by hand; now make it repeatable, reviewable and quick to delete | Rebuild Task 8's VPC, database and alarms as one CloudFormation stack, then delete and redeploy it in minutes. References replace the copied values that broke in Task 8 🧠 Q12 |
| 3 | **CI/CD and GitOps for EKS** (GitHub Actions or CodePipeline, Helm, Argo CD) | Nobody should run `docker push` and `kubectl set image` by hand in production | A pipeline that builds, scans and pushes `nova/app` with an IAM role it assumes through OIDC (no stored keys), and Argo CD syncing a Helm chart, so GD-3's rollback becomes a Git revert |
| 4 | **KMS in depth** (key policies, grants, multi-Region keys) | Every encryption question ends at the key policy, as F8 showed | Write a key policy for a new key that separates key administrators from key users, list the grants that RDS creates, and replicate a multi-Region key to `<DR_REGION>` |
| 5 | **Aurora** (Serverless v2, Global Database) | Faster failovers, storage that grows by itself, and cross-Region replication with about a second of lag | An Aurora PostgreSQL Serverless v2 cluster in the data subnets: point the app at its writer endpoint and time a failover against GD-2 |
| 6 | **DynamoDB** | Key-value data at any scale, with no servers or connection pools to manage | An `orders` table with on-demand capacity, point-in-time recovery and a TTL attribute, read from a pod through Pod Identity |
| 7 | **Distributed tracing** (X-Ray, OpenTelemetry, Application Signals) | Logs tell you what failed; traces show where each request spent its time | Enable Application Signals for `nova-eks` (the CloudWatch Observability add-on can instrument Python), then follow one slow order through the app into its database call |
| 8 | **Event-driven design** (SQS, SNS, Lambda, Step Functions) | Decoupling turns a slow dependency into a queue instead of an outage | Send each new order to an SQS queue, process it with a Lambda function, and alarm on the depth of a dead-letter queue |
| 9 | **Custom Karpenter NodePools, Spot and Graviton** | The biggest cost lever in EKS | Build S6, then rerun AT-15 and GD-1 on Spot: an interruption is just the node loss you've already rehearsed |
| 10 | **Multi-Region disaster recovery** | Task 8 survives losing an AZ, but not a Region | Combine S1 and S10, then write and test a runbook: restore the database in `<DR_REGION>`, deploy the same image there, and fail Route 53 over to it |
| 11 | **Threat detection and compliance** (GuardDuty, Security Hub, Inspector, AWS Config) | Detective controls catch what preventive ones miss | Start GuardDuty's free trial with EKS and RDS protection, generate sample findings and send the high-severity ones to SNS through EventBridge. Add Config rules such as `s3-bucket-public-read-prohibited` |
| 12 | **AWS Organizations + IAM Identity Center** | How companies separate environments, teams and bills | Separate dev and prod accounts, an SCP that denies unused Regions, and permission sets instead of hand-made IAM roles, mapped to EKS access entries |
| 13 | **ECS on Fargate** | The simpler container platform; knowing when to choose it is an interview classic | Run `nova/app` as an ECS service behind an ALB, with a task role instead of Pod Identity, and compare the effort with Task 8 |

**Certification path:** Parts 1 and 2 together map well to **AWS Certified Solutions Architect – Associate** (design across all these services) and **AWS Certified CloudOps Engineer – Associate**, the new name of *SysOps Administrator – Associate* (monitoring, troubleshooting, backups and automation: Tasks 4–8 and the game days). Add topics 2–4 and you're on your way to **AWS Certified DevOps Engineer – Professional**. For Kubernetes itself, the CNCF's **CKA** and **CKAD** exams test exactly the `kubectl` skills that Tasks 7 and 8 kept to a minimum.

> 🎯 **Final tip:** interviewers ask about failures more than features. For each game day, practise a 2-minute story: what broke, what you noticed first, how you proved the cause, and what you changed afterwards. Wherever a story has a gap, that task's 🧠 section is the place to fill it.
