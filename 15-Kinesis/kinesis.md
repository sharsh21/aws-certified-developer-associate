# Kinesis — Real-Time Data Streaming

## What Is It?
Kinesis is a **real-time data streaming platform**. Think of it as a highway with multiple lanes (shards) — data flows through continuously, and multiple consumers can read the same stream simultaneously.

**Real-World**: Uber processes GPS location updates from millions of drivers every second. Kinesis ingests this firehose of data, and multiple downstream systems (ETA calculation, surge pricing, driver matching) all consume the same stream in real-time.

**SQS vs Kinesis**: SQS is a job queue (one consumer per message). Kinesis is a stream (multiple consumers, replay data, ordered per partition).

---

## Kinesis Services

| Service | Purpose |
|---------|---------|
| **Kinesis Data Streams** | Custom real-time processing (your code) |
| **Kinesis Data Firehose** | Load streaming data to S3/Redshift/OpenSearch (managed) |
| **Kinesis Data Analytics** | SQL/Apache Flink on streaming data |
| **Kinesis Video Streams** | Stream video from devices |

---

## Kinesis Data Streams — Deep Dive

### Shards

The unit of capacity in Kinesis:
- **1 shard** = 1MB/s write, 2MB/s read
- 1 shard = up to 1,000 records/sec write, 2MB/s read
- You choose number of shards at creation; can be re-sharded

```
Kinesis Stream (5 shards)
├── Shard 1: keys hash 0 - 20%
├── Shard 2: keys hash 20 - 40%
├── Shard 3: keys hash 40 - 60%
├── Shard 4: keys hash 60 - 80%
└── Shard 5: keys hash 80 - 100%

Producer sends data with a Partition Key → hashed → goes to specific shard
All records with same partition key → same shard → ordered within that shard
```

### Capacity Modes

| Mode | How it works | Use when |
|------|-------------|---------|
| **Provisioned** | You specify shard count | Predictable throughput, cost-sensitive |
| **On-Demand** | Auto-scales based on throughput | Unpredictable spikes, new streams |

### Data Retention
- Default: **24 hours**
- Max: **365 days** (extended retention, extra cost)
- Unlike SQS, consumed records stay in stream until retention expires
- **Replay**: Consumers can re-read data from the beginning or any point in time

---

## Producers

### AWS SDK (PutRecord / PutRecords)
```python
kinesis.put_record(
    StreamName='clickstream',
    Data=json.dumps({'userId': 'u123', 'action': 'click', 'itemId': 'p456'}),
    PartitionKey='u123'  # Same user → same shard → ordered
)

# Batch - more efficient
kinesis.put_records(
    StreamName='clickstream',
    Records=[
        {'Data': json.dumps(event), 'PartitionKey': event['userId']}
        for event in events
    ]
)
```

### Kinesis Producer Library (KPL)
- Aggregates small records into larger ones (increases throughput)
- Handles retry logic, metrics
- Async batching — great for high-volume producers

### Kinesis Agent
- Pre-built Java app for log file ingestion
- Monitors log files, sends to Kinesis or Firehose

---

## Consumers

### Enhanced Fan-Out vs Standard
| Mode | Throughput | Push/Pull | Cost |
|------|-----------|-----------|------|
| **Standard** | 2MB/s shared across all consumers | Pull (polling) | Free |
| **Enhanced Fan-Out** | 2MB/s PER consumer | Push (HTTP/2) | Additional cost |

With 5 consumers on Standard mode: each gets 400KB/s.
With 5 consumers on Enhanced Fan-Out: each gets 2MB/s.

### Lambda as Consumer
- Lambda Event Source Mapping polls each shard
- One Lambda invocation per shard (parallel by shard count)
- Ordering guaranteed per shard

```
Shard 1 → Lambda invocation (processes records 1-100)
Shard 2 → Lambda invocation (processes records 101-200)  } Parallel
Shard 3 → Lambda invocation (processes records 201-300)
```

**Failure behavior**: Lambda retries the failing batch until success or expiry → blocks the shard!

**Solutions**:
1. Set `BisectBatchOnFunctionError=true` — splits failing batch in half to isolate bad record
2. Set `MaximumRetryAttempts` — give up after N retries
3. Set `DestinationConfig` with OnFailure → send to SQS/SNS DLQ

### Kinesis Client Library (KCL)
- SDK library for Java/Python/Node.js
- Manages shard reading, checkpointing, resharding
- Creates a DynamoDB table to track checkpoint positions
- Multiple KCL workers auto-balance shards among themselves

---

## Kinesis Data Firehose — Managed ETL

