# Phase 2.1 — AWS Lambda Interview Questions

---

## Section A — Core Concepts

---

### 1. What is AWS Lambda?

AWS Lambda is a **serverless compute service** that runs your code automatically in response to events — without provisioning or managing servers.

**Key characteristics:**
- No server management
- Pay only for compute time used (per millisecond)
- Scales automatically from zero to thousands of concurrent executions
- Runs code in response to triggers (S3 upload, API call, SQS message)

**What it means for data engineering:**
- Process files as they land in S3
- Transform streaming Kinesis records
- Handle SQS messages one at a time or in batches
- Build lightweight ETL microservices

---

### 2. What is serverless computing?

Serverless computing is a cloud model where **the cloud provider manages all infrastructure** — you only supply code.

**What "serverless" actually means:**
- Servers still exist — you just never see or manage them
- You pay for execution time, not for idle servers
- Scaling is automatic and instant
- No capacity planning

**Not truly "no server" — just "server invisible to you."**

---

### 3. What are the key components of a Lambda function?

| Component | What it is | Example |
|---|---|---|
| **Code** | Your function logic | Python script to transform data |
| **Handler** | Entry point Lambda executes | `lambda_function.lambda_handler` |
| **Runtime** | Language environment | Python 3.12, Node.js 20, Java 17 |
| **Execution Role** | IAM role for permissions | Access to S3, CloudWatch Logs |
| **Triggers** | Event sources that invoke the function | S3, SQS, EventBridge, API Gateway |
| **Configuration** | Memory, timeout, environment variables | 512 MB, 30 sec timeout |
| **Layers** | Shared dependencies and libraries | Pandas layer reused across functions |
| **/tmp storage** | Temporary local storage (up to 10 GB) | Downloading and processing a file |

---

### 4. Synchronous vs Asynchronous invocation — what is the difference?

| Aspect | Synchronous | Asynchronous |
|---|---|---|
| Caller waits? | Yes | No |
| Response | Returned to caller | None (fire and forget) |
| Typical trigger | API Gateway, Application Load Balancer | S3 event, SNS, EventBridge |
| Latency | Real-time | Eventual (usually < 1 sec) |
| Retry on failure | Caller handles retry | Lambda retries automatically (2x) |

**Data engineering examples:**
- Synchronous: API Gateway receives request → Lambda queries Athena → returns result to user
- Asynchronous: S3 file uploaded → Lambda triggered in background → transforms to Parquet

---

### 5. What is a Lambda execution environment and what is a cold start?

**Execution Environment** is the container your function runs in — including runtime, dependencies, and initialized connections.

**Cold start** = Lambda must create a NEW execution environment before running your code.

**What happens during a cold start:**
1. Container provisioning (CPU + memory allocation)
2. Runtime initialization (Python/Node.js startup)
3. Code download (your function + dependencies)
4. Initialization code runs (imports, DB connections outside handler)
5. Only then — your handler runs

**When cold starts happen:**
- First invocation after deployment
- Function idle for a while (environment was cleaned up)
- Traffic spike requires more parallel containers

**Warm start** = An existing execution environment is reused. Handler runs immediately.

**Why it matters:** Cold starts add 100 ms to several seconds of latency. For interactive APIs, this is a real problem.

---

### 6. How does Lambda scale automatically?

Lambda creates **one execution environment per concurrent request**.

- 1 request → 1 environment
- 100 simultaneous requests → up to 100 environments
- Traffic drops → unused environments are cleaned up

**Concurrency limits:**
| Limit | Default | Can be raised? |
|---|---|---|
| Account-level concurrent executions | 1,000 per region | Yes, via quota increase |
| Per-function reserved concurrency | No limit (you set a cap) | You control the ceiling |
| Burst concurrency per region | 500–3,000 (varies by region) | Yes, with planning |

**Data engineering implication:**
If your Lambda processes S3 files and gets 100 files at once, Lambda tries to run 100 parallel executions. If each opens a database connection, you may overwhelm RDS.

**Fix:** Use reserved concurrency to cap database-connecting functions, or use SQS batching.

---

### 7. Reserved Concurrency vs Provisioned Concurrency — what is the difference?

| Feature | Reserved Concurrency | Provisioned Concurrency |
|---|---|---|
| What it does | Sets a **maximum limit** for a function | Keeps environments **pre-initialized and warm** |
| Guarantees | That capacity is only for this function | No cold starts |
| Cost impact | Free | Pay for always-warm environments |
| Use case | Prevent a function from consuming all account capacity | Latency-sensitive APIs needing < 100 ms cold start |

