# Phase 2.5 — AWS Batch Interview Questions

---

## Section A — Core Concepts (Must Know)

---

### 1. What is AWS Batch and how does it work architecturally?

AWS Batch is a **fully managed batch computing service** that runs batch jobs (ETL scripts, data processing, ML jobs) without you managing servers or clusters.

**Simple mental model:**
> You say what to run and how much CPU/memory it needs. AWS Batch figures out when and where to run it.

**Architecture flow:**
```
Submit Job → Job Queue → Batch Scheduler → Compute Environment → EC2/Fargate launches → Container runs job → Resources removed
```

**Main components:**

| Component | What it is | Simple analogy |
|---|---|---|
| **Job** | The actual unit of work (ETL script, Spark job, Python script) | A task on your to-do list |
| **Job Definition** | Template describing HOW to run the job (image, CPU, memory, IAM role) | Recipe for the job |
| **Job Queue** | Waiting line where jobs sit until compute is available | Order queue in a restaurant |
| **Compute Environment** | The pool of EC2 or Fargate resources that execute jobs | The kitchen with chefs |

**Key benefit:**
- Zero infrastructure management
- Auto-scales to zero when no jobs are running (no idle costs)
- Runs thousands of jobs in parallel using array jobs

---

### 2. What is a Compute Environment and what types exist?

A Compute Environment (CE) defines **where and how jobs run** — the underlying infrastructure.

| Type | Who manages instances | Scaling | When to use |
|---|---|---|---|
| **Managed EC2** | AWS Batch (via Auto Scaling Group) | Auto-scales based on job demand | Most common — large jobs, Spot savings |
| **Unmanaged EC2** | You provision and manage instances | Manual | Special AMIs, networking, compliance needs |
| **Fargate** | AWS (serverless) | Per-job, fully automatic | Small/medium jobs, no server ops wanted |

**Managed EC2 — how scaling works:**
1. Jobs enter the queue
2. Batch calculates total vCPU/memory needed
3. Signals an Auto Scaling Group to launch EC2 instances
4. Instances run container jobs
5. After jobs complete → ASG terminates idle instances (scales to zero)

**EC2 vs Fargate comparison:**
| Factor | EC2 | Fargate |
|---|---|---|
| Workload size | Large, long-running, GPU jobs | Small to medium, short jobs |
| Cost optimization | Spot + On-Demand mix | Pay per job runtime |
| Customization | High (instance type, GPU, storage) | Limited |
| Startup time | Slower (needs instance provisioning) | Faster |

---

### 3. What is a Job Definition and how are containers used?

A Job Definition is a **reusable template** that tells Batch exactly how to run a job inside a container.

**What a Job Definition specifies:**

| Setting | Purpose | Example |
|---|---|---|
| Docker Image | What container to run | `123456789.dkr.ecr.us-east-1.amazonaws.com/etl-job:latest` |
| vCPU | CPU allocation | `4` |
| Memory | RAM allocation | `8192` MB |
| Command | Script or entrypoint to run | `python etl_pipeline.py` |
| IAM Job Role | Permissions to AWS services | Access S3, write to Redshift |
| Environment Variables | Runtime config | `ENV=prod`, `INPUT_PATH=s3://...` |
| Retry Strategy | Auto-retry on failure | Retry 3 times |
| Timeout | Max allowed runtime | 3600 seconds |

**How containers work in Batch:**
1. Batch pulls the Docker image from ECR
2. Launches a container on EC2 or Fargate
3. Injects environment variables and command
4. Container executes, writes output to S3
5. Container exits, resources are released

**Why this matters:**
Containers ensure every run uses identical dependencies and environment. No "works on my machine" issues.

---

### 4. How does job scheduling and prioritization work?

AWS Batch uses **Job Queues with priority numbers** to decide which jobs run first.

**Job state flow:**
```
SUBMITTED → PENDING → RUNNABLE → STARTING → RUNNING → SUCCEEDED / FAILED
```

| State | Meaning |
|---|---|
| SUBMITTED | Job sent to Batch |
| PENDING | Waiting for dependencies |
| RUNNABLE | Ready to run, waiting for compute resources |
| STARTING | EC2/Fargate is launching for this job |
| RUNNING | Job is actively executing |

**Priority system:**
- Each Job Queue has a priority number (higher = runs first)
- When compute is limited, Batch runs jobs from highest-priority queue first

**Example setup:**
| Queue | Priority | Usage |
|---|---|---|
| critical-jobs | 100 | End-of-day financial reports |
| standard-etl | 50 | Regular daily pipelines |
| dev-testing | 10 | Developer test runs |

A critical job submitted after a dev job still runs first.

**Within the same queue:** Jobs run in FIFO order (first submitted = first run).

---

### 5. What is an Array Job and when do you use it?

