# ElastiCache — In-Memory Caching (Redis & Memcached)

## What Is It?
ElastiCache is AWS's **managed in-memory data store**. Sub-millisecond read latency. Used to cache database query results, store sessions, build leaderboards, and implement pub/sub.

**Real-World**: Your product catalog API calls RDS on every request — 50ms average latency. Add ElastiCache in front: first request hits RDS (50ms), result cached in Redis. Next 10,000 requests return from Redis in < 1ms. RDS load drops 99%.

---

## Redis vs Memcached — The Core Decision

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data structures | Strings, Lists, Sets, Sorted Sets, Hashes, Streams | Strings only |
| Persistence | Optional (RDB snapshots, AOF log) | None (in-memory only) |
| Replication & Multi-AZ | Yes — Primary + Read Replicas, automatic failover | No replication |
| Clustering | Yes (cluster mode — shard data across nodes) | Yes (horizontal partitioning) |
| Pub/Sub | Yes | No |
| Lua scripting | Yes | No |
| Backup/restore | Yes | No |
| Sorted Sets (leaderboard) | Yes | No |
| Geospatial | Yes | No |
| Multi-threaded | No (single-threaded per core) | Yes |
| Use for | Sessions, caching, leaderboards, queues, pub/sub | Simple high-throughput caching only |

**Exam rule**: If the question mentions **sessions, sorted sets, pub/sub, Multi-AZ, persistence, backup** → Redis. If it says **simple caching, multi-threaded, horizontal scale with no persistence** → Memcached.

---

## Redis Cluster Modes

### Cluster Mode Disabled (Replication Group)
```
Primary Node (reads + writes)
├── Replica Node 1 (reads only)
└── Replica Node 2 (reads only)
```
- 1 shard, up to 5 replicas
- Automatic failover: replica promoted to primary if primary fails
- All data on every node (full dataset replicated)

### Cluster Mode Enabled (Sharding)
```
Shard 1: Primary + 2 Replicas  → keyspace 0-5461
Shard 2: Primary + 2 Replicas  → keyspace 5462-10922
Shard 3: Primary + 2 Replicas  → keyspace 10923-16383
```
- Up to **500 nodes** (shards × replicas)
- Data partitioned across shards using consistent hashing (16,384 hash slots)
- Scale horizontally — add shards for more data or throughput
- Each shard is independently highly available

**When to use cluster mode**: Dataset too large for a single node, or write throughput exceeds single node capacity.

---

## Caching Strategies — The Exam's Favourite Topic

### 1. Cache-Aside (Lazy Loading) — Most Common

Application checks cache first. On miss, loads from DB and populates cache.

```python
import redis
import json
import boto3

r = redis.Redis(host='my-cache.abc.cfg.use1.cache.amazonaws.com', port=6379)
dynamodb = boto3.resource('dynamodb').Table('products')

def get_product(product_id):
    cache_key = f"product:{product_id}"
    
    # 1. Try cache
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)   # Cache HIT — fast path
    
    # 2. Cache MISS — go to database
    result = dynamodb.get_item(Key={'productId': product_id})
    product = result.get('Item')
    
    if product:
        # 3. Populate cache with TTL
        r.setex(cache_key, 3600, json.dumps(product))  # expire in 1 hour
    
    return product
```

**Pros**: Only caches what's actually needed. DB failures don't break the app (stale cache still works).

**Cons**: First request always slow (cache miss). Cache may be stale until TTL expires.

---

### 2. Write-Through — Update Cache When DB Updated

Every write goes to both DB and cache simultaneously.

```python
def update_product(product_id, data):
    # Write to DB
    dynamodb.update_item(
        Key={'productId': product_id},
        UpdateExpression='SET price = :p',
        ExpressionAttributeValues={':p': data['price']}
    )
    
    # Write to cache (immediately consistent)
    cache_key = f"product:{product_id}"
    r.setex(cache_key, 3600, json.dumps(data))
```

**Pros**: Cache always up-to-date. No stale data.

**Cons**: Cache filled with data that might never be read (wastes memory). Write latency slightly higher. Cache cleared on node restart — must repopulate.

---

### 3. Write-Behind (Write-Back) — Async DB Writes

Write to cache immediately, write to DB asynchronously.

```
App → Cache (instant) → background worker → DB (async, batched)
```

