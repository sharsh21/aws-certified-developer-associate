# EventBridge — Serverless Event Bus

## What Is It?
EventBridge is a **serverless event router**. AWS services, your applications, and SaaS tools emit events; EventBridge routes them to the right targets based on rules.

**Real-World**: EC2 instance state changes, S3 object uploads, CodePipeline failures, Stripe payment events — all can be routed to Lambda, Step Functions, SQS, or cross-account targets.

---

## Core Concepts

```
Event Source → EventBridge Bus → Rules → Targets

AWS Services (EC2, S3, CodePipeline) → default event bus
Your custom apps → custom event bus
SaaS apps (Zendesk, Datadog, Shopify) → partner event bus
```

### Event Structure
```json
{
  "version": "0",
  "id": "abc-123",
  "source": "aws.ec2",
  "account": "123456789",
  "time": "2024-01-15T10:30:00Z",
  "region": "us-east-1",
  "detail-type": "EC2 Instance State-change Notification",
  "detail": {
    "instance-id": "i-0abc123",
    "state": "terminated"
  }
}
```

---

## Event Rules

### Pattern Matching (Event-based)
```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["terminated", "stopped"]
  }
}
```

→ Trigger Lambda to alert team when EC2 instance is stopped/terminated.

### Schedule (Cron-based)
```json
{
  "ScheduleExpression": "rate(5 minutes)",
  "ScheduleExpression": "cron(0 8 * * ? *)"  // 8am UTC daily
}
```

→ Replace CloudWatch Events — same concept, now called EventBridge.

---

## Targets (What EventBridge Calls)

- Lambda functions
- Step Functions state machines
- SQS queues
- SNS topics
- Kinesis Data Streams
- ECS tasks
- API Gateway endpoints
- CodeBuild, CodePipeline
- Cross-account / cross-region event buses

### Input Transformation
Transform the event before sending to target:

```json
// Input transformer
{
  "InputPathsMap": {
    "instanceId": "$.detail.instance-id",
    "state": "$.detail.state"
  },
  "InputTemplate": "{\"message\": \"Instance <instanceId> changed to <state>\"}"
}
```

---

## EventBridge vs SNS vs SQS

| Feature | EventBridge | SNS | SQS |
|---------|-------------|-----|-----|
| Model | Event routing | Pub/Sub fanout | Queue |
| Filtering | Advanced (field-level) | Attribute-based | No |
| Sources | AWS + SaaS + custom | Your code | Your code |
| Targets | 20+ AWS services | Lambda/SQS/HTTP | Lambda/consumers |
| Use for | Event-driven architecture | Fan-out notifications | Async job queues |

---

## Cross-Account Event Bus

Send events from Account A to Account B:

```json
// Account B: Event Bus Policy
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT_A:root"},
  "Action": "events:PutEvents",
  "Resource": "arn:aws:events:us-east-1:ACCOUNT_B:event-bus/my-bus"
}
```

```python
# Account A: send event to Account B's bus
events.put_events(Entries=[{
    'EventBusName': 'arn:aws:events:us-east-1:ACCOUNT_B:event-bus/my-bus',
    'Source': 'com.myapp.orders',
    'DetailType': 'OrderPlaced',
    'Detail': json.dumps({'orderId': '123'})
}])
```

---

## EventBridge Pipes

Connect event sources to targets with optional filtering and transformation — without Lambda:

```
SQS Queue → [filter] → [enrich with Lambda] → [transform] → Step Functions
DynamoDB Stream → [filter] → EventBridge Pipe → Kinesis
```

Reduces the boilerplate Lambda functions that just pass data from one service to another.

---

## Exam Tips

1. **EventBridge = CloudWatch Events v2**. Same concepts, more features.
2. **Cron expressions**: `cron(minutes hours day-of-month month day-of-week year)` — day-of-week uses `?` when day-of-month is specified.
3. **SaaS integrations**: Zendesk, Datadog, Shopify can send events to EventBridge partner bus.
4. **Dead letter queues**: EventBridge can send failed deliveries to SQS DLQ.
5. **Schema Registry**: EventBridge can discover and store event schemas from your bus.

---

## Common Exam Scenarios

**Q: Trigger Lambda every 5 minutes?**
→ EventBridge **scheduled rule** with `rate(5 minutes)`.

**Q: Alert team when CodePipeline fails?**
→ EventBridge rule on `aws.codepipeline` events → SNS → email.

**Q: React to S3 uploads with advanced filtering (specific prefix, size)?**
→ S3 → EventBridge (enable EventBridge integration) → rule with content filtering → Lambda.

**Q: Share events from production account to central monitoring account?**
→ **Cross-account EventBridge** event bus with resource policy.
