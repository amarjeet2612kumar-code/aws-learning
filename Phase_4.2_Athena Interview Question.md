# Phase 4.2 — Amazon Athena Interview Questions

---

## Section A — Core Concepts

---

### 1. Basics

### 1. What is Amazon Athena?
-------------------------------------------------------------------------------------------------------------------------
**Amazon Athena** is a **serverless, interactive query service** that allows you to analyze data directly in **Amazon S3** using standard **SQL**.

2. How is Athena different from Amazon Redshift and EMR?
-------------------------------------------------------------------------------------------------------------------------
Simple Comparison Logic (Interview-Ready):-

Athena → Query S3 without managing servers

Redshift → Store data in a warehouse for fast BI queries

EMR → Run large-scale distributed data processing jobs

When to Choose Each:-

Use Athena for ad-hoc, low-frequency analytics on data lake

Use Redshift for structured reporting and dashboards

Use EMR for heavy ETL, ML, or complex big data processing


| Service      | Where is data?               | Who manages servers? | Best for               |
| ------------ | ---------------------------- | -------------------- | ---------------------- |
| **Athena**   | In **S3**                    | AWS (serverless)     | Quick SQL on data lake |
| **Redshift** | Inside **warehouse storage** | AWS manages DB       | Dashboards & BI        |
| **EMR**      | In **S3/HDFS**               | You manage cluster   | Big data processing    |


### **One-Line Memory Trick**

* **Athena = Query S3**
* **Redshift = Store & Analyze**
* **EMR = Process Big Data**


3. What does “schema-on-read” mean?
-------------------------------------------------------------------------------------------------------------------------
Data is first stored in raw form (for example, files in S3).
The schema (column names, data types, partitions) is defined later when you read the data using tools like Athena, Hive, or Spark.

Difference from Schema-on-Write

Schema-on-read → Validate when querying (Athena, data lakes)

Schema-on-write → Validate before storing (Redshift, traditional databases)

### **2. Architecture**

1. How does Athena query data stored in S3?
-------------------------------------------------------------------------------------------------------------------------
Athena queries S3 using a **serverless distributed query engine** and metadata from the **Glue Data Catalog**.

### Step-by-step flow

1. **Query submission**
   You run a SQL query in Athena.

2. **Metadata lookup**
   Athena retrieves table schema, partitions, and S3 file locations from the **Glue Data Catalog**.

3. **Query planning**
   The Athena engine (Presto/Trino-based) creates an execution plan and splits the query into parallel tasks.

4. **Data read from S3**
   Worker nodes read only the required files and columns from S3.

   * **Partition pruning** reduces files scanned
   * **Column pruning** reads only necessary columns
   * **Predicate pushdown** filters data early

5. **Distributed processing**
   Data is processed in parallel across multiple workers.

6. **Result generation**
   Final results are written to a configured **S3 output location**.

---

### Key Idea

Athena does not move or store the data — it **reads data in place from S3**, applies schema at query time, processes it in parallel, 
and returns the result.



2. What is the role of AWS Glue Data Catalog in Athena?
-------------------------------------------------------------------------------------------------------------------------
The **AWS Glue Data Catalog** acts as the **central metadata repository** for Athena.

### Its role in Athena

1. **Stores table definitions**
   Contains database names, table names, columns, data types, and partition information.

2. **Maps data to S3 locations**
   Tells Athena where the data files are stored in S3.

3. **Enables schema-on-read**
   Athena uses the schema in the catalog to interpret raw data during query time.

4. **Manages partitions**
   Partition metadata helps Athena perform **partition pruning**, reducing data scanned.

5. **Supports crawlers**
   Glue Crawlers can automatically detect schema and update catalog tables.

6. **Shared metadata layer**
   Other services (EMR, Redshift Spectrum, Glue ETL) can use the same catalog, ensuring consistency.


3. What happens internally when a query is executed?
-------------------------------------------------------------------------------------------------------------------------
1. **Query is parsed and validated** by the Athena engine (Presto/Trino).
2. **Metadata is fetched** from the Glue Data Catalog (schema, partitions, S3 paths).
3. An **optimized execution plan** is created using partition pruning, column pruning, and predicate pushdown.
4. The query is split into **distributed tasks**.
5. Worker nodes **scan required data from S3 in parallel**.
6. **Joins, filters, aggregations, and shuffles** are processed across nodes.
7. Final results are **written to the S3 output location**.
8. **Query metrics** (data scanned, runtime) are recorded for billing.


