# ElastiCache Valkey & Data Tiering

Durable ElastiCache for Valkey (Valkey 9.0+), Valkey as profile/session store, data tiering 5% threshold, MariaDB/MySQL query cache.

## 20. MariaDB vs MySQL query cache

### Key findings

- MySQL removed query cache entirely in version 8.0 due to scalability issues
- MariaDB retained query cache for backwards compatibility but disabled by default
- Both implementations suffer from mutex contention on multi-core systems
- Query cache doesn't scale well with high-throughput workloads

### Main issues

- Global mutex bottleneck
- Aggressive invalidation on any table modification
- Lock blocking causing query backlogs
- Poor performance on multi-core systems

Modern alternatives: application-level caching (Redis, Memcached) or ProxySQL.

## 19a. Durable ElastiCache for Valkey (Valkey 9.0+)

ElastiCache for Valkey can be a durable data store, not only a cache. Durability writes every change to a Multi-AZ transaction log, so data survives a primary failure, a replica failure, or the loss of every node in a shard. Generally available since June 2026 on Valkey 9.0 and later, and since October 2026 it can be switched on or changed on an existing cluster (which needs encryption in transit enabled).

| Option | Write latency | Data at risk on failure | Price | Use for |
| --- | --- | --- | --- | --- |
| Off (default) | Microseconds | Everything since the last snapshot | Node-hours | Read-through caches, rate-limit counters, anything fetched or recomputed on a miss |
| Asynchronous writes | Microseconds | Up to 10 seconds of acknowledged writes | No extra charge | Session stores, leaderboards, real-time analytics, pre-loaded datasets that are slow to rebuild |
| Synchronous writes | Single-digit milliseconds | None: each acknowledged write is in the log in at least two AZs | 18% on top of the node-hour price | AI agent memory and workflow state, RAG knowledge bases, payment tokens, inventory, player state |

Reads stay in microseconds under every option. Primaries are strongly consistent with synchronous writes; replicas are eventually consistent under both durable options.

**Asynchronous writes can reject writes.** ElastiCache publishes the age of the oldest unpersisted write as the `DurabilityLag` CloudWatch metric. If it reaches 10 seconds, the primary rejects writes until the log catches up, while reads continue. Configure the client to retry writes with exponential backoff (Valkey GLIDE does this).

**Requirements and limits:**

