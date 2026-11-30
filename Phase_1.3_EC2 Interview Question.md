# Phase 1.3 — Amazon EC2 Interview Questions

---

## Section A — Core Concepts (Must Know)

---

### 1. What is Amazon EC2 and where does it fit in cloud architecture?

Amazon EC2 (Elastic Compute Cloud) is AWS's **virtual server service** — it gives you resizable compute capacity in the cloud.

It is **Infrastructure as a Service (IaaS)**: you get full control over OS, CPU, memory, storage, and networking.

**Where it fits:**
```
EC2 (Compute) ← connects to → EBS (storage), EFS (shared files), S3 (object store)
                             → VPC, Subnets, Load Balancers (networking)
                             → IAM, Security Groups (security)
```

**Why data engineers use EC2:**
- Running Spark, Flink, or Hadoop clusters
- Hosting Airflow schedulers and workers
- Self-managed databases (Postgres, MySQL, MongoDB)
- Custom ETL tools that need OS-level access
- Long-running batch processing jobs

---

### 2. What are EC2 instance types and how do you choose one?

EC2 instances are grouped into **families**, each optimized for a different workload type.

| Family | Optimization | Key Instances | Data Engineering Use |
|---|---|---|---|
| **General Purpose (t, m)** | Balanced CPU + memory | m5, m6i, t3 | Airflow workers, dev servers |
| **Compute Optimized (c)** | High vCPU | c5, c6i | ETL-heavy batch jobs, data transformation |
| **Memory Optimized (r, x)** | Large RAM | r5, r6i, x2i | Spark in-memory processing, caching |
| **Storage Optimized (i, d, h)** | High disk I/O | i3, d3 | Kafka brokers, HDFS nodes, NoSQL DBs |
| **Accelerated (p, g, inf, trn)** | GPU / ML chips | p3, g5, inf2 | ML training, AI inference |

**How to choose:**
- Ask: What is the bottleneck? CPU? Memory? Disk? Network?
- Use CloudWatch metrics on existing instances to right-size
- Start with general purpose; upgrade based on what gets exhausted first

**Common data engineering choices:**
| Workload | Instance Family |
|---|---|
| Spark driver / executor | r5 or r6i (memory) |
| Heavy ETL transformation | c5 or c6i (compute) |
| Airflow scheduler | m5 (balanced) |
| Kafka broker | i3 or d3 (storage) |
| ML feature engineering | r or p family |

---

### 3. What are EC2 pricing models and when do you use each?

| Model | How it works | Cost | Best For |
|---|---|---|---|
| **On-Demand** | Pay per second, no commitment | Highest | Dev/test, unpredictable workloads, short-term |
| **Reserved Instances** | 1–3 year commitment to instance type/region | Up to 72% off | Steady, always-on servers (Airflow scheduler, DBs) |
| **Savings Plans** | 1–3 year commitment on $/hr spend (flexible across types) | Similar to RI | Stable usage with changing instance needs |
| **Spot Instances** | Spare AWS capacity at deep discount; can be interrupted | Up to 90% off | Batch jobs, Spark workers, interruptible ETL |

**Data engineering examples:**
| Workload | Best pricing model |
|---|---|
| Production Airflow scheduler (always-on) | Reserved or Savings Plan |
| Spark batch workers (interruptible) | Spot |
| Development and testing | On-Demand |
| Long-running analytics service | Savings Plan |

**Spot key rule:** AWS gives 2-minute warning before termination. Design workloads to checkpoint and handle interruption.

---

### 4. What is an AMI and how is it used?

An AMI (Amazon Machine Image) is a **pre-configured template** to launch EC2 instances.

**What an AMI contains:**
- Operating System (Linux, Windows)
- Pre-installed software and libraries
- System configuration
- Root volume snapshot

**How it works:**
1. You choose an AMI when launching an instance
2. AWS creates the root EBS volume from the AMI's snapshot
3. Instance boots with that OS + software already installed

**Why AMIs matter for data engineers:**
- **Golden image strategy** — bake all dependencies (Python, Spark, Airflow) into a custom AMI
- Ensures every new instance launches identically
- Speeds up Auto Scaling (no install time)
- Used for disaster recovery (rebuild from known-good AMI)

**Types:**
- AWS-provided (Amazon Linux, Ubuntu, Windows Server)
- AWS Marketplace (pre-built commercial/open-source solutions)
- Custom AMI (your own built from an existing instance)

---

### 5. What is User Data in EC2 and how is it used?

User Data is a **script that runs automatically when an EC2 instance launches for the first time**.

It runs as root during boot, so you can install packages, configure software, download files from S3, and start services.

