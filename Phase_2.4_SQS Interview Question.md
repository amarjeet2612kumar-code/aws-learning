# Phase 2.4 — Amazon SQS Interview Questions

---

## Section A — Core Concepts

---

### 1. What is Amazon SQS and what problem does it solve?

Amazon SQS (Simple Queue Service) is a **fully managed message queue** that lets systems send, store, and receive messages asynchronously.

**Core problem it solves:** Tight coupling between services.

Without SQS:
- Service A calls Service B directly
- If B is slow or down, A fails too
- Traffic spikes in A overwhelm B

With SQS:
- A writes messages to a queue
- B reads messages at its own pace
- A and B operate independently

**What it enables:**

| Problem | How SQS helps |
|---|---|
| Service dependency | Decouples producers and consumers |
| Traffic spikes | Queue buffers messages |
| Failures | Messages wait safely until consumer recovers |
| Scaling | Consumers scale independently of producers |

**Simple example:**
Order service places message in SQS → Payment service processes it later. Order doesn't wait for payment to complete.

---

### 2. Standard Queue vs FIFO Queue — what is the difference?

| Feature | Standard | FIFO |
|---|---|---|
| Delivery | At-least-once (duplicates possible) | Exactly-once (within dedup window) |
| Ordering | Best effort (no guarantee) | Strict per message group |
| Throughput | Unlimited | 300 TPS (3,000 with batching) |
| Deduplication | No built-in | Yes (5-minute window) |
| Message Groups | Not supported | Required (MessageGroupId) |
| Use case | High-throughput, order-independent | Order-sensitive, transactional |

**When to use:**
- Standard → logs, analytics events, background jobs
- FIFO → payments, inventory updates, order status changes

---

### 3. What is at-least-once delivery?

**At-least-once** means every message is delivered **at least one time** — but could be delivered more than once.

**Why duplicates happen:**
- Consumer starts processing → visibility timeout expires before finishing → SQS re-delivers
- Consumer crashes after processing but before deleting message
- Network blip causes re-delivery

**What it means for design:**
Consumers must be **idempotent** — processing the same message twice produces the same result.

**Memory line:** At-least-once = "You'll get it, possibly more than once."

---

### 4. What is visibility timeout and why does it matter?

Visibility timeout is the time period during which a message is **hidden from other consumers** after one consumer receives it.

**How it works:**
1. Consumer receives message
2. Message becomes invisible to others for the timeout period
3. Consumer processes it
4. Consumer deletes message → permanent removal
5. If consumer does NOT delete before timeout → message becomes visible again → redelivered

**Why it matters:**

| Setting | Consequence |
|---|---|
| Too short | Message reappears while still being processed → duplicates |
| Too long | If consumer crashes, long delay before retry |
| Just right | Consumer has enough time + reasonable retry on failure |

**Best practice:**
- Set visibility timeout = 6 × Lambda function timeout
- For long-running jobs, extend visibility programmatically using `ChangeMessageVisibility`

---

### 5. What is a Dead Letter Queue (DLQ) and why do you use it?

A DLQ is a **separate SQS queue where messages go after failing too many times**.

**How it works:**
1. Message received by consumer
2. Processing fails
3. Message returns to queue (visibility timeout)
4. This repeats
5. After `maxReceiveCount` attempts → message automatically moved to DLQ

**Why it's critical:**

| Without DLQ | With DLQ |
|---|---|
| Bad message retries forever | Bad message isolated after N attempts |
| Blocks other messages | Main queue flows normally |
| Hard to investigate | DLQ stores failed messages for analysis |
| No alerting | Can alarm on DLQ depth |

**Configure `maxReceiveCount`:**
- 3–5 attempts: enough for transient failures, not so many you get stuck
- DLQ retention: 14 days (time to investigate and fix)

---

### 6. What is long polling and how does it improve efficiency?

**Short polling (default):** Consumer asks SQS for messages. If queue is empty → SQS immediately returns empty response. Many wasted API calls.

**Long polling:** Consumer asks for messages. If queue is empty → SQS waits up to 20 seconds for a message to arrive before responding.

**Benefits:**
- Fewer empty responses → lower costs
- Faster delivery (message returned as soon as it arrives)
- Fewer API calls (reduces SQS request charges)

**How to enable:**
```python
response = sqs.receive_message(
    QueueUrl=queue_url,
    WaitTimeSeconds=20  # Enable long polling
)
```

**Always use long polling.** There is almost no reason to use short polling.

---

### 7. Standard queue vs FIFO — how does ordering work?

**Standard queue:**
- Best effort ordering → NOT guaranteed
- Messages may arrive out of order
- Designed for high throughput, not sequence

**FIFO queue:**
- Strict ordering within a **MessageGroupId**
- Messages with the same group ID are processed one at a time, in order
- Different group IDs can process in parallel

**Example:**
```
Order #101 → GroupId: order-101
Order #102 → GroupId: order-102
```
- Steps for order-101 process in sequence (create → verify → charge)
- Steps for order-102 process in parallel with order-101
- Each order's steps never interleave

---

### 8. What is message deduplication in FIFO queues?

