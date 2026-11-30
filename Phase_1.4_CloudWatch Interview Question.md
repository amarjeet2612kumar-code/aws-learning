# Phase 1.4 — Amazon CloudWatch Interview Questions

---

## Section A — Core Concepts (Must Know)

---

### 1. What is Amazon CloudWatch and what problems does it solve?

CloudWatch is AWS's **monitoring and observability service**. It collects metrics, logs, and events from AWS services and your applications — all in one place.

**What problems it solves:**
- You need to know when something breaks before users do
- You need to find out why a job failed (root cause analysis)
- You need to automatically react to system state (trigger scaling, alerts, automation)

**Three core pillars:**
| Pillar | What it stores | Use |
|---|---|---|
| **Metrics** | Numeric time-series data | Monitor CPU, queue size, error rates |
| **Logs** | Text records from applications | Debug failures, trace events |
| **Events/Alarms** | State changes and threshold alerts | Trigger auto-scaling, send notifications |

**Data engineering use cases:**
- Monitor Glue job duration to detect slow pipelines
- Alert when Kinesis consumer lag exceeds a threshold
- Track Lambda error rate on event-driven ETL
- Watch SQS queue size to detect consumer backlog
- Detect when EMR cluster has unhealthy nodes

---

### 2. What is the difference between Metrics and Logs?

| Feature | Metrics | Logs |
|---|---|---|
| Data type | Numbers (time-series) | Text records |
| Purpose | Show what is happening | Show why it happened |
| Example | CPU = 85% | "ERROR: S3 connection timeout at 03:12 AM" |
| Storage | Aggregated, compressed | Full text, larger |
| Alerting | Easy threshold-based alarms | Needs log queries or metric filters |
| Retention | 15 months (varies by resolution) | Custom (you set days/weeks/years) |

**Simple rule:**
> Metrics tell you something is wrong. Logs tell you why.

**When to use each:**
- Metric alarm → "CPU > 80% for 5 min → scale out"
- Log analysis → "Find all Lambda errors that contain 'timeout' in the last hour"

---

### 3. How do CloudWatch Alarms work?

An alarm watches a metric and **takes action when the metric crosses a threshold**.

**Alarm states:**
| State | Meaning |
|---|---|
| **OK** | Metric is within normal range |
| **ALARM** | Threshold breached |
| **INSUFFICIENT_DATA** | Not enough data points to evaluate |

**How to configure:**
1. Choose a metric (e.g., EC2 CPUUtilization)
2. Set threshold (e.g., > 80%)
3. Set evaluation period (e.g., 5 consecutive data points = 5 minutes)
4. Choose action — SNS notification, Auto Scaling, Lambda, EC2 stop/terminate

**Best practice — avoid false alarms:**
- Don't trigger on a single spike; require sustained breach
- Example: "CPUUtilization > 80% for 3 out of 5 consecutive 1-minute periods"

**Common data engineering alarms:**
| What to watch | Metric | Threshold |
|---|---|---|
| Kinesis consumer lag | `GetRecords.IteratorAgeMilliseconds` | > 5 minutes |
| SQS backlog | `ApproximateNumberOfMessagesVisible` | > 1,000 |
| Lambda failures | `Errors` | > 0 |
| Glue job duration | `glue.driver.jvm.heap.used` or custom | Per job baseline |
| EMR unhealthy nodes | `CoreNodesRunning` drop | Below expected |

---

### 4. What are Dimensions in CloudWatch metrics?

A dimension is a **label that identifies which resource a metric belongs to**.

Without dimensions, you'd have one number for "CPU across all EC2 instances" — meaningless. Dimensions tell you *which* instance.

**Example:**
Metric: `CPUUtilization`
- With dimension `InstanceId = i-0abc123` → CPU for server A
- With dimension `InstanceId = i-0def456` → CPU for server B

**Data engineering example:**
Metric: `NumberOfMessagesVisible` (SQS)
- With dimension `QueueName = orders-queue` → backlog for orders queue
- With dimension `QueueName = payments-queue` → backlog for payments queue

**Memory line:**
> Metric = WHAT. Dimension = FROM WHERE.

---

### 5. What is CloudWatch Logs and how do you collect application logs from EC2?

CloudWatch Logs stores log data from AWS services and your applications.

