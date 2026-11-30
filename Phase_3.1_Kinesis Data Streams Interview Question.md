# Phase 3.1 — Kinesis Data Streams Interview Questions

---

## Section A — Core Concepts

---

### 1. What is Kinesis Data Streams and what architectural problem does it solve?
-------------------------------------------------------------------------------------------------------------------------------
Amazon Kinesis Data Streams is a **real-time streaming service** that captures and processes continuous data such as logs, events, or sensor data.

It allows multiple consumers to read streaming data at the same time.

---

### **What architectural problem does it solve?**

Kinesis solves the problem of **handling large volumes of real-time data reliably and at scale**.

Without Kinesis:

* Systems struggle with high event rates
* Real-time processing is difficult
* Scaling ingestion is complex

With Kinesis:

* Data is ingested continuously
* Systems process data in real time
* Producers and consumers are decoupled

---

### **Example**

App logs → Kinesis →

* Analytics system
* Monitoring system
* Data lake


2. What is a **shard**, and how does it affect throughput?
-------------------------------------------------------------------------------------------------------------------------------
A **shard** is the **basic unit of capacity** in Kinesis Data Streams.

It determines how much data your stream can handle.

### **Throughput per shard**

| Direction          | Limit per shard                      |
| ------------------ | ------------------------------------ |
| **Write (ingest)** | **1 MB/sec** or **1000 records/sec** |
| **Read (consume)** | **2 MB/sec**                         |

---

### **How it affects throughput**

Total stream capacity = **number of shards × shard limit**

Example:

* 5 shards → 5 MB/sec write capacity
* 10 shards → 10 MB/sec write capacity

---

### **If limit is exceeded**

You get **ProvisionedThroughputExceeded** errors.

---

### **Memory line**

**Shard = throughput unit of Kinesis. More shards = more capacity.**


3. What is a **partition key**, and how does it control data distribution?
-------------------------------------------------------------------------------------------------------------------------------
A **partition key** is a value attached to each record that determines **which shard the record goes to**.

---

### **How it controls data distribution**

1. Kinesis applies a **hash function** to the partition key
2. The hash result maps the record to a specific shard

So, records with the **same partition key** always go to the **same shard**.

---

### **Why this matters**

| Effect                | Explanation                                     |
| --------------------- | ----------------------------------------------- |
| **Ordering**          | Records with same key stay in order             |
| **Load distribution** | Good key choice spreads data evenly             |
| **Hot shards**        | Bad key choice sends too much data to one shard |

---

### **Example**

Partition key = `user_id`

All events for the same user go to the same shard.

---

### **Memory line**

**Partition key decides the shard. Same key = same shard = ordered data.**


4. How does **ordering** work in Kinesis Data Streams?
-------------------------------------------------------------------------------------------------------------------------------
Kinesis guarantees **ordering only within a shard**.

### **How it works**

* Records with the **same partition key** go to the **same shard**
* Inside a shard, records are stored in **sequence order**
* Consumers read records in that order

---

### **Important**

| Scope                   | Ordering Guarantee |
| ----------------------- | ------------------ |
| Same partition key      | Yes                |
| Same shard              | Yes                |
| Across different shards | No                 |

---

### **Example**

User A events → same partition key → same shard → ordered
User B events → different key → may go to another shard → no global order

---

### **Memory line**

**Kinesis ordering = per shard, not global.**


5. What is the **retention period**, and how does replay work?
-------------------------------------------------------------------------------------------------------------------------------
Retention period is how long records stay in the stream after being written.

Default: **24 hours**
Can be extended up to **365 days**.

---

### **How replay works**

Since data is kept for the retention period:

1. Consumers can read old records again
2. They specify the **sequence number** or timestamp
3. Processing restarts from that point

---

### **When replay is used**

* Consumer failure
* Reprocessing data
* Debugging issues

---

### **Memory line**

**Retention = how long data stays. Replay = re-read from old position.**


6. What are **sequence numbers**, and why are they important?
-------------------------------------------------------------------------------------------------------------------------------
A **sequence number** is a unique identifier assigned to each record when it is written to a shard.

---

### **Why they are important**

