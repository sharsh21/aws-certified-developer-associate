# SNS — Simple Notification Service

## What Is It?
SNS is a **pub/sub messaging service**. One publisher sends a message to a topic; SNS fans it out to all subscribers simultaneously. Unlike SQS where one consumer gets each message, SNS delivers to ALL subscribers.

**Real-World**: Order placed → SNS Topic → simultaneously triggers: email to customer, update to inventory system, log to analytics, and notification to warehouse app. One event, four actions, zero coupling.

---

## Core Concepts

### Publisher → Topic → Subscribers

```
Publisher (your app)
      ↓
  SNS Topic
      ↓ (fans out to all)
  ├── SQS Queue (inventory service)
  ├── Lambda (email service)
  ├── HTTP/HTTPS endpoint (webhook)
  ├── Email (operations team)
  ├── SMS (urgent alerts)
  └── Mobile Push (iOS/Android app)
```

### Topic Types

| Type | Use Case | Ordering | Dedup |
|------|----------|---------|-------|
| **Standard** | High throughput, at-least-once | Best-effort | No |
| **FIFO** | Ordered, exactly-once fan-out | Yes | Yes |

FIFO SNS → FIFO SQS subscribers: end-to-end ordered, exactly-once fan-out.

---

## Message Filtering

**Problem**: You have 10 services subscribing to OrderEvent topic. Service A only cares about `type: "CANCELLED"` orders. Without filtering, every subscriber gets every message.

**Solution**: Filter policy on each subscription.

```json
// Subscription filter for refund service - only cancelled orders
{
  "orderStatus": ["CANCELLED"],
  "orderValue": [{"numeric": [">=", 100]}]
}
```

```json
// Subscription filter for shipping service
{
  "orderStatus": ["CONFIRMED", "SHIPPED"]
}
```

Each subscriber only receives messages matching their filter. Reduces Lambda invocations and processing cost.

---

## SNS + SQS Fan-Out Pattern

The most important SNS pattern in the exam:

```
Order Service → SNS Topic: order-events
                    ├── SQS: fulfillment-queue → Fulfillment Lambda
                    ├── SQS: analytics-queue → Analytics Lambda
                    └── SQS: notification-queue → Notification Lambda
```

**Why SQS in the middle?**
- Durability: SQS persists messages if Lambda is down
- Retry: SQS retries failed Lambda invocations
- Rate control: SQS buffers traffic spikes
- Independence: each service processes at its own rate

**SNS direct to Lambda** = no buffering, no retry on Lambda failure (SNS retries 3 times then gives up).
**SNS → SQS → Lambda** = durable, retriable, scalable.

---

## Message Attributes

Add metadata to messages for filtering or routing:

```python
sns.publish(
    TopicArn='arn:aws:sns:us-east-1:123:orders',
    Message=json.dumps(order),
    MessageAttributes={
        'orderType': {
            'DataType': 'String',
            'StringValue': 'INTERNATIONAL'
        },
        'orderValue': {
            'DataType': 'Number',
            'StringValue': '500'
        }
    }
)
```

Subscribers use these attributes in filter policies.

---

## SNS Mobile Push (Application Endpoint)

For mobile push notifications:

```
Your app → SNS → Platform Application (APNS/GCM)
                     ↓
              iOS (APNS) or Android (FCM) devices
```

Steps:
1. Register device token with SNS → creates **Platform Endpoint**
2. Publish to Platform Endpoint (individual device) or **Topic** (broadcast)

---

## Dead Letter Queue for SNS

When SNS fails to deliver to an endpoint (HTTP/Lambda):

```
SNS → delivery fails → SNS retries → still fails → DLQ (SQS)
```

Note: DLQ is configured on the **subscription**, not the topic.

---

## Cross-Account SNS Publishing

When Account A publishes to Account B's SNS topic:

```json
// Topic policy in Account B must allow Account A
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::ACCOUNT_A:root"},
  "Action": "SNS:Publish",
  "Resource": "arn:aws:sns:us-east-1:ACCOUNT_B:my-topic"
}
```

---

## SNS Message Delivery Retry Policy

For HTTP/HTTPS subscribers, SNS retries with exponential backoff:
- 3 retries immediately
- 2 retries with 1s delay
- 10 retries with exponential delay (1s to 20s)
- 100,000 retries with 20s delay
- Total: 100,015 attempts over 23 days

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Use SNS + SQS fan-out | Durability, retry, decoupling |
| Add filter policies to subscriptions | Reduce cost, only process relevant messages |
| Use FIFO for ordered fan-out | Bank events, sequential workflows |
| Configure DLQ on subscriptions | Don't lose failed deliveries |
| Use Message Attributes | Rich filtering without inspecting body |

---

## Bad Practices

| Anti-Pattern | Impact | Fix |
|-------------|--------|-----|
| Direct SNS → Lambda without SQS | No buffering, SNS retries limited, messages lost | Add SQS queue between SNS and Lambda |
| No filter policies | All subscribers process all messages | Add filter policies per subscription |
| Storing large payloads in SNS | 256KB limit | Use S3 + send S3 reference in SNS |

---

## Exam Tips

1. **SNS max message size**: 256KB (same as SQS)
2. **SNS is push**. SQS is pull. SNS pushes to all subscribers.
3. **Fan-out = SNS + SQS**. Most common architecture pattern.
4. **SNS FIFO only supports SQS FIFO subscribers** (not Lambda, HTTP, email).
5. **Message filtering** is on the subscription, not the topic.
6. **Email/SMS**: human-readable, not for machine-to-machine. Use SQS/Lambda for services.
7. **SNS does NOT persist messages** — if subscriber is down, the message is lost (unless SQS is in the middle).

---

## Common Exam Scenarios

**Q: Process same event with 3 different services independently?**
→ SNS Topic → 3 SQS queues (one per service) = **Fan-out pattern**.

**Q: Send push notifications to mobile devices?**
→ SNS **Mobile Push** with platform application.

**Q: Ensure inventory and email service only get relevant events?**
→ SNS **subscription filter policies**.

**Q: One service needs ordered processing, another doesn't care?**
→ SNS Standard → SQS Standard (for unordered) + SNS FIFO → SQS FIFO (for ordered). Or just use SNS FIFO for both.