**When to use each:**
- Reserved: Cap a database-heavy function to 10 concurrent executions to protect RDS
- Provisioned: Customer-facing API that must never have a 500ms cold start

---

### 8. What services can trigger Lambda?

| Source | Trigger type | Use case |
|---|---|---|
| **S3** | Event (async) | Process files on upload |
| **SQS** | Polling | Process queued messages in batches |
| **SNS** | Push (async) | React to notifications |
| **Kinesis Data Streams** | Polling (batch, ordered per shard) | Real-time stream processing |
| **DynamoDB Streams** | Polling | React to table changes |
| **API Gateway** | Sync (HTTP) | Build APIs |
| **EventBridge** | Event (async) | Scheduled or rule-based triggers |
| **Step Functions** | Task | Workflow step |
| **Lambda URLs** | Sync (HTTP) | Simple function endpoints |

---

### 9. How does Lambda process events from SQS and Kinesis differently?

**SQS:**
- Lambda **polls** the queue automatically
- Processes messages in **batches** (1–10 messages per invocation)
- On success → messages deleted from queue automatically
- On failure → messages return to queue (visibility timeout)

**Kinesis:**
- Lambda **polls** the shard for new records
- Processes in **batches** per shard
- Ordering **maintained per shard**
- Checkpointing handled automatically by Lambda
- On failure → retries the same batch until success or bisects on error

**Key difference:** SQS has no ordering. Kinesis guarantees order within a shard.

---

### 10. How does memory allocation affect Lambda performance?

**Memory is the master control** — it controls CPU, network, and disk I/O proportionally.

| Memory setting | What you get |
|---|---|
| 128 MB | Minimal CPU (~1/10 of one core) — very slow |
| 1,792 MB | Full 1 vCPU |
| 10,240 MB (10 GB) | ~5–6 vCPU, fast network |

**Counterintuitive cost fact:**
Doubling memory often **halves execution time** — and since you pay `memory × duration`, a faster run can cost the SAME or LESS despite higher memory.

**Practical tuning:**
```python
# Test at different memory levels and pick the cheapest total cost
# 512 MB, runs 3.0s = 1536 MB-s
# 1024 MB, runs 1.2s = 1228 MB-s  ← cheaper AND faster
# 2048 MB, runs 0.6s = 1228 MB-s  ← same cost, 5x faster than 512
```

---

### 11. What are Lambda Layers?

Layers are **shared packages** containing libraries, dependencies, or custom runtimes that multiple functions can reuse.

**Why they matter:**
- Your function ZIP stays small (faster deployment)
- Common dependencies (pandas, numpy, psycopg2) shared across 20 functions
- Consistent library version across your codebase

**Example:**
- Layer: `pandas-2.0-py312` (60 MB)
- 15 functions all reference this layer
- Update pandas in one place, all functions use new version

---

### 12. What are Lambda limits you should know?

| Resource | Limit |
|---|---|
| Memory | 128 MB to 10,240 MB (10 GB) |
| Timeout | 1 second to 15 minutes |
| Deployment package (ZIP) | 50 MB compressed / 250 MB uncompressed |
| Container image | Up to 10 GB |
| Sync invocation payload | 6 MB (request + response) |
| Async invocation payload | 256 KB |
| `/tmp` storage | Up to 10 GB (configurable) |
| Environment variables total | 4 KB |
| Concurrency per region | 1,000 default (soft limit) |

**Data engineering takeaway:**
- Large files > 6 MB → pass S3 reference, not the file itself
- Jobs > 15 minutes → use Step Functions to chain, or move to Batch/EMR
- Heavy dependencies > 250 MB → use container image

---

## Section B — Scenario-Based Questions

---

### Scenario 1: Your Lambda function is timing out. How do you troubleshoot?

**Step 1 — Find where time is being spent**
CloudWatch Logs → add timing log statements:
```python
import time, logging
logger = logging.getLogger()

def handler(event, context):
    t0 = time.time()
    df = read_from_s3(event['bucket'], event['key'])
    t1 = time.time()
    logger.info(f"S3 read: {t1-t0:.2f}s")

    result = transform(df)
    logger.info(f"Transform: {time.time()-t1:.2f}s")

    write_to_db(result)
    logger.info(f"DB write: {time.time()-t1:.2f}s")
```

**Step 2 — Common root causes:**

| Cause | Sign in logs | Fix |
|---|---|---|
| Slow S3 read | S3 read > 5s | Increase memory (more CPU/network) |
| Slow DB query | DB write > 10s | Check RDS performance; connection pooling |
| VPC NAT bottleneck | All calls slow | Check NAT gateway throughput |
| Cold start every time | Init time > 1s every invoke | Move init code outside handler |
| Function too slow overall | Duration near timeout | Increase memory OR increase timeout |

