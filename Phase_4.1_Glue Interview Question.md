# Phase 4.1 — AWS Glue Interview Questions

---

## Section A — Core Concepts

---

## 1. Glue Fundamentals & Architecture

### 1. What is AWS Glue and where is it used?
----------------------------------------------------------------------------------------------------------------------
AWS Glue is a serverless data integration service provided by AWS that is used to discover, catalog, transform, and prepare data for analytics and
machine learning.

It is primarily used to build ETL (Extract, Transform, Load) pipelines without managing infrastructure. 
Glue uses Apache Spark under the hood and integrates tightly with the AWS data ecosystem.

Key Benefit:-

Glue is serverless, so you don’t manage clusters, and it scales automatically while charging based on resources used.

2. What are the main components of AWS Glue?
----------------------------------------------------------------------------------------------------------------------
AWS Glue consists of several core components that together support data discovery, cataloging, transformation, and orchestration.

Main Components of AWS Glue
| Component                                        | Purpose                                                                                                                          |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| **Glue Data Catalog**                            | Central metadata repository that stores table definitions, schemas, and partitions. Used by Athena, Redshift Spectrum, EMR, etc. |
| **Glue Crawlers**                                | Automatically scan data sources to infer schema and populate/update the Data Catalog.                                            |
| **Glue Jobs**                                    | Serverless ETL jobs (Spark or Python shell) used to transform data.                                                              |
| **Glue Triggers**                                | Start jobs based on schedules, events, or job dependencies.                                                                      |
| **Glue Workflows**                               | Orchestrate multiple jobs, crawlers, and triggers into a pipeline.                                                               |
| **Glue Studio**                                  | Visual interface to design and monitor ETL jobs.                                                                                 |
| **Glue Connections**                             | Define connectivity to external data sources like JDBC databases.                                                                |
| **Job Bookmarks**                                | Track processed data for incremental processing.                                                                                 |
| **Development Endpoints / Interactive Sessions** | Used for development and debugging of ETL scripts.                                                                               |
| **Glue DataBrew**                                | No-code tool for data profiling and preparation.                                                                                 |


3. What is the difference between Glue Studio and Glue Jobs?
----------------------------------------------------------------------------------------------------------------------
| Aspect              | **Glue Studio**                                           | **Glue Jobs**                                        |
| ------------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| **What it is**      | A visual interface                                        | The actual ETL execution engine                      |
| **Purpose**         | Used to design, build, and monitor ETL workflows visually | Runs the ETL code (Spark/Python) that processes data |
| **User Type**       | Data engineers who prefer no-code/low-code design         | Developers who write scripts directly                |
| **Script Handling** | Auto-generates ETL scripts in the background              | Requires writing or editing ETL scripts manually     |
| **Control Level**   | Easier but less flexible                                  | Full control over logic and Spark configuration      |
| **Use Case**        | Quick job creation, simple transformations                | Complex transformations and custom logic             |


Relationship:-

Glue Studio is just a GUI layer that creates and manages Glue Jobs.
The job is what actually runs in Spark and performs the transformation.

4. How does AWS Glue run Spark internally?
----------------------------------------------------------------------------------------------------------------------
AWS Glue runs Apache Spark in a serverless managed environment, where AWS provisions and manages the cluster automatically.

How Glue Executes Spark Internally

Serverless Spark Cluster Provisioning:-
When a Glue job starts, AWS automatically creates a temporary Spark cluster behind the scenes. You do not manage EC2 instances.

DPU-Based Resource Allocation:-
Glue uses DPUs (Data Processing Units).

1 DPU ≈ 4 vCPUs + 16 GB memory
These are assigned to the driver and executor nodes.

Driver and Executors:-

One Driver coordinates the job

Multiple Executors perform parallel processing tasks

Spark Execution Model:-

Data is read into Spark

Transformations are built as a DAG (Directed Acyclic Graph)

Spark executes stages and tasks across executors

DynamicFrame Layer:-
Glue adds an abstraction called DynamicFrame on top of Spark DataFrame for schema flexibility.

Auto Scaling & Cleanup:-
Resources scale based on job configuration and are terminated after the job completes.

Integration with AWS Services:-
Spark jobs read/write data from S3, JDBC sources, Redshift, etc., using Glue connectors.

5. What are difference between glue databrew, glue studio and glue jobs ?
----------------------------------------------------------------------------------------------------------------------
| Feature             | **Glue DataBrew**                              | **Glue Studio**               | **Glue Jobs**                         |
| ------------------- | ---------------------------------------------- | ----------------------------- | ------------------------------------- |
| **Purpose**         | Data cleaning & preparation                    | Visual ETL design tool        | Actual ETL execution engine           |
| **User Type**       | Analysts, business users                       | Data engineers (low-code)     | Data engineers (code-based)           |
| **Coding Required** | No code                                        | Minimal code (auto-generated) | Full scripting (PySpark/Scala/Python) |
| **Engine Used**     | DataBrew processing engine (not Spark-focused) | Creates Glue Spark jobs       | Runs Spark jobs                       |
| **Use Case**        | Data profiling, cleansing, formatting          | Build ETL pipelines visually  | Complex ETL transformations           |
| **Flexibility**     | Limited to built-in transformations            | Moderate                      | High flexibility and control          |
| **Output**          | Clean dataset or recipe                        | Glue job script               | Processed data                        |

How They Work Together ?

DataBrew → Used early for data profiling and cleaning.

Glue Studio → Used to visually build ETL flows.

Glue Jobs → Execute the actual Spark-based processing logic.


6. When would you choose Glue over EMR?
----------------------------------------------------------------------------------------------------------------------
You would choose **AWS Glue over EMR** when you need **serverless, managed ETL** with minimal operational overhead.


### **Choose Glue When**

1. **You want serverless ETL**

   * No cluster provisioning or management
   * AWS handles scaling and infrastructure

2. **Your workload is ETL-focused**

   * Data transformation, cleaning, and loading
   * Not heavy custom big data processing

3. **Tight integration with AWS ecosystem**

   * S3 data lakes
   * Athena, Redshift, Lake Formation

4. **You prefer pay-per-job pricing**

   * Cost-effective for intermittent workloads

5. **You need built-in metadata management**

   * Glue Data Catalog + Crawlers

6. **Simple to medium complexity jobs**

   * Standard Spark transformations
   * Batch pipelines

---

### **When NOT to Use Glue (Choose EMR Instead)**

* Long-running clusters
* Custom Hadoop/Spark ecosystem (HBase, Presto tuning)
* Very complex Spark tuning or specialized frameworks



7. In what scenarios is Glue not the right choice?
----------------------------------------------------------------------------------------------------------------------
Glue is not ideal for long-running clusters, heavy Spark customization, non-Spark frameworks, or low-latency real-time systems—those 
cases are better handled by EMR, Databricks, or specialized streaming services.

## **2. Crawlers, Data Catalog & Metadata**

1. What is a Glue Crawler?
----------------------------------------------------------------------------------------------------------------------
A Glue Crawler is a component of AWS Glue that automatically scans data sources to discover schema, structure, and partitions, and 
then stores this metadata in the Glue Data Catalog.

2. How do crawlers detect schema and partitions?
----------------------------------------------------------------------------------------------------------------------
Glue Crawlers detect schema and partitions by scanning the data source and analyzing both the file structure and the S3 folder layout.

1. How Schema Is Detected

The crawler reads a sample of files.

It identifies:

File format (CSV, JSON, Parquet, ORC, etc.)

Column names (from headers or structure)

Data types (string, int, double, timestamp)

It uses built-in classifiers or custom classifiers to interpret the data.

2. How Partitions Are Detected

Partitions are discovered from the folder structure in S3.

Example path:

s3://sales-data/year=2026/month=01/day=10/file.parquet


The crawler interprets:

year=2026

month=01

day=10

as partition columns and values, then registers them in the Data Catalog.

3. Result

The crawler updates:

Table schema (columns)

Partition columns

Partition values

3. What is the Glue Data Catalog?
----------------------------------------------------------------------------------------------------------------------
The AWS Glue Data Catalog is a centralized metadata repository that stores information about datasets, such as table definitions, schemas, 
partitions, and data locations.

Purpose:-

Acts as a Hive-compatible metastore

Allows analytics services to understand data structure

Removes need to manually define schemas

Services That Use It :- 

Amazon Athena

Redshift Spectrum

EMR

Glue Jobs

4. How does Glue integrate with Athena?
----------------------------------------------------------------------------------------------------------------------
AWS Glue integrates with Athena primarily through the Glue Data Catalog, which acts as the shared metadata layer.
Glue + Athena :-

Glue Crawlers create table definitions in the Glue Data Catalog.

Athena uses the Data Catalog as its metastore.

Athena reads the schema, partition info, and S3 locations from Glue to run SQL queries on S3 data.

Flow:-
S3 Data → Glue Crawler → Data Catalog → Athena Query

5. What is partition projection?
----------------------------------------------------------------------------------------------------------------------
Partition Projection is a feature in Athena (using Glue Catalog tables) that allows you to avoid storing partition metadata in the Data Catalog.

Instead of Glue knowing each partition, Athena calculates partition paths dynamically when you run a query.

Problem It Solves

Normally:

Every partition must be added to Glue Catalog

With millions of partitions, this becomes slow and heavy

MSCK REPAIR TABLE takes a long time

Without Partition Projection

If data exists in S3:

s3://sales/year=2026/month=01/day=10/

Glue must store every partition:

| year | month | day |
| ---- | ----- | --- |
| 2026 | 01    | 10  |
| 2026 | 01    | 11  |
| 2026 | 01    | 12  |