- Valkey 9.0 or later, node-based clusters only. Not available on ElastiCache Serverless.
- Node families R8g, R7g, R6g, M8g, M7g, M6g, C8gn and C7gn. No burstable T nodes and no data tiering nodes, so the smallest durable cluster is two non-burstable nodes running all month, with no scale to zero. Price it from the [ElastiCache pricing page](https://aws.amazon.com/elasticache/pricing/).
- Cluster mode enabled, and Multi-AZ with at least one replica per shard. Encryption at rest is switched on automatically.
- Not supported with Global Datastore, data tiering, Outposts, Local Zones or distributed KV caching.
- Up to 100 MBps of write throughput per primary node. With search indexes configured, writes to indexed keys can be throttled.
- No online migration from self-hosted Valkey or Redis OSS into a durable cluster.

**Startup guidance:**

- Durable Valkey fits key-value and data-structure workloads that need microsecond reads and must not lose data: agent memory, sessions, carts, leaderboards, counters. The whole dataset has to fit in memory, so it is not a replacement for a relational system of record.
- In most apps it is a second data store next to Aurora or DynamoDB, so the stage gates in `decision-matrix.md` still apply.
- Default to asynchronous writes, which cost nothing extra. Choose synchronous writes only when a lost write breaks the application.
- ElastiCache or MemoryDB: for durable in-memory data in one Region, ElastiCache with durability. MemoryDB is the answer when the durable data must be written in more than one Region (ElastiCache durability does not work with Global Datastore), or must be durable and larger than memory (ElastiCache cannot combine durability with data tiering; MemoryDB offers data tiering).

Sources: [Durability in ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/durability.html), [Durability limitations](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Durability.Limitations.html), [Announcing durability for ElastiCache for Valkey](https://aws.amazon.com/blogs/database/announcing-durability-for-amazon-elasticache/), [Changing durability on existing clusters](https://aws.amazon.com/about-aws/whats-new/2026/10/elasticache-changing-durability/), [ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/).

## 21. ElastiCache Valkey as a profile/session store

### When Valkey beats DynamoDB for profile stores

If the data is regenerable (e.g. recomputed hourly from a pipeline) and durability is not required (the application falls back gracefully), Valkey on a flat node cost beats DynamoDB's per-request pricing at high throughput.

DynamoDB costs scale linearly with request volume (per-RRU/WRU). Valkey costs are fixed per node regardless of throughput. At high read/write volumes (thousands of requests per second), the flat cost wins.

Example: 30M profiles at 3 KB, 10M DAU, hourly reads and writes.

- DynamoDB provisioned (2× average, auto-scaling): ~$8,199/month. Writes dominate (3 WRU per 3 KB write).
- ElastiCache Valkey r7g.4xlarge (2 nodes, Multi-AZ): ~$2,038/month on-demand.

Valkey is 75% cheaper in this scenario. Without durability, if both nodes fail the data must be rehydrated from the source pipeline. On Valkey 9.0 and later, asynchronous durability removes that rebuild at no extra node cost, with up to 10 seconds of writes at risk (section 19a).

### Cluster mode: enable at creation

Valkey supports cluster mode (data sharding across multiple nodes). Cluster mode must be enabled at cluster creation — it cannot be added later without creating a new cluster and migrating data.

Recommendation: always create the cluster with cluster mode enabled, even with a single shard. No cost difference, and the horizontal scaling path is available without migration if the dataset grows.

Online resharding (adding/removing shards) works without downtime, though there is a brief performance dip during slot migration.

## 26. ElastiCache data tiering

### How it works

Data tiering and durability cannot be combined on ElastiCache. A dataset that must be durable and is larger than memory needs larger nodes, more shards, or MemoryDB data tiering.

Data tiering extends ElastiCache storage by adding NVMe SSD to DRAM on r6gd node types. Keys always remain in memory. Values are tiered between DRAM (hot) and SSD (cold) using LRU. The advertised use case is workloads where ~20% of data is hot and accessed frequently.

Data tiering works best with values over 600 bytes. Below this threshold, keys consume a disproportionate share of RAM relative to values, and the SSD tier goes underutilised because RAM fills before SSD is meaningfully used.

### The 5% item-count threshold

After a node reaches `maxmemory`, ElastiCache keeps at least 5% of items that can move to SSD with their values in DRAM. From the [data tiering documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/data-tiering.html):

- The threshold counts items, not bytes, so large values can fill DRAM even though only a small share of items keep their values there
- It leaves room to write new data and to move values back from SSD without first removing data
- Below 5%, ElastiCache evicts items if the eviction policy allows it. If the policy can't evict, writes fail with an out-of-memory (OOM) error even when SSD space is free. That includes `noeviction`, and `volatile-lru` or `volatile-lfu` when few keys have a TTL
- Aim for 10-20% of items with values in DRAM, and keep at least 5%. Monitor it as `CurrItems` with dimension `Tier = Memory`, divided by total `CurrItems`. As it approaches 5%, scale out (cluster mode enabled) or scale up (cluster mode disabled)

### Eviction policies

Data tiering supports five eviction policies: `volatile-lru`, `allkeys-lru`, `volatile-lfu`, `allkeys-lfu`, and `noeviction`. With `noeviction`, new writes are blocked when the threshold is hit instead of evicting existing data.

There are only three ways to relieve memory pressure: evict data, prevent new writes (`noeviction`), or add memory (larger nodes). Reducing TTLs to lower overall data volume is the fourth option.

### When data tiering is a poor fit

Data tiering breaks down in two scenarios:

1. Small values (under 600 bytes). Keys always stay in memory. When values are small, keys fill RAM before SSD is meaningfully utilised. The customer pays for SSD capacity they can't use.

2. Highly skewed value sizes. When large and small values coexist, writing a large value to memory forces many small values to SSD (one item in, many items out). The item count in memory drops faster than the bytes freed would suggest. Retrieving those small values later creates SSD throughput pressure — high SSD read volume degrades overall system performance, not just latency.

In both cases, the correct response is usually to move away from data tiering to memory-only nodes (r7g). r7g nodes are often cheaper than r6gd nodes for the same usable DRAM, and eliminating the SSD tier removes the 5% threshold entirely.

### Monitoring: DatabaseMemoryUsagePercentage vs FreeableMemory

`DatabaseMemoryUsagePercentage` shows the percentage of DRAM allocated for customer data that is in use. `FreeableMemory` shows total host memory available, which includes memory reserved for fragmentation, replication, and I/O buffers — this memory is not available for customer data.

A cluster can show `FreeableMemory` > 0 whilst `DatabaseMemoryUsagePercentage` is at 100%. The customer data allocation is full even though the host has free memory. Use `DatabaseMemoryUsagePercentage` to assess whether the cluster is under memory pressure.

### reserved-memory-percent

The `reserved-memory-percent` parameter (default 25%, recommended up to 50% for write-heavy data tiering workloads) controls how much DRAM is reserved for non-data overhead. It does not affect the 5% item-count threshold. These are separate mechanisms.

### SSD throughput

SSD reads are not just a latency concern. If too much data is served from SSD, the entire system's throughput degrades. Workloads that push most values to SSD (because values are small or because large values displace many small ones) will hit throughput limits before they hit SSD capacity limits.

### r6gd node capacity (us-east-1, on-demand)

| Node type | DRAM | Usable DRAM (25% reserved) | SSD | On-demand $/hour |
|---|---|---|---|---|
| cache.r6gd.xlarge | ~26 GB | ~20 GB | ~118 GB | ~$0.79 |
| cache.r6gd.2xlarge | ~52 GB | ~39 GB | ~237 GB | ~$1.58 |
| cache.r6gd.4xlarge | ~105 GB | ~79 GB | ~473 GB | ~$3.16 |
| cache.r6gd.8xlarge | ~209 GB | ~157 GB | ~946 GB | ~$6.32 |

### Workarounds for the 5% threshold

1. Scale up (larger r6gd nodes): more DRAM means more values stay in memory, keeping the item-count ratio above 5%. Doesn't fix the root cause for small-value or skewed workloads.

2. Scale out (add shards): distributes items across more nodes so each node's ratio stays higher. Increases cost proportionally and doesn't eliminate the root cause.

3. Move to memory-only nodes (r7g): eliminates the SSD tier and the 5% threshold entirely. Often cheaper than r6gd for the same usable DRAM. No application changes required. This is the recommended path when data tiering is a poor fit.

4. Shorten TTLs: reduces total data volume, lowering memory pressure. Only viable if the application can tolerate shorter data lifetimes.

5. Normalise value sizes at the application layer: break large values into multiple smaller keys so item counts better reflect memory consumption. Requires application changes and increases key overhead (keys always stay in memory).

### MemoryDB data tiering

MemoryDB uses the same r6gd nodes and the same underlying engine. The ElastiCache documentation describes the 5% item-count threshold for ElastiCache only. Do not present MemoryDB data tiering as a workaround for it until the MemoryDB documentation confirms how MemoryDB behaves. MemoryDB adds durability (multi-AZ transaction log) and incurs higher hourly node costs plus charges for data written to the cluster.

References:

- [Data tiering in ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/data-tiering.html)
- [Managing reserved memory for ElastiCache for Valkey](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/redis-memory-management.html)
- [Engine-specific parameters](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/ParameterGroups.Engine.html)
- [ElastiCache pricing](https://aws.amazon.com/elasticache/pricing/)