**Step 3 — Fix based on cause:**
- Memory-bound → increase memory (CPU scales too)
- I/O-bound → parallelize reads, batch writes
- Timeout set too low → increase timeout (max 15 min)
- Genuinely needs > 15 min → chain with Step Functions or move to AWS Batch

---

### Scenario 2: Lambda is experiencing high latency. What could be the cause?

**Checklist of causes:**

| Cause | How to confirm | Fix |
|---|---|---|
| Cold starts | Latency spikes only on first/infrequent invokes | Provisioned Concurrency, or lighter package |
| Low memory (low CPU) | Duration consistently long | Increase memory |
| VPC connection overhead | Added VPC config recently; init time higher | Use VPC endpoints, or remove VPC if not needed |
| Large deployment package | Package size > 50 MB | Use Layers, or trim dependencies |
| Slow downstream service | Trace with X-Ray shows delay in DB/API call | Fix the downstream service |
| Code inefficiency | Heavy loops, unoptimized processing | Refactor, or offload to Batch |
| Insufficient concurrency | Throttles in metrics | Request limit increase, or use SQS buffer |

**Debugging with X-Ray:**
Enable AWS X-Ray on the function. It traces each downstream call (S3, RDS, API) and shows exactly which segment is slow.

---

### Scenario 3: Lambda processing SQS messages keeps failing. How do you handle retries without losing data?

**The SQS + Lambda retry mechanism:**

1. Lambda receives batch of messages
2. Lambda fails (exception raised)
3. Messages NOT deleted → return to queue after visibility timeout
4. Lambda retries same messages
5. After `maxReceiveCount` → messages go to **Dead Letter Queue (DLQ)**

**Configuration best practices:**

| Setting | Best value | Why |
|---|---|---|
| Visibility timeout | 6 × Lambda timeout | Message doesn't reappear while Lambda still processing |
| Batch size | Start with 10, tune | Larger batches = cheaper but bigger blast radius on failure |
| maxReceiveCount | 3–5 | Enough retries to survive transient failures, not infinite |
| DLQ | Separate SQS queue | Store failed messages for analysis |

**Partial batch failure handling:**
```python
def handler(event, context):
    batch_item_failures = []
    for record in event['Records']:
        try:
            process(record)
        except Exception:
            batch_item_failures.append({'itemIdentifier': record['messageId']})
    return {'batchItemFailures': batch_item_failures}
```
This tells SQS to retry ONLY the failed messages, not the whole batch.

---

### Scenario 4: How do you handle idempotency in Lambda?

**Idempotency** = processing the same event multiple times produces the same result. Required because Lambda (and its triggers) can be at-least-once.

**Approach 1 — Deduplication table (DynamoDB)**
```python
import boto3
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('processed_events')

def handler(event, context):
    event_id = event['detail']['event_id']

    # Conditional write — only succeeds first time
    try:
        table.put_item(
            Item={'event_id': event_id, 'status': 'processing'},
            ConditionExpression='attribute_not_exists(event_id)'
        )
    except dynamodb.meta.client.exceptions.ConditionalCheckFailedException:
        return  # Already processed, skip

    process(event)
```

**Approach 2 — Upsert instead of insert**
```python
# Bad: INSERT creates duplicate rows on retry
db.execute("INSERT INTO orders VALUES (?)", order)

# Good: Upsert is safe to run twice
db.execute("""
    INSERT INTO orders (id, amount, status)
    VALUES (?, ?, ?)
    ON CONFLICT (id) DO UPDATE SET amount=?, status=?
""", ...)
```

**Approach 3 — Natural key check**
```python
existing = db.query("SELECT * FROM output WHERE file_name = ?", file_name)
if existing:
    return  # Already processed
```

**Where duplicates come from:**
- SQS redelivers (visibility timeout expired)
- Kinesis rebalancing (consumer moved to new shard)
- Lambda async retry
- EventBridge at-least-once delivery

---

### Scenario 5: Lambda is hitting account concurrency limits — what do you do?

**Symptoms:**
- CloudWatch `Throttles` metric > 0
- Functions failing to invoke
- Some functions starved by others consuming all capacity

**Immediate actions:**

| Action | How |
|---|---|
| Request limit increase | Service Quotas → Lambda → Concurrent executions → request raise (e.g., 1,000 → 5,000) |
| Set reserved concurrency on critical functions | Guarantees capacity is ring-fenced for them |
| Reduce consumption on non-critical functions | Add throttling, batching, or SQS buffering |

