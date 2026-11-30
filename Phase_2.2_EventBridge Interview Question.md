# Phase 2.2 — Amazon EventBridge Interview Questions

---

## Section A — Core Concepts

---

### 1. What is Amazon EventBridge and what problem does it solve?

Amazon EventBridge is a **serverless event bus service** that routes events between AWS services, applications, and SaaS systems — enabling event-driven architectures.

**What problem it solves:**
Without EventBridge:
- Services call each other directly
- Systems become tightly coupled
- Hard to add new consumers or modify flows

With EventBridge:
- Producers publish events to a bus
- Rules filter and route to targets
- Consumers don't know about each other

**How it works:**
```
Event Source → Event Bus → Rule (filter) → Target (takes action)
```

**Data engineering example:**
S3 file uploaded → EventBridge rule → triggers Glue ETL job → updates data lake.

---

### 2. What are the key components of EventBridge?

| Component | What it is | Role |
|---|---|---|
| **Event Bus** | Central channel for events | Receives and holds events |
| **Rule** | Filtering logic (JSON pattern) | Matches events based on patterns |
| **Target** | Destination service | Executes the action when a rule matches |

**Flow:**
```
Event Source → Event Bus → Rule filters → Target triggered
```

**Example:**
S3 event → Event bus → Rule (file type = CSV) → Target = Glue job.

---

### 3. Default vs Custom vs Partner event buses — what's the difference?

| Feature | Default | Custom | Partner |
|---|---|---|---|
| Receives AWS service events | Yes | No | No |
| For app-specific events | Possible | Yes (preferred) | No |
| Receives SaaS provider events | No | No | Yes |
| Isolation | Shared | Logical separation | External source |

**When to use each:**
| Scenario | Bus type |
|---|---|
| Glue job state change | Default |
| Internal ETL pipeline events | Custom |
| Salesforce / Zendesk data change | Partner |

---

### 4. What is an event pattern and how does filtering work?

An event pattern is a **JSON filter** that decides which events trigger a rule.

**Example event:**
```json
{
  "source": "aws.s3",
  "detail-type": "Object Created",
  "detail": {
    "bucket": {"name": "data-bucket"},
    "object": {"key": "file.csv"}
  }
}
```

**Matching pattern:**
```json
{
  "source": ["aws.s3"],
  "detail-type": ["Object Created"],
  "detail": {
    "bucket": {
      "name": ["data-bucket"]
    }
  }
}
```

Only events from that bucket with matching type trigger the rule.

**Filter capabilities:**

| Filter type | Example |
|---|---|
| Exact match | Bucket name |
| Prefix match | Key starts with `logs/` |
| Numeric match | size > 100 MB |
| Multiple values | `["type-a", "type-b"]` |
| Anything-but | Exclude specific value |
| Exists | Field must be present |

**Data engineering use:** Trigger ETL only for specific file types or folders — not every upload.

---

### 5. EventBridge vs SNS vs SQS — how do you choose?

| Feature | EventBridge | SNS | SQS |
|---|---|---|---|
| Purpose | Event routing | Pub/sub broadcast | Message queue |
| Filtering | Advanced (JSON patterns) | Basic (filter policies) | None |
| Consumers | Many AWS services as targets | Subscribers (Lambda, email, HTTP) | Polling consumers |
| Persistence | Short | None (push) | Durable |
| Ordering | No | No | FIFO option |
| Best for | Decouple via events | Fan-out notifications | Reliable task processing |

**Decision guide:**
| Scenario | Best choice |
|---|---|
| Trigger ETL on S3 event | EventBridge |
| Send alert email | SNS |
| Process tasks reliably | SQS |
| Route events by content | EventBridge |

---

### 6. What are targets in EventBridge?

A target is the **destination service triggered when an event matches a rule**. EventBridge routes — it doesn't process data itself.

**Common targets for data engineering:**

| Target | Purpose |
|---|---|
| **Lambda** | Lightweight processing |
| **Step Functions** | Start workflows |
| **Glue Job** | Run ETL pipelines |
| **Batch Job** | Trigger batch processing |
| **ECS Task** | Run container workloads |
| **SQS** | Queue events for later processing |
| **SNS** | Send notifications |

---

### 7. How does EventBridge ensure reliable delivery?

| Mechanism | How it works |
|---|---|
| **Automatic retries** | Retries failed target invocations for up to 24 hours with exponential backoff |
| **Dead Letter Queue (DLQ)** | Events that still fail go to an SQS queue for analysis |
| **At-least-once delivery** | Duplicates possible — consumers must be idempotent |
| **Built-in durability** | Managed multi-AZ infrastructure |

**Example flow:**
Glue job target fails → EventBridge retries with backoff → still fails → event goes to DLQ → engineer inspects and replays.

---

### 8. What is the Schema Registry in EventBridge?

The Schema Registry stores the **structure (schema) of events** flowing through EventBridge.

**Why it's useful:**
| Benefit | Description |
|---|---|
| Event discovery | See event structure automatically |
| Contracts | Producers and consumers agree on format |
| Code generation | Generate code bindings for events |
| Governance | Prevent breaking changes |

**Example:** An ETL trigger event contains `{"file": "data.csv", "size": 1200, "source": "s3"}`. The schema registry ensures all consumers expect those exact fields.

---

### 9. How is security implemented in EventBridge?

| Layer | What it secures |
|---|---|
| **IAM policies** | Who can create rules, send events (`PutEvents`) |
| **Event bus resource policies** | Cross-account event sharing |
| **Target permissions** | EventBridge needs IAM permission to invoke targets |
| **Encryption** | At rest (AWS-managed) and in transit (TLS) |