**Common uses in data engineering:**
```bash
#!/bin/bash
# Install Python packages
pip install apache-airflow boto3 pandas

# Download config from S3
aws s3 cp s3://my-configs/airflow.cfg /home/ec2-user/airflow/

# Start service
systemctl start airflow-webserver
```

**Key point:** User Data runs only once on first launch, not on reboot or restart.

For repeated configuration or updates, use **Systems Manager (SSM) Run Command** or configuration management tools (Ansible, Chef).

---

### 6. What is the EC2 instance lifecycle?

| State | What Happens | EBS | Instance Store |
|---|---|---|---|
| **Launch** | Instance starts from AMI | Root volume created | Available (if supported) |
| **Running** | Instance is active | Mounted and accessible | Accessible |
| **Stop** | Compute released; instance goes to stopped state | **Data persists** | **Data lost** |
| **Start** | Instance may move to new host | Same EBS re-attached | New empty store |
| **Reboot** | OS restart on same host | Persists | Persists |
| **Hibernate** | RAM contents saved to EBS root volume | Persists + RAM saved | Data lost |
| **Terminate** | Instance permanently deleted | Root deleted by default | Data lost |

**Hibernate use case:**
Resume a heavy Spark session from exactly where it was without re-loading data into memory.

---

### 7. What are placement groups and when do you use them?

Placement groups control **where AWS physically places your instances** to optimize for performance or availability.

| Type | What it does | Best For |
|---|---|---|
| **Cluster** | Places instances close together on same hardware in one AZ | Ultra-low latency between nodes (Spark cluster, HPC, MPI workloads) |
| **Spread** | Places each instance on separate hardware | High availability for critical small instance counts |
| **Partition** | Distributes across logical partitions (separate racks) | Large distributed systems like Kafka, HDFS, Cassandra |

**Decision guide:**
- Need fast network between Spark nodes → **Cluster**
- Running 5 critical coordinator nodes that must not all fail together → **Spread**
- Running 50-node Kafka cluster → **Partition**

**Key limitation:** Cluster placement group only works within a single AZ.

---

### 8. What is an Auto Scaling Group (ASG)?

An ASG is a service that **automatically adds or removes EC2 instances** based on demand or schedules.

**How it works:**
1. You define min/max/desired instance count
2. You attach scaling policies (based on CloudWatch metrics like CPU)
3. ASG launches or terminates instances to meet the target

**Scaling policy types:**
| Policy | How it works |
|---|---|
| **Target Tracking** | Maintain a metric at a target (e.g., CPU = 60%) |
| **Step Scaling** | Add/remove X instances when metric crosses thresholds |
| **Scheduled Scaling** | Pre-scale before known high-traffic periods |

**Data engineering use cases:**
- Scale Spark worker EC2s up during nightly batch jobs, down after
- Keep Airflow workers at min during off-peak, scale up during business hours
- Auto-replace failed nodes in a data processing cluster

**Key behavior:** ASG uses a **Launch Template** (or Launch Configuration) + an AMI to know exactly what to launch.

---

### 9. What are Elastic Network Interfaces (ENIs)?

An ENI is a **virtual network card** that you can attach to an EC2 instance.

Every EC2 instance has at least one ENI (the primary). You can attach additional ENIs for:
- Multiple IP addresses on one instance
- Separating management traffic from data traffic
- Moving a network identity between instances (by detaching/reattaching the ENI)

**Key properties:**
- Has a private IP (stays with the ENI, not the instance)
- Can have an Elastic IP (EIP) attached
- Bound to a specific subnet (and therefore AZ)

**Data engineering use case:**
A database failover — detach the ENI from the failed instance and attach it to a hot standby. Clients using the ENI's private IP don't need any reconfiguration.

---

### 10. What is the Instance Metadata Service (IMDS)?

IMDS is an internal AWS endpoint every EC2 instance can query to learn about itself — without hardcoding credentials.

**Endpoint:** `http://169.254.169.254/latest/meta-data/`

**What you can get:**
- Instance ID, instance type, region, AZ
- IAM role credentials (temporary access keys)
- AMI ID, hostname, security groups

**Why it matters:**
Any code running on EC2 (Python scripts, Spark jobs) can automatically get credentials from IMDS without you putting access keys in the code.

```python
import boto3
# boto3 automatically uses IMDS to get credentials
s3 = boto3.client('s3')
```

**IMDSv2 (current standard):**
Requires a session token to prevent SSRF attacks. AWS recommends enforcing IMDSv2 for all new instances.

---

### 11. Vertical vs Horizontal scaling — what is the difference?