Athena checks this metadata before querying.

With Partition Projection

Glue does not store partitions.

Instead, you define rules like:

year → range 2020–2030

month → 1–12

day → 1–31

When you run:

SELECT * FROM sales WHERE year=2026 AND month=01;

Athena calculates the S3 path instead of looking in metadata:
s3://sales/year=2026/month=01/

When to Use ?

Huge partition counts

Predictable partition structure (date-based)

Data lake tables

6. What is glue partition Index?How Athena uses and for what?
----------------------------------------------------------------------------------------------------------------------
A Partition Index is an index structure built on one or more partition columns in a Glue table to make partition metadata lookup faster.
It works like a database index, but on partition metadata, not the data itself.

If a table has millions of partitions, Glue normally does a full scan of partition metadata when Athena sends filters.

Example partition columns:

year, month, day

Without index → Glue scans all partitions
With index → Glue uses index to jump directly to matching partitions

How Athena Uses the Index

When you run:

SELECT * FROM sales WHERE year=2026 AND month=01;


Athena:

Sends partition filter to Glue

Glue checks if an index exists on (year, month)

If index exists → fast lookup

If not → full metadata scan

Difference: Partition Index vs Projection
| Partition Index                         | Partition Projection            |
| --------------------------------------- | ------------------------------- |
| Optimizes metadata lookup               | Removes metadata dependency     |
| Used when partitions are stored in Glue | Used when partitions NOT stored |
| Works with existing partitioned tables  | Best for predictable partitions |


6. Why would a crawler fail to detect partitions?
----------------------------------------------------------------------------------------------------------------------

A Glue crawler may fail to detect partitions due to issues related to **S3 folder structure, configuration, or permissions**.

### **Common Reasons Crawlers Fail to Detect Partitions**

1. **Incorrect Folder Structure**

   * Crawler expects partition format like:

     ```
     year=2026/month=01/day=10/
     ```
   * If folders don’t follow `key=value` pattern, partitions won’t be detected.

2. **Files at Incorrect Level**

   * Data files must be inside partition folders.
   * If files are placed directly under the root path, crawler treats it as non-partitioned.

3. **Wrong Crawler Path**

   * Crawler may be pointed to a higher or incorrect S3 path.

4. **Schema Changes or Mixed File Formats**

   * Inconsistent file formats across folders can confuse classification.

5. **Crawler Configuration**

   * "Add new partitions only" vs "Update schema" settings may prevent updates.

6. **Permissions Issues**

   * Missing IAM permissions to read S3 folders or Glue metadata.

7. **Large Number of Partitions**

   * Crawler timeouts or performance limits can stop detection.

8. **Hidden/System Files**

   * Files like `_SUCCESS`, logs, or temporary files can interfere.

7. Why are new partitions not visible in Athena?
----------------------------------------------------------------------------------------------------------------------
New partitions may not appear in Athena because Athena depends on **Glue Data Catalog metadata**, and the metadata is not updated automatically 
in many cases.


1. **Metadata Not Updated**

   * New S3 folders created, but Glue Catalog not refreshed.
   * Need to run:

     ```sql
     MSCK REPAIR TABLE table_name;
     ```

     or re-run crawler.

2. **Partition Projection Enabled**

   * If projection is used, partitions won’t appear in metadata — they are calculated dynamically.

3. **Wrong S3 Folder Structure**

   * Folders not in `key=value` format.

4. **Crawler Configuration**

   * Crawler may be set to not add new partitions.

5. **Athena Query Cache**

   * Athena may show stale results; rerun query.

6. **Permissions Issues**

   * Athena role cannot access new S3 paths.

7. **Partition Location Mismatch**

   * Path in metadata does not match actual S3 path.




8. Why is MSCK REPAIR TABLE slow, and what is the alternative?
----------------------------------------------------------------------------------------------------------------------
Why MSCK REPAIR TABLE is Slow

MSCK REPAIR TABLE scans the entire S3 directory structure to discover partitions and then updates the Glue Data Catalog.

It becomes slow because:

1.Full S3 Scan

It recursively checks all folders under the table location.

2.Large Number of Partitions

Millions of partitions → heavy metadata processing.

3.S3 API Overhead

Each folder listing requires S3 calls.

4.Repeated Execution

Running daily on growing data lake increases runtime.


Alternative Option:- 


## ✅ **Alternative 1 — Add Partitions During ETL (Best Practice)**

Instead of repairing later, your Glue job registers the partition when writing data.

Example:
Your ETL writes data to:

```
s3://sales/year=2026/month=01/day=10/
```

After writing, run:

```sql
ALTER TABLE sales ADD PARTITION (year=2026, month=1, day=10)
LOCATION 's3://sales/year=2026/month=01/day=10/';
```

👉 Only the **new partition** is added.
No full scan.

---

## ✅ **Alternative 2 — Partition Projection (No Metadata Needed)**

Instead of storing partitions in Glue:

Tell Athena:

* year = 2020–2030
* month = 1–12

Athena calculates S3 paths itself.

👉 No crawler
👉 No MSCK
👉 No metadata growth

---

## ✅ **Alternative 3 — Glue Crawler (Small to Medium Tables)**

Crawler scans only defined paths and updates catalog.

Better than MSCK but still not ideal for millions of partitions.



## 🔥 Simple Comparison

| Method                    | S3 Scan Needed?      | Best For              |
| ------------------------- | -------------------- | --------------------- |
| MSCK REPAIR               | Yes (full scan) ❌    | Small tables          |
| ALTER TABLE ADD PARTITION | No ✅                 | Controlled ETL        |
| Partition Projection      | No metadata at all ✅ | Huge partition tables |
| Crawler                   | Partial scan         | Medium scale          |



9. When should you avoid using crawlers?
----------------------------------------------------------------------------------------------------------------------

Glue Crawlers are useful, but they should be avoided when they introduce **performance, cost, or control issues**.

### **When to Avoid Using Crawlers**

1. **Large Number of Partitions**

   * Crawlers become slow and expensive.
   * Use partition projection or manual partition registration instead.

2. **Strict Schema Control Needed**

   * Crawlers may change schema unexpectedly.
   * Better to define tables manually.

3. **Frequent Schema Changes**

   * Automatic inference can cause schema drift.

4. **ETL Already Knows Schema**

   * If schema is controlled in pipeline, crawler adds no value.

5. **Real-Time / Frequent Updates**

   * Crawlers run on schedule, not per file.
   * ETL-based metadata update is better.

6. **Mixed File Formats or Noisy Data**

   * Crawler may misclassify.

7. **Cost Optimization**

   * Crawlers scanning large S3 paths increases cost.


### **When Crawlers Are Good**

* Initial discovery
* Small/medium datasets
* Rapid prototyping


## **3. ETL Pipeline Design**

1. How do you design an ETL pipeline using Glue?
----------------------------------------------------------------------------------------------------------------------
Step-by-Step Design
| Step                              | Description                                                                         |
| --------------------------------- | ----------------------------------------------------------------------------------- |
| **1. Data Source Identification** | Define sources such as S3, RDS, JDBC databases, APIs, or streaming sources.         |
| **2. Metadata Discovery**         | Use Glue Crawler or manual schema creation to register tables in the Data Catalog.  |
| **3. ETL Job Development**        | Create Glue Jobs (PySpark/Spark) to clean, transform, deduplicate, and enrich data. |
| **4. Data Format Optimization**   | Convert raw data (CSV/JSON) to Parquet/ORC for analytics.                           |
| **5. Partitioning Strategy**      | Partition by date/domain to improve query performance.                              |
| **6. Incremental Processing**     | Use job bookmarks or CDC logic to process only new data.                            |
| **7. Orchestration**              | Use Glue Triggers/Workflows or Step Functions for job sequencing.                   |
| **8. Error Handling & Logging**   | Capture bad records and monitor CloudWatch logs.                                    |
| **9. Data Quality Checks**        | Validate schema, nulls, and duplicates before load.                                 |
| **10. Load to Target**            | Store in S3 curated layer or load to Redshift/Athena tables.                        |

Typical Architecture

Source → S3 (Raw/Bronze) → Glue ETL → S3 (Silver/Gold) → Athena/Redshift


2. What is the difference between DynamicFrame and DataFrame?
----------------------------------------------------------------------------------------------------------------------
DynamicFrames are Glue’s schema-flexible abstraction for handling semi-structured or inconsistent data, while DataFrames are Spark’s 
structured format used for high-performance transformations.

Key Differences

| Aspect                      | **DynamicFrame**                                           | **DataFrame**                               |
| --------------------------- | ---------------------------------------------------------- | ------------------------------------------- |
| **Provided By**             | AWS Glue                                                   | Apache Spark                                |
| **Schema Handling**         | Schema is flexible                                         | Schema must be fixed                        |
| **Handling of Bad Records** | Can handle inconsistent or missing fields                  | Fails or requires strict schema             |
| **Transformation Methods**  | Glue-specific transforms (`ApplyMapping`, `ResolveChoice`) | Spark SQL / standard Spark APIs             |
| **Use Case**                | ETL with messy, semi-structured data                       | Performance-optimized structured processing |
| **Conversion**              | Can convert to DataFrame                                   | Can convert to DynamicFrame                 |


3. What are Glue Connections?
----------------------------------------------------------------------------------------------------------------------
Glue Connections store the network and credential configuration that allows Glue jobs and crawlers to securely connect to external data sources 
like JDBC databases inside a VPC

| Detail                | Purpose                                       |
| --------------------- | --------------------------------------------- |
| **Connection Type**   | JDBC, MongoDB, Kafka, etc.                    |
| **Database Endpoint** | Hostname/IP and port                          |
| **Credentials**       | Username/password (often via Secrets Manager) |
| **Network Settings**  | VPC, Subnet, Security Groups                  |