### **3. Data Formats**

1. Which file formats are best for Athena and why?
-------------------------------------------------------------------------------------------------------------------------
The best formats are **Parquet** and **ORC**.

### **Why these are best**

* **Columnar storage** → Athena reads only required columns (column pruning).
* **High compression** → Smaller data size means less data scanned and lower cost.
* **Faster performance** → Reduced I/O and better query speed.
* **Supports predicate pushdown** → Filters applied early during data read.

---

### **Why not CSV/JSON**

* Row-based formats → Athena must scan entire rows.
* No column pruning.
* Larger file size → higher cost and slower queries.


2. Difference in performance between Parquet, ORC, JSON, and CSV.
-------------------------------------------------------------------------------------------------------------------------

| Format      | What it is (Definition)                | Storage Type | Common Compression | Native Metadata Stored in File             | Query Efficiency in Athena                        | Cost Impact      |
| ----------- | -------------------------------------- | ------------ | ------------------ | ------------------------------------------ | ------------------------------------------------- | ---------------- |
| **Parquet** | Columnar format built for analytics    | Columnar     | Snappy, GZIP, ZSTD | Column stats (min/max), schema, row groups | Column pruning, predicate pushdown, data skipping | Low cost         |
| **ORC**     | Optimized columnar format for big data | Columnar     | ZLIB, Snappy, ZSTD | Column stats, indexes, stripes, schema     | Very efficient scans, strong pushdown             | Low cost         |
| **JSON**    | Semi-structured key–value text format  | Row-based    | GZIP               | No internal stats or indexing              | Full parsing required                             | Medium–High cost |
| **CSV**     | Plain text comma-separated format      | Row-based    | GZIP, BZIP2        | No schema or statistics                    | Full file scan required                           | Highest cost     |

Performance Order

Parquet ≈ ORC → JSON → CSV

3. How do Parquet/ORC store metadata inside the file, and how does Athena use it?.
-------------------------------------------------------------------------------------------------------------------------

## 1️⃣ What “metadata inside file” actually means

Columnar files don’t just store raw data.
They also store **descriptive information about the data blocks**.

This metadata is written when the file is created.

---

## 2️⃣ Parquet Internal Structure (Simplified)

A Parquet file has three main parts:

**[ Row Groups ] → [ Column Chunks ] → [ File Footer Metadata ]**

### 🔹 Row Group

A horizontal split of data (e.g., 128MB chunk).

### 🔹 Column Chunk

Inside each row group, data is stored **column by column**.

### 🔹 Footer (Very Important)

The footer contains metadata:

* Column names and data types
* Number of rows
* Min/Max values per column in each row group
* Null counts
* Compression used
* File offsets (where each column block starts)

This footer is stored at the **end of the file**.

---

## 3️⃣ Example to Understand

Suppose a Parquet file contains:

| id | country | amount |
| -- | ------- | ------ |
| 1  | IN      | 100    |
| 2  | US      | 500    |
| 3  | IN      | 200    |
| 4  | UK      | 700    |

Parquet metadata might store:

**Row Group 1 metadata**

* country: min = IN, max = US
* amount: min = 100, max = 500

**Row Group 2 metadata**

* country: min = IN, max = UK
* amount: min = 200, max = 700

---

## 4️⃣ How Athena Uses This Metadata

Query:

```sql
SELECT * FROM sales WHERE amount > 600;
```

Athena checks metadata **before reading data**:

* Row Group 1 → max(amount) = 500 → skip entirely
* Row Group 2 → max(amount) = 700 → read this group only

➡️ Athena reads only part of the file, not the whole file.

This is called **data skipping using statistics**.

---

## 5️⃣ ORC Works Similarly

ORC stores metadata in:

* **Stripes** (similar to row groups)
* Column indexes
* Bloom filters
* Min/max statistics

This makes ORC very efficient for filtering.

---

## 6️⃣ Why CSV/JSON Cannot Do This

CSV/JSON:

* No column blocks
* No statistics
* No footer metadata

Athena must read **every line**.


### **4. Partitioning**

1. What is partitioning in Athena?
-------------------------------------------------------------------------------------------------------------------------
Partitioning in Athena is a technique where data in S3 is organized into separate folders based on a column value (such as date, region, or category) 
so that Athena reads only relevant data during queries.

Why Partitioning is Important?

Reduces data scanned

Improves query performance

