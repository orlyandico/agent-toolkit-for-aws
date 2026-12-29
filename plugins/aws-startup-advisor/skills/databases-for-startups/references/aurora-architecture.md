# Aurora PostgreSQL Architecture, Scaling & Storage

Aurora internals (buffer caches, log applicator, CCM), mixed provisioned/Serverless v2 clusters, I/O-Optimised vs Standard, Serverless v2 scaling behaviour (including instant scaling and express configuration).

**Prerequisites:** This guide assumes familiarity with PostgreSQL concepts and AWS database services. For introductory content, see the [Aurora PostgreSQL documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.AuroraPostgreSQL.html).

**Glossary:** ACU = Aurora Capacity Unit (unit of compute for Serverless v2; 1 ACU ≈ 2 GiB RAM). CCM = Cluster Cache Management. FDW = Foreign Data Wrapper. HNSW = Hierarchical Navigable Small World (graph-based vector index algorithm). LSN = Log Sequence Number. MTR = Mini-Transaction (atomic unit of redo log application). VDL = Volume Durable LSN (highest LSN durably stored). WAL = Write-Ahead Log.

## 1. Aurora PostgreSQL architecture and scaling

### Mixed provisioned/Serverless v2 clusters

Aurora supports mixing provisioned and Serverless v2 instances in the same cluster. This hybrid approach optimises costs for workloads with predictable writes but variable reads.

**Configuration patterns:**

1. **Provisioned writer + Serverless v2 replicas** (most common):
   - Writer: Fixed capacity (e.g., db.r6g.large)
   - Replicas: Scale within cluster's min/max ACU range
   - Use case: Predictable write workload, variable read workload

2. **Serverless v2 writer + Provisioned replicas** (less common):
   - Writer: Scales for variable write workload
   - Replicas: Fixed read capacity

3. **Mixed replicas** (provisioned + Serverless v2):
   - Some replicas fixed for baseline capacity
   - Some replicas scale for burst traffic

**Cost optimisation:**

Example: Provisioned writer (db.r6g.large = $0.192/hour) + Serverless v2 replica (4 ACU average = $0.48/hour) = $490/month vs all-Serverless v2 (8 ACU average) = $701/month. Savings: 30%.

**When to use:**

- Write workload is predictable and steady
- Read workload is variable or spiky
- Want cost predictability for writes, elasticity for reads

**Switching between provisioned and Serverless v2:**

Individual instances can be modified between provisioned and Serverless v2 in place using `modify-db-instance` with `--db-instance-class db.serverless` (or back to a provisioned class like `db.r8g.2xlarge`). The cluster must have a `ServerlessV2ScalingConfiguration` set. The modification causes a brief restart of the affected instance but does not require deleting and recreating it.

**Constraints:**

- `ServerlessV2ScalingConfiguration` (min/max ACU) applies to all Serverless v2 instances in the cluster
- Cannot set different ACU ranges per Serverless v2 instance
- Provisioned instances unaffected by cluster's ACU configuration

**Decision criteria:**

- Monitor writer ACU usage for 30 days
- If writer consistently stays within narrow range (e.g., 4-6 ACU): Consider provisioned writer
- If writer varies significantly (e.g., 2-15 ACU): Stay with Serverless v2 writer

CCM is not supported for Serverless v2 instances — see CCM subsection below for implications on failover.

**Aurora provisioned features not supported in Serverless v2:**

1. **Database Activity Streams (DAS):** Cannot audit database activity at database level. This is the usual blocker for regulated workloads choosing Serverless v2 — if DAS is a compliance requirement, the writer must be provisioned. See the DAS subsection in `performance-and-operations.md` for the recommended architecture and the Standard Chartered reference.
2. **Cluster Cache Management (CCM):** No cache pre-warming for failover (Aurora PostgreSQL only)
3. **Aurora Auto Scaling:** Cannot automatically add/remove read replicas based on CPU usage (not needed - Serverless v2 scales capacity instead)

**Features that work but require sufficient capacity:**

Some Aurora features work with Serverless v2 but may cause performance issues or out-of-memory errors if the capacity range is too low:

- Memory-intensive workloads
- Large connection pools
- Complex queries with large result sets

Recommendation: Set minimum ACU high enough to accommodate feature memory requirements. Monitor for out-of-memory errors and increase capacity range if needed.

References:

- [Supported Regions and Aurora DB engines for Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.Aurora_Fea_Regions_DB-eng.Feature.ServerlessV2.html)
- [Requirements and limitations for Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.requirements.html)

### Shared storage with independent compute

Aurora separates computation from storage. All instances connect to the same distributed storage layer, but each compute instance maintains its own independent buffer cache.