| Aspect | Vertical (Scale Up) | Horizontal (Scale Out) |
|---|---|---|
| How | Move to a bigger instance type | Add more instances |
| Downtime | Usually needs stop/start | No downtime (with load balancer) |
| Limit | Instance size ceiling | Near unlimited |
| Cost | Higher per-instance cost | Distributed cost |
| Fault Tolerance | Low (single point) | High (spread across instances) |
| Best For | Databases, monolithic apps | Stateless workloads, Spark workers |

**Data engineering examples:**
- Spark driver OOM → scale up to larger r-family instance (vertical)
- ETL workload grows → add more Spark worker nodes to cluster (horizontal)

---

## Section B — Scenario-Based Questions

---

### Scenario 1: An EC2 instance running your Airflow worker is unreachable via SSH. How do you troubleshoot?

**Work through layers — infrastructure → network → OS → disk:**

**Step 1 — Check instance state**
EC2 Console: Is the instance running? Status checks: 1/2 or 2/2?
- If 1/2 (system check failed) → AWS hardware issue → stop/start to move to new host
- If 2/2 (all checks pass) → problem is at OS or network level

**Step 2 — Check Security Group**
Is port 22 open from your IP?
- Check if someone changed the inbound rule
- If working from a new IP, add it temporarily

**Step 3 — Check disk space**
Airflow logs + Spark temp files commonly fill the root disk.
- SSH fails because OS can't write system files
- Recovery: Stop instance → detach root EBS → attach to rescue instance → delete large files → reattach → start

**Step 4 — Check CPU exhaustion**
A stuck ETL job may pin CPU at 100%, making SSH unresponsive.
- CloudWatch shows CPUUtilization near 100%
- Fix: Force reboot from EC2 console

**Step 5 — Check network routing**
Instance in private subnet without NAT gateway won't reach internet.
- Check route table — does it have a route to NAT or Internet Gateway?

**Answer summary:**
> I check status checks, security group rules, disk usage (very common for data nodes), CPU exhaustion, and network routing — in that order.

---

### Scenario 2: Your Spark ETL EC2 instance shows high CPU (95%+) and jobs are very slow. How do you handle it?

**Step 1 — Confirm the issue**
CloudWatch → EC2 → CPUUtilization > 90% sustained over 5+ minutes.

**Step 2 — Identify the cause**

| Cause | Sign | Fix |
|---|---|---|
| Wrong instance type | CPU-bound workload on memory-optimized instance | Move to c-family |
| Too many concurrent Spark jobs | Multiple DAGs triggered at same time | Limit Airflow concurrency |
| Infinite loop or stuck job | PID consuming 100% single CPU | Kill the process |
| JVM GC overhead | Spark logs show heavy GC | Increase executor memory |
| Over-parallelized job | Too many threads competing | Reduce parallelism |

**Step 3 — Immediate fix**
- Kill stuck job: `kill -9 <pid>`
- Reboot if OS-level issues

**Step 4 — Long-term fix**
- Right-size: move from m5.large to c5.2xlarge if CPU-bound
- Use Auto Scaling to add more worker nodes
- Separate Airflow scheduler from workers (run on different instances)
- Move batch jobs to Spot instances to reduce load on main server

---

### Scenario 3: Disk is full on EC2 running your data pipeline. How do you recover and prevent recurrence?

**Immediate recovery (SSH works):**
```bash
# Check which directory is full
df -h
du -sh /var/* | sort -h
du -sh /tmp/*

# Clear Spark temp files
rm -rf /tmp/spark-*

# Clear old logs
journalctl --vacuum-time=7d
find /var/log -name "*.log" -mtime +7 -delete
```

**Immediate recovery (SSH does NOT work — disk too full):**
1. Stop EC2 instance
2. Detach root EBS volume
3. Launch temporary rescue EC2 in same AZ
4. Attach the problem volume as secondary disk (`/dev/xvdf`)
5. Mount it: `sudo mount /dev/xvdf1 /mnt/recovery`
6. Delete large files
7. Unmount, detach, reattach to original instance as root
8. Start original instance

**Long-term prevention:**

| Root Cause | Fix |
|---|---|
| Spark shuffle on root | Set `spark.local.dir=/data/spark-tmp` (separate EBS) |
| Logs unbounded | Configure logrotate or ship to CloudWatch/S3 |
| Pipeline output on root | Write output to S3 or separate mounted EBS volume |
| Root volume too small | Use larger root EBS in AMI (100 GB+) |

---

### Scenario 4: You are designing a Spark cluster on EC2 for cost efficiency. What is your approach?

**Design decisions:**

**Instance selection:**
- Driver node: On-Demand r5.2xlarge (memory-heavy, cannot lose it)
- Worker nodes: Spot r5.xlarge (cheap, can be interrupted, tasks retry)

**Cluster configuration:**
- Use Auto Scaling Group for workers
- Set `minCapacity=2`, `maxCapacity=20`
- Scale out based on YARN memory available metric