| Purpose           | Explanation                                       |
| ----------------- | ------------------------------------------------- |
| **Ordering**      | Records in a shard are ordered by sequence number |
| **Checkpointing** | Consumers track last processed sequence number    |
| **Replay**        | Start reading from a specific sequence number     |
| **Recovery**      | Resume processing after failure                   |

---

### **Key point**

Sequence numbers are **unique within a shard**, not across all shards.

---

### **Memory line**

**Sequence number = record’s position in a shard.**


7. What is the difference between **Kinesis Data Streams and Firehose**?
-------------------------------------------------------------------------------------------------------------------------------
## **Think like this**

### 🔹 **Kinesis Data Streams (KDS)**

You receive raw streaming data and **you are responsible for processing it**.

Example:

```
App logs → Kinesis Data Streams → Your Spark/Lambda app processes data → Store result
```

You write the code that reads from the stream.

---

### 🔹 **Kinesis Firehose**

You don’t process the stream yourself. Firehose **automatically delivers data** to a destination.

Example:

```
App logs → Firehose → S3 / Redshift / OpenSearch
```

No consumer code needed.

---

## **Big difference**

| Question                     | Data Streams | Firehose    |
| ---------------------------- | ------------ | ----------- |
| Do you write consumers?      | Yes          | No          |
| Can you re-read old data?    | Yes          | No          |
| Use for real-time analytics? | Yes          | Limited     |
| Use for data lake ingestion? | Possible     | Very common |

---

## **Simple memory trick**

**Data Streams = processing layer**
**Firehose = delivery pipeline**

---

## **Real interview summary**

> Use **Data Streams** when you need custom real-time processing.
> Use **Firehose** when you just need to load streaming data into storage.

🔹 So your sentence should be:

If I need custom stream processing, I use Kinesis Data Streams.
If I just need to move streaming data to storage with minimal transformation, I use Firehose.

8. What is **enhanced fan-out**, and when would you use it?
-------------------------------------------------------------------------------------------------------------------------------
## **Normal Kinesis (without Enhanced Fan-Out)**

Imagine one water pipe (shard) and **many people drinking from it**.

* Total water = **2 MB/sec per shard**
* All consumers share it
* More consumers → each gets less

Result: **slow processing**

---

## **Enhanced Fan-Out (EFO)**

Now imagine **each person gets their own pipe**.

* Each consumer gets **its own 2 MB/sec per shard**
* No sharing
* Faster data delivery

---

## **When you need it**

Use EFO when:

* Many consumers read same stream
* Need fast processing
* Don’t want consumers to slow each other

---

## **Simple memory line**

**Normal = shared pipe**
**EFO = private pipe per consumer**


9. What are the **consumer models** in Kinesis?
-------------------------------------------------------------------------------------------------------------------------------
There are **two main ways** consumers read data from Kinesis.

### **1️⃣ Shared Throughput Model (Standard Consumer)**

* All consumers share shard read capacity
* Total read limit = **2 MB/sec per shard**
* More consumers → slower reads

Used when:

* Few consumers
* Latency not very critical

---

### **2️⃣ Enhanced Fan-Out (EFO) Consumer**

* Each consumer gets **dedicated 2 MB/sec per shard**
* No sharing
* Lower latency

Used when:

* Multiple applications read same stream
* Need fast processing

---

### **Simple comparison**

| Model  | Throughput              | Use case                   |
| ------ | ----------------------- | -------------------------- |
| Shared | Shared across consumers | Simple workloads           |
| EFO    | Dedicated per consumer  | Real-time, multi-app reads |

---

### **Memory line**

**Shared model = shared bandwidth.
EFO model = private bandwidth.**


10. What is **checkpointing**, and why is it needed?
-------------------------------------------------------------------------------------------------------------------------------
Checkpointing means **saving the last processed position (sequence number)** of a consumer.

### **Why it is needed**

| Purpose                | Explanation                             |
| ---------------------- | --------------------------------------- |
| **Failure recovery**   | Resume from last checkpoint after crash |
| **Avoid reprocessing** | Prevent duplicate processing            |
| **Progress tracking**  | Know how much data is processed         |

---

### **How it works**

Consumer processes records →
Saves sequence number →
On restart, reads from that point.

---

### **Memory line**