An Array Job lets you **run hundreds or thousands of copies of the same job in parallel**, each processing a different piece of data.

**How it works:**
- You submit one job with `arraySize = N`
- Batch creates N child jobs automatically
- Each child gets a unique environment variable: `AWS_BATCH_JOB_ARRAY_INDEX` (0 to N-1)
- Your code uses this index to decide which partition/file to process

**Example:**
You have 1,000 S3 files to process. Instead of submitting 1,000 jobs:
```python
# Submit one array job with size 1000
# In your container code:
import os
files = get_all_files_from_s3()
index = int(os.environ['AWS_BATCH_JOB_ARRAY_INDEX'])
process_file(files[index])
```

**When to use array jobs:**
- Processing many S3 files in parallel
- Running the same transformation across date partitions
- Parallel ML training runs with different hyperparameters
- Large-scale data validation across multiple tables

---

### 6. How is storage and data access handled for Batch jobs?

Batch jobs run as **stateless containers** — they have no permanent local disk. All persistent data must go to external storage.

| Storage Option | How jobs use it | Best for |
|---|---|---|
| **S3** | Read/write via AWS SDK or CLI in the container code | Input data, output results, logs |
| **EBS** | Attached to EC2 instances in the compute environment | Temp files, Spark shuffle data |
| **EFS** | Mounted into containers as a network file system | Shared reference data across many jobs |
| **Container local storage** | Ephemeral disk inside container | Scratch space (lost when container exits) |

**Standard data engineering pattern:**
```
S3 (input data) → Batch Container reads → processes → writes → S3 (output data)
```

**Key principle:**
Never store important data inside the container. If the container stops, that data is gone. Always write to S3 or EFS.

---

### 7. How is security handled in AWS Batch?

Security uses three distinct IAM roles — each with a different purpose:

| Role | What it does |
|---|---|
| **Service Role** | Allows AWS Batch itself to manage EC2, ASGs, and networking |
| **Instance Profile** | Allows EC2 instances in the compute environment to call AWS APIs |
| **Job Role (Task Role)** | Permissions for your container code to access S3, DynamoDB, Redshift, etc. |

**Network security:**
- Jobs run inside a **VPC** (not on public internet)
- Security groups control outbound traffic
- Use private subnets for sensitive workloads

**Container image security:**
- Store images in **Amazon ECR**
- Enable ECR image scanning for vulnerabilities
- IAM controls who can push/pull images

**Data protection:**
- S3 and EBS encryption for data at rest
- TLS in transit between container and S3

---

### 8. How does AWS Batch handle fault tolerance and retries?

**Built-in retry mechanism:**
In the Job Definition, configure `Retry Strategy`:
```json
{
  "attempts": 3,
  "evaluateOnExit": [
    {"onReason": "Host EC2*", "action": "RETRY"},   // retry on Spot interruption
    {"onExitCode": "1", "action": "FAILED"}          // fail immediately on code error
  ]
}
```

**Infrastructure fault tolerance:**
| Failure | Batch response |
|---|---|
| EC2 instance fails | Job rescheduled on another instance automatically |
| Spot interruption | Job retried on new capacity |
| Container crash | Job marked FAILED → triggers retry if configured |
| AZ outage | Batch uses multiple AZs in the compute environment |

**Application-level fault tolerance (your responsibility):**
- Write output to S3 so retry doesn't lose progress
- Make jobs **idempotent** — safe to run twice
- Use S3 checkpoints for long-running jobs

---

### 9. How do you monitor and debug Batch jobs?

**Monitoring layers:**

| Tool | What you see |
|---|---|
| AWS Batch Console | Job state, duration, failure reason |
| CloudWatch Logs | STDOUT/STDERR from container (error messages, stack traces) |
| CloudWatch Metrics | Runnable jobs count, running jobs, failed jobs |
| CloudWatch Alarms | Alert when jobs fail or queue is backed up |

**Debugging a failed job step-by-step:**
1. Go to Batch console → Jobs → find failed job
2. Check "Status reason" — often tells you the high-level issue (e.g., "Essential container exited")
3. Click on the job → find the CloudWatch log stream link
4. Open log stream → find the actual error/exception from your code
5. Check IAM role permissions if getting access denied
6. Check resource limits if getting OOM kill

---

## Section B — Scenario-Based Questions

---

### Scenario 1: Design a Batch job that processes 10,000 S3 files every night

**Requirements:**
- 10,000 Parquet files land in S3 by midnight
- Each file needs to be transformed and written to the Silver layer
- Must complete by 6 AM

**Design:**

**Step 1 — Compute Environment**
```
Type: Managed EC2
Instance type: m5.xlarge (4 vCPU, 16 GB) + Spot
Min vCPU: 0 (scales to zero when idle)
Max vCPU: 4000 (1,000 instances × 4 vCPU)
```

