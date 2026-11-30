# Phase 2.3 — Amazon SNS Interview Questions

---

## Section A — Core Concepts

---

### 1. What is Amazon SNS and where is it used in system architecture?

Amazon SNS (Simple Notification Service) is a **pub/sub messaging service** that lets one system send a message to many subscribers at the same time.

**How it works:**
```
Publisher → SNS Topic → Subscriber 1
                      → Subscriber 2
                      → Subscriber 3
```

A system sends a message to a **Topic**, and SNS automatically delivers it to **all subscribers**.

**Why we use it:**

| Reason | Meaning |
|---|---|
| **Decoupling** | Systems don't call each other directly |
| **Fan-out** | One message reaches many systems |
| **Scalable** | Handles millions of messages |
| **Event-driven** | Subscribers react automatically |

**Example:**
When an order is created in e-commerce:
- Order Service publishes event to SNS topic
- SNS delivers it to: Billing system, Inventory system, Email service
- Order Service doesn't know or care who the subscribers are

---

### 2. How do topics, publishers, and subscribers work?

| Component | Role | Analogy |
|---|---|---|
| **Topic** | Central communication channel | Radio station |
| **Publisher** | Sends messages TO the topic | Radio host |
| **Subscriber** | Receives messages FROM the topic | Listeners |

**Message flow:**
1. Publisher sends message to topic
2. SNS receives it
3. SNS **pushes** to all subscribers simultaneously
4. Each subscriber processes independently

**Supported subscriber types:**
- SQS queue
- Lambda function
- HTTP/HTTPS endpoint
- Email / SMS
- Mobile push

**Key idea:** The publisher does NOT know who will receive the message. SNS handles all delivery.

---

### 3. What subscription protocols are supported and when do you use each?

| Protocol | Connects to | When to use |
|---|---|---|
| **SQS** | SQS Queue | Reliable processing, buffering, decoupled microservices |
| **Lambda** | Lambda function | Real-time serverless processing |
| **HTTP/HTTPS** | Web endpoint | External systems, webhooks, third-party APIs |
| **Email** | Email address | Human notifications, alerts, reports |
| **SMS** | Phone numbers | Urgent alerts requiring instant attention |
| **Mobile Push** | Mobile apps | App notifications to users |

**Choosing by scenario:**
| Scenario | Best protocol |
|---|---|
| Microservice needs durable event processing | SNS → SQS |
| Trigger code on event | SNS → Lambda |
| Notify external webhook | SNS → HTTPS |
| Alert ops team | SNS → Email/SMS |
| Push notification to app users | SNS → Mobile Push |

---

### 4. How does message filtering work in SNS?

Filtering delivers messages **only to subscribers whose filter policy matches** the message attributes — instead of every subscriber receiving everything.

**How it works:**

1. Publisher sends message with **attributes** (key-value metadata):
```
event_type = "order_created"
region = "us-east-1"
amount = 500
```

2. Each subscription has a **filter policy**:
```json
// Billing Service policy
{"event_type": ["order_created"]}

// US Region Service policy
{"region": ["us-east-1"]}
```

3. SNS compares attributes with each subscriber's policy
4. Delivers only if it matches

**Supported matching rules:**
| Rule | Example |
|---|---|
| Exact | `"event_type": ["order_created"]` |
| Anything-but | `"region": [{"anything-but": "eu-west-1"}]` |
| Numeric | `"amount": [{"numeric": [">", 100]}]` |
| Prefix | `"userId": [{"prefix": "admin"}]` |
| Exists | `"debug": [{"exists": true}]` |

**Key points:**
- Filtering happens at subscription level
- Uses message **attributes**, not body
- Reduces unnecessary processing at each subscriber

---

### 5. How does SNS ensure message delivery?

SNS provides **at-least-once delivery** — a message may be delivered more than once, but SNS tries hard not to lose it.

**Retry behavior by protocol:**

| Protocol | How retries work |
|---|---|
| HTTP/HTTPS | Expects HTTP 200; retries with backoff for up to hours |
| SQS | Push to SQS; once accepted, reliability is SQS's job |
| Lambda | Invokes async; follows Lambda retry behavior |
| Email/SMS | Depends on external email/telecom systems |

**Additional reliability:**
- **Dead Letter Queue (DLQ):** failed messages go to an SQS queue after retries exhausted
- **Delivery status logging:** monitor failures per subscription
- **Redundant infrastructure:** multi-AZ message storage

**Design implication:** Because duplicates are possible, subscribers must implement **idempotency**.

---

### 6. What is SNS FIFO and how is it different from Standard?

| Feature | Standard | FIFO |
|---|---|---|
| Delivery | At-least-once (duplicates possible) | Exactly-once (within dedup window) |
| Ordering | No guarantee | Strict per Message Group |
| Throughput | Very high | Lower (ordering overhead) |
| Deduplication | None | Deduplication ID or content-based |
| Compatible subscribers | All | Mainly SQS FIFO |

