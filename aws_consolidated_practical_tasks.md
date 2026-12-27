# 🧭 AWS Consolidated Practical Workbook — IAM · VPC · EC2 (6 Console-Only Tasks + Capstone)

> **Trainer's note:** This workbook pulls your six study files into **six hands-on tasks** that build on each other. Each task practises a full domain in one sitting. The **sixth task is a capstone project** that rebuilds everything as one production-style application.
>
> **Everything is done in the AWS Management Console.** No AWS CLI is used, with only two exceptions, both marked **🔧 Necessary CLI**. They run *inside* an EC2 instance to prove its **IAM role** works, which the console cannot do. Other commands are ordinary Linux shell commands (`curl`, `mount`, `lsblk`, …) that you type in a browser-based **Session Manager** terminal.

| Companion theory | Companion labs |
|---|---|
| [aws_IAM.md](./aws_IAM.md) | [AWS_IAM_pratical.md](./AWS_IAM_pratical.md) |
| [aws_vpc.md](./aws_vpc.md) | [aws_vpc_task.md](./aws_vpc_task.md) |
| [aws_ec2.md](./aws_ec2.md) | [aws_ec2_tasks.md](./aws_ec2_tasks.md) |

---

## 📋 Contents

1. [Coverage Review of Your Six Files](#coverage-review)
2. [How to Use This Workbook (Fast-Learning Loop)](#how-to-use)
3. [Before You Start — Setup, Cost & Safety](#before-you-start)
4. [Progress Tracker](#progress-tracker)
5. [Task 1 — Secure the Account & Master IAM Identities and Policies](#task-1)
6. [Task 2 — IAM Roles, Permissions Boundaries, Auditing & Incident Response](#task-2)
7. [Task 3 — Build a 3-Tier VPC and Prove Every Network Control](#task-3)
8. [Task 4 — EC2 Compute & Storage Deep Dive](#task-4)
9. [Task 5 — High Availability, Auto Scaling, Monitoring & Cost](#task-5)
10. [Task 6 — 🏆 Capstone: "ShopSecure" Production-Style Web Platform](#task-6)
11. [Master Cleanup Checklist](#master-cleanup)
12. [What to Learn Next](#next-steps)

---

<a id="coverage-review"></a>
## 1. Coverage Review of Your Six Files

### ✅ Verdict

For these three domains, your files cover **associate-level material (SAA-C03 / SOA-C02) and more**. Beginner topics lead to expert topics in a logical order. Each theory file is paired with a lab file. The important IAM, EC2 and VPC topics are all present. The table below shows **where each topic is explained** and **which task in this workbook practises it**.

| Domain | Topic | Covered in | Practised in |
|---|---|---|---|
| **IAM** | Root user, MFA, account alias, password policy | [aws_IAM.md Ph 0–1](./aws_IAM.md#phase-1--iam-foundations-beginner), IAM lab W1 | **T1** |
| | Users, groups, managed vs inline policies, ARNs | [aws_IAM.md Ph 1–2](./aws_IAM.md#phase-2--policies-deep-dive-beginnerintermediate), IAM lab W2–W3 | **T1** |
| | Conditions, wildcards, policy variables | aws_IAM.md §2.4, IAM lab Task 14 | **T1, T2, T4, T6** |
| | Policy evaluation (implicit vs explicit deny) | aws_IAM.md §2.3 & §6.1, IAM lab Tasks 12–13 | **T1, T6** |
| | Enforcing MFA | [aws_IAM.md Ph 3](./aws_IAM.md#phase-3--security--programmatic-access-intermediate), IAM lab W4 | **T1** |
| | Roles, STS, trust policies, Switch Role | [aws_IAM.md Ph 4](./aws_IAM.md#phase-4--iam-roles--sts-intermediateadvanced), IAM lab Tasks 5, 7 | **T2, T6** |
| | Instance profiles & service roles | aws_IAM.md §4.2 & §4.4, IAM lab Tasks 6–7 | **T2, T3, T4** |
| | Credential report, Access Advisor, Access Analyzer, CloudTrail | [aws_IAM.md Ph 5](./aws_IAM.md#phase-5--security-tools-auditing--best-practices-advanced), IAM lab Tasks 8–10 | **T2, T6** |
| | Leaked-key incident response, revoking sessions | aws_IAM.md §7.3, IAM lab Task 8 | **T2, T6** |
| | Permissions boundaries (delegated admin) | aws_IAM.md §6.4, IAM lab Task 11 | **T2** |
| | ABAC (tag-based access) | aws_IAM.md §6.5, IAM lab Task 2 | **T4, T6** |
| | Resource-based policies (S3 bucket policy) | aws_IAM.md §6.2, IAM lab Task 13 | **T6** |
| | SCPs, Identity Center | aws_IAM.md §6.6–6.7 | **T6 stretch** |
| | CLI / SDK / CloudShell, OIDC for CI/CD, Roles Anywhere, IaC | aws_IAM.md §3.3–3.6, §6.8–6.11 | ⏭️ *Out of scope here. These need the CLI or code by design.* |
| **VPC** | CIDR maths, private vs public IP, default VPC | [aws_vpc.md Ph 1](./aws_vpc.md#phase-1--networking-foundations), VPC lab W1 | **T3** |
| | VPC, subnets, IGW, route tables | [aws_vpc.md Ph 2](./aws_vpc.md#phase-2--build-your-first-vpc), VPC lab Tasks 1–4 | **T3, T6** |
| | NAT Gateway, Elastic IP, bastion → keyless access | [aws_vpc.md Ph 3](./aws_vpc.md#phase-3--private-subnets-and-egress), VPC lab Tasks 5–7 | **T3** |
| | Security Groups vs NACLs, SG referencing | [aws_vpc.md Ph 4](./aws_vpc.md#phase-4--security-layers), VPC lab Tasks 8–9 | **T3, T6** |
| | VPC Peering, Transit Gateway | [aws_vpc.md Ph 5](./aws_vpc.md#phase-5--connecting-vpcs-and-aws-services), VPC lab Tasks 10–13 | **T3 stretch** |
| | Gateway & Interface VPC endpoints (PrivateLink) | [aws_vpc.md §12](./aws_vpc.md#12-vpc-endpoints-and-privatelink), VPC lab Task 14 | **T3, T6** |
| | Flow Logs + Logs Insights, Reachability Analyzer | [aws_vpc.md Ph 6](./aws_vpc.md#phase-6--observability-and-troubleshooting), VPC lab Tasks 12, 15 | **T3, T6** |
| | Troubleshooting decision tree | [aws_vpc.md Playbook](./aws_vpc.md#connectivity-troubleshooting-playbook), VPC lab Task 15 | **T6 game day** |
| | Networking costs | [aws_vpc.md §27](./aws_vpc.md#27-networking-costs-in-aws) | **T3, T5, T6** |
| | Site-to-Site VPN, Direct Connect, IPv6, Network Firewall, Route 53 Resolver, Traffic Mirroring | aws_vpc.md Ph 7–9, VPC lab B1–B6 | ⏭️ *Read only, or try the optional VPC-lab bonuses. They need on-prem kit or cost too much for this workbook.* |
| **EC2** | Instance types, AMIs, user data, status checks | [aws_ec2.md Ph 1](./aws_ec2.md#phase-1--ec2-foundations-beginner), EC2 lab Level 1 | **T4** |
| | Session Manager (no SSH), IMDSv2, instance roles | aws_ec2.md §1.5–1.7, EC2 lab B4–B7, A4 | **T3, T4, T6** |
| | Public/private/Elastic IP, ENI, placement groups, hibernate | [aws_ec2.md Ph 2](./aws_ec2.md#phase-2--networking--security-intermediate), EC2 lab I2–I5 | **T3, T4** *(placement groups and hibernate: read only)* |
| | EBS types, resize, snapshots, encryption, custom AMIs | [aws_ec2.md Ph 3](./aws_ec2.md#phase-3--storage-deep-dive-intermediate), EC2 lab I6–I9 | **T4** |
| | EFS shared storage (FSx: theory only) | aws_ec2.md §3.8–3.9, EC2 lab I10, A12 | **T4, T6** |
| | Launch templates, ALB, Target Groups, ASG, scaling policies | [aws_ec2.md Ph 4](./aws_ec2.md#phase-4--scalability--high-availability-intermediate--advanced), EC2 lab A9 | **T5, T6** |
| | Purchasing options, Spot, cost optimisation, tagging | [aws_ec2.md Ph 5](./aws_ec2.md#phase-5--purchasing-options--cost-optimization-advanced), EC2 lab A18–A20 | **T5, T6** |
| | CloudWatch alarms/dashboards, SSM Run Command, golden AMIs | [aws_ec2.md Ph 6](./aws_ec2.md#phase-6--operations-monitoring--automation-advanced), EC2 lab A14–A17 | **T5, T6** |
| | Well-Architected, DR, resilience testing | [aws_ec2.md Ph 7](./aws_ec2.md#phase-7--architecture-resilience--real-world-patterns-expert), EC2 lab Level 4 | **T6** |

### ⚠️ Gaps worth knowing (not covered in depth by any of the six files)

These are **not errors** in your files. They are services that real architectures and exams expect next to IAM/EC2/VPC:

| Gap | Why it matters | Where this workbook touches it |
|---|---|---|
| **Amazon S3 in depth** (storage classes, lifecycle, replication, bucket policies) | Used by almost every workload | T1 (bucket, versioning, prefixes), T6 (bucket policy + VPC endpoint lock-down) |
| **Databases** (RDS / Aurora / DynamoDB) | The "data tier" of a 3-tier app | Not covered. The capstone data tier uses EFS instead. Learn RDS next. |
| **Route 53 public DNS + ACM certificates (HTTPS)** | Real sites use a domain and TLS | T6 stretch (only if you own a domain) |
| **KMS customer-managed keys** | Encryption key control and auditing | T4 uses AWS-managed keys; read KMS next |
| **CloudTrail trails + EventBridge alerts** | Durable audit logs and real-time alerts | T2 (Event history), T6 stretch (trail + break-glass alert) |
| **AWS Backup** | Central, policy-driven backups | T6 (EFS automatic backups) |
| **GuardDuty / Security Hub / Config** | Managed threat detection and compliance | Mentioned in [What to Learn Next](#next-steps) |

> 💡 **Console-only adaptation:** Some source tasks are CLI-only by design (EC2 lab B3, IAM lab W5 & Task 9, IaC tasks). Their *concepts* (credential chain, key rotation, golden images) appear here as console equivalents.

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

> 📝 Keep a notes file open for IDs you will reuse: account ID, bucket name, VPC/subnet/SG IDs, instance IDs, EFS ID, endpoint IDs.

---

<a id="before-you-start"></a>
## 3. Before You Start — Setup, Cost & Safety

- **Use a sandbox account**, never production. Several steps deny access or simulate a compromise on purpose.
- **Choose ONE Region** (for example `us-east-1`) and stay in it. Check the Region selector (top-right) at the start of every session.
- **Cost:** Tasks 3–6 create **hourly-billed resources**: NAT Gateway, public IPv4 addresses, Application Load Balancer, Interface VPC endpoints and EC2. Typical cost is **a few US dollars per task** if you clean up the same day. Always do the 🧹 Cleanup block when you stop, and check prices on the [AWS Pricing Calculator](https://calculator.aws/).
- **Free plan accounts:** If your account is on the AWS *Free plan* and a step is blocked, check *Billing and Cost Management* for plan restrictions. You may need to upgrade to a paid plan.
- **Instance type:** Use `t3.micro`, or whichever type the launch wizard marks *Free tier eligible* in your account.
- **AMI:** Always **Amazon Linux 2023**. It includes the SSM Agent, AWS CLI v2 and the `dnf` package manager.
- **Console UI drift:** AWS renames buttons from time to time. If a label differs, look for the closest equivalent; the concepts don't change.

**Naming and tagging conventions:**

| Item | Convention |
|---|---|
| Name prefix (Tasks 1–5) | `lab-` |
| Name prefix (Task 6) | `shop-` |
| Tags on everything taggable | `Project=lab` (T1–T5) or `Project=shop` (T6), `Owner=<your-name>`, `Environment=lab` |
| Placeholders to replace | `<ACCOUNT_ID>`, `<REGION>`, `<BUCKET>`, `<SUFFIX>`, `<EFS_ID>`, `<VPCE_ID>` |

---

<a id="progress-tracker"></a>
## 4. Progress Tracker

| # | Task | Level | Time | 💲 Billable while running | Done | My 1-line takeaway |
|---|---|---|---|---|---|---|
| 1 | Account security, IAM identities & policies | 🟢→🟡 | 2.5 h | — (S3 pennies) | ☐ | |
| 2 | Roles, boundaries, auditing, incident response | 🟡→🔴 | 3 h | Access Analyzer (external access: free) | ☐ | |
| 3 | 3-tier VPC + SG/NACL + endpoints + Flow Logs | 🟡→🔴 | 3 h | NAT GW + EIP, 2 × EC2, Reachability Analyzer runs | ☐ | |
| 4 | EC2 compute & storage deep dive | 🟡→🔴 | 3 h | 2 × EC2, EBS, snapshots, EFS | ☐ | |
| 5 | ALB + ASG + CloudWatch + Run Command + cost | 🔴 | 3 h | ALB, 2–4 × EC2, NAT GW | ☐ | |
| 6 | 🏆 Capstone "ShopSecure" | 🟣 | 6–10 h (2–3 sittings) | ALB, EC2, interface endpoints, EFS | ☐ | |

> ⏱️ **Pace suggestion:** one task per study day, with a 30-minute review of the previous task's 🧠 questions at the start of each day (spaced repetition). Tasks 3 → 4 → 5 reuse the same VPC, so do them on consecutive days or delete the NAT Gateway between sessions.

---

<a id="task-1"></a>
## Task 1 — Secure the Account & Master IAM Identities and Policies

**Level:** 🟢→🟡 · **Time:** 2.5 h · **💲 Cost:** ~free (S3 storage of a few KB) · **Services:** IAM, S3, Billing & Budgets, Policy Simulator
**Read first:** [aws_IAM.md Phase 0–2](./aws_IAM.md#phase-1--iam-foundations-beginner) · Labs to compare with: [AWS_IAM_pratical.md W1–W4](./AWS_IAM_pratical.md#level-1--warm-ups-beginner)

🏢 **Real-world context:** On day one of a new AWS account, a cloud engineer locks down root, creates named admin identities, sets up groups and least-privilege policies, and makes MFA mandatory. Everything else depends on this.

🎯 **Goal:** By the end you will have:
- a hardened root user
- an admin user with MFA
- three groups with a clear permission matrix
- a custom least-privilege S3 policy using **conditions**
- a working **force-MFA** policy
- hands-on proof of the difference between **implicit deny** and **explicit deny**

### Permission matrix you will implement

| Group | Members | Policies | Can do |
|---|---|---|---|
| `lab-admins` | `lab-admin` | `AdministratorAccess`, `lab-force-mfa` | Everything (with MFA) |
| `lab-developers` | `dev-alice` | `lab-dev-s3-policy`, `lab-force-mfa` | Read/write **only** the `dev/` folder of the lab bucket |
| `lab-auditors` | `auditor-bob` | `ViewOnlyAccess`, `lab-force-mfa` | View resource lists/metadata; **cannot** read data or change anything |

### 🖥️ Part A — Harden the root user and the account (as root)

1. Sign in as **root**. Click your account name (top-right) → **Security credentials**.
2. **Multi-factor authentication (MFA)** → **Assign MFA device** → choose **Passkey or security key** or **Authenticator app** → finish the wizard.
3. On the same page, confirm **Access keys** shows **none**. If any exist, delete them. Root must never have access keys.
4. Account menu → **Account** → scroll to **IAM user and role access to Billing information** → **Edit** → tick **Activate IAM Access** → **Update**. *(Without this, even IAM admins can't see Billing.)*
5. Console search → **IAM** → **Dashboard** → **AWS Account** panel → **Account Alias** → **Create** → for example `rajendra-lab-<random>`. Note your new sign-in URL: `https://<alias>.signin.aws.amazon.com/console`.
6. IAM → **Account settings** → **Password policy** → **Edit** → **Custom**: minimum 14 characters, require upper/lower/number/symbol, expire after 90 days, prevent reuse of the last 5 → **Save**.
7. Search **Budgets** → **Create budget** → **Use a template** → **Monthly cost budget** → amount `$5` → your email → **Create budget**. *(Optional: also create a **Zero spend budget**.)*

### 🖥️ Part B — Create your admin identity and stop using root

8. IAM → **Policies** → **Create policy** → **JSON** tab → paste the **force-MFA policy** below (AWS's documented pattern, extended so first-time users can change their password) → Next → name `lab-force-mfa` → **Create policy**.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AllowViewAccountInfo",
         "Effect": "Allow",
         "Action": ["iam:ListVirtualMFADevices", "iam:GetAccountPasswordPolicy"],
         "Resource": "*"
       },
       {
         "Sid": "AllowManageOwnVirtualMFADevice",
         "Effect": "Allow",
         "Action": "iam:CreateVirtualMFADevice",
         "Resource": "arn:aws:iam::*:mfa/*"
       },
       {
         "Sid": "AllowManageOwnUserMFAAndPassword",
         "Effect": "Allow",
         "Action": [
           "iam:DeactivateMFADevice",
           "iam:EnableMFADevice",
           "iam:GetUser",
           "iam:GetMFADevice",
           "iam:ListMFADevices",
           "iam:ResyncMFADevice",
           "iam:ChangePassword"
         ],
         "Resource": "arn:aws:iam::*:user/${aws:username}"
       },
       {
         "Sid": "DenyAllExceptListedIfNoMFA",
         "Effect": "Deny",
         "NotAction": [
           "iam:CreateVirtualMFADevice",
           "iam:EnableMFADevice",
           "iam:GetUser",
           "iam:ListMFADevices",
           "iam:ListVirtualMFADevices",
           "iam:ResyncMFADevice",
           "iam:ChangePassword",
           "iam:GetAccountPasswordPolicy",
           "sts:GetSessionToken"
         ],
         "Resource": "*",
         "Condition": { "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" } }
       }
     ]
   }
   ```

9. IAM → **User groups** → **Create group** `lab-admins` → attach `AdministratorAccess` **and** `lab-force-mfa`.
10. IAM → **Users** → **Create user** `lab-admin` → tick **Provide user access to the AWS Management Console** → **I want to create an IAM user** → custom password → untick *must create a new password* → add to `lab-admins` → tag `Owner=<you>` → **Create user**.
11. **Sign out of root.** Open your alias sign-in URL and sign in as `lab-admin`. The console works poorly at first because you have no MFA yet. Go to account menu → **Security credentials** → **Assign MFA device** → finish → sign out → sign in again **with MFA**.
12. 🎉 From now on, **only use `lab-admin`**. Root stays locked away.

### 🖥️ Part C — Users, groups and a lab bucket (as `lab-admin`)

13. **S3** → **Create bucket** → General purpose → name `lab-data-<SUFFIX>` (globally unique; note it as `<BUCKET>`) → keep **Block all public access** ON → **Bucket Versioning: Enable** → Default encryption **SSE-S3** → **Create bucket**.
14. Open the bucket → **Create folder** `dev` and `finance` → upload a small text file into each (for example `dev/notes.txt` and `finance/salaries.txt`).
15. **Policies** → **Create policy** → JSON → name `lab-dev-s3-policy` (replace `<BUCKET>`):

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "SeeBucketListInConsole",
          "Effect": "Allow",
          "Action": ["s3:ListAllMyBuckets", "s3:GetBucketLocation"],
          "Resource": "*"
        },
        {
          "Sid": "ListOnlyRootAndDevPrefix",
          "Effect": "Allow",
          "Action": "s3:ListBucket",
          "Resource": "arn:aws:s3:::<BUCKET>",
          "Condition": { "StringLike": { "s3:prefix": ["", "dev/", "dev/*"] } }
        },
        {
          "Sid": "ReadWriteDevObjectsOnly",
          "Effect": "Allow",
          "Action": ["s3:GetObject", "s3:PutObject"],
          "Resource": "arn:aws:s3:::<BUCKET>/dev/*"
        }
      ]
    }
    ```

    > 👀 Look at the **Access Analyzer policy validation** panel under the JSON editor. It flags errors, warnings and security issues *before* you save.

16. **User groups:** create `lab-developers` (attach `lab-dev-s3-policy` + `lab-force-mfa`) and `lab-auditors` (attach `ViewOnlyAccess` + `lab-force-mfa`).
17. **Users:** create `dev-alice` (group `lab-developers`) and `auditor-bob` (group `lab-auditors`). Give both console access and **tick** *must create a new password at next sign-in*.
18. Account menu → **Turn on multi-session support**. Then **Add session** and sign in as `dev-alice` in the new session. You can now keep up to 5 identities open side by side.

### 🖥️ Part D — Test least privilege as Alice

19. As `dev-alice`: change the password when prompted → try to open **S3**. **Everything fails** because there is no MFA yet. Read the error.
20. Account menu → **Security credentials** → **Assign MFA device** → finish → sign out and back in **with MFA**.
21. In **S3**: open the bucket. You can see both folders at the root. Open `dev/` → upload a file ✅. Open `finance/` → ❌ error. Try to **delete** a file in `dev/` → ❌ error.
22. Repeat as `auditor-bob` in another session (set up MFA first). He can browse buckets and folders but **cannot download** `finance/salaries.txt` or upload anything.

### 🧪 Part E — Break-it experiments: implicit vs explicit deny

23. **Implicit deny:** Alice can't delete in `dev/` because *nothing allows* `s3:DeleteObject`. Note this down.
24. As `lab-admin`, attach the AWS-managed `AmazonS3FullAccess` **directly to `dev-alice`**. As Alice, open `finance/` and download the file → ✅ it now works (allows from all of a user's policies are combined).
25. As `lab-admin`, add an **inline policy** to `dev-alice` named `lab-deny-finance`:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "ExplicitlyDenyFinance",
          "Effect": "Deny",
          "Action": "s3:*",
          "Resource": "arn:aws:s3:::<BUCKET>/finance/*"
        }
      ]
    }
    ```

26. As Alice, try to download the finance file again → ❌ denied, **even with `AmazonS3FullAccess`**. *Explicit deny always wins.*
27. Open the **IAM Policy Simulator** (`https://policysim.aws.amazon.com`) → select user `dev-alice` → service **S3** → actions `GetObject`, `PutObject`, `DeleteObject` → resource `arn:aws:s3:::<BUCKET>/finance/salaries.txt` and `.../dev/notes.txt` → **Run simulation**. Expand a result to see **which statement** decided it.
28. Clean up the experiment: detach `AmazonS3FullAccess` from Alice and delete the `lab-deny-finance` inline policy.
29. **Versioning bonus:** upload `dev/notes.txt` twice as Alice, then as admin toggle **Show versions** in the bucket. Both versions are kept.

### ✅ Success criteria

- [ ] Root has MFA and no access keys; you no longer sign in as root
- [ ] Account alias, password policy and a $5 budget exist
- [ ] `lab-admin`, `dev-alice` and `auditor-bob` all sign in **only** with MFA
- [ ] Alice can read/write `dev/` only, and cannot delete
- [ ] Bob can view but not read object contents
- [ ] You showed an explicit Deny overriding `AmazonS3FullAccess`, and the Policy Simulator explained why

<details><summary>💡 Hints</summary>

- *"Alice sees nothing in S3 even after MFA"* → check that `ListAllMyBuckets` is present and the bucket ARN has **no** `/*` in the `ListBucket` statement (bucket ARN ≠ object ARN).
- *"Alice can't even change her password"* → the force-MFA policy must allow `iam:ChangePassword` and `iam:GetAccountPasswordPolicy` and list them in `NotAction`.
- *"Error assigning MFA: not authorized to iam:DeleteVirtualMFADevice"* → a previous MFA setup was cancelled. As `lab-admin`, open the user → **Security credentials** and remove the half-created device.
- S3 console banners like *"Insufficient permissions to view bucket properties"* are normal for least-privilege users.
</details>

<details><summary>🧠 Check your understanding (answer first, then open)</summary>

1. **Why put `lab-force-mfa` on a group instead of each user?** Groups scale. New users inherit the guardrail automatically, so you can't forget it.
2. **Why does `s3:ListBucket` use the bucket ARN, but `GetObject` uses `bucket/*`?** `ListBucket` acts on the *bucket* resource. Object actions act on *object* resources. Mixing them up is the #1 S3 policy bug.
3. **What is the evaluation order?** (1) Any explicit Deny in any policy → denied. (2) Organizations SCPs/RCPs must allow. (3) A resource-based policy can allow (within the same account). (4) Identity-based policies must allow, and the action must also be inside any **permissions boundary** and **session policy**. (5) If nothing allows, the result is an **implicit deny**.
4. **Why `ViewOnlyAccess` for auditors instead of `ReadOnlyAccess`?** `ReadOnlyAccess` includes `s3:GetObject`, so auditors could read sensitive data. View-only means metadata, not data.
</details>

🧹 **Cleanup:** Keep everything. Tasks 2, 4 and 6 reuse these users, groups and the bucket.

🎤 **Interview takeaway:** *"I lock down root with MFA and no keys, give humans group-based least-privilege policies, enforce MFA with a Deny + `NotAction` + `BoolIfExists` guardrail, and I can show that an explicit Deny beats any Allow."*

---

<a id="task-2"></a>
## Task 2 — IAM Roles, Permissions Boundaries, Auditing & Incident Response

**Level:** 🟡→🔴 · **Time:** 3 h · **💲 Cost:** free (the *external access* analyzer is free; *unused access* analyzers are paid, so skip those) · **Services:** IAM, STS, IAM Access Analyzer, CloudTrail
**Read first:** [aws_IAM.md Phase 4](./aws_IAM.md#phase-4--iam-roles--sts-intermediateadvanced), [Phase 5](./aws_IAM.md#phase-5--security-tools-auditing--best-practices-advanced), §6.4 in [Phase 6](./aws_IAM.md#phase-6--advanced-iam-expert) · Labs to compare with: [IAM lab Sections B–C](./AWS_IAM_pratical.md#section-b--roles-trust-policies--cross-account-access)

🏢 **Real-world context:** Production access runs on **roles** (temporary credentials), not on users with long-lived keys. Platform teams delegate IAM work safely with **permissions boundaries**. Security teams audit regularly and run a rehearsed **leaked-key runbook**.

🎯 **Goal:**
- Create two **service roles** (one is reused in Tasks 3–5).
- Create a **human role** that requires MFA and use it with *Switch Role*.
- Build a **delegated-admin** setup capped by a permissions boundary.
- Audit the account with four tools.
- Run a full leaked-key incident response, all in the console.

### 🖥️ Part A — Service roles (trust policy + permissions policy)

1. IAM → **Roles** → **Create role** → Trusted entity **AWS service** → Use case **EC2** → Next → attach `AmazonSSMManagedInstanceCore` → name `lab-ec2-ssm-role` → **Create role**.
2. Open `lab-ec2-ssm-role` → **Add permissions** → **Create inline policy** → JSON → name `lab-read-lab-bucket`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Sid": "ListLabBucket", "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::<BUCKET>" },
       { "Sid": "ReadLabObjects", "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::<BUCKET>/*" }
     ]
   }
   ```

3. Open the **Trust relationships** tab and read it. The principal is `ec2.amazonaws.com`, so **only the EC2 service** can assume this role. The console also created an **instance profile** with the same name; you can't see it in the list, but EC2 uses it.
4. **Create role** → Trusted entity **Custom trust policy** → paste this (it lets the VPC Flow Logs service write to CloudWatch Logs; Task 3 uses it):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "vpc-flow-logs.amazonaws.com" },
         "Action": "sts:AssumeRole",
         "Condition": { "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" } }
       }
     ]
   }
   ```

   Next → skip managed policies → name `lab-flowlogs-role` → Create. Then add an inline policy `lab-flowlogs-write`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "logs:CreateLogGroup",
           "logs:CreateLogStream",
           "logs:PutLogEvents",
           "logs:DescribeLogGroups",
           "logs:DescribeLogStreams"
         ],
         "Resource": "*"
       }
     ]
   }
   ```

   > 🔐 The `aws:SourceAccount` condition protects against the **confused-deputy problem** ([aws_IAM.md §6.3](./aws_IAM.md#phase-6--advanced-iam-expert)). The service can only assume the role on behalf of **your** account.

### 🖥️ Part B — A human role with MFA + Switch Role

5. **Create role** → **Custom trust policy**:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:root" },
         "Action": "sts:AssumeRole",
         "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }
       }
     ]
   }
   ```

   Attach `ReadOnlyAccess` → name `lab-support-role` → Create. Open it → **Edit** → **Maximum session duration: 1 hour**.
   > 💡 `:root` in a trust policy means *"this account may delegate"*, **not** the root user. A principal still needs its **own** `sts:AssumeRole` permission. That is the second half of the handshake, done in the next step.

6. Add an inline policy to `dev-alice` named `lab-allow-assume-support`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow", "Action": "sts:AssumeRole", "Resource": "arn:aws:iam::<ACCOUNT_ID>:role/lab-support-role" }
     ]
   }
   ```

7. As **Alice** (signed in with MFA): account menu → **Switch role** → Account = your account ID or alias, Role = `lab-support-role`, Display name `Support`, pick a colour → **Switch Role**.
8. Observe:
   - The top bar now shows `Support` in colour; you are a **role session**.
   - Open EC2 / VPC: you can read everything.
   - Open S3 → `dev/` → try to upload → ❌ denied. **Switching role replaces your permissions; it doesn't add to them.**
   - Account menu → **Switch back**.
9. As **Bob**, try the same switch → ❌ fails. The trust policy allows the account, but Bob has no `sts:AssumeRole` permission.

### 🖥️ Part C — Delegated admin capped by a permissions boundary

**Scenario:** A team lead needs to create IAM users for an app team **without** being able to create admins.

10. Create the **boundary** policy `lab-dev-boundary` (the maximum permissions anything created by the delegate can ever have):

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "BoundaryCeiling",
          "Effect": "Allow",
          "Action": ["s3:*", "cloudwatch:*", "logs:*", "ec2:Describe*"],
          "Resource": "*"
        }
      ]
    }
    ```

11. Create the **delegated-admin** policy `lab-delegated-iam-admin`:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "ReadIAM",
          "Effect": "Allow",
          "Action": ["iam:Get*", "iam:List*"],
          "Resource": "*"
        },
        {
          "Sid": "ManageAppUsersOnlyWithBoundary",
          "Effect": "Allow",
          "Action": [
            "iam:CreateUser",
            "iam:PutUserPermissionsBoundary",
            "iam:AttachUserPolicy",
            "iam:DetachUserPolicy",
            "iam:PutUserPolicy",
            "iam:DeleteUserPolicy"
          ],
          "Resource": "arn:aws:iam::<ACCOUNT_ID>:user/app-*",
          "Condition": {
            "StringEquals": { "iam:PermissionsBoundary": "arn:aws:iam::<ACCOUNT_ID>:policy/lab-dev-boundary" }
          }
        },
        {
          "Sid": "ManageAppUserLogin",
          "Effect": "Allow",
          "Action": ["iam:CreateLoginProfile", "iam:UpdateLoginProfile", "iam:TagUser"],
          "Resource": "arn:aws:iam::<ACCOUNT_ID>:user/app-*"
        },
        {
          "Sid": "ProtectTheBoundary",
          "Effect": "Deny",
          "Action": [
            "iam:CreatePolicyVersion",
            "iam:DeletePolicy",
            "iam:DeletePolicyVersion",
            "iam:SetDefaultPolicyVersion",
            "iam:DeleteUserPermissionsBoundary"
          ],
          "Resource": "*"
        }
      ]
    }
    ```

12. Create user `lab-delegated-admin` (console access, MFA optional for this test user) and attach `lab-delegated-iam-admin` directly.
13. Open a new session as `lab-delegated-admin`, then test:
    - **Create user** `app-tester` **without** a boundary → ❌ *not authorized to perform iam:CreateUser*.
    - Create `app-tester` again. Under **Permissions options**, expand **Set permissions boundary** → choose `lab-dev-boundary`. Give it console access and **untick** *must create a new password* (the boundary doesn't allow `iam:ChangePassword`). Attach **`AdministratorAccess`** → ✅ succeeds.
    - Create user `ops-hacker` with the boundary → ❌ fails (name doesn't match `app-*`).
14. Sign in as `app-tester` in another session. **S3** works ✅. **IAM → Users** fails ❌. **EC2 → Launch instance** fails ❌. **Effective permissions = identity policy ∩ boundary**, so `AdministratorAccess` is capped.

### 🖥️ Part D — Audit the account with four tools

15. **Credential report:** IAM → **Credential report** → **Download credentials report**. Open the CSV and find, for each user: `password_enabled`, `mfa_active`, `access_key_1_active`, `password_last_used`. Which user has **no MFA**?
16. **Last accessed (Access Advisor):** IAM → Users → `dev-alice` → **Last Accessed** tab. Which services were used? What would you remove from a role that has never used a service in 90 days?
17. **IAM Access Analyzer (external access):** IAM → **Access Analyzer** → **Analyzer settings** → **Create analyzer** → type **External access**, zone of trust **current account** → Create.
    - Create a role `lab-external-audit-role` with a custom trust policy whose principal is another AWS account: `"AWS": "arn:aws:iam::111122223333:root"` (AWS's documentation example account, or a second account you own). Attach no permissions.
      > If IAM rejects the policy with **"Invalid principal"**, use the 12-digit ID of any second account you control (e.g., a member account created in AWS Organizations, which is free).
    - Within a few minutes, a finding appears: *role is accessible from an external account*. Open it. Then **delete the role** and watch the finding become **Resolved**.
18. **CloudTrail Event history:** CloudTrail → **Event history** → use **Lookup attributes**:
    - `Event name = CreateUser`: find who created `app-tester`, and the **failed** attempts (look for `errorCode: AccessDenied` in the event record).
    - `Event name = AssumeRole`: find Alice's switch into `lab-support-role`. Expand the record to see `userIdentity`, `sourceIPAddress` and the returned session.
    - `User name = lab-delegated-admin`: get a timeline of everything that user did.

### 🖥️ Part E — Incident response: leaked access key + revoking role sessions

> ⚠️ Simulation only. **Never** paste a real key anywhere public; AWS will detect it and automatically quarantine the user.

19. As `lab-admin`: Users → `app-tester` → **Security credentials** → **Create access key** → use case **Command Line Interface** → acknowledge → Create. Copy the **Access key ID** only, and pretend it was pushed to a public Git repository.
20. **Contain (first 5 minutes):**
    - Access keys → **Actions → Deactivate** the key.
    - Attach the AWS-managed policy **`AWSDenyAll`** to `app-tester`. This stops console activity too.
21. **Assess:** CloudTrail → Event history → lookup attribute **AWS access key** = the key ID. Also check the key's **Last used** column. *(In a real incident, check every Region you use.)*
22. **Hunt for persistence:** In Event history, look up `CreateUser`, `CreateAccessKey`, `CreateRole`, `AttachUserPolicy`, `PutUserPolicy` and `UpdateAssumeRolePolicy` in the incident window. An attacker's first move is usually to create a backdoor identity.
23. **Recover:** **Delete** the key. Remove `AWSDenyAll` only after you have reviewed everything. Write a 5-line incident summary: timeline, impact, root cause, fix, prevention.
24. **Revoke role sessions:** As Alice, switch into `lab-support-role` again and leave that tab open. As `lab-admin`: Roles → `lab-support-role` → **Revoke sessions** tab → **Revoke active sessions** → confirm. Back in Alice's role tab, refresh a page → ❌ access denied.
    - Open the role's **Permissions** tab. IAM added an inline policy, **`AWSRevokeOlderSessions`**, that denies any session issued before now. Alice can switch role again to get a fresh session.

### ✅ Success criteria

- [ ] `lab-ec2-ssm-role` and `lab-flowlogs-role` exist; you can explain each trust policy
- [ ] Alice can switch into `lab-support-role` only with MFA; Bob cannot
- [ ] The delegated admin can create `app-*` users **only** with the boundary, and `AdministratorAccess` stays capped
- [ ] You produced a credential report, read Last Accessed data, resolved an Access Analyzer finding and found events in CloudTrail
- [ ] You ran contain → assess → hunt → recover, and revoked active role sessions

<details><summary>💡 Hints</summary>

- *Switch role says "Invalid information in one or more fields"* → check the role name spelling, the account ID, that Alice has the inline assume policy, and that she signed in **with MFA**.
- *The delegated admin gets a red banner in the Create user wizard* → the console makes extra read calls; `iam:Get*`/`iam:List*` cover them. A banner on **tags** means `iam:TagUser` is missing.
- *No Access Analyzer finding yet* → findings can take a few minutes; click **Refresh**.
- *CloudTrail record not found* → Event history is per Region. IAM events usually appear in **US East (N. Virginia)**.
</details>

<details><summary>🧠 Check your understanding</summary>

1. **Two halves of role assumption?** The **trust policy** (who may assume) **and** the caller's **identity policy** (`sts:AssumeRole` on that role). Both are required, except that a trust policy naming a specific user ARN is enough on its own within the same account.
2. **Why roles over access keys?** Role credentials are temporary (minutes to hours), rotate automatically, and are never stored in code.
3. **Boundary vs SCP?** A boundary caps a single user or role. An SCP caps every principal in an account or OU. Neither one *grants* anything.
4. **Why `AWSDenyAll` before deleting the key?** It is instant, reversible, and stops *all* access paths (including the console) while you investigate. You keep evidence and avoid breaking things blindly.
</details>

🧹 **Cleanup:**
- Delete `app-tester`, `lab-delegated-admin`, `lab-external-audit-role` and the `AWSRevokeOlderSessions` inline policy (optional).
- **Keep** `lab-ec2-ssm-role`, `lab-flowlogs-role`, `lab-support-role`, `lab-dev-boundary` and the Access Analyzer.

🎤 **Interview takeaway:** *"Workloads and humans use roles with short-lived credentials. Trust policies decide **who** can assume, identity policies decide **what**, and boundaries cap delegation. For a leaked key I deactivate it, deny-all the principal, investigate CloudTrail by key ID, hunt for persistence, then rotate and write a postmortem."*

---

<a id="task-3"></a>
## Task 3 — Build a 3-Tier VPC and Prove Every Network Control

**Level:** 🟡→🔴 · **Time:** 3 h · **💲 Cost:** ⚠️ NAT Gateway + its Elastic IP bill **hourly from creation**, plus 2 × small EC2, CloudWatch Logs ingestion, and **~$0.10 per Reachability Analyzer analysis** · **Services:** VPC, EC2, Systems Manager, CloudWatch Logs
**Read first:** [aws_vpc.md Phases 1–4](./aws_vpc.md#phase-2--build-your-first-vpc), [§12 Endpoints](./aws_vpc.md#12-vpc-endpoints-and-privatelink), [Phase 6](./aws_vpc.md#phase-6--observability-and-troubleshooting) · Labs to compare with: [VPC lab Tasks 1–12](./aws_vpc_task.md#task-1)

🏢 **Real-world context:** A typical company network has three tiers. The **public** tier holds load balancers. The **app** tier holds servers with outbound-only internet. The **data** tier has **no** internet path at all. When something can't connect, on-call engineers use Flow Logs and Reachability Analyzer to find out why.

🎯 **Goal:** Build the VPC **by hand** (no wizard, so you see every component). Lock it down with SGs and NACLs, add a free S3 gateway endpoint, then prove the behaviour with live tests, Flow Logs and Reachability Analyzer.

### 🗺️ IP plan (Region with AZs `a` and `b`)

```
lab-vpc  10.10.0.0/16
│
├── Public tier  ──► route 0.0.0.0/0 → Internet Gateway
│     lab-public-a   10.10.0.0/24    (AZ a)   ← NAT Gateway lives here
│     lab-public-b   10.10.1.0/24    (AZ b)
│
├── App tier     ──► route 0.0.0.0/0 → NAT Gateway   (outbound only)
│     lab-app-a      10.10.10.0/24   (AZ a)
│     lab-app-b      10.10.11.0/24   (AZ b)
│
└── Data tier    ──► local routes only               (no internet at all)
      lab-data-a     10.10.20.0/24   (AZ a)
      lab-data-b     10.10.21.0/24   (AZ b)
```

> 🧮 **Warm-up (paper, 2 min):** How many usable IPs does a `/24` subnet have in AWS? Which 5 addresses does AWS reserve? *(Answer: 251; the network address, the VPC router (.1), DNS (.2), a reserved address (.3), and the last address.)*

### 🖥️ Part A — VPC, subnets, Internet Gateway

1. **VPC** console → **Your VPCs** → **Create VPC** → **VPC only** → name `lab-vpc`, IPv4 CIDR `10.10.0.0/16`, no IPv6 → Create.
2. Select `lab-vpc` → **Actions → Edit VPC settings** → tick **Enable DNS hostnames** (DNS resolution is already on) → Save. *(Required for interface endpoints, EFS DNS names and Session Manager.)*
3. **Subnets** → **Create subnet** → VPC `lab-vpc` → add all **six** subnets from the IP plan, choosing the correct AZ for each → Create.
4. **Internet gateways** → **Create** `lab-igw` → **Actions → Attach to VPC** → `lab-vpc`.

### 🖥️ Part B — NAT Gateway and route tables

5. **NAT gateways** → **Create NAT gateway** → name `lab-nat-a`, subnet **`lab-public-a`**, connectivity **Public**, **Allocate Elastic IP** → Create. *(If your console offers an availability mode choice, keep **Zonal** for this task; [aws_vpc.md §9](./aws_vpc.md#phase-3--private-subnets-and-egress) explains the newer Regional NAT Gateway.)*
6. **Route tables** → create three route tables in `lab-vpc`, then edit their routes and subnet associations:

   | Route table | Routes (besides `10.10.0.0/16 → local`) | Associated subnets |
   |---|---|---|
   | `lab-rt-public` | `0.0.0.0/0 → lab-igw` | `lab-public-a`, `lab-public-b` |
   | `lab-rt-app` | `0.0.0.0/0 → lab-nat-a` | `lab-app-a`, `lab-app-b` |
   | `lab-rt-data` | *none* | `lab-data-a`, `lab-data-b` |

7. **Endpoints** → **Create endpoint** → name `lab-s3-gw`, type **AWS services** → search `s3` → choose the one with type **Gateway** → VPC `lab-vpc` → route tables **`lab-rt-app` and `lab-rt-data`** → policy **Full access** → Create. Open `lab-rt-app` again: a new route with a **prefix list** (`pl-…`) → `vpce-…` appeared. *Gateway endpoints are free.*
8. **Your VPCs** → `lab-vpc` → **Resource map** tab. Trace each subnet → route table → target. This is your network diagram; screenshot it for your notes.

### 🖥️ Part C — Security groups (stateful, allow-only)

9. **Security groups** → create these in `lab-vpc`. Remember: **no SSH anywhere**.

   | SG | Inbound rules | Purpose |
   |---|---|---|
   | `lab-sg-alb` | HTTP 80 from `0.0.0.0/0` | Load balancer (used in Task 5) |
   | `lab-sg-app` | HTTP 80 from **source = `lab-sg-alb`** | App servers accept traffic only from the ALB |
   | `lab-sg-data` | **All ICMP – IPv4** from **source = `lab-sg-app`**; **Custom TCP 5432** from **source = `lab-sg-app`** | Database tier (5432 = PostgreSQL) |

   > 💡 Using a **security group as the source** (instead of a CIDR) means *"any ENI that has that SG"*. It keeps working when instances scale or their IPs change.

### 🖥️ Part D — Custom NACL for the data tier (stateless, ordered, allow + deny)

10. **Network ACLs** → **Create network ACL** `lab-nacl-data` in `lab-vpc`. A new custom NACL **denies everything** until you add rules.
11. **Inbound rules → Edit:**
    - `100` · All ICMP – IPv4 · source `10.10.10.0/23` · **Allow**
    - `110` · Custom TCP · port `5432` · source `10.10.10.0/23` · **Allow**
12. **Outbound rules → Edit:**
    - `100` · All ICMP – IPv4 · destination `10.10.10.0/23` · **Allow**
    - `110` · Custom TCP · ports `1024-65535` · destination `10.10.10.0/23` · **Allow** *(the **ephemeral-port** return traffic)*
13. **Subnet associations → Edit** → select `lab-data-a` and `lab-data-b` → Save.
    > 🧮 `10.10.10.0/23` = `10.10.10.0`–`10.10.11.255`, which covers exactly both app subnets.

### 🖥️ Part E — Test instances and live proof

14. **EC2 → Launch instances** (two times):

    | Name | Subnet | Auto-assign public IP | SG | IAM instance profile |
    |---|---|---|---|---|
    | `lab-app-test` | `lab-app-a` | **Disable** | `lab-sg-app` | `lab-ec2-ssm-role` (Advanced details) |
    | `lab-data-test` | `lab-data-a` | **Disable** | `lab-sg-data` | none |

    Both use AL2023, `t3.micro`, and **Proceed without a key pair**. Note `lab-data-test`'s **private IP**.
15. Wait about 3 minutes. Select `lab-app-test` → **Connect** → **Session Manager** tab → **Connect**. A browser terminal opens with no SSH, no key and no open port. *(It reaches the SSM service through the NAT Gateway.)*
16. Run these tests in the session:

    ```bash
    curl -s https://checkip.amazonaws.com        # prints the NAT Gateway's Elastic IP → outbound via NAT ✅
    curl -sI https://aws.amazon.com | head -1    # HTTP/2 200 → internet egress works ✅
    ping -c 3 <DATA_PRIVATE_IP>                  # replies ✅ (SG + NACL both allow ICMP)
    curl -m 3 http://<DATA_PRIVATE_IP>:8080      # times out ❌ (port not allowed → generates a REJECT)
    ```

### 🖥️ Part F — Flow Logs + CloudWatch Logs Insights

17. **CloudWatch** → **Log groups** → **Create log group** `/vpc/lab-vpc/flowlogs` → retention **3 days**.
18. **VPC** → `lab-vpc` → **Flow logs** tab → **Create flow log** → filter **All**, max aggregation **1 minute**, destination **CloudWatch Logs**, log group `/vpc/lab-vpc/flowlogs`, IAM role **`lab-flowlogs-role`** (from Task 2) → Create.
19. Re-run the two `ping`/`curl :8080` commands from step 16 a few times. Wait 5–10 minutes.
20. **CloudWatch → Logs Insights** → select the log group → run:

    ```
    fields @timestamp, srcAddr, dstAddr, dstPort, protocol, action
    | filter action = "REJECT" and dstAddr = "<DATA_PRIVATE_IP>"
    | sort @timestamp desc
    | limit 20
    ```

    You should see your `:8080` attempts with `action = REJECT`. Change the filter to `action = "ACCEPT"` to see the ICMP pings (protocol `1`).

### 🧪 Part G — Break-it experiments (predict first, then test with `ping`)

| # | Break | Prediction | Result & lesson |
|---|---|---|---|
| G1 | In `lab-nacl-data` add **inbound rule `90` DENY All ICMP from `10.10.10.0/24`** | ? | Ping fails, even though the SG allows it. **NACL rules are evaluated lowest number first, and the subnet boundary is checked before the SG.** Delete rule 90. |
| G2 | Delete **outbound** rule `100` (ICMP) from `lab-nacl-data` | ? | Ping fails. **NACLs are stateless**, so replies need their own outbound rule. Restore it. |
| G3 | Delete **all outbound rules** from `lab-sg-data` | ? | Ping **still works**. **SGs are stateful**, so replies to allowed inbound traffic are always permitted. Restore the default outbound rule. |
| G4 | Remove the ICMP inbound rule from `lab-sg-data` | ? | Ping fails, and Flow Logs show **REJECT**. Restore it. |
| G5 | Remove the `0.0.0.0/0 → NAT` route from `lab-rt-app` | ? | `curl https://aws.amazon.com` hangs. The Session Manager session may drop too, because SSM itself uses the NAT. Restore the route. |

### 🖥️ Part H — Reachability Analyzer (configuration analysis, no packets sent)

21. **VPC → Reachability Analyzer → Create and analyze path:**
    - Path 1: source **`lab-app-test`** → destination **`lab-data-test`**, protocol **TCP**, port **5432** → expect **Reachable**. Open the hop-by-hop path (ENI → SG → NACL → route table → NACL → SG → ENI).
    - Path 2: same, port **22** → expect **Not reachable**. Read the explanation: it names the **blocking component**.
    - Path 3: source **`lab-data-test`** → destination **`lab-igw`** → expect **Not reachable** (no route). This proves the data tier is isolated.

### 🖥️ Part I (stretch, optional) — VPC Peering and the overlap rule

22. Create a VPC `lab-peer-vpc` `10.20.0.0/16` with one subnet `10.20.1.0/24`. **Peering connections → Create** (requester `lab-vpc`, accepter `lab-peer-vpc`) → **Actions → Accept**. Add `10.20.0.0/16 → pcx-…` to `lab-rt-app`, and `10.10.0.0/16 → pcx-…` to the peer VPC's main route table. Verify with Reachability Analyzer or a small instance.
23. Create `lab-overlap-vpc` with **`10.10.0.0/16`** and try to peer it with `lab-vpc`. The request ends in a **Failed** state: overlapping CIDRs can never be peered. Plan your IP space early.
24. *Read only:* [VPC lab Task 13 (Transit Gateway)](./aws_vpc_task.md#task-13) shows the hub-and-spoke alternative. Peering is **not transitive**; a TGW is.

### ✅ Success criteria

- [ ] Resource map shows 6 subnets, 3 route tables, an IGW, a NAT GW and an S3 gateway endpoint
- [ ] `lab-app-test` reaches the internet through the NAT; `lab-data-test` has no internet path
- [ ] You completed all five G-experiments and can explain each result
- [ ] Logs Insights shows your REJECTed `:8080` probes
- [ ] Reachability Analyzer: 5432 reachable, 22 not reachable, data → IGW not reachable

<details><summary>💡 Hints</summary>

- *Session Manager "Connect" is greyed out* → the instance needs (1) the instance profile, (2) a path to SSM (the NAT route), and (3) a few minutes to register. Check **Systems Manager → Fleet Manager**. If you attached the role after launch, reboot the instance.
- *No Flow Log records* → wait up to 10 minutes, and check that the flow log status is **Active** and the role is `lab-flowlogs-role`.
- *The NAT Gateway is "Failed"* → it must be in a **public** subnet whose route table points to the IGW.
</details>

<details><summary>🧠 Check your understanding</summary>

1. **What makes a subnet "public"?** Only its **route table**: a `0.0.0.0/0 → IGW` route. A public IP alone is not enough.
2. **Why does the NAT Gateway live in a public subnet but serve private ones?** It needs the IGW route to reach the internet. Private subnets point their default route at it.
3. **SG vs NACL in one line?** An SG is a stateful, allow-only filter on an instance/ENI. A NACL is a stateless, ordered allow/deny filter on a subnet.
4. **Why is the S3 gateway endpoint a cost win?** S3 traffic bypasses the NAT, so there are no NAT data-processing charges, and the endpoint itself is free.
</details>

🧹 **Cleanup:**
- **Terminate** `lab-app-test` and `lab-data-test`.
- **Keep** `lab-vpc`, the subnets, route tables, SGs, NACL, S3 endpoint and the flow log for Tasks 4–5.
- If you will **pause for more than a few hours**: delete `lab-nat-a`, release its Elastic IP, and recreate both before Task 4 (then update `lab-rt-app`'s default route).
- Delete any stretch VPCs and peering connections.

🎤 **Interview takeaway:** *"Public vs private is decided by the route table. SGs are stateful allow-lists on ENIs, NACLs are stateless ordered rules on subnets. I troubleshoot with Reachability Analyzer for configuration and Flow Logs for real traffic."*

---

<a id="task-4"></a>
## Task 4 — EC2 Compute & Storage Deep Dive

**Level:** 🟡→🔴 · **Time:** 3 h · **💲 Cost:** 2 × `t3.micro`, a few GiB of EBS + snapshots, EFS (pennies), plus NAT Gateway hours · **Services:** EC2, EBS, EFS, AMIs, IAM, Systems Manager
**Read first:** [aws_ec2.md Phases 1–3](./aws_ec2.md#phase-1--ec2-foundations-beginner) · Labs to compare with: [EC2 lab Levels 1–2](./aws_ec2_tasks.md#level-1--beginner)

🏢 **Real-world context:** EC2 engineers launch hardened instances, give them roles instead of keys, manage disks (attach, grow, snapshot, encrypt, move across AZs), share files across servers, and capture everything in a **golden AMI** for auto-scaling.

🎯 **Goal:**
- Launch two hardened web servers (IMDSv2, role, no SSH) in the private app tier.
- Prove the role through IMDS.
- Use **ABAC** tags to control who can start or stop them.
- Work through the full **EBS** lifecycle and share files with **EFS**.
- Bake a **golden AMI** for Task 5.

### 🖥️ Part A — Account-level storage default

1. **EC2** console → right-hand panel **Account attributes** → **Data protection and security** → **EBS encryption** → **Manage** → tick **Enable** (default key `aws/ebs`) → Update. From now on **every new volume and snapshot in this Region is encrypted**.

### 🖥️ Part B — Launch two hardened web servers

2. **Launch instances** → name `lab-web-1` → tags (**Add additional tags**): `Project=alpha`, `Environment=lab`, `Owner=<you>`.
3. AMI **Amazon Linux 2023** · type `t3.micro` · key pair **Proceed without a key pair**.
4. **Network settings → Edit:** VPC `lab-vpc`, subnet **`lab-app-a`**, auto-assign public IP **Disable**, existing SG **`lab-sg-app`**.
5. **Storage:** 8 GiB **gp3** (the encryption flag shows *Encrypted* because of Part A).
6. **Advanced details:**
   - IAM instance profile **`lab-ec2-ssm-role`**
   - **Metadata version: V2 only (token required)**
   - **Metadata response hop limit: 1** (no containers yet)
   - **User data:**

   ```bash
   #!/bin/bash
   dnf install -y httpd
   TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
   ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
   AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
   echo "<h1>Hello from $ID in $AZ</h1>" > /var/www/html/index.html
   systemctl enable --now httpd
   ```

7. Launch. Repeat for **`lab-web-2`** in **`lab-app-b`** with tag **`Project=beta`** (everything else the same).
8. While they boot, open `lab-web-1` → **Status and alarms** tab (the *system* check covers AWS hardware; the *instance* check covers your OS). Then **Actions → Monitor and troubleshoot → Get system log** and find the `cloud-init` lines that ran your user data.

### 🖥️ Part C — Look inside: IMDSv2 and the instance role

9. Connect to `lab-web-1` with **Session Manager** and run:

   ```bash
   curl -s localhost                                    # your page → user data worked
   TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
   curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/lab-ec2-ssm-role; echo
   #   → JSON with AccessKeyId "ASIA…", SecretAccessKey, Token, Expiration: temporary credentials, rotated automatically
   curl -s -o /dev/null -w "%{http_code}\n" http://169.254.169.254/latest/meta-data/instance-id
   #   → 401: IMDSv1 (no token) is blocked, which defeats most SSRF credential theft
   ```

10. **🔧 Necessary CLI** (there is no console way to act *as the instance role*). Still in the session:

    ```bash
    aws s3 ls s3://<BUCKET>/dev/ --region <REGION>                                   # ✅ allowed by lab-read-lab-bucket
    echo hi > /tmp/t.txt; aws s3 cp /tmp/t.txt s3://<BUCKET>/dev/ --region <REGION> # ❌ AccessDenied: role is read-only
    ```

    No credentials file exists anywhere on the instance. The CLI found the role credentials through IMDS using the **credential provider chain**.

### 🖥️ Part D — ABAC: tags decide who can start or stop instances

11. IAM → Users → `dev-alice` → **Tags** → add `Project=alpha`.
12. Add an inline policy `lab-abac-ec2` to `dev-alice`:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        { "Sid": "ViewEC2", "Effect": "Allow", "Action": "ec2:Describe*", "Resource": "*" },
        {
          "Sid": "OperateOnlyMyProject",
          "Effect": "Allow",
          "Action": ["ec2:StartInstances", "ec2:StopInstances", "ec2:RebootInstances"],
          "Resource": "arn:aws:ec2:*:*:instance/*",
          "Condition": { "StringEquals": { "aws:ResourceTag/Project": "${aws:PrincipalTag/Project}" } }
        }
      ]
    }
    ```

13. As Alice (with MFA): **Reboot** `lab-web-1` ✅ (tag `alpha` = her tag). **Reboot** `lab-web-2` ❌ (`beta`).
14. Think it through: Alice has **no** `ec2:CreateTags`. Why is that critical for ABAC to stay secure? *(Otherwise she could re-tag `lab-web-2` to `alpha`.)*

### 🖥️ Part E — EBS lifecycle: create → attach → format → persist → grow

15. **Elastic Block Store → Volumes → Create volume:** `gp3`, **2 GiB**, AZ = **the AZ of `lab-web-1`** (volumes are AZ-scoped), tag `Name=lab-data-vol` → Create.
16. Select it → **Actions → Attach volume** → instance `lab-web-1`, device `/dev/sdf` → Attach.
17. In `lab-web-1`'s session:

    ```bash
    lsblk                                         # new disk appears as nvme1n1 (Nitro renames /dev/sdf)
    sudo mkfs -t xfs /dev/nvme1n1
    sudo mkdir -p /data && sudo mount /dev/nvme1n1 /data
    echo "written on $(hostname) at $(date)" | sudo tee /data/proof.txt
    UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
    echo "UUID=$UUID /data xfs defaults,nofail 0 2" | sudo tee -a /etc/fstab   # persist using UUID, not device name
    sudo umount /data && sudo mount -a && cat /data/proof.txt                  # proves fstab is correct
    ```

18. **Grow it online:** Console → volume → **Actions → Modify volume** → size **3 GiB** → Modify. When the state shows *optimizing* or *completed*:

    ```bash
    lsblk                      # disk now 3G, filesystem still 2G
    sudo xfs_growfs -d /data
    df -h /data                # ~3G, with no downtime
    ```

### 🖥️ Part F — Snapshots: move data across AZs and retrofit encryption

19. Volume → **Actions → Create snapshot** → description `lab-data-snap-1` → Create. Wait for **Completed**.
20. **Snapshots** → select it → **Actions → Create volume from snapshot** → AZ = **`lab-web-2`'s AZ** → Create → attach to `lab-web-2` as `/dev/sdf`.
21. In `lab-web-2`'s session: `lsblk`, then `sudo mkdir -p /data && sudo mount /dev/nvme1n1 /data && cat /data/proof.txt`. The file written in **another AZ** is there. **Snapshots are Regional; volumes are zonal.**
22. **Encryption retrofit (concept drill):** You can't encrypt an existing unencrypted volume in place. The path is **snapshot → Copy snapshot with "Encrypt this snapshot" → create volume → swap**. Open your snapshot → **Actions → Copy snapshot** and look at the encryption and destination-Region options. *(Copying to another Region is also your basic **DR** move.)* Cancel, or copy if you want to practise.

### 🖥️ Part G — EFS: shared storage for many instances

23. **Security groups:** create `lab-sg-efs` in `lab-vpc` with inbound **NFS (2049)** from source **`lab-sg-app`**.
24. **EFS → Create file system → Customize:** name `lab-efs`, **Regional**, automatic backups **off** (lab), encryption **on** → Next → VPC `lab-vpc`. For mount targets, choose **`lab-app-a`** and **`lab-app-b`**, each with SG **`lab-sg-efs`** (remove the default SG) → Create. Note the file system ID as `<EFS_ID>`.
25. On **both** instances:

    ```bash
    sudo dnf install -y amazon-efs-utils
    sudo mkdir -p /shared && sudo mount -t efs -o tls <EFS_ID>:/ /shared
    echo "hello from $(hostname)" | sudo tee -a /shared/log.txt
    cat /shared/log.txt        # run on the other instance: it sees both lines
    ```

    **EBS** = one instance, one AZ, block storage. **EFS** = many instances, many AZs, a shared POSIX file system.

### 🖥️ Part H — Bake the golden AMI (used in Task 5)

26. On `lab-web-1`, clean up first so the image is generic:

    ```bash
    sudo umount /shared /data
    sudo sed -i '\| /data |d' /etc/fstab      # remove the /data entry
    ```

    Then in the console, **detach** `lab-data-vol` from `lab-web-1`.
27. `lab-web-1` → **Actions → Image and templates → Create image** → name **`lab-web-ami-v1`**, description *"AL2023 + httpd + amazon-efs-utils"* → make sure **only the root volume** is listed → Create image. Wait for **Available** under **AMIs**.
28. Look at **Snapshots**: the AMI is backed by an EBS snapshot. *Deleting an AMI is two steps: deregister, then delete its snapshot.*

### 🧪 Part I — Lifecycle and ENI experiments

| # | Action | Observe |
|---|---|---|
| I1 | **Stop** then **Start** `lab-web-2` | Same instance ID and private IP; RAM is lost. A public IP (if it had one) would **change**; that's what Elastic IPs fix. EBS data survives. |
| I2 | **Reboot** `lab-web-2` | Nothing changes except uptime. |
| I3 | **Network interfaces → Create** an ENI in `lab-app-a` (SG `lab-sg-app`) → **Attach** to `lab-web-1` | The instance now has a 2nd private IP. **Detach** it and attach it elsewhere: the IP moves with the ENI (the failover pattern from [aws_ec2.md §2.4](./aws_ec2.md#phase-2--networking--security-intermediate)). Delete it afterwards. |
| I4 | Instance → **Actions → Instance settings → Change termination protection** → enable → try **Terminate** | Termination is blocked. Disable it again. |
| I5 | *(Read only)* Placement groups (cluster/spread/partition), hibernate, instance store | Know when to use each ([aws_ec2.md Phase 2–3](./aws_ec2.md#phase-3--storage-deep-dive-intermediate)). |

### ✅ Success criteria

- [ ] Both servers run with IMDSv2 required, an instance role, no key pair, no public IP
- [ ] You showed temporary role credentials via IMDS, IMDSv1 → 401, and S3 read ✅ / write ❌
- [ ] Alice can reboot only the instance whose `Project` tag matches hers
- [ ] An EBS volume was formatted, persisted in `fstab`, grown online, snapshotted and restored in a **different AZ**
- [ ] Both instances share files through EFS
- [ ] `lab-web-ami-v1` is **Available**

<details><summary>💡 Hints</summary>

- *`mount -t efs` hangs* → `lab-sg-efs` must allow 2049 **from `lab-sg-app`**, the instance must have `lab-sg-app`, and VPC **DNS hostnames** must be enabled.
- *The volume can't be attached* → it's in a different AZ than the instance.
- *`mkfs` on the restored volume?* → **never** run it on a restored volume; it already holds a filesystem. Just mount it.
- *The page shows the old instance ID after you launch from the AMI* → expected. User data ran once at the original build. Task 5 fixes this with launch-template user data.
</details>

<details><summary>🧠 Check your understanding</summary>

1. **Why IMDSv2?** Session tokens via `PUT` plus hop limit 1 stop SSRF bugs and forwarded requests from stealing role credentials.
2. **gp3 vs gp2?** gp3 has a baseline of 3,000 IOPS and 125 MB/s regardless of size, you can tune IOPS and throughput separately, and it is cheaper per GB. gp2 performance scales with size.
3. **How do you move an EBS volume to another AZ, or Region?** Snapshot → create volume in the target AZ. For another Region: **copy snapshot** to that Region first.
4. **Golden AMI vs user data?** An AMI bakes slow, stable things (packages) for fast, consistent boots. User data handles per-instance, per-boot things (IDs, config).
</details>

🧹 **Cleanup:**
- **Terminate** `lab-web-1` and `lab-web-2`.
- Delete `lab-data-vol`, the restored volume, `lab-data-snap-1`, **`lab-efs`** and `lab-sg-efs`.
- Remove Alice's `lab-abac-ec2` policy and her tag (optional).
- **Keep** `lab-web-ami-v1` (and its snapshot) and the VPC for Task 5.
- Leave EBS default encryption **on**.

🎤 **Interview takeaway:** *"I launch EC2 with no SSH keys, an instance role, IMDSv2 and encrypted gp3. I manage disks with Elastic Volumes and snapshots (zonal volumes, Regional snapshots), use EFS for shared files, and bake golden AMIs so scaling is fast and consistent."*

---

<a id="task-5"></a>
## Task 5 — High Availability, Auto Scaling, Monitoring & Cost

**Level:** 🔴 · **Time:** 3 h · **💲 Cost:** ⚠️ ALB (hourly + LCU), 2–4 × `t3.micro`, NAT Gateway hours, small CloudWatch charges (detailed monitoring, alarms, dashboard) · **Services:** EC2 Launch Templates, ELB (ALB), Auto Scaling, CloudWatch, SNS, Systems Manager Run Command, Billing/Cost Explorer
**Read first:** [aws_ec2.md Phase 4](./aws_ec2.md#phase-4--scalability--high-availability-intermediate--advanced), [Phase 5](./aws_ec2.md#phase-5--purchasing-options--cost-optimization-advanced), [Phase 6](./aws_ec2.md#phase-6--operations-monitoring--automation-advanced) · Labs to compare with: [EC2 lab Level 3](./aws_ec2_tasks.md#level-3--advanced) (A9, A15, A17–A19)

🏢 **Real-world context:** Production web tiers are **self-healing** (failed instances are replaced automatically), **elastic** (they scale with load), **observable** (alarms page someone before users notice) and **deployable without downtime**. Every engineer should be able to build this from memory.

🎯 **Goal:** Put your golden AMI behind an internet-facing **ALB** with an **ASG** across 2 AZs in the **private** app tier. Then prove self-healing, scale-out under load, alerting by email, a zero-downtime rolling deployment, and basic cost controls.

```
                Internet
                   │  HTTP 80
        ┌──────────▼──────────┐
        │  lab-web-alb        │  lab-sg-alb (80 from 0.0.0.0/0)
        │  lab-public-a / b   │
        └─────┬─────────┬─────┘
     AZ a     │         │     AZ b
   ┌──────────▼──┐   ┌──▼──────────┐
   │ EC2 (ASG)   │   │ EC2 (ASG)   │  lab-sg-app (80 from lab-sg-alb ONLY)
   │ lab-app-a   │   │ lab-app-b   │  no public IP · IMDSv2 · role · no SSH
   └─────────────┘   └─────────────┘
     lab-web-asg: min 2 / desired 2 / max 4 · target tracking CPU 50%
     egress (patches, SSM) → NAT Gateway · S3 → gateway endpoint
```

### 🖥️ Part A — Launch template

1. **EC2 → Launch templates → Create launch template** → name `lab-web-lt` → tick **Provide guidance to help me set up a template that I can use with EC2 Auto Scaling**.
2. AMI: **My AMIs → `lab-web-ami-v1`** · type `t3.micro` · key pair **Don't include** · Network settings: **don't** pick a subnet; SG **`lab-sg-app`**.
3. **Resource tags:** `Project=lab`, `Owner=<you>`; apply to **Instances** and **Volumes**.
4. **Advanced details:**
   - IAM instance profile `lab-ec2-ssm-role`
   - **Detailed CloudWatch monitoring: Enable** (1-minute metrics, so scaling reacts faster; small cost)
   - **Metadata version: V2 only (token required)**
   - **User data** (rewrites the page on every new instance, so it shows the correct ID):

   ```bash
   #!/bin/bash
   rpm -q httpd || dnf install -y httpd
   TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
   ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
   AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
   echo "<h1 style='color:navy'>v1 &mdash; $ID in $AZ</h1>" > /var/www/html/index.html
   systemctl enable --now httpd
   ```

5. **Create launch template.**

### 🖥️ Part B — Target group and Application Load Balancer

6. **Target groups → Create target group** → type **Instances** → name `lab-web-tg`, HTTP **80**, VPC `lab-vpc`. Health check path `/`; under **Advanced**: healthy threshold **2**, unhealthy threshold **2**, interval **10 s** → Next → **don't register targets** (the ASG will) → Create.
7. **Load balancers → Create → Application Load Balancer** → name `lab-web-alb`, **Internet-facing**, IPv4. VPC `lab-vpc`, mappings: both AZs with **`lab-public-a`** and **`lab-public-b`**. SG: **only `lab-sg-alb`** (remove `default`). Listener **HTTP:80 → forward to `lab-web-tg`** → Create. Copy the **DNS name**.

### 🖥️ Part C — Auto Scaling group

8. **Auto Scaling groups → Create** → name `lab-web-asg` → template `lab-web-lt`, version **Latest** → Next.
9. **Network:** VPC `lab-vpc`, subnets **`lab-app-a`** and **`lab-app-b`** (private!) → Next.
10. **Load balancing:** **Attach to an existing load balancer** → choose `lab-web-tg`. Tick **Turn on Elastic Load Balancing health checks**, grace period **120 s**. In the wizard's **Additional settings / Monitoring** section (it moves between console versions), tick **Enable group metrics collection within CloudWatch** → Next.
11. **Group size:** desired **2**, min **2**, max **4**. **Scaling:** **Target tracking scaling policy**, metric **Average CPU utilization**, target **50**, instance warmup **120 s** → Next.
12. Skip notifications. Tag `Name=lab-web-asg-instance` → **Create Auto Scaling group**.
13. Wait about 3–5 minutes. **Target groups → `lab-web-tg` → Targets**: 2 **healthy** targets in different AZs.
14. Open `http://<ALB-DNS-name>` in a browser and refresh several times. The **instance ID and AZ alternate**. The instances have no public IP and accept port 80 **only** from the ALB's SG.

### 🖥️ Part D — Alerting and a dashboard

15. **SNS → Topics → Create topic** → **Standard** → `lab-alerts` → **Create subscription** → protocol **Email** → your address → **confirm** the email you receive.
16. **CloudWatch → Alarms → Create alarm** → **Select metric** → **ApplicationELB → Per AppELB, per TG Metrics** → `UnHealthyHostCount` for `lab-web-tg` → statistic **Maximum**, period **1 minute** → condition **> 0** for **2 out of 2** datapoints → notify **`lab-alerts`** → name `lab-web-unhealthy-hosts` → Create.
17. **CloudWatch → Dashboards → Create dashboard** `lab-web-dashboard` with line widgets for:
    - `AWS/EC2` **CPUUtilization** by `AutoScalingGroupName`
    - `AWS/ApplicationELB` **RequestCount** and **TargetResponseTime**
    - `HealthyHostCount` per TG
    - `AWS/AutoScaling` **GroupInServiceInstances**
18. Look at **Alarms**: target tracking created **two alarms automatically** (`…AlarmHigh` and `…AlarmLow`). Don't edit them; the ASG manages them.

### 🧪 Part E — Self-healing (predict, break, watch)

19. **Instance failure:** Terminate one ASG instance from the EC2 console. Watch **Auto Scaling group → Activity**: a replacement launches within about a minute or two.
20. **Application failure** (the more realistic case): **Systems Manager → Run Command → Run command** → document **`AWS-RunShellScript`**. Commands: `systemctl stop httpd`. Targets: **Choose instances manually** → pick **one** ASG instance. Untick **Enable an S3 bucket** under Output options → **Run**.
    - Target group: that target goes **unhealthy** in about 20 s.
    - The ALB stops sending traffic to it; the site stays up.
    - The ASG (using ELB health checks) **terminates and replaces** it.
    - Your **email alarm** fires, then returns to OK.
    - 💬 *Why would this NOT self-heal if you had left the ASG on EC2 health checks only?*

### 🧪 Part F — Scale out under load

21. Run Command again → `AWS-RunShellScript`. Targets: **Specify instance tags** → key `aws:autoscaling:groupName`, value `lab-web-asg` (the ASG adds this tag automatically). Commands:

    ```bash
    dnf install -y stress-ng
    nohup stress-ng --cpu 0 --timeout 900s > /dev/null 2>&1 &
    ```

22. Watch the dashboard. CPU goes above 50%, `…AlarmHigh` fires, and **Activity** shows the ASG launching up to 4 instances. After 15 minutes the stress ends, CPU drops, and the ASG scales back **in** to 2 (scale-in is deliberately slower).
    > 💲 `t3` instances default to **unlimited** CPU credits, so a short stress test costs pennies.

### 🖥️ Part G — Zero-downtime rolling deployment (instance refresh)

23. **Launch templates → `lab-web-lt` → Actions → Modify template (Create new version)** → only change the user data line to `<h1 style='color:green'>v2 &mdash; …` → Create version.
24. **ASG → Instance refresh** tab → **Start instance refresh**:
    - If offered, choose **Launch before terminating** (prioritise availability). Otherwise set **minimum healthy percentage 100%**.
    - Keep **Skip matching** on. If offered, tick **Enable auto rollback**.
    - Start.
25. Keep refreshing the ALB URL. You see **v1 and v2 mixed, then only v2**, without a single error page. That's a rolling deployment.

### 🖥️ Part H — Cost hygiene

26. **Billing and Cost Management → Cost allocation tags** → activate `Project` and `Owner` (they appear in reports within about 24 h).
27. **Cost Explorer** → last 7 days, **group by Service**. Find **EC2-Other** (NAT Gateway hours and data, EBS, snapshots) and **Elastic Load Balancing**. Which of today's resources costs the most per hour while idle?
28. **(Optional) Spot mix:** ASG → **Edit** the instance launch options → **Override launch template** → instance types `t3.micro`, `t3a.micro`, `t3.small` → On-Demand **base capacity 1**, On-Demand **% above base 0**, allocation strategy **price-capacity-optimized**, **Capacity rebalancing on** → Update. One instance stays On-Demand; extra capacity runs on Spot (up to ~90% cheaper, but can be interrupted with a 2-minute warning).
29. **(Read)** Savings Plans vs Reserved Instances vs Spot vs On-Demand: be able to choose one for (a) a 24/7 baseline, (b) a nightly batch job, (c) a 2-week experiment.

### ✅ Success criteria

- [ ] ALB DNS serves pages from instances in **two AZs**; instances have no public IPs
- [ ] A terminated instance **and** a stopped `httpd` were both replaced automatically
- [ ] Load raised the ASG above 2 instances, and it later scaled back in
- [ ] You received an alarm email from `lab-alerts`
- [ ] Instance refresh rolled v1 → v2 with no visible downtime
- [ ] Cost allocation tags are activated and you can name your most expensive idle resource

<details><summary>💡 Hints</summary>

- *Targets stay "unhealthy"* → (1) `lab-sg-app` must allow 80 **from `lab-sg-alb`**; (2) `curl localhost` on the instance (Session Manager) should return the page; (3) the health check path must be `/`.
- *ALB DNS times out* → the ALB must be in **public** subnets, and `lab-sg-alb` must allow 80 from `0.0.0.0/0`.
- *Instances keep being replaced in a loop* → the health-check grace period is too short, or user data fails. Check `/var/log/cloud-init-output.log` with Session Manager.
- *Run Command shows no targets for the tag* → the instances need the SSM role and must show as **Online** in Fleet Manager.
</details>

<details><summary>🧠 Check your understanding</summary>

1. **Scalability vs elasticity vs high availability?** Scalability: able to handle more load. Elasticity: capacity adjusts automatically both ways. HA: survives the loss of a component or AZ.
2. **ALB vs NLB vs GWLB?** ALB: HTTP/HTTPS layer 7 with path/host routing. NLB: TCP/UDP layer 4, static IPs, extreme performance. GWLB: inline third-party appliances (firewalls).
3. **Why ELB health checks on the ASG?** EC2 status checks only see a broken VM. ELB health checks see a broken **app**.
4. **Why is target tracking usually better than simple/step scaling?** You declare the goal (CPU 50%) and AWS creates and tunes the alarms. It's like a thermostat.
</details>

🧹 **Cleanup (important: the ALB and NAT bill hourly):**
1. Delete **`lab-web-asg`** (this terminates its instances), then **`lab-web-alb`**, then **`lab-web-tg`**.
2. Delete the alarm `lab-web-unhealthy-hosts`, the dashboard and (optionally) the SNS topic.
3. Delete **`lab-nat-a`**, then **release its Elastic IP**.
4. If you will build the capstone in a **new** VPC (recommended), you can now delete `lab-vpc`. Deleting a VPC from the console removes its subnets, route tables, IGW, SGs and NACLs. **Delete the flow log and the S3 gateway endpoint first.**
5. **Keep** `lab-web-ami-v1` and `lab-web-lt` (optional) for the capstone.

🎤 **Interview takeaway:** *"I put a launch template with a golden AMI behind an ALB, run an ASG across at least 2 AZs in private subnets with ELB health checks and target tracking, alarm to SNS, and ship changes with instance refresh, so the system self-heals, scales and deploys with zero downtime."*

---

<a id="task-6"></a>
## Task 6 — 🏆 Capstone: "ShopSecure" Production-Style Web Platform

**Level:** 🟣 Expert · **Time:** 6–10 h (plan 2–3 sittings) · **💲 Cost:** ⚠️ ALB, 2–4 × EC2, **3 interface VPC endpoints × 2 AZs**, EFS, CloudWatch. Roughly **US$0.15–0.25/hour** in `us-east-1`; check the [Pricing Calculator](https://calculator.aws/) for your Region. Tear down at the end of every sitting you won't continue the same day. · **Services:** everything from Tasks 1–5, plus S3 bucket policies, interface endpoints and AWS Backup
**Read first:** [aws_ec2.md Capstone](./aws_ec2.md#capstone-project), [aws_IAM.md Phase 7](./aws_IAM.md#phase-7--real-world-architectures--use-cases), [IAM lab Task 15](./AWS_IAM_pratical.md#section-e--capstone-scenario-based-interview-simulation), [aws_vpc.md Troubleshooting Playbook](./aws_vpc.md#connectivity-troubleshooting-playbook)

### 🏢 The scenario

> **ShopSecure Ltd** (a fictional retail start-up) needs its product website on AWS by Friday. The CTO's requirements:
>
> 1. "The site must **survive the loss of a server or a whole AZ** without customers noticing."
> 2. "Our servers must **never be reachable from the internet** and must have **no general internet access** (the auditors insist). No SSH keys anywhere."
> 3. "Developers can operate *their project's* servers, but **nothing else**. Auditors can look but not touch. Emergency access must use **MFA** and be **audited**."
> 4. "Site content lives in S3 and may **only be read from inside our network**. Uploaded files must be **shared** across all servers."
> 5. "We want **alerts by email** before customers complain, **backups** of shared data, and a **monthly budget alarm**."
> 6. "Show me it works: a **game day** with real failures, and a **one-page cost estimate**."

You are the cloud engineer. Build it **from scratch in a new VPC**, using **only the AWS Management Console**, then prove every requirement.

### 🗺️ Target architecture

```
                                   Internet
                                      │ HTTP 80
                        ┌─────────────▼─────────────┐
   PUBLIC TIER          │   shop-alb  (shop-sg-alb)  │   shop-public-a 10.50.0.0/24 · shop-public-b 10.50.1.0/24
   rt: 0/0 → IGW        └──────┬─────────────┬──────┘
                    AZ a       │             │       AZ b
                 ┌─────────────▼───┐     ┌───▼─────────────┐
   APP TIER      │ EC2 (shop-asg)  │     │ EC2 (shop-asg)  │   shop-app-a 10.50.10.0/24 · shop-app-b 10.50.11.0/24
   rt: local +   │ shop-sg-app     │     │ shop-sg-app     │   golden AMI · IMDSv2 · role · encrypted gp3
   S3 prefix list│ no public IP    │     │ no public IP    │   NO NAT · NO internet · NO SSH
   (NO 0/0 route)└───┬────────┬────┘     └────┬───────┬────┘
                     │        │ HTTPS 443     │       │
                     │   ┌────▼───────────────▼────┐  │      Interface endpoints (PrivateLink):
                     │   │ ssm · ssmmessages ·     │  │      ssm, ssmmessages, ec2messages
                     │   │ ec2messages (shop-sg-   │  │      → Session Manager + Run Command without NAT
                     │   │ endpoints)              │  │
                     │   └─────────────────────────┘  │      S3 gateway endpoint (free) → shop-assets bucket
                     │ NFS 2049                       │ NFS 2049
                 ┌───▼────────────┐          ┌────────▼───────┐
   DATA TIER     │ EFS mount tgt  │          │ EFS mount tgt  │  shop-data-a 10.50.20.0/24 · shop-data-b 10.50.21.0/24
   rt: local only│ shop-sg-efs    │          │ shop-sg-efs    │  shop-nacl-data (stateless guard)
                 └────────────────┘          └────────────────┘

   Cross-cutting: IAM groups/roles/ABAC/break-glass · S3 bucket policy (aws:SourceVpce) · VPC Flow Logs → CloudWatch Logs
                  CloudWatch alarms → SNS email · dashboard · AWS Backup (EFS) · Budget · Access Analyzer · CloudTrail
```

### 📜 Requirements traceability (every requirement → where it's built → how it's proven)

| ID | Requirement | Built in | Proven by test |
|---|---|---|---|
| R1 | Survives instance or AZ loss | Phase 5 | AT-1, GD-1, GD-2 |
| R2 | No inbound internet to servers; no SSH | Phases 2, 4 | AT-3, AT-4 |
| R3 | No general outbound internet (no NAT) | Phase 2 | AT-5 |
| R4 | Developers operate only `Project=shop` servers | Phase 1 | AT-8 |
| R5 | Auditors read-only, no data access | Phase 1 | AT-9 |
| R6 | Break-glass needs MFA and is audited | Phases 1, 6 | AT-10 |
| R7 | S3 content readable only from inside the VPC | Phase 3 | AT-6 |
| R8 | Shared files across servers; backed up | Phases 3, 6 | AT-2, AT-14 |
| R9 | Encryption at rest everywhere; IMDSv2 | Phases 3, 4 | AT-7 |
| R10 | Alerts by email; dashboard; budget | Phase 6 | AT-13, AT-15 |
| R11 | Zero-downtime deployments | Phase 5 | GD-3 |
| R12 | Least privilege, audited | All | AT-11, AT-12, Phase 9 |

---

### 🧠 Phase 0 — Design on paper first (45 min, no console)

Produce these **before** touching AWS. Interviewers care about this part most.

1. **Architecture diagram**: redraw the one above in your own style (draw.io / Excalidraw / paper).
2. **IP plan**: copy the CIDRs above, and say why you used `/24`s inside a `/16` (room to grow, no overlap with `10.10.0.0/16` from earlier tasks or a typical office network).
3. **Security group matrix**: fill this in yourself first, then compare with Phase 2.

   | From \ To | ALB | App | EFS | Endpoints |
   |---|---|---|---|---|
   | Internet | ? | ? | ? | ? |
   | ALB | – | ? | ? | ? |
   | App | ? | – | ? | ? |

4. **IAM matrix**: who can do what (groups, roles, policies).
5. **Failure-mode list**: for each component, ask *"what if it dies?"*, and write down the answer and the mechanism that handles it.

---

### 🖥️ Phase 1 — Identity & access (IAM)

1. **Groups and users** (reuse `lab-force-mfa` from Task 1):

   | Group | Policies | User (console, MFA) | User tags |
   |---|---|---|---|
   | `shop-admins` | `AdministratorAccess`, `lab-force-mfa` | *(add `lab-admin`)* | – |
   | `shop-developers` | `shop-dev-policy` (below), `lab-force-mfa` | `shop-dev-carol` | `Project=shop` |
   | `shop-auditors` | `SecurityAudit`, `ViewOnlyAccess`, `lab-force-mfa` | `shop-auditor-dan` | – |

2. **`shop-dev-policy`**: ABAC for EC2 and Session Manager, plus visibility and break-glass permission:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "Visibility",
         "Effect": "Allow",
         "Action": [
           "ec2:Describe*",
           "autoscaling:Describe*",
           "elasticloadbalancing:Describe*",
           "cloudwatch:Describe*",
           "cloudwatch:Get*",
           "cloudwatch:List*",
           "ssm:DescribeInstanceInformation",
           "ssm:DescribeInstanceProperties",
           "ssm:DescribeSessions",
           "ssm:GetConnectionStatus"
         ],
         "Resource": "*"
       },
       {
         "Sid": "OperateOwnProjectInstances",
         "Effect": "Allow",
         "Action": ["ec2:StartInstances", "ec2:StopInstances", "ec2:RebootInstances"],
         "Resource": "arn:aws:ec2:*:*:instance/*",
         "Condition": { "StringEquals": { "aws:ResourceTag/Project": "${aws:PrincipalTag/Project}" } }
       },
       {
         "Sid": "ShellOnlyOnOwnProjectInstances",
         "Effect": "Allow",
         "Action": "ssm:StartSession",
         "Resource": "arn:aws:ec2:*:*:instance/*",
         "Condition": { "StringEquals": { "ssm:resourceTag/Project": "${aws:PrincipalTag/Project}" } }
       },
       {
         "Sid": "SessionManagerShellDocument",
         "Effect": "Allow",
         "Action": "ssm:StartSession",
         "Resource": "arn:aws:ssm:*:*:document/SSM-SessionManagerRunShell"
       },
       {
         "Sid": "ManageOwnSessions",
         "Effect": "Allow",
         "Action": ["ssm:TerminateSession", "ssm:ResumeSession"],
         "Resource": [
           "arn:aws:ssm:*:*:session/${aws:username}-*",
           "arn:aws:ssm:*:*:session/${aws:userid}-*"
         ]
       },
       {
         "Sid": "MayRequestBreakGlass",
         "Effect": "Allow",
         "Action": "sts:AssumeRole",
         "Resource": "arn:aws:iam::<ACCOUNT_ID>:role/shop-breakglass"
       }
     ]
   }
   ```

3. **Instance role `shop-web-ec2-role`** (trusted entity EC2): `AmazonSSMManagedInstanceCore` + inline `shop-read-site-content`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::shop-assets-<SUFFIX>/site/*" }
     ]
   }
   ```

4. **Break-glass role `shop-breakglass`**: custom trust policy (MFA required, MFA used within the last hour), permissions `PowerUserAccess` (emergency ops, but no IAM changes), **maximum session duration 1 hour**, tag `BreakGlass=true`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "AWS": "arn:aws:iam::<ACCOUNT_ID>:root" },
         "Action": "sts:AssumeRole",
         "Condition": {
           "Bool": { "aws:MultiFactorAuthPresent": "true" },
           "NumericLessThan": { "aws:MultiFactorAuthAge": "3600" }
         }
       }
     ]
   }
   ```

5. **Flow-logs role**: reuse `lab-flowlogs-role` from Task 2.

### 🖥️ Phase 2 — Network (no NAT Gateway at all)

6. **VPC** `shop-vpc` `10.50.0.0/16` → enable **DNS hostnames**. Create the **six subnets** from the diagram (2 AZs × public/app/data).
7. **IGW** `shop-igw` → attach. **Route tables:**

   | Route table | Routes | Subnets |
   |---|---|---|
   | `shop-rt-public` | `0.0.0.0/0 → shop-igw` | both public |
   | `shop-rt-app` | **local only** (the S3 prefix-list route is added by the endpoint in step 9) | both app |
   | `shop-rt-data` | local only | both data |

8. **Security groups** (the answer to your Phase 0 matrix):

   | SG | Inbound | Notes |
   |---|---|---|
   | `shop-sg-alb` | TCP 80 from `0.0.0.0/0` | Internet → ALB only |
   | `shop-sg-app` | TCP 80 from **`shop-sg-alb`** | ALB → app only |
   | `shop-sg-efs` | TCP 2049 from **`shop-sg-app`** | App → EFS only |
   | `shop-sg-endpoints` | TCP 443 from **`shop-sg-app`** | App → AWS APIs via PrivateLink |

9. **Endpoints:**
   - **Gateway**: S3 → route table **`shop-rt-app`** → name `shop-s3-gw`. Note its ID as **`<VPCE_ID>`**.
   - **Interface** ×3: `com.amazonaws.<REGION>.ssm`, `…ssmmessages`, `…ec2messages` → subnets **`shop-app-a` and `shop-app-b`** → SG **`shop-sg-endpoints`** → **Enable private DNS name ✅** → policy Full access.
   > 💲 *Trade-off to note in your design doc:* placing interface endpoints in **one** AZ halves their cost, but Session Manager then depends on that AZ.
10. **NACL `shop-nacl-data`** → associate with both data subnets:
    - Inbound: `100` TCP **2049** from `10.50.10.0/23` **Allow**.
    - Outbound: `100` TCP **1024–65535** to `10.50.10.0/23` **Allow**.
    - Everything else is denied by the default `*` rule.
11. **Flow Logs** on `shop-vpc`: All, 1-minute interval, log group `/vpc/shop-vpc/flowlogs` (retention 7 days), role `lab-flowlogs-role`.
12. Open the **Resource map** and compare it with your Phase 0 diagram. Fix any differences now.

### 🖥️ Phase 3 — Data & storage

13. **S3** → bucket `shop-assets-<SUFFIX>`: block all public access, **versioning on**, SSE-S3, tag `Project=shop`. Create the folder `site/` and upload this as **`site/index.html`**:

    ```html
    <!doctype html>
    <html>
      <head><meta charset="utf-8"><title>ShopSecure</title></head>
      <body style="font-family:sans-serif">
        <h1>ShopSecure</h1>
        <p>Served by <b>{{ID}}</b> in <b>{{AZ}}</b></p>
        <p><a href="/shared/boot.log">Fleet boot log (stored on shared EFS)</a></p>
      </body>
    </html>
    ```

14. Bucket → **Permissions → Bucket policy** → Edit (replace `<SUFFIX>` and `<VPCE_ID>`):

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "DenySiteReadsFromOutsideTheVpc",
          "Effect": "Deny",
          "Principal": "*",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::shop-assets-<SUFFIX>/site/*",
          "Condition": { "StringNotEquals": { "aws:SourceVpce": "<VPCE_ID>" } }
        },
        {
          "Sid": "DenyInsecureTransport",
          "Effect": "Deny",
          "Principal": "*",
          "Action": "s3:*",
          "Resource": ["arn:aws:s3:::shop-assets-<SUFFIX>", "arn:aws:s3:::shop-assets-<SUFFIX>/*"],
          "Condition": { "Bool": { "aws:SecureTransport": "false" } }
        }
      ]
    }
    ```

    > 🔐 This is a **resource-based policy** with explicit Deny. It overrides even `AdministratorAccess`, which you will prove in AT-6. Admins can still **edit** the policy, which is your recovery path.

15. **EFS** `shop-efs`: Regional, **encryption on**, **automatic backups ON** (creates an AWS Backup plan for you), tag `Project=shop`. Mount targets go in **`shop-data-a` and `shop-data-b`** with SG **`shop-sg-efs`** only. Note **`<EFS_ID>`**.

### 🖥️ Phase 4 — Compute: golden AMI + launch template

16. **Golden AMI:** Reuse **`lab-web-ami-v1`** from Task 4 (it already has `httpd`, `amazon-efs-utils` and the AWS CLI). *Don't have it?* Launch a temporary AL2023 instance in **`shop-public-a`** with a **public IP**, `shop-web-ec2-role` and an SG with **no inbound rules**. Session Manager works over the IGW. Run `sudo dnf install -y httpd amazon-efs-utils`, create the image **`shop-web-ami-v1`**, then **terminate** the temporary instance.
    > Why bake packages in? The app tier has **no internet**, so `dnf install` at boot would fail. Golden AMIs make boots fast **and** independent of the internet.
17. **Launch template `shop-web-lt`:**
    - Golden AMI · `t3.micro` · no key pair · SG `shop-sg-app` · instance profile `shop-web-ec2-role`
    - **IMDSv2 required** · detailed monitoring on
    - Root volume **gp3, encrypted**
    - Tags `Project=shop`, `Owner=<you>` on **instances and volumes**
    - **User data** (replace `<EFS_ID>`, `<SUFFIX>`):

    ```bash
    #!/bin/bash
    TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
    md() { curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/$1"; }
    ID=$(md instance-id); AZ=$(md placement/availability-zone); REGION=$(md placement/region)

    # 1) Shared storage: EFS mount targets live in the data tier
    mkdir -p /var/www/html/shared
    grep -q "/var/www/html/shared" /etc/fstab || echo "<EFS_ID>:/ /var/www/html/shared efs _netdev,tls 0 0" >> /etc/fstab
    mount -a -t efs
    echo "$(date -Is) $ID ($AZ) booted" >> /var/www/html/shared/boot.log

    # 2) 🔧 Necessary CLI: fetch the page template from S3 AS THE INSTANCE ROLE, via the S3 gateway endpoint
    aws s3 cp "s3://shop-assets-<SUFFIX>/site/index.html" /tmp/index.html --region "$REGION"
    sed -e "s/{{ID}}/$ID/g" -e "s/{{AZ}}/$AZ/g" /tmp/index.html > /var/www/html/index.html

    systemctl enable --now httpd
    ```

### 🖥️ Phase 5 — Traffic, scaling and self-healing

18. **Target group `shop-web-tg`:** Instances, HTTP 80, VPC `shop-vpc`, health check `/`, healthy threshold 2, unhealthy threshold 2, interval 10 s.
19. **ALB `shop-alb`:** internet-facing, subnets **`shop-public-a`/`shop-public-b`**, SG **`shop-sg-alb`** only, listener HTTP:80 → `shop-web-tg`.
20. **ASG `shop-asg`:**
    - Template `shop-web-lt` (Latest), subnets **`shop-app-a`/`shop-app-b`**
    - Attach to `shop-web-tg`, **ELB health checks on**, grace **180 s**, group metrics on
    - Desired **2** / min **2** / max **4**; target tracking **Average CPU 50%**
    - *Optional:* Spot mix with On-Demand base 1 (Task 5, Part H)
21. Browse to the ALB DNS name. You should see **ShopSecure**, served by alternating instances/AZs, and the **boot log** link listing every instance that has booted.

### 🖥️ Phase 6 — Observability, protection and governance

22. **SNS** topic `shop-alerts` → email subscription → confirm it.
23. **Alarms → `shop-alerts`:**
    - `shop-unhealthy-hosts`: `UnHealthyHostCount` (Max) > 0 for 2 of 2 minutes
    - `shop-alb-5xx`: ALB `HTTPCode_ELB_5XX_Count` (Sum) ≥ 5 in 5 minutes
    - `shop-cpu-high`: ASG `CPUUtilization` (Average) > 80% for 3 of 3 minutes
24. **Dashboard `shop-ops`:** RequestCount, TargetResponseTime, HealthyHostCount, ASG InService instances, CPU, ALB 5XX.
25. **Backups:** EFS → `shop-efs` → confirm **Automatic backups: Enabled**. In **AWS Backup → Backup plans**, find the plan EFS created (daily) and look at its rules and vault.
26. **Budget** `shop-monthly` $10 with email alerts at 80% actual and 100% forecasted.
27. **IAM Access Analyzer**: review findings for `shop-assets-*`, `shop-breakglass` and the KMS/EFS resources. **Archive** the expected ones with a written justification, and fix anything unexpected.

#### ⭐ Stretch goals (pick any)

| Stretch | What to do (console) | Skill |
|---|---|---|
| S1 Break-glass alert | **CloudTrail → Create trail** (management events). Then in **EventBridge**, create a rule **in the Region where Event history shows the `AssumeRole` event**, with this pattern, targeting `shop-alerts`: `{"source":["aws.sts"],"detail-type":["AWS API Call via CloudTrail"],"detail":{"eventName":["AssumeRole"],"requestParameters":{"roleArn":["arn:aws:iam::<ACCOUNT_ID>:role/shop-breakglass"]}}}` | Detective controls |
| S2 HTTPS | If you own a domain: **ACM** public certificate (DNS validation) → ALB **HTTPS:443** listener → HTTP:80 **redirect** to 443 → **Route 53** alias record | TLS, DNS |
| S3 Guardrail SCP | **AWS Organizations → Create organization → Policies → SCPs** → deny all actions outside your Region (exempting global services) → attach to a **member** account, never the management account | Preventive controls |
| S4 Memory/disk metrics | Install the **CloudWatch agent** with Run Command (`AWS-ConfigureAWSPackage` → `AmazonCloudWatchAgent`). Requires `logs` + `monitoring` interface endpoints and `CloudWatchAgentServerPolicy` on the role. | Observability without NAT |
| S5 Identity Center | Enable **IAM Identity Center**, create permission sets that mirror your groups, and compare with IAM users | Workforce identity |

---

### ✅ Phase 7 — Acceptance tests (prove every requirement)

Record **Pass/Fail plus evidence** (a screenshot or a pasted result) for each one. This table becomes part of your deliverables.

| # | Test (console unless noted) | Expected result | Req |
|---|---|---|---|
| AT-1 | Refresh the ALB URL 10× | Page shows **two different instance IDs in two different AZs** | R1 |
| AT-2 | Click **Fleet boot log** | `/shared/boot.log` lists **every** instance that has booted (shared EFS works) | R8 |
| AT-3 | EC2 → app instance → Networking; try `http://<private-IP>` from your browser | **No public IP**; the private IP is unreachable from the internet | R2 |
| AT-4 | **Session Manager → Start session** on an app instance | Shell opens **without any NAT, key or open port** (works through the interface endpoints) | R2, R3 |
| AT-5 | In that session: `curl -m 5 -sI https://aws.amazon.com` | **Times out**: there is no route to the internet | R3 |
| AT-6 | As **admin**, S3 console → `site/index.html` → **Download** | **AccessDenied** (explicit deny: you are not coming through the VPC endpoint), even though the instances read it fine (AT-1) | R7 |
| AT-7 | In the session: `curl -s -o /dev/null -w "%{http_code}\n" http://169.254.169.254/latest/meta-data/` | **401** (IMDSv1 refused). EC2 → Volumes → all `shop` volumes show **Encrypted** | R9 |
| AT-8 | Sign in as **`shop-dev-carol`** (with MFA): reboot a `Project=shop` instance; start a session on it. Then, as admin, temporarily retag **one** instance `Project=other` and retry as Carol | Shop instance: **allowed**. Retagged instance: **denied** for reboot **and** Session Manager. Revert the tag afterwards. | R4 |
| AT-9 | Sign in as **`shop-auditor-dan`**: browse EC2, VPC, IAM; try Reboot; try downloading any S3 object | Sees everything; **reboot denied**; **S3 download denied** (view-only ≠ data access) | R5 |
| AT-10 | As **Dan**, Switch Role → `shop-breakglass` → **fails** (no permission). As **Carol** (MFA sign-in) → **succeeds**; try IAM → Create user → **denied** (PowerUser). Then CloudTrail **Event history** → `AssumeRole` | Event shows Carol's ARN and `"mfaAuthenticated": "true"` | R6 |
| AT-11 | **Reachability Analyzer**: (a) `shop-igw` → app instance TCP 80; (b) ALB ENI → app instance TCP 80; (c) app instance → EFS mount-target ENI TCP 2049 | (a) **Not reachable** (and why); (b) **Reachable**; (c) **Reachable** | R2, R8 |
| AT-12 | CloudWatch **Logs Insights** on `/vpc/shop-vpc/flowlogs`: `fields @timestamp, srcAddr, dstAddr, dstPort, action \| filter action="REJECT" \| stats count() by dstPort \| sort count() desc \| limit 10` | Rejected internet scans on the ALB/ENIs are visible; nothing unexpected is **ACCEPT**ed into the app tier | R2 |
| AT-13 | **Run Command** `AWS-RunShellScript` → `systemctl stop httpd` on one instance | Target goes unhealthy → **email** from `shop-unhealthy-hosts` → ASG replaces it → alarm returns to OK | R1, R10 |
| AT-14 | **AWS Backup → Protected resources → Create on-demand backup** of `shop-efs`; when it completes, **Restore → item-level** `/boot.log` to a new directory | Recovery point **Completed**; the restored file appears in an `aws-backup-restore_…` folder on EFS (check from a session) | R8 |
| AT-15 | **Resource Groups → Tag Editor** → search `Project=shop` in your Region; **Budgets** | All shop resources tagged; `shop-monthly` budget present with alerts | R10 |

---

### 🔥 Phase 8 — Game day (break it on purpose)

Run each scenario, **write down what you observe before you look at the hints**, then fix it. Ideally a study partner breaks things while you look away.

| # | Scenario | How to inject (console) | What to observe / prove |
|---|---|---|---|
| GD-1 | **Instance dies** | EC2 → terminate one ASG instance | The site stays up on the other AZ; ASG launches a replacement. Measure the **time to full capacity** (Activity history). |
| GD-2 | **AZ outage** | ASG → Edit network → **remove `shop-app-b`** | ASG rebalances everything into AZ a; the site stays up. Put `shop-app-b` back and watch AZ rebalancing. *Discuss: what in the design still depends on a single AZ?* |
| GD-3 | **Bad deployment** | See the steps below | The new instances never pass health checks; the alarm fires; the refresh **rolls back automatically**; customers see **no downtime** |
| GD-4 | **Mystery network fault** | Your partner secretly applies **one** fault from the list below, then terminates one instance so a fresh one boots | Diagnose it using **only** symptoms, Reachability Analyzer, Flow Logs, Session Manager and `/var/log/cloud-init-output.log` |
| GD-5 | **Leaked access key** | Create an access key for `shop-dev-carol` and pretend it was found in a public GitHub repo | Execute the Task 2 runbook: **deactivate → AWSDenyAll/revoke sessions → CloudTrail lookup by access key → hunt → delete key → postmortem** |

**GD-3 steps (zero-downtime rollback):**

1. ASG → Launch template version: set it to the **specific version `1`** (not *Latest*), so the rollback has a known-good version to return to.
2. Launch template `shop-web-lt` → **Modify template (create new version)** → version **2**, description `bad deploy`. In the user data, change the last line to `systemctl enable --now httpd-typo`.
3. ASG → **Instance refresh → Start instance refresh**:
   - Minimum healthy **100%**, maximum healthy **200%**, so new instances launch *before* old ones are terminated.
   - Instance warmup **180 s**.
   - **Update launch template** → version **2**.
   - **Enable auto rollback** ✅, and **use CloudWatch alarms** → `shop-unhealthy-hosts`.
4. Watch it: the new instances register → they fail health checks → `UnHealthyHostCount` > 0 → the alarm goes to ALARM → the refresh **fails and rolls back** to version 1. The site keeps serving the whole time (keep refreshing the ALB URL).
5. Fix forward: create version **3** with the correct user data, then run the refresh again (auto rollback still on) → it succeeds.

**GD-4 fault list** (the partner picks one; you diagnose):

| Fault | Injection |
|---|---|
| F1 | VPC → Endpoints → `shop-s3-gw` → **Manage route tables** → untick `shop-rt-app` |
| F2 | `shop-nacl-data` → delete **outbound** rule 100 |
| F3 | `shop-sg-efs` → change the inbound source from `shop-sg-app` to `shop-sg-alb` |
| F4 | Delete the **`ssmmessages`** interface endpoint |
| F5 | Launch template new version **without** the IAM instance profile, set it as the ASG version |
| F6 | `shop-sg-app` → change the inbound source from `shop-sg-alb` to `10.50.0.0/24` only |

---

### 🔍 Phase 9 — Security audit & cost review (60 min)

1. **IAM → Credential report**: download it. Every human has MFA; no unused access keys; root has no access keys.
2. **IAM → Users → Last accessed**: remove any service permission that hasn't been used (least privilege, R12).
3. **Access Analyzer**: zero active findings that are not archived with a justification.
4. **Trusted Advisor** (free checks) and **Security Hub** *(optional, has a free trial)*: note anything flagged.
5. **Cost:**
   - **Billing → Cost allocation tags** → activate `Project` (data appears after about 24 h).
   - **Cost Explorer** → group by tag `Project`.
   - Build a **[Pricing Calculator](https://calculator.aws/)** estimate for a month of 24×7: ALB, 2 × t3.micro, EFS 1 GB, 3 interface endpoints × 2 AZs, CloudWatch, S3.
6. **The NAT vs endpoints question:** in your Region, compare **2 NAT Gateways** (one per AZ, hourly plus per-GB) with **6 interface-endpoint ENIs** (3 endpoints × 2 AZs, hourly plus per-GB) plus the **free** S3 gateway endpoint.
   > 💡 You will likely find the endpoints are **not much cheaper** at this tiny scale. We chose them for **security** (R3: no internet path at all). The cost benefit grows with data volume and with the number of NATs avoided. Saying this honestly in an interview is a strong signal.

### 📦 Deliverables

1. **Architecture diagram** (Phase 0, updated to match what you actually built).
2. **One-page design doc**: requirements → decisions → trade-offs (single-AZ endpoints? Spot? HTTP vs HTTPS? why no NAT?).
3. **SG matrix and IAM matrix**.
4. **Acceptance test table** with evidence (AT-1…AT-15).
5. **Game-day postmortem** for GD-3 or GD-4: timeline, impact, detection, root cause, fix, prevention.
6. **Monthly cost estimate** (Pricing Calculator link) plus the NAT vs endpoints comparison.
7. **STAR interview story** (Situation, Task, Action, Result) in 6–8 sentences.

### 🏅 Self-assessment rubric (100 points)

| Area | Points | Full marks when… |
|---|---|---|
| Design (Phase 0) | 10 | Diagram, IP plan, matrices and failure modes done **before** building |
| Identity | 15 | MFA everywhere; ABAC works (AT-8); auditors read-only; break-glass MFA-gated and audited |
| Network | 20 | No NAT, no public IPs on app tier, SG chaining, NACL on data tier, endpoints work (AT-3…AT-5, AT-11) |
| Data | 10 | Bucket restricted to VPCE (AT-6), versioned and encrypted; EFS encrypted, backed up and restored (AT-14) |
| Compute & HA | 15 | Golden AMI, IMDSv2, ASG across 2 AZs, self-healing (AT-1, AT-13, GD-1, GD-2) |
| Operations | 15 | Alarms email you, dashboard useful, zero-downtime rollback works (GD-3), fault diagnosed (GD-4) |
| Governance & cost | 10 | Tags, budget, Access Analyzer clean, cost estimate and NAT comparison |
| Communication | 5 | Postmortem and STAR story are clear and concise |

**85+**: interview-ready for associate-level cloud roles · **70–84**: redo the weakest area · **< 70**: revisit the matching task (1–5).

### ✅ Success criteria

- [ ] All **15 acceptance tests pass**, with evidence.
- [ ] All **5 game-day scenarios** run; at least one postmortem written.
- [ ] Nothing in the app or data tiers has a public IP, an SSH key or an internet route.
- [ ] You can explain every arrow in the diagram, and every Allow/Deny in every policy, **without notes**.
- [ ] Everything torn down (below), and the next day's bill shows no stray charges.

<details>
<summary>💡 Hints (open only when stuck)</summary>

**Page is blank, or shows the Apache test page:** Session Manager → `sudo cat /var/log/cloud-init-output.log`. Typical causes:
- `aws s3 cp` timed out: the S3 endpoint route is missing from `shop-rt-app`.
- `AccessDenied`: the role policy or the bucket policy's `<VPCE_ID>` is wrong.
- `Unable to locate credentials`: no instance profile.

**Session Manager doesn't list the instance:**
- The role is missing `AmazonSSMManagedInstanceCore`.
- An endpoint is missing, or **private DNS** is not enabled on it.
- `shop-sg-endpoints` doesn't allow 443 from `shop-sg-app`.
- The VPC has DNS hostnames/resolution off.

If you can't get a shell, use **EC2 → Actions → Monitor and troubleshoot → Get system log**, which often shows the user-data output.

**EFS mount hangs:**
- `shop-sg-efs` doesn't allow 2049 from `shop-sg-app`.
- The NACL is missing the **outbound** ephemeral rule (stateless!).
- The `amazon-efs-utils` package is not in the AMI.

**Targets unhealthy:** the target group health check is `/`, so `index.html` must exist and httpd must be running. Check that the ASG grace period (180 s) is long enough for user data to finish.

**AT-6 succeeds instead of failing:** the bucket policy isn't saved, or the condition uses the wrong key. It must be `aws:SourceVpce` with your **gateway endpoint** ID (`vpce-…`).

**AT-8 Carol can't do anything:** she must enable MFA and **sign out and back in** (force-MFA). Also check her user tag `Project=shop` matches the instance tag exactly (case-sensitive values).

**AT-10 Carol cannot switch role:** her policy's `sts:AssumeRole` ARN must exactly match `shop-breakglass`. The trust policy requires `aws:MultiFactorAuthAge` < 3600, so if she signed in more than 1 h ago, sign out and back in.

**GD-3 refresh doesn't roll back:** the ASG must use a **specific** launch template version (not *Latest*/*Default*), and auto rollback plus the alarm must be enabled in **this** refresh.

**GD-4 symptom → fault map** (open only after you've diagnosed it!):

| Fault | Typical symptom | Fastest proof |
|---|---|---|
| F1 | New instance serves a blank page | `cloud-init-output.log` shows an S3 connect timeout; route table has no `pl-…` route |
| F2 | New instance boots slowly or is replaced; its line is missing from `boot.log` | Flow Logs show **REJECT** on the EFS ENI for traffic **to** 10.50.10/11.x high ports |
| F3 | Same as F2 | Reachability Analyzer (c) not reachable, explanation points at `shop-sg-efs`; Flow Logs REJECT on 2049 |
| F4 | Site fine, but **every** Session Manager connection fails | VPC → Endpoints: `ssmmessages` is gone |
| F5 | Blank page **and** instance missing from Session Manager | EC2 → Security tab shows no IAM role; system log shows `Unable to locate credentials` |
| F6 | Intermittent 502/504s, targets flapping, `shop-alb-5xx` alarm | Reachability Analyzer from the ALB ENI in `shop-public-b` → app: not reachable (SG) |

</details>

<details>
<summary>🧠 Check your understanding</summary>

1. **Why do the app servers need no NAT, and what would break if you removed the interface endpoints?**
   S3 is reached through the gateway endpoint, and SSM through PrivateLink. Without the endpoints, Session Manager and Run Command stop working; the site itself keeps serving, because it is already on the instances.
2. **The admin has `AdministratorAccess`. Why can't they download `site/index.html`?**
   The bucket policy has an explicit **Deny** unless `aws:SourceVpce` matches. Explicit deny beats any Allow, and console downloads don't come through your VPC endpoint.
3. **Why bake `httpd`/`efs-utils` into the AMI instead of installing them in user data?**
   There is no internet path, and baking also gives faster, more predictable boots (immutable infrastructure).
4. **SG vs NACL in this design: which one actually protects EFS, and why add both?**
   The SG is the primary, stateful control. The NACL is subnet-wide defence in depth, and stateless, so it needs the ephemeral outbound rule.
5. **What single-AZ dependencies remain?**
   Interface endpoints if you placed them in one AZ, plus anything you hard-coded to one subnet. EFS Regional, the ALB and the ASG are multi-AZ.
6. **How would you add HTTPS, and where would TLS terminate?**
   Use an ACM certificate on an ALB 443 listener (TLS terminates at the ALB) and redirect 80 → 443. For end-to-end encryption, re-encrypt to the targets on 443.
7. **Why does break-glass use `PowerUserAccess` and not `AdministratorAccess`?**
   It enables emergency operations while preventing IAM changes (e.g., new users or keys), which limits the blast radius if it is misused.
8. **Where would Organizations SCPs fit in?**
   As preventive guardrails above all IAM policies, e.g., Region deny or "nobody may delete CloudTrail". SCPs never grant permissions.

</details>

### 🧹 Teardown (in this order, to avoid dependency errors)

1. **ASG** `shop-asg` → Delete (wait until its instances terminate).
2. **ALB** `shop-alb` → Delete; then **target group** `shop-web-tg`.
3. **Launch template** `shop-web-lt` (all versions).
4. **EFS** `shop-efs` → Delete (mount targets go with it).
5. **VPC endpoints**: the 3 interface endpoints plus `shop-s3-gw` (wait for *Deleted*).
6. **Flow log** on `shop-vpc`; **log group** `/vpc/shop-vpc/flowlogs`.
7. **VPC** `shop-vpc` → Delete. This removes the subnets, route tables, IGW, NACL and SGs. If it complains, look for leftover ENIs.
8. **S3** `shop-assets-<SUFFIX>`: **Empty** (versioned, so all versions are removed), then **Delete**.
9. **AMIs**: deregister `shop-web-ami-v1` (if created) → **Snapshots**: delete its snapshot.
10. **AWS Backup**: delete the EFS **recovery points** in the vault, then the backup plan EFS created (if still present).
11. **CloudWatch**: alarms `shop-*`, dashboard `shop-ops`. **SNS** topic `shop-alerts`.
12. **IAM**:
    - Users `shop-dev-carol`, `shop-auditor-dan`: delete MFA devices and keys first.
    - Groups `shop-*`; policy `shop-dev-policy`; roles `shop-web-ec2-role`, `shop-breakglass`.
13. Stretch resources: CloudTrail trail plus its S3 bucket, EventBridge rule, ACM cert/Route 53 records, SCPs.
14. **Keep** the budgets, root MFA and IAM Access Analyzer.

### 🎤 Interview takeaway

> "I designed and built a three-tier, multi-AZ web platform with **no NAT and no SSH**. Private instances used S3 gateway and SSM interface endpoints, and the bucket was locked to the VPC endpoint with an explicit-deny bucket policy. Access was MFA-enforced, with ABAC for developers and an audited, MFA-gated break-glass role. I proved it with 15 acceptance tests and a game day: AZ loss, a bad deployment caught by an alarm-driven **instance refresh auto-rollback** with zero downtime, and a blind network fault diagnosed with Reachability Analyzer and Flow Logs."

---

<a id="master-cleanup"></a>
## 🧹 Master Cleanup Checklist (all tasks)

Use this after finishing, or whenever you pause for more than a day. Work **top to bottom**; it follows dependency order.

**Compute & load balancing**
- [ ] Auto Scaling groups: `lab-web-asg`, `shop-asg`
- [ ] Load balancers: `lab-web-alb`, `shop-alb` → target groups `lab-web-tg`, `shop-web-tg`
- [ ] Launch templates: `lab-web-lt`, `shop-web-lt`
- [ ] EC2 instances: `lab-web-1`, `lab-web-2`, `lab-app-test`, `lab-data-test` and any temporary/golden-AMI builders (check **all states** and **all Regions** you used)
- [ ] Unattached **EBS volumes** (state *Available*)
- [ ] **AMIs**: `lab-web-ami-v1`, `shop-web-ami-v1` → deregister, then delete their **snapshots**, plus any manual snapshots

**Storage & data**
- [ ] EFS: `lab-efs`, `shop-efs`
- [ ] AWS Backup: recovery points in the vaults, then backup plans
- [ ] S3: `lab-data-<SUFFIX>`, `shop-assets-<SUFFIX>`, any CloudTrail bucket → **Empty**, then **Delete**

**Networking** (the 💲 items cost money while idle)
- [ ] 💲 **NAT Gateways** (`lab-nat-a`), then **release Elastic IPs**
- [ ] 💲 **Interface VPC endpoints** (ssm, ssmmessages, ec2messages, any others); gateway endpoints `lab-s3-gw`, `shop-s3-gw`
- [ ] Peering connections / Transit Gateway attachments (if you did stretch work)
- [ ] Flow logs, then VPCs `lab-vpc`, `shop-vpc` (plus any peering-test VPCs)
- [ ] Reachability Analyzer paths/analyses (optional tidy-up)

**Monitoring & logs**
- [ ] CloudWatch alarms (`lab-*`, `shop-*`), dashboards `lab-web-dashboard`, `shop-ops`
- [ ] Log groups `/vpc/lab-vpc/flowlogs`, `/vpc/shop-vpc/flowlogs`
- [ ] SNS topics `lab-alerts`, `shop-alerts`
- [ ] EventBridge rules, CloudTrail trails (stretch)

**Identity**
- [ ] IAM users: `dev-alice`, `auditor-bob`, `lab-delegated-admin`, `app-tester`, `shop-dev-carol`, `shop-auditor-dan` (delete their keys and MFA devices first). **Keep `lab-admin`** if it is your daily admin user.
- [ ] Groups `lab-*`, `shop-*` · Roles `lab-*`, `shop-*` · Customer-managed policies `lab-*`, `shop-*`
- [ ] Access Analyzer: archive or resolve findings (keep the analyzer, it's free)

**Keep forever:** root MFA, no root access keys, account alias, password policy, **budgets**.

**Final check (next day):** **Billing → Bills** (current month, by service) and **Tag Editor** search for `Project` across all Regions. Anything still accruing charges? Delete it.

---

<a id="next-steps"></a>
## 🚀 What to Learn Next

You now have solid console-level skills in **IAM, VPC and EC2**. These build directly on them, roughly in priority order:

| # | Topic | Why next | Hands-on idea (console) |
|---|---|---|---|
| 1 | **Amazon RDS / Aurora** | Every real app needs a database; your data tier is waiting | Multi-AZ RDS MySQL in the `shop` data subnets, SG from `shop-sg-app` only, credentials in **Secrets Manager** |
| 2 | **S3 deep dive** | Only touched lightly here | Lifecycle rules, Object Lock, replication, presigned URLs, access points, S3 storage-class analysis |
| 3 | **Route 53 + ACM + CloudFront** | Real sites use DNS, TLS and a CDN | CloudFront in front of the ALB, origin restricted with a custom header or VPC origin; ACM certificate; health-checked failover record |
| 4 | **AWS KMS** | Customer-managed keys and key policies are a classic interview topic | Re-encrypt `shop` EBS/EFS/S3 with a CMK; restrict use with the key policy; observe CloudTrail `Decrypt` events |
| 5 | **CloudTrail + EventBridge + AWS Config** | Detective controls and compliance | Organization trail, Config rules (`restricted-ssh`, `s3-bucket-public-read-prohibited`), EventBridge auto-remediation |
| 6 | **GuardDuty, Security Hub, Inspector, WAF** | Threat detection and app-layer protection | Enable them with free trials; attach a WAF managed rule group to the ALB |
| 7 | **Organizations + IAM Identity Center** | How companies really manage many accounts and people | Multi-account set-up, SCP guardrails, permission sets instead of IAM users |
| 8 | **Infrastructure as Code** (CloudFormation → CDK/Terraform) | Once you can build it by hand, automate it | Rebuild Task 6 as a CloudFormation template; deploy, delete and redeploy in minutes. This is where the **AWS CLI** becomes genuinely useful. |
| 9 | **Containers** (ECS on Fargate) | The next step from ASGs | Run the ShopSecure page as a container behind the same ALB |

**Certification path:** these six tasks map well to **AWS Certified Solutions Architect – Associate** (design + VPC/EC2/IAM depth) and **SysOps Administrator – Associate** (operations, monitoring, troubleshooting). Add topics 1–5 above before booking either exam.

> 🎯 **Final tip:** after each task, explain it out loud in 2 minutes as if to an interviewer. If you can't, re-read that task's 🧠 section; that's where you'll learn fastest.