No shards, no consumers to write. Firehose buffers and delivers to:
- Amazon S3
- Amazon Redshift (via S3)
- Amazon OpenSearch Service
- Splunk
- HTTP endpoints

```
Data sources → Firehose → (optional Lambda transformation) → S3/Redshift/OpenSearch
```

**Buffering**:
- Size: 1MB – 128MB
- Interval: 60s – 900s
- Delivers when EITHER condition met

**Real-World**: CloudFront access logs → Firehose → S3 (partitioned by date) → Athena for ad-hoc analysis.

**No replay** — Firehose doesn't retain data like Kinesis Streams.

---

## Kinesis vs SQS — When to Use Which

| Aspect | Kinesis Streams | SQS |
|--------|----------------|-----|
| Consumers | Multiple (same data) | Single (one gets the message) |
| Replay | Yes (within retention) | No |
| Ordering | Per partition key | FIFO only |
| Throughput | Shards (1MB/s each) | Nearly unlimited |
| Retention | 24 hours - 365 days | 1 min - 14 days |
| Real-time | Yes (<1s latency) | Near real-time |
| Use case | Analytics, IoT, logs | Task queues, job processing |

---

## Partition Key Best Practices

**Hot Shard Problem**:
```
// BAD - all data goes to one shard
PartitionKey = "all_events"  
→ One shard overloaded, throttled

// BAD - most users happen to map to same shard
PartitionKey = "country" + only 3 countries
→ Three shards max, uneven distribution
```

**Good Partition Keys**:
```python
# Highly cardinality → even distribution
PartitionKey = user_id       # millions of users → even spread
PartitionKey = device_id     # IoT with many devices
PartitionKey = session_id    # web analytics

# When you need ordering + distribution
PartitionKey = f"{customer_id}_{date}"  # orders per customer per day
```

---

## Resharding

Scale Kinesis streams based on throughput:

- **Shard Split**: Split one shard into two (scale up). Double the capacity.
- **Shard Merge**: Merge two shards into one (scale down). Reduce cost.

After resharding, old shards are CLOSED (data still readable until expiry), new shards get new data.

**KCL handles resharding automatically** — redistributes shards among workers.

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Use high-cardinality partition keys | Even shard distribution |
| Use Enhanced Fan-Out for multiple consumers | Each consumer gets full throughput |
| Use KPL for high-throughput producers | Aggregation and batching |
| Configure Lambda error handling (BisectOnError) | One bad record doesn't block shard forever |
| Enable server-side encryption | Encrypt data at rest |
| Monitor GetRecords.IteratorAgeMilliseconds | Lag indicator — consumers falling behind |

---

## Bad Practices

| Anti-Pattern | Impact | Fix |
|-------------|--------|-----|
| Low-cardinality partition key | Hot shard throttling | Use high-cardinality key (user_id, device_id) |
| Not handling Lambda failures on Kinesis | Bad record blocks entire shard indefinitely | Enable BisectBatchOnFunctionError + destination for failures |
| Using Kinesis for simple job queues | Overkill and complex | Use SQS |
| Under-provisioning shards | ProvisionedThroughputExceeded errors | Monitor and use On-Demand mode |

---

## Exam Tips

1. **Kinesis shard = 1MB/s write, 2MB/s read**. If you get 10MB/s requirement → 10 shards.
2. **Enhanced Fan-Out** = dedicated 2MB/s per consumer. Regular = shared 2MB/s.
3. **Kinesis Firehose** = managed delivery to S3/Redshift. No custom consumers needed.
4. **Lambda on Kinesis**: ordered per shard, parallel across shards. Failure blocks shard.
5. **ProvisionedThroughputExceeded**: need more shards or better partition key distribution.
6. **KCL uses DynamoDB** to track consumer state — needs DynamoDB access.
7. **Kinesis Data Analytics** = real-time SQL on streams. Common for time-windowed aggregations.
8. **Retention extended**: 24h default → 365 days (costs extra). Enables replay use cases.

---

## Common Exam Scenarios

**Q: Multiple analytics services need to read same real-time data?**
→ **Kinesis Data Streams** with Enhanced Fan-Out (each gets full throughput).

**Q: Load clickstream data into S3 for later analysis with no custom code?**
→ **Kinesis Firehose** → S3.

**Q: ProvisionedThroughputExceeded errors on Kinesis?**
→ Either add more **shards** (reshard) or use **On-Demand** mode, or fix partition key distribution.

**Q: Lambda processing Kinesis is stuck on a poison pill record?**
→ Enable `BisectBatchOnFunctionError`, set `MaximumRetryAttempts`, configure `DestinationConfig` for failures.

**Q: Real-time SQL aggregation on streaming data?**
→ **Kinesis Data Analytics** (Apache Flink / SQL).