Deduplication prevents the same message from being processed twice.

**How it works:**
Every message gets a **DeduplicationId**. SQS ignores messages with the same ID sent within a **5-minute window**.

**Two methods:**
| Method | How |
|---|---|
| Explicit ID | You provide a unique string with each message |
| Content-based | SQS generates ID from message body hash |

**When you need it:**
- Payment processing (can't charge twice)
- Order creation (can't create duplicate orders)
- Database inserts that aren't idempotent

---

### 9. What is a delay queue?

A delay queue makes messages **invisible for a configured delay period** before they can be received.

- Range: 0 to 15 minutes
- Can be set at queue level (applies to all messages) or per message

**Use cases:**
- Retry after failure with delay (don't retry immediately)
- Scheduled job execution
- Order cancellation window (allow time before actually processing cancellation)
- Rate limiting (space out job execution)

**Key difference:**
- **Delay queue** = hide message BEFORE first processing
- **Visibility timeout** = hide message AFTER a consumer receives it

---

### 10. How does SQS handle high availability and durability?

| Mechanism | How |
|---|---|
| **Multi-AZ replication** | Messages stored across multiple AZs automatically |
| **Distributed architecture** | No single server → no single point of failure |
| **At-least-once delivery** | Messages retried until processed or retained until expiry |
| **Message retention** | Up to 14 days (configurable) |
| **Auto-scaling** | SQS handles any traffic volume automatically |

---

### 11. Key CloudWatch metrics to monitor SQS

| Metric | What it tells you |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting to be processed (backlog size) |
| `ApproximateNumberOfMessagesNotVisible` | Messages being processed (in-flight) |
| `ApproximateAgeOfOldestMessage` | How long the oldest message has been waiting |
| `NumberOfMessagesSent` | Producer throughput |
| `NumberOfMessagesDeleted` | Successfully processed messages |

**Alarms to set:**
- `ApproximateNumberOfMessagesVisible` > threshold → scale out consumers
- `ApproximateAgeOfOldestMessage` > 5 minutes → consumers are struggling

---

## Section B — Scenario-Based Questions

---

### Scenario 1: Application is processing the same message multiple times. How do you fix it?

**Root cause:** SQS is at-least-once delivery. Consumer processes but doesn't delete before visibility timeout, or processes and visibility expires.

**Step 1 — Check visibility timeout**
Is the timeout long enough for processing to complete?
```python
# Lambda auto-extends, but custom consumers must extend manually for long jobs
sqs.change_message_visibility(
    QueueUrl=queue_url,
    ReceiptHandle=receipt_handle,
    VisibilityTimeout=300  # Extend by 5 more minutes
)
```

**Step 2 — Ensure delete after success**
```python
# Manual consumer MUST delete after processing
sqs.delete_message(QueueUrl=queue_url, ReceiptHandle=receipt_handle)
# Lambda does this automatically
```

**Step 3 — Implement idempotency**
```python
def process(message):
    order_id = message['order_id']
    # Check before processing
    if db.exists(f"processed:{order_id}"):
        return  # Skip duplicate
    # Process
    create_order(order_id)
    # Mark as done
    db.set(f"processed:{order_id}", "done")
```

**Step 4 — Use FIFO queue with deduplication**
If duplicates are truly unacceptable, switch to FIFO with `ContentBasedDeduplication = true`.

---

### Scenario 2: Queue size keeps growing and consumers can't keep up. What do you do?

**Diagnosis:**
- `ApproximateNumberOfMessagesVisible` trending upward
- `ApproximateAgeOfOldestMessage` increasing

**Root cause:** Message production rate > consumption rate.

**Solutions:**

| Action | Effect |
|---|---|
| **Scale consumers** (more EC2/Lambda concurrency) | Most direct fix |
| **Increase Lambda batch size** | Process 10 messages per invoke instead of 1 |
| **Optimize consumer code** | Reduce processing time per message |
| **Reduce producer rate** | If possible, slow down producer |
| **Split into multiple queues** | Separate high-priority from normal traffic |
| **Use FIFO concurrency** | Multiple message groups process in parallel |

**Auto-scaling with CloudWatch:**
- Alarm: `ApproximateNumberOfMessagesVisible > 500` → trigger ASG to add consumer EC2 instances
- Scale down when queue empties

**Temporary overflow:**
Queue buffers up to 14 days. Consumer will catch up after scaling.

---

### Scenario 3: Some messages always fail. How do you design a solution?

**These are "poison messages"** — bad data, corrupt format, or logic your consumer can't handle.

**Design:**

1. Configure DLQ with `maxReceiveCount = 5`
2. Failed message attempts 5 times → moves to DLQ
3. Set CloudWatch alarm on DLQ depth
4. Alert ops team when DLQ receives messages
5. Developer inspects DLQ → identifies root cause
6. Fix consumer code or data issue
7. Re-drive messages back to source queue

**What NOT to do:**
- Don't set `maxReceiveCount` to 100+ — poison messages block the queue for too long
- Don't ignore DLQ alarms — they indicate real bugs

**Code for safe re-drive:**
```python
# Read from DLQ and re-send to source queue
messages = read_from_dlq()
for msg in messages:
    if is_safe_to_retry(msg):
        sqs.send_message(QueueUrl=source_queue_url, MessageBody=msg['Body'])
```

---

### Scenario 4: You need to process transactions in strict order. How do you design this?

**Use SQS FIFO:**

```python
sqs.send_message(
    QueueUrl='https://sqs.us-east-1.amazonaws.com/account/payments.fifo',
    MessageBody=json.dumps(transaction),
    MessageGroupId=f"account-{account_id}",         # All steps for same account ordered
    MessageDeduplicationId=str(uuid.uuid4())         # Unique ID for deduplication
)
```

**Result:**
- All transactions for `account-123` process in exact send order
- Transactions for `account-456` process in parallel with `account-123`
- No duplicate charges (deduplication ID)

**Throughput note:** FIFO supports 300 TPS or 3,000 TPS with batching. If you need more, partition across multiple FIFO queues.

---

### Scenario 5: Lambda triggered by SQS is failing frequently. How do you troubleshoot?

**Step 1 — Check CloudWatch Logs**
Lambda auto-sends STDOUT/STDERR to CloudWatch. Find the error:
```
# Common errors
PermissionError: S3 access denied
TimeoutError: Connection to RDS timed out
JSONDecodeError: Invalid message format
```

**Step 2 — Check batch failure behavior**
If ANY message in a batch fails, the whole batch returns to queue.
Use partial batch response to retry only the failed messages:
```python
def handler(event, context):
    failures = []
    for record in event['Records']:
        try:
            process(record)
        except Exception:
            failures.append({'itemIdentifier': record['messageId']})
    return {'batchItemFailures': failures}
```

**Step 3 — Check configuration**

| Setting | What to verify |
|---|---|
| Visibility timeout | Must be > Lambda function timeout × 6 |
| Lambda timeout | Long enough for processing + retries |
| Memory | Enough for the workload |
| IAM permissions | Lambda role can read SQS and call downstream services |
| Batch size | Smaller batch → fewer messages lost per failure |

**Step 4 — Check DLQ**
If messages pile up in DLQ, it confirms repeated failures. Inspect a sample to understand the pattern.

---

### Scenario 6: How would you safely reprocess messages from the DLQ?

**Before reprocessing:**
1. Find out WHY messages failed (check logs, error messages)
2. Fix the issue (bug fix, config change, data cleanup)
3. Test the fix on a sample message
4. Verify consumer is idempotent (safe to process twice)

**Reprocess options:**

| Method | When to use |
|---|---|
| AWS Console "Redrive" (SQS Redrive Feature) | Easiest; built into console |
| Move messages manually via script | Need filtering or transformation |
| AWS Lambda reading DLQ + republishing | Complex re-drive logic |

**Using AWS Console Redrive:**
1. Go to SQS → Dead Letter Queue
2. Click "Start DLQ Redrive"
3. Choose source queue
4. Monitor processing

**Always monitor after reprocessing** — if same messages fail again, the fix wasn't complete.

---

### Scenario 7: Design retry logic using SQS + DLQ

**Best practice design:**

```
Producer → SQS Queue (maxReceiveCount=5) → DLQ
Consumer reads message → processes → deletes
                      → fails → visibility timeout → retry
                      → fails 5 times → DLQ
```

**Configuration:**
| Setting | Recommended value |
|---|---|
| `maxReceiveCount` | 3–5 |
| Visibility timeout | 6 × processing time |
| DLQ retention | 14 days |
| DLQ alarm | > 0 messages → alert |

**Consumer retry logic:**
```python
def handler(event, context):
    for record in event['Records']:
        receive_count = int(record['attributes']['ApproximateReceiveCount'])
        try:
            process(record)
        except TransientError:
            # Don't delete → SQS will retry after visibility timeout
            raise
        except PermanentError:
            # Log and DON'T raise → message deleted (don't retry)
            log_error(record)
            # This prevents infinite retries of truly bad messages
```

---

## Quick Reference — SQS Cheat Sheet

| Question | Answer |
|---|---|
| Queue types | Standard (high throughput) and FIFO (ordered) |
| Delivery guarantee | At-least-once (Standard), Exactly-once (FIFO) |
| Visibility timeout purpose | Prevents duplicate processing during active processing |
| DLQ purpose | Isolate poison messages after maxReceiveCount failures |
| Long polling benefit | Fewer empty responses, lower cost, faster delivery |
| Message max size | 256 KB |
| Message max retention | 14 days |
| Delay queue range | 0–15 minutes |
| Ordering mechanism | MessageGroupId in FIFO |
| Deduplication in FIFO | DeduplicationId (5-min window) |
| Who deletes message | Your consumer (manual) or Lambda (automatic) |
| Monitor backlog | ApproximateNumberOfMessagesVisible |
| Monitor processing delay | ApproximateAgeOfOldestMessage |
| Partial batch failures (Lambda) | Return batchItemFailures list |
| Auto-scale consumers | CloudWatch alarm on queue depth → ASG |