Lowers Athena cost

2. How does partition pruning work?
-------------------------------------------------------------------------------------------------------------------------
Partition pruning is the process where Athena skips unnecessary partitions and reads only the ones that match the query filter.

How it works ?

Partitions are defined in the Glue Data Catalog (e.g., year, month, region).

When a query includes filters on partition columns, Athena checks the partition metadata.

It selects only matching partitions (S3 folders).

Data from other partitions is not scanned.

SELECT * FROM sales WHERE year = 2026;
Athena scans only the year=2026 folder and skips year=2025.

3. What is partition projection and when would you use it?
-------------------------------------------------------------------------------------------------------------------------
**Partition projection** is a feature in Athena that allows partitions to be **calculated dynamically** instead of being stored as individual 
entries in the Glue Data Catalog.

### Normal partitioning problem

In large datasets (for example, daily data for many years), you may have **millions of partitions**.
Storing all of them in the Glue Catalog:

* Slows down metadata operations
* Increases crawler overhead
* Adds management complexity

---

### How partition projection works

Instead of listing every partition, you define **rules** in table properties, such as:

* Range of values (e.g., years 2020–2030)
* Date format
* Region list

Athena then **computes partition paths at query time** based on filters.

So no need to run `MSCK REPAIR TABLE` or crawlers for partitions.

---

### Example

Instead of storing:

```
year=2024/month=01/day=01
year=2024/month=01/day=02
...
```

You define projection rules like:

* year range: 2020–2030
* month: 1–12
* day: 1–31

Athena generates required paths during query execution.

---

### When to use it

* Very large number of partitions
* Frequently arriving new partitions
* Want to avoid Glue catalog bloat
* Time-series data lakes

---

### Benefit

* Faster query planning
* Less metadata maintenance
* Scales better for large partition counts


### **5. Performance Optimization**

1. What factors affect Athena query performance
-------------------------------------------------------------------------------------------------------------------------

### 1. File Format

Columnar formats like **Parquet and ORC** perform much faster than CSV/JSON because they support column pruning and compression.

---

### 2. Data Partitioning

Proper partitioning allows **partition pruning**, so Athena reads only relevant data instead of the full dataset.

---

### 3. File Size

Optimal file size is **128–512 MB**.
Too many small files cause overhead; very large files reduce parallelism.

---

### 4. Compression

Using **Snappy or ZSTD** reduces I/O and improves scan speed.

---

### 5. Data Layout / Schema Design

Good column selection, correct data types, and avoiding nested complexity improve performance.

---

### 6. Query Design

Efficient filters, avoiding `SELECT *`, and optimized joins improve execution time.

---

### 7. Partition Projection

Reduces metadata lookup time for large partitioned tables.

---

### 8. Network & S3 Throughput

S3 read performance can influence query speed.

---

### 9. Joins and Shuffles

Large joins and skewed data increase execution time.

---

### 10. Use of Metadata (Statistics)

Parquet/ORC internal metadata allows Athena to skip data blocks.

2. What is column pruning?
-------------------------------------------------------------------------------------------------------------------------
3. How does compression improve performance?
-------------------------------------------------------------------------------------------------------------------------

### **6. Cost Model**

1. Why can a simple query become expensive?
-------------------------------------------------------------------------------------------------------------------------
A simple query can become expensive in Athena because **cost depends on data scanned, not query complexity**.


**1. No partition filtering**
If the query does not filter on partition columns, Athena scans the entire dataset.

**2. Row-based file formats**
CSV/JSON require full file scans since column pruning is not possible.

**3. Using `SELECT *`**
All columns are read even if only a few are needed.

**4. Poor compression**
Uncompressed data increases scan size.

**5. Too many small files**
Increases overhead and can lead to inefficient reads.

**6. No predicate pushdown**
Using functions on columns (e.g., `year(date_col)`) prevents pruning.

**7. Querying historical or large raw data**
Data volume alone can drive cost.

---

### Key idea

Even a query like:

```sql
SELECT COUNT(*) FROM logs;
```

can scan terabytes if the table is not optimized.


### **7. Query Optimization**

1. Does Athena support indexing?
-------------------------------------------------------------------------------------------------------------------------
No, Athena does not support traditional indexing like B-tree or bitmap indexes used in databases.

Why not?

Athena is built on a distributed query engine that scans files in S3. Since data is stored in object storage rather than a database engine, 
maintaining indexes is not practical.

