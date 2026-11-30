# Phase 5.1 — Amazon EFS Interview Questions

---

## Section A — Core Concepts (Must Know)

---

### 1. What is Amazon EFS and when would you use it?

Amazon EFS (Elastic File System) is a **fully managed, shared network file system** for Linux-based workloads on AWS.

**What "fully managed" means:**
- No server provisioning or storage capacity planning
- Scales automatically as data grows or shrinks
- Built-in high availability across Availability Zones
- AWS handles patching, hardware, and durability

**What "shared" means:**
- Multiple EC2 instances, ECS tasks, or EKS pods can mount and read/write the same file system simultaneously
- Changes made by one client are instantly visible to all others

**Protocol used:** NFS (Network File System) — specifically NFSv4.1

**When to use EFS:**

| Use Case | Why EFS fits |
|---|---|
| Multiple servers sharing config files | NFS shared access |
| Airflow DAG folder shared across workers | All workers see the same DAGs |
| Container persistent storage (ECS/EKS) | Multiple pods write to one file system |
| Content management systems | Web servers share the same content |
| Home directories for users | Centralized, persistent per-user storage |
| Analytics scratch space shared across nodes | Multi-node data sharing |

**What EFS is NOT for:**
- Single-instance disk replacement → use EBS
- Object storage / data lakes → use S3
- High-performance random I/O databases → use EBS io2

---

### 2. EFS vs EBS vs S3 — differences and when to use each

This is a critical comparison question. The core difference is the **storage model**.

| Feature | EFS | EBS | S3 |
|---|---|---|---|
| Storage type | File storage | Block storage | Object storage |
| Access method | NFS mount | Attached as disk to EC2 | HTTP API (SDK, CLI) |
| Shared access | Yes — multiple instances simultaneously | No (single instance by default) | Yes (via API) |
| Protocol | NFSv4.1 | Block-level | REST API |
| Scalability | Auto-scales | Fixed size (resize manually) | Virtually unlimited |
| Availability | Multi-AZ (regional) | Single AZ | Multi-AZ (regional) |
| File system | POSIX-compliant | You create and manage it | No traditional file system |
| Latency | Low | Very low | Higher (network API) |
| Best for | Shared Linux file systems | Databases, OS disks | Data lakes, backups, archives |

**Simple decision rule:**
> Need a shared Linux file system? → EFS
> Need a disk for a single server or database? → EBS
> Need scalable object storage for a data lake? → S3

**Note on EBS Multi-Attach:**
io1/io2 supports Multi-Attach within the same AZ, but it requires a cluster-aware file system. It is not a replacement for EFS — it is for specialized clustered database workloads only.

---

### 3. How does EFS provide high availability and durability?

EFS is designed as a **regional, distributed service** — not tied to any single server or AZ.

**High Availability:**
| Mechanism | How it helps |
|---|---|
| Multi-AZ design | Data stored across multiple AZs in the region |
| Multiple mount targets | One mount target per AZ; clients connect to nearest |
| Automatic failover | If one AZ is unavailable, clients connect via another AZ's mount target |
| No single server dependency | No single storage node can take down the whole file system |

**Durability:**
- File data is **replicated across AZs** automatically
- AWS monitors storage hardware and automatically repairs failures
- No action required from you

**Simple analogy:**
> EFS is like a shared hard drive that lives across multiple data centers simultaneously. No matter which data center has a problem, your files are still accessible.

---

### 4. What are EFS performance modes?

Performance mode is set at creation time and affects how EFS handles concurrent access and latency.

| Feature | General Purpose (default) | Max I/O |
|---|---|---|
| Latency | Lower, consistent | Higher |
| Concurrency | Moderate (thousands of connections) | Very high (tens of thousands) |
| Metadata operations | Fast | Slower under load |
| Best for | Web apps, Airflow, home directories, dev/test | Big data analytics, HPC, media processing |

**Simple rule:**
- Most workloads → General Purpose
- Massively parallel analytics with thousands of nodes → Max I/O

**Note:** Max I/O mode is deprecated for newer EFS file systems. AWS now recommends Elastic Throughput mode for high-concurrency needs.

---

### 5. What are EFS throughput modes?

Throughput mode controls how much data can flow in/out per second.

| Feature | Bursting (default) | Provisioned | Elastic |
|---|---|---|---|
| How throughput is determined | Based on file system size using credits | You set a fixed MB/s value | Auto-scales based on actual workload |
| Credit model | Earns credits when below baseline; spends during spikes | No credits — fixed always | No credits needed |
| Best for | General workloads with occasional spikes | Consistent, predictable high throughput | Variable or unpredictable workloads |
| Risk | Credits can run out | Over- or under-provisioning | Higher cost if sustained heavy usage |
| Cost | Based on storage size | Additional charge for provisioned throughput | Pay per GB transferred |

