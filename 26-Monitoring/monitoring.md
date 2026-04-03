# CloudWatch, X-Ray & CloudTrail — Monitoring & Observability

## The Three Pillars

| Service | What it monitors | Question it answers |
|---------|-----------------|-------------------|
| **CloudWatch** | Metrics, logs, alarms | Is my system healthy? What are the numbers? |
| **X-Ray** | Distributed traces | WHY is my request slow? Which service is failing? |
| **CloudTrail** | API call history | Who did what, when, from where? |

---

# CloudWatch

## Metrics

Every AWS service automatically publishes metrics to CloudWatch.

### Standard Metrics
```
EC2: CPUUtilization, NetworkIn, NetworkOut, DiskReadOps
Lambda: Duration, Errors, Throttles, ConcurrentExecutions, Invocations
RDS: DatabaseConnections, ReadLatency, WriteLatency, FreeStorageSpace
SQS: ApproximateNumberOfMessages, ApproximateAgeOfOldestMessage
ELB: TargetResponseTime, RequestCount, HTTPCode_Target_5XX_Count
```

### Custom Metrics

Publish your own application metrics:

```python
import boto3
import time

cloudwatch = boto3.client('cloudwatch')

# Custom metric: business-level metric
cloudwatch.put_metric_data(
    Namespace='MyApp/Orders',
    MetricData=[
        {
            'MetricName': 'OrderProcessingTime',
            'Value': 2.5,
            'Unit': 'Seconds',
            'Dimensions': [
                {'Name': 'Environment', 'Value': 'prod'},
                {'Name': 'Region', 'Value': 'us-east-1'}
            ]
        },
        {
            'MetricName': 'OrdersPlaced',
            'Value': 1,
            'Unit': 'Count'
        }
    ]
)
```

### Metric Resolution
| Type | Resolution | Cost |
|------|-----------|------|
| Standard | 1 minute | Free |
| High Resolution | 1 second | Extra cost |

For alarms on High Resolution metrics, you can alert every 10 seconds.

---

## CloudWatch Logs

**Log Groups → Log Streams → Log Events**

```
Log Group: /aws/lambda/my-function
  └── Log Stream: 2024/01/15/[$LATEST]abc123
        ├── Event: START RequestId: 123-abc
        ├── Event: INFO Processing order_id=456
        ├── Event: INFO Order total: $29.99
        └── Event: END Duration: 125ms Billed: 200ms
```

### Retention Policies
```python
# Set log group retention (never expire by default)
cloudwatch.put_retention_policy(
    logGroupName='/aws/lambda/my-function',
    retentionInDays=30  # 1, 3, 5, 7, 14, 30, 60, 90, 120, 150, 180, 365, 400, 545, 731, 1827, 3653
)
```

**Default: never expire** — costs keep growing. Always set retention.

### Log Insights — Query Your Logs

```sql
-- Find slowest Lambda invocations in last hour
fields @timestamp, @duration, @requestId
| filter @duration > 1000
| sort @duration desc
| limit 20

-- Count errors per minute
filter @message like /ERROR/
| stats count() as errorCount by bin(1m)

-- Find specific user's requests
filter @message like /user_123/
| fields @timestamp, @message
| sort @timestamp desc
```

### Log Metric Filters

Turn log patterns into CloudWatch metrics:

```
Log filter: [ERROR]
→ Increment custom metric: ErrorCount
→ Set alarm: if ErrorCount > 10/min → alert
```

```python
cloudwatch_logs.put_metric_filter(
    logGroupName='/aws/lambda/my-function',
    filterName='ErrorFilter',
    filterPattern='[ERROR]',
    metricTransformations=[{
        'metricName': 'LambdaErrors',
        'metricNamespace': 'MyApp',
        'metricValue': '1'
    }]
)
```

---

## CloudWatch Alarms

Three states: `OK`, `ALARM`, `INSUFFICIENT_DATA`

```python
cloudwatch.put_metric_alarm(
    AlarmName='HighLambdaErrors',
    MetricName='Errors',
    Namespace='AWS/Lambda',
    Dimensions=[{'Name': 'FunctionName', 'Value': 'my-function'}],
    Statistic='Sum',
    Period=60,          # evaluation period in seconds
    EvaluationPeriods=2, # N consecutive periods
    Threshold=5,
    ComparisonOperator='GreaterThanThreshold',
    AlarmActions=['arn:aws:sns:us-east-1:123:alerts'],
    OKActions=['arn:aws:sns:us-east-1:123:alerts']
)
```

### Alarm Actions
- SNS notification (email, SMS, webhook)
- Auto Scaling trigger
- EC2 action (stop, start, reboot, terminate)

### Composite Alarms
Combine multiple alarms:

```
ALARM: "HighErrors" AND "HighLatency"
→ Only page if BOTH are true (reduce false positives)
```

---

## CloudWatch Agent (EC2 Custom Metrics)

The default EC2 metrics don't include memory or disk usage. Install CloudWatch Agent to get them:

```bash
# Install on EC2
sudo yum install amazon-cloudwatch-agent

# Configuration
/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json:
{
  "metrics": {
    "metrics_collected": {
      "mem": {
        "measurement": ["mem_used_percent"]
      },
      "disk": {
        "measurement": ["disk_used_percent"],
        "resources": ["/", "/data"]
      }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [{
          "file_path": "/var/log/app/app.log",
          "log_group_name": "/ec2/my-app/app",
          "log_stream_name": "{instance_id}"
        }]
      }
    }
  }
}
```

---

## CloudWatch Events / EventBridge

**Schedule-based**: Cron expressions to trigger Lambda, Step Functions, etc.

```
rate(5 minutes) → Lambda (check for stuck orders)
cron(0 2 * * ? *) → Lambda (nightly report at 2am UTC)
```

**Event-based**: React to AWS service events (same as EventBridge — they're now the same thing).

---

# X-Ray — Distributed Tracing

## What Problem It Solves

**Before X-Ray**: Request takes 3 seconds. Is it Lambda? DynamoDB? External API? You're guessing.

**With X-Ray**:
```
Request duration: 3.2s
├── Lambda cold start: 500ms
├── Lambda init: 100ms
├── DynamoDB GetItem: 50ms
├── External API call: 2.5s  ← HERE'S THE BOTTLENECK
└── Response: 50ms
```

## Key Concepts

| Term | Meaning |
|------|---------|
| **Trace** | End-to-end request lifecycle |
| **Segment** | Work done by one service (Lambda, EC2, etc.) |
| **Subsegment** | Detailed breakdown within a segment |
| **Annotation** | Key-value pairs, indexed, filterable |
| **Metadata** | Key-value pairs, NOT indexed, for debugging |
| **Sampling** | % of requests to trace |

## Enabling X-Ray

### Lambda
```yaml
# SAM
Globals:
  Function:
    Tracing: Active  # PassThrough or Active

# CloudFormation
TracingConfig:
  Mode: Active
```

Lambda automatically creates segments. Use X-Ray SDK for subsegments.

### EC2 / ECS
1. Install X-Ray daemon
2. Use X-Ray SDK in your code
3. SDK buffers traces and sends to daemon → daemon sends to X-Ray API

### ECS X-Ray Daemon as Sidecar
```yaml
# ECS Task Definition
containers:
  - name: my-app
    image: my-app:latest
  - name: xray-daemon        # Sidecar
    image: amazon/aws-xray-daemon
    portMappings:
      - containerPort: 2000
        protocol: udp
```

## Using X-Ray SDK

```python
from aws_xray_sdk.core import xray_recorder, patch_all

# Auto-instrument AWS SDK calls (DynamoDB, S3, etc.)
patch_all()

@xray_recorder.capture('process_order')
def process_order(order_id):
    # This creates a subsegment automatically
    
    # Add annotations (indexed, searchable)
    xray_recorder.current_subsegment().put_annotation('orderId', order_id)
    xray_recorder.current_subsegment().put_annotation('environment', 'prod')
    
    # Add metadata (not indexed, for debugging)
    xray_recorder.current_subsegment().put_metadata('order_details', order_data)
    
    # Manual subsegment for external calls
    with xray_recorder.in_subsegment('external-payment-api') as subsegment:
        subsegment.put_annotation('paymentProvider', 'stripe')
        result = stripe.charge(order_id)
    
    return result
```

## Sampling Rules

By default: **5% of requests** + first request per second per host.

Custom sampling rules:
```json
{
  "version": 2,
  "rules": [
    {
      "description": "Sample all health checks at 0%",
      "http_method": "GET",
      "url_path": "/health",
      "fixed_target": 0,
      "rate": 0.0
    },
    {
      "description": "Sample checkout at 100%",
      "http_method": "POST",
      "url_path": "/checkout",
      "fixed_target": 1,
      "rate": 1.0
    }
  ],
  "default": {
    "fixed_target": 1,
    "rate": 0.05
  }
}
```

## X-Ray Groups & Filters

**Filter expressions** to find specific traces:

```
# Find slow traces
responsetime > 2

# Find errors in specific service
service("orders-lambda") AND fault

# Find traces for specific user
annotation.userId = "user_123"

# Find traces for specific order
annotation.orderId = "order_456"
```

Create **X-Ray Groups** with filter expressions for dashboards:
```
Group: "Slow Requests"
Filter: responsetime > 1.0

Group: "Checkout Errors"  
Filter: service("checkout") AND (error OR fault)
```

---

# CloudTrail

## What It Captures

Every **API call** made to AWS (via Console, CLI, SDK, or services):
- Who made the call (IAM user, role, service)
- What they called (which API action)
- When (timestamp)
- From where (IP address, region)
- What parameters (resource ARN, etc.)
- Whether it succeeded or failed

## Event Types

| Type | What | Cost |
|------|------|------|
| **Management Events** | Create/delete/modify resources | Free (first copy) |
| **Data Events** | S3 object reads/writes, Lambda invocations | Extra charge |
| **Insights Events** | Unusual API activity detection | Extra charge |

## Real-World Use Cases

**Security incident investigation**:
```
Q: Who deleted our production DynamoDB table at 2am?
A: CloudTrail → search for DeleteTable → IAM user "intern_john" from IP 1.2.3.4
```

**Compliance**:
```
Requirement: All S3 bucket policy changes must be audited
Solution: CloudTrail data events on bucket → log every PutBucketPolicy call
```

**Detecting credential leaks**:
```
CloudTrail shows API calls from IP 123.45.67.89 (unknown location)
→ CloudWatch alarm on unusual IAM activity
→ Page security team
```

## CloudTrail + CloudWatch Integration

```
CloudTrail → CloudWatch Log Group → Metric Filter → Alarm → SNS
```

**Example: Alert on root account usage**
```json
{
  "filterPattern": "{ $.userIdentity.type = \"Root\" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != \"AwsServiceEvent\" }",
  "metricName": "RootAccountUsage"
}
```

## CloudTrail Lake

Query CloudTrail events with SQL for up to 7 years:

```sql
SELECT eventName, userIdentity.arn, eventTime, sourceIPAddress
FROM <event-data-store-id>
WHERE eventName = 'DeleteBucket'
  AND eventTime > '2024-01-01'
ORDER BY eventTime DESC
```

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Set CloudWatch log group retention | Avoid unbounded log storage cost |
| Create alarms on error rates, not just availability | Catch degradation before full outage |
| Use X-Ray annotations (not metadata) for filtering | Annotations are indexed and searchable |
| Enable X-Ray on all services in a request path | Full distributed trace coverage |
| Enable CloudTrail across all regions | Attackers use non-standard regions |
| CloudTrail → S3 with Object Lock | Immutable audit trail for compliance |
| Use CloudWatch Contributor Insights | Find top contributors to traffic/errors |

---

## Bad Practices

| Anti-Pattern | Impact | Fix |
|-------------|--------|-----|
| No log retention policy | Log cost grows unboundedly | Set 30-90 day retention |
| Logging everything at DEBUG level in prod | Huge cost, signal buried in noise | Use INFO in prod, structured logging |
| Not enabling X-Ray | Can't debug latency/errors in distributed system | Enable X-Ray, at minimum on Lambda |
| No CloudTrail | No audit trail for security incidents | Enable CloudTrail in all regions |
| CloudTrail logs only in one region | Cross-region attacks not detected | Enable globally |

---

## Exam Tips

1. **CloudWatch Logs Insights** queries are in CWL query language (not SQL). X-Ray uses filter expressions.
2. **X-Ray daemon** must be running on EC2/ECS to receive traces from SDK.
3. **Lambda X-Ray**: set `Tracing: Active` in config. Lambda automatically traces.
4. **CloudTrail is enabled by default** for 90 days (Event History). For longer retention, create a Trail.
5. **CloudWatch custom metrics**: use `PutMetricData` API. High Resolution = 1-second granularity.
6. **CloudWatch Alarms**: `Period` = evaluation window. `EvaluationPeriods` = how many consecutive breaches.
7. **X-Ray sampling**: default 5% + 1 request/sec. Increase for debugging, keep low for cost.
8. **Annotations vs Metadata**: Annotations are indexed (can filter). Metadata is not indexed.

---

## Common Exam Scenarios

**Q: Lambda function occasionally slow — how to find the bottleneck?**
→ Enable **X-Ray tracing** with `Tracing: Active`. Use X-Ray service map to identify slow service.

**Q: Alert when Lambda error rate exceeds 1%?**
→ **CloudWatch Alarm** on Lambda `Errors` metric with threshold + SNS notification.

**Q: Who deleted a specific S3 object?**
→ **CloudTrail** with S3 data events enabled → search for `DeleteObject` event.

**Q: Memory usage metrics for EC2 not available?**
→ Install **CloudWatch Agent** — EC2 doesn't report memory by default.

**Q: Application logs searchable by user ID?**
→ Use structured logging (JSON) + **CloudWatch Logs Insights** to query by field.

**Q: Detect unusual API activity automatically?**
→ **CloudTrail Insights** (detects unusual write API activity).