2. How do you optimize queries without indexes?
-------------------------------------------------------------------------------------------------------------------------
Since Athena has no indexes, optimization focuses on **reducing data scanned and improving execution efficiency**.

### Key optimization techniques

**1. Use columnar formats**
Store data in **Parquet or ORC** to enable column pruning and compression.

**2. Partition data properly**
Partition by frequently filtered columns (e.g., date, region) to enable partition pruning.

**3. Avoid `SELECT *`**
Select only required columns.

**4. Use compression**
Snappy or ZSTD reduces I/O and speeds up scans.

**5. Optimize file sizes**
Keep files between **128–512 MB** to balance parallelism and overhead.

**6. Write efficient filters**
Filter directly on partition columns and avoid functions that block pruning.

**7. Reduce joins on large datasets**
Pre-aggregate or filter data before joining.

**8. Use partition projection**
Helps when partition counts are very large.

### **9. Federated Queries**

1. What are federated queries in Athena?
-------------------------------------------------------------------------------------------------------------------------
**Federated queries in Athena** allow you to run SQL queries on data stored **outside S3**, such as databases and other data sources, 
without moving the data.

### How it works?

Athena uses **data source connectors** (built on AWS Lambda) to connect to external systems like:

* Amazon RDS (MySQL, PostgreSQL)
* DynamoDB
* Redshift
* CloudWatch Logs
* On-prem databases

When a query runs:

1. Athena sends the query to the connector.
2. The connector retrieves data from the external source.
3. Data is returned to Athena for processing and joining with S3 data if needed.

---

### Key benefit

You can join S3 data with data from other systems using a single SQL query.

---

### Example

```sql
SELECT s.order_id, d.customer_name
FROM s3_orders s
JOIN rds_customers d
ON s.customer_id = d.customer_id;
```

### **10. Limitations**

1. What are Athena’s limitations compared to traditional databases?
-------------------------------------------------------------------------------------------------------------------------
| Aspect                     | Athena Limitation                                            | Traditional Database Advantage                        |
| -------------------------- | ------------------------------------------------------------ | ----------------------------------------------------- |
| **Indexes**                | No support for indexes                                       | Uses B-tree, bitmap indexes for fast lookups          |
| **Workload Type**          | Not suited for OLTP (frequent updates/inserts)               | Designed for transactional workloads                  |
| **Latency**                | Query startup latency                                        | Low-latency responses                                 |
| **Data Storage**           | Does not store data; depends on S3 layout                    | Stores and optimizes data internally                  |
| **Concurrency**            | Limited for high-concurrency BI dashboards                   | Handles high concurrent users efficiently             |
| **Transactions**           | No native row-level transactions (except Iceberg)            | Supports ACID transactions and locks                  |
| **Schema Handling**        | Schema-on-read may slow queries                              | Schema-on-write ensures structured data               |
| **Result Handling**        | Large results written to S3; slower retrieval                | Direct result serving from database memory/storage    |
| **Performance Dependency** | Highly dependent on file format, partitioning, and file size | Performance less dependent on external storage design |


### **11. Workgroups**

**1. What is an Athena Workgroup?**
-------------------------------------------------------------------------------------------------------------------------
An Athena Workgroup is a logical grouping of queries that allows centralized control over **query settings, cost limits, security configurations, 
and monitoring.

**2. Why do we use Workgroups in Athena?**
-------------------------------------------------------------------------------------------------------------------------
Workgroups are used for cost governance, query isolation, environment separation (dev/test/prod), and centralized configuration management.

**3. How do Workgroups help in cost control?**
-------------------------------------------------------------------------------------------------------------------------
Workgroups allow you to:

* Set **data scan limits**
* Track **query usage and costs per group**
* Prevent expensive queries from running beyond defined thresholds


**4. How do you set data scan limits in a Workgroup?**
-------------------------------------------------------------------------------------------------------------------------
In Workgroup settings, you configure **“Data usage control”** and define the maximum amount of data a query or Workgroup can scan. 
Queries exceeding this limit are automatically stopped.



**5. What happens when a query exceeds the Workgroup data limit?**
-------------------------------------------------------------------------------------------------------------------------
Athena **automatically cancels the query**, preventing further data scanning and additional cost.


**6. How do Workgroups control the S3 query result location?**
-------------------------------------------------------------------------------------------------------------------------
You can enforce a specific **S3 output bucket** at the Workgroup level. All queries executed in that Workgroup store results in the defined location.


