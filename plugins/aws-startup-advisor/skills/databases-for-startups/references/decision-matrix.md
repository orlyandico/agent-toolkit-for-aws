# Web App → AWS Database Decision Matrix

When a user says "I'm building a web app, what database should I use?", walk through this matrix. Ask what they're building, not what database features they want.

## Aurora serverless scaling facts

- Minimum ACU is 0, not 0.5. Setting minimum to 0 enables auto-pause.
- When paused: compute cost is $0. Only storage charges apply ($0.10–$0.225/GB-month).
- When resuming: scales to 0.5 ACU (the minimum billable unit while actively running).
- 0.5 ACU is what you pay while the database is serving queries, not the floor configuration.
- If a user asks for "zero cost at idle" or "cost nothing when not in use," the answer is auto-pause with 0 ACU minimum — not 0.5 ACU.
- RDS Proxy prevents auto-pause. Do not recommend both together.
- Maximum ACU is **384 on both engines**: Aurora PostgreSQL from October 2026, Aurora MySQL from 23 November 2026. It needs platform version 4, a Region where PV4 is available, and a qualifying engine version (PostgreSQL 14.23, 15.18, 16.14, 17.10 or 18.4; MySQL 3.14.0 or 8.4.10), so confirm before quoting it for an existing cluster. Anything short of that caps at 256. At 384 ACU the memory ceiling is roughly 768 GiB, which is above a `db.r8g.24xlarge`, so capacity is rarely the reason to choose provisioned any more. The reasons that remain are capability: Database Activity Streams and Cluster Cache Management do not run on serverless.

## Simplicity Rule

If one database handles all of the user's stated requirements, recommend that single database — do NOT add a second service. Only recommend a multi-service architecture when the primary database cannot handle a stated requirement. Two services means two sets of ops, two billing dimensions, and data synchronisation overhead. The simpler architecture wins unless there is a concrete, stated need that forces the split.

## Quick-Start Defaults

Most founders building a relational app end up choosing between two PostgreSQL-compatible databases: **Aurora PostgreSQL serverless** and **Aurora DSQL**. Both scale to zero and both speak PostgreSQL. Decide between them with the test below, not with a fixed default.

If the user can't describe their app yet or just wants to start coding, ask one question before recommending: "Do you want a standard PostgreSQL setup that works with every ORM, extension and Postgres tool, or no database to manage at all, in exchange for a few differences from standard PostgreSQL?" If they have no preference, recommend Aurora PostgreSQL serverless for the reasons below. Name DSQL as the alternative and say what would change the answer.

## Aurora PostgreSQL serverless or Aurora DSQL

Apply these steps in order and stop at the first one that decides.

**1. Hard requirements, only when the founder states them.** Never decide this step on a feature the founder might need later.

| Stated requirement | Choose |
| --- | --- |
| pgvector, PostGIS, pg_trgm, pg_partman, pg_cron or any other extension | Aurora PostgreSQL serverless. DSQL supports no extensions |
| A consumer of PostgreSQL logical replication: Debezium, pglogical, Zero-ETL, or a vendor CDC tool that attaches to a replication slot | Aurora PostgreSQL serverless. DSQL has CDC, but it publishes JSON records to Kinesis and has no WAL or replication slots |
| Active-active writes in more than one Region, no single writer, or no engine upgrades ever | Aurora DSQL. Aurora Global Database has one write Region |

**2. The founder's stated preference.** If they ask for one and step 1 doesn't rule it out, recommend it. If step 1 rules it out, name the requirement that does.

**3. The team's skills and stack.** Weigh these when steps 1 and 2 don't decide. Familiarity with the PostgreSQL ecosystem points to Aurora PostgreSQL, because everything that ecosystem assumes works there unchanged.

