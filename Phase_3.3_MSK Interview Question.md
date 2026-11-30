# Phase 3.3 — Amazon MSK Interview Questions

---

## Section A — Core Concepts

---

### 1. What does MSK manage for you that you would manage in self-hosted Kafka?
-------------------------------------------------------------------------------------------------------------------------------
When you use **Amazon MSK**, AWS handles most of the **infrastructure and operational work**.

| Area                          | Self-Hosted Kafka (You manage)      | MSK (AWS manages)                     |
| ----------------------------- | ----------------------------------- | ------------------------------------- |
| **Broker setup**              | Install and configure Kafka brokers | Brokers are provisioned automatically |
| **Cluster provisioning**      | Create VMs, storage, networking     | Cluster created via AWS service       |
| **Zookeeper**                 | Install, manage, monitor            | Fully managed by MSK                  |
| **Patching**                  | OS and Kafka patches                | Done by AWS                           |
| **Hardware failures**         | Replace failed servers              | AWS handles broker replacement        |
| **High availability**         | Design multi-AZ setup               | Built-in across AZs                   |
| **Monitoring infrastructure** | Set up monitoring stack             | Integrated with CloudWatch            |
| **Scaling storage**           | Add disks, manage volumes           | Increase storage via MSK              |
| **Security infrastructure**   | TLS setup, cert management          | Managed TLS, KMS integration          |

---

### **What you still manage in MSK**

* Topics & partitions
* Producers and consumers
* Schema management
* Data retention settings
* Application logic

### **2. Difference between MSK Provisioned and MSK Serverless. When would you choose each?**
-------------------------------------------------------------------------------------------------------------------------------

| Feature              | **MSK Provisioned**                  | **MSK Serverless**                  |
| -------------------- | ------------------------------------ | ----------------------------------- |
| Cluster type         | Fixed brokers                        | No broker management                |
| Scaling              | You add brokers manually             | Auto-scales compute & storage       |
| Capacity planning    | Required                             | Not required                        |
| Use case             | Steady, predictable workloads        | Variable or unpredictable workloads |
| Control              | Full control over broker type & size | Limited control                     |
| Cost model           | Pay for brokers + storage            | Pay for usage (data + compute)      |
| Operational overhead | Some (scaling, tuning)               | Very low                            |

---

### **When to choose Provisioned**

* Large, steady data pipelines
* Need control over instance types
* High, consistent throughput

---

### **When to choose Serverless**

* Spiky or unpredictable traffic
* Small teams / low ops effort
* Quick setup and scaling

---

### **Memory line**

**Provisioned = control.
Serverless = auto-scaling, less ops.**


### **3. Why must MSK run inside a VPC, and how do clients connect to it?**
-------------------------------------------------------------------------------------------------------------------------------
### **Why MSK runs inside a VPC**

MSK is deployed inside your **Amazon VPC** for:

* **Network isolation** (not public internet)
* **Security control** using Security Groups
* **Private communication** between AWS services

Kafka brokers handle sensitive data, so AWS keeps them inside private networking.

---

### **How clients connect**

Clients must be inside the same network or have network connectivity.

| Client Location               | How it connects                   |
| ----------------------------- | --------------------------------- |
| EC2 / ECS / Lambda (same VPC) | Directly via broker endpoints     |
| Another VPC                   | VPC Peering or Transit Gateway    |
| On-prem                       | VPN or Direct Connect             |
| Different AWS account         | Private networking + IAM/TLS auth |

---

### **Key requirement**

Client uses **bootstrap broker endpoints** provided by MSK.

---

### **Memory line**

**MSK is private inside VPC. Clients need network path to connect.**


### **4. How do you increase broker storage in MSK? Can you reduce it later?**
-------------------------------------------------------------------------------------------------------------------------------
### **Increasing Broker Storage in MSK**

MSK brokers use **EBS volumes**.

To increase storage:

1. Go to **MSK cluster → Storage settings**
2. Modify **EBS storage per broker**
3. MSK expands disk without data loss

No need to stop the cluster.

---

### **Can you reduce storage later?**

❌ **No**

EBS storage in MSK can **only be increased**, not decreased.

If you need less storage:

* Create new cluster with smaller size
* Migrate data

### **Memory line**

**MSK storage = grow only, never shrink.**


### **5. How do you scale brokers in MSK? What is NOT auto-scaled?**
-------------------------------------------------------------------------------------------------------------------------------
You **manually add brokers** to the cluster.

Steps:

1. Modify cluster
2. Increase number of broker nodes
3. MSK adds brokers and redistributes partitions

---

### **What is NOT auto-scaled**

MSK does **not automatically scale**:

| Item                 | Who handles it   |
| -------------------- | ---------------- |
| Number of brokers    | You              |
| Number of partitions | You              |
| Topic configuration  | You              |
| Consumer scaling     | Your application |

MSK only manages infrastructure health, not workload scaling decisions.