**Checkpoint = save your reading position.**


11. How does Kinesis ensure **durability and availability**?
-------------------------------------------------------------------------------------------------------------------------------
Kinesis is designed so data is **not lost** and service stays available.

---

### **Durability (data safety)**

* Data is stored across **multiple Availability Zones (AZs)**
* Records are replicated internally
* Even if hardware fails → data remains safe

---

### **Availability (service uptime)**

* Managed AWS service
* Automatic failure handling
* No single point of failure

---

### **What this means**

Your streaming data continues to be stored and accessible even if servers fail.

---

### **Memory line**

**Kinesis keeps data safe across multiple data centers.**


12. What is the difference between **Provisioned mode and On-Demand mode**?
-------------------------------------------------------------------------------------------------------------------------------
### **Provisioned Mode**

You manually choose the number of **shards**.

* Fixed capacity
* You scale shards yourself
* Cheaper for steady workloads

---

### **On-Demand Mode**

Kinesis automatically adjusts capacity.

* No shard management
* Handles traffic spikes
* Pay based on data volume

---

### **Simple comparison**

| Feature           | Provisioned         | On-Demand                   |
| ----------------- | ------------------- | --------------------------- |
| Capacity planning | Required            | Not required                |
| Scaling           | Manual              | Automatic                   |
| Best for          | Predictable traffic | Spiky/unpredictable traffic |

---

### **Memory line**

**Provisioned = you manage capacity.
On-Demand = AWS manages capacity.**


13. How does **resharding** work in Kinesis?
-------------------------------------------------------------------------------------------------------------------------------
### **Resharding in Kinesis**

Resharding means **changing the number of shards** to adjust throughput.

---

### **Why reshard**

* Traffic increases → need more capacity
* Traffic decreases → reduce shards to save cost

---

### **How it works**

Two operations:

| Operation        | Purpose                                 |
| ---------------- | --------------------------------------- |
| **Split shard**  | One shard becomes two → more throughput |
| **Merge shards** | Two shards become one → less capacity   |

---

### **Important**

* Data remains safe
* Consumers continue processing
* Ordering maintained within shards

---

### **Memory line**

**Reshard = split to scale up, merge to scale down.**

Note:- Reshard = split to scale up, merge to scale down.


14. What are key **Kinesis service limits** I should know?
-------------------------------------------------------------------------------------------------------------------------------
### **Key Kinesis Data Streams Service Limits**

### **Shard Limits**

| Limit                      | Value                                |
| -------------------------- | ------------------------------------ |
| Write throughput per shard | **1 MB/sec** or **1000 records/sec** |
| Read throughput per shard  | **2 MB/sec**                         |
| Max record size            | **1 MB**                             |

---

### **Retention**

| Item              | Limit    |
| ----------------- | -------- |
| Default retention | 24 hours |
| Max retention     | 365 days |

---

### **Consumers**

| Limit                      | Value                   |
| -------------------------- | ----------------------- |
| Enhanced Fan-Out consumers | Up to **20 per stream** |

---

### **Scaling**

| Item               | Limit                          |
| ------------------ | ------------------------------ |
| Reshard operations | Limited per account per region |



## 🔹 **Scaling & Performance**

---

## Section B — Scenario-Based Questions

---

15. Your stream throughput is exceeded. What happens and how do you fix it?
-------------------------------------------------------------------------------------------------------------------------------
If you write or read more than shard limits:

👉 You get **ProvisionedThroughputExceeded** errors.

* Producers fail to put records
* Consumers cannot read fast enough

---

### **Why it happens**

Each shard has fixed limits:

* Write: **1 MB/sec**
* Read: **2 MB/sec**

---

### **How to fix**

| Fix                          | Why                              |
| ---------------------------- | -------------------------------- |
| **Add shards (reshard)**     | Increases total capacity         |
| **Use better partition key** | Avoid hot shard                  |
| **Enable batching**          | Reduce API calls                 |
| **Use enhanced fan-out**     | More read capacity for consumers |

---

### **Memory line**

**Throughput exceeded = add shards or fix partition key.**


16. How do you prevent **hot shards** and data skew?
-------------------------------------------------------------------------------------------------------------------------------
### **What is a Hot Shard?**