4. What are Glue Triggers and Workflows?
----------------------------------------------------------------------------------------------------------------------
Glue **Triggers** and **Workflows** are used to **orchestrate ETL pipelines** in AWS Glue.

### **Glue Triggers**

Triggers determine **when a job or crawler should start**.

| Type            | Description                                                 |
| --------------- | ----------------------------------------------------------- |
| **On-Demand**   | Manually started                                            |
| **Scheduled**   | Runs at defined time/interval (cron)                        |
| **Conditional** | Runs when another job completes successfully or fails       |
| **Event-Based** | Triggered by events (e.g., S3 event via Lambda/EventBridge) |


### **Glue Workflows**

A **Workflow** is a collection of:

* Jobs
* Crawlers
* Triggers

It manages the **entire pipeline execution** and dependencies.

### **How They Work Together**

Workflow → Contains Triggers → Which start Jobs/Crawlers in sequence.

### **Use Case Example**

1. Crawler runs
2. ETL Job processes raw data
3. Aggregation Job runs
4. Final data load to Redshift

All controlled via workflow and triggers.


5. What is job bookmarking in Glue?
----------------------------------------------------------------------------------------------------------------------

**Job Bookmarking** in AWS Glue is a feature that allows a job to **process only new or changed data** since its last successful run.

---

### **How It Works**

Glue keeps track of:

* Previously processed files
* Row-level progress (for some sources)

It stores this state so the next job run skips already processed data.

---

### **Where It Is Useful**

| Source Type | Behavior                                               |
| ----------- | ------------------------------------------------------ |
| **S3**      | Tracks processed files                                 |
| **JDBC**    | Tracks processed rows using primary keys or timestamps |

---

### **Why It Matters**

* Enables **incremental ETL**
* Reduces processing time and cost
* Avoids duplicate data processing

---

### **Limitations**

* Works best with append-only data
* Not ideal for data updates without CDC logic

6. What is the difference between batch and streaming jobs?
----------------------------------------------------------------------------------------------------------------------

### **Key Differences**

| Aspect               | **Batch Jobs**                        | **Streaming Jobs**                       |
| -------------------- | ------------------------------------- | ---------------------------------------- |
| **Processing Style** | Processes data in chunks at intervals | Processes data continuously in real time |
| **Data Source**      | S3, databases, files                  | Kinesis, Kafka                           |
| **Latency**          | Minutes to hours                      | Seconds to near real-time                |
| **Execution**        | Starts and stops per run              | Long-running job                         |
| **Use Case**         | Daily ETL, data warehousing           | Event processing, real-time analytics    |
| **Cost Model**       | Pay per job run                       | Continuous resource usage                |



### **When to Use**

* **Batch** → Historical data processing, scheduled ETL
* **Streaming** → Real-time ingestion and transformation

7. How do you implement incremental load in Glue?
----------------------------------------------------------------------------------------------------------------------
Incremental load in Glue means processing **only new or changed data** instead of the full dataset.

### **Common Methods**

| Method                | How It Works                                      | Use Case                    |
| --------------------- | ------------------------------------------------- | --------------------------- |
| **Job Bookmarks**     | Glue tracks previously processed files/rows       | Append-only data in S3/JDBC |
| **Timestamp Column**  | Filter records where `updated_at > last_run_time` | Database sources            |
| **Primary Key + CDC** | Capture inserts/updates/deletes                   | Transactional systems       |
| **Partition-Based**   | Process only new date partitions                  | Data lake pipelines         |

---

### **Typical Approach**

1. Store last run timestamp/state
2. Read only new records
3. Transform and load
4. Update checkpoint/bookmark

8. How do you build Bronze, Silver, and Gold layers using Glue?
----------------------------------------------------------------------------------------------------------------------

This follows the **medallion architecture** in a data lake.


### **Bronze Layer (Raw Data)**

| Aspect              | Implementation                             |
| ------------------- | ------------------------------------------ |
| **Purpose**         | Store raw source data                      |
| **Glue Role**       | Ingest data via Glue job or direct landing |
| **Transformations** | Minimal or none                            |
| **Format**          | JSON, CSV, logs                            |
| **Path**            | `s3://datalake/bronze/source/`             |

---

### **Silver Layer (Cleaned Data)**

| Aspect           | Implementation                                          |
| ---------------- | ------------------------------------------------------- |
| **Purpose**      | Cleaned and standardized data                           |
| **Glue Role**    | ETL job for cleaning, deduplication, schema enforcement |
| **Format**       | Parquet                                                 |
| **Partitioning** | Date/domain-based                                       |
| **Path**         | `s3://datalake/silver/domain/`                          |

---

### **Gold Layer (Business Data)**

| Aspect        | Implementation                         |
| ------------- | -------------------------------------- |
| **Purpose**   | Aggregated, business-ready datasets    |
| **Glue Role** | ETL jobs for joins, aggregations, KPIs |
| **Format**    | Parquet/Iceberg/Delta                  |
| **Users**     | BI tools, analysts                     |
| **Path**      | `s3://datalake/gold/mart/`             |

---

### **Data Flow**

Source → Bronze → Glue ETL → Silver → Glue ETL → Gold

9.How do you migrate on-prem ETL to Glue?
----------------------------------------------------------------------------------------------------------------------
The goal is to move from infrastructure-managed ETL to a **serverless, cloud-native data pipeline**.


### **Step-by-Step Approach**

| Step                               | Action                                                                 |
| ---------------------------------- | ---------------------------------------------------------------------- |
| **1. Assess Existing ETL**         | Identify source systems, transformations, schedules, and dependencies. |
| **2. Move Data to S3**             | Use DataSync, DMS, or batch transfer to bring data into AWS.           |
| **3. Design Data Lake Structure**  | Define Bronze/Silver/Gold layers in S3.                                |
| **4. Recreate Transformations**    | Rewrite ETL logic using Glue Spark jobs (PySpark).                     |
| **5. Metadata Setup**              | Use Glue Crawlers or manual table creation.                            |
| **6. Implement Incremental Loads** | Use bookmarks or CDC.                                                  |
| **7. Orchestration**               | Replace schedulers with Glue Workflows or Step Functions.              |
| **8. Security Setup**              | Configure IAM, VPC connections, encryption.                            |
| **9. Testing & Validation**        | Compare source vs target outputs.                                      |
| **10. Optimize**                   | Convert to Parquet, partition, reduce small files.                     |

---

### **Key Challenges**

* Schema differences
* Performance tuning
* Dependency mapping
* Data validation


## **4. File Formats, Partitioning & Data Layout**

1. Why do we prefer Parquet over CSV in Glue?
----------------------------------------------------------------------------------------------------------------------
We prefer **Parquet over CSV** in Glue because Parquet is optimized for **analytics performance and storage efficiency**.


### **Key Reasons**

| Aspect                 | Parquet                                         | CSV                             |
| ---------------------- | ----------------------------------------------- | ------------------------------- |
| **Storage Format**     | Columnar                                        | Row-based                       |
| **Query Performance**  | Reads only required columns                     | Reads entire file               |
| **Compression**        | High compression                                | Low compression                 |
| **Cost**               | Less data scanned → cheaper Athena/Glue queries | More data scanned → higher cost |
| **Schema Support**     | Strong schema enforcement                       | No schema                       |
| **Predicate Pushdown** | Supported                                       | Not supported                   |
| **Best Use**           | Analytical workloads                            | Raw ingestion/simple exchange   |

---

### **Glue Perspective**

Glue jobs:

* Process faster with Parquet
* Reduce memory usage
* Improve Spark job performance


2. How do you convert JSON or CSV to Parquet in Glue?
----------------------------------------------------------------------------------------------------------------------
In Glue, converting JSON or CSV to Parquet is done using a **Glue ETL job (Spark)**.

### **Steps**

1. **Read Source Data**

   * Use Glue to read JSON/CSV from S3 or a catalog table.

2. **Transform (Optional)**

   * Clean, map schema, or deduplicate.

3. **Convert to Parquet**

   * Write output in Parquet format.

---

### **Typical Glue Script Logic**

* Read → DynamicFrame
* Convert to DataFrame (if needed)
* Write as Parquet

Glue handles compression (Snappy by default).


### **Best Practices**

* Partition while writing
* Target file size 128MB+
* Use column pruning

3. What is predicate pushdown?
----------------------------------------------------------------------------------------------------------------------
**Predicate pushdown** is an optimization where **filter conditions are applied as early as possible**, ideally at the data source or storage level,
to reduce the amount of data read.

### **How It Works**

Instead of reading all data and then filtering:

```sql
SELECT * FROM sales WHERE amount > 1000;
```

The query engine pushes the filter (`amount > 1000`) down to the storage layer (e.g., Parquet), so only relevant rows or row groups are read.

---

### **Where It Helps**

| Scenario           | Benefit                                       |
| ------------------ | --------------------------------------------- |
| Parquet/ORC files  | Uses column statistics (min/max) to skip data |
| Partitioned tables | Filters applied before scanning partitions    |
| Databases (JDBC)   | WHERE clause executed in source DB            |

---

### **Why It Matters**

* Reduces data scanned
* Improves query speed
* Lowers processing cost


4. Why is Glue reading the full dataset even though filters are applied?
----------------------------------------------------------------------------------------------------------------------

## 🎯 Main Reason

**Glue can skip data only if it knows *where* to skip.**
If it cannot use **partition pruning** or **predicate pushdown**, it reads everything.

---

