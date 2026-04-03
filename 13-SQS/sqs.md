# SQS — Simple Queue Service

## What Is It?
SQS is a **fully managed message queue** for decoupling distributed systems. Producer puts a message in the queue; consumer picks it up when ready. If the consumer is down, messages wait.

**Real-World**: An e-commerce site receives 1,000 orders per minute at checkout. Order processing takes 2 seconds each. Without SQS: checkout service waits for processing → user waits → bad UX. With SQS: checkout puts order in queue → returns "order received" immediately → processor picks up and processes at its own pace.

---

## Queue Types

### Standard Queue
- **At-least-once delivery** — message may be received more than once
- **Best-effort ordering** — order not guaranteed
- **Nearly unlimited throughput**
- Use when: order doesn't matter AND idempotent processing is possible

### FIFO Queue
- **Exactly-once processing** — duplicates prevented by deduplication
- **First-In-First-Out** ordering guaranteed within a message group
- **300 TPS** (or 3,000 with batching)
- Queue name must end in `.fifo`
- Use when: order matters (bank transactions, stock trades)

---

## Key Configuration Numbers (Memorize)

| Property | Value |
|----------|-------|
| Max message size | **256KB** |
| Default visibility timeout | **30 seconds** |
| Max visibility timeout | **12 hours** |
| Default retention period | **4 days** |
| Max retention period | **14 days** |
| Short poll wait time | 0 seconds |
| Long poll wait time | up to **20 seconds** |
| Max messages in flight | 120,000 (standard), 20,000 (FIFO) |
| Batch size | up to **10 messages** |

---

## Visibility Timeout — Critical Concept

When consumer receives a message, it becomes **invisible** to others for the visibility timeout period.

```
Message in queue → Consumer receives → Message invisible for 30s
                   ↓                     ↓
           Consumer processes      Consumer deletes message
           (takes 25s)                  (before 30s → success!)
                                        
                                   OR consumer crashes →
                                   message reappears after 30s
                                   another consumer picks it up
```

**Problem**: What if processing takes longer than visibility timeout?

**Solution**: Use `ChangeMessageVisibility` to extend timeout during processing.

```python
sqs.change_message_visibility(
    QueueUrl=queue_url,
    ReceiptHandle=receipt_handle,
    VisibilityTimeout=60  # Extend by 60 more seconds
)
```

**Rule of Thumb**: Set visibility timeout to 6x the Lambda timeout to avoid duplicate processing.

---

## Dead Letter Queue (DLQ)

After N failed processing attempts, message goes to DLQ.

```
Original Queue → maxReceiveCount exceeded → DLQ
```

**Use for**:
- Debugging failed messages without losing them
- Alerting on processing failures
- Replaying messages after fixing the bug

```python
# SQS DLQ configuration
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:123:my-dlq",
  "maxReceiveCount": 5  # After 5 failed attempts → DLQ
}
```

**DLQ Redrive**: After fixing the bug, move messages from DLQ back to source queue.

---

## Long Polling vs Short Polling

| Polling | Wait time | API calls | Cost |
|---------|-----------|-----------|------|
| Short poll | Returns immediately (even if empty) | Many | Higher |
| Long poll | Waits up to 20s for a message | Fewer | Lower |

```python
# Long polling - recommended
response = sqs.receive_message(
    QueueUrl=queue_url,
    MaxNumberOfMessages=10,
    WaitTimeSeconds=20  # Long poll
)
```

**Always use long polling** unless you need sub-second responsiveness.

---

## SQS + Lambda Integration

Lambda's Event Source Mapping polls SQS and batches messages.

```
SQS → Lambda polls → batch (up to 10,000 msgs) → Lambda invocation
```

**Partial Batch Failure Handling**:

Problem: Batch of 10, message 5 fails. Default behavior retries ALL 10.

```python
def handler(event, context):
    batch_item_failures = []
    
    for record in event['Records']:
        try:
            process_message(record['body'])
        except Exception as e:
            batch_item_failures.append({
                'itemIdentifier': record['messageId']
            })
    
    return {'batchItemFailures': batch_item_failures}
    # Lambda only retries messages in batchItemFailures!
```

Enable `ReportBatchItemFailures` on the Event Source Mapping.

---

## FIFO Queue — Advanced Concepts

### Message Group ID
Messages with same GroupID are processed in order. Different GroupIDs can be processed in parallel.

```
GroupID: "customer_123" → msgs processed in order: order1, order2, order3
GroupID: "customer_456" → processed in parallel with customer_123's messages
```