A **hot shard** happens when **too much data goes to one shard**, while others are underused.

This occurs due to a **bad partition key choice**.

### **Why it’s a problem**

* That shard hits write/read limits
* You get **throughput exceeded** errors
* Other shards stay idle

---

### **How to prevent hot shards / data skew**

| Method                                 | Why it works                     |
| -------------------------------------- | -------------------------------- |
| **Use high-cardinality partition key** | Spreads data across shards       |
| **Avoid static keys**                  | Same key → same shard → overload |
| **Add random suffix**                  | Distributes load evenly          |
| **Monitor shard metrics**              | Detect imbalance early           |
| **Reshard**                            | Split overloaded shard           |

---

### **Bad vs Good example**

Bad key: `"user_type=premium"`
Good key: `"user_id"`

---

### **Memory line**

**Hot shard = uneven data. Fix by better partition key.**

17. How do you design a stream for **high throughput**?
-------------------------------------------------------------------------------------------------------------------------------
### **Key steps**

| Area                   | What to do                                  |
| ---------------------- | ------------------------------------------- |
| **Shards**             | Add enough shards to handle load            |
| **Partition key**      | Use high-cardinality keys to spread traffic |
| **Batching**           | Send records in batches                     |
| **Compression**        | Reduce record size                          |
| **Enhanced fan-out**   | For multiple high-speed consumers           |
| **Parallel consumers** | Use multiple workers                        |

---

### **Why this works**

Throughput = **shards × shard capacity**

More shards + even data distribution = higher performance.

---

### **Memory line**

**High throughput = more shards + good partition key + batching.**


18. Your consumer is falling behind (lag). How do you troubleshoot?
-------------------------------------------------------------------------------------------------------------------------------
Lag means consumers can’t process records as fast as they arrive.

### **What to check**

| Check                              | Why                                   |
| ---------------------------------- | ------------------------------------- |
| **IteratorAgeMilliseconds** metric | Shows processing delay                |
| **Number of shards**               | Not enough shards = low read capacity |
| **Consumer processing time**       | Code may be slow                      |
| **Batch size**                     | Too small → inefficient               |
| **Enhanced fan-out**               | Consumers may be sharing bandwidth    |
| **Hot shard**                      | One shard overloaded                  |
| **Checkpointing issues**           | Reprocessing old data                 |

---

### **How to fix**

* Increase shards
* Optimize processing logic
* Use parallel consumers
* Enable enhanced fan-out

---

### **Memory line**

**Lag = slow processing or not enough shards.**


## 🔹 **Reliability & Processing**

19. What happens if a consumer crashes? How does recovery work?
-------------------------------------------------------------------------------------------------------------------------------
### **If a Kinesis consumer crashes**

Data is **not lost**.

Kinesis keeps records for the retention period.

---

### **How recovery works**

1. Consumer reads records
2. Saves checkpoint (sequence number)
3. Crash happens
4. On restart → consumer resumes from last checkpoint

---

### **If checkpoint not saved**

Consumer may reprocess some records (duplicates).

---

### **Memory line**

**Crash → restart → continue from last checkpoint.**


20. How do you handle **duplicate records** in Kinesis consumers?
-------------------------------------------------------------------------------------------------------------------------------
### **Handling Duplicate Records in Kinesis Consumers**

Duplicates can happen because Kinesis provides **at-least-once delivery**.

### **How to handle**

| Method                         | How it helps                              |
| ------------------------------ | ----------------------------------------- |
| **Idempotent processing**      | Same record processed twice → same result |
| **Use unique record ID**       | Detect duplicates                         |
| **Store processed IDs**        | Skip already processed records            |
| **Upserts instead of inserts** | Prevent duplicate data                    |

---

### **Key idea**

Consumers must assume **duplicates are possible**.

---

### **Memory line**

**Duplicates → design idempotent consumers.**


21. How do you design idempotent processing with Kinesis?
-------------------------------------------------------------------------------------------------------------------------------
Idempotent processing means **processing the same record multiple times gives the same result**.

### **How to design**