## 🧠 Think Like This

You have data in S3:

```
s3://sales/year=2023/
s3://sales/year=2024/
s3://sales/year=2025/
```

You run:

```sql
WHERE year = 2025
```

Glue should read **only that folder**.
But if it still reads all folders, one of these is wrong 👇

---

## 🚩 Common Causes (Simple)

| Problem                                  | Why It Reads All Data              |
| ---------------------------------------- | ---------------------------------- |
| **Column not partitioned**               | Glue doesn’t know folder mapping   |
| **Using function** `year(date_col)=2025` | Breaks pruning                     |
| **Data in CSV/JSON**                     | No statistics → no pushdown        |
| **Partition column stored as string**    | Filter mismatch                    |
| **Filter applied after read**            | Spark reads first, filters later   |
| **Metadata not updated**                 | Glue doesn’t know partitions exist |

---

## ✅ How to Fix

* Partition by the column you filter on
* Use Parquet
* Filter directly: `year=2025`
* Avoid functions on partition columns
* Ensure partitions registered


5. Why is partition pruning not happening?
----------------------------------------------------------------------------------------------------------------------
Partition pruning means Glue/Spark reads **only required partitions**.
If it is not happening, Glue is forced to scan all partitions.

### **Main Reasons**

| Reason                                  | Explanation                            |
| --------------------------------------- | -------------------------------------- |
| **Filter not on partition column**      | Only partition columns can be pruned   |
| **Using function on partition column**  | `year(date_col)=2025` prevents pruning |
| **Partition column data type mismatch** | Stored as string, filtered as int/date |
| **Incorrect S3 folder structure**       | Must follow `key=value/` format        |
| **Partitions not registered**           | Glue doesn’t know partitions exist     |
| **DynamicFrame filter applied late**    | Filtering happens after read           |
| **Partition projection misconfigured**  | Wrong range/template settings          |

---

### **Correct Way**

```sql
WHERE year = 2025 AND month = 01
```

6. What happens if a partition column is stored as string instead of date?
----------------------------------------------------------------------------------------------------------------------
If a partition column is stored as a **string instead of a date**, it can cause **performance and query issues**.

### **What Happens**

| Issue                          | Explanation                                                  |
| ------------------------------ | ------------------------------------------------------------ |
| **Partition Pruning Problems** | Filters like `date >= '2026-01-01'` may not work efficiently |
| **Incorrect Sorting**          | String comparison is lexicographical, not chronological      |
| **Query Errors**               | Date functions may fail or require casting                   |
| **Predicate Pushdown Loss**    | Engines may not use date-based optimizations                 |
| **Data Type Conversions**      | Extra casting slows queries                                  |

---

### **Example Problem**

String comparison:

```
'2026-10-01' < '2026-2-01'  ❌ (wrong order)
```

Date comparison:

```
2026-02-01 < 2026-10-01 ✅
```

---

### **Best Practice**

Store partition columns as:

* `date`
* `int` (for year/month/day)



## **5. Performance Optimization**

1. How do you optimize Glue job performance?
----------------------------------------------------------------------------------------------------------------------
Optimizing **AWS Glue job performance** requires a combination of Spark tuning, data layout optimization, and Glue-specific configuration. 
In interviews and production environments, this is typically discussed across **compute, storage, code design, and job configuration** layers.


## 1. **Right-Size the Compute (DPUs & Workers)**

Glue runs on Apache Spark, so cluster sizing directly impacts performance.

* **Choose correct worker type**

  * **G.1X** → Standard workloads
  * **G.2X / G.4X** → Memory-intensive jobs (large joins, skewed data)
* **Increase number of workers** for parallelism when:

  * Input data size is large
  * High shuffle operations exist
* Avoid over-provisioning; monitor **Spark UI** and **CloudWatch metrics**.

---

## 2. **Partitioning Strategy (Biggest Impact)**

Poor partitioning is the #1 reason for slow Glue jobs.

* Store S3 data partitioned by frequently filtered columns (date, region, source).
* Use **partition pruning**:

  ```python
  push_down_predicate = "year='2025' and month='01'"
  ```
* Avoid **small files problem** → compact files to 128–512 MB.

**Why this matters:** Reduces data scanned → lowers I/O and execution time.

---

## 3. **Use Predicate Pushdown**

Ensure filters are applied **before data is loaded**.

```python
datasource = glueContext.create_dynamic_frame.from_catalog(
    database="sales_db",
    table_name="transactions",
    push_down_predicate="year='2025'"
)
```

Without pushdown, Glue reads the full dataset.

---

## 4. **Convert DynamicFrame → DataFrame When Needed**

DynamicFrames add schema flexibility but reduce performance.

```python
df = dynamic_frame.toDF()
```

Use **DataFrame API** for:

* Aggregations
* Joins
* Window functions

---

## 5. **Optimize Joins**

* **Broadcast small tables**

  ```python
  from pyspark.sql.functions import broadcast
  df_large.join(broadcast(df_small), "id")
  ```
* Repartition before large joins:

  ```python
  df = df.repartition("customer_id")
  ```
* Handle **data skew** using salting techniques.

---

## 6. **File Format Optimization**

Use columnar formats:

| Format      | Benefit                        |
| ----------- | ------------------------------ |
| **Parquet** | Column pruning + compression   |
| **ORC**     | Faster scans in some analytics |

Avoid CSV/JSON for large processing.

---

## 7. **Spark Configuration Tuning**

Glue allows Spark tuning via job parameters.

| Parameter                                     | Purpose                     |
| --------------------------------------------- | --------------------------- |
| `--conf spark.sql.shuffle.partitions=200`     | Control shuffle parallelism |
| `--conf spark.executor.memoryOverhead`        | Avoid OOM                   |
| `--conf spark.sql.autoBroadcastJoinThreshold` | Broadcast tuning            |

---

## 8. **Job Bookmarking**

Prevents reprocessing old data.

```python
job.init(args['JOB_NAME'], args)
```

Best for incremental pipelines.

---

## 9. **Reduce Transformations**

* Combine transformations
* Cache reused DataFrames:

  ```python
  df.cache()
  ```
* Drop unused columns early.

---

## 10. **S3 I/O Optimization**

* Use **S3 optimized committer**
* Avoid writing many small files
* Use **snappy compression**

---

## 11. **Use Glue Version 4.0+**

Benefits:

* Spark 3.x performance improvements
* Adaptive Query Execution (AQE)
* Better memory handling

---

## 12. **Monitor and Debug**

* Spark UI (Glue job run details)
* CloudWatch logs
* Look for:

  * Long GC pauses
  * Skewed tasks
  * High shuffle read


2. How do you tune DPUs and worker types?
----------------------------------------------------------------------------------------------------------------------
DPUs are tuned by identifying whether the job is CPU/shuffle bound or memory bound. If memory pressure or OOM occurs, 
I scale vertically by choosing larger worker types. If CPU utilization is high and tasks are queued, I scale horizontally by increasing workers. 
I validate decisions using Spark UI metrics like executor memory, GC time, shuffle spill, and CPU utilization, while adjusting shuffle partitions 
accordingly.

3. What do you mean by scale vertically and scale horizontally?
----------------------------------------------------------------------------------------------------------------------

Horizontal scaling means adding more Glue workers to increase parallelism, while vertical scaling means upgrading to larger worker types to get 
more memory and CPU per executor.

| Aspect       | Horizontal Scaling      | Vertical Scaling          |
| ------------ | ----------------------- | ------------------------- |
| What changes | Number of workers       | Size of workers           |
| Increases    | Parallelism             | Memory & CPU per executor |
| Fixes        | CPU/shuffle bottlenecks | Memory bottlenecks        |
| Risk         | Network overhead        | Cost inefficiency         |
| Analogy      | More workers            | Stronger workers          |


4. How do you reduce shuffling in Glue Spark jobs?
----------------------------------------------------------------------------------------------------------------------
Shuffle can be reduced by partitioning data on join keys, using broadcast joins for small tables, filtering and projecting early, 
tuning shuffle partitions, handling skew, and avoiding unnecessary repartitions. The main goal is to keep related data on the same executor 
to minimize network transfer.

| Technique             | Shuffle Reduction Reason   |
| --------------------- | -------------------------- |
| Partition on join key | Keeps data local           |
| Broadcast join        | Avoids large data exchange |
| Filter early          | Less data moved            |
| Proper partitions     | Balanced data              |
| Handle skew           | Prevents large partitions  |
| Avoid repartition     | Prevents full reshuffle    |


5. When do you use partition pruning?
----------------------------------------------------------------------------------------------------------------------
Partition pruning is used when data is partitioned and queries filter on partition columns. It allows Glue/Spark to read only relevant partitions, 
reducing I/O, cost, and runtime. It’s especially important for large historical datasets and incremental pipelines where we process specific time 
ranges or regions.

6. How do you handle skewed data?
----------------------------------------------------------------------------------------------------------------------
Understood. I will correct the approach and give **clear, interview-level answers** — concise, practical, and structured.

Here is a **strong answer** to:

---

## **How do you handle skewed data in AWS Glue / Spark?**

**Data skew** happens when some keys have disproportionately large records, causing one partition to be huge. This leads to:

* One task running much longer
* Executors sitting idle
* Shuffle spill and memory pressure

---

### **Step 1 — Identify Skew**

I confirm skew using Spark UI:

* One task takes much longer than others
* Uneven shuffle read size
* Stage stuck at 80–90%

---

### **Step 2 — Choose Solution Based on Scenario**

