# Phase 1.1 — Amazon S3 Interview Questions

---

## Section A — Core Concepts (Must Know)

---

### 1. What is Amazon S3 and why is it widely used for data lakes?

Amazon S3 (Simple Storage Service) is an **object storage service** that stores data as objects inside containers called **buckets**. Each object is a file identified by a unique key.

**Why it's the foundation of data lakes:**

| Reason | Explanation |
|---|---|
| Unlimited scalability | Store any volume of data — structured, semi-structured, unstructured — without capacity planning |
| Separation of storage and compute | Spark, Athena, Glue, EMR, Redshift Spectrum all query the same data without moving it |
| Cost-tiered storage | Lifecycle policies automatically move cold data to cheaper storage classes |
| 11 nines durability | 99.999999999% — data is replicated across multiple AZs automatically |
| Open format support | Parquet, ORC, Avro, JSON, Delta Lake, Apache Iceberg all work natively |
| Schema-on-read | Store raw data first; define schema when querying (Athena, Spark, Hive) |
| Ecosystem integration | Native connectors to every major AWS analytics and ML service |
| Security | IAM, bucket policies, KMS encryption, VPC endpoints, Lake Formation |

**Simple mental model:**
> S3 = the central storage layer of your data lake. Everything reads from and writes to S3.

---

### 2. What are the S3 storage classes and when do you use each?

Storage classes control cost vs. retrieval speed trade-off. Choose based on how often you access the data.

| Storage Class | Access Pattern | Retrieval Time | Availability | Cost Level | When to Use |
|---|---|---|---|---|---|
| **S3 Standard** | Frequent | Milliseconds | 99.99% | High | Active datasets, pipelines reading data daily |
| **S3 Intelligent-Tiering** | Unpredictable | Milliseconds | 99.9% | Auto-optimized | Data with unknown or changing access patterns |
| **S3 Standard-IA** | Infrequent | Milliseconds | 99.9% | Lower | Backups, DR data you need fast when required |
| **S3 One Zone-IA** | Infrequent | Milliseconds | 99.5% | Lower | Re-creatable data; secondary backups |
| **S3 Glacier Flexible Retrieval** | Rare | Minutes to hours | 99.99% (post-restore) | Very Low | Long-term archives, compliance data |
| **S3 Glacier Deep Archive** | Very rare | 12–48 hours | 99.99% (post-restore) | Lowest | Legal holds, 7+ year retention |

**Data engineering rule of thumb:**
- Bronze/raw layer → Standard (you access it for reprocessing)
- Silver layer archives → Standard-IA
- Compliance/audit data → Glacier Deep Archive

---

### 3. How is data organized in S3?

S3 uses a **flat object storage model**, not a true directory hierarchy.

**Structure:**
```
Bucket → Objects → Keys (with prefixes that look like folders)
```

**Example:**
```
s3://data-lake/raw/sales/2026/01/file.parquet
  ↓
Bucket: data-lake
Prefix: raw/sales/2026/01/   ← looks like a folder, but it's just part of the key name
Object: file.parquet
```

**Why this matters for data engineering:**
- Partitioning strategy is encoded in the prefix: `year=2026/month=01/day=10/`
- Athena, Glue, and Spark use these prefixes for partition pruning
- S3 flat structure scales infinitely — no directory depth limits

**Object metadata includes:** size, last modified date, content type, custom tags, and version ID (if versioning enabled).

---

### 4. What is the maximum S3 object size and how do you upload large files?

**Maximum object size:** 5 TB

**Upload methods by size:**
| Size | Method |
|---|---|
| Up to 5 GB | Single PUT upload |
| 5 GB to 5 TB | **Multipart Upload** (required above 5 GB, recommended above 100 MB) |

**Multipart Upload benefits:**
- Uploads parts in parallel → faster
- Each part is independently retried on failure
- Improves reliability for large files over unreliable networks
- Parts can be uploaded from different threads/machines

---

### 5. How do you control access to S3?

Access to S3 is layered — multiple controls work together.

| Control | What it does |
|---|---|
| **IAM Policies** | Attached to users/roles — controls who can call S3 API actions |
| **Bucket Policies** | Attached to the bucket — controls cross-account access and public access |
| **Block Public Access** | Account-level or bucket-level switch — prevents any public exposure |
| **ACLs (Legacy)** | Object/bucket-level permissions; AWS recommends disabling and using policies instead |
| **VPC Endpoint Policies** | Restrict S3 access to only within a VPC |
| **AWS Organizations SCP** | Organizational-level restrictions across all accounts |
| **KMS Key Policies** | Control who can decrypt KMS-encrypted objects |

**Best practice for data engineering:**
- Use IAM roles on EC2/Lambda/Glue — no hardcoded credentials
- Use bucket policies for cross-account access (e.g., sharing raw data with analytics team)
- Enable Block Public Access on all data lake buckets
- Use VPC endpoint + VPC endpoint policy to prevent data leaving your network