**To collect logs from EC2:**
1. Install the **CloudWatch Agent** on the EC2 instance
2. Configure the agent with a JSON config file specifying which log files to collect
3. Assign an IAM role to EC2 with `logs:PutLogEvents` permission
4. Logs stream to CloudWatch Logs automatically

**Example agent config (simplified):**
```json
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/airflow/scheduler.log",
            "log_group_name": "/ec2/airflow/scheduler",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
```

**What automatically sends logs to CloudWatch (no agent needed):**
- Lambda
- Glue jobs
- ECS containers
- API Gateway
- RDS (slow query logs, error logs)

---

### 6. What is CloudWatch Logs Insights and when do you use it?

Logs Insights is a **query engine for CloudWatch Logs** — think of it as SQL for your log data.

**When to use it:**
- Find all errors in a Glue job run
- Count how many Lambda invocations failed in the last hour
- Find the slowest ETL steps in a pipeline
- Identify which records caused failures

**Example query — find Lambda errors:**
```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 50
```

**Example query — count errors by type:**
```sql
filter @message like /Exception/
| stats count(*) as error_count by bin(5m)
```

**Why it's useful for data engineers:**
- Glue and EMR logs land in CloudWatch — Logs Insights lets you search across job runs quickly
- Much faster than downloading and grep-ing log files

---

### 7. What are CloudWatch Dashboards?

A dashboard is a **single screen showing multiple metrics and logs** from across your AWS services.

**Typical data engineering dashboard might show:**
- Kinesis `GetRecords.IteratorAgeMilliseconds` (consumer lag)
- SQS `ApproximateNumberOfMessagesVisible` (queue backlog)
- Lambda `Errors` and `Duration`
- Glue job status
- EMR cluster health

**Why they matter:**
- Gives your team a single pane of glass for pipeline health
- Spot issues before they become outages
- Useful during on-call and incident response

---

### 8. How can CloudWatch trigger Auto Scaling?

CloudWatch alarms can directly trigger Auto Scaling actions.

**Flow:**
```
Metric → CloudWatch Alarm → Scaling Policy → ASG launches/terminates instances
```

**Example:**
- Metric: SQS `ApproximateNumberOfMessagesVisible`
- Alarm: Queue depth > 500 messages
- Action: Add 2 EC2 worker instances to Auto Scaling Group

**Types of scaling policies:**
| Policy | How it works |
|---|---|
| Target Tracking | Keep metric at target value (e.g., 60% CPU) |
| Step Scaling | Add/remove N instances per threshold crossed |
| Scheduled Scaling | Pre-scale before known high-load periods |

**Data engineering use case:**
Scale Kinesis consumers based on `IteratorAgeMilliseconds` — when lag grows, add more consumer instances.

---

### 9. How do you detect application errors from logs?

**Approach: Metric Filters → Alarms**

A metric filter scans log data for patterns and converts matches into a CloudWatch metric. You can then alarm on that metric.

**Steps:**
1. Create a Metric Filter on a log group
2. Define pattern: `ERROR` or `Exception` or `connection refused`
3. Metric Filter increments a counter each time it matches
4. Create a CloudWatch Alarm on that counter metric
5. Alarm triggers SNS notification

**Data engineering example:**
Glue job logs land in CloudWatch. You create a metric filter for `Exception`, alarm when count > 0, and get an SNS email when any Glue job throws an exception.

---

### 10. How do you set log retention policies and reduce CloudWatch costs?

**Setting retention:**
1. CloudWatch → Log Groups → Select group
2. Actions → Edit Retention → Choose (1 day to never expire)
3. After expiry, logs are automatically deleted

**Cost reduction strategies:**

| Strategy | Benefit |
|---|---|
| Set short retention for debug/verbose logs | Avoid paying to store logs you'll never use |
| Use lower log level in production | Avoid DEBUG logs in production |
| Filter at source | Only send important events to CloudWatch |
| Ship old logs to S3 (via subscriptions) | S3 is 10x cheaper than CloudWatch Logs storage |
| Use log sampling | For high-volume services, log 10% of requests |
| Delete unused log groups | Old pipelines leave orphaned log groups |

**Rule of thumb:**
- Application errors: Keep 90 days
- Audit/compliance logs: Keep 1–7 years (use S3 for cost)
- Debug logs: Keep 7–14 days

---

### 11. What is the difference between CloudWatch Alarms and EventBridge Rules?