| Step                         | What to do                                  |
| ---------------------------- | ------------------------------------------- |
| **Use unique event ID**      | Each record should have a unique identifier |
| **Check before processing**  | Skip if ID already processed                |
| **Store processed IDs**      | DB, cache, or state store                   |
| **Use upserts**              | Avoid duplicate inserts                     |
| **Avoid side effects twice** | e.g., no double billing                     |

---

### **Why needed**

Kinesis uses **at-least-once delivery**, so duplicates can occur.

---

### **Memory line**

**Idempotent = same input twice → same output.**

22. How do you detect and prevent **data loss** in Kinesis?
-------------------------------------------------------------------------------------------------------------------------------
Good catch — let’s answer this the **interview way**, focused and practical.

---

## **First truth**

👉 **Kinesis itself is durable** (data replicated across AZs).
Most “data loss” happens due to **design mistakes**, not the service.

---

## 🔍 **How data loss can actually happen**

| Cause                 | Why                                  |
| --------------------- | ------------------------------------ |
| **Retention expired** | Consumer was too slow, data aged out |
| **Producer errors**   | Records failed to write              |
| **No retry logic**    | Failed puts were not retried         |
| **Bad checkpointing** | Consumer skipped records             |
| **Hot shard**         | Throughput exceeded, writes dropped  |

---

## 🛡 **How to PREVENT data loss**

| Action                                   | Why it works                        |
| ---------------------------------------- | ----------------------------------- |
| **Monitor IteratorAge**                  | Detect lag before retention expires |
| **Increase retention**                   | Give consumers more time            |
| **Retry producer writes**                | Avoid record loss                   |
| **Handle ProvisionedThroughputExceeded** | Don’t drop records                  |
| **Good partition key**                   | Prevent hot shards                  |
| **Checkpoint correctly**                 | Don’t skip data                     |

---

## 🧠 **How to DETECT potential loss**

| Metric                                  | Meaning            |
| --------------------------------------- | ------------------ |
| **IncomingRecords vs ProcessedRecords** | Detect mismatch    |
| **IteratorAgeMilliseconds**             | Growing age = risk |
| **PutRecords errors**                   | Producer failures  |

---

## 🎯 Interview summary

> Data loss in Kinesis usually happens due to **retention expiry, producer failures, or hot shards**.
> We prevent it by **monitoring lag, increasing retention, retrying writes, and using proper checkpointing**.

---

### 🧠 Memory line

**Lag + retention expiry = data loss risk. Monitor and retry.**

## 🔹 **Integration & Use Cases**

23. How do you process Kinesis data with **Lambda**?
-------------------------------------------------------------------------------------------------------------------------------
Lambda can act as a **consumer** for Kinesis streams.

### **How it works**

1. Kinesis stream receives records
2. Lambda is configured as a trigger
3. Lambda automatically reads records in batches
4. Your function processes the data
5. Checkpointing is handled by AWS

---

### **Important details**

| Feature          | Explanation                               |
| ---------------- | ----------------------------------------- |
| Batch processing | Lambda processes multiple records at once |
| Parallelism      | One Lambda per shard                      |
| Retry behavior   | Failed batch is retried                   |
| Ordering         | Maintained per shard                      |

---

### **Use cases**

* Real-time data transformation
* Filtering events
* Loading into databases

---

### **Memory line**

**Kinesis → Lambda trigger → automatic processing.**


24. How do you build a **real-time analytics pipeline** using Kinesis?
-------------------------------------------------------------------------------------------------------------------------------
## 🏦 **Use Case: Real-Time Fraud Detection Pipeline**

A bank wants to detect fraudulent transactions **within seconds**.

---

### **Pipeline Architecture**

**Banking App → Kinesis → Real-Time Processing → Alert + Storage**

---

### **Step-by-step Flow**

### **1️⃣ Data Ingestion**

Every card transaction generates an event:

```
transaction_id, account_id, amount, location, device_id, timestamp
```

Sent to **Kinesis Data Streams**.

---

### **2️⃣ Real-Time Processing (Analytics Layer)**

A **Spark Streaming job (EMR)** or **Kinesis Data Analytics**:

* Validates transaction
* Enriches with user history (last location, avg spend)
* Applies fraud rules / ML model
* Assigns **fraud risk score**

---

### **3️⃣ Real-Time Action**