**Step 2 — Job Definition**
```json
{
  "image": "my-etl-container:latest",
  "vcpus": 4,
  "memory": 8192,
  "command": ["python", "transform.py"],
  "jobRoleArn": "arn:aws:iam::account:role/batch-etl-role",
  "retryStrategy": {"attempts": 2}
}
```

**Step 3 — Submit Array Job**
```python
import boto3
batch = boto3.client('batch')

batch.submit_job(
    jobName='nightly-transform',
    jobQueue='standard-etl',
    jobDefinition='etl-job-def',
    arrayProperties={'size': 10000}  # Batch creates 10,000 child jobs
)
```

**Step 4 — Container code uses index**
```python
import os
import boto3

files = list_all_s3_files('s3://raw-bucket/date=2026-01-10/')
index = int(os.environ['AWS_BATCH_JOB_ARRAY_INDEX'])
process_and_write(files[index], 's3://silver-bucket/')
```

**Result:** 10,000 jobs run in parallel. With 1,000 instances each handling 10 jobs, total runtime ≈ 10 × avg_job_time. Easily completes before 6 AM.

---

### Scenario 2: Jobs are stuck in RUNNABLE state. What do you check?

RUNNABLE means: **jobs are ready to run but no compute resources are available**.

**Check in this order:**

| Check | Command/Location | Why it matters |
|---|---|---|
| Compute Environment status | Batch Console → Compute Environments | CE must be `VALID` and `ENABLED` |
| Account vCPU limit | Service Quotas → EC2 | May have hit account-level limit |
| Instance availability | Check which instance types are configured | Some types may not be available in your AZ |
| Spot capacity | CloudWatch → Batch metrics | Spot may be unavailable; add On-Demand fallback |
| Subnet IP addresses | VPC Console → Subnets | Exhausted IPs prevent EC2 launch |
| Security group outbound rules | EC2 Console → Security Groups | EC2 needs outbound internet/VPC access to register with Batch |
| IAM role permissions | IAM Console | Batch service role needs `ec2:RunInstances` etc. |
| Job resource request | Job Definition | Requesting 128 vCPU but max instance is 96 vCPU → no instance fits |

**Most common causes in practice:**
1. Spot capacity unavailable → add multiple instance types or add On-Demand fallback
2. Hit account vCPU limit → request increase via Service Quotas
3. CE was manually disabled → re-enable it

---

### Scenario 3: A Batch job writes duplicate output on retry. How do you fix it?

**Problem:** If a job partially writes output then fails, a retry writes the data again → duplicates.

**Root cause:** The job is not idempotent — running it twice produces different results.

**Fixes:**

**Fix 1 — Write to a unique temp path, then atomic rename**
```python
import os
job_id = os.environ['AWS_BATCH_JOB_ID']
attempt = os.environ['AWS_BATCH_JOB_ATTEMPT']

# Write to unique temp path
temp_path = f"s3://output/tmp/{job_id}-{attempt}/"
write_output(df, temp_path)

# When complete, copy to final location (overwrites any previous attempt)
copy_s3(temp_path, f"s3://output/final/date={date}/")
```

**Fix 2 — Overwrite output partition (not append)**
```python
df.write.mode("overwrite").parquet(f"s3://silver/date={date}/")
```
If the job retries, it overwrites the previous (possibly partial) output.

**Fix 3 — Checkpoint with S3 marker file**
```python
marker = f"s3://output/checkpoints/{job_id}.done"
if s3_file_exists(marker):
    print("Already completed, skipping")
    exit(0)

# Process job
write_output(...)

# Write completion marker
write_s3_file(marker, "done")
```

**Best practice combination:**
- Write with `mode("overwrite")` to avoid duplicates
- Use unique output paths per job attempt for isolation
- Write a success marker file after completion

---

### Scenario 4: Job finishes successfully but no output appears in S3. What do you check?

**Step 1 — Check job logs in CloudWatch**
Look for the actual output path being written. Did the code reach the write step?
```
# Look for lines like:
Writing to s3://output/date=2026-01-10/
Write complete: 50000 rows written
```

If the write line never appears, the job crashed before writing.

**Step 2 — Check IAM permissions**
Does the Job Role have `s3:PutObject` on the output bucket?
```json
{
  "Effect": "Allow",
  "Action": ["s3:PutObject", "s3:GetObject"],
  "Resource": "arn:aws:s3:::output-bucket/*"
}
```
Check CloudTrail for `AccessDenied` events.

**Step 3 — Check the output path in code**
Wrong S3 path in the container code is a common mistake.
```python
# Check: is the bucket name correct? Is the prefix right?
output_path = os.getenv('OUTPUT_S3_PATH')  # Was this env var set in Job Definition?
```

**Step 4 — Check S3 bucket in correct region**
Container writing to `us-east-1` but bucket is in `us-west-2` will fail or write to wrong location.