**Pros**: Ultra-fast writes.

**Cons**: Data loss if cache fails before writing to DB. Complex to implement.

---

### 4. Cache Invalidation

Delete from cache when data changes — next read repopulates.

```python
def update_product(product_id, data):
    dynamodb.update_item(...)  # Update DB
    r.delete(f"product:{product_id}")  # Invalidate cache
    # Next read will be a cache miss → fresh data loaded
```

---

## TTL — Time To Live

Every cached item should have a TTL to prevent stale data and memory leaks:

```python
# Set with TTL (seconds)
r.setex("session:abc123", 3600, json.dumps(session_data))   # 1 hour
r.setex("product:p123", 300, json.dumps(product))           # 5 minutes
r.setex("rate_limit:user:u1", 60, "10")                     # 1 minute

# Set TTL on existing key
r.expire("product:p123", 600)  # Reset to 10 minutes

# Check remaining TTL
r.ttl("product:p123")  # Returns seconds remaining, -1 if no TTL, -2 if gone
```

---

## Redis Data Structures — Real Use Cases

### Strings — Simple Caching
```python
r.set("config:feature_flag_checkout_v2", "true")
r.setex("session:abc", 1800, json.dumps({"userId": "u123", "role": "admin"}))
```

### Hashes — Object Storage
```python
# Store user profile as hash (more memory efficient than JSON string)
r.hset("user:u123", mapping={
    "name": "John Doe",
    "email": "john@example.com",
    "plan": "premium"
})

# Read individual field (no need to deserialize whole object)
name = r.hget("user:u123", "name")

# Update single field
r.hset("user:u123", "plan", "enterprise")
```

### Lists — Queue / Recent Activity Feed
```python
# Push to front (LIFO) or back (FIFO)
r.lpush("recent_views:u123", "product:p456")  # Left push
r.ltrim("recent_views:u123", 0, 9)            # Keep only last 10

# Get recent views
recent = r.lrange("recent_views:u123", 0, 9)
```

### Sets — Unique Items, Tags
```python
# Track unique page visitors (won't double-count)
r.sadd("visitors:2024-01-15", user_id)
count = r.scard("visitors:2024-01-15")  # Unique visitor count

# Products with "sale" tag
r.sadd("tag:sale", "p001", "p002", "p003")

# Products common to two tags (intersection)
sale_and_electronics = r.sinter("tag:sale", "tag:electronics")
```

### Sorted Sets — Leaderboards, Rankings
```python
# Add/update player score
r.zadd("leaderboard:game_xyz", {"player_alice": 9500})
r.zadd("leaderboard:game_xyz", {"player_bob": 12000})
r.zadd("leaderboard:game_xyz", {"player_carol": 8750})

# Top 10 players (descending score)
top10 = r.zrevrange("leaderboard:game_xyz", 0, 9, withscores=True)
# [('player_bob', 12000.0), ('player_alice', 9500.0), ('player_carol', 8750.0)]

# Player's rank (0-indexed)
rank = r.zrevrank("leaderboard:game_xyz", "player_alice")  # 1

# Players with score between 8000-10000
mid_tier = r.zrangebyscore("leaderboard:game_xyz", 8000, 10000, withscores=True)

# Increment score atomically
r.zincrby("leaderboard:game_xyz", 500, "player_alice")  # +500 points
```

### Pub/Sub — Real-Time Messaging
```python
# Publisher
r.publish("order_updates", json.dumps({"orderId": "o123", "status": "SHIPPED"}))

# Subscriber (runs in separate thread/process)
pubsub = r.pubsub()
pubsub.subscribe("order_updates")
for message in pubsub.listen():
    if message['type'] == 'message':
        event = json.loads(message['data'])
        print(f"Order {event['orderId']} is now {event['status']}")
```

---

## Session Management Pattern

Classic use: Store HTTP sessions in Redis so any app server can serve any request:

```python
import uuid

def create_session(user_id, user_data):
    session_id = str(uuid.uuid4())
    r.setex(
        f"session:{session_id}",
        1800,  # 30 min inactivity timeout
        json.dumps({"userId": user_id, **user_data})
    )
    return session_id

def get_session(session_id):
    data = r.get(f"session:{session_id}")
    if data:
        # Refresh TTL on access (sliding expiry)
        r.expire(f"session:{session_id}", 1800)
        return json.loads(data)
    return None  # Session expired or invalid

def delete_session(session_id):
    r.delete(f"session:{session_id}")
```

