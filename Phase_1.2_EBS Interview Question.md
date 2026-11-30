# Phase 1.2 — Amazon EBS Interview Questions

---

## Section A — Core Concepts (Must Know)

---

### 1. What is Amazon EBS?

Amazon EBS (Elastic Block Store) is a **persistent block storage service** for AWS EC2 instances.

Think of it like a hard drive you plug into a server — except it lives in AWS and connects over the network.

**Key idea:** EBS gives raw block-level storage that an EC2 instance can use as a disk — for OS, databases, application data, or file systems.

**Why it matters for data engineers:**
- Hosts databases (Postgres, MySQL, Oracle) used by pipelines
- Stores Spark temp/shuffle data
- Holds Airflow metadata and logs
- Root disk for all EC2-based processing servers

---

### 2. EBS vs Instance Store — What is the difference?

This is a very common interview question. The core difference is **persistence**.

| Feature | Amazon EBS | Instance Store |
|---|---|---|
| Storage Type | Network-attached block storage | Local disk on the physical host |
| Persistence | Survives stop/start | Lost when instance stops or terminates |
| Durability | Replicated within the AZ | No replication |
| Performance | Predictable, provisioned | Very high (direct hardware) |
| Resize / Detach | Yes | No |
| Backup (Snapshots) | Yes | No |
| Cost | Pay per GB + IOPS | Included in instance price |
| Best For | Databases, OS, critical data | Cache, temp data, shuffle files |

**Simple memory line:**
> EBS = permanent hard drive. Instance Store = RAM-like temporary disk.

**Data engineering context:**
- Use EBS for anything you can't afford to lose (Airflow DB, pipeline state, configs)
- Use Instance Store for Spark shuffle or temp files where speed matters and data is regeneratable

---

### 3. What are EBS volume types and when to use each?

There are two categories: **SSD** (for IOPS-heavy) and **HDD** (for throughput-heavy).

| Volume Type | Category | Key Characteristics | When to Use |
|---|---|---|---|
| **gp3** | SSD | Baseline 3,000 IOPS; independently set IOPS & throughput; cost-effective | Default choice — app servers, databases, boot volumes |
| **gp2** | SSD | IOPS tied to volume size; burst model | Legacy workloads only; prefer gp3 |
| **io2** | Provisioned IOPS SSD | Very high IOPS; 99.999% durability; consistent low latency | Mission-critical DBs (Oracle, SAP HANA, large OLTP) |
| **io1** | Provisioned IOPS SSD | High IOPS; lower durability than io2 | Older high-performance workloads; io2 now recommended |
| **st1** | Throughput Optimized HDD | High throughput; sequential reads; lower IOPS | Big data, ETL pipelines, log processing, data warehouses |
| **sc1** | Cold HDD | Lowest cost; infrequent access | Archival data, cold logs, rarely queried datasets |

**Quick decision rule:**
- Random reads/writes → SSD (gp3 or io2)
- Large sequential scans → HDD (st1)
- Archive / cold data → sc1

---

### 4. What are IOPS and Throughput? How are they different?

Both measure storage performance, but they measure different things.

**IOPS (Input/Output Operations Per Second)**
- Counts how many read/write operations per second
- Matters for: databases, OLTP, small random file access
- Example: 3,000 IOPS = 3,000 read or write operations every second

**Throughput (MB/s)**
- Measures how much data moves per second
- Matters for: sequential reads, big data scans, ETL jobs
- Example: 500 MB/s = 500 megabytes of data transferred per second

**Relationship:**
```
Throughput = IOPS × I/O Block Size
```
If your block size is 256 KB and IOPS is 2,000 → Throughput = 500 MB/s

**Data engineering context:**
- Database queries → IOPS matters (many small random reads)
- Spark reading large files → Throughput matters (sequential scans)

---

### 5. What is an EBS Snapshot and how does it work?

An EBS Snapshot is a **point-in-time backup** of an EBS volume, stored in Amazon S3.

**How it works:**

1. **First snapshot** — copies all used blocks from the volume to S3
2. **Subsequent snapshots** — incremental; only changed blocks are stored
3. AWS tracks block history internally, so any snapshot can fully restore a volume
4. **Restoring** — creates a new EBS volume from the snapshot
5. Data is lazily loaded (accessed from S3 on first read; use Fast Snapshot Restore to pre-warm)

**Key properties:**
| Feature | Detail |
|---|---|
| Type | Incremental block-level backup |
| Storage | Amazon S3 (managed by EBS service) |
| Cost | Pay only for changed blocks |
| Cross-region | Yes — copy snapshot to another region |
| Cross-account | Yes — share snapshot with another AWS account |
| Encryption | Inherits KMS encryption from volume |

**Practical example:**
Nightly snapshot of a production database volume. If corruption occurs Monday morning, restore from Sunday night's snapshot in minutes.

---

### 6. Are snapshots incremental? How can each snapshot restore a full volume then?

Yes — snapshots are **incremental**.

After the first full backup, only changed blocks are stored. This reduces cost and speeds up backup time.