| Scenario                                 | Solution                   | Why                                 |
| ---------------------------------------- | -------------------------- | ----------------------------------- |
| Small table joined with big skewed table | **Broadcast Join**         | Avoids shuffle on big table         |
| Few keys extremely heavy                 | **Salting**                | Splits heavy key across partitions  |
| General uneven distribution              | **Repartition by key**     | Better data balance                 |
| Glue 4.0+                                | **AQE Skew Join Handling** | Spark auto-splits skewed partitions |
| Known heavy key                          | **Process separately**     | Prevents single huge partition      |

---

### **Key Techniques**

**1. Broadcast Join**

```python
df_large.join(broadcast(df_small), "id")
```

---

**2. Salting (Most Asked in Interviews)**

```python
from pyspark.sql.functions import rand, floor, concat

df = df.withColumn("salt", floor(rand()*10))
df = df.withColumn("new_key", concat(df.key, df.salt))
```

This spreads heavy key across 10 partitions.

---

**3. Repartition by Join Key**

```python
df.repartition("customer_id")
```

---

**4. Enable AQE (Glue 4.0+)**

```python
spark.conf.set("spark.sql.adaptive.enabled", "true")
spark.conf.set("spark.sql.adaptive.skewJoin.enabled", "true")
```

---

### **Important Interview Point**

Adding workers **does NOT fix skew** because the large partition still exists.

7. What is Salting ?
----------------------------------------------------------------------------------------------------------------------
Salting is a skew-handling technique where we add a random suffix to heavy keys to distribute records across multiple partitions, 
preventing one executor from becoming a bottleneck during joins or aggregations.

Add Salt to Large Table:-

from pyspark.sql.functions import rand, floor, concat, lit

salt_buckets = 10

df_large = df_large.withColumn("salt", floor(rand()*salt_buckets))
df_large = df_large.withColumn("join_key_salted",
                               concat(df_large.customer_id, lit("_"), df_large.salt))


## Problem Without Salting (Skew)

You have two tables:

### **Orders Table (Large)**

| customer_id | order_id |
| ----------- | -------- |
| 1           | O1       |
| 2           | O2       |
| **999**     | O3       |
| **999**     | O4       |
| **999**     | O5       |
| **999**     | O6       |
| **999**     | O7       |

### **Customer Table (Small)**

| customer_id | name |
| ----------- | ---- |
| 1           | A    |
| 2           | B    |
| 999         | C    |

---

### When Spark joins on `customer_id`

Spark partitions by `customer_id`.

| Partition | Data                         |
| --------- | ---------------------------- |
| P1        | customer 1                   |
| P2        | customer 2                   |
| **P3**    | **customer 999 (5 records)** |

One partition (P3) is much larger → one executor slow → **data skew**.

---

## Solution: Salting

We artificially split key **999** into multiple keys.

Assume **2 salt buckets** (0 and 1).

---

### Step 1 — Add Salt to Large Table

Randomly assign salt:

| customer_id | order_id | salt | new_key |
| ----------- | -------- | ---- | ------- |
| 1           | O1       | 0    | 1_0     |
| 2           | O2       | 1    | 2_1     |
| 999         | O3       | 0    | 999_0   |
| 999         | O4       | 1    | 999_1   |
| 999         | O5       | 0    | 999_0   |
| 999         | O6       | 1    | 999_1   |
| 999         | O7       | 0    | 999_0   |

Now heavy key split into **999_0** and **999_1**

---

### Step 2 — Expand Small Table

We duplicate customer 999 for both salts.

| customer_id | name | salt | new_key |
| ----------- | ---- | ---- | ------- |
| 1           | A    | 0    | 1_0     |
| 1           | A    | 1    | 1_1     |
| 2           | B    | 0    | 2_0     |
| 2           | B    | 1    | 2_1     |
| 999         | C    | 0    | 999_0   |
| 999         | C    | 1    | 999_1   |

---

### Step 3 — Join on `new_key`

Now data is distributed:

| Partition | Data           |
| --------- | -------------- |
| P1        | 999_0 (3 rows) |
| P2        | 999_1 (2 rows) |

Instead of **5 rows in one partition**, we now have **3 and 2** → balanced.

---

## What Changed?

| Before Salting          | After Salting             |
| ----------------------- | ------------------------- |
| 5 rows in 1 partition   | Split across 2 partitions |
| One executor overloaded | Work shared               |
| Stage slow              | Stage faster              |

## One-Line Understanding

**Salting = Break one heavy key into multiple fake keys so Spark distributes its records across multiple partitions.**

8. Why is your Glue job running very slow? How do you investigate?
----------------------------------------------------------------------------------------------------------------------
A Glue job is slow mainly due to **one of four reasons**:
**Data read issue, shuffle issue, memory issue, or skew.**

---

### **Step 1 — Open Spark UI (Most Important)**

Find **which stage takes the most time**.

---

### **Step 2 — Identify the Problem Type**

| What you see in Spark UI                         | Problem                | What to Do                                         |
| ------------------------------------------------ | ---------------------- | -------------------------------------------------- |
| First stage slow, low CPU                        | Too much data read     | Use partition pruning, predicate pushdown, Parquet |
| Stage after join/groupBy slow, high shuffle read | Too much shuffle       | Broadcast small table, repartition on join key     |
| Some tasks much longer than others               | Data skew              | Use salting or AQE                                 |
| Spill to disk, OOM, high GC                      | Memory issue           | Use bigger worker type (G.2X+)                     |
| CPU always high, many pending tasks              | Not enough parallelism | Increase workers                                   |

---

### **Step 3 — Common Root Causes**

* Reading full table instead of partitions
* Joining large tables without broadcast
* Too many small files
* Skewed keys
* Wrong worker type


9. Why does a job spend most of its time in the shuffle stage?
----------------------------------------------------------------------------------------------------------------------


| Reason                   | What Happens                                       | Why It Becomes Slow                           |
| ------------------------ | -------------------------------------------------- | --------------------------------------------- |
| **Large join / groupBy** | Spark must reorganize data by key across executors | Massive data movement over network + disk I/O |
| **Data skew**            | One partition gets much more data than others      | One task runs very long, others wait          |
| **Insufficient memory**  | Shuffle data cannot fit in executor memory         | Data spills to disk, disk operations are slow |



10. How do too many partitions affect performance?
----------------------------------------------------------------------------------------------------------------------
Too many partitions create excessive task scheduling and shuffle overhead, where Spark spends more time managing tasks than doing actual 
data processing.

If you split 100 GB into 10,000 partitions, each task handles very little data, but Spark must still start and manage 10,000 tasks — the overhead 
becomes larger than actual processing time.

| Effect                              | What Happens                                | Impact on Job                                                  |
| ----------------------------------- | ------------------------------------------- | -------------------------------------------------------------- |
| **Task overhead increases**         | Each partition creates a task               | Scheduler spends more time managing tasks than processing data |
| **Small task execution time**       | Each task processes very little data        | CPU time wasted in setup instead of computation                |
| **Excess shuffle metadata**         | More partition files created during shuffle | Increased disk and network overhead                            |
| **Memory pressure on driver**       | Driver tracks all tasks and partitions      | Can slow job coordination                                      |
| **Diminishing parallelism benefit** | More tasks than cores                       | No speed gain, only overhead                                   |


## **6. Small Files Problem**

1. Why are small files a problem in Glue?
----------------------------------------------------------------------------------------------------------------------
Small files create too many Spark tasks, increase scheduling and metadata overhead, and reduce I/O efficiency, making Glue jobs significantly 
slower

2. How do you handle millions of small files in S3 using Glue?
----------------------------------------------------------------------------------------------------------------------
I handle millions of small files by running a compaction Glue job that reads them, repartitions the data, and rewrites it into fewer 
large Parquet files with proper partitioning.

Typical Glue Compaction Code

df = spark.read.parquet("s3://bucket/raw/")
df = df.repartition(200)   # Control output file count
df.write.mode("overwrite").parquet("s3://bucket/optimized/")

3. How do you implement compaction in Glue?
----------------------------------------------------------------------------------------------------------------------
I implement compaction by running a Glue job that reads small S3 files, repartitions the DataFrame to a controlled number of partitions, 
and rewrites the data as fewer large Parquet files, often preserving table partitions.

Glue PySpark Compaction Code:-

from pyspark.sql import SparkSession

spark = SparkSession.builder.getOrCreate()

# Step 1: Read small files
df = spark.read.parquet("s3://data/raw/")

# Step 2: Repartition to control output file count
df_compacted = df.repartition(200)   # Creates ~200 output files

# Step 3: Write compacted data
df_compacted.write \
    .mode("overwrite") \
    .option("compression", "snappy") \
    .parquet("s3://data/optimized/")

If Table is Partitioned

Compact within each partition:

df = spark.read.parquet("s3://data/raw/")

df.repartition("year", "month") \
  .write \
  .mode("overwrite") \
  .partitionBy("year", "month") \
  .parquet("s3://data/optimized/")
  
  
## **7. Memory & Resource Failures**

1. How does memory management work in Glue Spark jobs?
----------------------------------------------------------------------------------------------------------------------
Glue uses Spark’s executor memory model where memory is split between execution and storage. During joins and shuffles, execution memory 
is heavily used, and if insufficient, Spark spills to disk, causing slowdowns. Proper partitioning and worker sizing help manage memory effectively.

2. What causes OutOfMemoryError in Glue jobs?
----------------------------------------------------------------------------------------------------------------------
OOM occurs when an **executor does not have enough memory** to handle the data it is processing.

