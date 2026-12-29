# PostgreSQL Performance, Monitoring & Operations

pg_stat_statements, Performance Insights, index management, table partitioning, JSONB/GIN indexes, schema change management, time-series patterns, CDC/logical replication.

**Glossary:** AAS = Average Active Sessions. CDC = Change Data Capture (streaming database changes to external systems). GIN = Generalised Inverted Index (PostgreSQL index type for JSONB and full-text search). MVCC = Multi-Version Concurrency Control. TPS = Transactions Per Second. WAL = Write-Ahead Log (PostgreSQL's mechanism for durability and replication).

## 11. PostgreSQL performance analysis and query monitoring

### pg_stat_statements

The `pg_stat_statements` extension tracks execution statistics for all SQL statements. It helps identify slow queries and resource-heavy operations. Enable by adding to `shared_preload_libraries` parameter (requires instance reboot).

```sql
SELECT query, calls, total_exec_time, mean_exec_time, rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

Default `pg_stat_statements.max` is 5000. For high-volume environments, increase to 50000-100000 to capture more unique queries before eviction. Monitor `pg_stat_statements_info.dealloc` to detect evictions — if this value is zero, no statements have been missed.

### Performance Insights

Identifies top SQL queries consuming resources and visualises wait events. Free tier: 7 days of performance data history and 1M API requests/month.

Key metrics in the Top SQL tab:

- Executions/sec
- Rows/exec
- Latency
- Load (AAS - Average Active Sessions)

Red flags in EXPLAIN output:

- Seq Scan on large tables
- High cost estimates
- Large difference between estimated and actual rows
- High buffer reads (disk I/O)
- Nested loops with large datasets

### Commit latency: engine function vs CloudWatch

`CommitLatency` in CloudWatch is an **average**, which hides the tail — the usual complaint from latency-sensitive customers. Use the engine function instead for anything diagnostic.

AWS defines commit latency as the time between the client submitting a commit request and receiving the commit acknowledgement, measured server-side. It is the whole server-side commit path including the storage quorum wait, not the quorum wait alone. State it that way; "the time to reach 4-of-6 quorum" is wrong and a customer who has read the docs will notice.

```sql
-- cumulative commit latency in MICROSECONDS, per database
SELECT * FROM aurora_stat_get_db_commit_latency();
```

Sample it alongside `pg_stat_database.xact_commit` and divide the deltas to get a true mean over any window. This is the measurement to ask for when a customer reports a gap between their application-side COMMIT span and CloudWatch `CommitLatency` — the difference is network round trip, driver and pool overhead, and TLS, none of which the server-side figure contains.

Reference: [aurora_stat_get_db_commit_latency](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora_stat_get_db_commit_latency.html)

### Row lock contention

Row lock contention is a PostgreSQL engine behaviour and occurs independently of Aurora's storage layer. Use that framing early: customers with hot-row serialisation often assume the 4-of-6 quorum write model is the cause, and it is not.

Sustainable throughput for a single hot row is approximately `1 / lock hold time`, where the hold runs from the UPDATE acquiring the row lock until COMMIT completes and waiters wake. Shrinking the number of round trips taken while the lock is held is therefore the highest-value change — one statement with CTEs, or a server-side function, and acquire the lock as late as possible in the transaction.

`Lock:transactionid` is the wait event to look for; AWS attributes increases to `UPDATE`, `SELECT ... FOR UPDATE` or `SELECT ... FOR KEY SHARE` combined with high concurrency, `idle in transaction` sessions holding locks, or long-running transactions.

Both parts of the AWS blog series are public and customer-shareable:

- [Part 1: Understanding row lock contention in PostgreSQL](https://aws.amazon.com/blogs/database/troubleshooting-row-lock-contention-in-amazon-aurora-postgresql-part-1-understanding-row-lock-contention-in-postgresql/) — locking internals, monitoring via system views and functions
- Part 2 — CloudWatch Database Insights lock analysis plus architectural patterns to prevent contention
- [Lock:transactionid wait event](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/apg-waits.locktransactionid.html)

**`synchronous_commit` is not a lever for this.** Aurora PostgreSQL allows it to be disabled cluster-wide, per session, or `SET LOCAL` per transaction, and disabling it means commits no longer wait for the 4-of-6 quorum. That voids durability of acknowledged commits and is indefensible for a ledger or any regulated workload. AWS's own guidance is that grouping transactions and batching commits at the application layer achieves the same throughput gain with proper exception handling. Raise this proactively — customers find the parameter themselves.

### Lock analysis with CloudWatch Database Insights

Lock tree analysis requires Database Insights in **Advanced mode**, which is chargeable. It supports all Aurora PostgreSQL versions (Advanced mode itself needs 14.10/15.5 or later), and also RDS for PostgreSQL — so there is no per-version feature check to do on a current engine.

Lock trees are built from periodic snapshots of `pg_locks` and `pg_stat_activity`, so a lock held for a couple of milliseconds may never appear in one. For short, high-frequency contention, run a `pg_blocking_pids()` sampler alongside it; the two are complementary, not redundant. Pair with `log_lock_waits = on` and `deadlock_timeout` lowered (around 50 ms) for sampling.

References:

- [Analyzing lock trees with CloudWatch Database Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights-Lock-Analysis.html)
- [Deep dive into Aurora PostgreSQL lock analysis with CloudWatch Database Insights](https://aws.amazon.com/blogs/database/deep-dive-into-amazon-aurora-postgresql-lock-analysis-with-cloudwatch-database-insights/)
- [CloudWatch Database Insights modes](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Database-Insights.html)

### Timeouts and overload control

**Assume nothing is set until you check.** Two production Aurora PostgreSQL clusters examined in October 2026 had no `statement_timeout`, no `lock_timeout`, no `idle_session_timeout` and no `client_connection_check_interval`, with `idle_in_transaction_session_timeout` at the Aurora default. On both, that was the largest single gap in the design: a stalled client could hold a row lock indefinitely, and nothing would ever cancel a runaway query.

| Parameter | Kills | Aurora PG 16 default |
|---|---|---|
| `statement_timeout` | One statement. Applies per statement, not per transaction | unset |
| `idle_in_transaction_session_timeout` | Sessions idle inside an open transaction. Releases locks and unblocks vacuum of tuples only that transaction can see | **86400000 ms (24 h)**, effectively unbounded |
| `idle_session_timeout` | Sessions idle outside a transaction (PG 14+) | unset |
| `lock_timeout` | A session waiting too long to acquire a lock | unset |
| `client_connection_check_interval` | Aborts a running query once the kernel reports the client has gone (PG 14+) | unset |
| `transaction_timeout` | The whole transaction, explicit or implicit | **PG 17+ only** |

All of them are dynamic: AWS state "because these timeout parameters are dynamic, you don't need to reboot your database for changes to occur".

**Scope is the trap, and it is counter-intuitive on Aurora.** Verified against `describe-engine-default-parameters` and `describe-engine-default-cluster-parameters` for `aurora-postgresql16` in October 2026: the instance family carries 324 parameters and the cluster family 128, and **every session timeout is instance-family only**. None appears in the cluster parameter group. The only cluster-level matches are `apg_write_forward.idle_in_transaction_session_timeout`, `apg_write_forward.idle_session_timeout` and `rds_aurora.limitless_distributed_deadlock_timeout`, none of which applies to ordinary sessions. So a customer with a custom *cluster* parameter group and no custom *instance* group cannot set any of these through a parameter group without creating and attaching one, and changing the group association needs a reboot.

**`lock_timeout` is in neither family**, so it is reachable only through `SET`, `SET LOCAL`, `ALTER ROLE` or `ALTER DATABASE`. Do not promise it in a parameter group.

Always re-derive scope for the engine version in front of you rather than trusting this table:

```bash
env -u AWS_PROFILE aws rds describe-engine-default-parameters \
  --db-parameter-group-family aurora-postgresql16 --region us-east-1
env -u AWS_PROFILE aws rds describe-engine-default-cluster-parameters \
  --db-parameter-group-family aurora-postgresql16 --region us-east-1
```

**`ALTER ROLE` is the route that works today.** It writes to `pg_db_role_setting`, a catalog table on the shared cluster volume, so it needs no reboot, applies on readers, reverses with `RESET`, and does not pin an RDS Proxy connection (see `connectivity-and-proxy.md`). It applies to new sessions only, so pooled backends keep the old value until they turn over.

Per-role also beats global on correctness. AWS caution that "because a short timeout cancels intentional long-running queries, don't set a short timeout at an instance or database level". Most workloads split cleanly between an application role running sub-millisecond statements and a maintenance or reporting role that legitimately runs for hours.

```sql
ALTER ROLE app     SET statement_timeout = '5s';
ALTER ROLE app     SET idle_in_transaction_session_timeout = '60s';
ALTER ROLE app     SET lock_timeout = '200ms';
```

**Set `log_min_error_statement` to `ERROR` or lower, or timeouts fire silently** and you never learn which query was killed. That converts every timeout into a tuning signal.

**Suggested starting values**, from an Aurora ledger engagement with a hot-row contention profile: `lock_timeout` 100 to 500 ms so waiters fail fast rather than queue; `statement_timeout` derived from the workload's own p99 rather than a round number; `idle_in_transaction_session_timeout` low enough that a stalled client cannot hold a row lock. On a reader, set `statement_timeout` **below `max_standby_streaming_delay`** so a long query is cancelled on a predictable limit instead of by a replication conflict.

**`deadlock_timeout` is a diagnostic lever, not a protective one.** `log_lock_waits` only fires after `deadlock_timeout`, which defaults to 1 second, so a 6 ms lock wait is never logged. Lower it to around 50 ms to make short waits visible for a sampling window. This is the fix for "Performance Insights only catches them now and then and `log_lock_waits` misses them entirely".

**A timeout without a retry policy converts a slow request into a failed one.** Pair every timeout with jittered exponential backoff and a retry cap, on lock timeout, serialisation failure and deadlock. That requires idempotency; if the workload already has idempotency keys the change is additive rather than a redesign. Raise this in the same breath as the timeouts, because adding them alone moves the symptom rather than removing it.

**Timeouts are the backstop. The fix is upstream.** In order of effect: bound concurrency per contended key in the application (a per-key queue, a single in-flight writer, or a small semaphore); isolate connection pools so a burst on hot keys cannot starve everything else; and apply backpressure by returning a retryable "busy" response at the API rather than accepting unbounded work.

**Timeouts cannot rescue a stuck backend, so they are preventive only.** AWS document that `pg_cancel_backend` and `pg_terminate_backend` cannot interrupt a backend inside a non-interruptible section, such as waiting on a lightweight lock or on a storage read or write; the process ignores the signal and stalls, and the only remedy is restarting the engine. Say this plainly: timeouts have to be in place before the incident, not reached for during one.

**The connection ceiling, which is where an unbounded herd actually lands.** `max_connections` defaults to `LEAST({DBInstanceClassMemory/9531392},5000)`, so on any large instance the clamp binds and the ceiling is **5,000 regardless of instance size**. It is static. Raising it is usually wrong, since more backends on a saturated writer makes a thundering herd worse; cap at the proxy instead. Reserved slots: `superuser_reserved_connections` is 3 and **not modifiable** on Aurora, `reserved_connections` (PostgreSQL 16) is 2 and modifiable but static, and `rds.rds_superuser_reserved_connections` does not exist for Aurora at all, being an RDS for PostgreSQL parameter. So `reserved_connections` is the only lever that keeps an operator a way in during a connection storm.

**`work_mem` is allocated per sort, hash and materialise node, not per connection**, which makes it the other half of an overload story. One production cluster was found at 128000 kB, about 125 MB, against a 4 MB community default: one plan with several such nodes, multiplied across a connection storm against a 5,000 ceiling, is an unbounded memory multiplier. Lower the global default and raise it selectively per role or with `SET LOCAL`, rather than leaving a high value applied to every backend.

**One Aurora-specific parameter that blocks commits, and it is easy to miss.** `rds.global_db_rpo` is the only Global Database setting that can hold commits on the primary: when every secondary's RPO lag exceeds the threshold, Aurora blocks commits until one catches up. Default is -1 (disabled). Confirm `SHOW rds.global_db_rpo;` returns -1 before investigating commit latency on a global cluster. The trap for later: leave it disabled in the secondary's parameter group, or a promoted secondary with no healthy peer blocks every commit waiting for one.

**Diagnostic and maintenance sessions need the timeouts explicitly disabled** once they exist, or a long sampler or migration is killed by its own protection:

```bash
PGOPTIONS="-c statement_timeout=0 -c lock_timeout=0 -c idle_in_transaction_session_timeout=0" \
  psql "$WRITER_URL" -c "CALL long_running_diagnostic();"
```

References:

- [Ending long-running queries on RDS and Aurora PostgreSQL](https://repost.aws/knowledge-center/rds-cancel-long-running-queries)
- [Resolve Aurora PostgreSQL lock contention with Database Insights, Part 2](https://aws.amazon.com/blogs/database/resolve-amazon-aurora-postgresql-lock-contention-with-database-insights-part-2/): the timeout parameter set and where to configure it
- [PostgreSQL architecture considerations for application developers, Part 1](https://aws.amazon.com/blogs/database/postgresql-architecture-considerations-for-application-developers-part-1/): `idle_session_timeout` and `client_connection_check_interval`
- [Managing long-running read queries on Aurora PostgreSQL](https://aws.amazon.com/blogs/database/manage-long-running-read-queries-on-amazon-aurora-postgresql-compatible-edition/): `statement_timeout` against `max_standby_streaming_delay` on readers
- [PostgreSQL statement behavior parameters](https://www.postgresql.org/docs/current/runtime-config-client.html#RUNTIME-CONFIG-CLIENT-STATEMENT)

### Cache hit ratio monitoring

Aurora provides native `BufferCacheHitRatio` CloudWatch metric. RDS PostgreSQL does not.

For RDS PostgreSQL, query `pg_stat_database`:

```sql
SELECT
  datname,
  ROUND(100.0 * blks_hit / NULLIF(blks_hit + blks_read, 0), 2) AS cache_hit_ratio
FROM pg_stat_database
WHERE datname NOT IN ('template0', 'template1', 'rdsadmin');
```

### Query monitoring at scale (200K+ TPS)

All database-level logging approaches carry risk at high TPS:

- Network bandwidth shared between Aurora cluster storage and local instance storage
- Log disk overflow causes instance/replica instability
- Monitor with CloudWatch metric: `FreeLocalStorage`

**pgaudit log volume risks:**

The Aurora log volume is separate from the temp storage volume. The temp storage rule of 2x memory and the `FreeLocalStorage` CloudWatch metric do not apply to the log volume. Specific risks:

- No documentation on the size of the log volume
- No CloudWatch metric to monitor log volume usage
- When the log volume fills, the instance may crash
- The log volume is not cleared on reboot
- Storage bandwidth exhaustion possible with high log traffic

Because of these risks, full pgaudit logging should be avoided. Use targeted pgaudit logging only on specific tables not captured through pg_stat_statements sampling. Exclude frequently used tables to reduce overhead.

**Instance-class distinction (verified October 2026).** The separation above holds for Aurora PostgreSQL on **non-burstable** instance classes: AWS documents that "for non-T class instance types, the system writes logs onto a dedicated volume that the system automatically cleans." `FreeLocalStorage` reports the *temp* volume, not that log volume, so on an r-class or m-class writer you cannot monitor audit log volume at all — which is the argument for narrowing pgaudit scope, not a reason to go looking for a dashboard.

Two corollaries that are easy to get wrong:

- **Log-driven local storage exhaustion is scoped to burstable classes.** The AWS troubleshooting article titles that section "Check log files on burstable-performance instance class types" and states excessive logging can exhaust local storage "for only burstable-performance instance class types such as db.t2, db.t3, and db.t4g." Do not cite `FreeLocalStorage` exhaustion as a pgaudit risk on an r-class instance.
- **Log volume size is documented for Aurora MySQL, not Aurora PostgreSQL.** The Aurora MySQL temporary storage table carries a second column, "Additional maximum storage available for log files (GiB)", fixed per instance class and not extendable by moving to a larger class. The Aurora PostgreSQL table has only "Maximum temporary storage available (GiB)". If someone cites a log volume size for Aurora PostgreSQL, they are reading the MySQL table.

`rds.log_retention` (default 3 days) is the one lever that bounds what is retained. Reduce it to reclaim space.

References:

- [How do I troubleshoot local storage issues in my Aurora PostgreSQL-Compatible DB instances?](https://repost.aws/knowledge-center/postgresql-aurora-storage-issue)
- [Temporary storage limits for Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Managing.html)

**Compliance-grade auditing: use Database Activity Streams, not full pgaudit.**

When the driver is a regulator rather than performance troubleshooting, DAS is the right answer and pgaudit is the wrong one. DAS streams activity off the instance to Kinesis instead of writing it to a log volume you cannot measure. The feature itself is free; Kinesis charges for the data stream. DAS requires provisioned instances — it is not available on Serverless v2.

The architectural point that resolves the "the regulator wants everything but all-statement logging is unmonitorable" tension: **capture everything and filter outside the database.** Standard Chartered's Atlas platform does exactly this, and the deck is public: [re:Invent 2021 FSI301, Standard Chartered Bank: Migrating core banking to AWS](https://d1.awsstatic.com/events/reinvent/2021/Standard_Chartered_Bank_Migrating_core_banking_to_AWS_FSI301.pdf). Their stated pipeline: a dedicated DAS role configures Aurora "to ensure the separation of duty"; DAS sends all activity events to Kinesis Data Streams; a stream processor filters to retain only relevant security events; Firehose delivers to Splunk in near-real time. The separation-of-duty detail is the one an auditor asks about.

**Caveat when citing that deck (checked October 2026):** it names Kinesis Data Analytics as the filter stage. Kinesis Data Analytics **for SQL applications** is discontinued — no new applications from 15 October 2025, and AWS began deleting existing applications on 27 January 2026. Cite the deck for the pattern and substitute a current filter stage: Amazon Managed Service for Apache Flink (the direct successor), a Lambda consumer on the Kinesis stream, or a Firehose delivery stream with a Lambda transformation. Raise the substitution unprompted; a regulated customer will check a 2021 reference architecture against current service status.

References:

- [Monitoring Amazon Aurora with Database Activity Streams](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/DBActivityStreams.html)
- [Auditing for highly regulated industries using Amazon Aurora PostgreSQL](https://aws.amazon.com/blogs/database/auditing-for-highly-regulated-industries-using-amazon-aurora-postgresql/)
- [Filter Aurora database activity stream data for segregation and monitoring](https://aws.amazon.com/blogs/database/filter-amazon-aurora-database-activity-stream-data-for-segregation-and-monitoring/)
- [Kinesis Data Analytics for SQL Applications discontinuation](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/discontinuation.html)

#### Recommended approach: pg_stat_statements sampling

Use pg_stat_statements as the primary method with `pg_stat_statements.max` set to 50000-100000. Sample frequently to catch rare queries before eviction. Coverage depends on workload diversity — the module evicts least-executed statements when `pg_stat_statements.max` is reached, so high-cardinality workloads may lose rare queries. Monitor the `dealloc` counter in `pg_stat_statements_info` to detect eviction. Overhead is minimal (shared memory proportional to max entries) unless `track_planning` is enabled on high-concurrency workloads.

For remaining edge cases, use targeted pgaudit logging only on specific tables not captured through sampling. This will not capture rare queries on frequently used tables.

#### Alternative: 100% coverage without database logging

If 100% query coverage is required, application-level logging bypasses database logging entirely and avoids the infrastructure risks:

1. Database driver/connection pool wrapper: Intercept at JDBC/psycopg2/node-postgres layer, send to Kinesis/S3/Kafka async
2. ORM instrumentation: Hook into query execution (Hibernate/SQLAlchemy/Sequelize)
3. Database proxy on application side: pgbouncer/pgpool with query logging to external system
4. Sidecar logging container: Network-level capture in containerised environments

#### VPC Traffic Mirroring

Copies network traffic from Aurora ENI to monitoring appliance. Zero database impact. Parse PostgreSQL wire protocol to extract queries.

Requirements:

- Unencrypted database connections (TLS traffic cannot be inspected)
- Packet processing infrastructure (pgShark, Wireshark with PostgreSQL dissector)

If connections are encrypted, a TLS terminating proxy (Imperva SecureSphere, DataSunrise) can sit inline, but becomes a critical path component.

References:

- [pg_stat_statements for Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_PerfInsights.UsingDashboard.AnalyzeDBLoad.AdditionalMetrics.PostgreSQL.html)
- [aurora_stat_statements function](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora_stat_statements.html)
- [Using pgAudit](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.PostgreSQL.CommonDBATasks.pgaudit.html)
- [Performance Insights](https://docs.aws.amazon.com/prescriptive-guidance/latest/amazon-rds-monitoring-alerting/performance-insights-tools.html)
- [Analysing queries with Top SQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_PerfInsights.UsingDashboard.AnalyzeDBLoad.AdditionalMetrics.html)
- [Troubleshoot local storage issues in Aurora PostgreSQL](https://aws.amazon.com/premiumsupport/knowledge-center/postgresql-aurora-storage-issue/)

## 12. Index management

### Creating indexes without blocking

Standard `CREATE INDEX` acquires an exclusive lock, blocking all writes. Use `CREATE INDEX CONCURRENTLY` for production:

```sql
CREATE INDEX CONCURRENTLY idx_name ON table_name(column_name);
```

Characteristics:

- Allows concurrent reads and writes
- Takes 2-3x longer than standard CREATE INDEX
- Cannot run inside a transaction block
- Can fail if concurrent updates conflict; failed indexes marked INVALID

Monitor progress (PostgreSQL 12+):

```sql
SELECT phase,
       round(100.0 * blocks_done / nullif(blocks_total, 0), 1) AS "% complete"
FROM pg_stat_progress_create_index;
```

### Detecting unused indexes

```sql
SELECT schemaname, tablename, indexname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
  AND indexrelname NOT LIKE 'pg_toast%'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### Rebuilding bloated indexes

```sql
REINDEX INDEX CONCURRENTLY idx_name;
```

Or create new and drop old:

```sql
CREATE INDEX CONCURRENTLY idx_name_new ON table_name(column_name);
DROP INDEX CONCURRENTLY idx_name;
ALTER INDEX idx_name_new RENAME TO idx_name;
```

Find invalid indexes:

```sql
SELECT schemaname, tablename, indexname
FROM pg_indexes
WHERE indexdef LIKE '%INVALID%';
```

References:

- [Rebuilding indexes - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/postgresql-maintenance-rds-aurora/reindex.html)

## 13. Table partitioning

### Range partitioning by month

```sql
CREATE TABLE audit_log (
    id BIGSERIAL,
    created_at TIMESTAMP NOT NULL,
    -- other columns
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE audit_log_2026_01 PARTITION OF audit_log
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE TABLE audit_log_default PARTITION OF audit_log DEFAULT;
```

Partition key must be part of primary key or unique constraints.

### Automated management with pg_partman

```sql
CREATE SCHEMA partman;
CREATE EXTENSION pg_partman SCHEMA partman;

SELECT partman.create_parent(
    p_parent_table := 'public.audit_log',
    p_control := 'created_at',
    p_type := 'native',
    p_interval := '1 month',
    p_premake := 3,
    p_start_partition := '2026-01-01'
);
```

Schedule maintenance with pg_cron:

```sql
CREATE EXTENSION pg_cron;
SELECT cron.schedule('partition-maintenance', '0 3 * * *',
    $$SELECT partman.run_maintenance_proc()$$);
```

Configure retention:

```sql
UPDATE partman.part_config
SET retention = '12 months',
    retention_keep_table = false,
    retention_keep_index = false
WHERE parent_table = 'public.audit_log';
```

### Benefits

- Significantly faster queries through partition pruning (improvement depends on partition count and selectivity — queries touching one partition out of hundreds avoid scanning the rest entirely)
- Reduced buffer cache pressure (only current partition indexes in memory)
- Efficient data retention (drop old partitions instead of DELETE)
- Smaller working set per partition

Verify partition pruning:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM audit_log
WHERE created_at >= '2026-02-01' AND created_at < '2026-03-01';
-- Look for "Partitions pruned: X"
```

References:

- [PostgreSQL table partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Managing partitions with pg_partman](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL_Partitions.html)

## 15. JSONB with GIN indexes

For schema-flexible columns within PostgreSQL:

```sql
CREATE TABLE features (
    id SERIAL PRIMARY KEY,
    metadata JSONB
);

-- Default GIN index
CREATE INDEX idx_metadata ON features USING GIN (metadata);

-- jsonb_path_ops for better containment query performance
CREATE INDEX idx_metadata_path ON features USING GIN (metadata jsonb_path_ops);
```

Querying:

```sql
-- Containment (uses GIN index)
SELECT * FROM features WHERE metadata @> '{"status": "active"}';

-- Key existence
SELECT * FROM features WHERE metadata ? 'priority';

-- Nested attributes
SELECT metadata->'user'->>'name' FROM features
WHERE metadata @> '{"user": {"role": "admin"}}';
```

`jsonb_path_ops` is smaller and faster for containment queries but doesn't support key existence operators (`?`, `?|`, `?&`).

Trade-off: GIN index updates are more expensive than standard B-tree indexes for write operations.

References:

- [PostgreSQL JSONB data type](https://www.postgresql.org/docs/current/datatype-json.html)
- [JSONB indexing with GIN](https://www.postgresql.org/docs/current/datatype-json.html#JSON-INDEXING)

## 16. Schema change management with Liquibase

Liquibase provides database-independent schema change management with version control integration.

Relevant capabilities:

- Procedural code management: Handles triggers, stored procedures, and functions using `runOnChange="true"` flag
- FDW lifecycle management: Version-controls FDW definitions as changesets
- Change detection: Automatically detects modifications and re-applies changed procedures
- Rollback support
- CI/CD integration

The `runOnChange="true"` flag allows modification of triggers, procedures, and FDW definitions without creating new migration files each time.

References:

- [Deploy, track, and roll back RDS database code changes using Liquibase and Jenkins](https://aws.amazon.com/blogs/opensource/rds-code-change-deployment/)
- [Integrate Amazon RDS schema changes into CI/CD pipelines with GitLab and Liquibase](https://aws.amazon.com/blogs/apn/how-to-integrate-amazon-rds-schema-changes-into-ci-cd-pipelines-with-gitlab-and-liquibase/)
- [Liquibase removes database bottlenecks](https://aws.amazon.com/blogs/awsmarketplace/liquibase-removes-database-bottlenecks-for-faster-safer-database-releases/)

## 30. Aurora PostgreSQL analytics offload

### Recommended: Aurora zero-ETL integration with Amazon Redshift

Aurora zero-ETL is a fully managed integration that replicates transactional data from Aurora PostgreSQL to Amazon Redshift in near real-time — no pipelines, no CDC infrastructure, no logical replication slots to manage. AWS handles the replication automatically.

**Requirements:**

- Aurora PostgreSQL 16.4+ or 17.4+
- Source and target must be in the same Region
- All replicated tables must have primary keys
- Source cannot use Aurora Limitless Database
- Requires `aurora.enhanced_logical_replication=1` parameter (set automatically if you let RDS configure during integration creation). This writes all column values to WAL, which may increase IOPS on the source

**Setup:**

1. Create a custom DB cluster parameter group with zero-ETL settings enabled
2. Create an Amazon Redshift Serverless workgroup (or provisioned cluster) as the target
3. Create the zero-ETL integration in the RDS console — specify the Aurora cluster as source, Redshift as target
4. Define data filter patterns (at minimum: `{database-name}.*.*`)
5. Data is available in Redshift within minutes — no ETL code to write or maintain

**Architecture pattern:** Aurora PostgreSQL as the OLTP write-path; Redshift as the analytics/reporting layer. Zero-ETL eliminates the need to build and maintain separate CDC pipelines for append-heavy workloads (IoT readings, metering data, activity logs). Shorten PostgreSQL retention (e.g. 3 months via partition drops) and let Redshift hold the full history.

**Limitations:**

- Source and target must be in the same Region (cross-region not supported)
- DDL changes on source tables can trigger a table resync (table unavailable for querying during resync)
- Two-phase transactions not supported
- If the source is the primary in an Aurora Global Database and fails over, the integration becomes inactive — must delete and recreate
- Some data types not replicated (see AWS docs for the mapping table)

References:

- [Aurora zero-ETL integrations](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.html)
- [Supported Regions and Aurora DB engines for zero-ETL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Concepts.Aurora_Fea_Regions_DB-eng.Feature.Zero-ETL.html)
- [Creating Aurora zero-ETL integrations with Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/zero-etl-setting-up.create-integration-aurora.html)

### Alternative: Logical replication to external analytics stores

If zero-ETL doesn't fit (e.g., target is not Redshift, cross-region needed, or Aurora version < 16.4), use PostgreSQL logical replication to stream changes to an external analytics store.

**Aurora PostgreSQL setup for logical replication:**

1. Set `rds.logical_replication = 1` in the cluster parameter group (requires reboot)
2. Configure `max_replication_slots` and `max_wal_senders` (defaults may be sufficient; increase if running multiple CDC consumers)
3. Grant the `rds_replication` role to the CDC user
4. CDC consumer connects to the Aurora writer endpoint (logical replication requires write access to create and manage replication slots)

**Aurora Global Database compatibility:** Logical replication works on Aurora Global Database writers. Connect to the primary region's writer endpoint. Logical replication operates at the PostgreSQL engine level (WAL streaming), while Global Database's cross-region replication operates at the storage layer — the two mechanisms are independent and coexist.

**WAL management:** Monitor `max_slot_wal_keep_size` to prevent WAL accumulation if the CDC consumer falls behind. A stalled replication slot prevents WAL cleanup, which can fill storage. Set `max_slot_wal_keep_size` to a reasonable limit (e.g. 100GB) so Aurora drops the slot rather than running out of storage.

**If you are already using ClickHouse:** ClickPipes (GA May 2025) is ClickHouse's native CDC connector for PostgreSQL, powered by PeerDB. It uses the same logical replication infrastructure described above. See the [ClickPipes Aurora PostgreSQL source setup guide](https://clickhouse.com/docs/en/integrations/clickpipes/postgres/source/aurora) for configuration.

References:

- [Setting up logical replication for Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Replication.Logical.Configure.html)
- [Using pglogical to synchronise data across instances — Aurora](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Appendix.PostgreSQL.CommonDBATasks.pglogical.html)

## 33. Time-series data in PostgreSQL with partitioning

### Capacity planning

For append-heavy time-series workloads (IoT readings, metering data, sensor data), estimate annual row volume:

```
devices × readings_per_day × 365 = rows/year
```

Example: 200K devices with half-hourly readings = 200,000 × 48 × 365 = ~3.5 billion rows/year.

### PostgreSQL as write-path with analytics offload

PostgreSQL handles billions of rows with range partitioning (by month via pg_partman). Partition pruning skips irrelevant partitions entirely, so queries on recent data only scan the matching partition rather than the full table. Old partitions can be dropped cleanly for retention.

For long-term analytics, offload to Amazon Redshift via zero-ETL integration (Aurora PostgreSQL 16.4+, fully managed, no pipeline code) or via logical replication for other targets. PostgreSQL becomes the write-path and short-term query store; the analytics layer holds the full history.

If PostgreSQL partitioning starts struggling (query planning overhead with hundreds of partitions, vacuum pressure at billions of rows per region), shorten retention in PostgreSQL (e.g. keep 3 months) rather than introducing a separate time-series database. The analytics layer already holds the full history.

### When to consider a dedicated time-series database

- Sub-second aggregation queries across years of data at the source (not offloaded to analytics)
- Downsampling and retention policies more complex than "drop old partitions"
- Native time-series functions (gap filling, interpolation, moving averages) needed at the database layer
- Write throughput exceeds what a single Aurora cluster can handle (hundreds of thousands of inserts per second sustained)

## 35. PostgreSQL logical replication for CDC

### Physical vs logical replication

PostgreSQL has two replication modes. The primary key requirement only applies to one of them.

Physical (streaming) replication operates at the WAL byte level. The primary ships write-ahead log records; the standby replays them as a block-level copy. No schema awareness, no primary key requirement. Everything replicates: tables (with or without primary keys), indexes, sequences, DDL changes. The standby is a byte-for-byte copy of the primary. Aurora read replicas, RDS Multi-AZ standbys, and RDS Multi-AZ cluster readers all use physical replication for HA.

Logical replication decodes WAL into logical change events (INSERT, UPDATE, DELETE) using PostgreSQL's logical decoding framework (built into core since version 10). The source creates a publication; each consumer connects via a subscription and receives changes through the `pgoutput` output plugin.

| | Physical replication (HA) | Logical replication (CDC) |
|---|---|---|
| Primary key required | No | Yes, for UPDATEs/DELETEs |
| DDL replicated | Yes (byte-level) | No |
| Sequences replicated | Yes (byte-level) | No |
| Use case | Failover, read replicas | CDC to external systems |

### Connection model

The subscriber initiates the connection. When a subscription is created, PostgreSQL spawns a WAL sender process on the source that reads the WAL, applies the publication's filters in memory, and pushes matching changes over the connection. Each subscriber gets its own WAL sender process and its own replication slot.

The source bears the heavier load: WAL decoding and filtering are CPU-bound, proportional to write volume on published tables. Each logical replication subscriber runs a separate WAL sender process. Multiple consumers compound the load.

Note: Aurora zero-ETL integrations with Redshift use an enhanced version of logical replication (`aurora.enhanced_logical_replication=1`). This is fully managed — AWS handles replication slot lifecycle — but it does consume WAL resources on the source. The key advantage is zero pipeline code and automatic schema propagation.

Reference: [PostgreSQL Logical Replication Architecture](https://www.postgresql.org/docs/current/logical-replication-architecture.html)

### Primary key requirement

Without a primary key or `REPLICA IDENTITY FULL` set on the table, PostgreSQL cannot identify which row to update or delete on the subscriber. UPDATEs and DELETEs fail. INSERTs work without a primary key.

`REPLICA IDENTITY FULL` uses the entire row as the identifier. Performance implications: more data logged per change, faster WAL growth — particularly for tables with frequent updates or deletes and wide rows.

Reference: [PostgreSQL ALTER TABLE — REPLICA IDENTITY](https://www.postgresql.org/docs/current/sql-altertable.html)

### Enabling on Aurora PostgreSQL

Set `rds.logical_replication = 1` in the cluster parameter group (requires reboot). Configure `max_replication_slots` and `max_wal_senders` if running multiple CDC consumers.

Reference: [Setting up logical replication for Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Replication.Logical.Configure.html)

### Operational constraints

DDL changes are not replicated. If the source adds a column, subscribers must `ALTER TABLE` independently.

Sequences are not replicated. Subscribers that insert rows locally need separate sequence ranges or UUIDs.

Replication slot WAL retention: if a subscriber goes offline, WAL accumulates on the source indefinitely. Set `max_slot_wal_keep_size` to cap retention and prevent storage exhaustion. Monitor via `pg_replication_slots`:

```sql
SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS lag
FROM pg_replication_slots
WHERE slot_type = 'logical';
```

Schema change backfills generate WAL storms. A bulk `UPDATE` across a published table (e.g. backfilling a new column on 200K rows) generates 200K WAL records that flow through to every subscriber. Replication lag spikes during the backfill. Mitigation: apply DDL on subscribers first, then backfill on the source during low-traffic periods.

References:

- [PostgreSQL Logical Replication Restrictions](https://www.postgresql.org/docs/current/logical-replication-restrictions.html)
- [PostgreSQL pg_replication_slots](https://www.postgresql.org/docs/current/view-pg-replication-slots.html)

### Column and row filtering (PostgreSQL 15+)

PostgreSQL 15+ supports column-level and row-level filtering within publications. The source sends only specific columns and rows matching a WHERE clause, reducing WAL decoding overhead and network transfer to subscribers.

```sql
CREATE PUBLICATION my_pub FOR TABLE orders (id, status, amount)
    WHERE (status = 'completed');
```

Reference: [PostgreSQL logical replication: How to replicate only the data that you need — AWS Database Blog](https://aws.amazon.com/blogs/database/postgresql-logical-replication-how-to-replicate-only-the-data-that-you-need/)

## Multi-AZ DB cluster: the local NVMe has its own metric family

On an RDS Multi-AZ DB cluster the commit path runs over local NVMe
(`ha-and-dr.md`), and that device is instrumented separately in `AWS/RDS` under
a `LocalStorage` suffix: `WriteLatencyLocalStorage`, `ReadLatencyLocalStorage`,
`WriteIOPSLocalStorage`, `ReadIOPSLocalStorage`,
`WriteThroughputLocalStorage`, `ReadThroughputLocalStorage` and
`FreeLocalStorage`.

This is the closest available measurement of the commit path. It is easy to
miss, because the family does not surface in the console's default metric view
and has to be requested by exact name.

Five traps, each of which produces a confident wrong answer.

**`WriteLatency` is not commit latency here.** It reports the EBS tier, which
is asynchronous on this deployment mode. Quoting it as commit latency
understates the commit path by roughly an order of magnitude and overstates its
tail stability.

**`CommitLatency` and `CommitThroughput` are Aurora-only.** They return empty on
RDS for PostgreSQL. Empty means the metric name is wrong, not that the commit
path is uninstrumented. Do not conclude from an empty `CommitLatency` that no
commit baseline can be built.

**`DiskQueueDepthLocalStorage` returns empty.** There is no queue-depth figure
for the NVMe device, which is the one metric that would separate a slow device
from a merely busy one during a latency spike.

**`FreeLocalStorage` means two different things.** On an RDS Multi-AZ DB cluster
it is the local NVMe holding the WAL. On Aurora it is the EBS-backed temp volume
sized at 2x instance memory (see `aurora-architecture.md`), and on Aurora NVMe
classes temp objects move to `FreeEphemeralStorage` instead. Same metric name,
different device, different product. Establish which engine and deployment mode
you are looking at before interpreting it.

**The percentiles are of per-minute averages.** These metrics are total time
divided by operation count over the period, so one slow background flush inside
an otherwise fast minute drags the whole minute up. Divide throughput by IOPS to
get bytes per operation before drawing a conclusion: a large figure per
operation is checkpoint or WAL-segment flush activity, not a commit fsync.
Also remember the window sets the resolution, so a "maximum" over 30 days is a
30-minute average, which is sustained demand rather than a spike.

**For engine-level commit behaviour you need Performance Insights.** The wait
event is `IO:WALWrite`, documented as occurring "when the SQL session is waiting
for the WAL data to complete writing to disk so that it can release the
transaction's COMMIT call". Nothing in CloudWatch substitutes for it.

Before asking a customer to enable anything, check `monitoring_interval`.
Enhanced Monitoring at 60 seconds publishes per-device `diskIO` records with
`await`, `tps` and `avgQueueLen` into the customer's `RDSOSMetrics` CloudWatch
Logs group. That separates NVMe from EBS explicitly and supplies the queue depth
CloudWatch omits. It is frequently already enabled and never read, so the first
ask is often to read data they already own rather than to turn something on.

## RDS and Aurora do not share a write-path wait event vocabulary

Relevant whenever an RDS-to-Aurora move is argued on write performance.

| | RDS for PostgreSQL | Aurora PostgreSQL |
|---|---|---|
| Commit wait event | `IO:WALWrite` | `IO:XactSync` |
| What it waits on | WAL reaching disk so COMMIT can return | the Aurora storage subsystem acknowledging the commit |
| Checkpoints | yes | **never** |
| Full-page writes | **always on, cannot be disabled** | not needed |

`IO:WALWrite` does not exist on Aurora, and the Aurora tuning guide states that
some of its wait events "have no analogs in the open source versions of these
database engines". The engine stopped waiting on a local WAL file write and
started waiting on a storage quorum acknowledgement. That difference is stated
in AWS's own instrumentation rather than asserted in a benchmark, which makes it
useful in an argument.

Two consequences worth using.

**Aurora removes a class of write amplification that RDS cannot.** Per AWS,
"Aurora doesn't issue checkpoints, ever. Instead, the only data that is written
to the Aurora storage volume is the redo log", which eliminates the dirty 8 KB
page writes a checkpoint produces. RDS for PostgreSQL forces `full_page_writes`
on permanently with no parameter to disable it, and the `IO:WALWrite`
documentation names frequent checkpoints as a direct cause of increased commit
waits. So periodic large-write spikes on an RDS WAL device, independent of load
and evenly spread across the day, are usually checkpoint plus full-page-write
activity, and Aurora does not perform either. Aurora also batches log records
below 4 KB into single write operations, so the small-write path differs too.

**The comparison has to be made at the engine level.** No metric is common to
both architectures: `WriteLatencyLocalStorage` has no Aurora equivalent, because
Aurora has no local NVMe in its commit path. Benchmark with Performance Insights
enabled on both sides, not with CloudWatch, and enable it on the non-production
cluster at the same time as production so there is a like-for-like baseline.
