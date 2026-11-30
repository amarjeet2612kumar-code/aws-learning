# Phase 3.2 — Kinesis Data Firehose Interview Questions

---

## Section A — Core Concepts

---

### 1. What is Kinesis Data Firehose and what problem does it solve?
----------------------------------------------------------------------------------------------------------------------------------
Kinesis Data Firehose is a fully managed data delivery service designed to ingest, buffer, transform, and load streaming data into storage and 
analytics destinations without you managing infrastructure.

It is a streaming ingestion-to-storage pipeline as a service.

Core Problem It Solves

In real-time data architectures, the hard part is not producing events — it is reliably delivering massive streams of data into 
storage/analytics systems with:-

batching

compression

format conversion

retry logic

scaling

fault tolerance

Firehose removes this operational burden.

The Technical Pain Points It Eliminates:-

| Problem in Streaming Systems                    | How Firehose Solves It            |
| ----------------------------------------------- | --------------------------------- |
| Writing custom consumers to read streams        | No consumer code required         |
| Managing scaling under variable traffic         | Auto-scales throughput            |
| Handling backpressure & buffering               | Built-in buffer (size/time based) |
| Data format transformation (JSON → Parquet/ORC) | Native format conversion          |
| Compression before storage                      | GZIP, Snappy, ZIP                 |
| Retry on delivery failures                      | Automatic retry with backoff      |
| Secure delivery                                 | IAM, VPC, encryption              |
| Monitoring pipeline health                      | CloudWatch metrics built-in       |

2. How is Firehose different from Kinesis Data Streams?
----------------------------------------------------------------------------------------------------------------------------------
## Firehose vs Kinesis Data Streams

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2021/03/31/bdb1222-seamless-data-streaming-kds-ddb-1.jpg)

