# AWS Database Essentials for Startups

Simplified reference for the agent. Present infrastructure details (VPC, subnets, security groups) only when the user explicitly asks — otherwise explain concepts in accessible terms.

## Aurora PostgreSQL serverless — The Default Recommendation

Why it's the default:

- PostgreSQL compatibility means every framework, ORM, and tool works out of the box
- Scales from 0 ACU (auto-pause) to **384 ACU** in 0.5 ACU increments (1 ACU ≈ 2 GiB RAM), so up to ~768 GiB of memory. The 384 ceiling applies to both engines as of 23 November 2026 and needs platform version 4 plus a qualifying engine version: PostgreSQL 14.23, 15.18, 16.14, 17.10 or 18.4; MySQL 3.14.0 or 8.4.10. See the 384 ACU section in `aurora-architecture.md` before quoting it for a specific cluster.
- Auto-pause: scales to zero ACU when idle — pay only storage ($0.10-0.225/GB-month); resumes to 0.5 ACU minimum when active
- Resume from pause: ~15 seconds
- Per-second billing for compute
- Up to 15 read replicas for read-heavy workloads
- 6-way storage replication (durable by default)
- Supports pgvector for AI/vector search, JSONB for flexible schemas, full-text search

What to tell startups:

- "It's PostgreSQL that auto-scales and can pause when you're not using it"
- "You won't outgrow it until you're well past Series B"
- "Migration from any PostgreSQL host is straightforward — it's the same engine"

When NOT to recommend Aurora:

- Budget under $10/month and traffic is minimal → RDS PostgreSQL db.t4g.micro (~$13/month)
- Purely key-value access patterns with no JOINs → DynamoDB
- Need zero-ops with pay-per-request → DynamoDB

### Cost Optimisation Tips (share when relevant)

- I/O-Optimised storage: switch when I/O costs exceed 25% of total Aurora spend (saves up to 40%)
- Reserved capacity: Database Savings Plans give up to 35% discount (1-year, no upfront). Series A onward only, after 3+ months of stable usage
- Mixed clusters: provisioned writer + Aurora serverless readers saves ~30% when write load is steady
- Auto-pause: set minimum ACU to 0 for dev, staging and preview environments. A production database behind a connection pool never pauses, so quote it at the 0.5 ACU floor

## DynamoDB — When You Want Zero Ops

Best for:

- Simple key-value or document access patterns
- Serverless architectures (Lambda + API Gateway + DynamoDB)
- Session stores, user profiles, game state, IoT device data
- Apps where you access data by a known key, not by complex queries
- Similarity search on the same items: vector indexes (since August 2026) store embeddings as an attribute and search them with `SearchVectors`, so a DynamoDB app needs no separate vector database. On-demand tables only, eventually consistent (`vector-and-ai.md` section 2)

What to tell startups:

- "No servers, no scaling decisions, no maintenance windows"
- "You pay per read/write — pennies at startup scale"
- "If you need JOINs or complex queries across tables, PostgreSQL is better"

Pricing model:

- On-demand: $1.25 per million writes, $0.25 per million reads
- Free tier: 25 GB storage + 25 WCU/RCU (enough for small apps permanently)

When NOT to recommend:

- Complex queries, JOINs, aggregations → Aurora PostgreSQL
- Full-text search → Aurora PostgreSQL or OpenSearch
- Reporting/analytics on DynamoDB data → use DynamoDB zero-ETL integration with Redshift (don't move to Aurora just for analytics)

## ElastiCache Valkey — When You Need Speed

Best for:

- Session storage, shopping carts
- Real-time leaderboards, counters
- Caching database query results
- Pub/sub for real-time features (typing indicators, presence)
- Semantic caching for AI apps (cache similar LLM requests to cut cost and latency)

What to tell startups:

- "Use ElastiCache with Valkey — it's the recommended engine, open-source, and fully compatible with Redis commands"
- "Add this when your database queries get slow — cache the hot data"
- "Great for sessions and real-time features"
- "With durability on (Valkey 9.0+), it can be the primary store for key-value data such as agent memory, sessions and leaderboards. Asynchronous durability costs nothing extra. Without it, treat it as a cache in front of Aurora or DynamoDB" (details and limits in `elasticache-and-valkey.md` section 2)

### Valkey Vector Search (Valkey 8.2+)

- Native vector search at microsecond latency — lowest latency vector search on AWS
- Supports up to 32,768 dimensions, HNSW and FLAT indexes
- Up to 99% recall, billions of vectors across a cluster
- Available on all instance types (except data tiering nodes), all regions, no additional cost
- Multi-threaded: more CPUs = linear throughput increase for both queries and ingestion
- Best for: semantic caching, real-time recommendation serving, low-latency similarity search
- Without durability, a restarted node rebuilds vector indexes from the latest snapshot, and non-vector indexes (tags, numeric) need a backfill. With durability on (Valkey 9.0+), the data survives node failures; writes to indexed keys can be throttled to keep the transaction log up to date
- For durable vector search in one Region, use ElastiCache with durability. Use MemoryDB when it must be written in more than one Region

Starting cost: ~$50/month (cache.t4g.micro)

Tip: Always create with cluster mode enabled even if starting with one shard — it's free and lets you scale horizontally later without migration.

## OpenSearch — When You Need Search

Best for:

- Full-text search with typo tolerance and relevance ranking
- Faceted search (filter by price range, category, brand simultaneously)
- Log analytics and observability
- Hybrid search (keyword + vector) at scale

What to tell startups:

- "You probably don't need this at first — PostgreSQL full-text search handles basic search"
- "Add OpenSearch when you have 100K+ searchable items and need facets, fuzzy matching, or relevance tuning"

Starting cost: ~$80/month (t3.small.search)

### Provisioned vs Serverless

- Provisioned: fixed instance types, you manage capacity. Better for steady workloads where you can right-size.
- Serverless: auto-scales compute and storage, pay per OCU (OpenSearch Compute Unit). Better for variable/unpredictable workloads or when you don't want to manage capacity. Minimum ~$700/month (2 OCUs for indexing + 2 for search).
- For most startups: start with provisioned (cheaper at small scale). Consider Serverless only at >1TB or when traffic is highly variable.

## Amazon Timestream — For Time-series Data

**Which Timestream.** There are two products and only one is available to new customers:

- **Timestream for LiveAnalytics** — closed to new customer access on 20 June 2025. Existing customers with an active payer account keep running and can still add users and linked accounts. Do NOT recommend it to anyone starting a new project. The "serverless, pay-per-ingest, automatic hot/cold storage tiers, SQL query engine" description belongs to this product only.
- **Timestream for InfluxDB** — the managed offering for new builds. AWS names it as the alternative with similar functionality.

Timestream for InfluxDB is instance-based, not serverless: billed per DB instance-hour (Single-AZ or Multi-AZ, plus read replica cluster nodes), smallest class `db.influx.large` (2 vCPU / 8 GB). There is **no scale to zero** and no pay-per-ingest tier, so a dev or low-traffic instance still carries a full month of compute. Check current rates with the pricing MCP or the [Timestream pricing page](https://aws.amazon.com/timestream/pricing/) before quoting a figure. Runs in a VPC. Two engine lines exist (InfluxDB 2 and InfluxDB 3) with different query languages — InfluxDB 2 uses Flux/InfluxQL, InfluxDB 3 adds SQL — so confirm which one before giving query guidance.

Best for:

- IoT sensor data, metrics, telemetry
- Application performance monitoring
- Financial tick data

What to tell startups:

- "If your data is ONLY time-series, use Timestream for InfluxDB. If it's mixed with relational data, use Aurora with table partitioning"
- "Unlike Aurora serverless, this doesn't scale to zero — you pay for the instance whether or not anything is writing. For a low-volume side project, Aurora with pg_partman is usually cheaper."
- If the user mentions Timestream's old serverless pay-per-ingest pricing, tell them that was LiveAnalytics and it is no longer open to new customers.

## DocumentDB — For MongoDB Workloads

Best for:

- Teams already using MongoDB who want a managed AWS service
- Document-heavy workloads (content management, catalogues)
- Native vector search for document-centric AI apps

What to tell startups:

- "If you're already on MongoDB, DocumentDB is the easiest AWS path"
- "If you're starting fresh, Aurora PostgreSQL with JSONB gives you document flexibility plus relational power"

## Neptune Analytics — For Graph + Vector

Best for:

- Knowledge graphs, social networks, fraud detection
- GraphRAG — traversing entity relationships to improve AI retrieval
- Any workload where relationships between entities matter

What to tell startups:

- "Use this when your AI needs to understand how things connect — not just what's similar"
- "Most startups don't need a graph database. If you're not sure, you don't need one."

## Aurora DSQL — For Multi-Region Distributed SQL

Best for:

- Globally distributed apps needing strong consistency across regions
- 99.999% multi-region availability requirements
- Active-active writes in multiple regions

Free tier (permanent): 100,000 DPUs + 1 GB storage per month (~700K transactions). Scales to zero when idle.

Availability SLA: 99.99% single-Region, 99.999% multi-Region. PostgreSQL 16 compatible.

DSQL ships PostgreSQL compatibility continuously — check the [release notes](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/release-notes.html) before telling a user a feature is missing. Several widely-repeated DSQL limitations are no longer true.

Still missing (verified against the release notes, 29 December 2026):

- No PostgreSQL extensions (no pgvector, PostGIS, pg_cron, postgres_fdw, etc.)
- No DDL event triggers (`CREATE EVENT TRIGGER`), no `ON TRUNCATE` triggers, and no trigger functions in C. Row and statement triggers are supported (see below)
- No temporary tables. Use CTEs, subqueries, or regular tables with cleanup logic
- No `TRUNCATE`. Use `DELETE FROM`, or `DROP TABLE` plus `CREATE TABLE`
- No PostgreSQL logical replication or WAL access, so zero-ETL integrations and WAL-based CDC tools (pglogical, Debezium's PG connector, any vendor tool that attaches to a replication slot) do not work. DSQL has its own CDC, but it publishes JSON to Kinesis and does not speak the PostgreSQL replication protocol, so consumers must be built for Kinesis
- No geometric types, no array column definitions, no `SERIAL`/`BIGSERIAL` (use `GENERATED ALWAYS AS IDENTITY` or `CREATE SEQUENCE` with `CACHE` 65536 or higher)
- Single database per cluster (named `postgres`); use schemas or separate clusters for isolation
- Fixed `C` collation, UTF-8 encoding, UTC system timezone

Transaction constraints (the most common migration blocker):

- A transaction can modify at most 3,000 rows and 10 MiB, regardless of secondary index count. Applies to INSERT, UPDATE and DELETE, so bulk loads must be chunked. **The limit does not apply to rows read**, which is the usual misreading: scanning a million rows is fine, updating 3,001 is not
- Maximum transaction duration 5 minutes
- DDL and DML require separate transactions, and a transaction can contain only 1 DDL statement
- Isolation is fixed at Repeatable Read
- Optimistic concurrency control, so apps must handle serialization errors with retry logic. Design for low contention: random/UUID primary keys, updates spread across the key range. DSQL bills the work done by aborted transactions, so retry volume costs money as well as latency. Note that PL/pgSQL `EXCEPTION` blocks are unavailable, so the retry has to live in the application and cannot be hidden in a stored procedure
- Connections time out after 1 hour (hard), new connections are capped at 100 per second with a 1,000 burst, so client-side pooling is mandatory
- Storage is capped at 10 TiB per cluster by default, raisable to 256 TiB. Request the increase during design

No longer limitations — do not repeat these:

- **Foreign keys are supported** (since Aug 2026). `NO ACTION`, `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`; `MATCH FULL` and `MATCH SIMPLE`; deferrable constraints; and `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID` to add them to existing tables without blocking. Checks run against storage snapshots and resolve at commit time, so there is no `FOR KEY SHARE` row blocking. Note the tradeoff: FKs add reads and count against the 3,000-row transaction limit, so some teams still enforce referential integrity in the app layer by choice
- **Views are supported** — `CREATE VIEW`, `ALTER VIEW`, `DROP VIEW`, and the `pg_views` catalog view
- **Sequences and identity columns are supported** (since Feb 2026), including `ADD GENERATED AS IDENTITY`. UUIDs are still the recommended primary key for write distribution
- **JSON and JSONB are supported** (May/June 2026), with compression enabled by default
- **PL/pgSQL is supported** (19 November 2026). `CREATE FUNCTION`, `CREATE PROCEDURE`, `CALL` and anonymous `DO` blocks, all `LANGUAGE plpgsql`, in every DSQL Region. Four carve-outs: no `BEGIN ... EXCEPTION ... END` error trapping, no explicit cursors (use `FOR ... IN query`), no `RAISE LOG`/`RAISE DEBUG`, and no system-reserved SQLSTATE codes in `RAISE`. `ALTER FUNCTION` supports only `RENAME TO`, `OWNER TO`, `SET SCHEMA`. The missing `EXCEPTION` block matters most: OCC retry cannot be handled inside a procedure
- **Triggers are supported** (18 December 2026). `BEFORE`, `AFTER` and `INSTEAD OF`; row and statement level; `WHEN` conditions, `UPDATE OF` column lists, transition tables, and constraint triggers deferrable to commit. Trigger functions are PL/pgSQL only, so the PL/pgSQL carve-outs apply. Constraint checks run after `AFTER` triggers, so an app that branches on `23505`/`23503` must also handle errors raised inside trigger functions. See [Triggers in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-triggers.html)
- **Multi-Region clusters can span continents** (18 November 2026). Two active peer Regions plus a witness, chosen from any Regions supporting multi-Region clusters. A US plus EU active-active pair is possible; earlier guidance saying otherwise is wrong
- **Audit logging** (18 November 2026). DDL, DML, DCL and `SELECT` with statement text, bind parameters, PostgreSQL role and IAM identity, timestamp, table and transaction ID, as JSON to S3 via CloudWatch Vended Logs. One SQL setting, no pipeline. $0.05/GB to S3 plus DPU plus S3 charges. This is the answer for regulated customers asking about database audit trails
- **Up to 50% higher write throughput** (19 November 2026), automatic and free on new and existing clusters. Largest gains on ascending primary keys (in tests published with the launch, an audit log table keyed by event time accepted up to 200% more inserts per second). Read this as better tolerance of ascending keys, not a change of recommendation: random keys are still documented as better for high write volumes
- **Network address types** `inet`, `cidr`, `macaddr`, `macaddr8` (18 November 2026), and `ALTER SYSTEM` for a subset of parameters (13 November 2026)
- Also added since early 2026: partial indexes, indexes on expressions, extended statistics (`CREATE STATISTICS`), `ALTER TABLE DROP COLUMN`, `CHECK` constraints via `ADD CONSTRAINT ... NOT VALID`, `SELECT FOR UPDATE` without full-PK equality predicates, `SELECT FOR KEY SHARE`, `ALTER DEFAULT PRIVILEGES`, compression on large non-key `text`/`varchar` values
- `CREATE TYPE` is still unsupported, so custom composite types remain unavailable

Cost: DSQL bills DPU (compute, read, write, multi-Region write, CDC stream) plus storage per GB-month, and **meters bytes, not requests**. eu-west-1 is $9.50 per million DPU and $0.36 per GB-month; us-east-1 is $8.00 and $0.33. Row size and secondary index count can move an estimate by more than 10x at constant QPS, so never quote a DSQL figure from QPS alone. Formulas, rounding floors and the list of inputs to ask for are in `decoupling-and-patterns.md` section 2.

Native CDC — **generally available** since 8 July 2026 (no longer preview):

- Streams committed row-level changes as JSON to a Kinesis data stream you own and configure; DSQL assumes an IAM role to write to it. Bring-your-own-target model
- Distinct operation types: `op: "c"` insert, `op: "u"` update, `op: "d"` delete
- Write-set compaction: one record per row per transaction reflecting the final state. An insert-then-delete of the same row in one transaction emits nothing. If you need a record per SQL statement, put each statement in its own transaction
- Captures all user tables cluster-wide; there is no server-side table filter. Filter downstream on the `source.schema` and `source.table` fields
- At-least-once delivery (dedupe on `source.txId` + `transaction.record_id`) and `UNORDERED` mode (use `source.ts_ns`, the commit timestamp, to establish order). Every CDC table needs a primary key
- On a multi-Region cluster, one stream in any Region captures writes from all Regions

Regions: 20 Regions for single-Region clusters as of late 2026. Verify current coverage with the knowledge MCP rather than quoting a count.

What to tell startups:

- "Generous free tier, scales to zero, and the PostgreSQL feature gap narrowed a lot through 2026: foreign keys, views, sequences, JSONB, PL/pgSQL and triggers are all supported now. The remaining blockers are extensions (no pgvector), the 3,000-row-per-transaction write limit, optimistic concurrency, and no WAL-based replication."
- Choosing between DSQL and Aurora PostgreSQL serverless turns on the founder's preference and the team's PostgreSQL habits more than on features. Use the test in `decision-matrix.md`, "Aurora PostgreSQL serverless or Aurora DSQL".
- "Check whether your ORM loads extensions or runs several DDL statements in one migration transaction. Foreign keys, sequences, PL/pgSQL and triggers are fine now; DSQL has first-party adapters for Drizzle, Prisma, SQLAlchemy, Tortoise, Flyway and Hibernate/JDBC, several with opt-in OCC retry built in."

When NOT to recommend:

- Apps needing pgvector or any other extension → Aurora PostgreSQL
- Apps relying on DDL event triggers, PL/pgSQL `EXCEPTION` blocks or cursors → Aurora PostgreSQL, or refactor that logic into the app
- Apps feeding Debezium, pglogical, Zero-ETL or another consumer of PostgreSQL logical replication → Aurora PostgreSQL
- Bulk-load-heavy workloads that can't chunk to 3,000 rows per transaction
- Read-heavy global apps → Aurora Global Database with read replicas is sufficient

## MemoryDB — Durable In-Memory Across Regions

Since ElastiCache for Valkey 9.0 added durability, single-Region durable in-memory data belongs on ElastiCache. MemoryDB is the answer when:

- Durable in-memory data must be written in more than one Region (ElastiCache durability does not work with Global Datastore)
- The data must be durable and is larger than memory (ElastiCache cannot combine durability with data tiering; MemoryDB offers data tiering on r6gd nodes)
- The founder already runs MemoryDB and it works

How it differs from ElastiCache Valkey:

- MemoryDB is always durable, with a Multi-AZ transaction log. ElastiCache durability is optional: off, asynchronous (no extra charge) or synchronous (18% on node-hours)
- Both run the Valkey engine and support vector search
- ElastiCache has a Serverless option for caching; durable ElastiCache is node-based, like MemoryDB

Vector search capabilities:

- Native vector search (same as ElastiCache Valkey 8.2+)
- HNSW and FLAT indexes, up to 32,768 dimensions
- Microsecond latency, 99%+ recall
- Durable — vector indexes persist through restarts and failovers

Pricing model:

- On-demand nodes: billed per instance-hour (e.g. db.r7g.xlarge ~$0.43/hour in us-east-1)
- Data written: $0.20/GB (first 10 TB/month free)
- No free tier for nodes (unlike DynamoDB or Aurora auto-pause)
- Reserved nodes: up to 55% discount (1-year or 3-year terms)
- Data tiering (r6gd nodes): stores less-accessed data on SSD, up to 60% storage cost savings

Starting cost: ~$315/month (db.r7g.large, single shard with 1 replica)

What to tell startups:

- "For durable in-memory data in one Region, use ElastiCache for Valkey with durability on. MemoryDB is for durable data written in several Regions, or durable data larger than memory"
- "Start with pgvector or ElastiCache Valkey unless you have a proven need for durable sub-millisecond vector search"
- "Neither has auto-pause or a free tier for compute: a durable cluster is at least two nodes running all month"

## Founders already on another database provider

Keep what they run. Do not suggest leaving MongoDB Atlas, Firebase, Supabase, Neon, PlanetScale or any other provider the founder hasn't asked to leave. Answer the question they asked about their current setup.

When they do ask to move:

- **Off Google Cloud, Azure, Heroku or Render:** hand off to `gcp-to-aws`, `azure-to-aws`, `heroku-to-aws` or `render-to-aws`. Those skills own the database move as part of the whole migration.
- **Between AWS databases** (for example RDS PostgreSQL to Aurora): `migration.md`.
- **From another provider to AWS, by the founder's choice:** pick the target with the decision matrix, keeping the same engine where one exists on AWS, so the move needs the fewest application changes.

## Choose Graviton Instances Whenever Possible

When a user is ready to pick instance types or moves beyond Aurora serverless, always recommend Graviton (Arm-based) instances:

- Up to 40% better price-performance than comparable x86 instances
- Up to 60% less energy for the same performance — the single biggest lever for reducing carbon footprint
- Supported across Aurora, RDS, ElastiCache, OpenSearch, DocumentDB, Neptune, and MemoryDB
- Instance families: db.r7g / db.r8g (Aurora/RDS), cache.r7g (ElastiCache), r7g.*.search (OpenSearch)
- No application changes needed — same PostgreSQL/Valkey/OpenSearch engine, just cheaper and greener

What to tell startups:

- "When choosing database instances, look for Graviton families like db.r7g or cache.r7g — the 'r7g' means it's Graviton-powered, cheaper, and uses less energy"
- "Aurora serverless already runs on Graviton, so you get this by default"
- "When you move to provisioned instances, choose db.r7g or db.r8g over db.r6i or db.r5"

## Amazon Cognito — Auth for Your Web App

Startups building web apps need authentication. Cognito is the AWS-native option and often comes up alongside database selection.

### Free Tier (permanent, does not expire after 12 months)

- Essentials tier: 10,000 MAUs free per month (password + social login + passwordless/passkeys)
- Lite tier: 10,000 MAUs free per month (password + social login only)
- Lite tier (pre-Nov 2024 accounts): 50,000 MAUs free per month
- SAML/OIDC federation: 50 MAUs free per month (all tiers)
- Identity pools (federated identities): always free

### Pricing above free tier

- Essentials: $0.015/MAU (flat rate, all tiers)
- Lite: $0.0055/MAU (first 100K), $0.0046/MAU (next 900K), lower at scale
- Plus (threat protection): $0.02/MAU (no free tier)

### What to tell startups

- "Cognito Essentials gives you 10K MAUs free with no expiry"
- "At 100K MAUs on Essentials, Cognito costs ~$1,350/month. Lite tier is ~$495/month for the same scale"
- "Lite tier trades passwordless/passkeys for lower cost — $495/month at 100K MAUs vs $1,350 on Essentials"
- For auth pricing comparisons with third-party providers, refer to the respective provider's documentation

## What NOT to Discuss (Unless Asked)

- VPC configuration, subnets, security groups, NAT gateways
- Instance families and sizes (just say "it auto-scales")
- Replication internals, WAL, buffer cache management
- ACU formulas, max_connections calculations
- Promotion tiers, CCM, I/O-Optimised vs Standard details

Keep it simple. The user wants to build their app, not become a DBA.