**Why Redis not a DB?** Databases are too slow for session reads on every HTTP request. Redis < 1ms.

---

## Rate Limiting with Redis

```python
def is_rate_limited(user_id, limit=100, window=60):
    """Allow max 100 requests per 60 seconds per user"""
    key = f"rate_limit:{user_id}:{int(time.time() // window)}"
    
    pipe = r.pipeline()
    pipe.incr(key)
    pipe.expire(key, window)
    results = pipe.execute()
    
    count = results[0]
    return count > limit  # True = rate limited
```

---

## Distributed Lock with Redis

Prevent race conditions in distributed systems:

```python
import uuid
import time

def acquire_lock(resource_name, timeout=10):
    """Try to acquire a distributed lock"""
    lock_key = f"lock:{resource_name}"
    lock_value = str(uuid.uuid4())
    
    # SET key value NX (only if not exists) EX (expiry in seconds)
    acquired = r.set(lock_key, lock_value, nx=True, ex=timeout)
    if acquired:
        return lock_value
    return None

def release_lock(resource_name, lock_value):
    """Only release if we own the lock (using Lua for atomicity)"""
    lua_script = """
    if redis.call('get', KEYS[1]) == ARGV[1] then
        return redis.call('del', KEYS[1])
    else
        return 0
    end
    """
    r.eval(lua_script, 1, f"lock:{resource_name}", lock_value)
```

**Real-World**: Prevent double-processing of the same payment when two Lambda instances fire simultaneously.

---

## Memcached — Simple Caching at Scale

When Redis features aren't needed:

```python
import pymemcache
from pymemcache.client.base import Client

mc = Client(('my-cache.abc.cfg.use1.cache.amazonaws.com', 11211))

# Simple get/set (values must be bytes or strings)
mc.set('product:p123', json.dumps(product).encode(), expire=300)
product = mc.get('product:p123')

# Multi-get (very efficient)
results = mc.get_many(['product:p001', 'product:p002', 'product:p003'])
```

Memcached advantages over Redis:
- Multi-threaded → better CPU utilization on multi-core
- Simpler protocol → slightly lower latency for pure cache use cases
- Scales horizontally with client-side hash ring

---

## ElastiCache in VPC

ElastiCache clusters run inside your VPC — never directly accessible from the internet:

```
Internet → VPC Boundary (no access) 
                         ↓
EC2 / Lambda (same VPC + SG) → ElastiCache
```

Security group for ElastiCache:
```
Inbound: Port 6379 (Redis) or 11211 (Memcached) from App-SG only
Outbound: None needed
```

Lambda in VPC accessing ElastiCache:
```python
# Lambda must be in the same VPC as ElastiCache
# Use private DNS endpoint
r = redis.Redis(
    host=os.environ['REDIS_ENDPOINT'],  # from env var, e.g. my-cache.abc.cfg.use1.cache.amazonaws.com
    port=6379,
    decode_responses=True,
    socket_timeout=1,
    socket_connect_timeout=1
)
```

---

## Auto Discovery (Memcached)

Memcached client auto-discovers all cluster nodes via a single configuration endpoint:

```
Configuration Endpoint: my-cache.abc.cfg.use1.cache.amazonaws.com:11211
→ Client discovers all nodes automatically
→ New nodes added = client discovers them without config change
```

Redis cluster mode uses client-side cluster discovery too (cluster-aware clients).

---

## Backup & Restore (Redis Only)

```
Automatic: Daily snapshots (RDB) to S3
Manual:    Create snapshot anytime
Restore:   Create new cluster from snapshot

AOF (Append Only File): Log every write command for point-in-time recovery
```

**Memcached: No backup/restore** — data is volatile by design.

---

## Good Practices

| Practice | Reason |
|----------|--------|
| Always set TTL on cached data | Prevent stale data and memory exhaustion |
| Use Redis for sessions (not DB) | Sub-ms latency, atomic operations |
| Use connection pooling | Avoid reconnecting on every Lambda invocation |
| Put ElastiCache in same AZ as app | Reduce cross-AZ latency (< 1ms vs 2-5ms) |
| Enable Multi-AZ with auto-failover (Redis) | HA for production caches |
| Monitor `CacheHits` and `CacheMisses` | Low hit rate = cache design issue |
| Use pipelining for bulk operations | Send multiple commands in one network round trip |
| Use lazy loading for large datasets | Don't pre-warm what might never be accessed |