| Feature | CloudWatch Alarm | EventBridge Rule |
|---|---|---|
| Triggers based on | Metric threshold (numbers) | Events (state changes, API calls) |
| Data type | Numeric time-series | JSON events |
| Example trigger | CPU > 80% | EC2 instance stopped |
| Use case | Performance alerting, auto-scaling | Automation, service integration |
| Filtering | Threshold and math expressions | JSON pattern matching |

**Simple rule:**
> CloudWatch Alarm = react to numbers. EventBridge = react to events.

**Combined use:**
CloudWatch Alarm → SNS → EventBridge → triggers downstream automation.

---

### 12. How do you centralize logs from multiple AWS accounts?

**Pattern: Central Logging Account**

1. Create a dedicated "logging" AWS account
2. In each source account: configure log subscriptions to Kinesis or cross-account log delivery
3. Use Kinesis Data Firehose to deliver all logs to S3 in the central account
4. Use IAM resource-based policies to allow cross-account log delivery

**Architecture:**
```
Account A → CloudWatch Logs → Subscription Filter → Kinesis Firehose → S3 (Central Account)
Account B → CloudWatch Logs → Subscription Filter → Kinesis Firehose ↗
Account C → CloudWatch Logs → Subscription Filter → Kinesis Firehose ↗
```

**Benefits:**
- Single place to query all pipeline logs across accounts
- Security team has one place to look
- Cost-efficient (S3 cheaper than CloudWatch Logs for long-term)

---

## Section B — Scenario-Based Questions

---

### Scenario 1: A Glue job is running much longer than expected. How do you investigate using CloudWatch?

**Step 1 — Check the job run status**
AWS Glue Console → Jobs → Job Runs → check run time vs historical average.

**Step 2 — Inspect CloudWatch Logs**
Glue auto-sends logs to CloudWatch in `/aws-glue/jobs/output` and `/aws-glue/jobs/error` log groups.

Go to Logs Insights, run:
```sql
fields @timestamp, @message
| filter @logStream like /job-run-id/
| sort @timestamp asc
| limit 200
```

Look for:
- Stage stalls (long time between log entries)
- Shuffle spill to disk
- OOM (OutOfMemoryError) in executor logs
- S3 throttling (`SlowDown: Please reduce your request rate`)

**Step 3 — Check DPU metrics**
CloudWatch → Metrics → Glue:
- `glue.driver.jvm.heap.used` — if near max, increase DPUs
- `glue.ALL.jvm.heap.used` — executor memory pressure
- `glue.driver.aggregate.shuffleLocalBytesRead` — large shuffles slow jobs

**Step 4 — Set a baseline alarm**
If a job normally completes in 20 minutes, set an alarm:
- Metric: Glue job run duration (custom metric via Lambda polling)
- Alarm: If job still running after 45 minutes → SNS alert

---

### Scenario 2: Your alarm fires constantly (too many false positives). How do you fix it?

**Root cause:** Alarm is too sensitive — triggering on normal short-lived spikes.

**Fixes:**

| Fix | How |
|---|---|
| Increase evaluation period | Instead of 1 minute, require breach for 5 consecutive minutes |
| Use "M of N" data points | "Alert if 4 out of 5 periods are in breach" |
| Raise threshold | Maybe 80% CPU is normal; alarm at 90% |
| Use anomaly detection | Let CloudWatch learn normal behavior; alert only on unusual deviations |
| Composite alarm | Only alert when BOTH CPU > 80% AND disk I/O is high |

**Example — better alarm config:**
Instead of: "CPUUtilization > 80% for 1 minute" (fires on any spike)
Use: "CPUUtilization > 80% for 3 consecutive 5-minute periods" (requires sustained high load)

---

### Scenario 3: How do you monitor a Kinesis Data Streams pipeline end-to-end using CloudWatch?

**Key metrics to track:**

| Layer | Metric | What it tells you |
|---|---|---|
| Producer | `PutRecords.Success` | Records are being written |
| Producer | `WriteProvisionedThroughputExceeded` | Shard is overloaded |
| Stream | `IncomingRecords` | Volume of incoming data |
| Consumer | `GetRecords.IteratorAgeMilliseconds` | Consumer lag (critical) |
| Consumer | `ReadProvisionedThroughputExceeded` | Consumer reading too fast |

**Alarm to set:**
`GetRecords.IteratorAgeMilliseconds > 300000` (5 minutes of lag)
→ SNS alert → investigate consumer backlog → scale consumers