---

### 6. What is S3 versioning and why do you use it?

Versioning keeps **multiple versions of the same object** in a bucket. Overwriting or deleting doesn't remove the old version.

**What happens:**
- Upload `file.csv` → version 1
- Upload `file.csv` again → version 2 (version 1 still exists)
- Delete `file.csv` → adds a "delete marker"; version 2 still exists and can be restored

**Why data engineers use it:**
| Benefit | Scenario |
|---|---|
| Accidental overwrite protection | ETL bug writes bad data → restore previous version |
| Accidental deletion recovery | `rm -rf` gone wrong → restore from version history |
| Audit trail | See what changed and when |
| Pipeline safety | Test new Glue job on same path without losing original data |

**Key notes:**
- Versioning is **disabled by default** — you must enable it
- Storage cost increases (every version is stored)
- Use lifecycle rules to expire old versions after N days

---

### 7. How does S3 ensure data durability?

S3 provides **99.999999999% (11 nines) durability** through several mechanisms:

| Mechanism | How it works |
|---|---|
| Multi-AZ replication | Objects are stored across at least 3 AZs within a region automatically |
| Checksum validation | S3 validates checksums on upload and periodically at rest |
| Self-healing | If corruption is detected, S3 auto-repairs using redundant copies |
| Cross-Region Replication (CRR) | Optionally replicate to another AWS region for DR |
| Same-Region Replication (SRR) | Copy objects within same region to another bucket for compliance |

**What 11 nines means in practice:**
If you store 10 million objects, you can expect to lose at most 1 object every 10,000 years.

**Note:** Durability ≠ Availability. One Zone-IA has the same durability (11 nines) but lower availability (99.5%) because it's in one AZ.

---

### 8. What is a pre-signed URL and when is it useful?

A pre-signed URL is a **temporary, time-limited URL** that grants access to a private S3 object without requiring AWS credentials.

**How it works:**
1. Your backend generates the URL using AWS SDK, signing it with your IAM credentials
2. The URL includes an expiration time (e.g., 1 hour)
3. Any user can download (GET) or upload (PUT) using the URL — no AWS account needed
4. After expiry, the URL stops working

**Common data engineering use cases:**
| Use Case | Why pre-signed URL |
|---|---|
| Share a report with a business user | They don't need AWS access; link expires automatically |
| Allow partner to upload data to your S3 | No need to give them IAM credentials |
| Download processed data files from an API | Generate per-request URL securely |
| Deliver large files to end users | Bypass your server bandwidth; go direct S3 → user |

---

### 9. When do you use Parquet/ORC instead of JSON/CSV in S3?

**Short answer:** Always use Parquet or ORC for analytics workloads.

| Format | Storage | Compression | Column Pruning | Predicate Pushdown | Athena Cost |
|---|---|---|---|---|---|
| **Parquet** | Columnar | Snappy/ZSTD | Yes | Yes | Low |
| **ORC** | Columnar | ZLIB/Snappy | Yes | Yes | Low |
| **JSON** | Row-based | GZIP | No | No | High |
| **CSV** | Row-based | GZIP | No | No | Highest |

**Why columnar formats win for analytics:**
- **Column pruning:** `SELECT name, amount FROM sales` reads only 2 columns, not all 50
- **Predicate pushdown:** Row groups with max(amount) < 100 are skipped entirely when you filter `amount > 500`
- **Compression:** Columnar data compresses much better (similar values grouped together)
- **Cost:** Athena charges per TB scanned — columnar = less data scanned = less cost

**When to keep JSON/CSV:**
- Bronze/raw layer (store data exactly as received)
- APIs and tools that only produce CSV/JSON
- Very small files where conversion overhead isn't worth it

---

### 10. What is S3 Lifecycle Configuration?

A lifecycle rule **automatically transitions or expires objects** based on age or other criteria.

**Two types of actions:**
- **Transition:** Move to cheaper storage class (e.g., Standard → Standard-IA after 30 days)
- **Expiration:** Delete objects after a set number of days

**Example lifecycle policy for a data lake:**
```
Day 0-30:     S3 Standard (active pipeline data)
Day 31-90:    S3 Standard-IA (accessed occasionally)
Day 91-365:   S3 Glacier Flexible Retrieval (rarely accessed)
Day 366+:     S3 Glacier Deep Archive (compliance retention)
```

**Common data engineering uses:**
- Auto-delete temp/staging files after 7 days
- Move processed raw data to IA after 30 days
- Expire old Athena query results from output bucket after 90 days
- Delete non-current versions of versioned objects after 30 days

---

### 11. What are S3 Access Points?

S3 Access Points are **named endpoints with their own access policies** attached to a single bucket.