If risk score high:

* Send alert to **Fraud API**
* Block transaction
* Notify customer

---

### **4️⃣ Storage Layer**

All transactions stored in:

| Storage        | Purpose               |
| -------------- | --------------------- |
| **S3**         | Historical data lake  |
| **Redshift**   | Reporting & audits    |
| **OpenSearch** | Monitoring dashboards |

---

### **Why Kinesis is used**

| Need                  | How Kinesis helps                   |
| --------------------- | ----------------------------------- |
| High transaction rate | Handles large streams               |
| Low latency           | Near real-time detection            |
| Multiple consumers    | Fraud detection + storage pipelines |

---

### 🎯 Interview Summary

> Banking transactions stream into Kinesis, real-time analytics detects fraud, actions are triggered instantly, and data is stored for audit and reporting.

---

### 🧠 Memory Line

**Transaction → Kinesis → Fraud detection → Alert + Store.**


25. How do you deliver Kinesis data to **S3**?
-------------------------------------------------------------------------------------------------------------------------------
The easiest way is using **Kinesis Data Firehose**.

### **Flow**

**Data Source → Kinesis Data Streams → Firehose → S3**

---

### **How it works**

1. Kinesis Data Streams collects streaming data
2. Firehose reads from the stream
3. Firehose buffers data (size/time)
4. Firehose writes files to S3 automatically

---

### **Benefits**

| Feature            | Why useful                |
| ------------------ | ------------------------- |
| Automatic delivery | No custom consumer needed |
| Buffering          | Efficient S3 writes       |
| Format conversion  | JSON → Parquet/ORC        |
| Compression        | Reduces storage cost      |

---

### **Memory line**

**Stream data → Firehose → S3.**

26. How would you migrate from Kafka to Kinesis?
-------------------------------------------------------------------------------------------------------------------------------
Goal: Move streaming pipeline from Kafka to AWS-native Kinesis.

### **Step-by-step approach**

| Step                              | Action                                                            |
| --------------------------------- | ----------------------------------------------------------------- |
| **1. Create Kinesis stream**      | Size shards based on Kafka topic throughput                       |
| **2. Map partitions → shards**    | Decide partition key strategy                                     |
| **3. Replace producers**          | Update apps to write to Kinesis API                               |
| **4. Migrate consumers**          | Rewrite Kafka consumers to Kinesis consumers (Lambda, Spark, KCL) |
| **5. Handle offsets**             | Use checkpointing instead of Kafka offsets                        |
| **6. Replay historical data**     | Use Kafka Connect / MirrorMaker to push old data                  |
| **7. Test ordering & throughput** | Ensure partition key distributes load                             |
| **8. Cutover**                    | Switch producers fully to Kinesis                                 |

---

### **Key challenges**

* Different partitioning logic
* Consumer model change
* Throughput planning (shards vs partitions)

### **Memory line**

**Kafka partitions → Kinesis shards.
Offsets → checkpoints.**


27. When would you use **Kinesis instead of MSK**?
-------------------------------------------------------------------------------------------------------------------------------
### **When to Use Kinesis Instead of MSK**

Use **Kinesis** when you want a **simpler, AWS-native streaming solution** with less operational effort.

---

| Situation                         | Why Kinesis fits      |
| --------------------------------- | --------------------- |
| No Kafka ecosystem needed         | Kinesis is AWS-native |
| Minimal operations                | No broker management  |
| Spiky or unpredictable traffic    | On-Demand scaling     |
| Simple pipelines (ingest → store) | Firehose integration  |
| Serverless processing             | Lambda integration    |

---

### **Use MSK instead when**

* You need Kafka APIs/tools
* Complex stream processing
* Very high throughput & low latency
* Multi-consumer advanced use cases

---

### **Memory line**

**Kinesis = simpler, AWS-native.
MSK = full Kafka power.**



## 🔹 **Monitoring & Operations**

28. What CloudWatch metrics are important for monitoring Kinesis?
-------------------------------------------------------------------------------------------------------------------------------
### **Important CloudWatch Metrics for Kinesis Data Streams**

These help monitor stream health and performance.

---