**Fault tolerance:**
- Driver on On-Demand → prevents job loss
- Data in S3 → no data tied to instances
- Spark checkpointing enabled → restart workers resume from checkpoint

**Spot interruption handling:**
- Listen for 2-minute termination notice via EC2 metadata
- Drain YARN node gracefully before termination

**Cost optimization:**
- Use Spot for 80–90% of capacity
- Mix multiple instance types in the ASG for better Spot availability
- Terminate cluster after job completion (transient cluster pattern)

**Result:** 70–80% cost savings vs all On-Demand, same job reliability.

---

### Scenario 5: You need to automate EC2 instance setup (install Python, download config from S3, start Airflow). How?

**Two approaches:**

**Approach 1 — User Data (simple, one-time setup)**
```bash
#!/bin/bash
# Runs once at first launch
yum update -y
pip3 install apache-airflow==2.8.0 boto3 pandas

# Download config from S3
aws s3 cp s3://my-configs/airflow.cfg /home/ec2-user/airflow/airflow.cfg

# Start Airflow
su - ec2-user -c "airflow standalone &"
```
Add this in EC2 Launch Template as User Data.

**Approach 2 — Custom AMI (best for Auto Scaling)**
1. Launch a base EC2 instance
2. SSH in, install everything manually
3. Create a custom AMI from that instance
4. Use the AMI in your Auto Scaling Group

New instances launch with everything pre-installed — no install time, faster scaling.

**Which to use:**
- Simple one-time setup → User Data
- Fast scaling with consistent environments → Custom AMI
- Complex ongoing configuration → Systems Manager + Ansible/Chef

---

### Scenario 6: Spot instance terminates mid-job. How do you design to handle this?

**Core principle:** Make your workload stateless and checkpoint progress externally.

**Design checklist:**

| Principle | How to implement |
|---|---|
| Data in S3, not instance | Write all output to S3; read all input from S3 |
| Checkpoint progress | Spark streaming: `checkpointLocation` in S3 |
| Use ASG to replace instances | ASG automatically launches new Spot when one is terminated |
| Mix Spot + On-Demand | 1 On-Demand + N Spot keeps cluster alive during interruptions |
| Handle 2-min warning | Poll `http://169.254.169.254/latest/meta-data/spot/termination-time` |
| Graceful shutdown | Drain YARN node before termination; complete in-flight tasks |

**Example architecture for Spark on Spot:**
```
S3 Input → Spark Cluster (1 On-Demand Driver + 10 Spot Workers) → S3 Output
                              ↕
                    ASG replaces terminated workers
                    Checkpoint in S3 prevents data loss
```

If 3 workers are interrupted → ASG launches 3 replacements → Spark retries their tasks → job completes.

---

### Scenario 7: Instance was accidentally terminated. How do you recover?

**What you can do depends on what existed before termination:**

| What existed | Recovery path |
|---|---|
| AMI or snapshot existed | Launch new instance from AMI; re-attach preserved EBS volumes |
| Auto Scaling Group in use | ASG automatically launches replacement immediately |
| Data was in S3/RDS/EFS | Just relaunch compute — data is unaffected |
| Only instance store was used | Data is gone — no recovery |

**Practical steps:**
1. Check if a recent AMI or EBS snapshot exists
2. Launch new EC2 from that AMI
3. Reattach any additional EBS volumes that were preserved
4. Reassign Elastic IP (if one was used)
5. Restore configuration via User Data or pull from S3

**Prevention:**
- Enable termination protection on critical instances
- Use ASGs so termination = auto replacement
- Store all valuable data in S3 or EBS (not instance store)
- Take regular AMI backups via Data Lifecycle Manager

---

## Quick Reference — EC2 Cheat Sheet

| Question | Answer |
|---|---|
| Instance for Spark workers | r5 or r6i (memory optimized) |
| Instance for heavy ETL | c5 or c6i (compute optimized) |
| Instance for Kafka | i3 (storage optimized) |
| Cheapest batch processing | Spot instances |
| Auto-replace terminated instances | Auto Scaling Group (ASG) |
| Script runs at first boot | User Data |
| Consistent environments for scaling | Custom AMI |
| Persist config across instance IDs | ENI (move network identity) |
| Get temp credentials on instance | IMDS (169.254.169.254) |
| Instances close together (Spark perf) | Cluster Placement Group |
| Instances on separate hardware (HA) | Spread Placement Group |
| Large Kafka/HDFS fault isolation | Partition Placement Group |
| Resume from RAM state | Hibernate |
| Data safe after stop? | Yes (EBS persists) |
| Data safe after terminate? | Only if EBS "Delete on Termination" = false |