| Points to Aurora PostgreSQL serverless | Points to Aurora DSQL |
| --- | --- |
| The team knows PostgreSQL and expects its tools to work unchanged: `psql`, `pg_dump`/`pg_restore`, extensions, logical replication, `LISTEN`/`NOTIFY`, pg_stat views | The team wants no database to manage: no instances, no VPC, no engine versions, no failover |
| Migration tools that run several DDL statements in one transaction (Drizzle's `migrate()` is one). DSQL allows one DDL per transaction and no DDL mixed with DML | The team can make write paths idempotent and retry on serialization errors (OCC). DSQL's first-party adapters for Drizzle, Prisma, SQLAlchemy, Tortoise, Flyway and Hibernate help, several with retry built in |
| Batch jobs or backfills that modify more than 3,000 rows or 10 MiB in one transaction, temporary tables, or `TRUNCATE` | A serverless stack (Lambda, IAM auth, no connection passwords) with spiky traffic, where instant scale-to-zero with no resume delay matters |
| The founder has decided to move an existing PostgreSQL database (Supabase, Neon, RDS, self-managed) to AWS. Same engine, fewest changes. Moves off Heroku, Render, Google Cloud or Azure go to their migration skills | A greenfield app with no existing schema, no PostgreSQL-specific tooling habits, and short transactions |
| Building on Amplify Gen 3, whose managed backend is Aurora PostgreSQL already | Cost that should track usage at fine grain. DSQL meters bytes, so model it with real row sizes first (`decoupling-and-patterns.md` section 2) |

The express configuration removes the VPC from Aurora PostgreSQL serverless, so "no VPC" alone no longer decides it. DSQL's remaining operational advantages are no instances, no upgrades and no resume delay after a pause.

Facts that are no longer reasons to avoid DSQL: it supports foreign keys, views, sequences, JSONB, PL/pgSQL functions and procedures, and triggers (since 18 December 2026). Full status in `decoupling-and-patterns.md` section 2.

**When DSQL wins,** the app-type sections below still apply, with a different growth path: no read replicas, RDS Proxy or writer resizing to plan, because DSQL scales reads and writes itself. Availability is Multi-AZ by default and multi-Region by adding a peer. Cost needs the byte-based model, not the ballpark figures quoted for Aurora.

## Stage gates for the default and the growth path

The stages match `architect-for-startups`: **pre-revenue** (1-2 founders, no users), **seed** (2-5 people, under 1K users), **Series A** (5-15 engineers, 1K-100K users) and **Series B+** (15+ engineers, 100K+ users, a platform team). Ask the stage if the conversation doesn't show it. Recommend each item below only once the stage allows it **and** its signal has appeared.

**The always-connected rule decides the cost quote.** An Aurora serverless instance only auto-pauses when nothing holds a connection open. A production database behind an app server with a connection pool, RDS Proxy, logical replication, or a Global Database primary never pauses, so it pays the 0.5 ACU floor for every hour it runs, about $44/month per instance. For an always-connected production database at pre-revenue or seed with a tight budget, RDS PostgreSQL `db.t4g.micro` (about $12/month) is cheaper. Quote the auto-pause figure (storage only while paused) only for databases that go idle: dev, staging, per-branch preview, internal tools, and apps whose functions open a connection per request and close it. A paused instance takes about 15 seconds to resume, so clients need a connect timeout above 15 seconds with a retry.

| Item | Pre-revenue | Seed | Series A | Series B+ |
| --- | --- | --- | --- | --- |
| Primary database | One database, single-AZ, automated daily snapshots | Same, on-demand pricing only | Same engine, hardened | Standard AWS practice |
| Multi-AZ (a reader in a second AZ) | No | Only once paying customers expect uptime; until then the HA plan is restore from snapshot | Yes, for all production databases | Yes |
| Second data store (ElastiCache, OpenSearch, a second database) | No | Only for a stated requirement the primary cannot meet | When measured load or a feature needs it | As needed |
| RDS Proxy | No | No | Only for Lambda connecting to RDS or Aurora. Containers pool in the app. It also stops Aurora from pausing | Same rule |
| Read replicas | No | No | When CloudWatch Database Insights shows reads are the bottleneck | As needed |
| Savings Plans or Reserved Instances | No | No: the baseline is unknown | After 3+ months of stable usage, covering 50-70% of the baseline | Yes |
| Provisioned writer in place of serverless | No | No | When utilisation is steady | Evaluate against serverless |
| Aurora Global Database, multi-Region | No | No | No; use cross-Region backup copies for DR | Only when multi-Region is a real requirement |

The growth paths in the app-type sections below list items in the order to add them. Each one still waits for its stage gate.

## By App Type

### SaaS / Multi-tenant App
Examples: project management tool, CRM, invoicing platform, HR system, analytics dashboard

**Start with:** Aurora PostgreSQL serverless

- PostgreSQL is the standard for SaaS — every ORM, migration tool, and framework supports it
- Shared tables with row-level security (the pool model) for tenant isolation without separate databases. Bridge or silo only for tenants that need per-tenant restore or physical isolation. See `multi-tenant.md`
- Scales to zero when idle (pay ~$0.10-0.225/GB-month storage only)
- Grows to 384 ACUs (roughly 768 GiB of memory) without re-architecting, on a recent engine version running platform version 4

**Growth path** (each step waits for its stage gate above): at seed, nothing to add; the HA plan is restore from snapshot. At Series A, add a reader in a second AZ for failover in about 30 seconds, add RDS Proxy only if Lambda connects to the database, buy a Database Savings Plan after 3 months of stable usage, and move the writer to a provisioned instance when utilisation is steady (about 30% cheaper than serverless). Add read replicas when CloudWatch Database Insights shows reads are the bottleneck. For DR before Series B+, copy backups to a second Region; Global Database only when multi-Region is a real requirement. See `ha-and-dr.md`.

**Ballpark cost:**

- Dev, staging and pre-launch with no traffic: ~$5-15/month (auto-pause, minimal storage)
- First production, app server holding a connection pool: ~$45-60/month on Aurora at the 0.5 ACU floor, or ~$12-15/month on RDS `db.t4g.micro`
- 1K-10K users: ~$50-200/month
- 10K-100K users: ~$200-800/month

### E-commerce / Online Store
Examples: product catalogue, shopping cart, order management, inventory

**Start with:** Aurora PostgreSQL serverless

- Products, orders, inventory, customers are relational data — PostgreSQL handles this naturally
- ACID transactions for order processing (no overselling)
- JSONB columns for flexible product attributes (size, colour, specs) without schema changes
- Full-text search with tsvector for basic product search

**Add when needed:**

- ElastiCache (Valkey) for session storage and cart caching when traffic grows (Series A onward, or a measured bottleneck)
- OpenSearch only if you need faceted search, typo tolerance, or relevance ranking across 100K+ products

**Ballpark cost:**

- Small store (<1K orders/month): ~$15-60/month (the upper end is Aurora at the 0.5 ACU floor behind an always-on app server)
- Growing store (1K-50K orders/month): ~$100-400/month
- Add ElastiCache: +$50-150/month

### Content Site / Blog / CMS
Examples: blog, documentation site, news site, portfolio

**Start with:** Aurora PostgreSQL serverless (or RDS PostgreSQL if you want even simpler)

- Content is structured (posts, authors, categories, tags) — relational fits perfectly
- Auto-pause means near-zero cost for a low-traffic site, but only if nothing holds a connection open (functions that connect per request). Behind an always-on app server with a pool, Aurora pays the 0.5 ACU floor
- RDS PostgreSQL (single-AZ, db.t4g.micro) is cheaper for an always-connected site that doesn't need auto-scaling

**Simpler alternative:** If content is static or near-static, consider S3 + CloudFront (no database at all). Use a static site generator.

**Ballpark cost:**

- Low traffic blog: ~$5-15/month (Aurora, if it pauses between visits), ~$45/month (Aurora behind an always-on app server) or ~$15/month (RDS t4g.micro)
- Medium traffic: ~$30-100/month

### Marketplace / Two-sided Platform
Examples: freelancer marketplace, rental platform, booking system, food delivery

**Start with:** Aurora PostgreSQL serverless

- Complex relational data: users (buyers + sellers), listings, transactions, reviews, messages
- ACID transactions for payments and bookings
- PostgreSQL's JSONB for flexible listing attributes per category

**Add when needed:**

- ElastiCache (Valkey) for real-time availability/inventory caching (Series A onward, or a measured bottleneck)
- OpenSearch for listing search with filters, geo-search, relevance ranking, once PostgreSQL full-text search and PostGIS fall short

**Ballpark cost:**

- Early stage: ~$15-60/month (the upper end is Aurora at the 0.5 ACU floor behind an always-on app server)
- Growing (10K+ users): ~$200-600/month

### Real-time / Chat / Collaboration App
Examples: chat app, collaborative editor, live dashboard, notification system

**Start with:** Aurora PostgreSQL serverless for persistent data (users, channels, message history)

**Pre-revenue and seed:** start with the one database. PostgreSQL `LISTEN`/`NOTIFY` handles fan-out and presence at small user counts.

**Add when the primary database can't keep up** (Series A onward, or a measured bottleneck): ElastiCache (Valkey) or DynamoDB for the real-time layer.

- ElastiCache: Sub-millisecond pub/sub, presence tracking, typing indicators. Best if you need speed.
- DynamoDB: Millisecond reads/writes, auto-scales per-request. Best if you want zero ops and pay-per-message pricing.

**Ballpark cost:**

- Small app: ~$15-60/month (Aurora alone; the upper end is the 0.5 ACU floor behind an always-on app server). Add ElastiCache only when its gate allows it
- Growing: ~$150-500/month

### Gaming / Social App
Examples: mobile game backend, social feed, leaderboards, matchmaking, follower graphs, notifications

**Start with:** DynamoDB — BUT only if access patterns are known and fixed (get profile by ID, get leaderboard by score, get feed by user+time). DynamoDB requires you to design your keys and indexes upfront.

**Do NOT pick DynamoDB when:** the user says they need novel queries, evolving queries, ad-hoc queries, flexible queries, geospatial/proximity queries, or "I don't know what queries I'll need yet." These signal that access patterns will change — use Aurora PostgreSQL serverless instead (SQL handles any query shape without redesigning your data model, and PostGIS handles geospatial).

- Player profiles, game state, social graphs, and feeds are key-value access patterns — DynamoDB handles these natively
- Similar-player matching or content recommendations can use DynamoDB vector indexes on the same table, with no separate vector store
- Single-digit millisecond reads/writes at any scale
- On-demand pricing means zero cost when nobody's playing
- No servers to manage — ideal for small game studios and solo devs

**Add when needed:**

- ElastiCache (Valkey) for real-time leaderboards, matchmaking queues, and session state (Series A onward, or a measured bottleneck)
- Aurora PostgreSQL if you need complex queries (inventory systems with JOINs, transactional data)
- DynamoDB zero-ETL integration with Redshift for analytics and reporting

**Ballpark cost:**

- Small (< 10K DAU): ~$5-25/month (DynamoDB on-demand, mostly free tier)
- Growing (10K-100K DAU): ~$50-300/month
- Add ElastiCache for leaderboards: +$50-150/month

### IoT Dashboard / Time-series App
Examples: sensor monitoring, fleet tracking, metrics dashboard, log analytics

**Start with:** Aurora PostgreSQL serverless with partitioning for most startups, or Amazon Timestream for InfluxDB if the data is purely time-series and the volume justifies a dedicated instance.

- Aurora + pg_partman: Partition by time range, drop old partitions cheaply. Scales to zero when idle. Good when IoT data lives alongside user/device relational data, and the right default when volume is small.
- Timestream for InfluxDB: purpose-built time-series engine, InfluxDB wire protocol (Telegraf, Grafana). Instance-based and billed per DB instance-hour — **no scale to zero**, so a quiet month still costs a full month of compute. Smallest class is `db.influx.large` (2 vCPU / 8 GB). Runs in a VPC.
- Do NOT recommend Timestream for LiveAnalytics: closed to new customer access on 20 June 2025. The serverless pay-per-ingest, hot/cold-tier model people remember was that product.
- On Aurora PostgreSQL 17.11+ or 18.6+, retention stops forcing the engine choice. Keep a hot window in Aurora and tier history to Iceberg or Parquet in S3, then query it through an `aurora_analytics` foreign table on the same connection, joined to the device and customer tables. This removes the usual reason to add a second engine for history. See `aurora-analytics-iceberg.md`.

**Ballpark cost:** Aurora with auto-pause starts at ~$5-15/month for a low-volume project that goes idle; an always-connected ingest path keeps it at the 0.5 ACU floor (~$44/month). Timestream for InfluxDB starts at one full instance-month — get the current rate from the pricing MCP or [the pricing page](https://aws.amazon.com/timestream/pricing/) instead of quoting from memory, and double it for Multi-AZ.

### AI / ML App (RAG, semantic search, recommendations)
Examples: AI chatbot with knowledge base, semantic search, recommendation engine, image similarity

**Start with:** no vector store while volume is small. Under about 1,000 queries a month, put the documents in the prompt. Move to RAG when the documents exceed about 50K tokens, change weekly, need citations, or form separate collections.

**Then:** an Amazon Bedrock Knowledge Base for chunking, embedding and retrieval, with one of these behind it (`vector-and-ai.md` section 1):

- Aurora PostgreSQL serverless with pgvector when the app already runs on Aurora PostgreSQL or the embeddings must be joined to relational data. Same database for users, content and embeddings
- Amazon S3 Vectors when there is no relational database in the stack, the corpus is large, or queries are infrequent. Semantic search only

**If the app already runs on DynamoDB:** DynamoDB vector indexes. The embeddings stay on the existing items and the app calls `SearchVectors`, with no second store. On-demand tables only, eventually consistent, billed per byte written, searched and stored. The app does its own chunking and embedding (`vector-and-ai.md` section 2).

**Growth path:** OpenSearch Serverless for hybrid keyword plus vector search or sustained volume beyond about 50K queries a month. Never for a proof of concept. See `vector-and-ai.md` for selection by data type, scale and AI pattern.

**Ballpark cost:**

- Prompt only: $0 beyond model tokens
- Aurora with pgvector, small index (< 5 GB): ~$30-100/month
- Aurora with pgvector, medium index (5-50 GB): ~$200-600/month
- S3 Vectors: pay per vector stored and per query; price it from the S3 pricing page for the founder's vector count and query rate

## Decision Shortcuts

| Signal in conversation | Recommendation |
|----------------------|----------------|
| "I don't know my future queries" / "novel queries" / "queries will evolve" / "flexible queries" | Aurora PostgreSQL serverless — SQL handles any query shape without redesigning your data model. Do NOT recommend DynamoDB. |
| "I just want to start building" | Ask the one question in Quick-Start Defaults. No preference: Aurora PostgreSQL serverless, with DSQL as the alternative |
| "I need it to be as cheap as possible" | DynamoDB (permanent free tier: 25GB + 25 WCU/RCU), RDS PostgreSQL db.t4g.micro (~$12/month) for an always-connected database, or Aurora with auto-pause for one that goes idle |
| "I'm using DynamoDB already" | Stay on DynamoDB unless you need JOINs or transactions across tables |
| "I need real-time updates" | Aurora for persistence + ElastiCache Valkey for real-time |
| "I have time-series data" | Aurora + pg_partman partitioning (default — scales to zero), or Timestream for InfluxDB at high volume. Not LiveAnalytics: closed to new customers. |
| "my table is huge but I only query recent data" / "history is bloating the database" | Tier it. Hot window in Aurora, history as Iceberg or Parquet in S3, read through an `aurora_analytics` foreign table on the same connection. Needs Aurora PostgreSQL 17.11+ or 18.6+. See `aurora-analytics-iceberg.md`. |
| "can Aurora query our data lake / S3 / Iceberg / S3 Tables?" | Yes, since 30 September 2026, through `aurora_analytics` foreign tables with embedded DuckDB, joined to local tables in a single query. Check the engine version first. Do NOT answer that Aurora cannot read S3, or that reverse ETL is required. See `aurora-analytics-iceberg.md`. |
| "we built reverse ETL to copy lake data into Aurora" | On 17.11+ or 18.6+ that pipeline can go: query in place, or load with `CREATE TABLE AS SELECT` or `MERGE INTO`. See `aurora-analytics-iceberg.md`. |
| "I need vector/AI search" / "I'm building RAG" | Prompt only under ~1K queries a month. Then a Bedrock Knowledge Base on Aurora PostgreSQL with pgvector (app already on Aurora) or S3 Vectors (documents only), or DynamoDB vector indexes when the app already runs on DynamoDB. OpenSearch Serverless for hybrid search at volume |
| "I'm already on PostgreSQL somewhere" / "we're on Supabase or Neon" | Keep it unless they ask to move. If they have decided to move: Aurora PostgreSQL serverless (same engine, fewest changes). Off Heroku, Render, Google Cloud or Azure: `heroku-to-aws`, `render-to-aws`, `gcp-to-aws` or `azure-to-aws` |
| "we know Postgres well" / "we use pg_dump, extensions, logical replication" | Aurora PostgreSQL serverless. Everything the PostgreSQL ecosystem assumes works unchanged |
| "we stream changes to Kafka with Debezium" / "we need CDC" | Aurora PostgreSQL serverless when the consumer reads PostgreSQL logical replication. DSQL CDC also works if the consumer can read from Kinesis |
| "we're building on Amplify Gen 3" | Aurora PostgreSQL, which is what the Amplify Gen 3 backend runs |
| "I don't want to manage anything" | Aurora DSQL for relational data, DynamoDB for key-value access patterns. Aurora serverless still has instances, engine versions and a VPC (unless express) |
| "we need Redis or Valkey that doesn't lose data" | ElastiCache for Valkey 9.0+ with durability: asynchronous writes at no extra charge (up to 10 seconds at risk), synchronous for zero loss (18% more). MemoryDB only if the durable data is written in several Regions or is larger than memory. See `elasticache-and-valkey.md` section 2 |
| "I need MongoDB-like flexibility" | DocumentDB (MongoDB-compatible) or Aurora PostgreSQL with JSONB |
| "I'm a MySQL shop" | Aurora MySQL serverless (same engine, same auto-scaling as Aurora PostgreSQL) |
| "I need multi-region writes" | Aurora DSQL (PostgreSQL-compatible, serverless, 99.999% multi-Region availability). Two active peer Regions plus a witness. Since 18 November 2026 the peers can sit on different continents, so a US plus EU active-active pair **is** possible; an earlier version of this row said it was not. Aurora Global Database is the wrong answer here: it has one write Region. |
| "I need multi-region writes *and* data residency" | These conflict. Both DSQL peers hold all the data, as do all Global Database Regions. Use independent single-Region clusters and route at the application tier. See `ha-and-dr.md` section 1. |
| "we want to avoid a single writer" or "upgrades cause downtime" | Aurora DSQL. No designated writer, and no customer-visible engine version to upgrade. The trade is no extensions, no WAL-based logical replication, a 3,000-row write limit per transaction, and optimistic concurrency, so write paths need idempotent retry. See `decoupling-and-patterns.md` section 2. |
| "how much will DSQL cost?" | Cannot be answered from QPS. DSQL meters bytes, so row size and secondary index count can swing an estimate by more than 10x at constant QPS. Get average row size per table, index count, rows written per transaction, rows scanned per read, and statements per transaction first. Formulas and rates in `decoupling-and-patterns.md` section 2. |
| "What about high availability?" | See `ha-and-dr.md` and the stage gates above. Storage is always replicated across 3 AZs. Before paying customers expect uptime, restore from snapshot is the plan. Add a replica in another AZ at Series A. Multi-Region only when the business requires it. |
| "What if a region goes down?" | See `ha-and-dr.md`. Level 2 (cross-region backups) costs pennies. Level 3 (multi-region active) costs ~2x. DynamoDB Global Tables is the cheapest multi-region option. |