**7. Can users override Workgroup settings?**
-------------------------------------------------------------------------------------------------------------------------
If **“Enforce Workgroup settings”** is enabled, users **cannot override** result location, encryption, or other configurations.

---

**8. How do you restrict users to a specific Workgroup?**
Use **IAM policies** to allow access only to designated Workgroups and deny access to others.


**9. How can Workgroups be used to separate dev, test, and prod environments?**
-------------------------------------------------------------------------------------------------------------------------

Create separate Workgroups for each environment with different:

* S3 result locations
* Cost limits
* Encryption settings
  This ensures isolation and controlled spending.


**10. How do Workgroups help in tracking Athena usage per team?**
-------------------------------------------------------------------------------------------------------------------------
Each team uses a dedicated Workgroup. You can monitor query metrics and data scanned through **CloudWatch and Athena usage reports**, 
enabling cost tracking by Workgroup.


## **B. Athena Scenario-Based Interview Questions**

1. A query is very expensive. How do you investigate?
-------------------------------------------------------------------------------------------------------------------------
### **If an Athena query is expensive, I check:**

1. **Data scanned** — Query statistics to see volume read.
2. **Partition pruning** — Ensure filters use partition columns directly.
3. **File format** — CSV/JSON cause full scans; prefer Parquet/ORC.
4. **Column selection** — Avoid `SELECT *`; use column pruning.
5. **Compression** — Check Snappy/ZSTD usage.
6. **File size** — Too many small files increase overhead (ideal 128–512 MB).
7. **Query plan** — Look for large joins, cross joins, skew.
8. **Historical scan** — Ensure query isn’t scanning unnecessary date ranges.

2. Queries are slow even after partitioning. What could be wrong?
-------------------------------------------------------------------------------------------------------------------------

### **If Athena queries are slow even after partitioning, possible issues are:**

1. **Partition pruning not happening** — Filters not directly on partition columns or functions used.
2. **Row-based formats** — CSV/JSON still require full scans within partitions.
3. **Too many small files** — Causes task overhead and poor parallelism.
4. **Large file sizes** — Limits parallel processing.
5. **No column pruning** — Using `SELECT *` reads unnecessary columns.
6. **Poor compression** — Uncompressed data increases I/O.
7. **Skewed joins** — One partition much larger than others.
8. **Complex joins or aggregations** — Heavy shuffles slow execution.
9. **Nested/complex data** — JSON structures increase parsing time.
10. **S3 read throughput limits** — Network I/O bottleneck.

3. Filters are applied but Athena scans the entire dataset. Why?
-------------------------------------------------------------------------------------------------------------------------

1. **Filter not on partition column**
   Partition pruning only works when filtering directly on partition keys.

2. **Function used on partition column**
   Example: `year(date_col) = 2026` prevents pruning.

3. **Partition column stored as string but compared as date/int**
   Type mismatch stops pruning.

4. **Partitions not added to Glue Catalog**
   Missing metadata → Athena does not know partitions exist.

5. **Wrong folder structure**
   Data not stored as `col=value/` format.

6. **Using row-based formats**
   Even inside partitions, CSV/JSON require full file scan.

7. **View hides partition column**
   Filter applied after view logic, not at table level.

8. **Partition projection misconfigured**
   Athena cannot resolve correct paths.


4. Dataset has millions of small files. What happens and how do you fix it?
-------------------------------------------------------------------------------------------------------------------------
**What happens**

1. **High query planning overhead** — Athena must open many files.
2. **Increased metadata operations** — Slows execution start.
3. **Poor parallel efficiency** — Tasks spend time on file handling, not processing.
4. **Higher cost** — More data scan operations and longer runtime.
5. **S3 request overhead** — Too many GET requests.

---

### **How to fix it**

1. **File compaction** — Merge small files into larger ones.
2. **Target optimal file size** — 128–512 MB per file.
3. **Use ETL job (Glue/Spark)**

   ```
   df.repartition(n) or coalesce()
   ```
4. **Write in columnar format** — Parquet/ORC.
5. **Partition correctly** — Avoid too many tiny partitions.
6. **Batch ingestion** — Avoid writing micro-files.


5. A partitioned table shows no performance improvement. Possible causes?
-------------------------------------------------------------------------------------------------------------------------

1. **Partition pruning not happening**
   Filters are not applied directly on partition columns.

2. **Functions on partition columns**
   Example: `year(date_col)` prevents pruning.