**Architectural fixes:**

| Fix | How it helps |
|---|---|
| SQS as buffer | Producers write to SQS; Lambda polls at controlled rate |
| Reduce execution time | Faster function → concurrency freed sooner |
| Batch processing | 10 records per invocation → 1/10th the concurrency |
| Async processing | Decouple — don't need immediate response |

**Formula:**
```
Concurrency = (invocations per second) × (average duration in seconds)
```
If you get 100 invocations/sec and each takes 3s → you need 300 concurrent executions.

---

### Scenario 6: How do you process large files (> 6 MB) in Lambda?

**Lambda payload limit:** 6 MB sync, 256 KB async. You cannot pass large files directly.

**Solution — S3 as the data store, pass reference only:**

**Step 1 — Producer uploads to S3**
```python
s3.put_object(Bucket='data-lake', Key='large-file.csv', Body=large_data)
# Trigger event contains only bucket + key (small JSON)
```

**Step 2 — S3 event triggers Lambda**
Lambda receives event with `bucket` and `key` — a tiny payload.

**Step 3 — Lambda processes file in a memory-efficient way**
```python
import boto3
s3 = boto3.client('s3')

def handler(event, context):
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    # For moderate files: read into memory
    obj = s3.get_object(Bucket=bucket, Key=key)
    data = obj['Body'].read()

    # For very large files: stream processing
    # for line in obj['Body'].iter_lines():
    #     process_line(line)
```

**Step 4 — For very large files (multi-GB):**
- Lambda reads in chunks/streams — never load entire file into memory
- Use `/tmp` (up to 10 GB) as a staging area
- Or split the file into smaller chunks first (pre-processing step)
- For huge workloads → use AWS Batch or EMR instead

---

### Scenario 7: How do you secure Lambda accessing RDS?

**Layer 1 — Network (VPC)**
- Put Lambda in the same VPC (or VPC-connected) as RDS
- Lambda uses private subnets
- Security group on Lambda must allow outbound to RDS port (3306/5432)
- RDS security group must allow inbound from Lambda's security group

**Layer 2 — IAM**
- Lambda execution role needs no RDS-specific IAM (RDS auth is DB-level, not IAM)
- But use **IAM DB authentication** for RDS if supported (token-based, no passwords)

**Layer 3 — Credentials**
- Never hardcode DB passwords in environment variables
- Store in **Secrets Manager** or **Parameter Store**
- Lambda fetches secret at runtime (or caches it)
```python
import boto3, json

def get_db_credentials():
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId='prod/rds/etl-db')
    return json.loads(response['SecretString'])
```

**Layer 4 — Connection management (critical for Lambda)**
- Initialize DB connection OUTSIDE the handler (reused across warm invocations)
- Don't open a new connection per request — exhausting RDS connections
- Use **RDS Proxy** for connection pooling when concurrency is high

```python
# Module scope — runs once per container, reused on warm starts
connection = None

def handler(event, context):
    global connection
    if connection is None:
        connection = create_connection()  # Only on cold start
```

---

### Scenario 8: Cold starts are hurting your API performance. What are the solutions?

| Solution | Effect | Trade-off |
|---|---|---|
| **Provisioned Concurrency** | Keeps N environments always warm | Pay for idle capacity |
| **Reduce package size** | Faster code download | Trim dependencies; use Layers |
| **Increase memory** | Faster init (more CPU) | Higher per-ms cost |
| **Lighter runtime** | Node.js/Python start faster than Java/.NET | May require rewrite |
| **SnapStart (Java)** | JVM snapshot restored instantly | Java only |
| **Avoid VPC if possible** | Removes ENI attachment time | Loses private access |

**Data engineering decision tree:**
- Internal ETL Lambda (not user-facing)? → Cold starts usually acceptable, ignore
- Customer-facing API with < 100ms target? → Provisioned Concurrency + minimal package
- Java service? → Enable SnapStart

---

### Scenario 9: How do you reduce Lambda costs?

**Lambda cost formula:**
```
Cost = (memory GB) × (duration seconds) × (invocations) × (per-GB-second rate) + request charges
```

**Optimization levers:**

| Strategy | Saving mechanism |
|---|---|
| Right-size memory | Test at multiple memory levels; pick cheapest total |
| Reduce execution duration | Optimize code, parallelize I/O |
| Batch processing | 10 records per invoke → 1/10th the requests |
| Filter events early | Only invoke for events you actually process |
| Avoid unnecessary logging | CloudWatch Logs ingestion costs money |
| Shorter timeouts | Prevent stuck functions burning money |
| Async instead of sync | No waiting → faster completion |