**But here is the smart part:**
AWS maintains an internal block map linking each snapshot back through the chain. So when you restore from snapshot #5, AWS knows exactly which blocks came from snapshots 1, 2, 3, 4, and 5 — and assembles a complete volume.

You delete any individual snapshot and AWS keeps the data intact if other snapshots depend on those blocks.

**Simple analogy:**
> Think of it like Git commits — each commit stores only the diff, but checkout gives you the full file.

---

### 7. How is EBS data encrypted?

EBS uses **AES-256 encryption** managed through **AWS KMS** (Key Management Service).

**What gets encrypted:**
- Data at rest on the volume
- Data in transit between the volume and EC2 instance
- All snapshots created from the volume
- All volumes created from an encrypted snapshot

**How it works:**
AWS uses envelope encryption — KMS generates a data key, which encrypts your data. The data key itself is encrypted by the KMS master key.

**Options:**
- AWS-managed key (default, no extra cost)
- Customer-managed KMS key (full control over rotation, access policy, audit)

**Important:** Encryption is set at volume creation. You cannot encrypt an existing unencrypted volume directly — you create a snapshot, copy it with encryption enabled, then create a new encrypted volume.

---

### 8. What happens to EBS when EC2 is stopped or terminated?

| Action | EBS Root Volume | Additional EBS Volumes | Instance Store |
|---|---|---|---|
| **Stop** | Persists | Persists | **Data lost** |
| **Reboot** | Persists | Persists | Persists |
| **Hibernate** | Persists + RAM saved to EBS | Persists | Data lost |
| **Terminate** | **Deleted by default** | Preserved by default | Data lost |

**Key point:** The "Delete on Termination" flag controls the root EBS behavior on termination.
- Default for root volume = **true** (deleted)
- Default for additional volumes = **false** (preserved)

You can change this flag when launching or modifying the instance.

---

### 9. Can you resize an EBS volume without downtime?

Yes. Using **Elastic Volumes**, you can:
- Increase size
- Change volume type (e.g., gp2 → gp3)
- Increase IOPS or throughput

All without detaching the volume or stopping EC2.

**Important:** After resizing, you must extend the file system inside the OS to use the new space.
```bash
# For ext4
sudo resize2fs /dev/xvdf

# For xfs
sudo xfs_growfs /data
```

**Limitation:** You can only increase size, never decrease it.

---

### 10. What is EBS Multi-Attach?

Multi-Attach allows a **single io1 or io2 EBS volume** to be attached to **multiple EC2 instances simultaneously** within the **same Availability Zone**.

**Use case:** Clustered applications that need shared block storage — for example, Oracle RAC or clustered databases.

**Important limitations:**
- Only works with io1/io2 volume types
- Maximum 16 instances can share the volume
- All instances must be in the same AZ
- Requires a cluster-aware file system (not standard ext4/XFS)
- Not a general-purpose file sharing solution — use EFS for that

**Memory line:**
> Multi-Attach = shared block storage for clustered apps. EFS = shared file storage for general use.

---

## Section B — Scenario-Based Questions

---

### Scenario 1: Your database is hitting IOPS limits and queries are slowing down. How do you fix it?

**Signs of the problem:**
- Slow query times
- High `VolumeQueueLength` in CloudWatch
- `BurstBalance` dropping to 0 (on gp2)

**Step 1 — Identify the bottleneck**
Check CloudWatch metrics:
- `VolumeReadOps`, `VolumeWriteOps` — are you hitting the IOPS limit?
- `VolumeQueueLength` > 1 means disk I/O is backing up
- `BurstBalance` near 0 on gp2 means burst credits exhausted

**Step 2 — Fix options**

| Solution | When to use |
|---|---|
| Migrate from gp2 → gp3 | gp2 is IOPS-constrained; gp3 gives 3,000 baseline IOPS free |
| Increase IOPS on gp3 | Cost-effective way to provision more IOPS |
| Migrate to io2 | Need very high consistent IOPS with 99.999% durability |
| Add read replica | Distribute read load across multiple instances |
| Cache hot data | Use ElastiCache to reduce disk reads |

**Example:**
gp2 volume at 100 GB → only 300 IOPS baseline. Migrating to gp3 gives 3,000 IOPS free and you can provision up to 16,000.

---

### Scenario 2: You need to move a production EBS snapshot from us-east-1 to eu-west-1 for disaster recovery. Walk through the steps.

**Step-by-step:**

1. Take a snapshot of the EBS volume in us-east-1
2. Go to EC2 Console → Snapshots → Select the snapshot
3. Choose "Copy Snapshot" → select destination region eu-west-1
4. Enable encryption if required (you can change encryption key during copy)
5. Wait for the copy to complete in eu-west-1
6. In eu-west-1, create an EBS volume from the copied snapshot when needed for DR

**What to know:**
- Snapshot copy is an async operation — large volumes take time
- You pay for data transfer across regions
- Each region maintains its own independent copy
- The destination snapshot is fully independent (no link back to source)

---

### Scenario 3: An EC2 instance running your ETL pipeline has a full disk. SSH is unresponsive. How do you recover?