---

### **Exception**

MSK **Serverless** auto-scales compute and storage, but **partition count still does not auto-scale**.

---

### **Memory line**

**Provisioned MSK = you scale brokers. AWS does not auto-scale cluster size.**


### **6. How does MSK handle broker patching and Kafka version upgrades?**
-------------------------------------------------------------------------------------------------------------------------------
### **Broker Patching in MSK**

AWS handles:

* OS patching
* Kafka security patches
* Infrastructure maintenance

Done automatically during a **maintenance window**.

No manual server work needed.

---

### **Kafka Version Upgrades**

You choose when to upgrade.

Steps:

1. Select new Kafka version in MSK console
2. MSK performs rolling upgrade
3. Brokers upgrade one by one → no full downtime

---

### **Your role**

* Test client compatibility
* Plan upgrade timing
* Monitor after upgrade

---

### **Memory line**

**AWS patches infrastructure. You trigger Kafka version upgrades.**


### **7. What is MSK Enhanced Monitoring and why is it important?**
-------------------------------------------------------------------------------------------------------------------------------
### **MSK Enhanced Monitoring**

MSK Enhanced Monitoring provides **detailed broker-level metrics** in CloudWatch.

Instead of basic cluster metrics, you get **deeper visibility** into broker health and performance.

---

### **Monitoring Levels**

| Level                | Detail                         |
| -------------------- | ------------------------------ |
| DEFAULT              | Basic cluster metrics          |
| PER_BROKER           | Metrics for each broker        |
| PER_TOPIC_PER_BROKER | Topic-level metrics per broker |

---

### **Why it is important**

* Detect broker overload
* Identify partition imbalance
* Monitor disk, CPU, network usage
* Troubleshoot performance issues

---

### **Memory line**

**Enhanced Monitoring = deeper broker visibility in CloudWatch.**


### **8. Where are MSK broker logs stored and how do you access them?**
-------------------------------------------------------------------------------------------------------------------------------
MSK broker logs can be sent to:

* **CloudWatch Logs**
* **Amazon S3**
* **Amazon OpenSearch Service**

You choose the destination when enabling logging.

---

### **How to access**

| Destination     | How you view logs   |
| --------------- | ------------------- |
| CloudWatch Logs | CloudWatch console  |
| S3              | S3 bucket           |
| OpenSearch      | Search & dashboards |

---

### **Types of logs**

* Broker logs
* Controller logs
* Audit logs

---

### **Memory line**

**MSK logs → CloudWatch / S3 / OpenSearch.**


### **9. What is MSK Connect and how is it different from running Kafka Connect yourself?**
-------------------------------------------------------------------------------------------------------------------------------
**MSK Connect** is AWS’s **managed Kafka Connect service**.

It runs Kafka Connect connectors without you managing servers.

---

### **Difference from self-managed Kafka Connect**

| Feature        | MSK Connect             | Self-managed Kafka Connect |
| -------------- | ----------------------- | -------------------------- |
| Infrastructure | Managed by AWS          | You manage servers         |
| Scaling        | Auto scaling of workers | Manual scaling             |
| Patching       | AWS handles             | You handle                 |
| Monitoring     | CloudWatch integrated   | You set up monitoring      |
| Setup effort   | Low                     | High                       |

---

### **Why it matters for Data Engineers**

You focus on:

* Connector configs
* Data movement

Not:

* Managing Connect clusters

---

### **Memory line**

**MSK Connect = managed Kafka Connect on AWS.**


### **10. Does MSK provide cross-region replication automatically? How do you design DR?**
-------------------------------------------------------------------------------------------------------------------------------
### **Does MSK provide cross-region replication automatically?**

❌ **No**

MSK does **not automatically replicate data across regions**.

Kafka replication in MSK is only **within the same region** (across AZs).

---

### **How to design Disaster Recovery (DR)**

You must set it up yourself.

**Common approach:**

1. Create **second MSK cluster** in another region
2. Use **MirrorMaker 2** (or similar tool)
3. Replicate topics from primary → DR cluster
4. Keep consumers/producers ready for failover

---

### **Your responsibility**

* Configure replication
* Monitor lag between clusters
* Plan failover process

---

### **Memory line**

**MSK HA = multi-AZ.
Cross-region DR = your setup using replication tools.**


### **11. What are the main cost drivers in MSK?**
-------------------------------------------------------------------------------------------------------------------------------

| Factor                           | Why it affects cost                       |
| -------------------------------- | ----------------------------------------- |
| **Broker instance type & count** | Larger/more brokers = higher compute cost |
| **Storage (EBS per broker)**     | More data retention = more storage cost   |
| **Data transfer**                | Cross-AZ and cross-region traffic costs   |
| **Enhanced monitoring**          | Detailed metrics increase CloudWatch cost |
| **MSK Connect workers**          | Connectors consume compute resources      |
| **Serverless usage (if used)**   | Pay per data processed and storage        |