![Image](https://docs.aws.amazon.com/images/streams/latest/dev/images/architecture.png)

![Image](https://docs.aws.amazon.com/images/firehose/latest/dev/images/fh-flow-s3.png)

![Image](https://d2908q01vomqb2.cloudfront.net/f6e1126cedebf23e1463aee73f9df08783640400/2023/04/04/archscreenshot.png)

| Aspect                  | Amazon Kinesis Data Firehose            | Amazon Kinesis Data Streams               |
| ----------------------- | --------------------------------------- | ----------------------------------------- |
| **Purpose**             | Data **delivery** service               | Real-time **stream processing** platform  |
| **User responsibility** | No consumer management                  | You build & manage consumers              |
| **Data processing**     | Minimal (mainly transform via Lambda)   | Complex real-time processing possible     |
| **Latency**             | Seconds to minutes (buffered)           | Milliseconds (low latency)                |
| **Scaling model**       | Automatic scaling                       | Shard-based scaling (manual/auto)         |
| **Data retention**      | Not designed for long retention         | Retains data (24 hrs–7 days or more)      |
| **Replay capability**   | No replay after delivery                | Can re-read/replay data                   |
| **Batching**            | Automatic                               | You implement batching                    |
| **Failure handling**    | Managed retries                         | Must handle in consumer logic             |
| **Use case**            | Load data into S3, Redshift, OpenSearch | Real-time analytics, ETL, fraud detection |
| **Complexity**          | Very low                                | Higher (requires stream app design)       |

---

### Quick Summary

* **Kinesis Data Streams = streaming data platform for real-time processing**
* **Firehose = automated pipeline to move streaming data into storage systems**

👉 Use **Streams** when you need **custom processing or replay**.
👉 Use **Firehose** when you just need **reliable delivery with no operational overhead**.

3. What destinations does Firehose support?
----------------------------------------------------------------------------------------------------------------------------------
## Destinations Supported by Amazon Kinesis Data Firehose

![Image](https://d2908q01vomqb2.cloudfront.net/f6e1126cedebf23e1463aee73f9df08783640400/2023/04/04/archscreenshot.png)

![Image](https://docs.aws.amazon.com/images/firehose/latest/dev/images/fh-flow-rs.png)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2020/04/06/FirehoseVPC8.png)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2020/04/06/FirehoseVPC2.png)

Firehose can directly deliver streaming data to the following targets:

* **Amazon S3**

  * Most common destination
  * Used for data lakes, archival storage, and downstream analytics

* **Amazon Redshift**

  * Loads streaming data into a data warehouse
  * Firehose stages data in S3 before loading

* **Amazon OpenSearch Service**

  * For log analytics, search, observability dashboards

* **HTTP Endpoints (Custom or Third-party)**

  * Send data to external systems, SaaS platforms, or internal APIs

* **Splunk**

  * Native integration for security monitoring and log intelligence

---

### Key Point

Firehose is focused on **analytics and storage destinations**, not application-to-application messaging.
It acts as the **delivery layer** between streaming producers and systems where data is stored or analyzed.


4. What is **buffering** in Firehose?
----------------------------------------------------------------------------------------------------------------------------------
## Buffering in Amazon Kinesis Data Firehose

![Image](https://miro.medium.com/0%2AtJEWfkwVfGj5YAlu.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AqCAZbeZVjL1usTvxfJT7Qg.png)

![Image](https://www.akamai.com/site/en/images/article/2023/what-is-buffering.png)

![Image](https://www.cloudflare.com/img/learning/performance/what-is-streaming/streaming-video-buffering.svg)

**Buffering** is the mechanism Firehose uses to **temporarily accumulate incoming streaming records before delivering them to the destination**.

### Why buffering exists

Streaming data arrives as many small records. Sending each record individually would:

* increase API calls
* reduce throughput efficiency
* raise storage/compute cost

Buffering groups records into optimized batches.

### How it works

Firehose delivers data when **either** of these thresholds is met:

* **Buffer size threshold** — e.g., 1 MB, 5 MB, etc.
* **Buffer interval threshold** — e.g., 60 seconds, 300 seconds

Whichever condition is reached first triggers delivery.

### What buffering achieves

* Efficient batching of small records
* Lower destination write overhead
* Better compression ratios
* Improved analytics performance (larger files in S3/Redshift)

### Trade-off

More buffering = better efficiency but **higher delivery latency**.
Less buffering = lower latency but more small files and higher cost.

### In one line

**Buffering = temporary staging of streaming data so Firehose can batch and efficiently deliver it to storage systems.**


5. What are **buffer size and buffer interval**?
----------------------------------------------------------------------------------------------------------------------------------
Default Firehose buffering = 5 MiB or 60 seconds (deliver on whichever comes first), unless you explicitly change it.

6. What data format conversions does Firehose support?
----------------------------------------------------------------------------------------------------------------------------------
Firehose natively converts JSON streaming data into Parquet or ORC, making data lake storage more efficient and query-optimized.

7. What compression options are available?
----------------------------------------------------------------------------------------------------------------------------------
Firehose supports GZIP, Snappy, ZIP, or no compression, with Snappy commonly used for Parquet/ORC analytics workloads.

8. How does Firehose ensure data delivery?
----------------------------------------------------------------------------------------------------------------------------------
## How Amazon Kinesis Data Firehose Ensures Data Delivery

![Image](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2022/06/03/Flow-Logs-to-Kinesis-Firehose.png)

![Image](https://docs.aws.amazon.com/images/firehose/latest/dev/images/fh-flow-s3.png)

![Image](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2024/01/11/RDS_Blog_1-Page-2.png)

![Image](https://d2908q01vomqb2.cloudfront.net/da4b9237bacccdf19c0760cab7aec4a8359010b0/2022/06/09/rds-ha-5.png)

Firehose is built for **reliable, fault-tolerant data delivery** in streaming pipelines.

---

### **Key Reliability Mechanisms**

* **Automatic Buffering**
  Data is first stored in an internal buffer before delivery, preventing loss from transient spikes or destination slowness.

* **Retry Mechanism**
  If delivery to the destination fails (e.g., network issue, throttling), Firehose automatically retries using backoff logic.

* **Multi-AZ Durability**
  Data is stored redundantly across Availability Zones before successful delivery.

* **Backup to S3 (Failure Handling)**
  Failed records can be redirected to an S3 backup bucket for later inspection and reprocessing.

* **At-least-once Delivery Guarantee**
  Records are delivered at least once (duplicates are possible but data loss is avoided).

* **Automatic Scaling**
  Throughput scaling prevents drops during traffic surges.

* **Monitoring & Alerts**
  CloudWatch metrics track delivery success, failures, and latency.

9. Can you replay data from Firehose?
----------------------------------------------------------------------------------------------------------------------------------
**No.** Amazon Kinesis Data Firehose **does not support data replay** because it does not retain records after delivery. It is a **forward-only 
delivery service**.

If replay is needed, you must either enable **S3 backup** or use **Amazon Kinesis Data Streams**, which provides data retention and reprocessing 
capability.

10. What is the role of Lambda in Firehose?
----------------------------------------------------------------------------------------------------------------------------------
**AWS Lambda in Amazon Kinesis Data Firehose is used for in-stream data transformation before delivery.**

It can clean, enrich, filter, or reformat records (e.g., convert logs/CSV to JSON, mask sensitive fields) and then returns the processed data to 
Firehose for delivery to the destination.

11. How does Firehose handle failures?
----------------------------------------------------------------------------------------------------------------------------------
## Failure Handling in Amazon Kinesis Data Firehose

![Image](https://www.splunk.com/en_us/blog/tips-and-tricks/media_1ccff0f69739f7b8b1042ceb1b10e3098be6f7845.avif?format=pjpg\&optimize=medium\&width=1200)

![Image](https://docs.aws.amazon.com/images/firehose/latest/dev/images/fh-flow-es.png)

![Image](https://learn.microsoft.com/en-us/azure/databricks/_static/images/dlt/dlt-recover-streaming-flow.png)

![Image](https://media2.dev.to/dynamic/image/width%3D1280%2Cheight%3D720%2Cfit%3Dcover%2Cgravity%3Dauto%2Cformat%3Dauto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Fsg3evu80bva0lwjj6vxd.png)

**Firehose is designed for fault-tolerant, reliable delivery.**

### **How it handles failures**

* **Automatic Retries**
  If delivery to the destination fails (throttling, network errors), Firehose retries with backoff.

* **Buffering Protection**
  Data stays in the internal buffer until delivery succeeds or retry duration expires.

* **S3 Backup for Failed Records**
  Records that cannot be delivered can be redirected to an S3 backup bucket for later analysis and reprocessing.

* **Lambda Processing Failures**
  If a Lambda transformation fails, those records can be routed to the failure S3 bucket.

* **At-Least-Once Delivery**
  Firehose prioritizes durability over duplication — data may be delivered more than once, but not lost.

* **Monitoring**
  Delivery errors and retries are visible through CloudWatch metrics and logs.

---

### **Summary Line**

**Firehose handles failures using retries, buffering, S3 backup for failed records, and an at-least-once delivery model to prevent data loss.**


12. How does encryption work in Firehose?
----------------------------------------------------------------------------------------------------------------------------------
## Encryption in Amazon Kinesis Data Firehose

![Image](https://docs.aws.amazon.com/images/datasync/latest/userguide/images/datasync-encryption-in-transit-diagram.png)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2017/03/31/encrypt_decrypt_1_1_1.gif)

![Image](https://media.amazonwebservices.com/blog/s3_sse_3.png)

![Image](https://media.amazonwebservices.com/blog/2014/s3_sse_customer_key_2.png)

Firehose secures data using **encryption in transit** and **encryption at rest**.

---

### **1️⃣ Encryption in Transit**

* Data sent to Firehose endpoints uses **HTTPS (TLS)**.
* Protects data from interception while moving from producers to Firehose and from Firehose to destinations.

---

### **2️⃣ Encryption at Rest (Within Firehose)**

* Data buffered inside Firehose is encrypted.
* Uses **AWS Key Management Service (KMS)** keys.
* You can use:

  * AWS-managed keys
  * Customer-managed KMS keys

---

### **3️⃣ Encryption at Destination**

Firehose can deliver data to encrypted destinations:

| Destination    | Encryption Method                          |
| -------------- | ------------------------------------------ |
| **S3**         | Server-Side Encryption (SSE-S3 or SSE-KMS) |
| **Redshift**   | Cluster encryption                         |
| **OpenSearch** | Domain encryption                          |

---

### **Security Model**

* IAM controls access
* KMS manages encryption keys
* TLS secures network transmission

---

### **Interview One-Liner**

**Firehose encrypts data in transit using TLS and at rest using KMS, and it supports delivering data to encrypted destinations like S3 
with SSE-KMS.**

13. What are Firehose limits?
----------------------------------------------------------------------------------------------------------------------------------
In One Summary

Firehose has fixed limits on:
✔ record size (1,000 KiB)
✔ batch size (500 records or 4 MiB)
✔ throughput (default ~5 MB/sec, ~2k PUTs/sec, ~5 k records/sec)
✔ control API request rates (about 5/sec)
✔ dynamic partitions (500)

Many limits (especially throughput and partitions) can be raised with AWS service quota requests if your workload needs more capacity.

14. How does Firehose scale?
----------------------------------------------------------------------------------------------------------------------------------
## Scaling in Amazon Kinesis Data Firehose

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2018/10/31/kinesis-auto-scaling-1.gif)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2020/09/21/serverless-analytics-pipeline-2-840x630.jpg)

![Image](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2020/12/09/Architecture-Chart.jpg)

![Image](https://outshift-headless-cms-s3.s3.us-east-2.amazonaws.com/blog/autoscaling-kinesis-data-streams-in-epsagon/solution-architecture.png)

Firehose is **serverless and automatically scalable**, meaning users do not manage capacity.

### **How Scaling Works**

* **Automatic Throughput Scaling**
  Firehose adjusts to incoming data volume without shard or partition management.

* **No Capacity Planning**
  Unlike Kinesis Data Streams, you don’t provision shards or throughput units.

* **Elastic Buffering**
  Internal buffers expand to absorb traffic spikes before delivery.

* **Destination-Aware Scaling**
  Firehose adapts delivery rate based on destination limits (e.g., S3, Redshift load speed).

* **Managed Backpressure Handling**
  If the destination slows down, Firehose buffers and retries instead of dropping data.

* **Parallel Delivery**
  Data is delivered in parallel batches to maintain throughput.

---

### **What This Means Architecturally**

Firehose scales **horizontally behind the scenes**, handling producer spikes, batching, and retries automatically.

---

### **Interview One-Liner**

**Firehose scales automatically and elastically with incoming data, removing the need for shard management or capacity provisioning.**

15. What are delivery streams?
----------------------------------------------------------------------------------------------------------------------------------
## Amazon Kinesis Data Firehose — Delivery Stream (Simple)

![Image](https://static.wixstatic.com/media/904900_9dad0b2e2ea94dffbe4e162f894b6fc5~mv2.png/v1/fill/w_980%2Ch_469%2Cal_c%2Cq_90%2Cusm_0.66_1.00_0.01%2Cenc_avif%2Cquality_auto/904900_9dad0b2e2ea94dffbe4e162f894b6fc5~mv2.png)

![Image](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2022/06/03/Flow-Logs-to-Kinesis-Firehose.png)

![Image](https://storage.googleapis.com/gweb-cloudblog-publish/images/2_streaming_data.max-2000x2000.jpg)

![Image](https://www.altexsoft.com/media/2020/03/Stream-processing-pipeline.png)

**A delivery stream is just a pipeline you create in Firehose.**

It is the **thing that receives your data and sends it somewhere**.

---

### Think of it like this:

**Producer → Delivery Stream → Destination**

---

### What it does automatically

* Receives streaming data
* Temporarily stores (buffers) it
* Optionally transforms it (using Lambda)
* Compresses or changes format if configured
* Sends it reliably to a destination (like S3)

---

### Very simple definition

> **A delivery stream is the data pipeline inside Firehose that moves data from source to destination.**

---

### Example

App logs → Delivery Stream → S3 bucket

You don’t manage servers, scaling, or retries — the delivery stream handles it.


## Section B — Scenario-Based Questions

---

### 16. You need to ingest logs into S3 with minimal coding. What would you use?
----------------------------------------------------------------------------------------------------------------------------------
## ✅ Answer

Use **Amazon Kinesis Data Firehose**.

![Image](https://d2908q01vomqb2.cloudfront.net/f6e1126cedebf23e1463aee73f9df08783640400/2023/04/04/archscreenshot.png)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2024/10/31/BDB-4772-image001.png)

![Image](https://docs.aws.amazon.com/images/firehose/latest/dev/images/fh-flow-s3.png)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2022/06/09/Firehose-Lambda-Image-2a.png)

### **Why?**

* Directly delivers streaming logs to **Amazon S3**
* No servers or consumers to manage
* Built-in buffering, batching, and retries
* Supports compression and format conversion
* Automatically scales

### **Interview Line**

**For log ingestion into S3 with minimal coding and no infrastructure management, Kinesis Data Firehose is the best choice.**


17. You need to convert JSON logs into Parquet before storing. How?
----------------------------------------------------------------------------------------------------------------------------------
## ✅ Answer

Use **Amazon Kinesis Data Firehose Record Format Conversion**.

![Image](https://docs.coiled.io/_images/636d733d2f19c63b2e0d5eb8_overproduction.png)

![Image](https://miro.medium.com/1%2A4XgasLXDbUZxIUscjfa4Yg.png)

![Image](https://docs.aws.amazon.com/images/firehose/latest/dev/images/fh-flow-s3.png)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2018/05/10/AthenaFirehose1.png)

### **How to do it**

1. Send **JSON logs** to a Firehose delivery stream.
2. Enable **Record Format Conversion** in Firehose settings.
3. Define a schema in **AWS Glue Data Catalog**.
4. Choose **Parquet** as the output format.
5. Set **S3** as the destination.

Firehose will automatically convert JSON → Parquet before storing files in S3.

---

### **Interview Line**

**Configure Firehose with record format conversion using a Glue schema to automatically convert JSON logs into Parquet during delivery to S3.**


18. Firehose delivery to S3 is delayed. What could be the reason?
----------------------------------------------------------------------------------------------------------------------------------
## Amazon Kinesis Data Firehose → S3 Delivery Delay Causes

![Image](https://miro.medium.com/0%2AtJEWfkwVfGj5YAlu.png)

![Image](https://miro.medium.com/1%2AU16ANvMDwJp56Jq_UI4yJA.jpeg)

![Image](https://www.researchgate.net/publication/228939752/figure/fig4/AS%3A339833928077326%401458034131246/Parameters-for-buffer-size-and-threshold-definition.png)

![Image](https://d2908q01vomqb2.cloudfront.net/1b6453892473a467d07372d45eb05abc2031647a/2021/07/06/streaming-1.png)

If Firehose delivery to **Amazon S3** is delayed, it’s usually due to buffering or downstream constraints.

### **Common Reasons**

* **Large Buffer Interval**
  Delivery waits until the time threshold (e.g., 300 sec).

* **Large Buffer Size**
  Low traffic may take time to reach the size limit.

* **Low Incoming Data Volume**
  Stream not producing enough data to trigger size-based delivery.

* **Lambda Transformation Delay**
  Slow or failing Lambda processing increases end-to-end latency.

* **S3 Throttling / Permission Issues**
  Write failures cause retries, delaying final delivery.

* **Retry Backoff**
  Temporary network or service errors trigger retry cycles.

* **Compression / Format Conversion Overhead**
  Parquet/ORC conversion adds processing time.

---

### **Interview One-Liner**

**S3 delivery delay usually happens because buffering thresholds aren’t met quickly, traffic is low, or retries/Lambda processing slow the pipeline.**

19. You want near real-time analytics, but Firehose has delay. What to use?
----------------------------------------------------------------------------------------------------------------------------------
## ✅ Answer

Use **Amazon Kinesis Data Streams** (optionally with processing like Lambda or Flink).

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2023/10/31/bdb3757-003.png)

![Image](https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2023/10/26/A-serverless-streaming-data-pipeline-using-Amazon-Kinesis-and-AWS-Glue-1024x509.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A13280/1%2Aq3ERqZtZnCX9TNN6_3EsdQ.png)

![Image](https://docs.aws.amazon.com/images/streams/latest/dev/images/architecture.png)

### **Why not Firehose?**

* Firehose buffers data (size/time thresholds)
* Delivery latency = seconds to minutes
* Designed for delivery, not low-latency processing

### **Why Kinesis Data Streams?**

* Millisecond-level ingestion latency
* Data retention for replay
* Multiple consumers can process in parallel
* Suitable for real-time dashboards, alerts, fraud detection

---

### **Interview Line**

**For near real-time analytics, use Kinesis Data Streams instead of Firehose because Streams support low-latency processing without delivery
 buffering delays.**


20. How do you handle transformation errors in Firehose?
----------------------------------------------------------------------------------------------------------------------------------
## Handling Transformation Errors in Amazon Kinesis Data Firehose

![Image](https://d2908q01vomqb2.cloudfront.net/887309d048beef83ad3eabf2a79a64a389ab1c9f/2017/05/19/EKKStack.png)

![Image](https://www.scaler.com/topics/images/kinesis-data-firehose-system-architecture-2.webp)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1400/1%2AlUCOm-INJYzrHxermWYElg.gif)

![Image](https://www.linuxdeveloper.space/assets/apache-beam/overall-retry-strategy.png)

Transformation in Firehose is done using **AWS Lambda**. When errors occur, Firehose provides built-in failure handling.

### **How errors are handled**

* **Lambda returns failure**
  If Lambda marks a record as failed or times out, Firehose treats it as a transformation error.

* **Failed records to S3 backup**
  You can configure an **S3 error bucket**. Failed records are stored there for later analysis and reprocessing.

* **Retry behavior**
  Firehose retries transient Lambda invocation errors automatically.

* **Partial batch handling**
  Successful records in a batch continue; only failed ones are redirected.

* **Monitoring**
  CloudWatch metrics/logs show transformation failures.

---

### **Best Practice**

* Log error details in Lambda
* Store failed records in S3
* Reprocess them later via batch jobs or Glue/Spark

---

### **Interview One-Liner**

**Firehose handles transformation errors by retrying Lambda invocations and routing failed records to an S3 backup bucket for later reprocessing.**


21. How do you monitor Firehose delivery failures?
----------------------------------------------------------------------------------------------------------------------------------
Firehose failures are monitored via CloudWatch metrics, error logs, S3 backup for failed records, and CloudWatch alarms.

22. How do you reduce Firehose costs?
----------------------------------------------------------------------------------------------------------------------------------
## Cost Optimization in Amazon Kinesis Data Firehose

![Image](https://www.gitta.info/DataCompress/en/image/compression.jpg)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1126/0%2AvWHK7tn_sxWl_U6k.png)

![Image](https://cdn.prod.website-files.com/63ccf2f0ea97be12ead278ed/6479d34866708303b7d7767e_stream%20vs%20batch.png)

![Image](https://estuary.dev/static/2653176598b40dcadba795949b115de6/16e22/batch_vs_stream_processing_f477419e56.png)

Firehose cost is mainly driven by **data volume ingested and processing features used**.

### **Ways to Reduce Cost**

* **Increase Buffer Size**
  Larger batches → fewer files → lower S3 request cost.

* **Use Compression (GZIP/Snappy)**
  Reduces data size and storage cost.

* **Enable Parquet/ORC Conversion**
  Columnar formats reduce storage and query scan cost.

* **Filter Unnecessary Data (Lambda)**
  Drop useless logs before delivery.

* **Avoid Overusing Lambda**
  Keep transformations lightweight to avoid extra processing cost.

* **Use Correct Destination**
  Send raw data to S3 first, not directly to expensive analytics systems.

* **Partition Data Smartly in S3**
  Improves query efficiency, reducing downstream analytics cost.

---

### **Key Idea**

Lower cost = **less data, larger files, compressed, analytics-optimized format**.

---

### **Interview One-Liner**

**Reduce Firehose cost by batching more, compressing data, converting to Parquet/ORC, filtering unnecessary records, and minimizing transformation 
overhead.**


23. When should you use Firehose instead of Data Streams?
----------------------------------------------------------------------------------------------------------------------------------
## When to Use Amazon Kinesis Data Firehose Instead of Amazon Kinesis Data Streams

![Image](https://d2908q01vomqb2.cloudfront.net/f6e1126cedebf23e1463aee73f9df08783640400/2023/04/04/archscreenshot.png)

![Image](https://qentelli.com/sites/default/files/inline-images/continuous-delivery-pipeline.jpg)

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2021/02/19/data-analytics-update-2-final.jpg)

![Image](https://docs.aws.amazon.com/images/whitepapers/latest/aws-serverless-data-analytics-pipeline/images/da-pipeline.png)

Use **Firehose** when your goal is **reliable data delivery**, not complex stream processing.

---

### **Choose Firehose When**

* You only need to **load data into S3, Redshift, or OpenSearch**
* **No custom consumers** are required
* Minimal coding and ops effort is preferred
* You want built-in:

  * Buffering & batching
  * Compression
  * Format conversion (JSON → Parquet/ORC)
  * Automatic retries
* Latency of **seconds–minutes** is acceptable
* No need for replay or long retention

---

### **Avoid Firehose If**

* You need **millisecond latency**
* You must **reprocess or replay data**
* Multiple applications need to consume the stream
* Complex real-time analytics or transformations are required

---

### **Rule of Thumb**

| Requirement                   | Use          |
| ----------------------------- | ------------ |
| Simple ingestion → storage    | Firehose     |
| Real-time processing platform | Data Streams |

---

### **Interview One-Liner**

**Use Firehose for managed, low-ops streaming delivery to storage systems; use Data Streams when you need real-time processing, replay, or multiple
 consumers.**

24. How do you secure data flowing through Firehose?
----------------------------------------------------------------------------------------------------------------------------------
## Securing Data in Amazon Kinesis Data Firehose

![Image](https://maturitymodel.security.aws.dev/en/acm.png)

![Image](https://miro.medium.com/v2/resize%3Afit%3A1164/0%2AOhsWhKG9txMvRc4R.png)

![Image](https://docs.aws.amazon.com/images/IAM/latest/UserGuide/images/intro-diagram%20_policies_800.png)

![Image](https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2023/03/01/Picture1-26.png)

Security in Firehose covers **identity, encryption, and network controls**.

---

### **1️⃣ Encryption in Transit**

* Data is sent over **HTTPS (TLS)**
* Protects data from interception during transmission

---

### **2️⃣ Encryption at Rest**

* Firehose buffers are encrypted using **AWS Key Management Service (KMS)**
* Use AWS-managed or customer-managed keys

---

### **3️⃣ Secure Destinations**

| Destination | Security Mechanism |
| ----------- | ------------------ |
| S3          | SSE-S3 or SSE-KMS  |
| Redshift    | Cluster encryption |
| OpenSearch  | Domain encryption  |

---

### **4️⃣ IAM Access Control**

* IAM roles define who can send data to Firehose
* Separate roles for delivery to S3/Redshift/OpenSearch
* Principle of least privilege

---

### **5️⃣ Network Security**

* Use **VPC endpoints** for private connectivity
* Restrict public internet exposure

---

### **Interview One-Liner**

**Firehose security relies on TLS in transit, KMS encryption at rest, IAM-based access control, and secure/encrypted destination configurations.**

25. How would you load streaming data into Redshift using Firehose?
----------------------------------------------------------------------------------------------------------------------------------
## Loading Streaming Data into Redshift via Amazon Kinesis Data Firehose

![Image](https://d2908q01vomqb2.cloudfront.net/b6692ea5df920cad691c20319a6fffd7a4a766b8/2018/05/10/AthenaFirehose1.png)

![Image](https://d2908q01vomqb2.cloudfront.net/5b384ce32d8cdef02bc3a139d4cac0a22bb029e8/2022/06/03/Flow-Logs-to-Kinesis-Firehose.png)

![Image](https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2023/10/26/A-serverless-streaming-data-pipeline-using-Amazon-Kinesis-and-AWS-Glue-1024x509.png)

![Image](https://d2908q01vomqb2.cloudfront.net/fc074d501302eb2b93e2554793fcaf50b3bf7291/2021/10/15/Fig3-ingformatConvNEW.png)

### **Steps**

1. **Create a Firehose Delivery Stream**
   Choose **Amazon Redshift** as the destination.

2. **Configure S3 Staging Bucket**
   Firehose first writes data to an intermediate **S3 bucket**.

3. **Set Redshift Connection**
   Provide cluster endpoint, database, table, user credentials, and COPY options.

4. **Optional Processing**
   Use Lambda for transformation or enable compression/format conversion.

5. **Data Flow**
   Producers → Firehose → S3 (staging) → Redshift (via COPY command)

---

### **How It Works Internally**

* Firehose buffers and batches records
* Stores them temporarily in S3
* Executes Redshift **COPY** command automatically
* Handles retries if loading fails

---

### **Key Point**

You don’t run COPY manually — Firehose automates the S3 staging and Redshift loading.

---

### **Interview One-Liner**

**Firehose loads streaming data into Redshift by staging it in S3 and automatically running COPY commands to insert the data into Redshift tables.**


---

## Quick Reference — Kinesis Data Firehose Cheat Sheet

| Question | Answer |
|---|---|
| What is Firehose | Managed streaming delivery pipeline (no consumer code needed) |
| Destinations | S3, Redshift, OpenSearch, HTTP, Splunk |
| Buffer trigger (delivery) | Whichever comes first: buffer size OR buffer interval |
| Default buffer interval | 60 seconds |
| Format conversion | JSON → Parquet/ORC using Glue Schema Registry |
| Transformation | Lambda function inline |
| Replay old data | Not supported — forward-only delivery |
| Scales automatically | Yes — serverless, no shard management |
| Failure handling | Automatic retries + S3 backup for failed records |
| Encryption | KMS at rest, TLS in transit |
| vs Kinesis Data Streams | Firehose = delivery pipeline; KDS = processing platform |
| Latency | Seconds to minutes (buffered) |
| When NOT to use | Need millisecond latency → use Kinesis Data Streams |
| Delivery stream | The Firehose pipeline resource (source → destination) |
| Cost reduction | Larger buffers, compression, Parquet/ORC conversion |
| Monitor failures | CloudWatch FailedDelivery metric + S3 error bucket |