3. **Wrong data types**
   Partition column stored as string but compared as date/int.

4. **Partitions not registered**
   Glue Catalog missing partition metadata.

5. **Poor partition design**
   Partition column has low selectivity (e.g., gender, boolean).

6. **Too many small files inside partitions**
   Overhead reduces benefit.

7. **Row-based file format**
   CSV/JSON still require full scans inside partitions.

8. **Query still scans many partitions**
   Filter condition is broad.


6. CSV-based tables are slow. How would you redesign?
-------------------------------------------------------------------------------------------------------------------------

1. **Convert to columnar format**
   Migrate data to **Parquet or ORC** to enable column pruning and compression.

2. **Apply compression**
   Use **Snappy or ZSTD** to reduce data scanned.

3. **Partition the dataset**
   Partition by frequently filtered columns (e.g., date, region).

4. **Optimize file sizes**
   Compact files to **128–512 MB** to improve parallelism.

5. **Clean schema**
   Use correct data types instead of all strings.

6. **Remove unnecessary columns**
   Keep only required fields in curated tables.

7. **Create curated layer**
   Use ETL (Glue/Spark) to transform raw CSV into optimized analytics tables.


7. New partitions are not appearing in Athena. What do you check?
-------------------------------------------------------------------------------------------------------------------------
1. **Partition metadata**
   Verify partitions are added in Glue Catalog (`MSCK REPAIR TABLE` or `ALTER TABLE ADD PARTITION`).

2. **Crawler run status**
   Ensure Glue Crawler has run and updated the table.

3. **S3 folder structure**
   Confirm correct format: `column=value/`.

4. **Data location**
   Check if new data is written to the same S3 path defined in the table.

5. **Partition projection settings**
   If using projection, confirm configuration covers new values.

6. **Permissions**
   Athena role must have access to the new S3 folders.

7. **Case sensitivity**
   Partition folder names must exactly match column names.

8. Joins between large tables are slow. How do you optimize?
-------------------------------------------------------------------------------------------------------------------------
1. **Filter before join**
   Reduce dataset size using WHERE filters prior to joining.

2. **Partition alignment**
   Partition both tables on join/filter columns to reduce scanned data.

3. **Use columnar formats**
   Parquet/ORC reduce I/O and speed up processing.

4. **Select only needed columns**
   Avoid `SELECT *` to enable column pruning.

5. **Reorder joins**
   Join smaller datasets first to reduce intermediate data.

6. **Pre-aggregate data**
   Aggregate large tables before joining when possible.

7. **Avoid cross joins**
   Ensure proper join conditions exist.

8. **Fix data skew**
   Skewed keys cause uneven processing; rebalance or bucket data.

9. Duplicate data appears in results. What might be the issue?
-------------------------------------------------------------------------------------------------------------------------
1. **Duplicate source records**
   Data ingested multiple times.

2. **Missing primary key enforcement**
   Data lake does not enforce uniqueness.

3. **Improper joins**
   One-to-many or many-to-many joins create duplicates.

4. **Partition overlap**
   Same data stored in multiple partitions.

5. **Late-arriving or CDC data**
   Updates written as new rows instead of merges.

6. **Union instead of Union All misunderstanding**
   Combining datasets incorrectly.

7. **View logic duplication**
   Views referencing the same table multiple times.


10. Athena query fails with memory error. Why?
-------------------------------------------------------------------------------------------------------------------------
### **Why an Athena query fails with a memory error**

1. **Large joins**
   Joining big tables creates large intermediate datasets.

2. **Cross joins**
   Missing join condition causes massive data expansion.

3. **Large aggregations**
   GROUP BY on high-cardinality columns consumes memory.

4. **Data skew**
   Uneven key distribution overloads some workers.

5. **Sorting large data**
   ORDER BY without LIMIT requires full dataset in memory.

6. **Selecting too many columns**
   `SELECT *` increases memory usage.

7. **Unfiltered data**
   Query scans and processes excessive data.

11. Users should only see specific partitions. How do you enforce this?
-------------------------------------------------------------------------------------------------------------------------
1. **Use AWS Lake Formation**
   Apply **row-level or column-level access control** based on partition columns.

2. **Data filters in Lake Formation**
   Define filters such as `region = 'IN'` so users can only query allowed partitions.

3. **IAM + S3 bucket policies**
   Restrict access to specific S3 prefixes (e.g., `s3://data/region=IN/`).