**Common waste:**
- Function invoked for EVERY S3 file, even ones it doesn't process — add S3 event filter (prefix/suffix)
- DEBUG-level logging in production
- Over-provisioned memory "just in case"

---

### Scenario 10: When should you NOT use Lambda?

| Situation | Why Lambda fails | Better choice |
|---|---|---|
| Job runs > 15 minutes | Hard timeout limit | AWS Batch, EMR, ECS |
| Heavy CPU/GPU workload | Limited CPU (max ~6 vCPU) | EC2, EMR |
| Always-on service (24/7) | Pay-per-invocation is expensive for constant load | EC2, ECS, EKS |
| Need low-latency API | Cold starts | EC2 behind ALB, or Provisioned Concurrency |
| Large stateful application | Lambda is stateless by design | EC2, containers |
| Long-lived DB connections | Connections die with each container | Use RDS Proxy or ECS |
| Large memory job | Max 10 GB | AWS Batch, EMR |

**Simple rule:**
> Event-driven, short (< 5 min), stateless, bursty → Lambda
> Long-running, heavy, stateful, constant → EC2/ECS/Batch/EMR

---

### Scenario 11: How do you design a Lambda-based data pipeline?

**Reference architecture:**
```
Source (S3 upload / Kinesis / SQS / API)
   ↓
Trigger → Lambda (transform, validate, enrich)
   ↓
Output (S3 Parquet, DynamoDB, Redshift, API)
   ↓
Errors → DLQ (SQS) for analysis
   ↓
Orchestration (Step Functions for multi-step)
   ↓
Monitoring (CloudWatch metrics, logs, alarms)
```

**Design checklist:**

| Layer | Choice |
|---|---|
| Trigger | S3 event, Kinesis, SQS, or EventBridge schedule |
| Idempotency | Event ID dedup (DynamoDB) or upserts |
| Error handling | DLQ + alarms on failure rate |
| Batching | SQS/Kinesis batch size 10 |
| Timeout | Match expected processing time |
| Concurrency | Reserved if hitting shared resources (RDS) |
| Multi-step | Step Functions orchestration |
| Observability | CloudWatch Logs, X-Ray tracing, alarms on Errors/Throttles |

---

### Scenario 12: Lambda reading from Kinesis is lagging behind. What are the causes and fixes?

**Symptom:** `IteratorAgeMilliseconds` growing on the Kinesis stream.

**Causes:**

| Cause | Why it causes lag |
|---|---|
| Slow function code | Each batch takes too long to process |
| Low memory (low CPU) | Processing is CPU-starved |
| Batch size too small | Each invocation processes too few records |
| One Lambda per shard | If traffic is high, shard can only be consumed by one concurrent execution |
| Retries due to failures | Failed batches are retried, stalling progress |
| Hot shard (skewed partition key) | All traffic goes to one shard, overloading its consumer |

**Fixes:**

| Fix | Effect |
|---|---|
| Increase memory | Faster processing → batch completes quicker |
| Increase batch size (up to 10,000 records) | Fewer invocations, more records each |
| Parallelize factor | Use `MaximumBatchingWindowInSeconds` and parallelization factor up to 10 (shard-level) |
| Fix partition key | Distribute records across shards |
| Use Enhanced Fan-Out | Dedicated 2 MB/sec read per consumer |
| Optimize processing code | Remove N+1 queries, batch DB writes |

**If Kinesis is the bottleneck:**
```
Write rate > Lambda processing rate → backlog grows
Fix: Add shards OR optimize Lambda to process faster
```

---

## Quick Reference — Lambda Cheat Sheet

| Question | Answer |
|---|---|
| Max timeout | 15 minutes |
| Memory range | 128 MB to 10 GB |
| Memory controls | CPU, network, and I/O proportionally |
| /tmp storage | Up to 10 GB |
| Payload limits | 6 MB sync, 256 KB async |
| Cold start mitigation | Provisioned Concurrency, smaller package |
| Account concurrency default | 1,000 per region |
| SQS batch size | 1–10 messages |
| Kinesis batch size | Up to 10,000 records |
| Idempotency approach | DynamoDB conditional write, or upsert |
| DLQ for SQS trigger | Redrive policy with maxReceiveCount |
| Partial batch failures | Return `batchItemFailures` list |
| Store DB credentials | Secrets Manager |
| Connection reuse | Initialize outside handler |
| RDS connection pooling | RDS Proxy |
| When not to use | > 15 min, heavy compute, always-on, stateful |