**What happened:** Spark shuffle files or logs filled the root EBS volume. OS can't write, SSH daemon fails.

**Recovery steps:**

1. Stop the EC2 instance (not terminate)
2. Detach the root EBS volume
3. Launch a temporary EC2 instance (rescue instance) in the same AZ
4. Attach the problem volume to the rescue instance as a secondary disk (e.g., `/dev/xvdf`)
5. Mount it: `sudo mount /dev/xvdf1 /mnt/recovery`
6. Delete large files: Spark shuffle in `/tmp`, logs in `/var/log`
7. Unmount and detach
8. Reattach to original instance as root volume
9. Start the original instance — SSH works again

**Prevention:**
| Root Cause | Long-term Fix |
|---|---|
| Spark shuffle on root disk | Set `spark.local.dir` to a separate mounted EBS |
| Logs growing unbounded | Configure log rotation |
| Data landing on root | Mount separate data volume for pipeline output |
| Root volume too small | Increase root EBS size on new instances via AMI |

---

### Scenario 4: Your team wants daily automated backups of all EBS volumes. How do you implement this?

**Solution: AWS Data Lifecycle Manager (DLM)**

DLM automates snapshot creation, retention, and deletion.

**How to set it up:**
1. Create a DLM lifecycle policy
2. Target EBS volumes by tag (e.g., `backup=true`)
3. Set schedule (e.g., daily at 2 AM)
4. Set retention (e.g., keep last 7 snapshots)

**What you get:**
- Automatic daily snapshots across all tagged volumes
- Automatic deletion of old snapshots (cost control)
- Cross-region copy supported
- No manual intervention needed

**Additional consideration:**
For application-consistent backups (database integrity), quiesce writes before snapshot:
- Flush DB buffer: `FLUSH TABLES WITH READ LOCK` (MySQL)
- Or use AWS Backup for managed application-consistent snapshots

---

### Scenario 5: You need shared storage between multiple EC2 instances in different Availability Zones. Would you use EBS?

**Short answer: No. Use EFS instead.**

**Why EBS doesn't work here:**
- EBS volumes are locked to a single AZ
- Multi-Attach (io2) only works within the same AZ
- Multi-Attach requires cluster-aware file systems — not general purpose

**Correct solution:**
Use **Amazon EFS** (Elastic File System):
- Automatically spans multiple AZs
- Multiple EC2 instances mount it simultaneously using NFS
- No capacity planning needed
- POSIX-compliant file system

**Decision rule:**
| Requirement | Use |
|---|---|
| Single EC2 needs persistent disk | EBS |
| Clustered app in same AZ needs shared block storage | EBS Multi-Attach (io2) |
| Multiple EC2 in different AZs need shared files | EFS |
| Object storage / data lake | S3 |

---

### Scenario 6: gp2 vs gp3 — your manager asks why you should migrate. What do you say?

**Simple answer:**

gp3 is strictly better than gp2 for most workloads:

| Factor | gp2 | gp3 |
|---|---|---|
| Baseline IOPS | 3 IOPS per GB (burst model) | 3,000 IOPS regardless of size |
| Max IOPS | 16,000 | 16,000 |
| Throughput | Up to 250 MB/s | Up to 1,000 MB/s |
| IOPS provisioning | Tied to volume size | Independent of size |
| Cost | Baseline | ~20% cheaper than gp2 |

**Example:**
A 100 GB gp2 volume gives only 300 IOPS. The same 100 GB gp3 gives 3,000 IOPS — 10x more — at a lower price.

**Migration steps:**
1. Go to EC2 → Volumes → Modify Volume
2. Change type from gp2 to gp3
3. Optionally set IOPS and throughput
4. No downtime required

---

### Scenario 7: How do you encrypt an existing unencrypted EBS volume?

You cannot directly encrypt a live unencrypted volume. The process is:

1. Create a snapshot of the unencrypted volume
2. Copy the snapshot with **encryption enabled** (choose KMS key)
3. Create a new EBS volume from the encrypted snapshot
4. Stop the EC2 instance
5. Detach the original unencrypted volume
6. Attach the new encrypted volume
7. Start the instance

**Result:** Volume is now encrypted. All future snapshots from it are automatically encrypted.

**Pro tip:** Enable account-level EBS encryption by default in your AWS region settings. This ensures all new volumes are encrypted automatically — no need to remember.

---

## Quick Reference — EBS Cheat Sheet

| Question | Answer |
|---|---|
| Default volume type | gp3 |
| Max volume size | 64 TB |
| Snapshots stored where | Amazon S3 (managed by EBS) |
| Snapshots incremental? | Yes — after first full copy |
| Encrypt existing volume directly? | No — snapshot → copy with encryption → new volume |
| Cross-region snapshot? | Yes — manual copy |
| Multi-AZ volume? | No — EBS is single-AZ |
| Resize without downtime? | Yes — Elastic Volumes |
| Multi-Attach supported on? | io1 and io2 only, same AZ |
| Delete on termination default (root)? | True (deleted) |
| Delete on termination default (extra)? | False (preserved) |