**Dashboard to create:**
- Widget 1: `IncomingRecords` vs `GetRecords.Success` over time
- Widget 2: `IteratorAgeMilliseconds` per shard
- Widget 3: `WriteProvisionedThroughputExceeded` count

---

### Scenario 4: Logs are not appearing in CloudWatch from EC2. How do you troubleshoot?

**Check in this order:**

| Check | What to look for |
|---|---|
| CloudWatch Agent running? | `systemctl status amazon-cloudwatch-agent` |
| Agent configuration correct? | Log file path in config matches actual log path |
| IAM role permissions | EC2 role needs `logs:CreateLogGroup`, `logs:PutLogEvents` |
| Log file exists and has content | Is the app actually writing to that file? |
| Correct log group name | Check config vs what appears in CloudWatch |
| Correct region | Agent may be sending to a different region |
| Network access | EC2 in private subnet needs NAT or VPC endpoint for CloudWatch |

**Quickest debug:**
```bash
# Check agent status
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status

# View agent logs for errors
sudo tail -100 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

---

### Scenario 5: How do you alert when a Lambda function in your ETL pipeline starts failing?

**Step 1 — Understand Lambda metrics in CloudWatch:**
Lambda automatically publishes these metrics:
- `Errors` — number of failed invocations
- `Duration` — execution time
- `Throttles` — rate-limited invocations
- `ConcurrentExecutions` — how many are running in parallel

**Step 2 — Create the alarm:**
- Metric: `Errors` for specific Lambda function name
- Threshold: > 0
- Evaluation period: 1 minute
- Action: SNS → email/Slack notification

**Step 3 — Set up log-based alerting too:**
Create a Metric Filter on the Lambda log group:
- Pattern: `[ERROR]` or `Exception`
- Create metric: `LambdaETLExceptions`
- Alarm: `LambdaETLExceptions > 5 in 5 minutes`

**Step 4 — Debug when alarm fires:**
Go to CloudWatch Logs Insights:
```sql
filter @message like /ERROR/
| fields @timestamp, @requestId, @message
| sort @timestamp desc
| limit 20
```

This shows the exact error, timestamp, and request ID for correlation.

---

### Scenario 6: You want to monitor your SQS queue backlog to auto-scale consumers. How do you design this?

**Key SQS metrics:**

| Metric | Meaning |
|---|---|
| `ApproximateNumberOfMessagesVisible` | Messages waiting to be processed |
| `ApproximateAgeOfOldestMessage` | How long oldest message has been waiting |
| `ApproximateNumberOfMessagesNotVisible` | Messages currently being processed |

**Auto-scaling design:**

1. **CloudWatch Alarm:**
   - Metric: `ApproximateNumberOfMessagesVisible`
   - Threshold: > 1,000 messages
   - Action: Scale Out — Add 2 EC2 consumer instances to ASG

2. **Scale-in Alarm:**
   - Metric: `ApproximateNumberOfMessagesVisible`
   - Threshold: < 100 messages for 10 minutes
   - Action: Scale In — Remove instances

3. **Age-based alarm (critical):**
   - Metric: `ApproximateAgeOfOldestMessage`
   - Threshold: > 300 seconds (5 minutes)
   - Means: Messages are piling up faster than consumers can process
   - Action: SNS alert + scale out aggressively

**Result:** Queue auto-scales consumers based on actual backlog depth.

---

## Quick Reference — CloudWatch Cheat Sheet

| Question | Answer |
|---|---|
| Metrics vs Logs | Metrics = numbers; Logs = text |
| Alarm states | OK, ALARM, INSUFFICIENT_DATA |
| Collect EC2 logs | Install CloudWatch Agent + configure log paths |
| Search logs with queries | CloudWatch Logs Insights |
| Count errors in logs | Metric Filter on log group |
| Auto-scale based on metric | CloudWatch Alarm → Scaling Policy → ASG |
| Cross-account log centralization | Subscription Filter → Kinesis Firehose → Central S3 |
| Reduce false alarms | Use M-of-N evaluation, anomaly detection, raise threshold |
| Kinesis consumer lag metric | `GetRecords.IteratorAgeMilliseconds` |
| SQS backlog metric | `ApproximateNumberOfMessagesVisible` |
| Lambda failure metric | `Errors` |
| Logs retention cost control | Set retention period; ship to S3 for long-term |
| Glue job logs location | `/aws-glue/jobs/output` and `/aws-glue/jobs/error` |
