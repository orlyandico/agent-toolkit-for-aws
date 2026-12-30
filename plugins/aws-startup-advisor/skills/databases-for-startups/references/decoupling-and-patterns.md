# Database Decoupling & Integration Patterns

Foreign Data Wrappers, API abstraction, event-driven sync, Aurora DSQL limitations, RDS storage internals.

**Glossary:** ACID = Atomicity, Consistency, Isolation, Durability (database transaction guarantees). CDC = Change Data Capture. CRUD = Create, Read, Update, Delete. FDW = Foreign Data Wrapper (PostgreSQL extension for querying remote databases). FK = Foreign Key. IOPS = Input/Output Operations Per Second. PL/pgSQL = PostgreSQL's built-in procedural language for stored functions. RAID 0 = disk striping without redundancy (performance optimisation). WAL = Write-Ahead Log.

## 14. Database decoupling patterns

### Foreign Data Wrappers (FDWs) - short-term

Remote tables accessed as if local using PostgreSQL's `postgres_fdw` extension. Each microservice database maintains an independent cache.

Best for:

- 5 or fewer shared tables
- Reference data with infrequent updates
- Short-term solution whilst building API layer

Disadvantages:

- Creates technical debt if overused
- Requires lifecycle management of FDW definitions
- Still increases load on primary database

Use materialised views for reference data that updates infrequently.

References:

- [Foreign data wrappers for Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.PostgreSQL.CommonDBATasks.Extensions.foreign-data-wrappers.html)
- [Using postgres_fdw](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/postgresql-commondbatasks-fdw.html)
- [Federated query support for Aurora PostgreSQL and RDS for PostgreSQL](https://aws.amazon.com/blogs/database/federated-query-support-for-amazon-aurora-postgresql-and-amazon-rds-for-postgresql/)
- [Materialised views](https://www.postgresql.org/docs/current/rules-materializedviews.html)

### API abstraction layer - long-term

Expose common access patterns as immutable API contracts. Applications consume via API rather than direct database access.

The API itself requires a backing datastore and caching layer. The underlying data must still be propagated using FDWs, event-driven synchronisation, or scheduled replication. The API provides value by standardising access patterns and enabling future flexibility, but operational overhead of data synchronisation remains.

### Event-driven synchronisation - scalable

Applications publish changes to event bus (Kafka, Kinesis, or SQS). Subscribers replicate to domain databases.

Trigger-based alternative: Lambda functions triggered on table updates using PostgreSQL's `aws_lambda` extension.

References:

- [Invoking Lambda from Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/PostgreSQL-Lambda.html)
- [Lambda function and parameter reference](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/PostgreSQL-Lambda-functions.html)

## 29. Aurora DSQL limitations

Aurora DSQL is AWS's distributed, serverless PostgreSQL-compatible database designed for multi-region active-active writes. It is PostgreSQL 16 compatible and the compatibility surface is widening steadily — check the [release notes](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/release-notes.html) before asserting that a feature is absent.

### Missing features

- No PostgreSQL logical replication (WAL streaming). Zero-ETL integrations and any CDC tool that relies on PostgreSQL logical replication (pglogical, Debezium's PG connector, or other subscribers) will not work. Use DSQL's native CDC instead.
- No event triggers (`CREATE EVENT TRIGGER` on DDL) and no `ON TRUNCATE` triggers. Row and statement triggers on `INSERT`, `UPDATE` and `DELETE` are supported; see below.
- No temporary tables. Use CTEs, subqueries, or regular tables with unique names plus cleanup logic.
- No `TRUNCATE`. Use `DELETE FROM`, or `DROP TABLE` plus `CREATE TABLE`.
- No extensions, so no pgvector, no pg_partman, no pg_cron, no postgres_fdw.
- No `CREATE TYPE`, so no custom composite types.
- No geometric types, and no array *column definitions* (array functions work).
- No `SERIAL` or `BIGSERIAL`. Use `GENERATED ALWAYS AS IDENTITY`, or `CREATE SEQUENCE` with a high `CACHE` (65536 or more).
- One database per cluster, named `postgres`. Use schemas or separate clusters for isolation.
- Fixed `C` collation, UTF-8 encoding, UTC system timezone. Set the `TimeZone` parameter to change client-side display only.
- 1-hour connection timeout (hard).

### PL/pgSQL, supported since 19 November 2026

Previously listed here as missing. `CREATE FUNCTION`, `CREATE PROCEDURE`, `CALL` and anonymous `DO` blocks all accept `LANGUAGE plpgsql`, in every Region where DSQL runs. Procedures can contain `COMMIT` and `ROLLBACK` when called at top level. Unsupported constructs raise SQLSTATE `0A000` (`FEATURE_NOT_SUPPORTED`).

| Not supported | Use instead |
|---|---|
| `BEGIN ... EXCEPTION ... END` error trapping | Handle errors in the application layer |
| Explicit cursors: `CURSOR`, `REFCURSOR`, `OPEN`, `FETCH`, `MOVE`, `CLOSE`, `FOR ... IN cursor` | `FOR ... IN query` loops |
| `RAISE LOG`, `RAISE DEBUG` | `RAISE NOTICE`, `RAISE WARNING` |
| System-reserved SQLSTATE codes in `RAISE` (`XX000`, corruption and I/O codes) | User-defined codes such as `P0001` |

**The absent `EXCEPTION` block compounds OCC.** A commit-time serialization failure cannot be caught and retried inside a stored procedure, so retry logic belongs in the application no matter how much logic moves into the database. Raise these two together, never separately.

`ALTER FUNCTION` supports only `RENAME TO`, `OWNER TO` and `SET SCHEMA`.

**Caveat on sources.** The [DSQL SQL Dialect blog](https://aws.amazon.com/blogs/database/dsql-sql-dialect-how-amazon-aurora-dsql-differs-from-single-instance-postgresql/) still lists PL/pgSQL under "Procedural logic, unsupported". It predates the launch. The release notes, the PL/pgSQL user guide page, the What's New post and the supported-SQL table all say supported. Prefer the release notes over any blog for DSQL feature status.

### Triggers, supported since 18 December 2026

Previously listed here as missing. DSQL supports `BEFORE`, `AFTER` and `INSTEAD OF` triggers, row-level and statement-level, on `INSERT`, `UPDATE` and `DELETE`, with `WHEN` conditions, `UPDATE OF` column lists, transition tables (`REFERENCING OLD TABLE` / `NEW TABLE`) and constraint triggers deferrable to commit. `CREATE OR REPLACE TRIGGER`, `ALTER TRIGGER ... RENAME`, `ALTER TABLE ... ENABLE | DISABLE TRIGGER` and `DROP TRIGGER` all work. All Regions, no extra charge.

| Not supported | Use instead |
|---|---|
| Trigger functions in C | PL/pgSQL trigger functions |
| `ON TRUNCATE` triggers (`TRUNCATE` itself is unsupported) | `DELETE` triggers |
| Event triggers on DDL (`CREATE EVENT TRIGGER`) | Track schema changes in the migration tool |

**Ordering differs from PostgreSQL.** DSQL checks primary key and unique constraints at the end of the statement, and foreign keys after the statement's `AFTER` triggers (at commit when deferred). A row-level `AFTER` trigger can therefore run for a row that a constraint later rejects. The statement still fails and writes nothing, but if the trigger function raises an error first, the client gets that error instead of `23505` or `23503`. Applications that branch on those codes must also handle errors raised from trigger functions. `RAISE NOTICE` output already sent and `nextval()` values consumed are not rolled back.

Triggers inherit the PL/pgSQL carve-outs above, so a trigger function cannot trap errors with `EXCEPTION`.

See [Triggers in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-triggers.html).

### Supported — formerly documented here as missing

- **Foreign key constraints** (Aug 2026). Supports `NO ACTION`, `RESTRICT`, `CASCADE`, `SET NULL`, `SET DEFAULT`, `MATCH FULL`/`MATCH SIMPLE`, and deferrable constraints; add to existing tables with `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID`. DSQL checks constraints against storage snapshots during the transaction and resolves conflicts at commit, so there is no `FOR KEY SHARE` blocking as in PostgreSQL. Caveat: FK checks add reads and the touched rows count against the 3,000-row transaction limit, so enforcing referential integrity in the app layer is still a reasonable choice for high-fanout writes.
- **Views** — `CREATE VIEW`, `ALTER VIEW`, `DROP VIEW`.
- **Sequences and identity columns** (Feb 2026), including `ADD GENERATED AS IDENTITY`. UUIDs remain the recommended PK for write distribution; sequences and identity columns need `CACHE` specified.
- **JSON and JSONB** (May/June 2026), with compression on by default.
- Partial indexes (Sept 2026), indexes on expressions, extended statistics via `CREATE`/`ALTER`/`DROP STATISTICS` (Aug 2026), `ALTER TABLE DROP COLUMN`, `CHECK` constraints, `SELECT FOR UPDATE` (no longer requires equality predicates on all PK columns, and works across multiple tables), `SELECT FOR KEY SHARE`.
- Network address types `inet`, `cidr`, `macaddr`, `macaddr8` (18 Nov 2026), usable in primary keys and secondary indexes with the PostgreSQL network functions and operators.
- `ALTER SYSTEM` for a subset of parameters (13 Nov 2026).
- Compression on large `text`, `varchar` and `bpchar` values (Aug 2026), applied only to columns outside a key. Primary key columns and secondary index key columns stay uncompressed.
- Use `CREATE INDEX ASYNC` instead of `CREATE INDEX` for non-blocking index builds, and monitor async DDL via `sys.jobs`.

### Multi-Region topology

A multi-Region cluster is **two active peer Regions plus one witness Region**. Both peers accept reads and writes and present one logical database with strong consistency. The witness stores encrypted transaction logs, holds no encryption keys, has no managed endpoints, and exposes no data to users; it exists to supply transactional quorum when a Region is unavailable. All three Regions must be distinct.

**Intercontinental peering is supported as of 18 November 2026.** An earlier version of this file said both Regions had to sit in the same Region set (North America / Asia Pacific / Europe). That restriction is gone: peer and witness can be chosen from any Region supporting multi-Region clusters, including Regions on different continents.

**Multi-Region is not data residency.** Both active peers hold all the data by design. For a residency requirement, use independent single-Region clusters with no peering, the same conclusion as Aurora Global Database (see `ha-and-dr.md` section 27).

### Monitoring and auditing

**Audit logging, 18 November 2026.** Records DDL, DML, DCL and `SELECT` statements with full statement text, bind parameters, acting PostgreSQL role and IAM identity, timestamp, table name and transaction identifier, delivered as structured JSON to S3 through CloudWatch Vended Logs. One SQL setting to configure, with no log-shipping pipeline and no extension to load. Before this, CloudTrail recorded who connected but not what they did, so this is the answer for regulated customers asking about database audit trails on DSQL. Charged at $0.05 per GB to S3, plus DPU for the added database activity, plus standard S3 charges.

**Statement statistics, 16 November 2026.** Per-statement call counts, planning and execution time, and rows returned or changed. Add the `STATEMENT_STATISTICS` metric group to the cluster, then read it in CloudWatch Database Insights or query it with PromQL in CloudWatch Query Studio. Incurs CloudWatch metrics and logs charges.

Database Insights breaks database load down by SQL statement and wait event, is available on every cluster at no extra cost, and needs no setup. `EXPLAIN ANALYZE VERBOSE` reports DPU consumption per plan node, which is the tool for attributing cost to a query.

### Write throughput and primary key choice

Storage layer upgrades on 19 November 2026 delivered up to 50% higher write throughput for transactional workloads, applied automatically to new and existing clusters at no extra cost. Gains are largest on tables whose primary key always increases, such as a timestamp or a time-ordered ID (ULID, UUIDv7): In tests published with the [launch announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/aurora-dsql-higher-write-throughput/), an audit log table keyed by event time accepted up to 200% more inserts per second.

**Read that as improved tolerance of ascending keys, not a change of recommendation.** The primary key guidance still says to use randomly distributed keys for high write volumes, because a monotonically increasing key directs every new insert to one storage partition. DSQL handles that pattern at high write rates, and now handles it better, but well-distributed keys still perform better overall. Random UUID (`gen_random_uuid()`) remains the documented default. Ascending keys are the right choice for read-mostly or infrequently changed tables, where write distribution matters less, and those are the tables the 19 November gain helps most.

The throughput improvement does not reduce the bill. Write DPU meters bytes written, not operations per second.

Other primary key constraints: maximum combined column size 1 KiB, maximum 8 columns in a primary key or secondary index. A primary key cannot be changed or added after table creation; without one, DSQL assigns a synthetic hidden ID. Sequence `CACHE` must be either 1 or 65536 or higher.

### Native CDC — generally available (8 July 2026)

DSQL's own CDC captures committed row-level changes and publishes JSON records to a Kinesis data stream you create and own; DSQL assumes an IAM role you configure to write to it. It operates at the storage layer, not on the WAL, with no logical replication slots.

- Distinct operation types: `op: "c"` insert, `op: "u"` update, `op: "d"` delete.
- Write-set compaction: one record per row per transaction, reflecting the final committed state. An insert followed by a delete of the same row in one transaction produces no record. For a record per SQL statement, run each statement in its own transaction.
- Captures every user table cluster-wide; no server-side table filtering. Filter downstream on `source.schema` and `source.table`.
- At-least-once delivery — dedupe on `source.txId` + `transaction.record_id` (or `chunk_id` + `index` for fragments). A transaction is complete when the count of distinct `transaction.record_id` values equals `transaction.total_records`.
- `UNORDERED` mode. Records arrive in approximate commit order but ordering is not guaranteed, including for the same primary key across transactions. Use `source.ts_ns` (commit timestamp, nanoseconds) to order; last-writer-wins consumers need delete tombstones that preserve `source.ts_ns`.
- Every table in a CDC stream must have a primary key, otherwise deletes and out-of-order changes can't be correlated to a row.
- A stream is a regional resource, but on a multi-Region cluster one stream captures committed writes from all Regions. Cluster, Kinesis stream, IAM role and caller must share one account and Region.

See [Getting started with CDC in Aurora DSQL](https://aws.amazon.com/blogs/database/getting-started-with-change-data-capture-in-amazon-aurora-dsql/) and [CDC streams](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/cdc-streams.html).

### Transaction limits

- 3,000 rows **modified** per transaction, regardless of secondary index count, and 10 MiB. Applies to INSERT, UPDATE and DELETE. Bulk imports require chunking, and FK checks consume part of the budget. The limit does not apply to rows read, which is the most common misreading: a query scanning a million rows is fine, a statement updating 3,001 is not.
- 5-minute maximum transaction duration, BEGIN to COMMIT.
- DDL and DML must be in separate transactions; one DDL statement per transaction.
- Isolation fixed at Repeatable Read. OCC means commit-time serialization errors, not lock waits, so apps need idempotent retry logic. DSQL **bills the work done by aborted transactions**, so retry volume is a cost line as well as a latency line. `OccConflicts` in CloudWatch tracks it.

### Cluster quotas

| Quota | Default | Adjustable |
|---|---|---|
| Storage per cluster | 10 TiB, up to 256 TiB on request | Yes |
| Single-Region clusters per account per Region | 20 | Yes |
| Multi-Region clusters per account per Region | 5 | Yes |
| Connections per cluster | 10,000 | Yes |
| New connection rate | 100 per second | No |
| Connection burst capacity | 1,000 | No |
| Connection duration | 60 minutes | No |
| Transaction duration | 5 minutes | No |
| CDC streams per cluster | 5 | No |
| Concurrent restore jobs | 4 | No |

The 10 TiB default is the one that bites on sizing conversations: request the increase during design, not after loading data. Connection creation uses a token bucket, so an application that opens a connection per request will exhaust the 1,000 burst and then throttle at 100 per second. Client-side pooling is mandatory, not optional. Errors: `DISK_FULL(53100)`, `TOO_MANY_CONNECTIONS(53300)`, `CONFIGURED_LIMIT_EXCEEDED(53400)`.

### Billing: DPU and storage

Two line items on the bill. No instances, no provisioned capacity, and zero DPU when idle.

```
TotalDPU = ComputeDPU + ReadDPU + WriteDPU
           + MultiRegionWriteDPU (multi-Region clusters only)
           + StreamDPU (CDC enabled only)

ComputeDPU = CPU seconds
WriteDPU   = max(bytes written, 1024) x 0.00004883
ReadDPU    = max(bytes read, 2048)   x 0.00000183105
StreamDPU  = bytes streamed          x 0.0000023283
MultiRegionWriteDPU = WriteDPU, per active peer Region (witness is not charged)
```

Rates from the Price List API (service code `AuroraDSQL`), 24 November 2026:

| Region | DPU | Storage |
|---|---|---|
| us-east-1 | $8.00 per million | $0.33 per GB-month |
| eu-west-1 | $9.50 per million | $0.36 per GB-month |
| eu-west-2 | $9.50 per million | $0.45 per GB-month |

Free tier: first 100,000 DPU and 1 GB storage per month. DSQL usage is eligible for Database Savings Plans.

**The metering rules decide the bill, and most of them round upward:**

- Rows under 128 bytes bill as 128 bytes, on the base table and on every secondary index.
- Reads are metered per storage partition. A partition returning under 128 bytes rounds up to 128, so a query touching four partitions for 50 bytes each bills 384, not 150.
- Write transactions carry a 1,024-byte floor; read transactions a 2,048-byte floor. Below those floors, batching and index rationalisation change nothing.
- Writes also incur ReadDPU for the primary-key uniqueness check.
- Reads bill rows **scanned**, not rows returned. An unindexed filter that scans 100 rows to return 10 bills for 100. This makes index design a direct cost lever in a way it is not on provisioned Aurora.
- Aborted and failed transactions bill for work done, as do background tasks (statistics updates, index maintenance, auto ANALYZE).
- Storage is one logical copy per Region. The three-AZ replication inside a Region is included in the per-GB price, so when comparing against a database that exposes replicas as separate storage (CockroachDB bills three), divide theirs by the replica count.

**Sizing a DSQL estimate requires measured bytes, not QPS.** Row size and secondary index count can move a three-year estimate by more than an order of magnitude at constant QPS, because Write DPU usually dominates. Ask for average row size per table, index count per table, rows written per transaction, rows scanned per read, and statements per transaction. A quote built on assumed row sizes is not a quote. `EXPLAIN ANALYZE VERBOSE` reports DPU per plan node, which is the tool for attribution once a cluster exists.

### When DSQL is appropriate

Transactional CRUD workloads that want zero infrastructure management, horizontal write scale, or multi-Region active-active writes, and whose schema fits the surface above. Foreign keys, views, sequences, JSONB, joins, PL/pgSQL and triggers are all available, so "simple CRUD only" badly understates it. The real constraints are extensions, transaction size, OCC retry handling, and the absence of WAL-based logical replication.

Two requirements DSQL answers that provisioned Aurora cannot, and they come up together: **no single writer** (writes distribute with no designated writer) and **no engine version to upgrade** (serverless, so no major-version upgrade downtime). When a customer names either of those, DSQL is the answer and Aurora Global Database is not, because Global Database has one write Region.

### When DSQL is not appropriate

- Workloads needing pgvector or any other extension
- Workloads using DDL event triggers or trigger functions written in C
- Workloads needing WAL-based logical replication to downstream systems: Debezium, pglogical, Zero-ETL, or a vendor CDC tool that attaches to a replication slot. DSQL's native CDC publishes JSON records to Kinesis instead, so it covers the requirement only when the consumer can read from Kinesis
- Bulk data loading that can't be chunked to 3,000 rows and 10 MiB per transaction
- Temporary tables or custom composite types
- Write paths that cannot be made idempotent, since OCC surfaces conflicts at commit and retry has to live in the application (PL/pgSQL `EXCEPTION` blocks are unavailable)
- Workloads with large rows and many secondary indexes where the byte-metered write cost outruns provisioned Aurora. Model it; do not assume serverless is cheaper.

**Feature status in this section was verified against the release notes on 29 December 2026.** DSQL ships compatibility changes most months, and four claims in earlier versions of this file were wrong by the time they were read (PL/pgSQL, intercontinental multi-Region, partial indexes, triggers). Check the release notes before telling a customer a feature is absent, and distrust blog posts for feature status: they are not revised when a gap closes.

References:

- [Aurora DSQL release notes](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/release-notes.html) (check this first)
- [Aurora DSQL supported SQL features](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-postgresql-compatibility-supported-sql-features.html)
- [PL/pgSQL in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-plpgsql.html)
- [Triggers in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-triggers.html)
- [Aurora DSQL CREATE TABLE supported syntax](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/create-table-syntax-support.html)
- [Aurora DSQL considerations](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/considerations.html)
- [Aurora DSQL migrating from PostgreSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-postgresql-compatibility-migration-guide.html)
- [Cluster quotas and database limits](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/CHAP_quotas.html)
- [How billing works in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/billing-metering.html)
- [Aurora DSQL pricing](https://aws.amazon.com/rds/aurora/dsql/pricing/)
- [Primary keys in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/working-with-primary-keys.html)
- [Multi-Region settings](https://docs.aws.amazon.com/help-panel/aurora-dsql/latest/console/dsql-hlp-multi-region-settings.html)
- [Monitor Aurora DSQL costs with the console and CloudWatch alarms](https://aws.amazon.com/blogs/database/monitor-amazon-aurora-dsql-costs-with-the-aurora-dsql-console-and-cloudwatch-alarms/)
- [Aurora DSQL connections: drivers, strings, and best practices](https://aws.amazon.com/blogs/database/amazon-aurora-dsql-connections-drivers-strings-and-best-practices/)

## 36. RDS storage internals

### EBS volume striping

RDS automatically stripes across multiple EBS volumes in a RAID 0 configuration for performance. The number of volumes depends on storage size and engine:

| Database engine | Storage size | EBS volumes |
|---|---|---|
| Db2, MariaDB, MySQL, PostgreSQL | < 400 GiB | 1 |
| Db2, MariaDB, MySQL, PostgreSQL | 400–65,536 GiB | 4 |
| Oracle | < 200 GiB | 1 |
| Oracle | 200–65,536 GiB | 4 |
| SQL Server | Any | 1 |

Crossing the threshold (e.g. < 400 GiB to >= 400 GiB for PostgreSQL) triggers an I/O-intensive storage modification: RDS provisions four new volumes and transparently migrates data from the single volume. This can take several hours and consume significant IOPS while the instance remains in the `Modifying` state.

References:

- [Amazon RDS DB instance storage](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Storage.html)
- [I/O-intensive storage modifications](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.IOIntensive.html)

### GP2 to GP3 migration

GP2 to GP3 is an online operation with no downtime. The RDS instance enters `storage-optimization` status during the conversion, which can take several hours. Elevated latencies (single-digit milliseconds) may occur during this period. A 6-hour cooldown applies before further storage modifications.

GP3 introduces independently provisionable throughput, which GP2 did not expose. The default throughput values differ:

| Volume type | Throughput |
|-------------|-----------|
| GP2 (>= 334 GiB) | 250 MiB/s (fixed maximum) |
| GP2 (170-333 GiB) | Up to 250 MiB/s (burst) |
| GP2 (<= 170 GiB) | 128 MiB/s (fixed maximum) |
| GP3 (default) | 125 MiB/s |
| GP3 (provisionable) | Up to 2,000 MiB/s |

Customers migrating from GP2 volumes >= 334 GiB who do not explicitly set GP3 throughput will experience a 50% throughput reduction (250 MiB/s to 125 MiB/s).

SQL Server is disproportionately affected because it uses a single EBS volume (see striping table above). Other engines with 4-volume RAID 0 still have 500 MiB/s aggregate throughput at GP3 defaults. SQL Server lands at 125 MiB/s on a single volume — a floor where commit latency becomes visible because transaction log writes are sequential and throughput-bound.

Recommended steps:

1. Record current GP2 volume size, baseline IOPS, and throughput (use CloudWatch `VolumeReadBytes` + `VolumeWriteBytes` to measure actual throughput usage)
2. When modifying to GP3, explicitly set throughput to match or exceed the GP2 baseline (250 MiB/s for volumes >= 334 GiB)
3. Set IOPS to at least 3,000 (GP3 baseline) or match the GP2 baseline (`volume size in GiB x 3`, capped at 16,000)
4. Test on a snapshot-restored instance first if the workload is latency-sensitive
5. Monitor `WriteLatency` and `ReadLatency` CloudWatch metrics after migration

GP3 throughput pricing: baseline 125 MiB/s is included. Additional throughput costs $0.04/provisioned MiB/s-month. Provisioning 250 MiB/s adds $5/month (125 MiB/s additional x $0.04).

SQL Server supports up to 3 additional volumes on `H:`, `I:`, `J:` (explicitly configured, not striped). Each additional volume has its own independent throughput setting — ensure all volumes are configured appropriately during migration.

References:

- [Amazon EBS General Purpose SSD volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)
- [Modifying settings for General Purpose SSD (gp3) storage - Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIOPS.gp3.html)
- [Configure additional storage volumes with Amazon RDS for SQL Server](https://aws.amazon.com/blogs/database/configure-additional-storage-volumes-with-amazon-rds-for-sql-server/)

### Multi-AZ instance block-level replication

RDS Multi-AZ instance deployments use a replication layer installed between the database application and the EBS volumes. This layer intercepts all I/O requests and synchronously replicates writes to a standby instance's EBS volumes in a different AZ. The database has no awareness of this replication — it operates below the filesystem.

The replication layer tracks modified blocks during disconnection events for fast resynchronisation. The standby cannot serve read traffic because the replication layer does not allow mounting the filesystem in read-only mode while replicating.

This is distinct from Aurora's architecture, where storage is a shared distributed layer across 6 storage nodes. In RDS, each instance has its own independent EBS volumes, and the block-level replication layer bridges them.

For Multi-AZ instance deployments, the block-level replication sits on top of the LVM/RAID 0 layout. Each write is intercepted and synchronously replicated to the standby's equivalent EBS volume set.

References:

- [Amazon RDS Under the Hood: Multi-AZ](https://aws.amazon.com/blogs/database/amazon-rds-under-the-hood-multi-az/)
- [Implement high availability in Amazon RDS for SQL Server Web Edition using block-level replication](https://aws.amazon.com/blogs/database/implement-high-availability-in-amazon-rds-for-sql-server-web-edition-using-block-level-replication/)
- [Understanding Burst vs. Baseline Performance with Amazon RDS and GP2](https://aws.amazon.com/blogs/database/understanding-burst-vs-baseline-performance-with-amazon-rds-and-gp2/)