**Problem they solve:**
When one S3 bucket is shared by many teams, the bucket policy becomes enormous and unmanageable.

**How they work:**
- Create one Access Point per team/application
- Each has its own policy (what that team can do)
- Each can be restricted to a specific VPC

**Example:**
```
S3 Bucket: company-data-lake
  ├── Access Point: data-engineering  → prefix /raw/, /silver/  (R/W)
  ├── Access Point: analytics-team    → prefix /gold/ only       (R)
  └── Access Point: ml-team          → prefix /features/ only   (R/W)
```

Each team uses their own access point. No complex bucket policy gymnastics.

---

### 12. What is S3 Object Lambda?

S3 Object Lambda allows you to **transform S3 objects in real time during retrieval** — without changing the original stored object.

**How it works:**
```
User requests object → S3 Object Lambda Access Point → Lambda runs transformation → Modified data returned to user
                                                        ↕
                                              Original object in S3 unchanged
```

**Use cases in data engineering:**
| Use Case | What Lambda does |
|---|---|
| Data masking | Hide PII columns before returning to analysts |
| Format conversion | Return CSV but serve from Parquet internally |
| Row filtering | Return only columns relevant to that team |
| Dynamic watermarking | Add metadata to documents on the fly |

**Key benefit:** One copy of the data in S3, multiple "views" of it for different consumers.

---

### 13. What are S3 Event Notifications?

S3 Event Notifications automatically send messages to other services when **something happens** in a bucket.

**Triggering events:**
| Event | Trigger |
|---|---|
| `s3:ObjectCreated` | File uploaded (PUT, POST, COPY) |
| `s3:ObjectRemoved` | File deleted |
| `s3:ObjectRestore` | Glacier restore completed |
| `s3:Replication` | Replication success/failure |

**Destinations:**
| Destination | Use case |
|---|---|
| **Lambda** | Real-time processing — validate, transform, trigger ETL |
| **SQS** | Queue-based decoupled processing |
| **SNS** | Fan-out notifications to multiple subscribers |
| **EventBridge** | Advanced routing and filtering |

**Classic data engineering pattern:**
```
File lands in S3 raw bucket → S3 Event → SQS → Lambda → Trigger Glue Job → Write to Silver layer
```

---

## Section B — Scenario-Based Questions

---

### Scenario 1: Athena queries on S3 data are very slow and expensive. How do you investigate and fix?

**Root cause:** Almost always data layout, format, or query design — not Athena itself.

**Step 1 — Check data scanned**
Athena console shows "Data scanned" per query. If it's scanning TBs for a simple query, the layout is wrong.

**Step 2 — Identify the specific issue and fix:**

| Problem | Symptom | Fix |
|---|---|---|
| Wrong file format | Full table scans even with filters | Convert CSV/JSON to Parquet/ORC |
| No partitioning | All data scanned regardless of filters | Partition by date/region (Glue job or Spark) |
| Too many small files | High query time despite small data | Compact with Glue/Spark → 128MB–1GB files |
| Poor compression | Large file sizes | Use Snappy or ZSTD with Parquet |
| `SELECT *` | All columns read | Select only needed columns |
| Function on partition column | `year(date_col)` prevents pruning | Filter on raw partition column |
| Partitions not in catalog | New data invisible | Run `MSCK REPAIR TABLE` or use partition projection |

**Step 3 — Measure improvement**
Compare "Data scanned" before and after. 90%+ reduction is achievable with these changes.

---

### Scenario 2: You receive millions of small files in S3 daily. What strategy do you use?

**Problem:** Millions of small files cause high query times (too many file opens) and high Athena costs.

**Root cause:** Streaming sources (Kinesis Firehose, IoT, Kafka connectors) write one file per message or per small batch.

**Strategy:**

**Prevention (best):**
- Use Kinesis Firehose with buffer settings → accumulate 128 MB before writing to S3
- Use Kafka Connect S3 Sink with size-based rolling → write files when they reach 128 MB

**Cure (compaction job):**
```python
# Spark compaction job (run nightly)
df = spark.read.parquet("s3://data-lake/raw/events/date=2026-01-10/")
df.coalesce(10)  # merge to 10 files of ~128MB each
   .write.mode("overwrite")
   .parquet("s3://data-lake/silver/events/date=2026-01-10/")
```

**Result:** Thousands of 1 KB files → 10 files of 128 MB → 100x faster Athena queries.

---

### Scenario 3: How do you handle late-arriving data in partitioned S3 folders?

**Problem:** Data for January 10 arrives on January 12 — but the January 10 partition was already processed.

**Solution:**

1. **Partition by event date, not arrival date**
```
s3://data-lake/raw/events/event_date=2026-01-10/
```
So late data always lands in the correct event date partition.