4. **Workgroup separation**
   Use different Workgroups for teams with restricted result locations and policies.

5. **Views for controlled access**
   Create views that expose only allowed partitions and grant access to views instead of base tables.


12. How do you design Athena tables for incremental loads?
-------------------------------------------------------------------------------------------------------------------------

1. **Partition by time or ingestion key**
   Use columns like `date`, `year/month/day`, or `batch_id` so new data lands in new partitions.

2. **Append-only storage pattern**
   Store new data as additional files instead of overwriting existing ones.

3. **Use columnar formats**
   Parquet/ORC with compression for efficient scans.

4. **Maintain partition metadata**
   Use Glue Crawlers, `MSCK REPAIR TABLE`, or partition projection.

5. **Use ingestion timestamp column**
   Helps track latest data and supports incremental queries.

6. **Deduplication strategy**
   Use ETL logic or Iceberg/Delta for upserts if needed.

7. **Optimize file sizes**
   Batch writes to avoid small files.

13. When would you preprocess data with ETL instead of querying raw via Athena?
-------------------------------------------------------------------------------------------------------------------------
1. **Data cleaning required**
   Raw data contains errors, duplicates, or malformed records.

2. **Schema standardization**
   Raw data has inconsistent formats or nested structures.

3. **Performance optimization**
   Convert CSV/JSON into partitioned Parquet/ORC.

4. **Heavy transformations**
   Complex joins, aggregations, or business logic better handled in ETL.

5. **Frequent reporting queries**
   Pre-aggregated tables improve performance and reduce cost.

6. **Data enrichment**
   Combine multiple sources before analytics.

7. **Security or masking needs**
   Remove sensitive fields before exposing to users.

14. Cross-region S3 data is being queried. What are the impacts?
-------------------------------------------------------------------------------------------------------------------------
1. **Higher latency**
   Data transfer across regions increases query time.

2. **Data transfer cost**
   AWS charges for inter-region data transfer.

3. **Lower performance**
   Network overhead slows parallel reads.

4. **Possible throttling**
   Cross-region bandwidth limits may affect large scans.

5. **Compliance risks**
   Data residency policies may be violated.


### **Best practice**

* Keep Athena and S3 data in the **same region**.
* Replicate data to the query region using S3 replication if needed.

15. How would you reduce Athena costs for reporting workloads?
-------------------------------------------------------------------------------------------------------------------------
1. **Use columnar formats**
   Convert data to **Parquet/ORC** to reduce data scanned.

2. **Partition tables properly**
   Partition by date or business dimensions used in reports.

3. **Create aggregated tables**
   Pre-aggregate data instead of scanning raw detailed data.

4. **Avoid `SELECT *`**
   Select only required columns.

5. **Optimize file sizes**
   Compact to 128–512 MB to improve efficiency.

6. **Use compression**
   Snappy/ZSTD reduces I/O.

7. **Use Workgroup limits**
   Set scan limits and monitor usage.

8. **Schedule ETL for curated layer**
   Use optimized reporting tables instead of raw data.
   Use Snappy or ZSTD with Parquet/ORC.

7. **Use Workgroups for cost control**
   Set per-query data scan limits to prevent runaway queries.

8. **Enable result reuse**
   Athena can reuse results from recent identical queries.

---

## Section B — Scenario-Based Questions

---

### Scenario 1: A simple COUNT(*) query is scanning terabytes of data. Why and how do you fix it?

**Root causes and fixes:**

| Cause | Fix |
|---|---|
| Row-based format (CSV/JSON) | Convert to Parquet/ORC — enables column pruning |
| No partition filter | Add `WHERE year=2026 AND month=01` to prune partitions |
| Filter on non-partition column | Athena must scan all data to find matching rows |
| `SELECT *` with no predicate | Select specific columns; add filters |
| No compression | Compress files to reduce bytes scanned |

**Before:**
```sql
SELECT COUNT(*) FROM events;
-- Scans 2 TB (all CSV files, all columns)
```

**After:**
```sql
SELECT COUNT(*) FROM events WHERE year=2026 AND month=01;
-- With Parquet + partitioning: scans 1.2 GB — 99.9% less
```

---

### Scenario 2: Queries are slow even after converting to Parquet and adding partitions. What else can be wrong?

**Checklist after basic optimization:**