**When to use FIFO:**
- Payment processing
- Inventory updates
- Order status transitions
- Any business logic where sequence matters

**When NOT to use FIFO:**
- High-throughput broadcast
- Order doesn't matter
- Need multiple protocol types

---

### 7. How is SNS secured?

| Layer | Mechanism |
|---|---|
| **IAM policies** | Who can publish to or subscribe to topics |
| **Topic policies** | Resource-level control (cross-account publish/subscribe) |
| **KMS encryption** | At rest for messages in the topic |
| **TLS** | Encryption in transit |
| **Message signing** | Validate HTTP endpoint subscribers (signature verification) |

---

## Section B — Scenario-Based Questions

---

### Scenario 1: How would you design a fan-out architecture using SNS?

**Requirement:** When a new customer is created, billing, inventory, email, and analytics systems must all be notified.

**Design:**

```
Customer Service (publisher)
   ↓ publishes event
SNS Topic: customer-created
   ↓ fan-out
   ├── SQS Queue → Billing worker
   ├── SQS Queue → Inventory worker
   ├── Lambda → Sends welcome email
   └── SQS Queue → Analytics pipeline
```

**Why use SQS between SNS and workers:**
- Each worker gets its OWN durable queue
- If billing is down, its messages wait in its queue (no data loss)
- Workers process at their own rate
- Individual retries and DLQ per worker

**Adding a new system later:**
Just subscribe a new SQS queue to the topic. No changes to the publisher or existing subscribers.

---

### Scenario 2: Failed message deliveries — how do you handle them?

**SNS retry and DLQ flow:**

1. SNS attempts delivery to subscriber
2. Delivery fails → automatic retry with backoff
3. Retries exhausted → message sent to **subscription's DLQ**
4. Message does NOT get lost

**Setting up the DLQ:**
- Create an SQS queue to serve as DLQ
- Attach it to the SNS subscription's Redrive policy
- Dead letter messages wait there for analysis

**Recovery workflow:**
1. Inspect DLQ — understand the failure reason
2. Fix the subscriber (bug, capacity, endpoint)
3. Re-drive the messages back to SNS or directly to the subscriber

**Monitoring:**
- SNS `NumberOfNotificationsFailed` metric
- Alarm → SNS email to on-call team

---

### Scenario 3: How do you prevent duplicate message processing in subscribers?

**Root cause:** SNS (and SQS downstream) deliver at-least-once — duplicates are expected.

**Idempotency strategies:**

| Strategy | How |
|---|---|
| **Unique message ID check** | Store processed message IDs in DynamoDB/Redis; skip duplicates |
| **Upserts instead of inserts** | `INSERT ... ON CONFLICT DO UPDATE` — safe to run twice |
| **Dedup window** | Track recent IDs for N minutes |
| **Business key check** | Check if order_id already exists before creating |

**Example:**
```python
def process_message(message):
    msg_id = message['MessageId']

    # Check if already processed
    if db.exists(f"processed:{msg_id}"):
        return  # Duplicate — skip

    # Process
    create_order(message)

    # Record as processed
    db.set(f"processed:{msg_id}", "1", ttl=86400)
```

---

### Scenario 4: SNS vs SQS vs EventBridge — how do you decide?

| Service | Use when | Analogy |
|---|---|---|
| **SNS** | One message → many systems | Megaphone (broadcast) |
| **SQS** | One consumer group processes tasks reliably | Line at a counter |
| **EventBridge** | Route events by content/rules | Intelligent switchboard |

**Common patterns:**
| Requirement | Choice |
|---|---|
| Notify multiple teams about an event | SNS |
| Background job processing | SQS |
| Trigger ETL based on event content | EventBridge |
| Alert email when job fails | SNS |
| Decouple producer from single consumer | SQS |

---

### Scenario 5: When should you NOT use SNS?

| Situation | Better alternative |
|---|---|
| Only one consumer needs the message | SQS |
| Need strict message ordering | SNS FIFO + SQS FIFO |
| Need message replay later | SQS / Kinesis |
| Complex routing rules | EventBridge |
| Streaming data pipelines | Kinesis / MSK |
| Long-running workflows | Step Functions |

**Rule:** SNS is for simple broadcast. Not a queue, not a stream, not a workflow engine.

---

## Quick Reference — SNS Cheat Sheet

| Question | Answer |
|---|---|
| Model | Publish/Subscribe |
| Central channel | Topic |
| Delivery style | Push (SNS delivers to subscribers) |
| Delivery guarantee | At-least-once |
| Ordering | Only in FIFO topics (per message group) |
| Filtering mechanism | Subscription filter policies on message attributes |
| Protocol for reliability | SNS → SQS |
| DLQ | SQS queue attached to subscription |
| Encryption | KMS at rest, TLS in transit |
| Deduplication | Only in FIFO (5-min window, dedup ID) |
| Max message size | 256 KB |