| Cause                        | What Happens Internally                     | Typical Scenario               |
| ---------------------------- | ------------------------------------------- | ------------------------------ |
| **Partitions too large**     | One task loads too much data into memory    | Low partition count, big files |
| **Large shuffle operations** | Join/groupBy needs big execution memory     | Joining large tables           |
| **Data skew**                | One partition much larger than others       | One key dominates              |
| **Caching large DataFrames** | Storage memory consumed                     | Using `cache()` on big dataset |
| **Broadcasting large table** | Broadcast variable exceeds memory           | Broadcast threshold misused    |
| **Too few worker resources** | Executor memory insufficient                | Using G.1X for heavy job       |
| **Wide transformations**     | Sorting/window ops need full data in memory | `orderBy`, window functions    |

---

### **Simple Understanding**

OOM happens when **one executor tries to hold more data than its memory limit**, usually during shuffle or skew.

---

### **Important Interview Point**

Adding more workers does **not** fix OOM if partition size stays large — you need **smaller partitions or bigger workers**.

3. What types of issues indicate executor memory problems in Glue/Spark?
----------------------------------------------------------------------------------------------------------------------
| Symptom / Issue                              | What It Means                                                    |
| -------------------------------------------- | ---------------------------------------------------------------- |
| **OutOfMemoryError (Java heap space)**       | Executor cannot hold data required for a task                    |
| **Frequent spill to disk**                   | Shuffle data exceeds available memory                            |
| **High GC (Garbage Collection) time**        | JVM struggling to free memory                                    |
| **Task failures with executor lost**         | Executor crashes due to memory exhaustion                        |
| **Stage running very slowly during shuffle** | Memory shortage causing disk I/O instead of in-memory processing |
| **Only one or few tasks very slow**          | Large partition or data skew causing memory overload             |
| **Container killed by YARN/Glue**            | Memory limit exceeded at container level                         |
| **Broadcast join failure**                   | Broadcasted table too large for executor memory                  |
| **Driver memory fine but executors fail**    | Issue is executor-side, usually partition size                   |


4. What does “Container killed by YARN” mean?
----------------------------------------------------------------------------------------------------------------------
YARN is the cluster resource manager.
When a Spark executor uses more memory than assigned, YARN forcefully stops it to protect the node.

Important Interview Point:-

This is not a code bug, but a resource issue — usually fixed by:

Increasing worker type

Increasing partitions

Handling skew

Reducing shuffle volume

5. Why is a Glue job stuck in “Starting” state?
----------------------------------------------------------------------------------------------------------------------
Starting means Glue is preparing the Spark environment but execution has not begun yet.
----------------------------------------------------------------------------------------------------------------------
| Reason                          | What Is Happening                         |
| ------------------------------- | ----------------------------------------- |
| **Cluster provisioning delay**  | Glue is allocating workers and resources  |
| **Insufficient DPUs available** | Account or region has resource limits     |
| **Too many concurrent jobs**    | Waiting in queue for resources            |
| **VPC configuration issues**    | ENI (network interface) creation delay    |
| **Subnet has no free IPs**      | Workers cannot attach to network          |
| **IAM role permission issue**   | Job cannot initialize required services   |
| **Dependency download delay**   | Extra Python libraries/JARs being fetched |
| **Cold start in region**        | First job after inactivity takes longer   |



---

## **8. Schema Evolution & Data Issues**

1. How does Glue handle schema inference?
----------------------------------------------------------------------------------------------------------------------

Schema inference in Glue happens primarily through **Crawlers**, which examine your data and build table definitions in the **Glue Data Catalog**.

### **End-to-End Flow**

| Step | Component                | What Happens                                      |
| ---- | ------------------------ | ------------------------------------------------- |
| 1    | **Crawler starts**       | Connects to S3 or other data source               |
| 2    | **File sampling**        | Reads a sample of files (not entire dataset)      |
| 3    | **Classifier selection** | Identifies file format (CSV, JSON, Parquet, etc.) |
| 4    | **Schema detection**     | Extracts column names and data types              |
| 5    | **Catalog update**       | Stores table schema in Glue Data Catalog          |
| 6    | **Glue job reads**       | Job uses catalog schema, not re-inference         |

---

### **How Glue Decides Data Types**

| Data Observed in Column | Resulting Type           |
| ----------------------- | ------------------------ |
| Only integers           | `int` / `bigint`         |
| Decimal numbers         | `double`                 |
| Date-like values        | `date` / `timestamp`     |
| Mixed types or nulls    | `string` (safe fallback) |

---

### **Behavior by File Format**

| Format            | How Schema Is Inferred   | Accuracy        |
| ----------------- | ------------------------ | --------------- |
| **Parquet / ORC** | Reads embedded metadata  | Very accurate   |
| **JSON / CSV**    | Based on sampled records | Can misclassify |
| **Avro**          | Uses built-in schema     | Accurate        |

---

### **Important Characteristics**

| Feature            | Explanation                   |
| ------------------ | ----------------------------- |
| Sampling-based     | Large files not fully scanned |
| Classifier-driven  | Format recognition logic      |
| Catalog-dependent  | Jobs rely on stored schema    |
| Fallback to string | Prevents inference failure    |

---

### **Common Issues**

| Issue                              | Cause                        |
| ---------------------------------- | ---------------------------- |
| Wrong type (string instead of int) | Mixed values in sample       |
| Missing columns                    | Not present in sampled files |
| Schema drift                       | New columns added later      |

---

### **Practical Understanding**

Glue does **not infer schema during every job run**.
Schema is inferred **once by crawler**, then reused.


2. How do you handle schema evolution in Glue?
----------------------------------------------------------------------------------------------------------------------
Schema evolution means **table structure changes over time**:

| Change            | Example                         |
| ----------------- | ------------------------------- |
| New column added  | `email` column added next month |
| Column removed    | `middle_name` no longer present |
| Data type changes | `age` was string → now integer  |

---

## **How We Handle It in Glue (Simple Way)**

| Situation                            | What We Do                            | Why                                  |
| ------------------------------------ | ------------------------------------- | ------------------------------------ |
| **New column appears**               | Allow crawler to update schema        | Glue adds new column to Data Catalog |
| **Some files don’t have new column** | Glue fills missing values as NULL     | Job doesn’t fail                     |
| **Column type changes**              | Cast column in job                    | Keeps schema consistent              |
| **Column removed**                   | Keep column in schema but allow NULLs | Prevents breaking old logic          |

---

## **Best Practices**

| Practice                             | Purpose                 |
| ------------------------------------ | ----------------------- |
| Use **Parquet**                      | Supports schema changes |
| Use **Glue Crawler updates**         | Keeps catalog in sync   |
| Add missing columns in job if needed | Backward compatibility  |
| Avoid strict schema assumptions      | Data keeps evolving     |

---

## **Example**

Old data:

| id | name |
| -- | ---- |

New data:

| id | name | email |

Glue job reads both → old rows get `email = NULL`.

3. How do you debug data type mismatch errors?
----------------------------------------------------------------------------------------------------------------------
| Step                                | What You Check                                 | Why                                  |
| ----------------------------------- | ---------------------------------------------- | ------------------------------------ |
| **1. Check error message**          | Identify column name and expected type         | Spark logs show exact mismatch       |
| **2. Print schema**                 | `df.printSchema()`                             | Confirms how Spark interpreted types |
| **3. Inspect source data**          | Look at sample records in S3                   | Data may contain mixed values        |
| **4. Check Data Catalog schema**    | Compare with job schema                        | Crawler may have inferred wrong type |
| **5. Look for nulls or bad values** | e.g., text in numeric column                   | Causes cast failure                  |
| **6. Cast explicitly**              | `df.withColumn("col", col("col").cast("int"))` | Forces correct type                  |
| **7. Handle invalid records**       | Use `when()` or filter                         | Prevents job failure                 |

Simple Understanding

Mismatch errors happen when Spark expects one type but data contains another.


4. How do you handle nested JSON in Glue?
----------------------------------------------------------------------------------------------------------------------
Nested JSON contains structs and arrays inside columns. Glue (Spark) handles it using schema inference + flattening.

Input JSON file:

```json
{
  "id": 1,
  "name": "Amar",
  "address": {
    "city": "Delhi",
    "pincode": "110001"
  },
  "orders": [
    {"product": "Book", "amount": 200},
    {"product": "Pen", "amount": 20}
  ]
}
```

Here:

* `address` = **struct (object inside object)**
* `orders` = **array (list of objects)**

---

## **Step 1 — Read JSON**

Glue/Spark understands structure automatically.

```python
df = spark.read.json("s3://path/")
df.printSchema()
```

Schema looks like:

```
id
name
address.city
address.pincode
orders (array)
```

---

## **Step 2 — Flatten Struct (address)**

```python
df1 = df.select("id", "name", "address.city", "address.pincode")
```

Now:

| id | name | city | pincode |

---

## **Step 3 — Handle Array (orders)**

Each person has multiple orders → we split rows.

```python
from pyspark.sql.functions import explode

df2 = df.withColumn("order", explode("orders"))
```

Now each order becomes separate row.

---

## **Step 4 — Extract Order Fields**

```python
df3 = df2.select("id", "name",
                 "address.city",
                 "order.product",
                 "order.amount")
```

Final table:

| id | name | city  | product | amount |
| -- | ---- | ----- | ------- | ------ |
| 1  | Amar | Delhi | Book    | 200    |
| 1  | Amar | Delhi | Pen     | 20     |

---

## **Simple Meaning**

| JSON Structure       | Spark Action                     |
| -------------------- | -------------------------------- |
| Object inside object | Use dot (`address.city`)         |
| List of objects      | Use `explode()`                  |
| Goal                 | Convert nested JSON → flat table |


5. How do duplicate records appear after rerun?
----------------------------------------------------------------------------------------------------------------------
Duplicates typically occur when a pipeline is **not idempotent** — meaning the same data gets processed again.