| Issue | Diagnosis | Fix |
|---|---|---|
| Partition pruning not happening | Filter uses `year(date_col)` instead of raw `year=` | Rewrite filter to use partition column directly |
| Too many small files inside partition | Query plan shows thousands of splits | Compact with Glue/Spark: `coalesce(10)` |
| File size too large | Low parallelism | Split large files into 128–512 MB chunks |
| Partitions not in Glue Catalog | Athena can't see new data | Run `MSCK REPAIR TABLE` or `ALTER TABLE ADD PARTITION` |
| Data skew in join | One table much larger | Pre-aggregate before join; use broadcast join hint |
| Complex nested JSON | High parsing overhead | Flatten schema; extract needed fields in ETL |

---

### Scenario 3: Athena scans full dataset even though partition filters are applied. Why?

**Most common reasons:**

1. **Filter uses a function on the partition column:**
```sql
-- BAD: year() function prevents pruning
WHERE year(event_date) = 2026

-- GOOD: direct partition column comparison
WHERE event_year = '2026'
```

2. **Data type mismatch:** Partition is stored as string but query compares as integer
```sql
-- Partition is year STRING='2026'
WHERE year = 2026  -- comparing string to int — pruning fails
WHERE year = '2026'  -- correct
```

3. **Partitions not registered in Glue Catalog** — Athena doesn't know they exist

4. **Wrong S3 folder format** — folders not in `key=value/` Hive format

5. **Partition projection misconfigured** — wrong range or format in table properties

---

### Scenario 4: How do you design an Athena table for maximum query performance?

**Data layout (S3):**
```
s3://data-lake/gold/sales/
  year=2026/
    month=01/
      day=10/
        part-00001.parquet  (128-512 MB each)
        part-00002.parquet
```

**Table properties:**
- Format: Parquet with Snappy compression
- Partitions: year, month, day (match query patterns)
- File size: 128–512 MB per file
- Avoid too many partition levels (deep nesting slows metadata lookup)

**For large partition counts — use Partition Projection:**
```sql
ALTER TABLE sales SET TBLPROPERTIES (
  'projection.enabled' = 'true',
  'projection.year.type' = 'integer',
  'projection.year.range' = '2020,2030',
  'projection.month.type' = 'integer',
  'projection.month.range' = '1,12',
  'storage.location.template' =
    's3://data-lake/gold/sales/year=${year}/month=${month}/'
);
```
No `MSCK REPAIR TABLE` ever needed. Athena calculates paths at query time.

---

### Scenario 5: Multiple teams use Athena. How do you control costs and isolate environments?

**Use Workgroups:**

1. Create separate Workgroups per team: `data-engineering`, `analytics`, `finance`
2. Per Workgroup, configure:
   - **Data scan limit per query** (e.g., max 10 GB per query)
   - **S3 output location** (each team writes results to their own prefix)
   - **Encryption settings**
   - **Override user settings** — users can't bypass these controls

3. Use IAM to restrict each team to their Workgroup only:
```json
{
  "Effect": "Allow",
  "Action": "athena:*",
  "Resource": "arn:aws:athena:region:account:workgroup/analytics"
}
```

4. Monitor per-team spending via CloudWatch Athena metrics filtered by Workgroup.

---

## Quick Reference — Athena Cheat Sheet

| Question | Answer |
|---|---|
| What Athena queries | Data in S3 (via Glue Data Catalog) |
| Pricing model | Per TB of data scanned |
| Best file format | Parquet or ORC (columnar) |
| Best compression | Snappy or ZSTD |
| Optimal file size | 128 MB – 512 MB |
| Schema source | Glue Data Catalog |
| Partition pruning | Filter on partition columns → Athena skips non-matching folders |
| Partition projection | Athena computes S3 paths dynamically — no metadata needed |
| Partition index | Speeds up Glue Catalog lookup for large partition counts |
| Column pruning | SELECT specific columns → reads only those column chunks |
| Predicate pushdown | Filters applied at Parquet row group level — skips blocks |
| MSCK REPAIR TABLE | Scans S3 to register partitions — slow for large tables |
| Workgroups | Isolate teams, enforce cost limits, control output locations |
| Federated queries | Query RDS, DynamoDB, Redshift using Lambda connectors |
| No indexes | Use partitioning, file format, and projection instead |
| Athena vs Redshift | Athena = ad-hoc on S3; Redshift = structured warehouse for BI |
| Athena vs EMR | Athena = serverless SQL; EMR = cluster-based Spark/Hadoop |