2. **Keep a reprocessing window**
Run nightly ETL with a lookback: "reprocess the last 7 days"
```python
for day in last_7_days:
    df = spark.read.parquet(f"s3://raw/event_date={day}/")
    # process and overwrite silver partition
    df_transformed.write.mode("overwrite").parquet(f"s3://silver/event_date={day}/")
```

3. **Refresh partition metadata**
After reprocessing, update Glue Catalog:
```sql
ALTER TABLE events ADD IF NOT EXISTS PARTITION (event_date='2026-01-10')
LOCATION 's3://data-lake/silver/events/event_date=2026-01-10/';
```

---

### Scenario 4: How do you implement Bronze/Silver/Gold layers in S3?

This is the **medallion architecture** — the standard data lake design pattern.

**Bronze — Raw Layer**
| Aspect | Implementation |
|---|---|
| Purpose | Store data exactly as received |
| Format | JSON, CSV, Avro — whatever the source sends |
| Transformations | None |
| Path | `s3://data-lake/bronze/source_name/date=2026-01-10/` |
| Access | Pipeline engineers only |
| Retention | Long-term (months to years for reprocessing) |

**Silver — Cleaned Layer**
| Aspect | Implementation |
|---|---|
| Purpose | Clean, deduplicate, standardize |
| Format | Parquet or ORC |
| Transformations | Dedup, type casting, schema enforcement, joins |
| Path | `s3://data-lake/silver/domain/table_name/date=2026-01-10/` |
| Access | Data engineers and analysts |

**Gold — Business Layer**
| Aspect | Implementation |
|---|---|
| Purpose | Business-ready aggregated datasets |
| Format | Parquet or Iceberg/Delta tables |
| Transformations | Aggregations, KPIs, business rules |
| Path | `s3://data-lake/gold/mart_name/` |
| Access | BI tools, analysts, data scientists |

**Data flow:**
```
Source → Bronze (raw, immutable) → Silver (cleaned, structured) → Gold (aggregated, business-ready)
```

---

### Scenario 5: How do you secure an S3 data lake used by multiple teams?

**Layer 1 — Block all public access**
```
S3 Console → Bucket → Permissions → Block Public Access → Block all
```
No exceptions.

**Layer 2 — Use IAM roles, never keys**
- Glue, EMR, Lambda, Athena use IAM execution roles
- No hardcoded access keys anywhere
- Each role follows least privilege (only the prefixes it needs)

**Layer 3 — Use S3 Access Points per team**
- Data engineering team → Access Point with R/W to `/bronze/` and `/silver/`
- Analytics team → Access Point with read-only to `/gold/`

**Layer 4 — Enable encryption**
- Server-side encryption: SSE-S3 (default) or SSE-KMS (for audit and key control)
- Enforce encryption via bucket policy: deny `PutObject` without `x-amz-server-side-encryption`

**Layer 5 — Enable access logging and S3 server access logs**
Every API call recorded — who accessed what, when.

**Layer 6 — Use VPC endpoints**
Ensure your pipeline runs in a VPC with an S3 VPC endpoint, so traffic never leaves AWS network.

---

### Scenario 6: How do you reduce S3 storage costs for a large data lake?

**Cost drivers in S3:** GB stored × storage class rate + request fees + data transfer.

**Optimization steps:**

| Action | Saving |
|---|---|
| Enable lifecycle policies to auto-transition to IA/Glacier | 30–70% on cold data |
| Use Intelligent-Tiering for unpredictable access data | Automatic savings with no retrieval penalty |
| Convert CSV/JSON to Parquet/ORC | 50–80% smaller files |
| Compress with Snappy or ZSTD | Additional 30–60% size reduction |
| Compact small files | Reduces request overhead (fewer S3 GET calls) |
| Delete unused data | Direct cost removal |
| Expire old Athena query results | Often forgotten; accumulates fast |
| Use S3 Storage Lens | Identify which prefixes use the most storage |

---

## Quick Reference — S3 Cheat Sheet

| Question | Answer |
|---|---|
| Max object size | 5 TB |
| Multipart upload required above | 5 GB (recommended above 100 MB) |
| Durability | 99.999999999% (11 nines) |
| Best format for Athena | Parquet or ORC |
| Versioning default | Disabled |
| Lifecycle policies do what | Auto-transition or expire objects |
| Access Points used for | Multi-team access control on shared bucket |
| S3 Object Lambda | Transform objects at retrieval time |
| Event notifications destinations | Lambda, SQS, SNS, EventBridge |
| Partition format for Hive-compatible tools | `column=value/` (e.g., `year=2026/month=01/`) |
| Small files problem fix | Compaction job (Spark/Glue coalesce) |
| Late arriving data fix | Partition by event date + reprocessing window |
| Bronze layer format | Raw (JSON/CSV/Avro as received) |
| Gold layer format | Parquet / Iceberg (analytics-optimized) |