**When to choose each:**
- Bursting → DAG files for Airflow, shared configs, infrequent access
- Provisioned → Always-on video processing, continuous data pipeline with known throughput
- Elastic → Spiky ETL jobs, variable analytics workloads

---

### 6. What is burst credit in EFS and how does it work?

Burst credits exist only in **Bursting Throughput mode**.

**Baseline throughput:** EFS gives you a baseline speed based on how much data you store.
- 50 MB/s per TB of data stored

**When you use less than baseline** → you earn burst credits (stored in a credit bucket)
**When you need more than baseline** → you spend burst credits to go faster (up to 100 MB/s per TB)

**Example:**
- File system size = 100 GB (0.1 TB)
- Baseline = 5 MB/s
- During idle time (using 1 MB/s) → earn 4 MB/s worth of credits
- During a batch job (needing 50 MB/s) → spend credits to reach 50 MB/s
- Once credits run out → throttle back to 5 MB/s baseline

**Real-life analogy:**
> Like a prepaid data plan. You save unused data allowance. During a heavy download, you spend your saved allowance. Once it's gone, you're throttled to base speed.

**When credits run out:**
- Throughput drops to baseline
- ETL jobs slow dramatically
- Fix: Switch to Provisioned or Elastic throughput mode

---

### 7. What are EFS storage classes?

| Feature | Standard | Infrequent Access (IA) |
|---|---|---|
| Access pattern | Frequently accessed files | Rarely accessed files |
| Storage cost | Higher | ~85% cheaper |
| Retrieval cost | None | Small per-access fee |
| Latency | Low | Same (slight overhead) |
| Best for | Active application files, DAGs, configs | Old logs, historical datasets, backups |

**Lifecycle Management:**
Enable EFS Lifecycle Management to automatically move files from Standard to IA after a period of no access (e.g., 30 days).

```
File accessed regularly → stays in Standard
File not accessed for 30 days → moved to IA automatically
File accessed again → moved back to Standard
```

**Cost optimization example:**
An Airflow deployment stores DAGs (Standard) and 2 years of old log archives (IA). You pay full price only for the DAGs you actively use.

---

### 8. What is an EFS Access Point?

An Access Point is a **named entry point into EFS** with its own path, permissions, and user identity.