**Real-World**: Bank transactions per account must be ordered. Different accounts can process in parallel.

### Deduplication
- **Content-based**: SHA-256 hash of message body. Same content = deduped within 5 minutes.
- **Message Deduplication ID**: You provide unique ID. Duplicate ID within 5 min = dropped.

```python
sqs.send_message(
    QueueUrl='https://sqs.us-east-1.amazonaws.com/123/orders.fifo',
    MessageBody=json.dumps(order),
    MessageGroupId='customer_123',
    MessageDeduplicationId=str(order['order_id'])  # unique per order
)
```

---

## SQS Extended Client Library

For messages > 256KB (up to 2GB):

```
Producer → SQS Extended Client → Stores payload in S3
                               → Sends SQS message with S3 reference
Consumer → SQS Extended Client → Reads SQS message → Downloads from S3
```

Use cases: Large event payloads, binary data, high-resolution images.

---

## Common Architecture Patterns

### Pattern 1: Load Leveling
```
Spike traffic (1000 req/sec) → SQS → Workers process at steady rate (100/sec)
```
Queue absorbs the spike. Workers aren't overwhelmed.

### Pattern 2: Fanout (SNS + SQS)
```
                        → SQS Queue 1 → Lambda (email service)
Order Event → SNS Topic → SQS Queue 2 → Lambda (inventory service)
                        → SQS Queue 3 → Lambda (analytics service)
```
One event triggers multiple independent processors without coupling.

### Pattern 3: Priority Queue
```
High Priority Queue → processed first by consumer
Low Priority Queue  → processed when high queue is empty
```
Separate queues for different priority orders.

### Pattern 4: Dead Letter Queue + Alerting
```
Processing fails → DLQ → CloudWatch alarm → SNS → PagerDuty/email
```

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Set visibility timeout > processing time | Prevent duplicate processing |
| Use long polling (WaitTimeSeconds=20) | Reduce costs, fewer empty calls |
| Configure DLQ on all queues | Don't lose failed messages |
| Use FIFO for ordered processing | Bank transactions, sequential events |
| Process idempotently (Standard Queue) | Handle at-least-once delivery safely |
| Use batch operations | `SendMessageBatch`, `DeleteMessageBatch` — 10x efficiency |
| Monitor queue depth (ApproximateNumberOfMessages) | Auto-scale consumers |

---

## Bad Practices

| Anti-Pattern | Impact | Fix |
|-------------|--------|-----|
| Deleting message before processing | Message lost if processing fails | Delete ONLY after successful processing |
| Visibility timeout too short | Messages re-queued while still processing = duplicates | Set to 6x processor timeout |
| No DLQ | Failed messages loop forever or lost | Always configure DLQ |
| Short polling in a loop | Empty calls waste money | Use long polling |
| Processing order in Standard Queue | Wrong assumption — order not guaranteed | Use FIFO Queue |
| Tight coupling between systems | Systems fail together | SQS decouples them |

---

## Exam Tips

1. **Standard = at-least-once, FIFO = exactly-once**. This is the most-tested difference.
2. **Visibility timeout**: message not deleted, just hidden. If not deleted before timeout, it reappears.
3. **DLQ retains original message metadata** — you can see how many times it was received.
4. **SQS does NOT push to consumers** — consumers POLL SQS.
5. **Lambda triggered by SQS**: Lambda polls the queue — not SQS pushing to Lambda.
6. **FIFO throughput**: 300 TPS without batching, 3,000 with batching (10 per batch).
7. **Message retention**: 1 minute to 14 days. Default is 4 days.
8. **In-flight messages**: Standard = 120,000, FIFO = 20,000.
9. **SQS Resource Policy**: needed for cross-account access (e.g., SNS publishing to SQS in another account).

---

## Common Exam Scenarios

**Q: Ensure messages are processed exactly once in order?**
→ Use **FIFO Queue** with `MessageGroupId`.

**Q: Lambda processes SQS batch, one message fails — don't retry successful ones?**
→ Enable `ReportBatchItemFailures` and return `batchItemFailures` in Lambda response.

**Q: Multiple microservices need to react to the same event?**
→ **SNS + SQS Fanout**: SNS topic with one SQS queue per service.

**Q: SQS messages disappearing without being processed?**
→ Visibility timeout too short — extend it or check if another consumer is receiving and not deleting.

**Q: Workers overwhelmed by traffic spikes?**
→ Use SQS as a **buffer (load leveling)**. Workers process at their own pace.

**Q: How to trigger 3 services when an order is placed?**
→ Order → SNS → 3 SQS queues (one per service) → each service processes independently.