**Step 5 — Check for silent failures**
Look for try/except blocks that swallow exceptions without retrying or failing.

---

### Scenario 5: How do you design a cost-optimized Batch architecture for nightly ETL?

**Goal:** Process data cheaply every night, pay nothing during the day.

**Design:**

**Compute Environment:**
```
Primary: Spot instances (m5.xlarge, r5.xlarge, c5.xlarge — multiple types for availability)
Fallback: On-Demand (10% of capacity — ensures jobs always eventually run)
Min vCPU: 0 (zero instances during the day)
Max vCPU: 2000
```

**Why multiple instance types?**
If one instance type is unavailable in Spot, Batch tries the next type. More options = higher Spot availability.

**Job sizing:**
- Right-size vCPU/memory in Job Definition (don't request 32 GB when 8 GB is enough)
- Over-requesting wastes money even on Spot

**Data storage:**
- Read from S3 (not EFS or EBS — no storage costs when cluster is off)
- Write to S3
- Zero storage cost between job runs

**Schedule:**
- Use Step Functions or EventBridge to trigger Batch jobs
- Batch scales up at 11 PM, runs jobs, scales to zero by 5 AM

**Cost estimate comparison:**
| Approach | Cost |
|---|---|
| Always-on EC2 cluster (10 nodes) | ~$2,000/month |
| Batch + Spot (runs 6 hours/night) | ~$150/month |

---

### Scenario 6: When should you use Batch vs Lambda vs EMR for a data processing job?

This is a comparison interview question. Think about job characteristics.

| Characteristic | Lambda | AWS Batch | EMR |
|---|---|---|---|
| Max runtime | 15 minutes | Days | Unlimited |
| Memory | Up to 10 GB | Up to hundreds of GB | Cluster-based |
| Compute type | Serverless function | Container on EC2/Fargate | Spark/Hadoop cluster |
| Trigger | Event-driven (file, API, schedule) | Submit job manually or via orchestrator | Submit via Step Functions, CLI |
| Data size | Small (single file, single record) | Medium to large (file per job) | Very large (TB–PB Spark jobs) |
| Cost model | Per millisecond of execution | Per vCPU-hour | Per cluster hour |
| When to use | Real-time triggers, light transforms | Batch scripts, containerized jobs | Large-scale Spark ETL |

**Decision flow:**
```
Is the job < 15 minutes AND triggered by an event? → Lambda
Is the job > 15 minutes OR needs lots of memory, runs on schedule? → Batch
Does the job need Spark, distributed joins, TBs of data? → EMR
```

---

### Scenario 7: How do you use AWS Batch with Step Functions to build a multi-step ETL pipeline?

**Use case:** Nightly pipeline with 4 steps that must run in sequence.

**Step Functions state machine:**
```json
{
  "StartAt": "ExtractData",
  "States": {
    "ExtractData": {
      "Type": "Task",
      "Resource": "arn:aws:states:::batch:submitJob.sync",
      "Parameters": {
        "JobName": "extract-job",
        "JobDefinition": "extract-def",
        "JobQueue": "etl-queue"
      },
      "Next": "TransformData"
    },
    "TransformData": {
      "Type": "Task",
      "Resource": "arn:aws:states:::batch:submitJob.sync",
      "Parameters": {
        "JobName": "transform-job",
        "JobDefinition": "transform-def",
        "JobQueue": "etl-queue"
      },
      "Next": "LoadData"
    },
    "LoadData": { ... },
    "Notify": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {"TopicArn": "...", "Message": "Pipeline complete"},
      "End": true
    }
  }
}
```

**What Step Functions adds:**
- Waits for each Batch job to complete before starting the next
- Built-in retry with exponential backoff
- If any step fails → catches error → sends failure alert via SNS
- Full execution history for debugging

---

## Quick Reference — AWS Batch Cheat Sheet

| Question | Answer |
|---|---|
| What runs jobs | Containers on EC2 or Fargate |
| Job template | Job Definition |
| Waiting line for jobs | Job Queue |
| Compute infrastructure | Compute Environment |
| Parallel job on N items | Array Job with `arraySize = N` |
| Get item index in array job | `AWS_BATCH_JOB_ARRAY_INDEX` env var |
| Jobs stuck in RUNNABLE | No compute available — check CE status, vCPU limits, Spot capacity |
| Cost saving on compute | Spot instances in Compute Environment |
| Zero idle cost | Min vCPU = 0 (scales to zero) |
| Make retries safe | Idempotent jobs (overwrite output, not append) |
| Job logs location | CloudWatch Logs (configured in Job Definition) |
| When NOT to use Batch | Real-time APIs, always-on services, streaming → use Lambda/ECS/Kinesis |
| Batch + orchestration | Step Functions submits and waits for Batch jobs |
| IAM for job to access S3 | Job Role (Task Role) in Job Definition |