**Problem it solves:**
When multiple applications share one EFS file system, you need each app to:
- Access only its own directory (not other apps' data)
- Run as the correct Linux user (UID/GID)

Access Points handle both.

**What an Access Point defines:**

| Setting | Purpose |
|---|---|
| Root directory path | App can only see `/app1-data`, not the whole file system |
| POSIX UID/GID | Files are always created with this user identity |
| Permissions | Directory is auto-created with correct ownership |

**Example:**
- App A mounts via Access Point A → sees only `/data/app-a`, runs as UID 1001
- App B mounts via Access Point B → sees only `/data/app-b`, runs as UID 1002
- Neither can access the other's data

**Common use case:** ECS/EKS containers — each service gets its own Access Point with correct permissions, all sharing one EFS file system.

---

### 9. How is EFS secured?

Security in EFS works at four levels:

| Layer | Mechanism | Purpose |
|---|---|---|
| **Network** | Security Groups | Control which EC2 instances can reach the mount target |
| **Identity** | IAM policies | Control which IAM users/roles can mount or manage EFS |
| **File permissions** | POSIX (UID/GID) | Linux file and directory permissions |
| **Encryption** | KMS (at rest) + TLS (in transit) | Data confidentiality |

**Common interview answer:**
> EFS uses security groups to restrict network access to mount targets, IAM policies for API-level control, POSIX permissions for file-level access, and KMS encryption for data at rest with TLS for data in transit.

---

### 10. Can EFS be accessed from multiple EC2 instances and across AZs?

Yes — this is the primary reason to use EFS over EBS.

**Multiple EC2 instances:**
- All instances mount the same EFS file system
- All see the same files in real time
- NFS protocol handles concurrent access

**Across Availability Zones:**
- EFS is regional — it creates a mount target in each AZ
- EC2 in AZ-a connects to the AZ-a mount target
- EC2 in AZ-b connects to the AZ-b mount target
- All reading and writing to the same file system underneath

**Diagram:**
```
AZ-a: EC2-1 → Mount Target (AZ-a) ↘
AZ-b: EC2-2 → Mount Target (AZ-b) → EFS File System (single namespace)
AZ-c: EC2-3 → Mount Target (AZ-c) ↗
```

**Key benefit:** Your application doesn't need to change. All clients see one shared file system regardless of which AZ they're in.

---

### 11. How do you mount EFS on an EC2 instance?

**Using the AWS EFS mount helper (recommended):**

```bash
# Install mount helper
sudo yum install -y amazon-efs-utils

# Create mount point
sudo mkdir /mnt/efs

# Mount (using EFS file system ID)
sudo mount -t efs fs-12345678:/ /mnt/efs

# Mount with encryption in transit
sudo mount -t efs -o tls fs-12345678:/ /mnt/efs
```

**Persistent mount (add to /etc/fstab):**
```
fs-12345678:/ /mnt/efs efs defaults,_netdev,tls 0 0
```

**Prerequisites:**
- Security group on EC2 must allow outbound to EFS mount target on port 2049 (NFS)
- Security group on EFS mount target must allow inbound on port 2049 from EC2 security group
- IAM role (if using EFS access point IAM authorization)

---

## Section B — Scenario-Based Questions

---

### Scenario 1: Multiple ECS tasks need to read the same config file and write to shared output. How do you design this with EFS?

**Problem:** ECS containers are stateless by default. Without shared storage, each container has its own filesystem and can't share files.

**Solution design:**

1. Create an EFS file system
2. Create two EFS Access Points:
   - `/configs` — read-only, for shared config files
   - `/output` — read/write, for pipeline output
3. In ECS Task Definition, add EFS volume mounts:
```json
"volumes": [
  {
    "name": "efs-configs",
    "efsVolumeConfiguration": {
      "fileSystemId": "fs-12345678",
      "accessPointId": "fsap-configs",
      "transitEncryption": "ENABLED"
    }
  }
],
"mountPoints": [
  {
    "containerPath": "/app/configs",
    "sourceVolume": "efs-configs",
    "readOnly": true
  }
]
```
4. All ECS tasks across all AZs now share the same configs and output directory

**Result:** 10 ECS tasks can all read the same config and write to shared output — no data duplication, no syncing required.

---

### Scenario 2: Airflow is running on multiple EC2 instances. How do you share DAG files across all workers?

**Problem:** Each Airflow worker needs to see all DAG files. If you store DAGs locally, only some workers see them.

**Solution:**
1. Create an EFS file system
2. Mount it on all Airflow EC2 instances at the same path (e.g., `/home/airflow/dags`)
3. When you upload a new DAG to EFS, all workers instantly see it
4. The Airflow scheduler also mounts EFS at the same path

**Setup steps:**
```bash
# On each Airflow worker EC2
sudo mount -t efs fs-12345678:/dags /home/airflow/dags
```

**Benefits:**
- Zero sync lag — all workers see the same DAG immediately
- Simple deployment — just drop the DAG file into EFS once
- Works across AZs — multi-AZ Airflow cluster with shared DAGs

**Alternative:** S3 DAG sync (Airflow plugin). But EFS is simpler and doesn't require periodic sync intervals.

---

### Scenario 3: EFS throughput is degrading under heavy batch load. What do you investigate?

**Step 1 — Check burst credit balance**

CloudWatch Metric: `BurstCreditBalance` for the EFS file system
- If approaching 0 → burst credits are exhausted
- Throughput has dropped to baseline (50 MB/s per TB)

**Step 2 — Check which throughput mode you're on**

| Mode | Problem if... |
|---|---|
| Bursting | Credits ran out; workload > baseline |
| Provisioned | Provisioned MB/s not enough for load |
| Elastic | Likely not the issue — scales automatically |

**Step 3 — Check for client-side bottleneck**

- Too many small file operations? → NFS has per-operation overhead; batch small writes
- Many clients on same mount? → Check if network bandwidth on EC2 is saturated

**Step 4 — Fix options**

| Fix | When to use |
|---|---|
| Switch to Elastic throughput | Spiky, variable batch workloads |
| Switch to Provisioned throughput | Sustained high throughput with known MB/s |
| Increase file system size (Bursting mode) | More stored data = higher baseline |
| Reduce file operation frequency | Batch small writes into larger operations |

---

### Scenario 4: EFS vs S3 — when would you choose EFS for a data pipeline?

**Choose EFS when:**

| Requirement | Why EFS |
|---|---|
| Multiple pipeline nodes write to shared output | EFS supports concurrent NFS writes |
| Application reads/writes files like a local disk | POSIX-compliant (Linux file operations) |
| Config/code files shared across containers | Instant propagation, no sync delay |
| Application needs directory hierarchy, file locking | NFS supports these natively |
| Low-latency shared file access needed | EFS latency < S3 API latency |

**Choose S3 when:**

| Requirement | Why S3 |
|---|---|
| Data lake storage at petabyte scale | S3 scales massively, much cheaper |
| Downstream analytics with Athena/Redshift | These services query S3 natively |
| Durable archival storage | S3 Glacier is very cheap |
| Object/file access via API | No NFS client needed |

**Rule of thumb:**
> If your code uses `open('/path/file.csv')` syntax → EFS
> If your code uses `s3://bucket/key` syntax → S3

---

### Scenario 5: Your EFS burst credits ran out. How do you fix it without recreating the file system?

**Immediate options (no recreation needed):**

**Option 1 — Switch to Elastic Throughput (best for variable workloads)**
- Go to EFS Console → File System → Edit → Throughput Mode → Elastic
- Takes effect immediately
- Pay per GB transferred (more expensive per MB/s, but no capacity planning)

**Option 2 — Switch to Provisioned Throughput (best for consistent high load)**
- Go to EFS Console → File System → Edit → Throughput Mode → Provisioned
- Set the MB/s you need (e.g., 100 MB/s)
- Fixed monthly cost for the provisioned throughput

**Option 3 — Wait for credits to recover (only if workload is truly occasional)**
- If your heavy batch runs once a week and credits recover in between → no change needed
- Monitor `BurstCreditBalance` metric to see if it's recovering between jobs

**What NOT to do:**
- Don't recreate the file system — that would require migrating all data
- Don't just increase file system size to get more burst credits — that works but costs more in storage charges

---

### Scenario 6: How do you secure EFS so only specific EC2 instances can access it?

**Layer 1 — Security Groups (network level)**

Create a security group for EFS mount targets:
- Inbound rule: Port 2049 (NFS) from EC2 security group only
- No other inbound rules

Attach this security group to all EFS mount targets.

EC2 instances in the allowed security group can mount EFS. Others cannot.

**Layer 2 — IAM (API + mount-level)**

Create an EFS file system policy:
```json
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::account-id:role/data-pipeline-role"},
  "Action": ["elasticfilesystem:ClientMount", "elasticfilesystem:ClientWrite"],
  "Resource": "arn:aws:elasticfilesystem:region:account:file-system/fs-123"
}
```

**Layer 3 — EFS Access Points (directory-level)**

Each application gets its own Access Point with its own root directory:
- App A gets `/data/app-a` via Access Point A
- App B gets `/data/app-b` via Access Point B
- Neither can traverse up to the root

**Layer 4 — Encryption**
- Enable encryption at rest using KMS (set at creation)
- Enable `tls` option when mounting for encryption in transit

**Combined result:** Only specific IAM roles using specific security groups can mount EFS, and each app can only see its own directory.

---

### Scenario 7: EFS is too expensive for your use case. How do you optimize cost?

**Cost drivers in EFS:**
- Storage per GB in Standard class
- Storage per GB in IA class (cheaper)
- Data transfer (throughput costs in Elastic mode)
- Provisioned throughput (if using that mode)

**Optimization steps:**

| Step | Action | Saving |
|---|---|---|
| Enable Lifecycle Management | Auto-move files not accessed in 30+ days to IA | Up to 85% on cold data |
| Use One Zone storage class | Stores in single AZ (not multi-AZ) | ~47% cheaper |
| Use Bursting mode | Only pay for storage, not throughput | Saves vs Provisioned if throughput is low |
| Delete unused files | Old logs, temp files | Direct storage reduction |
| Use S3 instead | For pure data lake files | S3 is 3–5x cheaper per GB |

**When EFS is NOT the right choice (use S3 instead):**
- Storing analytical datasets → S3 is much cheaper
- Pipeline output for downstream Athena/Redshift → S3
- Long-term archival → S3 Glacier

---

## Quick Reference — EFS Cheat Sheet

| Question | Answer |
|---|---|
| Protocol used | NFSv4.1 |
| Multi-AZ? | Yes — data replicated across AZs by default |
| Shared by multiple instances? | Yes — that's the primary use case |
| Auto-scales? | Yes — no capacity planning |
| Performance modes | General Purpose (default), Max I/O |
| Throughput modes | Bursting, Provisioned, Elastic |
| Storage classes | Standard (frequent), IA (infrequent) |
| Auto-move to IA | Lifecycle Management (e.g., after 30 days) |
| Secure per-app access | EFS Access Points |
| Encryption at rest | KMS |
| Encryption in transit | TLS (use `-o tls` when mounting) |
| NFS port | 2049 |
| EFS vs EBS | EFS = shared multi-instance; EBS = single instance |
| EFS vs S3 | EFS = POSIX file system; S3 = object storage |
| Burst credits exhausted fix | Switch to Elastic or Provisioned throughput |