**Key setup:** When you set a Lambda or Glue job as a target, EventBridge needs an IAM role or resource policy allowing it to invoke that target.

---

### 10. What is EventBridge Pipes? (Newer feature)

EventBridge Pipes is a feature for **point-to-point connections between a source and a target**, with optional filtering and enrichment in between.

**Difference from standard EventBridge:**
| Aspect | EventBridge Rules | EventBridge Pipes |
|---|---|---|
| Model | Fan-out (one event → many targets) | Point-to-point (one source → one target) |
| Enrichment | None | Built-in enrichment step (invoke Lambda/Step Functions) |
| Filtering | Event pattern | Filter pattern on source |
| Best for | Routing events broadly | Moving events between two specific systems |

**Data engineering use case:**
Pipe SQS → filter → enrich with Lambda (add metadata) → send to Kinesis. No custom glue code needed.

---

## Section B — Scenario-Based Questions

---

### Scenario 1: How do you build an event-driven data pipeline triggered by S3, orchestrated by Step Functions, through EventBridge?

**Requirement:** When a file lands in S3, validate it, run ETL, and load to warehouse — reliably.

**Architecture:**
```
S3 (file upload)
   ↓ (S3 Event Notification)
EventBridge (rule: bucket = raw-bucket, key ends with .csv)
   ↓ (target)
Step Functions (state machine)
   ↓ starts
Lambda (validate schema)
   ↓ Choice state (valid?)
Glue Job (transform) → Redshift (load)
   ↓ on failure
SNS (alert email)
```

**Why EventBridge here instead of direct S3 → Lambda:**
- EventBridge allows filtering (only .csv in specific bucket)
- One event can trigger multiple targets (validation + notification + audit log)
- Rules can be modified without touching S3 configuration
- Better cross-service routing than S3's native notifications

---

### Scenario 2: How do you handle failed event delivery?

**Layer 1 — Automatic retries:**
EventBridge retries failed target invocations for up to 24 hours with exponential backoff. Most transient failures resolve here.

**Layer 2 — DLQ:**
Configure a Dead Letter Queue (SQS) on the rule. Events that still fail after retries go to the DLQ.

**Layer 3 — Monitoring:**
- CloudWatch metrics: `FailedInvocations`, `ThrottledRules`
- Alarm on failed invocations → SNS alert

**Layer 4 — Idempotency:**
Delivery is at-least-once. Consumers must handle duplicate events safely.

**Recovery process:**
1. Fix the underlying issue (target bug, IAM, capacity)
2. Read events from DLQ
3. Re-send events to EventBridge (or directly to target)
4. Confirm consumers handle them correctly

---

### Scenario 3: How would you schedule nightly ETL jobs using EventBridge?

**EventBridge Scheduler (recommended) or Rules:**

**Using a rule with cron:**
```json
{
  "ScheduleExpression": "cron(0 2 * * ? *)",
  "State": "ENABLED",
  "Targets": [{
    "Arn": "step-function-arn",
    "Input": "{\"jobName\": \"nightly-etl\", \"date\": \"<today>\"}"
  }]
}
```

**Schedule types:**
| Type | Example | Meaning |
|---|---|---|
| Rate | `rate(1 hour)` | Every hour |
| Cron | `cron(0 2 * * ? *)` | Daily at 2 AM UTC |

**Full nightly pipeline:**
```
EventBridge Schedule (2 AM) → Step Functions → Glue ETL → Athena → SNS "complete"
```

**Benefits:**
- No servers to run cron
- Reliable scheduling
- Native integration with all AWS services

---

### Scenario 4: How do you avoid event duplication or infinite loops?

**Problem:** An event triggers a target that produces the same event type, triggering the rule again — a loop.

**Fixes:**

| Fix | How |
|---|---|
| Idempotent consumers | Use unique event IDs, skip already-processed |
| Filter out own events | Pattern excludes events your service emits |
| Add metadata flag | Include `"processedBy": "service-A"` — rules ignore it |
| Design non-circular flows | Target should never emit the same event type back to the bus |

**Example of a loop to avoid:**
```
Rule A: on "order_created" → Lambda A
Lambda A: updates order → emits "order_updated" to bus
Rule B: on "order_updated" → Lambda A again → emits again → infinite loop
```
Fix: Lambda A should NOT re-emit what it just processed, or Rule B should filter out events from Lambda A.

---

### Scenario 5: When should you NOT use EventBridge?

| Situation | Better alternative |
|---|---|
| Need guaranteed message processing | SQS |
| Need strict ordering | SQS FIFO |
| High-throughput data streaming | Kinesis / MSK |
| Simple notification broadcast | SNS |
| Heavy data processing | Glue / EMR / Batch |
| Request/response (synchronous) | API Gateway + Lambda |

**Core rule:** EventBridge routes events. It is not a queue, not a stream, and not a data processor.

---

## Quick Reference — EventBridge Cheat Sheet

| Question | Answer |
|---|---|
| Core components | Event bus, Rule, Target |
| Default bus vs custom | Default = AWS service events; custom = app events |
| Event pattern | JSON filter matching event fields |
| Retry duration | Up to 24 hours, exponential backoff |
| Delivery guarantee | At-least-once (consumers must be idempotent) |
| DLQ | SQS queue for events that fail after retries |
| Scheduling | Rate or cron expressions |
| Schema Registry | Stores event structure; code generation |
| EventBridge Pipes | Point-to-point with enrichment |
| vs SNS | EventBridge = smart routing; SNS = broadcast |
| vs SQS | EventBridge = event routing; SQS = durable work queue |
| Cross-account events | Event bus resource policies |