---

## Bad Practices

| Anti-Pattern | Impact | Fix |
|-------------|--------|-----|
| No TTL on cache keys | Memory fills up, old data returned forever | Always set TTL |
| Caching by mutable user state without invalidation | Wrong data returned to users | Invalidate on update, or include version in key |
| Using Redis for heavy computation or analytics | Redis is single-threaded for commands | Use DynamoDB/RDS for analytical queries |
| Opening new Redis connection per Lambda invocation | Latency + Redis connection limit exhaustion | Initialize client outside handler (connection reuse) |
| Storing 100MB objects in Redis | Memory exhaustion, evictions | Store large objects in S3, store S3 key in Redis |
| Not monitoring evictions | Silently losing data when memory full | Alert on `Evictions > 0` in CloudWatch |
| No subnet group / wrong VPC | Can't connect | Put ElastiCache in same VPC + subnet group |

---

## Key Metrics to Monitor

| Metric | What it means | Alert when |
|--------|--------------|-----------|
| `CacheHits` | Requests served from cache | Low = cache not helping |
| `CacheMisses` | Requests going to DB | High = cache not populated |
| `CurrConnections` | Current open connections | Approaching max |
| `Evictions` | Keys evicted due to memory pressure | > 0 in production |
| `FreeableMemory` | Available memory | < 10% of total |
| `ReplicationLag` | Replica behind primary (Redis) | High = replica stale |
| `EngineCPUUtilization` | Redis CPU usage | > 90% = scale up |

---

## Exam Tips

1. **Redis = feature-rich** (persistence, replication, data structures). **Memcached = simple** (multi-threaded, horizontal scale, no persistence).
2. **Sessions → always Redis** (Memcached has no replication — session lost if node dies).
3. **Leaderboard → Redis Sorted Set** (`ZADD`, `ZREVRANGE`, `ZREVRANK`).
4. **ElastiCache is NOT accessible from the internet** — must be inside VPC.
5. **Lazy Loading (Cache-Aside)**: cache may be stale; first request slow. **Write-Through**: cache always current; may cache unused data.
6. **Redis Cluster Mode**: shard data across multiple nodes (scale beyond single node limit). Without cluster mode: replication only (all data on each node).
7. **Auto failover** requires **Multi-AZ** enabled on the replication group.
8. **Memcached supports auto-discovery** — single config endpoint, clients discover all nodes.
9. **No persistence in Memcached** — reboot or node failure = all data lost.
10. **Connection reuse in Lambda**: initialize `redis.Redis(...)` at module level (outside handler), not inside handler.

---

## Common Exam Scenarios

**Q: Store user HTTP sessions shared across multiple EC2 instances?**
→ **ElastiCache Redis** — centralized session store, sub-millisecond reads.

**Q: Gaming app needs real-time leaderboard with player rankings?**
→ **Redis Sorted Set** — `ZADD` scores, `ZREVRANGE` for top N, `ZREVRANK` for player position.

**Q: API response time too slow — querying RDS on every request?**
→ Add **ElastiCache** with **Cache-Aside** pattern. Cache DB responses with TTL.

**Q: Redis vs Memcached for a simple read-heavy caching layer with no sessions?**
→ Either works, but **Memcached** is acceptable (simpler) if you only need basic key-value caching.

**Q: Lambda timeout connecting to ElastiCache?**
→ Lambda must be in the **same VPC** as ElastiCache. Check security group allows inbound 6379 from Lambda's SG.

**Q: Cache hit rate is only 30% — what's wrong?**
→ TTLs too short, OR data never re-read after caching (wrong strategy), OR cache keys not consistent between writes and reads.

**Q: Need to ensure cache is always consistent with the database?**
→ Use **Write-Through** strategy — update both DB and cache on every write.

**Q: Prevent two Lambda instances from processing the same order simultaneously?**
→ **Distributed lock with Redis** using `SET key value NX EX` (atomic SET if Not eXists with Expiry).