| Cause                      | What Happens                           | Result                     |
| -------------------------- | -------------------------------------- | -------------------------- |
| **No job bookmarking**     | Glue reprocesses old files             | Same records written again |
| **Overwrite not used**     | Using append mode repeatedly           | Data accumulates           |
| **No dedup logic**         | Same primary key loaded twice          | Duplicate rows             |
| **Upstream resend data**   | Source sends same file again           | Duplicate ingestion        |
| **Partition reprocessing** | Entire partition rewritten with append | Duplicate partition data   |
| **Failure mid-job**        | Partial data written before crash      | Rerun adds same data again |

---

### **Simple Example**

Day 1 load → 10,000 records
Rerun job without bookmark → same 10,000 records added → now 20,000

---

### **How to Prevent**

| Method                             | Purpose                 |
| ---------------------------------- | ----------------------- |
| Enable **Job Bookmarking**         | Process only new data   |
| Use **Overwrite mode** when needed | Avoid append duplicates |
| Apply **dropDuplicates()** on key  | Remove duplicates       |
| Use **merge/upsert logic**         | Handle reruns safely    |



## **9. Data Quality & Reliability**

1. How do you implement deduplication in Glue?
----------------------------------------------------------------------------------------------------------------------
Deduplication ensures only one record per unique key is kept.

| Scenario               | Method                         | Why                        |
| ---------------------- | ------------------------------ | -------------------------- |
| Exact duplicate rows   | `dropDuplicates()`             | Removes identical records  |
| Duplicate based on key | `dropDuplicates(["id"])`       | Keeps one per key          |
| Keep latest record     | Window function with timestamp | Business logic-based dedup |
| Incremental loads      | Use primary key + merge logic  | Avoid duplicates on rerun  |


2. How do you handle missing records in output?
----------------------------------------------------------------------------------------------------------------------
## **How do you handle missing records in output in Glue/Spark?**

Missing records usually mean **data was filtered out, not read, or lost during transformation**. The solution is to **trace data through each stage**.

| Step                   | What to Check                             | Why Records Go Missing                        |
| ---------------------- | ----------------------------------------- | --------------------------------------------- |
| **1. Source read**     | Compare source count vs read count        | Partition pruning or filters may exclude data |
| **2. Filters applied** | Review `filter()` conditions              | Over-restrictive logic removes rows           |
| **3. Joins**           | Check join type                           | Inner join drops unmatched records            |
| **4. Null handling**   | Columns used in filters may contain NULLs | NULL comparisons remove rows                  |
| **5. Aggregations**    | Grouping reduces rows                     | Expected behavior but may surprise            |
| **6. Deduplication**   | `dropDuplicates()` logic                  | Records intentionally removed                 |
| **7. Write mode**      | Overwrite vs append                       | Partition overwrite may replace old data      |

---

### **Common Fixes**

| Problem                | Solution                 |
| ---------------------- | ------------------------ |
| Inner join losing rows | Use left join if needed  |
| Filter removing NULLs  | Use `isNull()` handling  |
| Wrong partition filter | Correct predicate        |
| Data not read          | Check schema & crawler   |
| Aggregation confusion  | Validate expected counts |

---

### **Best Practice**

Track record counts at each step:

```python
print("Source:", src_df.count())
print("After filter:", df1.count())
print("After join:", df2.count())
```

3. How do you recover from partial data written due to job failure?
----------------------------------------------------------------------------------------------------------------------
Partial writes occur when a job fails **after writing some output**. The goal is to make the pipeline **idempotent and recoverable**.

| Step                                    | Action                            | Why                            |
| --------------------------------------- | --------------------------------- | ------------------------------ |
| **1. Identify affected partition**      | Check job logs & output path      | Find where partial data exists |
| **2. Clean corrupted output**           | Delete incomplete files/partition | Prevent duplicates or bad data |
| **3. Rerun job for that partition**     | Reprocess only failed slice       | Efficient recovery             |
| **4. Use overwrite mode**               | `mode("overwrite")` for partition | Ensures clean data rewrite     |
| **5. Use job bookmarking**              | Process only new/unprocessed data | Avoid duplicate ingestion      |
| **6. Use atomic writes (temp → final)** | Write to temp path, then move     | Prevent partial visible data   |
| **7. Add validation checks**            | Count or checksum validation      | Detect incomplete loads early  |

---

### **Best Practice Design**

| Technique              | Benefit                |
| ---------------------- | ---------------------- |
| Partition-based loads  | Easier to reprocess    |
| Idempotent pipelines   | Safe to rerun          |
| Use merge/upsert logic | Avoid duplicates       |
| Monitoring & alerts    | Detect failure quickly |

---

### **Simple Understanding**

If job fails halfway:

1. Remove incomplete data
2. Rerun job for that data slice
3. Ensure overwrite or dedup logic prevents duplicates


4. Why might aggregations be inconsistent?
----------------------------------------------------------------------------------------------------------------------
Inconsistent aggregations usually result from duplicate or missing records, incorrect joins or filters, null handling, or schema mismatches that 
cause some data to be excluded or counted multiple times.

5. How do you process bad records without failing the job?
----------------------------------------------------------------------------------------------------------------------
The objective is to separate bad data from good data so the pipeline continues.
| Step                            | Action                               | Purpose                    |
| ------------------------------- | ------------------------------------ | -------------------------- |
| **1. Use permissive read mode** | Prevent job failure during parsing   | Spark keeps invalid rows   |
| **2. Capture bad records path** | Store corrupted rows separately      | Enables investigation      |
| **3. Apply validation rules**   | Check for nulls, type issues, ranges | Identify bad records       |
| **4. Split good vs bad data**   | Filter into two DataFrames           | Clean output vs quarantine |
| **5. Log bad record count**     | Monitoring & alerts                  | Data quality tracking      |

Best Practice

Never stop pipeline for few bad rows.
Process clean data, quarantine bad data.

## **10. Cost Optimization**

1. Why is your Glue job cost high?
----------------------------------------------------------------------------------------------------------------------

| **Cause**                  | **What Happens Technically**                 | **Cost Impact**                     |
| -------------------------- | -------------------------------------------- | ----------------------------------- |
| Over-provisioned DPUs      | More workers than workload requires          | Paying for idle compute resources   |
| Long job runtime           | Inefficient Spark execution, shuffles, scans | Cost increases linearly with time   |
| No partition pruning       | Entire S3 dataset is scanned                 | High I/O + CPU usage                |
| Small file problem         | Too many small files create task overhead    | Longer execution time               |
| Inefficient data format    | Using CSV/JSON instead of Parquet/ORC        | Larger data read, no column pruning |
| Full data reprocessing     | Historical data processed repeatedly         | Unnecessary compute usage           |
| Job retries/failures       | Jobs re-run due to errors                    | Double or triple DPU cost           |
| Wrong worker type          | Using G.2X when G.1X is enough               | Higher compute pricing              |
| Data skew in joins         | Some tasks run much longer                   | Prolonged job duration              |
| Idle development endpoints | Sessions left running                        | Billed even without workload        |

2. How do you reduce Glue job cost?
----------------------------------------------------------------------------------------------------------------------
| **Optimization Area** | **Action to Take**                             | **Cost Benefit**                 |
| --------------------- | ---------------------------------------------- | -------------------------------- |
| Right-size compute    | Start with fewer DPUs, enable Auto Scaling     | Avoid paying for unused capacity |
| Partition pruning     | Partition by date/region and filter directly   | Reduces data scanned             |
| Use columnar formats  | Convert to Parquet with compression            | Less storage + faster processing |
| Fix small files       | Compact files to 128–512 MB                    | Faster Spark execution           |
| Incremental loads     | Use job bookmarks                              | Process only new data            |
| Optimize joins        | Use broadcast joins for small tables           | Reduces shuffle cost             |
| Pushdown filters      | Filter at source level                         | Less data movement               |
| Reduce shuffles       | Repartition wisely, avoid wide transformations | Shorter runtime                  |
| Monitor performance   | Use CloudWatch + Spark UI                      | Identify inefficiencies early    |
| Stop idle resources   | Terminate dev endpoints/sessions               | Prevent unnecessary billing      |


3. What is Glue Flex execution?
----------------------------------------------------------------------------------------------------------------------
| **Aspect**                  | **Description**                                                                                                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What it is**              | Flex execution is a **job run class** in AWS Glue that lets jobs run on **spare AWS compute capacity** rather than dedicated resources. ([Amazon Web Services, Inc.][1])                                        |
| **Purpose**                 | To **reduce cost** for **non-time-sensitive, cost-sensitive workloads** (for example: testing, pre-production, bulk loads, nightly jobs where timing is flexible). ([Amazon Web Services, Inc.][1])             |
| **How it works**            | Instead of reserving a fixed number of DPUs at start, jobs wait for and utilize available spare capacity; workers may be added or removed during the run. ([Amazon Web Services, Inc.][1])                      |
| **Cost model**              | Billing is based on **actual workers running at each moment**, not the maximum capacity declared. This typically lowers cost vs. standard execution. ([AWS Documentation][2])                                   |
| **Trade-offs / Limitation** | Jobs can have **variable start times and durations** because spare capacity availability varies. Not suitable for **urgent or SLA-critical jobs**. ([Amazon Web Services, Inc.][1])                             |
| **When to use**             | Use Flex for jobs where **start/end time flexibility is acceptable** and cost matters more than performance. Use standard execution for time-sensitive or SLA-bound workloads. ([Amazon Web Services, Inc.][1]) |
| **Requirements**            | Supported on **AWS Glue 3.0+ Spark jobs** with compatible worker types; not available for Python Shell or certain new worker types. ([AWS Documentation][2])                                                    |