---

### **Hidden cost area**

High retention or large partitions → storage grows fast.

---

### **Memory line**

**MSK cost = brokers + storage + data transfer + monitoring.**


### **12. When would you choose MSK over Kinesis?**
-------------------------------------------------------------------------------------------------------------------------------
Choose **MSK** when you need **Kafka ecosystem features** that Kinesis doesn’t provide.

### **Use MSK when**

| Situation                 | Why MSK fits                                       |
| ------------------------- | -------------------------------------------------- |
| Existing Kafka tools      | Works with Kafka clients, connectors, Spark, Flink |
| Complex stream processing | Rich Kafka ecosystem                               |
| Long data retention       | Kafka topics allow flexible retention              |
| Replay historical data    | Easier offset control                              |
| Multi-consumer systems    | Strong consumer group model                        |

---

### **Use Kinesis instead when**

* You want fully serverless with minimal setup
* AWS-native integrations only
* Simpler streaming needs

---

### **Memory line**

**Need Kafka ecosystem → MSK.
Need simple AWS streaming → Kinesis.**


---

## Section B — Scenario-Based Questions

---

### Scenario 1: Kafka consumers are falling behind — how do you troubleshoot on MSK?

**Step 1 — Measure consumer lag**
Check the consumer group's lag. Each partition has a lag = (log end offset - committed offset).

**Step 2 — Identify the bottleneck**

| Cause | Sign | Fix |
|---|---|---|
| Consumer processing too slow | High processing time per record | Optimize consumer code, batch records |
| Not enough consumers | Consumers < partitions | Add more consumer instances (up to partition count) |
| Broker overloaded | High broker CPU/disk | Add more brokers, rebalance partitions |
| Hot partition | One partition much bigger | Fix producer partition key |
| Too few partitions | Throughput ceiling | Increase topic partitions |

**Step 3 — MSK-specific actions**
- Check CloudWatch broker metrics (KafkaDataLogsDiskUsed, CPUUser)
- Scale up: add brokers via MSK console
- Rebalance partitions across the enlarged cluster

---

### Scenario 2: You need to migrate from self-hosted Kafka to MSK. What is your plan?

**Migration steps:**

1. **Provision MSK cluster** in your VPC with the same Kafka version (or newer)
2. **Create topics** with matching partition counts and configs
3. **Replicate historical data** — run MirrorMaker 2 from old cluster → MSK
4. **Dual-produce during cutover window** — apps write to both clusters (or use MirrorMaker 2 for live sync)
5. **Migrate consumers** — update bootstrap servers, consumer groups re-balance on MSK
6. **Verify parity** — compare topic offsets, message counts, and consumer lag on MSK
7. **Cut over** — switch all producers to MSK, retire old cluster

**Key challenges:**
- ZooKeeper → KRaft mode differences between Kafka versions
- Partition reassignment for even spread across new brokers
- Consumer offset mapping (MirrorMaker 2 handles checkpoint offsets)

---

### Scenario 3: MSK broker storage is filling up. What are your options?

**Step 1 — Diagnose:**
- CloudWatch metric `KafkaDataLogsDiskUsed` per broker
- Identify which topics consume the most storage (topic-level metrics)

**Step 2 — Options:**

| Option | Effect |
|---|---|
| Increase EBS storage per broker | Immediate capacity; no downtime; can only grow, never shrink |
| Reduce topic retention | Old segments deleted sooner (log.retention.hours) |
| Enable compaction | For key-based topics, keep only latest per key |
| Move cold topics to S3 | Archive rarely-read topics to data lake |
| Add brokers | Spreads data across more brokers (with partition rebalancing) |

**Important MSK limitation:** Storage can only be **increased**, never decreased.

---

## Quick Reference — MSK Cheat Sheet

| Question | Answer |
|---|---|
| What AWS manages | Brokers, ZooKeeper/KRaft, patching, HA across AZs |
| What you manage | Topics, partitions, retention, producers/consumers |
| Deployment modes | Provisioned vs Serverless |
| Client access | Inside VPC via bootstrap brokers (same VPC, peering, VPN, DX) |
| Storage | EBS per broker — grow only, never shrink |
| Scale brokers | Manual (Provisioned); automatic (Serverless) |
| Monitoring levels | Default, Per-Broker, Per-Topic-Per-Broker |
| Logs destination | CloudWatch, S3, or OpenSearch |
| MSK Connect | Managed Kafka Connect (connectors without servers) |
| Cross-region replication | Not automatic — use MirrorMaker 2 yourself |
| Kafka version upgrade | You trigger; AWS does rolling upgrade |
| Choose MSK vs Kinesis | Kafka ecosystem / long retention / replay → MSK; serverless AWS-native → Kinesis |
| Cost drivers | Broker count + instance type, EBS storage, data transfer, monitoring |