| Metric                                    | What it tells you                           |
| ----------------------------------------- | ------------------------------------------- |
| **IncomingRecords / IncomingBytes**       | Data being written to the stream            |
| **PutRecord.Success / PutRecord.Failure** | Producer write success/failure              |
| **ReadProvisionedThroughputExceeded**     | Consumers exceeding read limit              |
| **WriteProvisionedThroughputExceeded**    | Producers exceeding write limit             |
| **IteratorAgeMilliseconds**               | Consumer lag (how far behind processing is) |
| **GetRecords.Success**                    | Consumer read success rate                  |
| **OutgoingBytes**                         | Data being read by consumers                |
| **EnhancedFanOutConsumers**               | EFO consumer activity                       |

---

### **Most critical in interviews**

👉 **IteratorAgeMilliseconds** → Detects processing delay
👉 **ThroughputExceeded metrics** → Detect scaling issues

---

### **Memory line**

**Watch write rate, read rate, lag, and throughput errors.**


29. How do you monitor shard health and consumer lag?
-------------------------------------------------------------------------------------------------------------------------------
Use **CloudWatch metrics**.

## 🔹 **Consumer Lag**

Metric: **IteratorAgeMilliseconds**

* Shows how old the last processed record is
* Increasing value = consumer is falling behind

---

## 🔹 **Shard Health**

| Metric                                 | What it indicates               |
| -------------------------------------- | ------------------------------- |
| **WriteProvisionedThroughputExceeded** | Shard overloaded on writes      |
| **ReadProvisionedThroughputExceeded**  | Consumers hitting read limit    |
| **IncomingBytes/Records**              | Load distribution across shards |

If one shard has much higher load → hot shard.

---

### **Simple idea**

* Lag growing → consumer slow
* Throughput exceeded → shard overloaded

---

### **Memory line**

**Lag = IteratorAge. Health = throughput metrics.**


30. How do you reduce **Kinesis costs**?
-------------------------------------------------------------------------------------------------------------------------------
| Action                                   | Why it saves cost                             |
| ---------------------------------------- | --------------------------------------------- |
| **Right-size shards**                    | Avoid over-provisioning capacity              |
| **Use On-Demand mode for spiky traffic** | Pay only for usage                            |
| **Optimize partition key**               | Prevent hot shards and unnecessary resharding |
| **Batch records**                        | Fewer API calls                               |
| **Compress data**                        | Lower data volume                             |
| **Reduce retention period**              | Less storage cost                             |
| **Disable unused EFO consumers**         | EFO has extra cost                            |
| **Monitor usage**                        | Adjust shards based on metrics                |

---

### **Key idea**

Cost mainly comes from:

* Number of shards
* Data volume
* Retention duration

---

### **Memory line**

**Fewer shards + less data + shorter retention = lower cost.**


---

## Quick Reference — Kinesis Data Streams Cheat Sheet

| Question | Answer |
|---|---|
| Write limit per shard | 1 MB/sec or 1,000 records/sec |
| Read limit per shard | 2 MB/sec |
| Max record size | 1 MB |
| Default retention | 24 hours |
| Max retention | 365 days |
| Ordering scope | Per shard only (not global) |
| Partition key determines | Which shard the record goes to |
| Same partition key → | Same shard → ordered delivery |
| Hot shard cause | Low-cardinality partition key |
| Hot shard fix | Use high-cardinality key (e.g. user_id) |
| Consumer lag metric | GetRecords.IteratorAgeMilliseconds |
| Consumer models | Shared (2 MB/sec shared) vs Enhanced Fan-Out (2 MB/sec per consumer) |
| EFO use case | Multiple consumers reading same stream fast |
| Checkpointing purpose | Resume from last position after crash |
| Duplicate handling | At-least-once → build idempotent consumers |
| Reshard types | Split (scale up) and Merge (scale down) |
| Provisioned vs On-Demand | Provisioned = manage shards; On-Demand = auto-scales |
| Throughput exceeded error | ProvisionedThroughputExceeded |
| Data loss prevention | Monitor IteratorAge, increase retention, retry puts |
| Deliver to S3 | Use Kinesis Data Firehose as a consumer |
| When to use vs SQS | Real-time ordered multi-consumer streaming → KDS; reliable task queue → SQS |