4. When should you use Glue vs EMR for cost reasons?
----------------------------------------------------------------------------------------------------------------------

## **When to Use Glue vs EMR (Cost Perspective)**

| **Scenario**                      | **Choose AWS Glue**                              | **Choose Amazon EMR**                                                    |
| --------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------ |
| **Workload type**                 | Serverless ETL, batch transformations            | Large-scale data engineering, ML pipelines, streaming, custom frameworks |
| **Cluster management**            | No cluster management (serverless)               | You manage clusters (EC2-based)                                          |
| **Job frequency**                 | Infrequent or unpredictable jobs                 | Continuous or long-running workloads                                     |
| **Startup time cost**             | No cost when idle                                | Cluster billed as long as it is running                                  |
| **Short jobs (<30 min)**          | More cost-effective (pay per DPU-second)         | Cluster startup overhead makes it expensive                              |
| **Intermittent pipelines**        | Ideal — no idle infrastructure cost              | Costly if cluster sits idle between jobs                                 |
| **Very large datasets (TB–PB)**   | Can become expensive due to DPU-hour pricing     | More cost-efficient at scale using Spot Instances                        |
| **Custom Spark tuning**           | Limited control                                  | Full control over Spark, memory, executors                               |
| **Multiple jobs sharing cluster** | Each job billed separately                       | Many jobs can share same cluster → better cost utilization               |
| **Spot pricing usage**            | Not directly controllable                        | EMR with Spot instances drastically reduces cost (up to ~70%)            |
| **Long-running streaming jobs**   | Expensive (Glue not designed for always-on)      | EMR is cheaper for 24/7 processing                                       |
| **ETL development overhead**      | Lower engineering effort → indirect cost savings | Higher DevOps effort → higher operational cost                           |
| **Scaling model**                 | Automatic, per job                               | Manual or auto-scaling cluster                                           |

---

## **Cost Rule of Thumb**

| **Use Glue When**                              | **Use EMR When**                                     |
| ---------------------------------------------- | ---------------------------------------------------- |
| Jobs are **short, serverless, and occasional** | Workloads are **large, frequent, or always running** |
| You want **zero idle cost**                    | You can keep cluster utilization high                |
| Team prefers **managed service**               | You need **deep performance tuning**                 |
| Data volume is moderate                        | Data volume is very large and continuous             |






---

## Section B — Scenario-Based Questions

---

### Scenario 1: A Glue job is running much slower than expected. How do you troubleshoot?

**Step 1 — Check CloudWatch logs**
Glue logs land in `/aws-glue/jobs/output` and `/aws-glue/jobs/error`. Look for:
- Long stage gaps (Spark stages hanging)
- OOM errors (`OutOfMemoryError`)
- S3 throttling (`SlowDown: Please reduce your request rate`)
- Shuffle spill warnings

**Step 2 — Identify the bottleneck:**

| Symptom | Root cause | Fix |
|---|---|---|
| Job slow at read stage | Too many small files | Compact files; use `groupFiles` option |
| OOM on executors | Not enough DPUs / memory | Increase DPUs or use G.2X workers |
| Shuffle very large | Wide transformations, skewed join | Use broadcast join for small tables; salt partition key |
| Job slow despite enough DPUs | Bad partition key (skewed data) | Repartition with high-cardinality key |
| Job slow at Glue Catalog lookup | Too many partitions | Use partition projection or filter at read |

**Step 3 — Use Glue metrics:**
- `glue.driver.jvm.heap.used` — heap pressure
- `glue.ALL.jvm.heap.used` — executor pressure
- `glue.driver.aggregate.shuffleLocalBytesRead` — large shuffles

**Step 4 — Optimization checklist:**
- Use Parquet/ORC, not CSV
- Push filters early: `spark.read.parquet().filter()`
- Use `coalesce()` instead of `repartition()` when reducing partitions
- Enable job bookmarks to avoid reprocessing
- Right-size DPUs: start with auto-scaling enabled

---

### Scenario 2: New S3 partitions are not visible in Athena after a Glue job writes them. How do you fix it?

**Root cause:** Athena reads partition metadata from Glue Data Catalog. New S3 folders written by a Glue job are not automatically registered.

**Fix options (in order of preference):**

**Option 1 — Register partition in the ETL job itself (best)**
```python
# After writing, register the partition
glueContext.getSink(
    connection_type="s3",
    connection_options={"path": output_path},
    format="parquet",
    updateBehavior="UPDATE_IN_DATABASE"
)
```

Or using Athena SQL after write:
```sql
ALTER TABLE sales ADD IF NOT EXISTS
PARTITION (year='2026', month='01')
LOCATION 's3://datalake/silver/sales/year=2026/month=01/';
```

**Option 2 — Run MSCK REPAIR TABLE (simple but slow for large tables)**
```sql
MSCK REPAIR TABLE sales;
```
Scans all S3 paths — slow for millions of partitions.

**Option 3 — Use Partition Projection (best for large partition counts)**
No registration needed — Athena calculates paths dynamically from query filters.

---

### Scenario 3: Glue job is reprocessing all data every run instead of only new data. How do you fix it?

**Root cause:** Job Bookmarks are either disabled or the data source doesn't support them well.

**Fix 1 — Enable Job Bookmarks**
In Glue Job settings → enable "Job bookmark".
Glue tracks which S3 files and JDBC rows were processed. Next run skips them.
Works best with S3 (file-level) and JDBC (row-level using primary keys).

**Fix 2 — Partition-based incremental load**
```python
from datetime import date, timedelta

yesterday = str(date.today() - timedelta(days=1))
input_path = f"s3://raw-bucket/events/date={yesterday}/"

df = spark.read.parquet(input_path)  # Only yesterday's partition
```

**Fix 3 — Timestamp-based filtering (JDBC sources)**
```python
last_run_time = get_last_checkpoint()  # Stored in DynamoDB or SSM

df = spark.read.jdbc(
    url=jdbc_url,
    table="orders",
    predicates=[f"updated_at > '{last_run_time}'"]
)

save_checkpoint(current_time)  # Update for next run
```

---

### Scenario 4: How do you handle schema evolution in a Glue ETL pipeline?

**Problem:** Source schema changes (new columns added, type changes) break downstream jobs.

**Strategy 1 — Use DynamicFrame (Glue's native schema flexibility)**
```python
# DynamicFrame handles schema inconsistencies automatically
dyf = glueContext.create_dynamic_frame.from_catalog(
    database="raw_db", table_name="orders"
)
# resolveChoice handles conflicting types
dyf = dyf.resolveChoice(specs=[("amount", "cast:double")])
```

**Strategy 2 — Schema merge at read (Parquet)**
```python
df = spark.read.option("mergeSchema", "true").parquet(input_path)
# New columns appear as null in older partitions
```

**Strategy 3 — Explicit schema contract**
Define expected schema; validate at job start; alert if schema drift detected before it breaks downstream.

**Strategy 4 — Use Apache Iceberg/Delta Lake tables**
These table formats handle schema evolution natively — adding columns, renaming, type widening — without breaking existing readers.

---

### Scenario 5: When would you choose Glue over EMR (and vice versa)?

| Factor | Choose Glue | Choose EMR |
|---|---|---|
| Workload type | Serverless ETL, batch transforms | Large-scale Spark, ML, Hadoop |
| Job frequency | Occasional / scheduled | Continuous or long-running |
| Cluster management | Don't want to manage | Fine with managing clusters |
| Short jobs (< 30 min) | More cost-effective | Startup overhead too expensive |
| Very large data (TB+) | Can get expensive at scale | EMR + Spot is much cheaper |
| Custom Spark tuning | Limited control | Full control |
| Always-on streaming | Expensive | Preferred |
| Team size / ops | Small team, low ops overhead | Larger team, can manage infra |

**Rule of thumb:**
- Glue = short, occasional, managed ETL with zero idle cost
- EMR = large scale, long-running, cost-optimized with Spot

---

## Quick Reference — AWS Glue Cheat Sheet

| Question | Answer |
|---|---|
| Glue engine | Apache Spark (serverless) |
| Capacity unit | DPU (Data Processing Unit) = 4 vCPU + 16 GB |
| Worker types | Standard, G.1X, G.2X, G.4X, G.8X, Z.2X |
| Auto-scaling | Yes (Glue 3.0+) |
| DynamicFrame vs DataFrame | DynamicFrame = schema-flexible; DataFrame = Spark standard |
| Job Bookmarks | Track processed data for incremental loads |
| Crawlers purpose | Auto-discover schema and partitions into Data Catalog |
| Data Catalog | Hive-compatible metadata store (used by Athena, EMR, Redshift) |
| Partition projection | Athena computes partitions dynamically; no Catalog entries needed |
| Glue Studio | Visual ETL designer (generates Spark script) |
| Glue DataBrew | No-code data profiling and cleaning |
| Glue Triggers | On-demand, scheduled, conditional |
| Glue Workflows | Orchestrate jobs + crawlers + triggers |
| Connections | JDBC, MongoDB, Kafka credentials and network config |
| Medallion architecture | Bronze (raw) → Silver (cleaned) → Gold (aggregated) |
| Incremental load methods | Job Bookmarks, partition-based, timestamp-based |
| Flex execution | Use spare capacity for cost savings on non-urgent jobs |
| Glue vs EMR cost rule | Glue for short/occasional; EMR for large/continuous |
| New partitions not in Athena | Run MSCK REPAIR TABLE or ALTER TABLE ADD PARTITION |