- Single shared database managed by distributed storage engine
- Storage redundantly stored on six storage nodes
- Each compute instance attaches to storage over the network
- Minimal time to spin up new reader nodes (attach to existing storage)

### Buffer caches and the log applicator

Each Aurora instance has its own PostgreSQL shared_buffers. Each replica can cache different data based on its workload, and adding read replicas increases total available cache memory. Aurora supports up to 15 read replicas per cluster.

Aurora keeps reader buffer caches current through the **log applicator**. The writer sends the same redo log stream to both the storage nodes and all reader instances. Each reader processes this stream as follows:

1. If the log record refers to a page already in the reader's buffer cache, the reader applies the redo operation to that page in place (modifies the cached page).
2. If the page is not in the reader's buffer cache, the reader discards the log record. The page can be read from shared storage later if needed.

Neither case generates I/O against the storage volume. The log applicator is how Aurora achieves sub-100ms replication lag — readers apply changes to cached pages as they arrive, rather than re-reading pages from storage.

The log applicator does real work on the reader: parsing log records, acquiring latches on buffer pages, applying redo operations, and advancing the Volume Durable LSN (VDL). Under heavy write load on the writer, this consumes CPU and memory on every reader, even readers with no client query traffic. An undersized reader (e.g. a Serverless v2 instance pinned at minimum ACU) may struggle to keep up with the log stream from a heavily loaded writer.

The 2018 Aurora SIGMOD paper specifies the ordering rules: log records are shipped from the writer in mini-transaction (MTR) chunks, applied in LSN order, and applied atomically per MTR to ensure readers see structurally consistent data.

References:

- [Aurora Replicas — AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/aurora-replication-options/aurora-replicas.html)
- [Planning I/O in Amazon Aurora — AWS Database Blog](https://aws.amazon.com/blogs/database/planning-i-o-in-amazon-aurora/)
- Verbitski et al. (2018). *Amazon Aurora: On Avoiding Distributed Consensus for I/Os, Commits, and Membership Changes.* SIGMOD 2018. Section 3.2–3.3.

### Cluster Cache Management (CCM)

CCM is a separate, additional mechanism on top of the log applicator. Where the log applicator keeps existing cached pages current, CCM pre-populates the cache with pages the reader doesn't have yet — specifically for failover readiness.

| | Log applicator (all readers, automatic) | CCM (tier-0 only, opt-in) |
|---|---|---|
| Direction | Writer → readers (redo log records) | Reader → writer (bloom filter), then writer → reader (full page contents) |
| What it does | Applies redo operations to pages already in cache; discards records for uncached pages | Pre-populates cache with frequently-used pages the reader hasn't cached |
| Purpose | Cache coherency — keeps cached pages current | Cache warming — fills cache for fast failover |
| Work on reader | Parse log records, apply redo to cached pages | Receive and store full pages |

When CCM is enabled:

1. The tier-0 reader sends a bloom filter of cached buffer addresses to the writer
2. The writer compares blocks and sends frequently-used buffers (usage count > 3) to the reader
3. The reader loads these pages into its buffer cache

CCM affects only replicas with promotion tier priority = 0. Non-designated replicas (tier > 0) still receive the log applicator stream but do not receive CCM page transfers.

Configuration:

- Set `apg_ccm_enabled` cluster parameter to 1
- Set promotion tier priority to 0 for designated failover replica(s)
- Supported for Aurora PostgreSQL 9.6.11+, 10.5+, and later

Verify: `SELECT * FROM aurora_ccm_status();`

**Serverless v2 limitation:**

CCM is not available for Aurora Serverless v2 instances. In mixed clusters:

- Provisioned writer + Serverless v2 replicas: CCM cannot be used
- Serverless v2 writer + Provisioned replicas: CCM cannot be used
- All provisioned instances: CCM works normally

The log applicator still operates on Serverless v2 readers — they receive and process the redo log stream. Only the CCM page pre-population is unavailable.

After failover without CCM, the new writer starts with whatever pages the log applicator had kept current in its cache, but pages it never cached (because it discarded those log records) must be read from storage on demand. This causes performance degradation until the cache warms naturally (minutes to hours depending on working set size).

**Trade-off decision:**

- Fast failover required: Use all-provisioned with CCM
- Cost optimisation priority: Use mixed cluster, accept slower failover (log applicator still operates)
- Both important: Use all-Serverless v2 with promotion tier strategy

### pgvector scaling strategy

- Vector similarity search is read-only, ideal for read replica distribution
- Each replica maintains independent buffer cache for vector indexes
- HNSW indexes benefit from being memory-resident
- Use promotion tier > 0 for read replicas (independent caches)
- Designate 1-2 replicas with tier 0 for CCM/failover
- Do not use CCM replicas for read distribution

Scaling guidance:

Scoped queries (per-user, per-tenant, per-device partitioning):

- Billions of vectors: Aurora/RDS pgvector with table partitioning. Per-partition HNSW or brute-force scan. Scales to hundreds of billions (see Ring case study in vector-and-ai.md).

Global unscoped queries (monolithic HNSW index):

- Up to ~50M vectors: Aurora pgvector with 3-5 read replicas
- 50M-500M vectors: Aurora pgvector with aggressive replica scaling + halfvec
- Above 500M vectors: OpenSearch with sharding (10-30M vectors per shard)

### Cross-AZ latency

- Cross-AZ latency: ~1.6 milliseconds
- Same-AZ latency: ~600 microseconds
- For high-throughput applications (6,000+ queries/second), same-AZ deployment between application and database reduces latency significantly
- Trade-off: Reduced availability (single AZ) vs improved performance
- Cross-AZ data transfer charges apply for traffic between Availability Zones

References:

- [Aurora PostgreSQL cluster cache management](https://aws.amazon.com/blogs/database/introduction-to-aurora-postgresql-cluster-cache-management/)
- [Aurora PostgreSQL auto scaling with cache pre-warming](https://aws.amazon.com/blogs/database/optimize-amazon-aurora-postgresql-auto-scaling-performance-with-automated-cache-pre-warming/)
- [Long-running read queries on Aurora PostgreSQL](https://aws.amazon.com/blogs/database/manage-long-running-read-queries-on-amazon-aurora-postgresql-compatible-edition/)

## 2. Aurora storage configurations

### I/O-Optimised vs Standard

Aurora I/O-Optimised:

- Compute: +30% per instance-hour (provisioned), +33% per ACU-hour (Serverless v2: $0.16 vs $0.12)
- Storage: $0.225/GB-month
- Zero charges for read and write I/O operations
- Write latency improvements, especially noticeable on larger instances
- Best when I/O spending exceeds 25% of total Aurora database spending
- Can save up to 40% on costs for I/O-intensive workloads

Aurora Standard:

- Compute: base rate (e.g. db.r7g.12xlarge = $6.633/hr, Serverless v2 = $0.12/ACU-hr)
- Storage: $0.10/GB-month
- I/O charges: $0.20 per million requests

The 30% compute uplift is consistent across all provisioned instance sizes. The pricing page shows separate rate tables for each configuration (usage type codes: `InstanceUsage:` for Standard, `InstanceUsageIOOptimized:` for I/O-Optimised).

Decision: Total Aurora database spending = storage + I/O + compute (ACU-hours or instance-hours). Calculate hypothetical I/O costs under Standard pricing. If I/O exceeds 25% of the combined total (storage + I/O + compute), I/O-Optimised is the correct choice. The 25% threshold already accounts for the compute and storage premiums.

**Optimized Reads caveat:** the storage configuration also gates the Optimized Reads tiered cache. On a `d` instance (r6gd/r8gd/r6id), the NVMe **tiered cache works only on I/O-Optimised clusters** — a Standard cluster gets Optimized Reads temporary objects but no tiered cache. So if the reason for a `d` instance is the buffer-cache extension (working set larger than RAM, point-query latency), you must also be on I/O-Optimised. If the reason is temp spill on large sorts/joins/builds, Standard is fine. See the Optimized Reads subsection below.

### Switching between configurations

- I/O-Optimised to Standard: Anytime, no restrictions
- Standard to I/O-Optimised: Once every 30 days
- Non-NVMe instances: No downtime when switching
- NVMe-based instances (r6gd, r6id, r8gd): Brief restart required

### Validating I/O-Optimised is correct

**Cost Explorer method (easiest):**

1. Open AWS Cost Explorer, filter by "Amazon Relational Database Service", group by "Usage Type"
2. Identify line items: `Aurora:StorageIOUsage` (I/O), `Aurora:StorageUsage` (storage), `Aurora:ServerlessV2Usage` or `Aurora:InstanceUsage` (compute)
3. Calculate: `I/O cost / (Storage cost + I/O cost + Compute cost)`
4. If >25%, stay with I/O-Optimised. If <25%, switch to Standard.

**CloudWatch method:**

Collect 30 days of `VolumeReadIOPs` + `VolumeWriteIOPs` (Sum) and `VolumeBytesUsed` (Average). Calculate hypothetical Standard I/O cost = `(Total I/O operations / 1,000,000) x $0.20`. Compare against total spend including compute.

References:

- [Aurora storage configurations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.StorageReliability.html#aurora-storage-type)
- [Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/)

### Optimized Reads (tiered cache + temporary objects)

Aurora Optimized Reads is a property of the NVMe-backed instance classes, not a cluster setting. Provision a `d` instance (r6gd, r8gd Graviton; r6id Intel) and Optimized Reads turns on automatically. It is **not available in Serverless v2** — Serverless v2 has no local NVMe. For workloads that need it, run a provisioned `d` instance; you can switch back to Serverless v2 or a non-`d` class afterwards. Advertised benefit: up to 8x lower query latency and up to 30% cost savings for datasets larger than instance memory.

Two separate capabilities, and the distinction matters:

- **Tiered cache** — extends the buffer cache onto local NVMe, up to 5x instance memory. Transactionally consistent, auto-maintained. I/O-Optimized clusters only. Aurora reduces `shared_buffers` by 4.5% on r6gd/r8gd/r6id to hold the cache metadata. Good for point-query-heavy workloads (payments, dashboards, pgvector nearest-neighbour) whose working set exceeds RAM.
- **Temporary objects** — places PostgreSQL temp files (sort/hash spills, temp tables) on local NVMe instead of the EBS-backed temp volume. Available on **both Standard and I/O-Optimized** clusters. This is the one that unblocks large `CREATE INDEX`/`REINDEX`, `GROUP BY`/`ORDER BY`, CTEs, and window functions (`ROW_NUMBER()`, `ARRAY_AGG`) over big datasets that spill beyond `work_mem`.

**Temp storage: EBS vs NVMe.** By default Aurora's temp storage is an EBS-backed local volume sized at 2x instance memory, monitored via `FreeLocalStorage`. With Optimized Reads temporary objects, temp files move to local NVMe instead — larger and faster, and traffic no longer crosses the network to EBS. On I/O-Optimized, Aurora allocates 2x instance memory for temp objects by default; the dynamic parameter `aurora_temp_space_size` (PostgreSQL 16.8+, 15.12+, 14.17+) resizes this from 2x memory up to 90% of total NVMe capacity with no engine restart — expansion is immediate, shrink waits for temp space to free up. `temp_tablespaces` is set to `aurora_temp_tablespace` (points at NVMe; can't be switched back to EBS). Monitor NVMe with `FreeEphemeralStorage`; the EBS `FreeLocalStorage` rule does not apply once temp objects are on NVMe.

**Migration/backfill pattern.** A large materialised-view build or aggregation that fails on Serverless v2 with temp-storage exhaustion (on-disk sort spill from `ARRAY_AGG`, `ROW_NUMBER()`, big `GROUP BY`) is the canonical case. Raising `work_mem` and disabling parallelism only delays the spill. The fix: run the backfill on a provisioned `d` instance (e.g. db.r6gd/db.r8gd) so temp objects land on NVMe, optionally bumping `aurora_temp_space_size` on an I/O-Optimized cluster, then move back to Serverless v2 for steady-state serving once the build completes.

Version floors: r8gd needs PG 14.12+/15.7+/16.3+/17.4+; r6gd and r6id need 14.9+/15.4+/16.1+. Switching between Standard and I/O-Optimized on an NVMe instance forces an immediate engine restart. Verify in-session with `show temp_tablespaces;` (expect `aurora_temp_tablespace`) and `show shared_preload_libraries;` (expect `aurora_optimized_reads_cache` when tiered cache is on). `EXPLAIN (ANALYZE, BUFFERS)` shows `aurora_orcache_hit` when the tiered cache serves reads.

Reference:

- [Aurora Optimized Reads for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.optimized.reads.html)

## 3. Aurora Serverless v2

### Scaling behaviour

- Configurable minimum: 0 ACU (scale-to-zero, enables auto-pause — $0 compute when paused) or 0.5–128 ACU (always-on minimum)
- Configurable maximum: **1–384 ACU on both Aurora PostgreSQL and Aurora MySQL.** The 384 ceiling is gated on platform version, engine version and Region; read "The 384 ACU ceiling" below before quoting it.
- Increments: 0.5 ACU steps; 0.5 ACU is the minimum billable unit when actively running
- Scale-up: on platform versions 3 and 4, up to 16 ACU is added within one second from any point in the configured range, repeating until the workload is satisfied or the maximum is reached (see "Instant scaling" below). On platform versions 1 and 2, single-digit seconds per increment, with increment size growing as current capacity grows.
- Scale-down: Minutes (conservative to prevent thrashing)
- Connections remain open during scaling (non-disruptive)
- Billing: Per-second ACU consumption
- Cheapest configuration: Set minimum to 0 ACU. Compute cost is $0 when paused; on resume scales to 0.5 ACU (~$0.06/hour Standard, ~$0.08/hour I/O-Optimised). Storage charges ($0.10–$0.225/GB-month) continue regardless.

### The 384 ACU ceiling (both engines as of November 2026)

Aurora Serverless v2 scales to **384 ACU**, up from 256, which is roughly **768 GiB of memory** on a single serverless instance. Aurora PostgreSQL got it on 27 October 2026; **Aurora MySQL followed on 23 November 2026**, so the engine split that existed for four weeks is gone. Three conditions still attach, and they all matter when advising:

- **Platform version 4 required.** Clusters already on PV4 can raise the maximum with **no downtime**. Clusters on older platform versions must first upgrade to PV4, through a pending maintenance action, a stop/start, or a blue/green deployment. Read `ServerlessV2PlatformVersion` from `describe-db-instances` to check. The platform version sets its own ceiling independently of the engine: PV1 caps at 128, PV2 and PV3 at 256, PV4 at 384.
- **Specific engine versions only.** Aurora PostgreSQL: **14.23, 15.18, 16.14, 17.10, 18.4** and higher. Aurora MySQL: **3.14.0** and higher, or **8.4.10** and higher. A cluster on PV4 but an older minor version does not get 384 until it is upgraded. This is the condition most likely to catch a customer out, because the platform version and the engine version are separate upgrades. The user guide is explicit that the usable range is set by whichever of the two is less capable.
- **PV4 is not in every Region.** The user guide publishes the list: 26 Regions as of November 2026, including both GovCloud Regions. PV1 to PV3 cover every Region where Aurora Serverless runs; PV4 does not. Check the Region before promising 384 ACU.

**Scale-to-zero is unaffected.** The floor is still 0 ACU with auto-pause, so the usable range on a qualifying cluster is 0 to 384 on either engine.

**Do not quote 384 as a general Serverless v2 figure.** It is no longer engine-specific, but it is still version- and Region-gated, so the correct general statement is "up to 384 ACU on platform version 4 with a recent engine version, 256 otherwise". The SDK and API reference pages still document the maximum as "256 for recent Aurora versions, or 128 for older versions" and have not been updated; the user guide and the launch posts are the current sources. For a specific cluster and Region, validate with `describe-orderable-db-instance-options --db-instance-class db.serverless` or the console; do not assert from the headline.

**Where this changes advice.** The 128-to-256-to-384 progression has largely dismantled the old "Serverless v2 cannot scale high enough for a serious production workload" objection, and it now applies to MySQL customers too, who until November 2026 had 256 as a real reason to stay provisioned. At 384 ACU the ceiling is above a `db.r8g.24xlarge` on memory, so sizing is rarely the reason to choose provisioned any more. The reasons that remain are about capability, not capacity: **Database Activity Streams and Cluster Cache Management are both unsupported on Aurora Serverless**, which is a hard constraint for regulated customers who need a tamper-proof audit stream. AWS positions the 384 ceiling primarily at agentic AI workloads, where bursts, long idle windows and unpredictable arrival pair with a 0 ACU floor.

For an Aurora MySQL customer specifically, the upgrade needed to reach 384 can be larger than the PostgreSQL one. Aurora MySQL 3.14.0 is a minor upgrade inside the MySQL 8.0-compatible line, but 8.4.10 sits in the MySQL 8.4-compatible line, which is a major version upgrade carrying its own compatibility work. Do not present "upgrade to 8.4.10" as a routine patch.

### Instant scaling (platform versions 3 and 4)

Aurora Serverless v2 adds up to 16 ACU to current capacity within one second, and keeps scaling in those steps toward the configured maximum as demand grows, up to 384 ACU on a qualifying cluster and 256 elsewhere. Instant scaling works at any ACU level inside the configured minimum and maximum, not only from low capacity. In-flight queries are not disrupted while capacity is added.

**Measured, eu-west-1, platform version 4, October 2026.** A 0 ACU / 16 ACU express-configuration cluster held 0.5 ACU while idle, dropped to 0.0 ACU after the 300-second idle window, and then took **18.9 seconds** to accept the first connection. An immediate second connection took **0.8 seconds**. So the real resume penalty ran above AWS's documented "under 15 seconds" — quote 15 to 30 seconds as the planning figure, not 15.

Operational gotcha from the same test: `describe-db-instances` reported `DBInstanceStatus: available` throughout, including while the cluster was actually paused at 0.0 ACU. You cannot detect a paused Serverless v2 instance from the instance status. Use the `ServerlessDatabaseCapacity` CloudWatch metric and look for 0.

**Instant scaling and scale-to-zero are a trade-off, not a package.** Sub-second scaling is measured from a *running* cluster. A cluster at a 0 ACU floor is paused, and the first connection pays a resume penalty before any scaling happens: AWS documents resume as under 15 seconds and recommends setting client `connectTimeout` and `sslResponseTimeout` above 15 seconds with connection retry logic, so budget 15 to 30 seconds. The AWS benchmark that showed 0.5 → 12 ACU in under a second ran with a **0.5 ACU minimum**, never from paused. Never quote "scales in a second" and "costs nothing when idle" as though a single configuration delivers both — pick the floor per database: 0 ACU where a cold start is acceptable, 0.5 ACU where first-request latency matters.

- Enabled by default on platform versions 3 and 4. No parameter, no cluster setting, nothing to switch on.
- Clusters still on platform version 1 or 2 do not get it, and can upgrade directly to version 4.
- Check the version in the console under instance configuration, or read `ServerlessV2PlatformVersion` from the RDS API (`describe-db-instances`).
- The step size moved from 12 ACU/second to 16 ACU/second between the March 2026 blog post and the September 2026 launch. Quote 16 ACU; treat 12 ACU as superseded.

Benchmark evidence from AWS (both Sysbench, Aurora PostgreSQL, platform version 4):

- Scaling speed: min 0.5 ACU / max 12 ACU, `oltp_write_only.lua` load then a simple ordered `SELECT`. `ServerlessDatabaseCapacity` went 0.5 → 12 ACU in under one second.
- Throughput parity: min 4 ACU / max 16 ACU against a provisioned db.r8g.xlarge, 100 tables totalling 16 GiB, 256 threads, write-heavy. The provisioned instance leads for roughly the first 10 seconds because its shared buffer already holds the whole dataset; Serverless v2 closes the gap after about one minute and then matches it for the rest of the run.

What this changes in advice:

- The old objection "Serverless v2 cannot react fast enough to a spike" is obsolete on platform versions 3 and 4, provided the cluster is running. Stop recommending an inflated minimum ACU purely as spike headroom; a 0.5 ACU floor is enough to get sub-second scaling.
- Cold cache, not scaling latency, is now the first-minute constraint. The buffer-cache guidance below still applies: size minimum ACU to keep the working set resident if the first seconds of a burst matter.
- Agentic AI and MCP-server workloads are the canonical fit: bursts of queries, long idle windows, unpredictable arrival. Pair instant scaling with a 0 ACU minimum so the idle windows cost nothing.
- Before quoting instant scaling to a customer, confirm their platform version. A cluster on version 1 or 2 needs an upgrade first, and that is a concrete, small action item.

### Buffer cache during scaling

- Scale-up: Buffer cache expands but starts cold. Frequently accessed data must reload from storage.
- Scale-down: Objects evicted from buffer cache as memory released.
- Set minimum ACU high enough to keep working dataset in buffer cache during idle periods.
- Monitor `BufferCacheHitRatio` (target >99%).

### Zero ACU (auto-pause)

- Requires minimum ACU set to 0
- Pause trigger: No user connections for configurable period (5 minutes to 24 hours)
- Resume time: ~15 seconds (up to 30 seconds if paused >24 hours)
- No compute charges whilst paused (storage charges continue)
- On resume, scales to at least 0.5 ACU (minimum billable unit)
- RDS Proxy prevents auto-pause (maintains persistent connections)
- Logical replication, binlog replication, and global database primary clusters also prevent auto-pause

### Reader scaling

- Readers in promotion tiers 0-1: Scale with the writer. Cannot scale independently.
- Readers in promotion tiers 2-15: Scale independently based on own workload.
- Keep at least one reader in tier 0 or 1 for fast failover.

### Maximum connections

Provisioned PostgreSQL:

```
max_connections = LEAST({DBInstanceClassMemory}/9531392, 5000)
```

Serverless v2 PostgreSQL:

| Min ACU | Max ACU | max_connections |
|---------|---------|-----------------|
| 0 or 0.5 | <=8 | Memory-based |
| 0 or 0.5 | >=16 | 2,000 (capped) |
| >=1 | 16 | 3,360 |
| >=1 | >=32 | 5,000 |

For high-connection workloads, set minimum ACU >= 1. Changing ACU maximum requires a reboot for `max_connections` to take effect.

### Express configuration (create a serverless database in seconds)

A streamlined creation path for Aurora PostgreSQL serverless, generally available since 25 March 2026. Two clicks in the console (Dashboard, then **Create** with the rocket icon), or one API call with `--with-express-configuration`, and the cluster plus its instance are ready to query in seconds.

```
aws rds create-db-cluster --db-cluster-identifier my-express-db \
    --engine aurora-postgresql \
    --with-express-configuration
```

**Tooling caveat (verified October 2026).** `aws-cli` 2.33.26 and standalone `botocore` 1.42.69 do not carry the `WithExpressConfiguration` parameter — the CLI rejects it with `Unknown options: --with-express-configuration`, and `CreateDBCluster` in the botocore model has no such member. Either upgrade the CLI, or call the RDS query API directly with a SigV4-signed POST carrying `Action=CreateDBCluster&WithExpressConfiguration=true`. The same gap affects reads: `describe-db-clusters` through that CLI returns `null` for `VPCNetworkingEnabled` and `InternetAccessGatewayEnabled`, so confirm those from the raw API response instead.

**Verified available in eu-west-1 (October 2026).** A single signed `CreateDBCluster` call with `WithExpressConfiguration=true` and `ServerlessV2ScalingConfiguration` of min 0 / max 16 returned `VPCNetworkingEnabled: false`, `InternetAccessGatewayEnabled: true`, `IAMDatabaseAuthenticationEnabled: true`, `MasterUsername: postgres` with no password supplied, `ServerlessV2PlatformVersion: 4`, engine 17.9 on `default.aurora-postgresql17`, and it created the writer instance (`db.serverless`) in the same call. Cluster and instance were `available` within seconds. The cluster had no DB subnet group and no VPC security groups; the writer endpoint CNAMEd through `*.apgpxy.<region>.rdsrelay.alameda.aws.dev` to three public IPs, which is the multi-AZ gateway. Note the instance itself reports `PubliclyAccessible: false` — reachability is via the relay, not the instance, so do not use that field to reason about exposure. A `psql` connection from outside any VPC, authenticating with a `generate-db-auth-token` token as the password and `sslmode=require`, succeeded against engine 17.9. A 0 ACU minimum is accepted alongside express configuration.

What express configuration sets up for you:

- **No customer VPC, by design.** The cluster is created outside your VPC and reached through a new internet access gateway routing layer, distributed across Availability Zones with the same availability as the cluster. Connections use the PostgreSQL wire protocol from anywhere, with no VPN and no Direct Connect. This is the point of the feature, not a shortcut: the database is directly reachable by agents, coding tools and third-party services such as Vercel and v0.
- **IAM authentication for the master user by default**, so there is no password to handle. This pairs with the public endpoint — it is how a publicly reachable database is secured without a shared secret for every agent that connects. Tokens last 15 minutes; a tool that drops the connection needs a fresh token.
- **Preconfigured defaults you can still change.** Capacity range and cluster identifier are editable at create time; read replicas and parameter groups can be changed afterwards. The result is an ordinary Aurora PostgreSQL serverless cluster, so replicas, automated failover and the rest of the feature set stay available.
- **Three documented ways in** from the Connectivity & security tab: generated code snippets (.NET, Go, JDBC, Node.js, PHP, psql, Python, TypeScript), a pre-populated CloudShell session, and raw endpoints with a **Get token** button for tools that only accept a username and password, such as pgAdmin.

Related launches worth knowing when the topic is "get started fast": Aurora is now in the AWS Free Tier database services, and Aurora PostgreSQL is available through the Vercel Marketplace and v0 by Vercel, plus a Kiro power and the Aurora Postgres MCP server for agent-assisted development.

When to recommend it:

- Agent-reachable databases are the primary case: MCP servers, coding agents, AI app platforms, and anything that needs a Postgres endpoint it can reach directly with an IAM token rather than a VPC path and a secret. Do not present this as a compromise — public endpoint plus IAM auth is the design brief.
- Also good for proofs of concept, demos, ephemeral per-project or per-branch databases, workshops, and anything created on demand.
- The combination of express configuration, instant scaling and a 0 ACU minimum is the answer to "I need a Postgres in seconds that costs nothing when idle and that my agent can reach".
- The real decision is per database, not per customer: agent-reachable through the gateway, or private inside the VPC with normal cluster creation. State it as a choice and let the customer make it. Do not assume a regulated or security-conscious customer rules it out — raise it and ask.

### Migration assessment

Use the official AWS tool to evaluate migration candidates:

- [Aurora Serverless v2 Migration Assessment Tool](https://github.com/aws-samples/sample-aurora-serverless-migration-assessment-tool)

Serverless v2 is a good fit when:

- Variable workload with significant idle periods
- Spiky traffic patterns
- Weighted average utilisation below 25%
- Unpredictable scaling requirements
- Agentic AI, MCP servers and similar burst-then-idle traffic (instant scaling plus a 0 ACU minimum)
- Short-lived databases created on demand (see express configuration above)

Not recommended when:

- Consistent, uniform workload distribution
- High baseline utilisation
- Cost predictability required

Serverless costs ~4x per vCPU vs provisioned instances. Economical only if weighted average < 25% utilisation.

References:

- [Aurora Serverless v2](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
- [Serverless v2 pricing](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/User_DBInstanceBilling.html)
- [How Serverless v2 works](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html)
- [Auto-pause documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html)
- [Scaling documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html#aurora-serverless-v2.how-it-works.scaling)
- [Evaluating provisioned vs Serverless v2](https://aws.amazon.com/blogs/database/evaluating-the-right-fit-for-your-amazon-aurora-workloads-provisioned-or-serverless-v2/)
- [Database parameters impact on scaling](https://aws.amazon.com/blogs/database/understanding-how-certain-database-parameters-impact-scaling-in-amazon-aurora-serverless-v2/)
- [Migration guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.upgrade.html)
- [Requirements and limitations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.requirements.html)
- [Creating an Aurora PostgreSQL DB cluster with express configuration](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/CHAP_GettingStartedAurora.CreatingConnecting.AuroraPostgreSQL.html)

Primary sources for instant scaling and express configuration:

- [Announcing Amazon Aurora PostgreSQL serverless database creation in seconds](https://aws.amazon.com/blogs/aws/announcing-amazon-aurora-postgresql-serverless-database-creation-in-seconds/) — AWS News Blog, 25 March 2026. GA announcement of express configuration. Significant because it removes the setup work, not just the wait: no customer VPC, an internet access gateway for wire-protocol connections from anywhere, IAM auth by default, and `--with-express-configuration` as a one-call CLI path. Use it for "how do I get a Postgres in seconds", per-project and per-branch databases, agent-created databases, and Free Tier or demo questions. Also the source for the Vercel, v0 and Kiro integrations.
- [Faster scaling for Aurora serverless to support agentic AI and other spiky workloads](https://aws.amazon.com/blogs/database/faster-scaling-for-aurora-serverless-to-support-agentic-ai-and-other-spiky-workloads/) — AWS Database Blog. The technical case for instant scaling, with the numbers to quote: 0.5 → 12 ACU in under a second on `ServerlessDatabaseCapacity`, and a 4–16 ACU cluster matching a provisioned db.r8g.xlarge on Sysbench write-heavy throughput after about a minute, the early gap being cold cache rather than scaling speed. Cite this when a customer argues serverless cannot keep up with provisioned, or cannot react to a burst. Its step figure (12 ACU/second) predates the 16 ACU/second launch below.
- [Amazon Aurora serverless now scales faster to support agentic AI and other bursty workloads](https://aws.amazon.com/about-aws/whats-new/2026/08/aurora-serverless-instant-16-acu-scaling/) — What's New, posted 30 September 2026. The current figure: up to 16 ACU added per second, still up to 256 ACU, still scaling to zero when idle. On by default for platform versions 3 and 4; platform versions 1 and 2 upgrade directly to version 4. This is the authority for the step size and for the platform-version gate, so check `ServerlessV2PlatformVersion` before quoting it. Its "up to 256 ACU" figure is superseded by the two launches below.
- [Amazon Aurora serverless now supports up to 384 ACUs](https://aws.amazon.com/about-aws/whats-new/2026/10/aurora-serverless-supports-384-acu/), What's New, posted 27 October 2026. The Aurora PostgreSQL half of the 384 ACU ceiling: a 50% increase on the previous 256, approximately 768 GiB of memory, still scaling down to zero. Requires platform version 4 plus engine version 18.4, 17.10, 16.14, 15.18 or 14.23. No downtime to raise the maximum if the cluster is already on PV4; otherwise a PV4 upgrade arrives as a pending maintenance action. AWS frames the use case as agentic AI.
- [Amazon Aurora serverless for MySQL now supports up to 384 ACUs](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-serverless-mysql-supports-384-acu/), What's New, posted 23 November 2026. Extends the same ceiling to Aurora MySQL-Compatible Edition, four weeks after PostgreSQL. Same 50% increase on 256, same ~768 GiB, same scale-to-zero floor. Supported on **Aurora MySQL 3.14 and 8.4.10 running on platform version 4**. Existing PV4 clusters raise the maximum with no downtime; older platform versions upgrade to PV4 through a pending maintenance action. This is the authority for the MySQL ceiling, and it retires the engine split in any earlier note.
- [How Aurora serverless works](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.how-it-works.html#aurora-serverless-v2.how-it-works.capacity), user guide. The table to trust for capacity ranges: it maps each range (0.5–128, 0.5–256, 0–256, 0–384) to the engine versions that support it on each engine, and a second table maps platform versions 1 to 4 to their ACU ranges. Also carries the current PV4 Region list.
- [Requirements and limitations for Aurora serverless](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.requirements.html), user guide. Now states a flat "minimum of 0 Aurora capacity units (ACU) to a maximum of 384 ACUs, in increments of 0.5 ACU" with no engine split, and carries the list of provisioned features unavailable on serverless, which is where Database Activity Streams and Cluster Cache Management are named. Prefer this over the SDK reference pages, which still say 256 and are stale. Its `describe-orderable-db-instance-options --db-instance-class db.serverless` snippet is the per-Region check.
